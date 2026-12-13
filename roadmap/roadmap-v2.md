<!--
Import notes
- Source: roadmap-v2.pdf (14 pages), imported on 2026-12-13.
- Status: supplementary reference. roadmap-v3.md is the primary execution roadmap.
- Content is transcribed without summarizing or correcting. Bold-only lines in the PDF are rendered as level-4 headings.
- The final "上一版路线文档" link pointed to a private claude.ai artifact. The URL was removed and the link text kept.
-->

# SGLang 学习路线 v2：从推理系统基础到开源贡献

Dec 13, 2026 · Weijin

## 修订判断

四项修改都成立，我全部采纳，但每一项都做了约束，防止计划膨胀。修订后路线约 26 周完成“广度建设 + 方向探索”，按每周 12–15 小时估算；之后进入方向深入，不设终点。

| 修改意见 | 判断 | 可能的问题 | 取舍 |
| --- | --- | --- | --- |
| 1. PR 研读贯穿全程 | 采纳。尽早看到真实工程问题，能校准“学什么” | 初期看不懂容易挫败，且很耗时 | 每周 1 个精读 + 1–2 个略读，每个限时；PR 与当周主题对齐，按难度分四级；不求读懂全部代码 |
| 2. 加大 GPU 与底层系统比重 | 采纳。这是从“SGLang 贡献者”走向“推理 Infra 工程师”的关键 | CUDA 和体系结构是无底洞，容易先学半年再动手 | 每个知识点绑定一个 SGLang 模块和一个小实验，由问题触发；划定必学 8 项，kernel 编写列为选学，先 Triton 后 CUDA |
| 3. Mini 引擎改为系统工程项目 | 采纳。独立设计才是能力来源 | zero-to-sglang Part II 的代码篇实际是在讲解 mini-sglang 源码，先读就失去了独立设计的意义；项目规模也容易失控 | 每个版本强制“先设计、后对照”；用现成 attention 算子，单卡、单模型族，每版设时间盒 |
| 4. 暂不确定方向 | 采纳。前期广度优先 | 广而不深会导致贡献门槛高、迟迟没有产出 | 第 20–25 周设三轮各 2 周的方向探测，每轮都有实验和产出；你过去的研究方向只作为评估信息，不预设结论 |

另外三个需要你知道的变化：

- **SGLang v1.0.0 已于 2026-12-04 发布。** PyPI 包要求 CUDA 13 驱动，并删除了旧版参数。集群驱动若是 CUDA 12.x，用 v1.0 的 Docker 镜像（仍需支持 CUDA 13 的驱动）或暂时固定 v0.5.23。2026 年 12 月以前的教程和博客，涉及启动参数的内容都要以当前文档为准。
- **“PR 被合并”不再作为里程碑。** 里程碑改为“提交了一个通过自查清单的贡献”，合并时间不受你控制。
- **周期比上一版长。** 这是为了基础扎实；如果求职时间点更早，第 26 周前就有可展示的项目和贡献，可以并行开始投递。

## 总体设计

培养目标是能独立设计、实现、调试和优化推理系统的 AI Inference Infra 工程师；SGLang 是练兵场，不是终点。为此计划由四条主线并行推进，每周都同时涉及四条线，而不是按线依次学完。

| 主线 | 内容 | 主要资源 | 每周时间 |
| --- | --- | --- | --- |
| A 推理系统 | zero-to-sglang 教材 → SGLang 真实源码 | zero-to-sglang、SGLang 文档与源码 | 约 4 小时 |
| B GPU 与底层系统 | 按需学习，每个知识点绑定一个模块和一个实验 | 见“GPU 与底层系统主线” | 约 3 小时 |
| C Mini 引擎项目 | V0–V6 逐版设计、实现、测试、测量 | 自己的代码仓库；mini-sglang 作对照 | 约 4–5 小时 |
| D 真实 PR | 研读 → 复现 → 独立分析 → 贡献 | SGLang 已合并 PR、issue | 约 2–3 小时 |

每周另留约 1 小时写周记。周记是后续写设计文档、issue 和 PR 描述的素材，也是求职时的作品集。

#### 阶段与主线的对应

| 阶段（周） | A 推理系统 | B GPU 与系统 | C Mini 引擎 | D 真实 PR |
| --- | --- | --- | --- | --- |
| P0 准备（1） | Part 0 | 环境与硬件拓扑 | 仓库与测试框架 | 学会读 PR |
| P1 推理基础（2–4） | Part I | GPU 架构、内存层级、Roofline | V0、V1 | L1 理解型 |
| P2 服务与批处理（5–9） | Part II 第 5–6 章、部署与 benchmark | Streams/Events、同步、Profiling、进程与并发 | V2、V3 | L2 对照型 |
| P3 显存与前缀缓存（10–14） | Part II 第 7–8 章 | 内存管理、分页、带宽 | V4、V5 | L2→L3 |
| P4 真实源码与性能（15–19） | 追踪请求、Part II 第 9–10 章、Part IV | CUDA Graph、Triton 入门、NCCL 与 TP | V6（选做） | L3 复现型 + 首次贡献 |
| P5 方向探测（20–25） | Part III 三章 | 按探测方向 | 按需扩展 | L4 独立型 |
| P6 方向深入（26 起） | 所选模块 | 所选方向的进阶内容 | 可作为实验平台 | 持续贡献 |

#### 内容分级规则

- **必学：** 不掌握就无法理解当前阶段的模块，或无法完成当前版本的引擎。每阶段列出，完成后才进入下一阶段。
- **选学：** 能显著加深理解，但不阻塞进度。只有当周有余力，或研读的 PR 用到它时才学。
- **进阶：** 属于某个专业方向的深水区，等 P5 或 P6 确定方向后再学。
- **防膨胀规则：** 一个主题超出时间盒 50% 时，记下未解决的问题，进入下一项；新发现的资源先进“待读清单”，不当周插队。

## 阶段路线

每个阶段列出目标、必学、选学、实践任务和里程碑。B、C、D 三条线的细节分别见后面三节，这里只写该阶段的要求。

### P0 准备（第 1 周）

- **目标：** 环境可用，知道自己的硬件能做什么实验。
- **必学：** zero-to-sglang Part 0.1 与 0.2；SGLang 官方 Install 文档。
- **实践：** 在 A100 和 H20 上分别用 `nvidia-smi` 查驱动支持的 CUDA 版本，用 `nvidia-smi topo -m` 查卡间是 NVLink 还是 PCIe；按驱动版本选 SGLang v1.0 或 v0.5.23；起一个 Qwen3-0.6B 服务。建好 mini 引擎仓库，配好 pytest。
- **里程碑：** 一页“实验环境说明”：卡型、驱动、CUDA、SGLang 版本、卡间互联。以后每个实验都引用它。

### P1 推理基础（第 2–4 周）

- **目标：** 建立 LLM 推理的定量直觉。
- **必学：** Part I 第 1–5 章；GPU 线的架构、内存层级和 Roofline。
- **选学：** DeepLearning.AI 的 SGLang 短课；CS336 第 5 讲（GPUs）。
- **实践：** Mini 引擎 V0、V1。用 V1 测不同序列长度下的 decode 速度，与 Roofline 估算对比。
- **里程碑：** 能用 Roofline 解释“为什么 decode 是 memory-bound、加大 batch 为什么能提升吞吐”，并有自己的测量数据支撑；V1 输出与 HuggingFace 参考实现一致。

### P2 服务与批处理（第 5–9 周）

- **目标：** 理解在线服务的请求流、调度和延迟与吞吐的取舍。
- **必学：** Part II 第 1、5、6 章概念篇；Part IV 第 1 章（Cookbook 部署）；Part I 第 5 章 benchmark 方法在真实服务上的应用；GPU 线的 Streams/Events、CPU-GPU 同步、Profiling、进程与并发。
- **选学：** Part II 第 2 章（请求的一生），可提前到这里粗读。
- **实践：** Mini 引擎 V2、V3。用 `python -m sglang.bench_serving` 在 SGLang 上跑同样的负载，作为参照上限。
- **里程碑：** V3 在泊松到达负载下的 TTFT、TPOT、吞吐曲线，与 V2 对比，并有一份 profile 说明 CPU 调度开销占比。

### P3 显存管理与前缀缓存（第 10–14 周）

- **目标：** 掌握推理系统最核心的资源管理问题。
- **必学：** Part II 第 7、8 章；vLLM 论文 PagedAttention 部分；SGLang 论文 RadixAttention 部分；GPU 线的内存管理。
- **选学：** Part III 第 3 章（分层缓存）；LMSYS 的 Unified Radix Cache 博客。
- **实践：** Mini 引擎 V4、V5。
- **里程碑：** V5 在共享前缀负载下的命中率与 TTFT 改善数据；分配器和 radix tree 的不变量测试全部通过。

### P4 真实源码与性能（第 15–19 周）

- **目标：** 把 mini 引擎里的认识迁移到生产级代码，并完成第一次贡献。
- **必学：** Part II 第 2 章代码篇、第 9 章（多进程与 TP）；Part IV 第 2、3 章；SGLang 贡献指南；GPU 线的 CUDA Graph、NCCL 与 TP、Triton 入门。
- **选学：** Part II 第 10 章（投机解码）；Mini 引擎 V6。
- **实践：** 在 SGLang v1.0 上，沿 HTTP 入口 → TokenizerManager → Scheduler → ModelRunner → Detokenizer 追踪一个请求，并对照你的 V3–V5 写差异笔记；复现一个性能 PR 的 benchmark；从源码安装 SGLang，跑通相关单元测试。
- **里程碑：** 一张自己画的 SGLang 请求链路图，标出每个进程的职责、排队点和 KV 分配释放点；提交第一个通过自查清单的贡献（文档、测试、可复现的 issue 或小修复均可）。

### P5 方向探测（第 20–25 周）

三轮探测，每轮 2 周，细节见“方向探索与评估”。必学是每轮所选方向对应的 Part III 章节。

- **里程碑：** 三份探测报告和一张评估表，由你自己做方向决定。

### P6 方向深入（第 26 周起）

- **目标：** 在所选方向形成深度，从“修小问题”走向“负责一个特性或一类问题”。
- **实践：** 认领 Roadmap 或 issue 中该方向的任务；学习该方向的进阶内容；持续写技术笔记或博客。
- **里程碑：** 在该方向有多个有实质价值的贡献，维护者在相关问题上会找你讨论。不设数量指标。

## PR 研读主线

从第 1 周开始，每周研读 2–3 个已合并的 SGLang PR：1 个精读（约 90 分钟），1–2 个略读（每个约 30 分钟）。选 PR 的第一原则是与当周主题对齐：本周在写 continuous batching，就读调度器的 PR。

#### 精读模板（每个精读 PR 写一页笔记）

1. **动机：** 解决了什么问题？问题是怎么被发现的（issue、profile、用户报错）？
2. **模块与背景：** 涉及哪些模块？理解它需要哪些知识？对应本计划的哪一章或哪个 GPU 知识点？
3. **改动与取舍：** 核心改动是什么？还有什么其他做法，作者为什么没选？
4. **验证：** 如何证明正确性（单测、gsm8k 等精度检查）？如何证明性能（局部 kernel 时间、端到端吞吐、测试条件是否可比）？验证有什么漏洞？
5. **Review：** 维护者提了什么意见？作者怎么改的？哪些意见是你自己也能提前想到的？
6. **迁移：** 这个改动的思路能否用在你的 mini 引擎上？

#### 按阶段分级

| 级别 | 阶段 | PR 类型 | 要求 |
| --- | --- | --- | --- |
| L1 理解型 | P0–P1 | 文档修正、补单测、小 bug 修复、benchmark 报告充分的性能 PR | 只要求读懂模板第 1、4、5 项，代码看懂多少都行 |
| L2 对照型 | P2–P3 | 调度器、服务层、缓存、内存池相关 PR | 读懂核心 diff，与自己同期写的 mini 引擎对照 |
| L3 复现型 | P4 | 有 profile 或 benchmark 的性能 PR、带回归测试的 bug 修复 | 在自己的 GPU 上复现原问题或性能数字，对差异做分析 |
| L4 独立型 | P5–P6 | 探测方向内的特性 PR、RFC 与进行中的 PR | 先只看 issue 写自己的方案，再看 PR；先写自己的 review 意见，再对照真实 review |

#### 已核实的起步案例

| PR | 内容 | 适合阶段 | 研读重点 |
| --- | --- | --- | --- |
| [#13587](https://github.com/sgl-project/sglang/pull/13587) | 把 MoE 对齐 kernel 中的单独 padding kernel 去掉，局部从约 7.8μs 降到 6.5μs，2025-11-21 合并 | P1 略读，P4 精读并复现 | zero-to-sglang Part IV 第 2 章整章拆解了它：局部提升 16.7% 不等于端到端提升，没有多次运行的分布不足以证明小幅提升 |
| [#21206](https://github.com/sgl-project/sglang/pull/21206) | Unified Radix Cache：用一棵 radix tree 统一 Full、SWA、Mamba 三类缓存 | P3 精读 | 先读 [LMSYS 博客](https://lmsys.org/blog/2026-08-11-unified-radix-cache/) 再看 diff；对比你的 V5 只支持全注意力时的设计 |
| [#29173](https://github.com/sgl-project/sglang/pull/29173) | 会话感知的淘汰策略，附 benchmark 记录 | P3 略读，P5 可精读 | 淘汰策略如何用数据证明价值；与 Agent Serving 方向相关 |
| [#11214](https://github.com/sgl-project/sglang/pull/11214) | Mamba 混合模型的 radix cache 初版 | P3–P4 精读 review | review 讨论很密：预填充开销、高并发下的命中率、与投机解码的兼容、要求补端到端测试。阅读前先确认其最终状态 |

#### 持续找 PR 的方法

- **按模块看提交历史：** 在本地仓库用 `git log --oneline -- python/sglang/srt/mem_cache/`（换成当周模块的目录）。SGLang 采用 squash 合并，提交标题末尾一般带 PR 编号。这是最精准的“与当周主题对齐”的方法。
- **顺着文章找：** LMSYS 博客、Release Notes 和 zero-to-sglang 各章会引用关键 PR，这些通常是经过筛选的高价值 PR。
- **按标题类型搜：** 在 GitHub 搜索框用 `repo:sgl-project/sglang is:pr is:merged` 加关键词，例如 `[Fix]`、`radix`、`scheduler`、`cuda graph`。
- **看维护者：** 仓库 `.github/MAINTAINER.md` 按模块列出维护者，可以顺着某个模块维护者的 review 记录读。

从 P4 起，D 线的时间逐步从“读”转向“做”：复现 issue、写最小复现、提交贡献。提交前用这份自查清单：问题真实且有人关心；只解决一个问题；有能区分新旧行为的测试；性能数据注明硬件、版本、负载和重复次数；写明没测的部分；用 AI 辅助的代码自己能逐行解释。

## GPU 与底层系统主线

这条线不要求先学完 CUDA。每个主题都由一个 SGLang 里的具体问题触发，并用一个小实验验证。必学共 9 项（表中 8 项，另 1 项见表下），学到“能解释并能测量”即可；写 kernel 属于选学。

#### 必学（按触发顺序）

| 主题 | 在 SGLang 中触发它的问题 | 阶段 | 小实验 | 资源 |
| --- | --- | --- | --- | --- |
| GPU 架构：SM、Warp、Tensor Core | 为什么 attention 后端要分块、为什么 batch 大小影响利用率 | P1 | 对照 A100 与 H20 的规格表，列出 SM 数、算力、带宽、显存 | zero-to-sglang Part I 第 3 章；[Modal GPU Glossary](https://modal.com/gpu-glossary) |
| 内存层级：HBM、L2、Shared Memory、寄存器、带宽 | KV Cache 读取为什么是 decode 瓶颈 | P1 | 用 PyTorch 大张量拷贝测实际 HBM 带宽，对比标称值 | 同上；[Horace He: Making Deep Learning Go Brrrr](https://horace.io/brrr_intro.html) |
| Compute-bound 与 Memory-bound、Roofline | 选 batch size、判断量化或算子融合是否有收益 | P1 | 在两张卡上画 matmul 的 Roofline，标出 prefill 与 decode 的位置 | Part I 第 2 章；[How to Scale Your Model: Rooflines](https://jax-ml.github.io/scaling-book/roofline) |
| CUDA Streams、Events、CPU-GPU 同步 | 正确计时；`.item()`、`.tolist()` 造成的隐式同步；overlap 调度为什么能隐藏 CPU 开销 | P2 | 用 CUDA Event 计时并与 `time.time()` 对比；在 V3 中定位一处隐式同步 | [PyTorch CUDA semantics](https://docs.pytorch.org/docs/stable/notes/cuda.html)；GPU MODE 第 1 讲 |
| Profiling：torch.profiler、Nsight Systems | 一切性能判断的前提 | P2 | 对 V3 的一次 decode step 抓 trace，算出 CPU 与 GPU 各自耗时 | Part IV 第 2 章；GPU MODE 第 1、16 讲 |
| 进程、IPC、并发与 asyncio | SGLang 为什么把 TokenizerManager、Scheduler、Detokenizer 拆成多进程并用消息队列通信 | P2 | 给 V2 的服务加流式输出和请求取消；对比单进程与多进程在 tokenize 密集负载下的差异 | Part II 第 5 章；[OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) 进程与并发部分 |
| 内存管理：分页、碎片、PyTorch 缓存分配器 | Paged KV、token 级内存池、引用计数 | P3 | 在 V4 中统计碎片率；观察 `torch.cuda.memory_stats` | OSTEP 虚拟内存部分；Part II 第 7 章 |
| CUDA Graph | decode 阶段的 kernel launch 开销；SGLang 的 CUDA Graph 捕获与 padding 到固定 batch 大小 | P4 | 给 V3 的 decode 用 `torch.cuda.graphs` 录制，测小 batch 下的提升 | PyTorch CUDA semantics 中 CUDA Graphs 一节 |

第 9 项“PCIe、NVLink、NCCL 与跨卡通信”在 P4 学到原理层：理解 TP 的 all-reduce 在哪里发生、为什么 decode 小 batch 时通信占比高。实验：用 nccl-tests 或 `torch.distributed` 在你的多卡机器上测 all-reduce 带宽，并对比 SGLang TP=1/2/4 的吞吐。资源：Part II 第 9 章、Part III 第 4 章、GPU MODE 第 17 讲、[ML Engineering](https://github.com/stas00/ml-engineering) 网络章节。更深的 EP、PD 分离 KV 传输留给 Distributed 方向。

#### 选学：Kernel 入门（P4 起，先 Triton 后 CUDA）

- 目标是能读懂 SGLang 里的 Triton 和 CUDA kernel，并能写简单的融合算子，不是成为 kernel 专家。
- 练习：用 Triton 写 vector add、softmax、融合 RMSNorm，并与 PyTorch 实现对比带宽利用率；可选完成 CS336 Assignment 2 里的 Triton FlashAttention2。
- 资源：[Triton 官方教程](https://triton-lang.org/main/getting-started/tutorials/index.html)；[GPU MODE lectures](https://github.com/gpu-mode/lectures)（第 3–5 讲 CUDA 入门、第 8 讲性能清单、第 14 讲 Triton、第 35 讲 SGLang 性能优化，视频在 YouTube @GPUMODE）；[Stanford CS336](https://cs336.stanford.edu/) 第 5–7、10 讲。
- 书：[PMPP 第 5 版](https://shop.elsevier.com/books/programming-massively-parallel-processors/hwu/978-0-443-43900-1)（2026 年出版，新增 LLM 相关章节），当作查阅用的参考书，不要从头读到尾。

#### 进阶（选定方向后再学）

- Attention Kernel 方向：FlashAttention 原理与 FA3（GPU MODE 第 12、36 讲）、FlashInfer（第 40 讲）、CUTLASS/CuTe、Hopper 特性（TMA、WGMMA）。
- Quantization 方向：FP8 GEMM、低比特 kernel（第 7、34 讲）。H20 是 Hopper，支持 FP8；A100 不支持原生 FP8；FP4 需要 Blackwell。
- Distributed 方向：NCCL 与 NVSHMEM（第 67 讲）、RDMA、EP 的 all-to-all。
- 中文参考：SGLang kernel 维护者 BBuf 的 [how-to-optim-algorithm-in-cuda](https://github.com/BBuf/how-to-optim-algorithm-in-cuda) 笔记合集。

## Mini 推理引擎项目

这是一个自己设计的系统工程项目，不是复刻教程。zero-to-sglang Part II 的代码篇实际是在讲解 mini-sglang 的源码，所以每个版本都要先设计、后对照：先只读概念篇，自己写完，再读代码篇和 mini-sglang 对照。

#### 规模控制

- 单卡、单模型族（Qwen3-0.6B 开发，Qwen3-8B 做性能测试），只做 greedy 与基础采样。
- Attention 先用 PyTorch 实现，V4 起改用 FlashInfer 等现成的 paged attention 接口，不自己写算子。
- 总代码量控制在约 3000 行以内（mini-sglang 约 5000 行，是上限参照）。
- 每个版本有时间盒，超出 50% 就对照参考实现完成，并在总结里写下卡住的原因。

#### 版本规划

| 版本 | 解决的问题 | 概念参考（先读） | 对照参考（后读） | 正确性测试 | 性能验证 | 时间盒 |
| --- | --- | --- | --- | --- | --- | --- |
| V0 朴素生成 | 自己写 forward 与采样循环，每步重算整个序列 | Part II 第 1、3 章 | 第 3 章代码篇 | logits 与 HuggingFace 实现在容差内一致 | 生成速度随长度的变化 | 1 周 |
| V1 KV Cache | 消除重复计算 | Part I 第 4 章、Part II 第 4 章 | 第 4 章代码篇 | 输出与 V0 逐 token 一致 | 每 token 延迟随长度变化，与 Roofline 估算对比 | 1.5 周 |
| V2 静态批处理 + 服务 | 单请求无法利用 GPU；需要在线服务接口 | Part II 第 5 章 | 第 5 章代码篇 | 批内结果与单请求结果一致；流式和取消正确 | 吞吐随 batch 大小变化；观察 padding 浪费与队头阻塞 | 2 周 |
| V3 Continuous Batching | 静态批处理中短请求被长请求拖住 | Part II 第 6 章 | 第 6 章代码篇、mini-sglang 调度器 | 随机到达的请求输出与逐个运行一致 | 泊松负载下 TTFT、TPOT、吞吐与 V2 对比；profile CPU 调度开销 | 2.5 周 |
| V4 Paged KV Cache | 连续分配造成显存碎片，限制并发 | Part II 第 7 章、vLLM 论文 | mini-sglang 内存池（第 7 章没有代码篇，最适合独立设计） | 分配器不变量：无泄漏、无重复分配、释放后可复用 | 固定显存下的最大并发数 | 2.5 周 |
| V5 Radix Cache | 共享前缀被重复计算 | Part II 第 8 章、SGLang 论文 | 第 8 章代码篇、mini-sglang radix cache | 随机操作序列下与朴素前缀字典结果一致；被引用的节点不会被淘汰 | 多轮对话或 few-shot 负载下的命中率与 TTFT | 2.5 周 |
| V6 Chunked Prefill（选做） | 长 prompt 的 prefill 阻塞 decode，拉高尾延迟 | mini-sglang 介绍、SGLang 文档 | mini-sglang 实现 | 分块前后输出一致 | 混入长 prompt 时 TPOT P99 的变化 | 2 周 |

张量并行（Part II 第 9 章）和投机解码（第 10 章）只读不写，CUDA Graph 作为 GPU 线的小实验加到 V3 上即可。

#### 每个版本的七步流程（每版产出一份 1–2 页的设计记录）

1. **问题：** 用上一版的测量数据说明它的问题，而不是只引用教程的说法。
2. **原理：** 读概念篇或论文，用自己的话写出新技术的核心思想。
3. **设计与实现：** 不看参考代码，先写接口和数据结构设计，再实现简化版本。
4. **对照：** 读代码篇和 mini-sglang，列出参考实现与你的设计的差异，判断哪些是你的缺陷、哪些只是不同取舍。
5. **测试：** 写出上表的正确性测试，以后每版都要继续通过。
6. **测量：** 在适用时做 benchmark 或 profile，与上一版对比，注明硬件、负载和重复次数。
7. **总结：** 写下设计取舍、适用场景与局限，以及 SGLang 生产实现多做了什么。

**硬件安排：** V0–V2 的大部分开发可在 CPU 或任意一张卡上完成；性能测试固定在同一张 A100 上，保证版本间可比；V3 和 V5 的关键测试再在 H20 上跑一次，作为“不同 Roofline 下结论是否改变”的练习。

## 方向探索与评估

方向由你在第 25 周前后自己决定。P1–P4 已经让你对 KV Cache、调度、显存、性能分析都有了一手经验；P5 再从下表中挑三个，每个用 2 周做一轮探测。建议至少有一个是你以前没做过研究的方向。

| 候选方向 | 核心问题 | 探测阅读 | 探测实验（在你的硬件上可行） |
| --- | --- | --- | --- |
| KV Cache 与分层缓存 | 缓存复用、淘汰、GPU/CPU/外部存储分层 | Part III 第 3 章；Unified Radix Cache 博客 | 在 A100 上开关 HiCache，测多轮对话负载的命中率与 TTFT |
| Scheduler 与服务 | 调度策略、overlap、尾延迟、SLO | Scheduler 相关 PR；Awesome-ML-SYS-Tutorial 的 Scheduler 演进笔记 | 开关 overlap 调度，测 CPU 开销与 TPOT |
| Attention Kernel | 分块计算、后端选择、硬件特性 | Part III 第 1 章；GPU MODE 第 12、40 讲 | 在 H20 上比较 FlashInfer、Triton、FA3 后端在不同长度下的性能 |
| Quantization | 精度与速度、容量的取舍 | Part III 第 2 章 | 在 H20 上对比 BF16 与 FP8 的吞吐、KV 容量与 gsm8k 精度 |
| Distributed Inference | TP、DP Attention、EP、PP、PD 分离 | Part III 第 4、5 章；LMSYS 的 H20 PD 优化博客 | 单机多卡上比较 TP 与 DP Attention；若有两台机器再试 PD 分离 |
| Agent Serving | 多轮、工具调用、会话级缓存与调度 | PR #29173；关于 agentic KV caching 的 roadmap issue #21846 | 用模拟的 agent 多轮 trace 测缓存命中与排队延迟 |
| RL Infra | Rollout 吞吐、权重更新、训推一致性 | LMSYS 的 [True On-Policy RL with SGLang and Miles](https://lmsys.org/blog/2026-11-23-miles-true-on-policy/) | 跑一个小模型的在线权重更新流程，测更新耗时 |

**每轮探测的产出：** 精读 2–3 个该方向的 PR（L4 方式）；完成一个实验并写报告；尝试一个小贡献或一份带复现的 issue 分析。

#### 评估表（每轮结束当天填，每项 1–5 分，并写一句理由）

| 方向 | 兴趣与投入感 | 能力匹配与学习曲线 | 硬件可及性 | 社区需求 | 就业需求 | 可迁移性 | 备注 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 第 1 轮： | | | | | | | |
| 第 2 轮： | | | | | | | |
| 第 3 轮： | | | | | | | |

维度说明：“社区需求”看 SGLang Roadmap 和开放 issue 里该方向的数量；“就业需求”看你目标公司的招聘要求；“可迁移性”指离开 SGLang 后这些能力是否仍然有用。你以前的研究经历只体现在“能力匹配”一项里，不单独加权。探测之后仍不确定也正常，可以选得分最高的两个各再做一个真实贡献后再定。

## 每周节奏与里程碑

#### 一周模板（约 12–15 小时）

| 时段 | 内容 | 时长 |
| --- | --- | --- |
| 周一 | 定本周主题；选好 2–3 个与主题对齐的 PR；读教材对应章节 | 2 小时 |
| 周二至周四 | Mini 引擎开发；GPU 线的主题与小实验 | 6–7 小时 |
| 周五 | PR 精读 1 个 + 略读 1–2 个 | 2–3 小时 |
| 周末 | 在 GPU 上跑本周的 benchmark 或 profile；写周记 | 2–3 小时 |

#### GPU 实验原则

- 开发与正确性测试用小模型和任意一张卡；性能实验批量放在周末，用脚本一次跑完，结果自动写入 CSV。
- 每个性能数字至少重复 3 次，记录均值和波动；对比实验只改一个变量，硬件、版本、负载写在结果旁边。
- A100 作为固定基准卡；H20 用于 FP8、FA3 和“不同 Roofline”对比；H100/H200 到手后用于方向深入阶段。

#### 里程碑清单

- [ ] P0：实验环境说明完成，SGLang 服务在两类卡上跑通
- [ ] P1：V1 完成，有一份用实测数据支撑的 Roofline 分析
- [ ] P2：V3 完成，有 V2/V3 对比曲线和一份 CPU 开销 profile
- [ ] P3：V5 完成，不变量测试通过，有命中率与 TTFT 数据
- [ ] P4：SGLang 请求链路图完成；复现过一个性能 PR；提交了第一个通过自查清单的贡献
- [ ] P5：三份探测报告与评估表完成，做出方向选择
- [ ] 作品集：Mini 引擎仓库（含每版设计记录与 benchmark）、PR 研读笔记、至少一篇带数据的技术文章

每个阶段结束时做一次 30 分钟回顾：哪些内容超时、为什么；下一阶段是否需要调整比重。计划服务于能力增长，可以改。

## 来源

以下资源于 2026-12-09 至 12-13 核实存在；Triton 教程与 PyTorch 文档为官方常设页面。

- [zero-to-sglang 仓库](https://github.com/datawhalechina/zero-to-sglang) · [在线阅读](https://datawhalechina.github.io/zero-to-sglang/eng/)：全部章节 2026-11 完成；Part II 代码篇基于 mini-sglang 源码
- [zero-to-sglang Part IV 第 2 章：Profiling and Trace Analysis](https://github.com/datawhalechina/zero-to-sglang/blob/main/course-material/eng/part4/Chapter2_Profiling-and-Trace-Analysis.md)
- [mini-sglang](https://github.com/sgl-project/mini-sglang) · [Mini-SGLang 博客](https://lmsys.org/blog/2025-12-17-minisgl)
- [SGLang v1.0 发布博客](https://www.lmsys.org/blog/2026-12-04-sglang-v1) · [Release Notes](https://github.com/sgl-project/sglang/releases)
- [SGLang 贡献指南](https://docs.sglang.io/docs/developer_guide/contribution_guide) · [Learn More](https://docs.sglang.io/references/learn_more.html) · [Roadmap](https://roadmap.sglang.io/)
- [Unified Radix Cache 博客](https://lmsys.org/blog/2026-08-11-unified-radix-cache/)
- [SGLang 论文 arXiv 2312.07104](https://arxiv.org/abs/2312.07104) · [vLLM/PagedAttention 论文 arXiv 2309.06180](https://arxiv.org/abs/2309.06180)
- [Modal GPU Glossary](https://modal.com/gpu-glossary) · [Making Deep Learning Go Brrrr](https://horace.io/brrr_intro.html) · [How to Scale Your Model](https://jax-ml.github.io/scaling-book)
- [GPU MODE lectures](https://github.com/gpu-mode/lectures) · [Stanford CS336](https://cs336.stanford.edu/) · [PMPP 第 5 版](https://shop.elsevier.com/books/programming-massively-parallel-processors/hwu/978-0-443-43900-1)
- [Triton 教程](https://triton-lang.org/main/getting-started/tutorials/index.html) · [PyTorch CUDA semantics](https://docs.pytorch.org/docs/stable/notes/cuda.html) · [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) · [ML Engineering](https://github.com/stas00/ml-engineering)
- [how-to-optim-algorithm-in-cuda](https://github.com/BBuf/how-to-optim-algorithm-in-cuda) · [Awesome-ML-SYS-Tutorial](https://github.com/zhaochenyang20/Awesome-ML-SYS-Tutorial)
- 上一版路线文档
