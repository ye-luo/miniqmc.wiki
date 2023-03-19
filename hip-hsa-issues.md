# Slow cudaMemcpyAsync from pinned memory
https://github.com/ye-luo/miniqmc/blob/16b3b55e16663a68262b679c295c770cdd4c977c/src/Platforms/tests/CUDA/many_transfer.MallocHost.cpp#L35
With CUDA. ubuntu 20.04 RTX3060 cudatoolkit 11.2 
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
on SLES 15.3, cudatoolkit 11.8 4xV100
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

With HIP. Ubuntu 20.04 RadeonVII ROCm 5.4.3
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