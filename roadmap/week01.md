# Week 1: Foundations & Mini Engine V0

- **依据：** [roadmap-v3.md](roadmap-v3.md) 阶段一 · 第 1 周（主要）；[roadmap-v2.md](roadmap-v2.md) P0/P1、Mini 引擎版本规划、PR 研读主线（补充）
- **总时间预算：** 40 小时（5 天 × 8 小时）
- **状态：** 计划已建立，尚未开始。开始日期待定。Week 1 在初始 Git commit 与 push 验证完成后开始。
- **前提：** GPU 资源与软件兼容性尚未验证。本计划不预设任何安装版本，也不假设任何 SGLang 版本（包括 v0.5.23）支持现有 CUDA 环境；版本选择在 W1-T01 中根据实测结果与官方安装要求决定。

## 1. 本周目标

1. 建立可复现的实验环境，并写出《实验环境说明》。
2. 独立设计并实现 Mini Engine V0：Qwen3 forward 加 greedy generation，不使用 KV Cache；输出与 HuggingFace 一致。
3. 用 Triton 和 CUDA 各实现一次 Vector Add，通过 PyTorch C++/CUDA Extension 加载 CUDA 版本，并测量有效带宽。
4. 完成 V0 后，对照 SGLang 的 Qwen3 实现。
5. 完成 2–3 个 L1 PR 研读。

v3 规定的本周产出：

- 实验环境说明
- V0 与 HuggingFace 输出一致
- Vector Add 达到的带宽占峰值的比例及原因

## 2. 时间分配

| 类别 | 小时 | 对应任务 |
| --- | ---: | --- |
| 环境配置与资源检查 | 5 | W1-T01 |
| 理论与 GPU 基础 | 5 | W1-T02 |
| Mini Engine V0 | 12 | W1-T03、W1-T04 |
| Kernel 与底层系统 | 6 | W1-T05、W1-T06 |
| SGLang 源码对照 | 4 | W1-T08 |
| Benchmark | 3 | W1-T07 |
| PR 研读 | 2 | W1-T09 |
| 验收与周记 | 1 | W1-T10 |
| 弹性时间（Day 5） | 2 | 先补未完成的必做任务，再做选做任务 |
| **合计** | **40** | |

## 3. 工作原则（本周适用）

- **先设计、后实现、再对照。** 适用于 V0、Triton Vector Add 和 CUDA Vector Add：
  - 先写出接口与数据结构设计，再实现。
  - 只有在自己的实现通过测试之后，才阅读完整参考实现，包括 SGLang、mini-sglang 和 zero-to-sglang 代码篇。
- **允许提前学习的资料：** 学习不熟悉的语言、API 或编程模型时，可以在实现前学习官方教程和最小示例，包括 PyTorch、Triton（含官方教程）、CUDA Programming Guide、PyTorch C++/CUDA Extension 教程，以及模型 config 和权重格式说明。
- **核心实现必须独立完成：** 独立设计、独立编写，不复制完整的参考解；实现时不对照教程代码逐行编写。
- **时间盒：** 任何主题超出时间盒 50% 时，记下未解决的问题，进入下一项（v2 防膨胀规则）。
- **记录实验条件：** 每个性能数字都注明硬件、软件版本、输入规模、warm-up 次数、重复次数和波动。
- **敏感信息：** 不记录主机名、IP、用户名、集群分区名或访问凭证；只记录 GPU 型号与软件版本。

## 4. 必做任务

### W1-T01：环境与 GPU 资源检查（5h）

**内容**

- **GPU 资源：** 确认可用的卡型（A100 / H20）、数量、同机卡间互联、使用方式（独占或排队）以及预计可用卡时。
- **驱动与 CUDA：**
  - 用 `nvidia-smi` 查看驱动支持的 CUDA Version。
  - 用 `nvcc --version` 查看 CUDA Toolkit 版本（若已安装）。
  - 用 `nvidia-smi topo -m` 查看卡间是 NVLink 还是 PCIe。
- **软件栈：** 记录 Python、PyTorch（及其编译所用的 CUDA 版本）、Triton 的版本，以及 C++ 编译器（gcc/g++）和 `ninja` 是否可用。
- **Profiling 工具：**
  - Nsight Systems（`nsys`）是否可用。
  - Nsight Compute（`ncu`）是否有硬件计数器权限。权限需等 W1-T06 完成后，用 Vector Add 实际跑一次 `ncu` 来确认。
- **SGLang：**
  - 先检查 GPU 驱动、CUDA Toolkit、PyTorch 的兼容性，以及 SGLang 官方安装要求，再选择实际安装的 SGLang 版本。不假设 v0.5.23 支持现有 CUDA 12 环境；v3 中的 v0.5.23 回退方案需经官方要求和实测确认后才能采用。
  - 从源码安装 SGLang，启动 Qwen3-0.6B 服务，并发送一个请求验证输出。
  - 以当前官方 Install 文档为准；2026-12 以前的教程中涉及启动参数的内容不可直接照搬。

**Acceptance criteria**

- [ ] 完成《实验环境说明》（建议路径 `experiments/environment.md`），包含：卡型、数量、驱动版本、驱动支持的 CUDA Version、CUDA Toolkit、PyTorch、Triton、SGLang 版本（含 commit hash）、编译工具链、卡间互联、`nsys` 和 `ncu` 的可用性。
- [ ] SGLang 从源码安装成功；Qwen3-0.6B 服务能返回正确响应。记录启动命令。
- [ ] 版本选择写明理由，并附依据：`nvidia-smi` 与 CUDA Toolkit 的实测结果、PyTorch 兼容性、SGLang 官方安装要求。
- [ ] 任何不可用项都记录在 Blockers 中，并写明 v3 中对应的替代方案（见第 8 节）。

### W1-T02：理论与 GPU 基础（5h）

**阅读范围**

- zero-to-sglang Part 0
- zero-to-sglang Part I 第 1–3 章，包括 GPU 架构和内存层级
- V0 对应的 Part II 概念篇：第 1、3 章。只读概念篇，不读代码篇。
- GPU 补充资料（v2 GPU 主线）：
  - GPU 架构（SM、Warp、Tensor Core）：Modal GPU Glossary
  - 内存层级（HBM、L2、Shared Memory、寄存器）：Horace He: Making Deep Learning Go Brrrr

**Acceptance criteria**

- [ ] 一页笔记（`notes/`），不看资料能回答以下问题：
  - Qwen3 decoder layer 的组成与数据流：Embedding、RMSNorm、Attention（含 GQA、RoPE）、MLP（SwiGLU）、LM head。
  - 不使用 KV Cache 时，生成第 t 个 token 的计算量与序列长度的关系。
  - SM、Warp 和 HBM 的含义；为什么 element-wise 算子受带宽限制。
- [ ] 列出 A100 与 H20 的 SM 数、HBM 容量与标称带宽，并注明数据来源。

### W1-T03：Mini Engine V0 设计与实现（约 9h）

**范围**

- 单卡、Qwen3-0.6B。
- 自己实现 Qwen3 forward（attention 可以用 PyTorch 基本算子实现）。
- greedy generation 循环：每步重算整个序列，不使用 KV Cache。V0 的必做范围只有 greedy；基础随机采样是选做（W1-O04）。
- 可以使用 HuggingFace 或 safetensors 加载权重和 tokenizer。不可使用 HuggingFace 的 model forward 或 `generate` 代替核心实现。

**步骤**（v2 七步流程的前三步）

1. **问题：** V0 要解决什么，以及明确不解决什么。
2. **原理：** 用自己的话写出 decoder-only 模型的推理过程。
3. **设计与实现：** 先写接口与数据结构设计，至少覆盖：
   - 模型配置
   - 权重名称映射与加载
   - 各层模块划分
   - RoPE 的计算方式
   - generation loop 的输入输出与停止条件

   设计完成后再实现。

**Acceptance criteria**

- [ ] 设计记录（建议路径 `mini-engine/design/v0.md`）在实现开始前写出接口与数据结构部分。
- [ ] 代码位于 `mini-engine/`，不依赖 HuggingFace 的 forward 或 `generate`。
- [ ] 能对任意 prompt 生成指定数量的 token，并正确处理 EOS 和最大长度。
- [ ] 用 pytest 建立测试框架（v2 P0：建好仓库，配好 pytest）。

### W1-T04：V0 数值正确性验证（约 3h）

**内容**

- 与 HuggingFace 参考实现对比：
  - 同一输入下的 logits
  - greedy 生成的 token 序列
- 先用 fp32 做严格对比，再记录 bf16/fp16 下的偏差。

**Acceptance criteria**

- [ ] pytest 测试覆盖以下三类输入：
  - **正常输入：** 多个不同长度的 prompt。
  - **边界输入：** 单 token prompt，以及接近配置上限的长度（在显存允许范围内）。
  - **失败输入：** 空输入或非法参数时给出明确错误。
- [ ] logits 对比记录 max abs diff 与 max rel diff。容差阈值在测试中写明，并在设计记录中解释取值理由。
- [ ] fp32 下若干 prompt 的 greedy 生成序列与 HuggingFace 逐 token 一致。若出现分歧，记录分歧位置和原因分析。
- [ ] 所有测试在固定随机种子下可重复通过。

### W1-T05：Triton Vector Add（约 2h）

**内容**

- 可以先学习 Triton 官方教程和最小示例，掌握编程模型；然后独立实现 vector add kernel，包括 grid 划分、`BLOCK_SIZE` 和边界 mask，不复制教程代码。
- 通过测试后，再对照 Triton 官方教程的 vector add，记录差异。

**Acceptance criteria**

- [ ] 代码位于 `kernels/`。
- [ ] 与 PyTorch `a + b` 对比的正确性测试，至少覆盖：
  - 非 `BLOCK_SIZE` 整除的尺寸
  - 长度为 1 的输入
  - 大尺寸输入
  - 至少两种 dtype
- [ ] 对照官方教程后，写下差异及原因。

### W1-T06：CUDA Vector Add + PyTorch C++/CUDA Extension（约 4h）

**内容**

- 独立编写 CUDA kernel：线程索引、grid/block 配置、边界检查。
- 用 PyTorch C++/CUDA Extension 编译并加载，在 Python 中以 tensor 调用。
- 参考资料：PyTorch Custom C++ and CUDA Extensions；Custom C++ Operators。C++ 语法问题查 learncpp。

**Acceptance criteria**

- [ ] CUDA 版本能从 Python 调用，并通过与 W1-T05 相同的正确性测试，包括非整除尺寸。
- [ ] C++ 侧对输入做基本检查：device、dtype、contiguous、shape 一致。不满足时抛出明确错误，并有对应的失败测试。
- [ ] 记录编译方式（JIT 或 setup）和编译环境。
- [ ] 对 CUDA Vector Add 跑一次 `ncu`，确认 Nsight Compute 权限；结果写回《实验环境说明》。

### W1-T07：Vector Add 带宽测量（3h）

**内容**

- 有效带宽计算公式：`(读字节 + 写字节) / kernel 时间`。
- 计时规则：
  - 使用 CUDA Event 或 `triton.testing.do_bench`。
  - 必须包含 warm-up。
  - 每个尺寸至少重复 3 次，记录均值与波动。
- 对比对象：
  - Triton 版本
  - CUDA 版本
  - PyTorch 原生 `a + b`
- 两个参照值：
  - 硬件标称 HBM 带宽
  - 实测带宽基准：用 PyTorch 大张量拷贝测得的实际 HBM 带宽（v2 GPU 主线小实验）
- 尺寸范围：从小到大覆盖多个数量级，观察小尺寸下 launch 开销的影响。

**Acceptance criteria**

- [ ] benchmark 脚本与原始结果（CSV）位于 `experiments/`，可一键重跑。
- [ ] 结果表包含：尺寸、各实现的 kernel 时间、有效带宽、占标称峰值的比例、占实测峰值的比例、波动。
- [ ] 一段用 Roofline 和带宽受限解释结果的文字：为什么 vector add 受带宽限制；为什么达不到标称峰值；小尺寸时为什么效率低。
- [ ] 记录完整实验条件：卡型、驱动、CUDA、PyTorch、Triton 版本、dtype、warm-up 次数、重复次数，以及是否与其他任务共享 GPU。

### W1-T08：SGLang Qwen3 源码对照（4h）

**前置条件：** W1-T04 通过。V0 未完成前不阅读 SGLang 模型实现。

**内容**

- 阅读 SGLang 的 `models/qwen3.py`（v0.5 时期位于 `python/sglang/srt/` 下，v1.0 以实际仓库为准），重点看 forward。
- 从三个方面与 V0 对比：
  - **层结构：** 模块划分；QKV、gate/up 是否融合；norm 的位置。
  - **RoPE：** 计算与缓存方式、作用位置。
  - **权重加载：** 名称映射、融合权重的拆分与合并、dtype 处理。

**Acceptance criteria**

- [ ] 差异笔记补入 V0 设计记录的“对照”一节（七步流程第 4 步）。
- [ ] 每个差异标注为“我的缺陷”或“不同取舍”，并说明理由。
- [ ] 至少列出 SGLang 为生产场景多处理的情形（七步流程第 7 步的素材）。
- [ ] 记录所读 SGLang 版本的 commit hash。

### W1-T09：L1 PR 研读（2h）

**内容**

- 共研读 2–3 个已合并 PR，L1 理解型（v2 PR 分级），包括 [#13587](https://github.com/sgl-project/sglang/pull/13587)。
- 其余 PR 自选，选择标准：
  - 类型属于文档修正、补单测、小 bug 修复，或 benchmark 报告充分的性能 PR。
  - 尽量与本周主题相关：模型实现、权重加载、环境/安装。
  - 查找方法：用 `git log --oneline -- <本周模块目录>` 按模块查提交历史。
- 每个 PR 约 30 分钟，属于略读。

**Acceptance criteria**

- [ ] 每个 PR 一份笔记，位于 `notes/`，覆盖精读模板第 1 项（动机）、第 4 项（验证）、第 5 项（Review）。代码看懂多少都行。
- [ ] #13587 的笔记记录：局部提升（约 7.8μs → 6.5μs）的测量方式。为什么局部提升不等于端到端提升，留到 P4 精读时再深入。

### W1-T10：验收与周总结（1h）

**Acceptance criteria**

- [ ] 逐项核对本周必做任务的 acceptance criteria，未完成项写明原因并列入 Carryover。
- [ ] 能力里程碑“独立设计”（v3：每个版本检验）：
  - V0 的接口与数据结构设计写于阅读参考实现之前。
  - 对照后的主要差异都能说清是缺陷还是取舍。
- [ ] 按 `weekly/template.md` 完成 `weekly/week01.md`，记录各类别的实际工时。
- [ ] 每日记录写入 `journal/week01/`。
- [ ] 更新 `PROGRESS.md`。

## 5. 选做任务

只在必做任务完成且有余力时做，不影响本周验收。

| 编号 | 任务 | 来源 |
| --- | --- | --- |
| W1-O01 | 测量 V0 生成速度随序列长度的变化（无 KV Cache 时的增长趋势） | v2 V0 性能验证 |
| W1-O02 | 在第二种卡型（A100 / H20）上重复 W1-T07，对比带宽 | v3“两类卡” |
| W1-O03 | 用 `ncu` 查看 Vector Add 的内存吞吐指标，与 CUDA Event 计时结果对照 | v3 GPU 资源 |
| W1-O04 | 在 greedy 之外加入基础采样（temperature、top-k） | v2 规模控制：greedy 与基础采样 |
| W1-O05 | 第 3 个 L1 PR | v3 第 1 周：L1 略读 2–3 个 |
| W1-O06 | CS336 第 5 讲（GPUs） | v2 P1 选学 |

## 6. 每日安排（可按实际进展调整）

| Day | 内容 | 任务与工时 |
| --- | --- | --- |
| Day 1 | 环境、GPU 资源、SGLang 安装与服务验证；开始理论学习 | T01 5h · T02 3h |
| Day 2 | 理论学习与 GPU 基础收尾；V0 设计；开始实现 | T02 2h · T03 6h（设计 ≥ 3h） |
| Day 3 | V0 实现与测试；Triton Vector Add；学习 C++ Extension 教程 | T03 3h · T04 1h · T05 2h · T06 2h |
| Day 4 | V0 Debug 与数值验证；CUDA Vector Add 与 C++ Extension；源码对照 | T04 2h · T06 2h · T08 4h |
| Day 5 | Benchmark；PR 研读；验收与周总结；弹性时间 | T07 3h · T09 2h · T10 1h · 弹性 2h |

**依赖顺序：**

- T01 → 所有 GPU 任务
- T03 → T04 → T08
- T05、T06 → T07

如果 Day 1 环境受阻，V0 的设计与 CPU 上的开发可以先进行。v2 硬件安排：V0–V2 的大部分开发可在 CPU 或任意一张卡上完成。

## 7. 学习资源

| 资源 | 用途 | 使用时机 |
| --- | --- | --- |
| [zero-to-sglang](https://github.com/datawhalechina/zero-to-sglang) · [在线阅读](https://datawhalechina.github.io/zero-to-sglang/eng/) | Part 0、Part I 第 1–3 章、Part II 第 1、3 章概念篇 | T02 |
| zero-to-sglang Part II 第 3 章代码篇；[mini-sglang](https://github.com/sgl-project/mini-sglang) | V0 对照参考 | T04 通过之后 |
| [Modal GPU Glossary](https://modal.com/gpu-glossary) | GPU 架构 | T02 |
| [Making Deep Learning Go Brrrr](https://horace.io/brrr_intro.html) | 内存层级与带宽受限 | T02、T07 |
| [PyTorch CUDA semantics](https://docs.pytorch.org/docs/stable/notes/cuda.html) | CUDA 异步执行与计时 | T07 |
| [Triton 教程](https://triton-lang.org/main/getting-started/tutorials/index.html) | Triton 编程模型；vector add 教程用于事后对照 | T05 |
| [PyTorch Custom C++ and CUDA Extensions](https://docs.pytorch.org/tutorials/advanced/cpp_extension.html) · [Custom C++ Operators](https://docs.pytorch.org/tutorials/advanced/cpp_custom_ops.html) | C++/CUDA 绑定 | T06 |
| [learncpp.com](https://www.learncpp.com/) | C++ 语法查阅 | T06 |
| [PMPP 第 5 版](https://shop.elsevier.com/books/programming-massively-parallel-processors/hwu/978-0-443-43900-1) | 线程索引、合并访问（只查阅相关章节） | T06 |
| [SGLang v1.0 发布博客](https://www.lmsys.org/blog/2026-12-04-sglang-v1) · [Release Notes](https://github.com/sgl-project/sglang/releases) | 版本选择、参数变化 | T01 |
| [SGLang PR #13587](https://github.com/sgl-project/sglang/pull/13587) | L1 PR 研读 | T09 |

## 8. 风险与应对

| 风险 | 应对（来自 v3 GPU 资源表与任务依赖） |
| --- | --- |
| 驱动不支持 CUDA 13 | 不假设 v0.5.23 可用；按驱动、CUDA Toolkit、PyTorch 兼容性和官方安装要求确认可用版本后再安装。若没有可用版本，记录为 Blocker |
| `ncu` 无硬件计数器权限 | 用 Triton 计时工具与自己计算的带宽代替；Nsight Systems 通常不受此限制 |
| SGLang 源码安装失败 | 优先解决。v3：第 1 周必须跑通，否则后续每周对照都无法进行。仍失败时记录错误并列为 Blocker |
| GPU 需要排队或暂不可用 | V0 的设计与 CPU 开发先行；GPU 实验集中批量运行 |
| V0 数值不一致耗时过长 | 按时间盒规则：超出 50% 时记录问题；按层逐个对比中间输出定位 |

## 9. 本周交付物清单

- [ ] `experiments/environment.md`：实验环境说明
- [ ] `mini-engine/`：V0 代码、测试、`design/v0.md`
- [ ] `kernels/`：Triton 和 CUDA Vector Add 及测试
- [ ] `experiments/`：Vector Add benchmark 脚本、CSV 和分析
- [ ] `notes/`：理论笔记、PR 研读笔记
- [ ] `journal/week01/`、`weekly/week01.md`

路径为建议值，可在开始实现时调整，但应保持在 `CLAUDE.md` 定义的目录结构内。
