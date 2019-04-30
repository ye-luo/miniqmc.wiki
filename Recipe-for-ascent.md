## Using clang
```
module load cmake essl netlib-lapack
module load llvm # this needs to be separated from the previous module load
module load gcc # I need to switch back to gcc for the netlib-lapack module

git clone https://github.com/QMCPACK/miniqmc.git
cd miniqmc
mkdir build_clang
cd build_clang
cmake -DCMAKE_CXX_COMPILER=/ccsopen/home/gbercea/patch-compiler/obj-release/bin/clang++ ..
make -j8
```