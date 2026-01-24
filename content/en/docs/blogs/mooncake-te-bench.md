---
title: "关于 Transfer Engine 自带的测试程序"
date: 2025-08-19T19:57:27+08:00
tags: ["mooncake"]
draft: false
---

## 背景
众所周知，Mooncake 的数据传输底座是 Transfer Engine（Mooncake TE）。我们注意到 Mooncake TE 通过SGLang 这辆快车正在被更加广泛的应用在了很多不同的场景和厂商，也收到来自用户的不少反馈意见。这些反馈主要集中在如何在各种奇奇怪怪的平台下解决奇奇怪怪的功能性问题（即让它跑起来），但也有一些在讨论 Mooncake TE 的性能调优问题。

话说过来，我在 Mooncake TE 随手写了一个 Benchmark 程序（位于 `mooncake-transfer-engine/example` 目录下）。这个 Benchmark 的初始目的在于：
1. 通过一个真实例子，告诉大家怎么使用 Mooncake TE 的 API（实际情况：并没有，大家都在用 Python 接口）；
2. 验证 Mooncake TE 能不能在自己的环境中使用；
3. 让我验证一下自己写的新 Patch 对性能的影响如何，但可测试的平台很有限（捂脸）

> **小提醒：** 这个测试程序其实更像是顶会论文里常见的 micro-benchmark —— 主要是为了验证想法和原型效果，因此容易让人产生一些误解（再次捂脸🤦）。所以大家在参考结果时，请带着“原型实验”的心态来看。我们已经抓紧在改了。

正因为这个测试程序的参数选定说明不是很充分，因此在知乎 @洋哥 的测试下，即便是网络的专家也会疑惑为啥 Mooncake TE 好大的名声居然离谱到，在用它自己的 benchmark 的前提下，连 100MB 这样大的 message size 都跑不满带宽。章总在[知乎](https://zhuanlan.zhihu.com/p/1939988652114580803) 已经发了一篇文章澄清了潜在的误解，我在这里进一步补充 Mooncake TE Bench 的正确使用姿势。

## 怎么用 Bench
在目前的 Mooncake TE Bench 中，需要一对测试进程参与，其中一个是目标端（Target），需要先启动；另一个是发起端（Initiator），需要后启动。在我们的澄清文中，测试命令是这样的：

- 目标端：
```
./transfer_engine_bench --mode=target --auto_discovery --metadata_server=P2PHANDSHAKE
```

- 发送端（其中 `segment_id` 的值为目标端 IP:RPC 端口，RPC 端口是动态分配的，需要从目标端的输出中查找，范围在 15000-20000 之间）：
```
./transfer_engine_bench --mode=initiator --auto_discovery \
    --metadata_server=P2PHANDSHAKE --segment_id=node050:15428
```

测试完毕后，发送端能展示所测得的带宽（以 GB/s 为单位）。上面的测试会使用到本机所有安装的网卡，如果要测试单卡的最大能力，请将上面命令中的 `--auto_discovery` 替换为 `--device_name=mlx_XXXX`。

## 测试流程
1. 在目标端启动期间，它会为每个 NUMA 节点分配一块大小为 1GB 的 DRAM 空间（可用 `--buffer_size` 调节），并通过 `registerBuffer` 使之能被发送端存取。目标端之后处于无限等待状态。
2. 在发送端启动期间，它同样会为每个 NUMA 节点分配一块大小为 1GB 的 DRAM 空间（可用 `--buffer_size` 调节），同样需要调用 `registerBuffer` 过程。这样，Mooncake TE 的 `submitTransfer` 方法才可将数据从本地 DRAM 空间迁移到远程 DRAM 空间（或者相反）。
3. 发送端会启动若干个前台线程（由 `--threads` 配置，默认值 12），这些线程均匀地 Pin 到不同 NUMA 节点上，并且确保使用相同 NUMA 节点的本地/远程内存。接着，每个线程循环执行下列操作：

    1. 调用 `allocateBatchId` 方法分配一个新 Batch（Batch 容量由 `--batch_size` 定义，默认值为 128），并填充满 Requests
    2. Batch 的所有 Request 采用下列参数：
        1. 确保本地/远程地址均不重叠交叉；
        2. 每个 Request 的长度统一为 `--block_size=65536`，注意这不是 Mooncake 底层的数据传输粒度（后文会细讲）；
        3. 操作类型为读（`--operation=read`，数据从远程到本地）或写（`--operation=write`，数据从本地到远程）
    3. 调用 `submitTransfer` 一次性将上述 Requests 推入 Mooncake TE
    4. 轮询调用 `getTransferStatus`，直到这些 Requests 都取得了传输完成的结果（注意，不是一个 Request 处理完毕就立即提交新的 Request）
    5. 调用 `freeBatchId` 回收 Batch 资源，进入下一个循环
4. 用户设定的测试时间（`--duration=10`）结束后，停止压力测试并汇总输出结果

## 高级调优参数
在我用过的机器（常规单网卡服务器、阿里云 GPU 服务器、某创投机构资助 H800 算力机）上，默认参数都能够取得最大的带宽数据，基本做到满血运行。但是总有一些奇怪环境下无论怎么调前面的参数都取不到最佳性能。在这里我们列出几个可能有用的高级调优参数。目前这些参数是使用环境变量传入 Mooncake 的，因此如果发现这些参数有用，在真实运行（包括 SGLang/vLLM 集成）期间配置环境变量同样有效。
1. `MC_SLICE_SIZE`：Mooncake TE 对请求的切分粒度。在 Mooncake 的当前主线版本中，为了实现多网卡池化和负载均衡，我们实现了一个切片的功能：即将请求均衡地分发到所有网卡，我们会将较大的请求以 64KB （可通过 `MC_SLICE_SIZE`环境变量配置，默认值65536）的细粒度切分，并分别构造 Work Request 发送到不同的网卡硬件。不过，这样会导致如果用户提交的请求普遍较大，过细的划分反而会让性能更受到 CPU 的限制（因为 CPU 需要对每个 Slice 分别进行处理）。在这种情况下，把这个值调大可能是有用的。

2. 其他参数参考 Mooncake TE 的设计 & API 文档。

## 为什么需要在多个前台线程才能获得满血性能？

首先我们在开发下一代 Mooncake TE 的时候就注意到当前版本对 CPU 资源的占用偏高的问题，这是导致需要前后台线程才能获得满血性能的根本原因。不过对这个问题的优化很大程度上需要依靠重构 Mooncake TE 实现，因此感谢洋哥抛出这个问题，我们也会在后续的大版本更新中引入新的优化（目前已经做了一些）。

为了具体论述这个问题，需要说明一下 TE 通过 `submitTransfer` 发出数据传输请求期间的执行逻辑。这个过程大致是这样的：

1. 用户线程接收到传入的 Request，按 `MC_SLICE_SIZE` 粒度切分成若干个 Slice，并通过查询本地缓存的元数据（元数据包括 Buffer 信息和 Topology 信息），并对每个 Slice 分别确定
    1. 本地和远端内存区域所属的 `location`（如 `cpu:0` 等）
    2. 依据上步获得的本地 `location`，查询拓扑信息，选择一对合适的网卡
    3. 将 Slice 推到上步获得本地网卡对应的异步线程

> 附注：现有 Mooncake TE 采取的是每个本地网卡独立维护异步线程的模式，这导致在一次 submitTransfer 调用中，重试传输不可更换本地网卡。如果某张网卡对外的所有连接出现问题，这将会导致传输失败。同时，在 8 卡环境中需要 8 的倍数个异步线程。另外，选网卡的过程必须在用户线程同步执行。

2. 异步线程被唤醒，将 Slice 转换成 RDMA 可识别的 Work Request，并在 Send Queue 有空闲时传入硬件。
3. 如果传输失败，受限于现在的设计，只能变更远程网卡，再推入异步线程重复 2 操作，直到多次操作失败。

因此，一旦访问请求较小及 `MC_SLICE_SIZE` 粒度过细时，软件开销（主要体现在找网卡阶段，尽管我们已经在本地进行了远端元数据缓存，但仍然涉及到并发操作）会更加显著。特别是 `MC_SLICE_SIZE` 参数的调节是有点微妙的。如果设置太大，那么就难以实现多卡带宽聚合（单次传输只用一张卡）；如果设置太小，会提高软件开销。这需要通过结合应用负载不断实验得到。

从“添加前台线程”实现带宽满血的现象可以看出来，其实性能瓶颈不在后端线程。事实上，下一代 Mooncake TE 提供了单一后端线程处理所有 RDMA 网卡的能力，只需要4个线程就能在 200Gbps *8 网络中取得180GB/s。前端的瓶颈更多地体现在单一前端线程喂请求不饱和上。除了 `MC_SLICE_SIZE` 之外，更重要的是测试方案的选定。

- 首先，在 Batch Transfer 模式下，一整个批次的结束取决于最慢的一个请求，相比于多线程模式，单线程模式下后端线程/网卡的空闲几率其实是更大的，这一点在 `--batch_size` 更高时会更加严重。这个参数的默认值为 128 确实偏高（主要是因为早期我们重点测试 4KB 性能，要在这种情况下吃满需要较大的深度）。而对于较大的 `block_size`，实际上过深的 `batch_size` 反而会导致一些 Slice 数量显著超出 RDMA QP 的发送队列大小，为了防止队列爆仓，不得不等待前面任务执行完毕后才能推进后续任务，从而延长整体的请求等待时间。

- 其次如前所述，若 `MC_SLICE_SIZE` 粒度过细，或者 CPU 主频较低时，单一前端线程的供给能力可能受限。这其实涉及到我们早期的一个设计权衡。如果将其中的部分换季移到后端线程，则后端线程更容易成为性能瓶颈，这对整体性能的影响更大，某些情况下甚至限制了最高聚合带宽。

## 使用其他测试工具
大家关注 Mooncake 的应该知道，NIXL 正式支持 Mooncake Backend，这个 Backend 适配模块同样由作者本人完成。NIXL 的官方测试工具 NIXL Bench 更像是一个正式的性能测试工具，也适合用来做对比测试。章总的文章贴上了我近日实施的测试结果，证明 Mooncake 相比于 UCX 的性能优势（小彩蛋：在发 Mooncake Support PR 时，我曾经贴过当时 Mooncake 和 UCX Backend 的性能对比结果，Mooncake 遥遥领先）。

不过，碎碎念一点：NIXL Bench 居然没有 NUMA binding，这导致其测量聚合带宽有点问题（大概只有满血的一半），而且我不知道为什么多线程 Block Size 大的场景下容易跑不出数据（确认是 Bench 框架的问题）。

大家可以按照下面的步骤自行尝试：
1. 获得 Mooncake，构建 `libtransfer_engine.so` 并安装到系统。这与常规的构建过程类似，但需要在 cmake 期间添加 `-DBUILD_SHARED_LIBS=ON` 配置项。编译好后执行 `make install` 安装。
2. 编译安装 NIXL & NIXL Bench，参考官方标准。
3. 在 NIXL 安装目录的 plugins 目录下，查看是否有 `Mooncake.so` 文件。
4. 在两台服务器上分别运行下面命令，`backend` 可设置为 `UCX` 或 `Mooncake`。
```
numactl -m0 -N0 ./nixlbench --etcd-endpoints http://node050:2838 --backend UCX \
     [--start_batch_size=XXX] [--num_threads=YYY]
```

## 画个饼：Mooncake TE 的未来发展计划
先说明一下 Mooncake TE 的两个版本：
- Mooncake TE 主线：在 GitHub kvcache.ai/Mooncake 下，这一版本尽管有一些已知的功能限制，但为了避免对生产环境产生影响，整体架构已基本冻结（即后续我们会在这个分支下修 bug）。
- Mooncake TENT（CodeName V1）：目前在我的 GitHub 仓库 alogfans/Mooncake （v1.0-beta）分支下，我现在正在对 Mooncake TE 进行架构重新设计，尝试以一种更优雅的方式解决现有版本在应用过程中暴露出来的问题。这个版本预计在一两个月后能合入主线，并逐步替换掉现有的版本（当然过渡期也许不短）。
因此，其实社区里提到的很多限制（比如 NVLink 支持的局限性，还有前面提到的 CPU 开销大等问题）都是由于 Mooncake TE 主线架构的局限性引发的，我们会在未来的版本予以解决。


> 🐮 如有关于 Mooncake TE 的技术问题，欢迎邮件交流（renfeng DOT chn AT outlook DOT com）。
