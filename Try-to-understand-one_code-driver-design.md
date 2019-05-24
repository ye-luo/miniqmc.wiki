1. `MiniqmcDeviceFunctions<Device>` allows specialization to support device specific drivers.
Once we allow specialization, `MiniqmcDeviceFunctions<CPU>` and `<CUDA>` are very similar to `DMC` and `DMC_CUDA` which can go out of control quickly. Do we need to allow all the freedom or we live with constraints (miniqmc_sync_move.cpp).

2. If a wavefunction has `Jastrow<CPU>`, `Deteriminants<OMPoffload>` and `SPO<Kokkos>` and `ParticleSet<CPU>`, what should be the appropriate `<Device>` for the driver `MiniqmcDeviceFunctions`? This issue is also carried by `Crowd<Device>`. I think if we don't allow any template and specialization in the driver, this question and confusion disappears. We only allow specialization at the bottom level not drivers.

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
We need to allow batching propagating through call stacks.

4. `void Crowd<DT>::evaluateRatioGrad(int iel)` is a function call to evaluate wavefunction ratios after and before a proposed move. The default implementation is the following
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
The batching decision is made at Crowd level. If we need to have implementation actually does batching, we need to specialize this driver function call. In addition, the components of wavefunction are selected at runtime, there is no chance for the driver to figure out whether to batch or not for each individual component.
flex_ratioGrad() propagate the batching interface and leave each component to decide how to do batching.

5. `Crowd<CUDA>::calcNLPP()` is specialized and implements batching of both walker and quadrature points. Because of an implementation issue in the reference miniQMC that the call the SPOSet is exposed at the driver level, `Crowd<CUDA>::calcNLPP()` directly batches all electrons positions and compute SPO values. However, inside this implementation, there is no solution to batching Jastrow factors. Because Jastrow factor is anonymous and the Crowd design cannot propagate through call hierarchies.