DIR="/work/debug_nvvp/"

nsys profile -t cuda --cuda-graph-trace=node -o $DIR/%p.qdstrm ./a.out


#include <cuda_profiler_api.h>
cudaProfilerStart();
cudaProfilerStop();

ncu --set detailed --profile-from-start off -o kernel_prof -f ./a.out