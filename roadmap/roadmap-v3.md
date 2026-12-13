<!--
Import notes
- Source: roadmap-v3.pdf (11 pages), imported on 2026-12-13.
- Status: primary execution roadmap. roadmap-v2.md is the supplementary reference.
- Content is transcribed without summarizing or correcting. Bold-only lines in the PDF are rendered as level-4 headings.
- Two links in the PDF pointed to a private claude.ai artifact copy of v2. They now point to roadmap-v2.md in this directory.
-->

# SGLang 学习路线 v3：12 周全职版

Dec 13, 2026 · Weijin

## 调整判断

v3 把基础建设与方向探测放进 12 周：第 1–9 周做系统基础，第 10–12 周做三轮方向探测，之后进入专业方向深入。v2 约 26 周 × 13 小时 ≈ 350 小时，v3 是 12 周 × 40 小时 ≈ 480 小时。多出的时间没有拿来多读资料，而是全部投入独立编程、源码对照、Debug、Benchmark 和 Profiling。

#### 为什么不是按时数线性压缩

- **消化需要日历时间。** 一个概念从“读懂”到“能独立设计”通常要经过实现、出错、调试、再理解。所以每个 Mini 引擎版本仍保留至少一周，而不是按时数压成两三天。
- **社区沟通有固定延迟。** Issue 回复和 PR review 往往要几天到几周，与你投入多少小时无关。所以第 4 周就开始复现真实 issue，第 6 周提交第一个贡献，让沟通在后台并行进行。
- **全职强度需要缓冲。** 第 6 周设为巩固周，新内容减半；每周五下午是弹性时间，用于追赶或深挖。

**沿用 v2 的部分**（不在本文重复，见 [v2](roadmap-v2.md)）：四条主线、zero-to-sglang 作为主教材、PR 精读模板与 L1–L4 分级、Mini 引擎的七步流程与 V0–V6 版本、方向候选表与评估表、资源清单。

#### 相对 v2 的主要变化

| 变化 | v2 | v3 |
| --- | --- | --- |
| 真实源码 | P4 才系统阅读 | 每完成一个 Mini 引擎版本，同一周对照 SGLang 对应模块 |
| Kernel | 选学 | 必学：Vector Add、Softmax、RMSNorm、Reduction、Matmul，Triton 与 CUDA 各写一遍 |
| C++ 与系统能力 | 未单列 | 必学，但只以推理系统任务为载体：CUDA kernel 的 C++ 绑定、用 C++ 重写分配器核心、并发与内存管理实验 |
| 实践比例 | 约 60% | 约 80% |
| 方向探测 | 3 轮 × 2 周 | 3 轮 × 1 周（每轮约 35 小时，比 v2 每轮的时数更多） |
| 资源 | — | 只新增 2 个：PyTorch C++/CUDA 扩展教程、一本 C++ 参考 |

**评价标准：** 不以读完教材、代码行数或 PR 数量衡量，而以“能力里程碑”一节中的检验为准。每个检验都要求你在不看参考的情况下完成一件具体的事。

## 每周 40 小时的分配

按周一至周五每天 8 小时安排，周末至少休息一天。实践类工作（编程、源码调试、实验、复现）占约 80%。

| 类别 | 内容 | 小时/周 |
| --- | --- | --- |
| Mini 引擎独立编程与 Debug | 设计、实现、写测试、修 bug | 12 |
| Kernel 与底层系统练习 | Triton/CUDA kernel、C++、并发与内存实验 | 7 |
| SGLang 源码对照与调试 | 读对应模块、打断点和日志、画结构图 | 7 |
| Benchmark 与 Profiling | 对 Mini 引擎和 SGLang 跑同一负载，抓 trace 分析 | 6 |
| PR 研读与复现 | 1 个精读 + 1–2 个略读；从第 4 周起包含 issue 复现 | 4 |
| 理论阅读 | zero-to-sglang 概念篇、论文、GPU 知识 | 3 |
| 写作与沟通 | 设计记录、周记、issue/PR 留言 | 1 |

#### 一周的节奏

- **周一：** 上午读本周概念篇与论文，写出设计草稿；下午开始实现。
- **周二、周三：** Mini 引擎实现与测试为主，每天留 2 小时做 kernel 或系统练习。
- **周四：** 上午对照 SGLang 对应模块，列差异；下午 PR 精读。
- **周五：** 上午在 GPU 上批量跑本周 benchmark 与 profile；下午是弹性时间，最后 1 小时写周记和下周计划。

#### 各阶段的比例变化（小时/周）

| 阶段 | Mini 引擎 | Kernel 与系统 | 源码对照 | Bench/Profile | PR | 理论 | 写作沟通 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 第 1–3 周：单请求与服务化 | 12 | 8 | 5 | 5 | 3 | 6 | 1 |
| 第 4–6 周：调度与性能 | 12 | 8 | 7 | 7 | 4 | 1 | 1 |
| 第 7–9 周：显存、缓存与多卡 | 12 | 6 | 8 | 6 | 4 | 2 | 2 |
| 第 10–12 周：方向探测 | 0 | 6 | 10 | 10 | 8 | 3 | 3 |

第 1–3 周理论比例稍高，因为 Part I 和 GPU 基础集中在这里；之后理论只在实现中按需补。方向探测期 Mini 引擎暂停，只在探测需要时把它当实验平台。

## 前 12 周逐周计划

每周的“SGLang 对照”都在你完成本周 Mini 引擎版本之后进行，先设计、后对照的顺序不变。下文的源码路径是 v0.5 时期 `python/sglang/srt/` 下的常用位置，v1.0 如有调整以实际仓库为准。每周的理论阅读即该周 Mini 引擎版本对应的 zero-to-sglang 概念篇，不再重复列出。

### 阶段一：单请求与服务化（第 1–3 周）

#### 第 1 周：环境、GPU 基础、V0 朴素生成

- 理论：Part 0、Part I 第 1–3 章（含 GPU 架构、内存层级）。
- 环境：确认两类卡的驱动与 CUDA 版本、卡间互联、是否可用 Nsight Systems 和 Nsight Compute；从源码安装 SGLang 并跑通服务。
- Mini 引擎：V0，自己写 Qwen3 forward 与采样循环。
- Kernel：Vector Add（Triton 与 CUDA），用 PyTorch C++ 扩展加载 CUDA 版本；测实际 HBM 带宽。
- SGLang 对照：`models/qwen3.py` 的 forward，对比你的 V0 在层结构、RoPE、权重加载上的差异。
- PR：L1 略读 2–3 个，其中一个是 #13587。
- 本周产出：实验环境说明；V0 与 HuggingFace 输出一致；Vector Add 达到的带宽占峰值的比例及原因。

#### 第 2 周：Roofline、V1 KV Cache

- 理论：Part I 第 4–5 章；Roofline。
- Mini 引擎：V1。
- Kernel：Softmax 与基础 Reduction（Triton 与 CUDA，CUDA 版包含 shared memory 与 warp shuffle 两种规约）。
- Bench：在 A100 与 H20 上画 Roofline，标出 V1 decode 的位置。
- SGLang 对照：`mem_cache/memory_pool.py` 中的 ReqToTokenPool 与 KV 池，以及 ForwardBatch 如何携带位置信息。记下“为什么 SGLang 的 KV 不按请求连续存放”，作为 V4 的伏笔。
- PR：L1 精读 1 + 略读 1–2。
- 本周产出：用实测数据支撑的 Roofline 分析；Softmax 通过数值测试（含大输入的数值稳定性）。

#### 第 3 周：V2 静态批处理与服务化

- Mini 引擎：V2，含 HTTP 服务、流式输出与请求取消。
- Kernel：RMSNorm（Triton 与 CUDA，融合 residual add 为选做）。
- 系统：进程、IPC、asyncio；做一个小实验，比较 tokenize 在事件循环内与独立进程中对延迟的影响。
- SGLang 对照：`entrypoints/http_server.py`、`managers/tokenizer_manager.py`、`managers/detokenizer_manager.py`，画出前端三个进程间的消息流；对比你的 RMSNorm 与 SGLang 在 `layers/layernorm.py` 和 sgl-kernel 中的实现。
- PR：L1→L2，选一个服务层或 tokenizer 相关的 PR 精读。
- 本周产出：V2 的流式与取消有测试；SGLang 前端进程图。

### 阶段二：调度与性能（第 4–6 周）

#### 第 4 周：V3 Continuous Batching

- Mini 引擎：V3。
- 系统：CUDA Streams、Events、CPU-GPU 同步；torch.profiler 与 Nsight Systems。
- Bench/Profile：V2 与 V3 在泊松负载下的 TTFT、TPOT、吞吐；对 V3 的 decode step 抓 trace，找出至少一处隐式同步。
- SGLang 对照：`managers/scheduler.py` 的事件循环与组 batch 逻辑、`managers/schedule_policy.py`；用同一负载 profile SGLang，对比两者 CPU 开销。
- PR：L2 精读一个调度器 PR；开始在 issue 里挑一个可复现的问题。
- 本周产出：V2/V3 对比曲线；一份说明 CPU 开销占比的 profile 分析。

#### 第 5 周：CUDA Graph、Overlap 与 Matmul

- Mini 引擎：给 V3 的 decode 加 CUDA Graph；可选实现简化的 CPU/GPU overlap 调度。
- Kernel：Matmul，从朴素版到 shared memory 分块版（CUDA），再用 Triton 官方教程写一版；与 cuBLAS 对比并解释差距。
- SGLang 对照：`model_executor/cuda_graph_runner.py` 如何捕获与如何把 batch padding 到固定大小；Scheduler 的 overlap 循环。
- PR：L3 复现：在自己的 GPU 上复现一个性能 PR 的 benchmark，对照 Part IV 第 2 章的分析方法。
- 本周产出：CUDA Graph 在不同 batch 下的收益数据；Matmul 各版本的 TFLOPS 与瓶颈解释。

#### 第 6 周：巩固周与第一次贡献

- 新内容减半。补全 V0–V3 的测试与设计记录，重构前几周为赶进度留下的问题。
- 提交第一个贡献：第 4 周挑的 issue 的复现与分析，或补测试、修文档。按 v2 的自查清单检查。
- 为 V4 写设计草稿（只读 Part II 第 7 章与 vLLM 论文）。
- 自测：做一次“能力里程碑”中第 1–6 周对应的检验，按结果调整后六周。

### 阶段三：显存、缓存与多卡（第 7–9 周）

#### 第 7 周：V4 Paged KV Cache

- Mini 引擎：V4，attention 使用 FlashInfer 的 paged 接口。
- 系统与 C++：分页、碎片、PyTorch 缓存分配器；用 C++ 写一个页分配器核心并通过 PyTorch 扩展暴露，与 Python 版对比分配和释放开销。
- SGLang 对照：`mem_cache/` 下的分配器与 KV 池；第 2 周留下的伏笔在这里收口。
- PR：L2 精读一个内存池或分配器相关 PR。
- 本周产出：分配器不变量测试；固定显存下的最大并发数对比。

#### 第 8 周：V5 Radix Cache

- Mini 引擎：V5，包括引用计数、LRU 淘汰、调度器的缓存感知排序。
- 系统：并发与内存安全：在设计记录中说明哪些节点在何时被锁定，以及异步调度下为什么不会被提前释放。
- SGLang 对照：`mem_cache/radix_cache.py`；精读 #21206 与 Unified Radix Cache 博客，理解混合模型对前缀缓存提出的新要求。
- 本周产出：共享前缀负载下的命中率与 TTFT；随机操作序列测试通过。

#### 第 9 周：多卡与端到端整合

- 理论：Part II 第 9 章（多进程与 TP）；PCIe、NVLink、NCCL。
- 实验：测 all-reduce 带宽；SGLang TP=1/2/4 的吞吐与延迟；解释为什么小 batch 时通信占比高。
- SGLang 对照：端到端追踪一个请求，把前 8 周各模块的笔记整合成完整的请求链路图。
- Mini 引擎：V6 Chunked Prefill 为选做；不做则用时间修复与整理。
- 贡献：跟进第 6 周的贡献，或提交第二个。
- 本周产出：SGLang 请求链路图；TP 扩展性实验报告。

### 阶段四：方向探测（第 10–12 周）

- 从 v2 的候选表中选三个方向，每周一个，建议至少一个是你没做过研究的方向。
- 每周：读对应的 Part III 章节；精读 2–3 个该方向的 PR（L4 方式）；完成 v2 表中的探测实验；在该方向找一个开放 issue 做复现或分析；周五填评估表。
- 若探测方向需要的硬件不具备（如 PD 分离需要两台机器），改为源码与 PR 为主的探测，并在评估表“硬件可及性”一项如实记录。
- 第 12 周末：由你自己做方向决定，或缩小到两个方向后再各做一个真实贡献。

## 必学 Kernel 与底层系统任务

五个基础 kernel 均用 Triton 和 CUDA 各写一遍。目标是理解内存访问、并行分解和瓶颈分析，不追求超过库实现。每个 kernel 的验收都包括：与 PyTorch 结果对比的正确性测试（含非整除尺寸）、一组不同尺寸下的性能数据、一段用 Roofline 解释结果的文字。

| Kernel | 周 | 重点知识 | 在推理系统中的对应 | 验收重点 |
| --- | --- | --- | --- | --- |
| Vector Add | 1 | 线程索引、合并访问、带宽测量、C++ 扩展加载 | 所有 element-wise 算子 | 达到的带宽占实测峰值的比例 |
| Reduction | 2 | shared memory 规约、warp shuffle、bank conflict | 采样、归一化、logits 处理 | 两种规约实现的性能差异及原因 |
| Softmax | 2 | 在线算法、数值稳定、一行一个 block | Attention、采样 | 大数值输入不溢出；与 `torch.softmax` 的性能对比 |
| RMSNorm | 3 | 行内规约加 element-wise 融合 | 每层都有的 norm；SGLang 在 sgl-kernel 中有融合实现 | 与 SGLang 实现比较，说明融合带来的访存节省 |
| Matmul | 5 | 分块、shared memory 复用、算术强度、Tensor Core 的存在意义 | 所有线性层；prefill 是 compute-bound 的根本原因 | 朴素版、分块版、Triton 版、cuBLAS 的 TFLOPS 对比与差距解释 |

实现顺序建议：先写 Triton 版理解分块思路，再写 CUDA 版理解线程层面的细节。不在本阶段做的事：Tensor Core 编程、CUTLASS/CuTe、FlashAttention 级别的优化，这些属于 Attention Kernel 或 Quantization 方向。

#### C++、内存管理与并发（全部以推理系统任务为载体）

| 能力 | 载体任务 | 周 |
| --- | --- | --- |
| C++ 编译、构建与 Python 绑定 | 用 PyTorch C++/CUDA 扩展加载自己的 CUDA kernel | 1–3 |
| C++ 数据结构、RAII、智能指针 | 用 C++ 写页分配器核心，并与 Python 版对比 | 7 |
| 虚拟内存、分页与碎片 | V4 设计；统计碎片率；观察 PyTorch 缓存分配器 | 6–7 |
| 进程、IPC、事件循环 | V2 服务化；对照 SGLang 多进程架构 | 3 |
| 引用计数、锁与异步下的生命周期 | V5 radix tree 的锁定与淘汰；overlap 调度下的数据依赖 | 5、8 |
| CPU-GPU 异步与同步 | Streams/Events 计时；在 V3 中消除隐式同步 | 4–5 |

C++ 只学到能完成上述任务为止；遇到不会的语法再查 [learncpp](https://www.learncpp.com/)，不单独系统学习。绑定方式参考 [PyTorch Custom C++ and CUDA Extensions](https://docs.pytorch.org/tutorials/advanced/cpp_extension.html) 与 [Custom C++ Operators](https://docs.pytorch.org/tutorials/advanced/cpp_custom_ops.html)。

## 能力里程碑

每个里程碑都是一件“不看参考也能独立完成”的事，并有可以交给别人检查的产物。未达成就在下一周补，而不是继续往前赶。

| 能力 | 检验方式 | 检验时间 |
| --- | --- | --- |
| 定量分析 | 给定一个没见过的模型和一张卡，30 分钟内估算出 KV 显存、最大并发、decode 的理论延迟下限，再用实测验证误差在可解释范围内 | 第 2 周 |
| Kernel 分析 | 对一个写好的 kernel，能说出它是带宽还是算力受限、达到了峰值的多少、下一步该优化什么 | 第 3 周、第 5 周 |
| 独立设计 | 在读参考实现之前写出完整的接口与数据结构设计，事后对照时主要差异都能说清是缺陷还是取舍 | 每个版本 |
| 性能定位 | 面对“某个负载下 decode 变慢”的现象，1 小时内用 profile 判断原因是 CPU 开销、同步、kernel 还是显存压力，并给出证据 | 第 5 周 |
| Debug | 给 Mini 引擎故意注入一个引用计数或分页索引的 bug，能靠测试和日志定位；反过来说明哪个测试会先失败 | 第 6 周、第 8 周 |
| 实验方法 | 任一性能结论都有重复次数、波动、硬件与版本记录，并能说明局部提升与端到端提升的差别 | 持续 |
| 源码迁移 | 对任意一个你写过的模块，能在 SGLang 中找到对应实现，说出它多处理了哪些生产情形；不看笔记画出请求链路图 | 第 9 周 |
| 工程问题复现 | 对一个真实 issue，独立写出最小复现并把原因缩小到具体模块 | 第 6 周 |
| Review 判断 | 对一个 PR 先写自己的 review 意见，再对照真实 review，重要问题至少发现一半 | 第 10–12 周 |
| 方向判断 | 在评估表中每个分数都有具体的实验或贡献经历支撑 | 第 12 周 |

第 12 周结束时的整体标准：给你一个推理系统中的新问题（例如“长 prompt 混入时尾延迟变差”），你能独立完成问题定位、方案设计、在 Mini 引擎或 SGLang 上实现、测试和性能验证，并写出一份合格的 PR 描述。

## 风险检查

整体可行，但第 2、5、7、8 周负担最重，另有三个硬件前提需要在第 1 周确认。

#### 学习负担

| 风险 | 位置 | 应对 |
| --- | --- | --- |
| 一周内既要完成 Mini 引擎版本又要写两种 kernel | 第 2、5 周 | kernel 先保证 Triton 版，CUDA 版可顺延到下周弹性时间 |
| V4 与 C++ 分配器同周 | 第 7 周 | C++ 分配器可推迟到第 9 周；V4 优先 |
| V5 是逻辑最复杂的版本 | 第 8 周 | 先做不带调度感知的版本，缓存感知排序留到第 9 周 |
| 连续 12 周全职容易疲劳 | 全程 | 第 6 周巩固周不取消；周末至少休息一天 |

**可削减清单**（落后超过 3 天时按此顺序砍）：V6 Chunked Prefill → 第 5 周的 overlap 调度 → C++ 分配器改为只读不写 → 第三轮方向探测。不可砍：V0–V5、五个基础 kernel、每周的 SGLang 对照与 PR 精读。

#### 任务依赖

- 第 1 周必须从源码安装并跑通 SGLang，否则之后每周的对照都无法进行。
- V4 依赖 FlashInfer 的 paged attention 接口；第 6 周先写个小脚本确认接口在你的环境里可用。
- V5 依赖 V4 的分配器有可靠的不变量测试，否则 radix tree 的 bug 会和分配器的 bug 混在一起。
- 第一个贡献放在第 6 周而非第 9 周，是因为 review 周期不受你控制，越早开始越不影响后续进度。
- 第 9 周的 TP 实验依赖同一台机器上至少 2 张卡。

#### GPU 资源

| 前提 | 为什么重要 | 第 1 周如何确认 | 不满足时 |
| --- | --- | --- | --- |
| 驱动支持 CUDA 13 | SGLang v1.0 PyPI 包的要求 | `nvidia-smi` 右上角的 CUDA Version | 固定 v0.5.23，对照结论基本不受影响 |
| Nsight Compute 的硬件计数器权限 | 分析 kernel 时需要；共享集群上常只对管理员开放 | 对 Vector Add 跑一次 `ncu` | 用 Triton 的计时工具与自己计算的带宽/FLOPS 代替；Nsight Systems 通常不受此限制 |
| 同一台机器上的多卡及互联 | 第 9 周 TP、分布式方向探测 | `nvidia-smi topo -m` | TP 实验只在可用的卡数内做；分布式方向探测以源码与 PR 为主 |

用量估算：第 1–8 周以单卡为主，每周约 10–15 卡时；第 9 周约 10 小时的 2–4 卡使用；第 10–12 周视方向，每周 15–30 卡时。合计约 150–250 单卡小时。开发和正确性测试用 Qwen3-0.6B，性能测试用 Qwen3-8B，A100 与 H20 的显存都足够。如果集群需要排队，把性能实验集中在周五上午这一点尤其重要。这是估算，第 2 周末用实际用量校准。

## 第 13 周之后：专业方向深入

从第 13 周起以所选方向为主，建议按 4 周一个周期推进，每个周期结束做一次回顾；若两个周期后发现方向不合适，回到评估表换方向是正常的。

| 类别 | 小时/周 | 内容 |
| --- | --- | --- |
| 方向内的工程任务 | 20 | 认领 issue 或 Roadmap 任务，从复现到实现到 PR |
| 方向进阶知识 | 8 | v2 中各方向的进阶内容，例如 FlashAttention 与 CUTLASS、FP8 GEMM、NCCL 与 EP 通信 |
| PR 研读与 review 练习 | 6 | 仍保持每周 2–3 个，以本方向为主，每月至少 1 个其他方向的 PR，保持广度 |
| 写作与社区 | 6 | 技术文章、设计文档、参加开发者会议与 Slack 讨论 |

这一阶段的评价标准从“能独立完成”升级为“能负责”：能在所选方向提出并实现一个有数据支撑的改进，并能为他人的相关 PR 给出有价值的 review。

## 来源

资源清单与 v2 相同，见 [v2 来源一节](roadmap-v2.md#来源)。v3 仅新增：

- [PyTorch: Custom C++ and CUDA Extensions](https://docs.pytorch.org/tutorials/advanced/cpp_extension.html) · [Custom C++ Operators](https://docs.pytorch.org/tutorials/advanced/cpp_custom_ops.html)
- [learncpp.com](https://www.learncpp.com/)（仅作查阅）

版本说明：SGLang v1.0.0 于 2026-12-04 发布（[发布博客](https://www.lmsys.org/blog/2026-12-04-sglang-v1)）。
