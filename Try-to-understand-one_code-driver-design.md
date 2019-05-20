`MiniqmcDeviceFunctions<Device>` allows specialization to support device specific drivers.
Once we allow specialization, `MiniqmcDeviceFunctions<CPU>` and `<CUDA>` are very similar to `DMC` and `DMC_CUDA` which is known bad. The flexible batching scheme has shown the possibility of supporting batching and single walker without any specialization.

If a wavefunction has `Jastrow<CPU>`, `Deteriminants<OMPoffload>` and `SPO<Kokkos>`, what should be the appropriate `<Device>` for the driver. This issue is also carried by `Crowd<Device>`.

`Crowd` class currently flat all the call stack in the miniQMC, this is not feasible in a real application.

`Crowd<CUDA>` class currently batches walkers in all the calls, this loses the flexibility of controlling batching at individual level and object. For example, `Crowd<CUDA>::calcNLPP()` flatten the structure of NLPP calculation and batches call the particle coordinates. This can work for miniQMC but we need a systematic way allowing batching to be propagated throughout call stacks. flex_ratioGrad is inside Wavefunction and knows the structure of components and propagate batching to each WavefunctionComponent.