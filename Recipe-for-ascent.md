## Using clang
```
module load cmake essl netlib-lapack
module load llvm # this needs to be separated from the previous module load
module load gcc # I need to switch back to gcc for the netlib-lapack module

BASE=/ccsopen/home/gbercea/patch-compiler

export LD_LIBRARY_PATH=${BASE}/obj-release/lib:$LD_LIBRARY_PATH
export LIBRARY_PATH=${BASE}/obj-release/lib:$LIBRARY_PATH

git clone https://github.com/QMCPACK/miniqmc.git
cd miniqmc
mkdir build_clang
cd build_clang
cmake -DCMAKE_CXX_COMPILER=${BASE}/obj-release/bin/clang++ ..
make -j8
```