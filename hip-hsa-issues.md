# Slow cudaMemcpyAsync from pinned memory
https://github.com/ye-luo/miniqmc/blob/16b3b55e16663a68262b679c295c770cdd4c977c/src/Platforms/tests/CUDA/many_transfer.MallocHost.cpp#L35
## NVIDIA GPUs
With CUDA. ubuntu 20.04 RTX 3060 NVIDIA driver 530.30.02, cudatoolkit 11.2 
```
cmake -DCMAKE_CXX_COMPILER=clang++ -DENABLE_OFFLOAD=ON -DQMC_ENABLE_CUDA=ON -DQMC_MIXED_PRECISION=ON ..
make -j32 test_CUDA
ctest -R test_CUDA -VV
...
2: Function many_transfer.MallocHost first run takes 84557.4 us
2: Function many_transfer.MallocHost second run takes 84264.4 us
2: Success
2: Function many_transfer.omp thread 0 takes 94033.1 us
2: Success
2: Function many_transfer.Register takes 98098.9 us
2: Success

OMP_NUM_THREADS=8 ./src/Platforms/tests/CUDA/test_CUDA many_transfer.omp
Filters: many_transfer.omp many_transfer.omp
Function many_transfer.omp thread 2 takes 50144.4 us
Function many_transfer.omp thread 1 takes 50829.4 us
Function many_transfer.omp thread 6 takes 53505.2 us
Function many_transfer.omp thread 4 takes 54076.9 us
Function many_transfer.omp thread 0 takes 56767 us
Function many_transfer.omp thread 7 takes 57977.7 us
Function many_transfer.omp thread 5 takes 59211.9 us
Function many_transfer.omp thread 3 takes 62770.7 us
Success
```
on SLES 15.3 4xV100 NVIDIA driver 520.61.05, cudatoolkit 11.8
```
2: Function many_transfer.MallocHost first run takes 99749.8 us
2: Function many_transfer.MallocHost second run takes 98647.4 us
2: Success
2: Function many_transfer.omp thread 0 takes 99809.7 us
2: Success
2: Function many_transfer.Register takes 96057.4 us
2: Success

OMP_NUM_THREADS=8 OMP_PROC_BIND=close OMP_PLACES=cores ./src/Platforms/tests/CUDA/test_CUDA many_transfer.omp
Function many_transfer.omp thread 7 takes 82686.2 us
Function many_transfer.omp thread 5 takes 84933.5 us
Function many_transfer.omp thread 1 takes 86521.4 us
Function many_transfer.omp thread 2 takes 87692 us
Function many_transfer.omp thread 3 takes 88425.9 us
Function many_transfer.omp thread 4 takes 90242.4 us
Function many_transfer.omp thread 6 takes 90421.7 us
Function many_transfer.omp thread 0 takes 91704.5 us
Success
```
on SLES 15.3 A100 NVIDIA driver 520.61.05, cudatoolkit 11.8
```
2: Function many_transfer.MallocHost first run takes 110639 us
2: Function many_transfer.MallocHost second run takes 107537 us
2: Success
2: Function many_transfer.omp thread 0 takes 110178 us
2: Success
2: Function many_transfer.Register takes 110068 us
2: Success

OMP_NUM_THREADS=8 OMP_PROC_BIND=close OMP_PLACES=cores ./src/Platforms/tests/CUDA/test_CUDA many_transfer.omp
Function many_transfer.omp thread 1 takes 76164.5 us
Function many_transfer.omp thread 0 takes 77242.9 us
Function many_transfer.omp thread 2 takes 78176.4 us
Function many_transfer.omp thread 7 takes 78746 us
Function many_transfer.omp thread 6 takes 79450.8 us
Function many_transfer.omp thread 3 takes 80627.6 us
Function many_transfer.omp thread 5 takes 81944.5 us
Function many_transfer.omp thread 4 takes 85835.8 us
Success
```
## AMD GPUs
With HIP. Ubuntu 20.04 RadeonVII 5.18.13.50400-1510348.20.04 ROCm 5.4.3
```
cmake -DCMAKE_CXX_COMPILER=clang++ -DENABLE_OFFLOAD=ON -DQMC_ENABLE_ROCM=ON -DQMC_MIXED_PRECISION=ON ..
make -j32 test_CUDA
ctest -R test_CUDA -VV
...
2: Function many_transfer.MallocHost first run takes 370376 us
2: Function many_transfer.MallocHost second run takes 366181 us
2: Success
2: Function many_transfer.omp thread 0 takes 459822 us
2: Success
2: Function many_transfer.Register takes 458817 us
2: Success

OMP_NUM_THREADS=8 ./src/Platforms/tests/CUDA/test_CUDA many_transfer.omp
Filters: many_transfer.omp many_transfer.omp
Function many_transfer.omp thread 6 takes 158692 us
Function many_transfer.omp thread 4 takes 227814 us
Function many_transfer.omp thread 2 takes 245065 us
Function many_transfer.omp thread 5 takes 258188 us
Function many_transfer.omp thread 1 takes 288001 us
Function many_transfer.omp thread 3 takes 334728 us
Function many_transfer.omp thread 7 takes 346117 us
Function many_transfer.omp thread 0 takes 351708 us
Success
```

SLES 15.3 4xMI250 5.18.13.50403-1538762 ROCm 5.4.0
cmake -DCMAKE_CXX_COMPILER=amdclang++ -DENABLE_OFFLOAD=ON -DQMC_ENABLE_ROCM=ON ..
```
2: Function many_transfer.MallocHost first run takes 401276 us
2: Function many_transfer.MallocHost second run takes 367234 us
2: Success
2: Function many_transfer.omp thread 0 takes 750127 us
2: Success
2: Function many_transfer.Register takes 477223 us
2: Success


Function many_transfer.omp thread 4 takes 160898 us
Function many_transfer.omp thread 3 takes 194629 us
Function many_transfer.omp thread 2 takes 211261 us
Function many_transfer.omp thread 7 takes 261515 us
Function many_transfer.omp thread 5 takes 274055 us
Function many_transfer.omp thread 1 takes 305537 us
Function many_transfer.omp thread 0 takes 348724 us
Function many_transfer.omp thread 6 takes 364480 us
Success
```


With HIP. Ubuntu 20.04 RadeonVII 6.0.5 ROCm 5.4.3
```
2: Function many_transfer.MallocHost first run takes 15107.3 us
2: Function many_transfer.MallocHost second run takes 9076.4 us
2: Success
2: Function many_transfer.omp thread 0 takes 9197.77 us
2: Success
2: Function many_transfer.Register takes 8862.41 us
2: Success

OMP_NUM_THREADS=8 ./src/Platforms/tests/CUDA/test_CUDA many_transfer.omp
Filters: many_transfer.omp many_transfer.omp
Function many_transfer.omp thread 6 takes 6435.3 us
Function many_transfer.omp thread 1 takes 6916.97 us
Function many_transfer.omp thread 7 takes 8017.15 us
Function many_transfer.omp thread 0 takes 9202.68 us
Function many_transfer.omp thread 5 takes 9973.15 us
Function many_transfer.omp thread 2 takes 10108.2 us
Function many_transfer.omp thread 4 takes 11263 us
Function many_transfer.omp thread 3 takes 11400.2 us
Success
```

With HIP. Ubuntu 20.04 RadeonVII 6.0.5 ROCm 5.5.0
```
2: Function many_transfer.MallocHost first run takes 53996.9 us
2: Function many_transfer.MallocHost second run takes 50872.5 us
2: Success
2: Function many_transfer.omp thread 0 takes 51917.5 us
2: Success
2: Function many_transfer.Register takes 51015.6 us
2: Success
OMP_NUM_THREADS=8 ./src/Platforms/tests/CUDA/test_CUDA many_transfer.omp
Filters: many_transfer.omp many_transfer.omp
Function many_transfer.omp thread 3 takes 11258.8 us
Function many_transfer.omp thread 5 takes 11557 us
Function many_transfer.omp thread 2 takes 11591.5 us
Function many_transfer.omp thread 4 takes 11619.7 us
Function many_transfer.omp thread 1 takes 11705.3 us
Function many_transfer.omp thread 0 takes 11753.4 us
Function many_transfer.omp thread 6 takes 13723.5 us
Function many_transfer.omp thread 7 takes 14240.5 us
Success
```