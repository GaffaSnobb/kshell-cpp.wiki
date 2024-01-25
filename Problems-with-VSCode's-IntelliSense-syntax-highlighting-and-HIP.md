I had the problem where certain HIP-specific methods, functions and keywords were not properly syntax highlighted even though the correct compiler path and include paths were supplied to VSCode. `hipcc` successfully compiled the program and I could run it just fine, but VSCode refused to acknowledge (red squiggly lines beneath) `__global__` and `hipGetDeviceProperties` to mention a few. It should be sufficient to include the `#include <hip/hip_runtime.h>` header, so I took a look in the header, got re-directed to the `hip_runtime_api.h` header and found out that the declaration and definition of `hipGetDeviceProperties` was "locked behind" a preprocessor directive:

```c++
#if defined(__HIP_PLATFORM_AMD__) && !defined(__HIP_PLATFORM_NVIDIA__)
```

Simply adding `#define __HIP_PLATFORM_AMD__` to the very beginning of my program file, before any headers are included, made the code accessible to IntelliSense and everything is now nice and defined!

```c++
#define __HIP_PLATFORM_AMD__
#include <hip/hip_runtime.h>

__device__ void dummy_kernel(char* in, char* out){}

int main()
{
    hipDeviceProp_t devProp;
    hipError_t err = hipGetDeviceProperties(&devProp, 0);
    return 0;
}
```