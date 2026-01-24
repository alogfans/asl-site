---
title: "Mooncake：开源后我们做了什么"
date: 2025-01-10T19:57:27+08:00
tags: ["mooncake"]
author: "Feng Ren"
draft: false
---

我们在 2024 年 11 月 28 日联合清华、月之暗面、阿里云、趋境（这个列表不完全）等面向全球开源了 Mooncake 项目，受到了圈内人士的广泛关注。截止到目前，Mooncake 已经取得了 2300 个 star，一些公司也主动和我们联系想共建社区，在此我代表项目组向各位的支持表示感谢。

在开源之后，Mooncake Transfer Engine 没有停止继续迭代的步伐。相比于初版，我们又做了什么呢？

## 初始化与元数据存储

原版的初始化阶段涉及 Transfer Engine 的两个函数：
```cpp
TransferEngine(std::shared_ptr<TransferMetadata> meta);
int init(const char *server_name, 
         const char *connectable_name,
         uint64_t rpc_port = 12345);
```
因此，用户需要先调用 `std::make_shared<TransferMetadata>` 创建一个新的 `TransferMetadata` 对象，然后作为参数传入 `TransferEngine` 的构造函数。然而，这个构造函数的唯一用途就是把 `TransferMetadata` 实例指针放入 `TransferEngine`  对象内，后续还需要调用 `init` 函数做本地实例的初始化处理。这样，用户就需要感知`TransferMetadata` 对象，且提高了代码赘余程度。

在优化提升后，初始化阶段的相关函数被简化为这样：
```cpp
TransferEngine();
int init(const std::string &metadata_conn_string,
         const std::string &local_server_name,
         const std::string &ip_or_host_name, 
         uint64_t rpc_port = 12345);
```
 `TransferEngine` 的构造函数不需要任何参数，而包括`TransferMetadata` 的创建以及本地实例的初始化操作均由新的 `init` 函数实现。
 - `metadata_conn_string` 表示元数据存储的连接地址。在刚发布 Transfer Engine 时，我们只提供了 etcd 的支持，而后续我们应用户需求（主要是 etcd C++客户端安装比较困难）添加了 Redis 和 HTTP 等元数据存储的支持。现在，用户只需要使用 `[proto]://[hostname]:[port]`这样的格式就可以选择连接到适当的元数据服务器。对于 etcd 元数据存储来说，还可以添加以逗号为分隔的服务器列表，实现集群化启动。
 - `local_server_name` 顾名思义是提供一个集群内唯一的实例（服务器）名称，它也是一个有效的 Segment Name，这样其他节点可以用这个名称定位到当前实例的内存。其实，同一机器甚至同一进程上可以启动多个  `TransferEngine`  实例，只要 `local_server_name` 名称不一样即可。
 - `ip_or_host_name` 和 `rpc_port` 的引入主要是为了解决 RDMA Transport 下节点两两交换元数据的问题。在 RDMA  网络中，两个 QP 要建立 RC 连接，就需要交换双方的 QP Num。为了保证时序关系，目前采用的是简单的基于 Socket 的互相传递（而不是用前面的元数据存储服务），这两个参数就是用于 listen 以及 connect 的。（有没有更好的处理方法？欢迎提出）

## 隐藏 Transport
在最初发布的版本中，用户需要先通过  `installOrGetTransport` 拿到一个 `Transport` 指针后才能调用 Batch Transfer 的相关接口，如 `submitTransfer` 等。

现在，Batch Transfer 的相关接口都由 `TransferEngine` 直接提供。也就是说，下列也是  `TransferEngine` 提供的方法：
```cpp
int allocateBatchID(size_t batch_size);
int freeBatchID(BatchID batch_id);
int submitTransfer(BatchID batch_id,
                   const std::vector<TransferRequest> &entries);
int getTransferStatus(BatchID batch_id, size_t task_id,
                      TransferStatus &status);
```
这样做的好处有两个方面。一方面，用户只需要使用  `TransferEngine`  类就能完成所有 API 的使用，不需要使用其他类，接口层次更加扁平化。另一方面，这也为按照 `TransferRequest` 参数自动选择最优  `Transport`  进行数据传输提供了可能。比如，对于 local to local 场景，可通过直接内存拷贝的 `Transport` 进行基于 DMA 的异步数据传递。

为了实现这一点，我们在 Transfer Engine 内部做出了下列调整：

1. **抽取拓扑管理模块。** 在初始版本中，拓扑管理模块内嵌在 RDMA Transport 中。现在我们实现了一个专门的类 `Topology`，用于维护 Segment Type（如 `cpu:0`）与设备之间的对应关系。实际上，这既可以从用户端输入 Topology Matrix 取得，现在也新增通过操作系统自动检测取得。因此，完全可以在   `TransferEngine`  类初始化之初就拿到完整的 拓扑状态，这样也为 `submitTransfer` 接口智能选取最佳网卡及协议提供了可能。我们同时将选择设备的逻辑也抽取到这个类中，以方便代码复用。
2. **`MultiTransport` 类。** 这个类的功能实现   `TransferEngine` 提供的 Batch Transfer 方法。相比于上一个版本，这个版本支持在一次 `submitTransfer` 调用中，分别使用不同的 Transport 对不同的 `TransferRequest` 分别进行处理。这样从接口上就能完全屏蔽掉对 Transport 的感知。

我们目前对外为测试目的暂时保留了 `installTransport` 接口，但在一般情况下，可在  `TransferEngine`  初始化期间确定要安装哪些 Transport。如安装了RDMA 网卡，则安装 RDMA Transport，否则安装 TCP Transport。

在此感谢 @doujiang24 的积极贡献：） 
