---
title: "NVLink 传输导引"
date: 2025-06-28T15:57:27+08:00
tags: ["mooncake"]
draft: false
---

[SGLang 团队](https://lmsys.org/blog/2025-06-16-gb200-part-1/) 近期宣布在 GB200 NVL72 上成功运行 DeepSeek。据他们的报告，“SGLang 在 GB200 NVL72 上进行解码时，每个 GPU 的速度达到每秒 7,583 个 token，是 H100 的 2.7 倍。”

作为 SGLang 默认使用的 P/D 分离传输引擎，Transfer Engine 采用与 DeepEP 类似的技术来支持跨机 NVLink。这篇文章将揭秘我们是怎么实现 NVLink 支持的。

## NVLink 概述

NVLink 是 NVIDIA 平台下实现 GPU 之间直接高速互连的接口。第四代 NVLink（H200）连接主机和加速处理器的速度高达每秒 900GB/s。这是传统 x86 服务器的互连通道——PCIe 5.0 带宽的 7 倍多。

借助单独的 NVLink 交换机，NVLink 不仅可实现机内多张网卡的高速互连，也可实现跨机多张网卡的高速互连。

![Source: [2]](/images/NVIDIA-DGX-A100-Block-Diagram.webp)

## 如何实现机内 NVLink 传输？

### 场景 1：在相同进程（Process）内，把数据将从 GPU x 显存移动到 GPU y 显存

这种场景下，只需要调用常规的 `cudaMemcpy[Async]` 接口即可。事实上，CUDA Runtime 能依据源端和目标端的内存地址空间映射信息，智能地通过机内 NVLink 链路实现数据高速传输。

### 场景 2：实现进程间的数据传递，数据将从 GPU x 显存移动到 GPU y 显存。

这种场景虽然也可以用到 NVLink 链路，但由于不同进程的地址空间不同，因此不能简单使用 `cudaMemcpy[Async]` 接口。类似于 POSIX 共享内存机制，CUDA 也提供了相应的 IPC 接口。我们可以依据[官方样例程序](https://github.com/NVIDIA/cuda-samples/blob/master/Samples/0_Introduction/simpleIPC/simpleIPC.cu)写一个更简单的样例。

> 注意：下面的代码片段省略了必要的错误处理逻辑。

```cpp
// 进程 A
int gpu_id = 0;
void *ptr_a;
cudaIpcMemHandle_t handle;
cudaSetDevice(gpu_id);
cudaMalloc(&ptr_a, DATA_SIZE);
cudaIpcGetMemHandle(&handle, ptr_a);

// 将 handle 序列化后通过带外方式发送到进程 B

// 进程 B
void *ptr_b;
cudaIpcOpenMemHandle(&ptr_b, &handle, cudaIpcMemLazyEnablePeerAccess);
```

经过上述流程后，进程 B 的指针 `ptr_b` 指向的物理地址与进程 A 的指针 `ptr_a` 指向的物理地址相同。这意味着两个进程实际上共享了同一块物理内存，只是在各自进程内有不同的虚拟地址映射。在后续的数据传递过程中，可以继续使用熟悉的 `cudaMemcpy[Async]` 接口。无论是源端还是目标端，都可以通过相应的指针来实现数据的复制和传输。例如，进程 A 可以将数据写入 `ptr_a` 指向的内存，然后进程 B 通过 `ptr_b` 指针读取该数据，实现跨进程的数据共享和交互。

那么，在支持跨机 NVLink 的环境中，上面这种方式是否可行呢？结果是，`cudaIpcOpenMemHandle` 会报告错误并拒绝执行，错误类型是 `Invalid Argument`。这表明 `cudaIpcMemHandle_t` 类型只在同一主机上有效。

## 实现跨机 NVLink 传输的尝试
先说我们为什么不用 NCCL 或 NVSHMEM 等框架实现跨机 NVLink 传输。
- 作为基础组件，从用户的角度看需要尽可能减少外部模块的依赖，以降低编译和使用门槛。例如，我们一开始使用 etcd 作为元数据管理方案，但现在逐渐转变为维护更容易的点对点建联方案。
- 我们相信 CUDA 肯定有 API 能直接实现这项功能，包括 NCCL 或 NVSHMEM 也是在 API 上进行了简单的封装。

问题的转机出现在翻阅 NCCL 源代码上。对于跨机 NVLink 传输，NVIDIA 使用了一个名词“Multi-Node NVLink”即[MNNVL](https://docs.nvidia.com/multi-node-nvlink-systems/index.html)。同时，我们在 NCCL 源码上找到了 [`mnnvl.cc`](https://github.com/NVIDIA/nccl/blob/72d2432094d6ae36abd6e511c3a16a2d052dbf94/src/mnnvl.cc)。因此，可以这个文件为实现参考编写 MNNVL Transport。

用到的函数主要以 `cuMem` 开头，基本汇集在[这个](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__VA.html#group__CUDA__VA)文档里。但实话说该文档写的不清楚，且没有样例 :(

下面结合 [MNNVL Transport](https://github.com/kvcache-ai/Mooncake/blob/main/mooncake-transfer-engine/src/transport/nvlink_transport/nvlink_transport.cpp) 讲一下我们的实现原理。

首先是分配内存。与上一小节的 IPC 方式可直接使用 `cudaMalloc()` 不同，我们必须使用物理页分配，即必须使用专用的分配函数。在一定程度上，这会提高应用接入的难度，后面会讲。
```cpp
void *NvlinkTransport::allocatePinnedLocalMemory(size_t size) {
    size_t granularity = 0;
    CUdevice currentDev;
    CUmemAllocationProp prop = {};
    CUmemGenericAllocationHandle handle;
    void *ptr = nullptr;
    int cudaDev;
    int flag = 0;
    cudaGetDevice(&cudaDev);
    cuDeviceGet(&currentDev, cudaDev);
    prop.type = CU_MEM_ALLOCATION_TYPE_PINNED;
    prop.location.type = CU_MEM_LOCATION_TYPE_DEVICE;
    prop.requestedHandleTypes = CU_MEM_HANDLE_TYPE_FABRIC;
    prop.location.id = currentDev;
    cuDeviceGetAttribute(
        &flag, CU_DEVICE_ATTRIBUTE_GPU_DIRECT_RDMA_WITH_CUDA_VMM_SUPPORTED,
        currentDev);
    if (flag) prop.allocFlags.gpuDirectRDMACapable = 1;
    cuMemGetAllocationGranularity(&granularity, &prop,
                                  CU_MEM_ALLOC_GRANULARITY_MINIMUM);
    size = (size + granularity - 1) & ~(granularity - 1);
    if (size == 0) size = granularity;
    cuMemCreate(&handle, size, &prop, 0);
    cuMemAddressReserve((CUdeviceptr *)&ptr, size, granularity, 0, 0);
    cuMemMap((CUdeviceptr)ptr, size, 0, handle, 0);
    int device_count;
    cudaGetDeviceCount(&device_count);
    CUmemAccessDesc accessDesc[device_count];
    for (int idx = 0; idx < device_count; ++idx) {
        accessDesc[idx].location.type = CU_MEM_LOCATION_TYPE_DEVICE;
        accessDesc[idx].location.id = idx;
        accessDesc[idx].flags = CU_MEM_ACCESS_FLAGS_PROT_READWRITE;
    }
    cuMemSetAccess((CUdeviceptr)ptr, size, accessDesc, device_count);
    return ptr;
}
```
分配内存的时候，我们踩了很多坑，有一个处理不好都会导致跑不起来。
1. CUDA 版本要大于 108，否则就编译不起来；
1. 硬件平台需要支持且实际部署好 MNNVL。实际上，我们后续会创建一个 `FABRIC` 类型的 Handle 实现跨机映射。
1. 分配的空间大小 `size` 必须是 `granularity` 的整数倍，可以理解为若干个完整的页面。
1. 不要尝试直接使用 `cudaMalloc` 分配内存，否则 cuMemAddressReserve 也会报错误无法执行。
1. 在完成分配、地址空间保留和映射后，别忘记设置内存的读写权限（使用 `cuMemSetAccess` API）。这里要切记，需要为每一个可用的 `device id` 分别开启权限，而不仅仅是这段内存所在的 设备（即上面代码的 `cudaDev` 变量）。如果没有恰当设置权限，会导致最终的 `cudaMemcpy` 执行失败，而其余代码执行完全正常。


在完成内存分配之后，我们进入内存注册环节（或者说导出句柄）。
```cpp
CUmemGenericAllocationHandle handle;
cuMemRetainAllocationHandle(&handle, addr);
CUmemFabricHandle export_handle;
result = cuMemExportToShareableHandle(&export_handle, handle,
                                      CU_MEM_HANDLE_TYPE_FABRIC, 0);
```
完成这一阶段，可将 `export_handle` 序列化并导出到对方进程。
对端获取到 `export_handle` 后可继续映射：
```cpp
cuMemImportFromShareableHandle(
    &handle, &export_handle, CU_MEM_HANDLE_TYPE_FABRIC);
cuMemAddressReserve((CUdeviceptr *)&shm_addr, entry.length, 0, 0, 0);
cuMemMap((CUdeviceptr)shm_addr, entry.length, 0, handle, 0);
int device_count;
cudaGetDeviceCount(&device_count);
CUmemAccessDesc accessDesc[device_count];
for (int device_id = 0; device_id < device_count; ++device_id) {
    accessDesc[device_id].location.type = CU_MEM_LOCATION_TYPE_DEVICE;
    accessDesc[device_id].location.id = device_id;
    accessDesc[device_id].flags = CU_MEM_ACCESS_FLAGS_PROT_READWRITE;
}
cuMemSetAccess((CUdeviceptr)shm_addr, entry.length,
               accessDesc, device_count);
```
这里同样需切记设置访问权限，如同前面分配内存阶段。可以看出，该过程和 IPC 共享内存方式是相似的。之后，可将 `shm_addr` 作为源端或目标端，使用 `cudaMemcpy` 进行内存数据（跨机）传输了。

```cpp
if (slice->opcode == TransferRequest::READ)
    err = cudaMemcpy(slice->source_addr, (void *)slice->local.dest_addr,
                     slice->length, cudaMemcpyDefault);
else
    err = cudaMemcpy((void *)slice->local.dest_addr, slice->source_addr,
                     slice->length, cudaMemcpyDefault);
if (err != cudaSuccess)
    slice->markFailed();
else
    slice->markSuccess();
```

传输完毕，双方都需要执行下面步骤 unmap memory：
```cpp
cuMemUnmap((CUdeviceptr)ptr, size);
cuMemAddressFree((CUdeviceptr)ptr, size);
cuMemRelease(handle);
```

## 应用对接
如前所述，`cuMem` 系列接口相比 IPC 方式，需要使用自定义分配函数而不是 `cudaMalloc`。所以，如何实现 SGLang 等应用的对接呢？我们实际上是使用 PyTorch 的[CUDAPluggableAllocator 特性](https://docs.pytorch.org/docs/stable/generated/torch.cuda.CUDAPluggableAllocator.html)，它能自定义一些变量的分配方式。

为此，我们对 Transfer Engine 代码进行了补充，具体而言，实现了一个专用的分配器 [nvlink_allocator](https://github.com/kvcache-ai/Mooncake/blob/main/mooncake-transfer-engine/nvlink-allocator/nvlink_allocator.cpp)，其实现逻辑与前面所述的等同。在构建 Transfer Engine 期间，它将编译成一个独立的动态库，并随 Python Wheel 一起打包。Python 接口层还加入了 `NVLinkAllocator` 类，能自动查找并装载动态库，透明地实现满足 MNNVL 传输的分配。

---

最后感谢社区的贡献。同时，我在翻代码提交历史时惊现高中校友 fzyzcjy（尽管我不认识，但昵称出卖了他），哈哈~

## 参考资料
1. https://blogs.nvidia.cn/blog/what-is-nvidia-nvlink/
2. https://www.microway.com/hpc-tech-tips/dgx-a100-review-throughput-and-hardware-summary/
