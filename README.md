<div align="center">

<img width="100%" src="./profile/banner.png" alt="Hui Jiang GitHub Profile Banner" />

# Hui Jiang · 姜慧

**Data-Centric AI · LLM Reasoning & Evaluation · Reliable Agent Systems**

中科院自动化所 / 国科大硕士 · 三年以上产业数据分析经验 · 两篇大模型推理方向一作论文

<a href="mailto:jianghui2024@ia.ac.cn">
  <img src="https://img.shields.io/badge/Email-jianghui2024%40ia.ac.cn-113F28?style=flat-square&logo=gmail&logoColor=white" alt="Email Hui Jiang" />
</a>
<a href="https://github.com/JiangHui0203/veriagent">
  <img src="https://img.shields.io/badge/Flagship-VeriAgent-15803D?style=flat-square&logo=github&logoColor=white" alt="VeriAgent repository" />
</a>
<a href="https://openreview.net/pdf?id=RigeZLi611">
  <img src="https://img.shields.io/badge/NLPCC_2026-Paper-0F7647?style=flat-square" alt="NLPCC 2026 Paper" />
</a>
<a href="https://www.jos.org.cn/josen/article/pdf/7704">
  <img src="https://img.shields.io/badge/%E8%BD%AF%E4%BB%B6%E5%AD%A6%E6%8A%A5-Paper-166534?style=flat-square" alt="Journal of Software Paper" />
</a>

<sub>Open to research internships and 2027 graduate roles · AI 评测 / 后训练 / 数据智能 / Agent 算法</sub>

</div>

## About Me · 关于我

我关注的是如何让大模型在真实任务中**更有效地推理、更可靠地执行，并交付可验证的结果**。

我的产业经历、科研与工程实践围绕三条主线展开：

- **数据与评测**：构建高质量数据与确定性评测体系，通过实验和错误归因诊断模型能力。
- **大模型研究**：研究逻辑推理机制、推理预算分配和选择性干预。
- **Agent 工程**：将模型、工具、检索、后训练和独立验证组织成可审计系统。

先定义可验证的目标，再用对照实验检验方法收益，保留负结果。

## Selected Works · 代表作品

| 作品 | 核心内容 |
|---|---|
| [**VeriAgent**](https://github.com/JiangHui0203/veriagent) | 面向数据分析 Agent 的端到端工程、确定性评测、以评促训及可验证交付框架 |
| [**More Thinking Is Not Always Better**](https://openreview.net/pdf?id=RigeZLi611) | NLPCC 2026 一作论文 · 复杂推理任务的收益边界与自适应计算分配 |
| [**逻辑神经元的系统性探测与影响分析**](https://www.jos.org.cn/josen/article/pdf/7704) | 《软件学报》一作论文 · 逻辑推理机制与模型内部激活干预 |
| [**NiceRice · 有时好饭**](https://github.com/JiangHui0203/NiceRice) | Local-first 微信小程序 · 面向真实生活的多约束推荐与计划决策 |
| **RoTFuse** | 在研 · 受控计算预算下的推理过程诊断与选择性干预（私有研究） |

---

## Flagship Project · 核心工程

### [VeriAgent](https://github.com/JiangHui0203/veriagent) — Verifiable Data Agent

**SQL 执行成功不等于业务答案正确，模型高置信度不等于可验证事实。**

独立构建支持自然语言问数、多轮追问、指标计算与业务归因的 Data Agent，打通在线执行、离线评测和以评促训闭环。

| 能力 | 实现与代表性成果 |
|---|---|
| **Agent 工程** | 统一运行时、状态机、MCP 工具调用、混合 RAG、多轮对话与业务接入。12 组多轮实卡评测中，轮次端到端通过率由无状态基线 **21.7% 提至 52.2%**。 |
| **确定性评测** | 88 题冻结回归基准、SQL 执行金标、Judge 校准及跨领域验证。原始 v1 口径下，DeepSeek Agent 通过率 **56.8% → 85.2%**，修复 25 题且无退化。 |
| **归因与以评促训** | AST-Diff 错误归因、Bad Case 治理、训练数据去污染与 LoRA SFT / DPO / RPO 实卡训练。细粒度错误归因在独立测试集达 **93.55%**；修正后的 v2 口径下，Qwen3-8B 经 SFT 由 **29.5% → 53.4%**。 |
| **可靠性交付** | 通过 AST、只读 DuckDB、L1–L4 独立校验、自修复及绿/黄/红三态路由生成审核回执。Harness v4 异构集成在 88 题 v2 基准上达到 **90.91%（80/88）**，专家模型调用覆盖 **55.7%（49/88）** 的题目，观测到的静默错误为 **0/88**。 |

**工程可复现性：** 385 项离线测试，公开逐题实验报告、训练复盘及 B2B SaaS 跨域泛化验证。

[项目主页](https://github.com/JiangHui0203/veriagent) · [系统架构](https://github.com/JiangHui0203/veriagent/blob/main/docs/architecture.md) · [项目背后的故事](https://github.com/JiangHui0203/veriagent/blob/main/docs/story.md) · [评测口径对账](https://github.com/JiangHui0203/veriagent/blob/main/reports/catalog_v1_vs_v2_reconciliation.md)

> 以上指标来自不同受控实验，不能视为连续提升；模型、金标版本及成本详见仓库报告。

---

## Research · 科研工作

### More Thinking Is Not Always Better: Structural and Semantic Factors of Complex Reasoning Tasks in LLMs

**First Author · NLPCC 2026** · [Paper](https://openreview.net/pdf?id=RigeZLi611)

在四个逻辑基准 **5,001 道题目**上，从结构负担和语义不稳定性分析推理的非单调收益，提出 Gap-Audit 策略与 Gap-signal 路由探针。

- 固定续推从两轮增加到三轮时，宏平均准确率反降 **3.12 个百分点**。
- Gap-Audit 相比固定两轮续推，将宏平均准确率由 74.09% 提至 **76.03%**，同时节省约 **36%** 的 token。

`LLM Reasoning` · `Test-Time Compute` · `Adaptive Computation`

### 大语言模型中逻辑神经元的系统性探测与影响分析

**第一作者 · 《软件学报》** · [Paper](https://www.jos.org.cn/josen/article/pdf/7704) · [DOI](https://doi.org/10.13328/j.cnki.jos.007704)

以梯度定位逻辑相关神经元，通过冻结权重的定向激活缩放、跨模型及随机掩码对照研究逻辑推理机制。

- 在 Qwen3-8B 的 LogicBench 实验中，定向增强和抑制分别带来 **+9.2% / −34.65%** 的平均逻辑准确率变化。

`Mechanistic Interpretability` · `Logic Reasoning` · `Activation Intervention`

### RoTFuse — Ongoing Research

研究复杂长链推理中何时继续、探索或停止，通过受控对照与轨迹诊断评估干预收益、计算成本及失效边界。

---

## Industry Experience · 产业经历

**美亚柏科（北京）｜Data Analyst · 2021.04 — 2024.08**

- 使用 Python / SQL 处理百万至亿级多源异构数据，开展数据清洗、质量核验、特征构建与业务分析。
- 独立对接业务需求，将模糊诉求转化为可执行任务、指标及验收标准，参与复杂关联发现和规则策略设计。
- 通过历史数据回放、指标验证和结果复核持续优化分析策略，为业务判断提供可追溯的数据依据。

这段经历塑造了我做 AI 研究和工程的习惯：**业务理解先于模型调用，证据验证先于结果交付。**

## Technical Expertise · 技术能力

| 方向 | 技术与方法 |
|---|---|
| 数据与评测 | Python、SQL、DuckDB、数据构建与去污染、冻结基准、统计检验、LLM-as-a-Judge |
| 模型研究与后训练 | PyTorch、Transformers、LoRA SFT / DPO / RPO、推理轨迹分析、Test-Time Compute |
| Agent 工程 | MCP、Function Calling、混合 RAG、工作流与运行时、独立校验、Bad Case 治理 |
| 实验与开发 | Linux、Bash、Git、OpenPAI、pytest、实验复现与回归验证 |

## Education · 教育背景

- **中国科学院大学人工智能学院 / 中国科学院自动化研究所**｜硕士，2024 — 2027  
  研究方向：LLM Reasoning, Evaluation & Test-Time Computation
  - **《软件学报》**（T1 · 第一作者 · 已录用）：[大语言模型中逻辑神经元的系统性探测与影响分析](https://www.jos.org.cn/josen/article/pdf/7704)
  - **NLPCC 2026**（第一作者 · 已录用）：[*More Thinking Is Not Always Better: Structural and Semantic Factors of Complex Reasoning Tasks in LLMs*](https://openreview.net/pdf?id=RigeZLi611)
- **郑州轻工业大学**｜数学与应用数学，理学学士，2017 — 2021  
  本科毕业论文获河南省优秀学士学位论文  
  全国大学生数学建模竞赛省级一等奖

<details>
<summary><b>English Summary</b></summary>

Master's student at UCAS / CASIA with 3+ years of industry experience in large-scale data analysis. I build [VeriAgent](https://github.com/JiangHui0203/veriagent), integrating deterministic evaluation, post-training and verifiable delivery for Data Agents, and conduct first-author research on adaptive test-time reasoning and logic neurons.

Open to research internships and graduate roles in AI evaluation, post-training, data intelligence and Agent algorithms.

Contact: [jianghui2024@ia.ac.cn](mailto:jianghui2024@ia.ac.cn).

</details>

---

<div align="center">

**Reason carefully · Evaluate rigorously · Build things that work**

</div>
