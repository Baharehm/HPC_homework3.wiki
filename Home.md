      # Done
* Benchmark for GPU stencil (High system memory utilization)
* Wrote a simple code to check the nvprof numbers:

Kernel :
```c++
s_data[ty][tx] = g_input[in_idx];
__syncthreads();
g_output[in_idx] = s_data[ty][tx] * 1.3;
```

Reads from global to shared, writes from shared to global. Thread block size is 16x16, data is single precision float.

Nvprof results, if both input and output are allocated with MallocManaged (unified memory):

     Metric Name                        Metric Description                    Avg
    Device "Tesla K40c (0)"
    Kernel: kernel(float*, float*, int, int)
      local_load_transactions          Local Load Transactions            0
      local_store_transactions         Local Store Transactions           0
      shared_load_transactions         Shared Load Transactions           8
      shared_store_transactions        Shared Store Transactions          8
      gld_transactions                 Global Load Transactions           8
      gst_transactions                 Global Store Transactions          8
      sysmem_read_transactions         System Memory Read Transactions    32
      sysmem_write_transactions        System Memory Write Transactions   34
      tex_cache_transactions           Texture Cache Transactions         0
      dram_read_transactions           Device Memory Read Transactions    0
      dram_write_transactions          Device Memory Write Transactions   0
      l2_read_transactions             L2 Read Transactions               78
      l2_write_transactions            L2 Write Transactions              42

Nvprof results, if input and output are allocated with cudaMalloc, input is copied from host to device.

     Metric Name                        Metric Description                    Avg
    Device "Tesla K40c (0)"
    Kernel: kernel(float*, float*, int, int)

     Metric Name                        Metric Description                    Avg
    Device "Tesla K40c (0)"
    Kernel: kernel(float*, float*, int, int)
      local_load_transactions          Local Load Transactions            0
      local_store_transactions         Local Store Transactions           0
      shared_load_transactions         Shared Load Transactions           8
      shared_store_transactions        Shared Store Transactions          8
      gld_transactions                 Global Load Transactions           8
      gst_transactions                 Global Store Transactions          8
      sysmem_read_transactions         System Memory Read Transactions    32
      sysmem_write_transactions        System Memory Write Transactions   34
      tex_cache_transactions           Texture Cache Transactions         0
      dram_read_transactions           Device Memory Read Transactions    0
      dram_write_transactions          Device Memory Write Transactions   42
      l2_read_transactions             L2 Read Transactions               60
      l2_write_transactions            L2 Write Transactions              42

(Good schematic of memory hierarchy : http://docs.nvidia.com/nsight-visual-studio-edition/4.0/Nsight_Visual_Studio_Edition_User_Guide.htm#Analysis/Report/CudaExperiments/KernelLevel/MemoryStatistics.htm%3FTocPath%3DAnalysis%20Tools%7CCUDA%20Experiments%7CKernel-Level%20Experiments%7CMemory%20Statistics%7C_____0)
# TODO
* Figure out System vs Device memory on GPU
* Obtain results for GPU code without unified memory 
* Vectorize cpu code