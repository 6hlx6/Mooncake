# TE/TENT 公共框架（18 项）

本文对照上游 `kvcache-ai/Mooncake` 在 2026-11-04 至 2026-11-24（上海时间）合入的 18 个公共框架 PR，说明每一项改了什么、解决什么问题。依据是这些 PR 的合入记录和 diff，不是本仓库当前 `main` 的源码。本仓库 `main` 停在 2026-09-28，尚不包含这 18 个合入。

这 18 项落在注册、元数据、提交完成、超时和批量提交上。其中 12 项修的是合入后就会碰到的错误路径；`#5166`、`#5415`、`#5470`、`#5680` 是要调用或打开配置才改变行为的新入口。`#5373` 只改测试断言。

## 总览

| PR | 合入（上海时间） | 引擎 | 解决的问题 |
|---|---|---|---|
| [#4042](https://github.com/kvcache-ai/Mooncake/pull/4042) | 2026-11-04 17:48:40 | classic TE | Redis 元数据一旦断连就永久不可用 |
| [#5233](https://github.com/kvcache-ai/Mooncake/pull/5233) | 2026-11-05 11:05:18 | TENT | 批量注册把同一区间登记两次，随后过早注销 |
| [#5237](https://github.com/kvcache-ai/Mooncake/pull/5237) | 2026-11-05 11:34:37 | TENT | 空配置指针在构造或平台探测时被解引用 |
| [#5240](https://github.com/kvcache-ai/Mooncake/pull/5240) | 2026-11-05 19:25:47 | TENT | 进程内第二次 metrics 初始化静默覆盖另一套配置 |
| [#5335](https://github.com/kvcache-ai/Mooncake/pull/5335) | 2026-11-09 11:50:59 | TENT | io_uring staging 拷贝失败仍把传输报成功 |
| [#5373](https://github.com/kvcache-ai/Mooncake/pull/5373) | 2026-11-10 19:57:07 | classic TE 测试 | TCP 测试把合法的延迟释放当成失败 |
| [#5253](https://github.com/kvcache-ai/Mooncake/pull/5253) | 2026-11-11 18:07:19 | TENT | 进程重启或地址复用后，TCP 数据 RPC 打到陈旧内存 |
| [#5278](https://github.com/kvcache-ai/Mooncake/pull/5278) | 2026-11-12 12:57:07 | classic TE | 源地址未注册时看不出是没覆盖还是网卡不活动，回滚也没有日志 |
| [#5415](https://github.com/kvcache-ai/Mooncake/pull/5415) | 2026-11-13 11:32:27 | TENT | 没有统一的阻塞等待入口来处理终态、超时和取消 |
| [#5166](https://github.com/kvcache-ai/Mooncake/pull/5166) | 2026-11-16 10:41:05 | classic TE | 异步批次完成只能忙轮询 `getBatchTransferStatus` |
| [#5326](https://github.com/kvcache-ai/Mooncake/pull/5326) | 2026-11-16 14:59:20 | TENT | 共享配额锁在持锁进程退出后永久阻塞 |
| [#5576](https://github.com/kvcache-ai/Mooncake/pull/5576) | 2026-11-17 22:55:46 | classic TE 与 TENT | 缓冲好的 HTTP PUT 仍等待 `100 Continue`，被中间设备拖住 |
| [#5492](https://github.com/kvcache-ai/Mooncake/pull/5492) | 2026-11-18 15:48:53 | classic TE | 显式协议路由中途失败后，批次里留下半提交任务 |
| [#5689](https://github.com/kvcache-ai/Mooncake/pull/5689) | 2026-11-20 18:01:13 | TENT | 系统时钟回拨让间隔计时下溢，传输被误判失败 |
| [#5680](https://github.com/kvcache-ai/Mooncake/pull/5680) | 2026-11-24 10:23:30 | classic TE 与 TENT | 大描述符批次的准备和提交串在调用线程上 |
| [#5470](https://github.com/kvcache-ai/Mooncake/pull/5470) | 2026-11-24 11:16:47 | classic TE，Store/PD 使用 | Store 与 PD 共用一段内存时，一方注销让另一方的注册失效 |
| [#5782](https://github.com/kvcache-ai/Mooncake/pull/5782) | 2026-11-24 16:37:24 | TENT | 批量注册对已发布区间做线性查找，纯重复批次还多一次快照 |
| [#5691](https://github.com/kvcache-ai/Mooncake/pull/5691) | 2026-11-24 16:51:19 | classic TE | 首次 HTTP 请求才读 token，和并发 `setenv` 抢同一块环境 |

## 元数据

### #4042 恢复断开的 Redis 元数据连接

**问题。** classic TE 的 Redis 元数据插件在启动或运行中连不上时，把 `redisContext` 留在错误状态。之后的读写直接失败，启动时的一次短暂不可用会让整个插件停用。断线重连后也不会重新执行 `AUTH` 和 `SELECT`。

**修改。** `RedisStoragePlugin` 把连接失败从致命错误改成可恢复状态。每次 `GET` / `SET` / `DEL` 走同一条重连路径：连接级失败（hiredis 返回空回复）重连并重试一次；服务器明确拒绝的 `REDIS_REPLY_ERROR`（只读、OOM、`NOAUTH` 等）不重试。重连后按保存的用户名、密码和 DB 下标重新 `AUTH`、`SELECT`。超时与 HA leader 使用的 Redis 客户端对齐，并对连接打开 TCP keepalive。

**范围。** 只改 classic TE 的 Redis 插件。`GET` / `SET` / `DEL` 被视为幂等，所以只重试一次。

### #5576 缓冲式 HTTP PUT 不再等待 100 Continue

**问题。** 元数据 PUT 的 JSON 已经在本地缓冲好，libcurl 仍默认发送 `Expect: 100-continue`，先等对端或代理返回 `100 Continue` 再发正文。中间设备不回应时，请求会耗在这条等待上。

**修改。** classic TE 的 HTTP 元数据插件和 TENT 的 HTTP metastore 都在请求头里追加空的 `Expect:`，让 libcurl 关掉这趟握手。请求体、超时和其余头部保持原样。

### #5691 构造插件时缓存 HTTP token

**问题。** `MC_METADATA_HTTP_TOKEN` 放在 `authToken()` 的函数内静态变量里，第一次 HTTP 请求才调用 `getenv`。嵌入进程若已在其他线程 `setenv`，会和这次 `getenv` 竞争，POSIX 下这两者不能并发。

**修改。** classic TE HTTP 插件构造时主动调用一次 `authToken()`，把环境变量读进静态缓存。之后的请求不再碰环境块。改动只有这一次预热，不改变 token 的取值规则。

## 注册与内存生命周期

### #5233 合并重复的批量注册

**问题。** TENT `SegmentTracker::addInBatch` 对同一 `(addr, length)` 再登记一条新的 buffer 描述符。同一段内存出现两份描述符后，一次注销就会把仍被逻辑引用的区间删掉。

**修改。** 批量添加时用地址和长度做键。新区间照常追加；已经出现过的区间只把已有描述符的 `ref_count` 加一，不再插入第二条。预扫描发现重复时，仍走原来的引用计数发布路径。

### #5782 降低批量注册的查找和快照开销

**问题。** #5233 之后，判断一个区间是否已经发布仍是线性扫描已排序 buffer。全部都是重复区间的批次还会再复制、再排序一份快照，但回调侧其实没有新描述符要发。

**修改。** 查找改为在已按地址排序的 buffer 上做 `equal_range`，同一地址取最长区间，和发布时的排序一致。若本批只有重复引用、`new_desc_list` 为空，直接返回成功，省掉那次快照复制和排序。失败时的回滚语义保留：真正新增的描述符仍按原路径回滚。

### #5278 说明源地址为什么未注册，并记录批量回滚

**问题。** classic RDMA 提交时，源地址找不到可用 MR 只给出笼统失败。调用方分不清是没有任何已注册区间盖住这块缓冲，还是拓扑选中的 RNIC 本身不活动。批量注册部分失败时，已经登记成功的区域也会被回滚，日志里看不出这次回滚。

**修改。** 设备选择同时收集不活动的 RNIC。没有可选注册区间时，错误写明地址和长度没有被已注册 buffer 覆盖；选中的 RNIC 不活动时，错误列出这些设备名。`TransferEngineImpl` 在批量注册失败、准备回滚时增加一条错误日志，写明批次大小、传输名，并说明已成功的区域也会被释放。

### #5470 Store 与 PD 可选的共享内存注册

**问题。** classic TE 按每次 `register` 的地址做注销。Store 和 PD 若注册的是同一块分配上的覆盖区间，先注销的一方会把另一方仍在使用的 MR 拆掉，后续传输打到已失效内存。

**修改。** 增加显式入口 `enableMemoryRegistrationReuse()`（Python：`enable_memory_registration_reuse()`），默认关闭。打开后：

- 完全相同或被包含、且 location 一致的区域复用已有注册，按请求起始地址计用户数。
- 部分重叠仍然报错。调用方应先注册整段分配，再注册其中的视图。
- 某个起始地址上的用户数归零，才真正 `unregister`。
- 复用中的注册一律按可远端访问、可发布处理。原先没有远端访问权限的注册不能被复用。
- 回滚失败时引擎留住该区域，记入 `failed_rollbacks_`，后续注册或释放时重试。这段区域在 `checkOverlap` 仍能看到之前不能释放。
- Store 的 `RealClient` 增加 `te_released`。TE 释放失败时把缓冲标成已隔离，避免客户端把它当成已归还的内存继续使用或再次注册。

**范围。** 只支持 classic TE。TENT 和显式 `mp_*` 注册返回未实现。`nvmeof`、`barex` 不支持。不能和正在进行的注册并发调用；已经打开时再次调用返回成功。

## 配置与 metrics

### #5237 空的 TENT 运行时配置

**问题。** `Platform::getLoader()` 用 `std::call_once` 捕获调用方传入的 `shared_ptr<Config>`。传入空指针时，CUDA、HIP、Ascend 等平台对象仍按这个空指针构造，后面的探测会解引用。`TransferEngineImpl` 在配置已标记加载、但 `conf_` 为空时也会继续读配置。

**修改。** `getLoader` 在 `call_once` 内把空指针换成一份空的 `Config`，再交给各平台实现。`TransferEngineImpl` 构造时若 `conf_` 为空，记录错误并返回，不再进入后续配置合并。

### #5240 拒绝冲突的 metrics 初始化

**问题。** TENT metrics 用 `compare_exchange` 把“已经初始化”当成成功。第二个调用方即使带来不同的 HTTP 地址、开关或线程数，也会得到 `OK`，进程里实际跑的是第一套配置。关闭和再次初始化还会改写仍被序列化路径使用的指标指针表。

**修改。** 增加进程级生命周期锁。已经初始化时，比较 `enabled`、HTTP host 和 server 线程数：一致则返回成功，不一致则返回 `InvalidArgument` 并打警告。指标对象和指针表改为进程内只建一次。`initialized_` 和 `accounting_ready_` 在配置、注册表和 HTTP 状态都就绪之后才发布。关闭时保留这些指针表，避免上一轮生命周期里已经开始的序列化碰到被清空的向量。

## 提交、完成与计时

### #5492 显式协议路由失败后批次仍可使用

**问题。** classic TE 在 `ENABLE_MULTI_PROTOCOL` 下按显式协议提交时，边解析路由边把任务放进批次。后面某条请求路由失败时，前面的任务已经挂在批次上，这个 batch id 不能安全地再次提交。

**修改。** `MultiTransport` 先为每条请求解析出 `Transport`，任何一条失败就立刻返回，此时还没有写入 `task_list`。全部解析成功后，再按原顺序创建任务并分组提交。失败的批次保持可再次使用。这条路径仍然走各传输自己的轮询，不进入 #5166 的 eventfd。

### #5166 用 eventfd 唤醒异步批次完成

**问题。** classic TE 的异步批次只能反复调用 `getBatchTransferStatus`。调用方用忙轮询等待完成，CPU 开销和唤醒延迟都绑在轮询间隔上。

**修改。** 按 RFC #5164 给每个 classic 引擎一个计数模式的 `eventfd`（`EFD_NONBLOCK | EFD_CLOEXEC`）。调用顺序是 `allocateBatchID`，然后 `enableBatchCompletionNotification`，然后唯一一次 `submitTransfer`。完成后由 N+1 闩锁发布恰好一条 `COMPLETED` 或 `FAILED` 记录：N 个任务各释放一个令牌，提交成功再释放额外的提交令牌。`drainCompletions` 非阻塞取走这些记录。

约束如下：

- 未显式打开的批次仍走原来的提交和状态查询。
- `completionFd()` 在 TENT、非 Linux，或 `eventfd` 创建失败时为 `-1`。TENT 上启用和排空返回 `CompletionNotificationUnsupported`。
- `MC_SLICE_TIMEOUT > 0`、批次里已经有任务、空提交或第二次提交都会拒绝。超时仍要靠状态查询，应用自己的截止时间只结束等待。
- 提交失败不释放提交令牌，因此不会发布完成记录。
- eventfd 只表示本端完成。对端 notify 仍由 `getBatchTransferStatus` 发送。`drainCompletions` 不释放 batch，也不发送 notify。`freeBatchID` 会丢掉尚未取走的记录。
- Python 侧是 `batch_transfer_async(..., enable_completion_notification=True)`、`completion_fd()` 和 `drain_completions()`。不支持时抛出 `CompletionNotificationFallback`，调用方改回轮询。

### #5415 TENT 增加阻塞的 waitTransfer

**问题。** TENT 原来的内部等待是 `waitTransferCompletion` / `transferSync`。调用方看不到逐条状态，超时后也不区分“还在排队”和“已经在传输”。自动故障转移文档把轮询和阻塞等待混在同一组接口里。

**修改。** 对外增加 `waitTransfer(batch_id, status_list, timeout_ms)`，Python 为 `wait_transfer`。`timeout_ms == 0` 表示一直等到每条任务进入终态。超过约一年的截止时间也按无界等待处理。到期时取消仍排在准入队列里的 owner，并请求正在传输的任务停止；不在派发窗口里的 owner 不会在取消循环中途被再次填进窗口。

`status_list` 为空时，任一任务未完成会使调用失败；超时返回新的 `TimedOut`。返回的 `PENDING` 表示引擎仍可能访问该请求的内存，调用方要确认任务停下来之后才能复用缓冲。批次所有权仍在调用方。内部同步提交改为 `submitAndWaitTransfer`。`enable_auto_failover_on_poll=false` 时，状态轮询保持只观察；恢复仍由 `progressBatch`、`waitTransferCompletion` 和 `submitAndWaitTransfer` 执行。

这套等待只存在于 TENT，不能替代 #5166 的 classic eventfd。

### #5680 可选的批次并行准备与提交

**问题。** 发往同一对端、彼此独立的大批次，其描述符准备和 `submitTransfer` 都在调用线程上串行完成。首包要等整个批次切分完才发出。

**修改。** 增加 `BatchSubmitExecutor`，由环境变量控制，默认不改变原路径：

| 变量 | 默认 | 含义 |
|---|---|---|
| `MC_BATCH_SUBMIT_THREADS` | `0` | `0` 或未设置不创建工作线程。合法值 1–32，超出上限按非法值回退默认。 |
| `MC_BATCH_SUBMIT_MIN_SIZE` | `4096` | 描述符个数达到该值才分片。单位是描述符，不是字节。 |

classic TE 与 TENT 都有 `tryParallelBatchTransfer`。进入并行路径还要求对端上可能用到的传输都声明 `supportsParallelBatchSubmit()`。classic 侧 RDMA、TCP、SHM 为真，RDMA 双向控制通道为假。多协议段要覆盖该 peer 公布的全部协议。TENT 侧 NVLink、SHM、TPU 只在同机可达时才允许走这条直接提交；内部 staging 仍留在 ProxyManager 自己的线程上。

执行器把父批次切成不超过线程数的子批，同步等待子批完成。子批失败时带有 `submit_failed` 和 `retryable`（仅原生 `FAILED` / `TIMEOUT`，不含父批次超时或关闭）。调用线程若再入同一执行器，直接返回错误，避免死锁。并行路径不改变原有的失败、超时和清理语义；`free` 仍可能返回延迟清理，基准程序在这种情况下把缓冲留到进程退出。

### #5689 间隔计时改用单调时钟

**问题。** TENT 用两次 `CLOCK_REALTIME` 相减得到传输间隔。系统时间回拨时差值下溢，超时判断把正常传输报成失败。

**修改。** `os.h` 里取时间戳的实现改为 `CLOCK_MONOTONIC`。调用方仍然是两个时间戳相减，只是时钟不再跟随墙上时间调整。共享配额测试里对 `clock_gettime` 的包装也改成拦截单调时钟，避免测试还在模拟旧时钟。

### #5373 TCP 测试接受延迟的批次清理

**问题。** classic TCP 传输测试在 `freeBatchID` 时要求返回 `OK`。完成回调仍持有批次引用时，引擎合法地返回 `BatchCleanupDeferred`，测试因此失败。生产路径已经有这个返回值。

**修改。** 测试改为接受 `OK` 或 `BatchCleanupDeferred`。没有改传输实现。

## 数据面身份与共享配额

### #5253 给标准 TCP 数据 RPC 加上进程和注册身份

**问题。** TENT 标准 TCP 的数据 RPC 只按地址和长度访问对端内存。对端进程重启，或同一虚拟地址被重新注册给另一块缓冲后，在途或重试的 RPC 仍可能读写旧注册对应的内存。

**修改。** 增加 TCP 数据面 v2。每个进程在启动时生成 128 位 `TcpProcessIdentity`，每次缓冲注册带单调的 `registration_id`。数据 RPC 同时携带二者。服务端用 `TcpBufferRegistry` 校验身份并在整个拷贝期间持有租约。身份过期返回 `NeedsRefreshCache`（状态 `kStaleIdentity`），地址未注册返回 `AddressNotRegistered`。RPC 层把“函数未注册”区分成 `RpcFunctionNotFound`，便于识别仍在使用 v1 的对端。

滚动升级默认不兼容旧客户端：新服务端拒绝不带身份的 v1 数据 RPC。升级时要分两轮：

1. 已升级的一侧把 `transports/tcp/allow_unsafe_legacy_data_rpc` 设为 `true`，然后重启或重新 `install` TENT。
2. 全部对端都支持 v2 之后设回 `false`，再做一轮重启或重新安装。

该选项在 `TcpTransport::install()` 时读取，只改配置、不重新安装不会作用于已运行的传输。兼容模式只放宽线上的身份字段；服务端缓冲仍须有当前 TCP 注册，并且租约覆盖整个拷贝，注销时机没有放宽。

### #5326 共享配额互斥锁可从持锁者退出中恢复

**问题。** TENT RDMA 共享配额用进程间互斥锁协调本机发布者。启用 robust mutex 的条件写成了 `#if defined(PTHREAD_MUTEX_ROBUST)`。在 glibc 上它是枚举常量，不是宏，条件恒为假，锁其实不是 robust 的。持锁进程退出后，其他发布者在 `pthread_mutex_lock` 上永久阻塞。关闭路径也会无限等待另一把可能来自旧对象的锁。

**修改。** Linux 上直接启用 robust mutex，不再依赖那个宏。加锁遇到 `EOWNERDEAD` 时把锁视为可恢复，拿到锁后按本地时钟重算受保护的时间槽，补上被打断的更新。关闭时改为 `pthread_mutex_trylock`：锁被占用就记录错误并返回，不在退出路径上等待。后台发布失败写入 `background_error_` 后，调用方仍可用本地时钟沿同一套主机级仲裁继续计算槽位。

## io_uring

### #5335 传出 io_uring staging 拷贝失败

**问题。** TENT io_uring 在 `pinned_staging` 模式下，WRITE 要把设备或源缓冲拷到 staging，READ 完成文件读之后再拷回用户缓冲。这两次 `Platform::copy` 的失败被忽略。WRITE 会把未初始化的 staging 内容提交出去，失败转移还可能重放这次写入；READ 的文件读已经成功，拷回失败时任务仍被标成 `COMPLETED`。

**修改。** 拷贝收进可替换的 `copyMemory()`。WRITE 在进入提交环和文件操作之前完成全部 staging 拷贝；任何一次失败都释放 staging 并返回该错误，SQ 和文件保持未触碰。READ 在文件 I/O 完成后若 copyback 失败，把任务标为 `FAILED` 并记录警告，调用方不会把未到达的数据当成成功读取。

## 合在一起时的读法

注册链按 TENT 与 classic 分开看。TENT 的重复区间由 #5233 合并引用计数，#5782 只减少查找和纯重复批次的快照，不改变失败回滚。classic 的 #5278 让“没注册”和“网卡不活动”变成不同日志，并在批量回滚时留下记录。#5470 是另一层：classic Store/PD 在显式打开复用之后，才按覆盖区间共享同一次底层注册。

完成等待也是两套入口。#5166 只唤醒 classic RDMA 的单次提交；#5415 只阻塞等待 TENT 批次。#5492 保证显式协议路由失败时 classic 批次还能重试，这条路径不发 eventfd。#5680 默认线程数为 0，并且要同时满足 4096 个描述符和传输声明支持并行提交，才会离开原来的调用线程。

元数据三项互不替代：#4042 管 Redis 断连，#5576 去掉缓冲 PUT 的 `100 Continue`，#5691 把 HTTP token 的 `getenv` 提前到插件构造。TCP 身份（#5253）和共享配额锁（#5326）分别防的是地址复用后的陈旧访问，以及持锁进程退出后的卡死。
