# Slow cudaMemcpyAsync from pinned memory
https://github.com/ye-luo/miniqmc/blob/16b3b55e16663a68262b679c295c770cdd4c977c/src/Platforms/tests/CUDA/many_transfer.MallocHost.cpp#L35
With CUDA
```
2: Function many_transfer.MallocHost takes 84230.1 us
2: Success
2: Function many_transfer.omp takes 93042.2 us
2: Success
2: Function many_transfer.Register takes 93443.1 us
2: Success
```

With HIP rocm 5.4.3
```
2: Function many_transfer.MallocHost takes 370621 us
2: Success
2: Function many_transfer.omp takes 460287 us
2: Success
2: Function many_transfer.Register takes 460589 us
2: Success
```