1. `MiniqmcDriverFunctions<Device>` allows specialization to support device specific drivers.
Once we allow specialization, `MiniqmcDriverFunctions<CPU>` and `MiniqmcDriverFunctions<Devices::CUDA>` will be very similar to `DMC` and `DMC_CUDA` which can go out of control quickly. This goes against a single code path we need.
Do we need to allow all the freedom or we live with constraints (single driver, no template on device, no template specialization allowed).

PD: I think the problem was actually people just not working in the same source i.e. in personal forks and a serious lack of collaboration in the code. As far as what a single source path means, I totally disagree. I think clear generic code and easy minimal specialization when its necessary is much easier to write and maintain that a code that defies specialization and tries to apply the same solution with the same degree of specialization everywhere.

YL: `MiniqmcDriverFunctions<Devices::CUDA>` basically requires specialization of all the calls if `one_code` supports batching not just in SPO evaluation. If the driver functions are specialized, its subsequent function call may result special requirements and becomes no more interoperable.

2. If a trial wavefunction (we currently have in QMCPACK) has `Jastrow<CPU>`, `Deteriminants<CUDA>` and `SPO<OpenMPoffload>` and `ParticleSet<CPU>`, what should be the appropriate `<Device>` for the driver `MiniqmcDriverFunctions`? This issue is also carried by `Crowd<Device>`. I think if we don't allow any template and specialization in the driver, this question and confusion disappears. We only allow specialization at the bottom level not drivers.
 
PD: I think it would be cool for the driver to instantiate a graph of wavefunction components and basis functions. But I think our architecture immature enough and our needs simple enough that one enum will do. I would call your QMCPACK implementation OMPOFFLOAD.

YL: The graph is generated at run time not compile time. The number and kinds of wavefunction components are dynamic and you can't make everything at compile time. Why "OMPOFFLOAD" my `Deteriminants<CUDA>` is fully CUDA and asynchronous and doesn't need OpenMP to operate.

3. `Crowd` class currently flattens all the call stacks in the miniQMC, how feasible it is in a real application?
```
// Wavefunction calls
  void evaluateLog();
  void evaluateGrad(int iel);
  void evaluateGL();
  int acceptRestoreMoves(int iels, QMCT::RealType accept);
  void fillRandoms();
  void donePbyP();
// Hamiltonian calls
  void calcNLPP(int nions, QMCT::RealType Rmax);
// SPO calls
  void evaluateRatioGrad(int iel);
  void evaluateHessian(int iel);
  void evaluateLaplacian(int iel);
```
We need to allow batching propagating through call stacks instead of destroying existing call stacks originated by physics.

PD:  I think the call stack should be much flatter even for the single eval CPU path. There is of course a graph of computations done for each walker but the objects literally being that graph makes the whole code less clear to me, that includes which physics are actually part of a run. These dependencies are a real issue with the code.

YL: To access the energy, you need to evaluate Hamiltonian which has many pieces. The kinetic and NLPP needs Wavefunctions and the Wavefunciton has determinants and Jastrows. To evaluate the determinants, SPO evaluation is needed. This hierarchy of the physics formula.

4. `void Crowd<DT>::evaluateRatioGrad(int iel)` is a function call to evaluate wavefunction ratios after a proposed move. The default implementation is the following
```
template<Devices DT>
void Crowd<DT>::evaluateRatioGrad(int iel)
{
  std::for_each(boost::make_zip_iterator(
                    boost::make_tuple(wfs_begin(), elss_begin(), ratios.begin(), grad_new.begin())),
                boost::make_zip_iterator(boost::make_tuple(wfs_end(), elss_end(), ratios.end(), grad_new.end())),
                [&](const boost::tuple<WaveFunction&, ParticleSet&, QMCT::ValueType&, QMCT::GradType&>& t) {
                  t.get<2>() = t.get<0>().ratioGrad(t.get<1>(), iel, t.get<3>());
                });
}
```
It loops over walker serially. If batching is needed in this function needs a specialization
```
template<>
void Crowd<CUDA>::evaluateRatioGrad(int iel)
{
  // specialized code.
}
```
The batching decision is made at Crowd level by `<DT>` at compile time by specializing `evaluateRatioGrad(int iel)`.
which is a driver function instead of a wavefunction component function. It will be difficult to handle mixed `Jastrow<CPU>`, `Deteriminants<CUDA>` and `SPO<OpenMPoffload>` which are known only at runtime.

Instead in the flex batching driver, flex_ratioGrad prapagates mult_ratioGrad to each individual wavefunction component and each WaveFunctionComponent::multi_ratioGrad decides what batching algorithm to take, a fallback one or a specialized one.
```
void WaveFunction::flex_ratioGrad(const std::vector<WaveFunction*>& WF_list,
                                  const std::vector<ParticleSet*>& P_list,
                                  int iat,
                                  std::vector<valT>& ratios,
                                  std::vector<posT>& grad_new) const
{
  if (P_list.size() > 1)
  {
    if (iat < nelup)
    {
      std::vector<WaveFunctionComponent*> up_list(extract_up_list(WF_list));
      Det_up->multi_ratioGrad(up_list, P_list, iat, ratios_det, grad_new);
    }
    else
    {
      std::vector<WaveFunctionComponent*> dn_list(extract_dn_list(WF_list));
      Det_dn->multi_ratioGrad(dn_list, P_list, iat, ratios_det, grad_new);
    }

    for (size_t i = 0; i < Jastrows.size(); i++)
    {
      std::vector<WaveFunctionComponent*> jas_list(extract_jas_list(WF_list, i));
      Jastrows[i]->multi_ratioGrad(jas_list, P_list, iat, ratios_jas, grad_new);
    }
  }
  else if(P_list.size()==1)
    ratios[0] = WF_list[0]->ratioGrad(*P_list[0], iat, grad_new[0]);
}
```
The batching algorithm is selected per wavefunction component at runtime. The is more flexible than the crowd design.

5. Another example is `Crowd<DT>::evaluateHessian(int iel)` and `Crowd<Devices::CUDA>::evaluateHessian(int iel)`. It works because it only computes the splines and already works at the lowest level (SPOSet). It is very similar to
```
class einspline: public SPOSet
{
 evaluateHessian();
}

class einsplineCUDA: public SPOSet
{
 multi_evaluateHessian();
}
```
With a small difference that the result is stored in `Crowd<>`.

6. `Crowd<CUDA>::calcNLPP()` is specialized and implements batching of both walker and quadrature points. Because of an implementation issue in the reference miniQMC that the call the SPOSet is exposed at the driver level, `Crowd<CUDA>::calcNLPP()` directly batches all electrons positions and compute SPO values. This can work because SPO evaluation is already the bottom level. Inside `Crowd<CUDA>::calcNLPP()`, there is no solution to batching Jastrow factors this is because Crowd design cannot propagate through call stacks and can't support making a batching decision at runtime. See details how NLPP is evaluated in QMCPACK on [wiki](https://github.com/ye-luo/qmcpack/wiki/How-does-QMCPACK-evaluate-pseudopotentials). Walker batching does require passing through multiple call levels and it is a challenge for the crowd design.

PD: I'm tired of the moving goal posts, its going to be very hard to write good, clear, accelerator code without something at the crowd scope. Yes it will be more involved in QMCPACK, but its a process.

Deep call stacks and inheritance trees have been found harmful in many projects over many years. I think they are a bad smell in QMCPACK. I doubt its going to be possible to surface a good design in this code until the architecture starts to unwind and allow some space.

YL: We are refactoring miniQMC with QMCPACK in mind because it is designing miniQMC for QMCPACK. Unfortunately, we can't carry everything from QMCPACK to miniQMC. Plus, we need to understand that it is always a moving target since QMCPACK is also being developed in parallel to miniQMC and new requirement may emerge. If there is a challenge from QMCPACK needs, we need to address it. I do agree that some crowd scope is needed but this is often tied to a particular programming model and must be pushed down. I prefer it below WaveFunctionCompoment. Not in the driver level.

There is always a balance using a certain level hierarchy to achieve flexibility and code reuse. Currently the Crowd show no support to hierarchy at all.