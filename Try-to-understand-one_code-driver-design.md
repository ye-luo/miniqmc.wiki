1. `MiniqmcDriverFunctions<Device>` allows specialization to support device specific drivers.
Once we allow specialization, `MiniqmcDriverFunctions<CPU>` and `MiniqmcDriverFunctions<Devices::KOKKOS>` will be very similar to `DMC` and `DMC_CUDA` which can go out of control quickly. This goes against a single code path we need.
Do we need to allow all the freedom or we live with constraints (single driver, no template, no template specialization allowed).

2. If a trial wavefunction has `Jastrow<CPU>`, `Deteriminants<CUDA>` and `SPO<OpenMPoffload>` and `ParticleSet<CPU>`, what should be the appropriate `<Device>` for the driver `MiniqmcDriverFunctions`? This issue is also carried by `Crowd<Device>`. I think if we don't allow any template and specialization in the driver, this question and confusion disappears. We only allow specialization at the bottom level not drivers.

3. `Crowd` class currently flat all the call stack in the miniQMC, how feasible it is in a real application?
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
    std::vector<valT> ratios_det(P_list.size());
    for (int iw = 0; iw < P_list.size(); iw++)
      grad_new[iw] = valT(0);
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
    for (int iw = 0; iw < P_list.size(); iw++)
      ratios[iw] = ratios_det[iw];

    for (size_t i = 0; i < Jastrows.size(); i++)
    {
      std::vector<valT> ratios_jas(P_list.size());
      std::vector<WaveFunctionComponent*> jas_list(extract_jas_list(WF_list, i));
      Jastrows[i]->multi_ratioGrad(jas_list, P_list, iat, ratios_jas, grad_new);
      for (int iw = 0; iw < P_list.size(); iw++)
        ratios[iw] *= ratios_jas[iw];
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