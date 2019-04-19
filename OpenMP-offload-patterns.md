Example 1: Fusing two 'omp for' loops in one 'parallel' and compute a prefactor between. Need 'omp single' or 'omp master'
```
#pragma omp target teams distribute thread_limit(128)
for(int i=0; i<nw; i++)
{
  #pragma omp parallel
  {
    #pragma omp for reduction(+:sum)
    for(int j=0; j<nelec*2; j++)
    {
      sum += val[j];
    }
    #pragma omp master
    prefactor = 2.0 / sum;
    #pragma omp barrier
    #pragma omp for
    for(int j=0; j<nelec; j++)
    {
      cplx_a = std::complex<a>(val[j*2], val[j*2+1]);
    }
  }
}
```

Example 2: using 'omp taskloop' doing asynchronous offload computation. taskloop is an implicit taskgroup.
The synchronization is imposed on the Jastrows of one WF not all tasks.
```
#pragma omp parallel for
for(int i=0; i<nw; i++)
{
  #pragma omp taskloop default(shared)
  for(int j=0; j<n_components; j++)
  {
    WF[i]->Jastrows[j]->evaluate();
  }
}

Jastrow::evaluate()
{
  #pragma omp target nowait
  {
    // asynchronous offload to GPU and return immediately but wait at the end of implicit taskgroup.
  }
}

Jastrow2::evaluate()
{
  // some CPU code
}
```