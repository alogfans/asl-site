---
title: "Mooncake Transfer Engine 发布啦！"
date: 2024-11-28T19:57:27+08:00
tags: ["mooncake"]
draft: false
---

遥想今年 6 月的时候章总带领 qry 发的那篇 [arXiv](https://arxiv.org/abs/2407.00079) <del>养活了多少科技公众号</del>。在此之后，我也参与到了伟大的 Mooncake 开源计划。如大家所见，今天（2024.11.28）我们已经正式面向全球开源了 [Mooncake](https://github.com/kvcache-ai/mooncake) 的核心组件 Transfer Engine。作为 9#AISoft 方面的技术负责人，我主要参与了 Transfer Engine 框架的设计及核心逻辑的实现工作，期间也认识了许多来自工业界的技术大佬。

本次开源除了我所在的 9#AISoft 外，还与 清华大学 MADSys 实验室、月之暗面、阿里云等单位的朋友们共同协作，在此感谢大家的投入，也期待未来能够更进一步交流合作。

## Mooncake 项目的简要介绍
Mooncake 架构的核心要义是 disaggregated。其实 disaggregated memory 不是一个非常新鲜的玩意，但是既然 KVCache 已经成了一个通行的优化手段，那么把 KV 数据当成一种「对象」或者说「文件」拿来复用也是一个自然的思路。进一步地，我们注意到 KVCache 的存储、管理和传输等层面可以形成单独的抽象，从而提高可复用性。

Mooncake 的架构如下图所示，其中传输引擎 Transfer Engine 部分现在已经在 GitHub 全球开源。除了 Transfer Engine 主体外，我们还提供了一个基于 Transfer Engine 实现的 P2P Store 库，支持在集群中的节点之间共享临时对象（例如，checkpoint 文件），同时避免了单台机器上的带宽饱和。此外，我们还修改了vLLM 并集成 Transfer Engine，通过高效利用 RDMA 设备，使得多机多卡 prefill-decode disaggregation 更加高效。未来，我们计划发布一个基于 Transfer Engine 实现的池化的 KVCache 系统，以实现更灵活的P/D解耦.

![](/images/components.png)

## Transfer Engine 提供了什么？

Mooncake 是非常典型的分离式架构，不同节点上的 Distributed KVCache Pool 需要通过高速网络进行连接，这样才能在 P/D 分离的场景下实现 TTFT 的降低同时避免 GPU 空转导致的浪费。为了实现这一高速传输的目标，RDMA 是目前最主流的版本答案，但是直接使用 RDMA Verbs 写程序相当繁琐且有不少暗坑容易踩进去，而 nccl 在动态的环境中又不够灵活高效。因此， Mooncake 设计了专门的性能传输引擎 Transfer Engine，用于整个系统数据平面的传输。

在设计上 Transfer Engine 支持通过 TCP、RDMA、基于 NVIDIA GPUDirect 的 RDMA 以及 NVMe over Fabric（NVMe-of）协议进行快速、可靠和灵活的数据传输。主要特点如下：

1. **支持多种介质**：在大模型推理期间，KVCache 数据可能位于本地 DRAM、本地 GPU VRAM、远程 DRAM、远程 GPU VRAM，甚至还可以是远程 NVMe 设备上的某个文件（作为二级存储）。对于不同介质，Transfer Engine 内部必然采用不同的传输方式（这里还包括链路选择等），从而取得最好的性能。比如，如果一次传输是本地 DRAM 到本地 DRAM，显然 `memcpy()` 才是最高效的方式；大块数据的跨设备传输会尽量让多张网卡同时工作，提高聚合带宽；根据介质的硬件拓扑信息选择恰当的传输链路，减小 NUMA 对传输带宽的影响等。

2. **提供统一抽象**：Transfer Engine 提供 Segment 和 BatchTransfer 两个核心抽象对用户屏蔽了传输的相关细节（以 RDMA 为例，用户不再需要关心 QP 元数据交换等乱七八糟的细节了）。`Segment` 代表一段可被远程读写的连续地址空间（可以是 DRAM 或 VRAM 提供的非持久化存储，也可以是 NVMeof 提供的持久化存储）。`BatchTransfer` 封装了操作请求，负责将一个 Segment 中非连续的一组数据空间的数据和另外一组 Segment 的对应空间进行数据同步，支持 Read/Write 两种方向。可以参考 `transfer_engine_bench.cpp` 实现一个自己的应用。

3. **性能表现佳**：与分布式 PyTorch 使用的 gloo 和TCP 相比，Transfer Engine 具有最低的I/O延迟。在 4×200 Gbps 和 8×400 Gbps RoCE 网络中，Transfer Engine 处理相当于 LLaMA3-70B 模型 128k tokens 生成的 KVCache 大小的 40GB 数据时，能够提供高达 87 GB/s 和 190 GB/s 的带宽，相比 TCP 协议快约 2.4 倍和 4.6 倍。

## 示例应用
虽然 Transfer Engine 的设计初衷是支撑后续即将开源的多级 KVCache 缓存的实现，但是它其实也可以作为一个独立的通讯库在各种其它场景下使用。以下是两个简单的例子：

### vLLM 集成
为了优化 LLM 推理，vLLM 社区正在努力支持分解预填充（PR 8498）。该功能允许在不同进程中分离预填充阶段和解码阶段。我们基于 Transfer Engine 实现了 vLLM 集成，支持节点间的 KVCache 传输。通过支持拓扑感知路径选择（Topology Aware Path Selection）和多卡带宽聚合（multi-card bandwidth aggregation），使用传输引擎的 vLLM 的 TTFT 比传统的基于 TCP 的传输低 33%。未来，我们计划在 Transfer Engine 的基础上构建 完整的 Mooncake Store 系统，并通过 GPUDirect RDMA 和零拷贝进一步提高 TTFT。
### P2P Store
我们在 Transfer Engine 的基础上用 Go 语言实现了 P2P Store（所以还附带了一个 Transfer Engine 的 Go 接口），支持在集群中的 peer 节点之间共享临时对象。比方说，在集群内分发一个 checkpoint 文件，集群中的节点会倾向从集群内其他拿到副本的节点（而不是原始文件所在的节点）处拿一个新的副本，这样可以避免单节点的带宽饱和问题。

## Transfer Engine 的拓扑感知路径选择功能
现代推理服务器通常由多个CPU插槽、DRAM、GPU和RDMA NIC设备组成。尽管从技术上讲，使用任何RDMA NIC将数据从本地DRAM或VRAM传输到远程位置是可能的，但这些传输可能会受到Ultra Path Interconnect (UPI)或PCIe交换机带宽限制的制约。为了克服这些限制，Transfer Engine 实现了拓扑感知路径选择算法。在处理请求之前，每个服务器生成一个拓扑矩阵（Topology Matrix）并将其广播到整个集群。拓扑矩阵将网络接口卡（NIC）分类为各种类型的内存的“首选”和“次要”列表，这些类型在内存注册时指定。在正常情况下，选择首选列表中的NIC进行传输，便于在本地NUMA或仅通过本地PCIe交换机进行GPU Direct RDMA操作。在出现故障的情况下，两个列表中的所有NIC都可能被使用。上述过程包括根据内存地址识别适当的本地和目标NIC，建立连接，并执行数据传输。
 
![](/images/topology-matrix.png)

例如，如图所示，要将数据从本地节点分配给 `cpu:0` 的缓冲区 `0` 传输到目标节点分配给`cpu:1`的缓冲区`1`，引擎首先使用本地服务器的拓扑矩阵识别`cpu:0`的首选NIC，并选择一个，如`mlx5_1`，作为本地NIC。同样，根据目标内存地址选择目标NIC，如`mlx5_3`。这种设置允许建立从位于本地节点的`mlx5_1`网卡到位于目标节点的`mlx5_3`网卡的RDMA连接，以执行RDMA读写操作。

为了进一步最大化带宽利用率，如果单个请求的传输长度超过16KB，则其内部被划分为多个切片。每个切片可能使用不同的路径，使所有RDMA NIC能够协同工作。
