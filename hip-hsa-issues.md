# Slow cudaMemcpyAsync from pinned memory
https://github.com/ye-luo/miniqmc/blob/16b3b55e16663a68262b679c295c770cdd4c977c/src/Platforms/tests/CUDA/many_transfer.MallocHost.cpp#L35
With CUDA
```
cmake -DCMAKE_CXX_COMPILER=clang++ -DENABLE_OFFLOAD=ON -DQMC_ENABLE_CUDA=ON -DQMC_MIXED_PRECISION=ON ..
make -j32 test_CUDA
ctest -R test_CUDA -VV
...
2: Function many_transfer.MallocHost first run takes 84557.4 us
2: Function many_transfer.MallocHost second run takes 84264.4 us
2: Success
2: Function many_transfer.omp takes 94033.1 us
2: Success
2: Function many_transfer.Register takes 98098.9 us
2: Success
```

With HIP rocm 5.4.3
```
cmake -DCMAKE_CXX_COMPILER=clang++ -DENABLE_OFFLOAD=ON -DQMC_ENABLE_ROCM=ON -DQMC_MIXED_PRECISION=ON ..
make -j32 test_CUDA
ctest -R test_CUDA -VV
...
2: Function many_transfer.MallocHost first run takes 370376 us
2: Function many_transfer.MallocHost second run takes 366181 us
2: Success
2: Function many_transfer.omp takes 459822 us
2: Success
2: Function many_transfer.Register takes 458817 us
2: Success

```