<div align="center">

<img width="100%" src="./profile/banner.png" alt="Hui Jiang GitHub Profile Banner" />

<br/>

# Hui Jiang · 姜慧

**LLM Evaluation · Agent Systems · Post-Training · Research Engineering**

**UCAS / CASIA M.S. (2027)** · **3+ Years Industry Data Experience** · **First-Author Research in LLM Reasoning**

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

<br/><br/>

<strong>Open to 2027 Graduate Roles & Research Internships</strong><br/>
<sub>LLM Evaluation · Agent Systems · Post-Training / AI Data · Research Engineer</sub>

</div>

---

## 20-Second Snapshot · 快速了解我

| | |
|---|---|
| **Research Focus** | Adaptive test-time reasoning, reasoning evaluation, mechanistic analysis, selective intervention |
| **Publications** | First-author papers at **NLPCC 2026** and **《软件学报》** (Journal of Software) |
| **Flagship Build** | [**VeriAgent**](https://github.com/JiangHui0203/veriagent) — deterministic evaluation → post-training (SFT/DPO) → verifiable delivery closed loop |
| **Industry Background** | 3+ years processing 10M–100M+ multi-source heterogeneous data (SQL, modeling, strategy replay & delivery) |

我关注的核心问题是：

> **When should a model think more, where should additional test-time compute be spent, and how do we verify what it outputs?**

我的产业经历、学术研究与工程实践沿着同一条主线演进：

```text
Large-scale data & evaluation
          ↓
Understand reasoning mechanisms
          ↓
Evaluate reasoning states & failure modes
          ↓
Post-train & allocate test-time compute
          ↓
Intervene selectively & deliver verifiably
```

---

## Portfolio Map · 公开作品导览

> **Recommended reading order:** [**VeriAgent**](https://github.com/JiangHui0203/veriagent)（核心工程代表作）→ **Selected Research**（两篇一作论文 + 在研）→ [**Homework**](https://github.com/JiangHui0203/Homework) / [**NiceRice**](https://github.com/JiangHui0203/NiceRice)

| Work | Highlights | What It Demonstrates |
|---|---|---|
| [**VeriAgent**](https://github.com/JiangHui0203/veriagent) | Data Agent deterministic eval (`56.8% → 85.2%`), `Qwen3-8B` post-training (`31.8% → 50.0%`), AST/DuckDB audit receipt & routing (`67.05%`), 264 offline tests | **Evaluation · Agent · Post-Training · Engineering** |
| [**Homework**](https://github.com/JiangHui0203/Homework) | Continuously maintained LLM / Agent / Data knowledge architecture & pattern-oriented algorithm templates | **Systems thinking · Knowledge infrastructure** |
| [**NiceRice**](https://github.com/JiangHui0203/NiceRice) | Local-first WeChat Mini Program for multi-constraint real-world dining & schedule planning | **Product sense · End-to-end build** |
| **RoTFuse** *(private research)* | Low-confidence triggering, same-prefix candidate exploration & compute-budgeted selective intervention | **Adaptive test-time reasoning research** |

---

## Flagship Engineering · 代表工程

### [VeriAgent](https://github.com/JiangHui0203/veriagent) — Verifiable Evaluation, Post-Training & Delivery for Data Agents

围绕“**SQL 执行成功 ≠ 业务答案正确，高置信度 ≠ 可验证事实**”，构建了一条从 **确定性评测 → 以评促训 → 可验证交付** 的完整闭环（基于 SHA-256 指纹锁定的 **Olist 88 题冻结基准**，覆盖时间窗口、粒度陷阱、干扰项与应拒答四类场景）：

- **Deterministic Evaluation & Calibration**：`v1 → v2` 端到端通过率从 **56.8% (50/88) → 85.2% (75/88)**（+25 修复 / 0 退化，精确 McNemar `p = 5.96e-8`），应拒召回 **0/18 → 18/18**；CoT-First Judge 校准将 Cohen's κ 从 `0.615` 提至 **`0.726`**，成对双向换序消除 **10.2%** 位置敏感；配套原生 MCP 工具调用（48/48 成功、0 参数幻觉）与混合 RAG（Recall@5 = **93.75%**）。
- **Eval-Driven Post-Training (A100)**：基于 420 道 `sqlglot` AST 去污染独立题做阶段级蒸馏，`Qwen3-8B` LoRA `SFT-v2` 在冻结 88 题上由 **31.8% (28/88) → 50.0% (44/88)**，SQL 报错率从 **27.1% → 5.7%**（`p = 0.0046`）；同时完整诊断并保留了 `DPO-v2` 因 off-policy 负例占比 93.5% 导致过优化回落（44 → 41）的阴性复盘。
- **Harness v3 Verifiable Delivery**：通过 `sqlglot` AST + 只读 DuckDB 探针生成结构化审核回执（覆盖率 **98.63%**），基于三态分流离线回放仅将 **28.4%** 黄灯升级专家模型，端到端通过率即跃升至 **67.05% (59/88)**（+15 / 0 退化，`p = 6.10e-5`）。
- **Reproducibility & Failure Discipline**：264 项离线单元测试，完整记录 3 项经对照实验后主动关闭的组件，不只报喜不报忧。

---

## Selected Research · 代表研究

### More Thinking Is Not Always Better: Structural and Semantic Factors of Complex Reasoning Tasks in LLMs
**First Author · NLPCC 2026** · [Paper](https://openreview.net/pdf?id=RigeZLi611)

从 **Structural Load**（形式推导负担）与 **Semantic Instability**（自然语言解释敏感性）两个实例级维度，系统刻画 LLM 在 ProofWriter、PrOntoQA、ProverQA 与 FOLIO（共 5,001 题）上的 test-time reasoning 非单调收益机制，并提出 **Gap-Audit** 与轻量级 **Gap-signal routing probe**：

- **非单调性与异质归因**：固定深度续推在 `fixed1 → fixed2` 提升 **+5.05 pp**（69.04% → 74.09%），但在 `fixed3` 反降 **−3.12 pp**（70.97%）；native thinking 收益随结构负担上升（`+0.19 → +0.34`），却在高语义不稳定区间骤降（`+0.29 → +0.03`）。
- **按需分配与实证收益**：`Gap-Audit` 以平均 **1.24 轮 / 2,988 tokens**（较 `fixed2` 省约 **36% tokens**）达到 **76.03%** 宏平均准确率，在全部 4 个基准上显著超过同预算随机回放（70.24%，`p ≤ 0.001`）；轻量级 `Gap-signal` 路由仅将 **19.8%** 样本路由至额外轮次即达 **75.70%**（较 `fixed2` **+1.61 pp**、省约 **39% tokens**，较同预算置信度/分歧路由高 **3.7–5.2 pp**），并在语音推理模型（FLM-Audio）上全集正增益。  
`Test-Time Reasoning` · `Adaptive Computation` · `Structural Load` · `Semantic Instability`

### 大语言模型中逻辑神经元的系统性探测与影响分析
**第一作者 · 《软件学报》** · [Paper](https://www.jos.org.cn/josen/article/pdf/7704) · [DOI](https://doi.org/10.13328/j.cnki.jos.007704)

以 `Qwen3-8B` 为核心并扩展至跨架构/跨规模模型谱系（`Llama-2-7B`、`Mistral-7B`、`DeepSeek-R1-Distill`、`Qwen2.5-math` 及 `Qwen3 0.6B–14B`），通过梯度定位与冻结权重的推理时双向激活缩放，系统分析逻辑神经元的中层富集、FFN 主导特征及跨逻辑类型的共享与分离组织：

- **双向因果干预与对照验证**：在 `Qwen3-8B` LogicBench 上，定向增强/抑制逻辑神经元带来平均 **+9.2% / −34.65%** 的逻辑准确率变化（通用任务 SNLI / BoolQ / AG News / CoLA 为 **+4.57% / −7.01%**），并通过同层同数随机掩码与非逻辑任务对照验证因果特异性与下游副作用边界。  
`Mechanistic Interpretability` · `Logic Reasoning` · `Activation Intervention`

### RoTFuse · *Research in Progress*
面向推理过程内部的选择性干预研究：在真实前缀下定位低置信推理单元，触发受控预算的同前缀候选探索与局部状态评估，重点分析端到端收益 vs. 额外计算成本，以及 candidate diversity、selector signal 与 semantic / format rescue 的失效边界。

---

## Industry Experience · 产业经历

### 厦门市美亚柏科信息股份有限公司（北京分公司）
**Data Analyst · 2021.04 — 2024.08**

- 长期使用 **SQL / Python** 处理百万至亿级多源异构数据，负责数据清洗、治理、质量核验与业务建模。
- 深度参与复杂关系发现、跨域身份数据融合及规则策略设计，通过历史数据回放与指标验证持续迭代策略效果。
- 完整覆盖“需求拆解 → 数据建模 → 实验回放 → 业务交付”闭环，也塑造了我做 LLM 研究与工程的核心习惯：**先定义可验证问题与确定性基线，再讨论方法收益。**

---

## Capabilities & Toolbox · 核心能力与技术栈

- **Evaluation & Methodology**：rigorous baselines · frozen benchmarks · paired statistical testing (McNemar / Holm) · LLM-as-a-Judge calibration · compute accounting · negative-result & failure analysis
- **LLM & Post-Training**：`PyTorch` · `Transformers` · `LoRA SFT / DPO` · `Reasoning & Trajectory Analysis` · `MCP` · `Hybrid RAG`
- **Engineering & Data**：`Python` · `SQL / DuckDB / sqlglot` · `Linux` · `Bash` · `Git` · `OpenPAI` · `pytest`

---

## Education · 教育背景

- **中国科学院大学 · 人工智能学院 / 中国科学院自动化研究所（UCAS / CASIA）** · *2024 — 2027*  
  硕士研究生 · LLM Reasoning, Evaluation & Test-Time Computation
- **郑州轻工业大学 · 数学与应用数学** · *2017 — 2021*  
  理学学士 · 本科毕业论文获河南省优秀学士学位论文

---

<details>
<summary><b>English Summary</b> (click to expand)</summary>

<br/>

I am a Master's student at the **School of Artificial Intelligence, UCAS / Institute of Automation, Chinese Academy of Sciences (CASIA)** (expected 2027), with 3+ years of prior industry experience in large-scale multi-source data analysis.

My work sits at the intersection of **LLM evaluation, verifiable Agent systems, post-training, and adaptive test-time reasoning**:
- **Public flagship engineering**: [**VeriAgent**](https://github.com/JiangHui0203/veriagent) — an end-to-end deterministic evaluation (`56.8% → 85.2%`), `Qwen3-8B` post-training (`31.8% → 50.0%`), and AST/DuckDB audit-receipt delivery (`67.05%`) framework for Data Agents, backed by 264 offline unit tests and explicit negative-result analyses.
- **First-author research**: [*More Thinking Is Not Always Better*](https://openreview.net/pdf?id=RigeZLi611) (**NLPCC 2026**) and [*Systematic Probing and Impact Analysis of Logic Neurons in LLMs*](https://www.jos.org.cn/josen/article/pdf/7704) (**Journal of Software**), plus ongoing work (**RoTFuse**) on compute-aware selective intervention during reasoning.

Open to **2027 graduate roles and research internships** in LLM Evaluation, Agent Systems, Post-Training / AI Data, and Research Engineering. Feel free to reach out at [jianghui2024@ia.ac.cn](mailto:jianghui2024@ia.ac.cn).

</details>

---

<div align="center">

### when to think · where to think · when to stop

<sub>Reason carefully · Evaluate rigorously · Build things that work</sub>

</div>
