A: Base class, This is necessary since we will support not just spline SPO but also plane wave, LCAO
```
class SPOSet
{
  virtual void evaluate_v(const PosType& p) = 0;
  virtual void
  multi_evaluate_v(const std::vector<SPOSet*>& spo_list, const std::vector<PosType>& pos_list) = 0;
}
```

B: Intermediate base class. Why is this separated from the base class?
```
template<Devices DT>
class SPOSetImp : public SPOSet
{
  // template parameter DT is not used. Why?
  virtual void
  multi_evaluate_v(const std::vector<SPOSet*>& spo_list, const std::vector<PosType>& pos_list)
  {
    #pragma omp parallel for
    for (int iw = 0; iw < spo_list.size(); iw++)
      spo_list[iw]->evaluate_v(pos_list[iw]);
  }
}
```

C: Derived class.
```
template<Devices DT, typename T>
class EinsplineSPO : public SPOSetImp<DT>
{
  EinsplineSPODeviceImp<DT, T> einspline_spo_device;
public:
  inline void evaluate_v(const PosType& p)
  { einspline_spo_device.evaluate_v(p); }
}
```

D: Implementation interface
```
template<class DEVICEIMP, typename T>
class EinsplineSPODevice
{
  inline void evaluate_v(const QMCT::PosType& p) { impl().evaluate_v_i(p); }
  DEVICEIMP& impl() { return *static_cast<DEVICEIMP*>(this); }
}
```

E: Implementation class
```
template<typename T>
class EinsplineSPODeviceImp<Devices::CPU, T>
    : public EinsplineSPODevice<EinsplineSPODeviceImp<Devices::CPU, T>, T>
{
  inline void evaluate_v_i(const QMCT::PosType& p)
  { // actual implementation lives here }
}
```

a call to the base class goes through A->C->D->E.

A': Fat base class.
```
class SPOSet
{
  virtual void evaluate_v(const PosType& p) = 0;
  // fallback batched evaluation
  virtual void
  multi_evaluate_v(const std::vector<SPOSet*>& spo_list, const std::vector<PosType>& pos_list)
  {
    #pragma omp parallel for
    for (int iw = 0; iw < spo_list.size(); iw++)
      spo_list[iw]->evaluate_v(pos_list[iw]);
  }
}
```

E': Direct implementation class
```
template<typename T>
class EinsplineSPODevice: public SPOSet
{
  inline void evaluate_v(const QMCT::PosType& p)
  { // actual implementation lives here }
  void
  multi_evaluate_v(const std::vector<SPOSet*>& spo_list, const std::vector<PosType>& pos_list)
  {
    // specialized implementation for device if needed
  }
}
```
If using inheritance, A'->E'. `class DeterminantBase {SPOSet* phi;}` doesn't need to know about device. A derived class DeterminantCUDA can use EinsplineSPOCPU. A derived class DeterminantCPU can use EinsplineSPOCUDA. A well defined base class naturally provides device isolation.