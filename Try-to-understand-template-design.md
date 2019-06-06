A: Base class, This is necessary since we will support not just spline SPO but also plane wave, LCAO
```
class SPOSet
{
  virtual void evaluate_v(const PosType& p) = 0;
  virtual void
  multi_evaluate_v(const std::vector<SPOSet*>& spo_list, const std::vector<PosType>& pos_list) = 0;
}
```

PD: I actually don't like the base class at all and don't agree its necessary. I was refactoring and merging existing implementation so in this pass kept it. I was not trying to completely change the structure in one go I was hoping to merge to develop and get us working together. I was aiming at something like this:
```C++
template<SPOBasis SPOBASIS, typename PRECISION, typename VALUETYPE>
class SPOSet
{
public:
using... explicitly define right here what Position type etc are and how they relate to the SPOSet's PRECISION and VALUETYPE
VALUETYPE evaluate_v(PosType p);
...
private:
SPOBASIS basis;
}

//You need this fat functor if you want organization of specialization around device to be clear.
//You could alternatively pass a tag to a templated function.  Ultimately that might be better.
template <class SPOSET, Devices DEVICE>
class MultiEvaluateSPO
{
using ValueType = typename SPOSET::ValueType;
using PositionType = typename SPOSET::PositionType;

void multi_evaluate_v(const std::vector<SPOSET>& spo_list, std::vector<PositionType>& pos, std::vector<ValueType>& values)
{
  ...generic implementation something like ...
  for i
  {
    values[i] = spo_list[i].evaluate_v(pos[i]);
  }
}

}

template<>
MultiEvaluateSPO<SpoSet<LCAO,...>, Devices::CUDA>::multi_evaluate_v(const std::vector<SpoSet<LCAO,...>>& spo_list,
                                                                const std::vector<SpoSet<LCAO,...>::PositionType>& pos,
                                                                std::vector<SpoSet<LCAO,...>::ValueType>& values)
{
...batched CUDA code
}

//In the driver
using evalSPOS = MultiEvalueSPO<SPOSET,DEVICE>;
evalSPOS::multi_evaluate_v(spo_list, pos, values);
```
YL: Currently, we have SPOSet represents Einspline, LCAO, Plain wave and Composite SPO + others. SPO basis is not always needed and thus SPOBASIS can not be a base class template parameter.

If we don't use a base class to represent all these cases. DiracDeterimnant needs <SPOTYPE> template parameter and then  it needs to be compiled for each SPOTYPE. The upper side, DiracDeterimnant can be specialized since SPOTYPE is known. However, supporting DiracDeterimnant<Einspline<OMPOFFLOAD>, CUDA> will be very tricky and needs specialization. 
Instead if we give up some flexibility assuming DiracDeterimnant only know the base class, less specialization will be needed.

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
PD: It only exists to support the original CPU multieval which I should have finished deleting then removed this. Initially I didn't delete the multi_evaluates just factored them out. 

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
PD: Would have contained code not related to device and shared between implementations in this case almost nothing,  I'd rather do this by default implementations of methods now.

D: Implementation interface
```
template<class DEVICEIMP, typename T>
class EinsplineSPODevice
{
  inline void evaluate_v(const QMCT::PosType& p) { impl().evaluate_v_i(p); }
  DEVICEIMP& impl() { return *static_cast<DEVICEIMP*>(this); }
}
```

PD: True no point to this with EinsplineSPO above. Does enforce interface for devices but so do errors if a function is missing at compilation time. 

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

A call to the base class goes through A->C->D->E. C and D mostly contain pass through functions.
Here is a list of files in one_code branch.
```
EinsplineSPODevice.hpp
EinsplineSPODeviceImp.hpp
**EinsplineSPODeviceImpCPU.cpp
EinsplineSPODeviceImpCPU.hpp
**EinsplineSPODeviceImpCUDA.cpp
EinsplineSPODeviceImpCUDA.hpp
**EinsplineSPODeviceImpKOKKOS.cpp
EinsplineSPODeviceImpKOKKOS.hpp
EinsplineSPO.hpp
```

SPOSet<Einspline>
Multi
How to implement a fallback function which can be optionally overridden by some device implementation.
If I add that function in any one of C, D and E, all the other two needs to be implemented and all the implementation needs to implement that function. Then it end up with many copy of that function for implementations without need of a specialization. This is a disadvantage of "curiously recurring template pattern" (CRTP) which D and E class implement

Citing wikipedia about (CRTP)
> This technique achieves a similar effect to the use of virtual functions, without the costs (and some flexibility) of dynamic polymorphism. 

> Consider a base class with no virtual functions. Whenever the base class calls another member function, it will always call its own base class functions. When we derive a class from this base class, we inherit all the member variables and member functions that weren't overridden (no constructors or destructors). If the derived class calls an inherited function which then calls another member function, that function will never call any derived or overridden member functions in the derived class.

>However, if base class member functions use CRTP for all member function calls, the overridden functions in the derived class will be selected at compile time. This effectively emulates the virtual function call system at compile time without the costs in size or function call overhead (VTBL structures, and method lookups, multiple-inheritance VTBL machinery) at the disadvantage of not being able to make this choice at runtime. 

Instead, using inheritance and fuse A and B to A' there are only two classes needed, one base and one derived.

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
If using inheritance, A'->E'. List of files needed.
```
EinsplineSPOCPU.hpp
**EinsplineSPOCPU.cpp
EinsplineSPOCUDA.hpp
**EinsplineSPOCUDA.cpp
EinsplineSPOkokkos.hpp
**EinsplineSPOkokkos.cpp
```

`class DeterminantBase {SPOSet* phi;}` doesn't need to know about device. A derived class DeterminantCUDA can use EinsplineSPOCPU. A derived class DeterminantCPU can use EinsplineSPOCUDA. A well defined base class naturally provides device isolation.

The overall question is do we need static dispatch?

We know that the current dynamic dispatch cost in QMCPACK is negligible even for small problems. Dynamic dispatch facilitates fallback solutions. Dynamic dispatch is implemented by compilers while static dispatch needs to be implemented by hand using techniques like CRTP.