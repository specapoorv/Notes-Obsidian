this is expalantaion of the code platforms/cpu.py

main component it has is CpuPlatform class
which is responsible for 

#### Data type Compatibility 
`supported dtypes`
it detects the specific CPU architecture (x86, ARM, PowerPC, or RISC-V) and determines which numerical formats can be used for inference.
It doesn't just guess; for example, on Apple Silicon (ARM/Darwin), it runs a system command (`sysctl`) to check if the hardware specifically supports `bfloat16` before claiming it can use it.

#### Memory Management 



!!! note "Older versions (< v[X])"
    In earlier versions of vLLM, manual configuration of `LD_PRELOAD` was required
    to enable TCMalloc and OpenMP optimizations.

    If you are following older guides, refer to the previous documentation.

#### Runtime Performance Optimization (Automatic)
Starting from vLLM v[X], CPU runtime performance optimizations are handled automatically.  
Manual configuration of `LD_PRELOAD` is no longer required for standard installations.
##### What vLLM Configures Automatically
- **Memory Allocation (TCMalloc)**  
  vLLM attempts to locate and preload `libtcmalloc` to reduce memory allocation overhead and fragmentation.  
  If available in the Python environment or system paths, it is applied automatically.
- **Parallelism (OpenMP)**  
  vLLM detects the appropriate OpenMP runtime:
  - `libiomp5` for x86 (Intel/AMD)
  - `libgomp` for ARM and PowerPC  
- **Thread Binding**  
  CPU thread affinity is configured automatically to reduce context switching and improve cache locality.

---

!!! note "Migration (from older versions)"
    If you previously configured `LD_PRELOAD` manually (e.g., in `.bashrc` or Dockerfiles),  
    these settings can now be safely removed in most cases.

---

##### Optional: Manual Overrides
you may still override the defaults if required.
Custom TCMalloc Path ->
```bash
export LD_PRELOAD="/path/to/your/libtcmalloc.so:$LD_PRELOAD"

