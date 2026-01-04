# 报告改进建议与展示（Presentation）指南（MATH3092 – Introduction Assessment）

本文档为 `jinxin's project report.md` 提供可落地、得分导向的改进建议，并给出**3–5 分钟录制展示**的详细制作方案，严格对齐：

- `3092-IntroAssessment.md`（要求：介绍性写作 + Semester 2 计划 + 数学内容 + 参考文献；PDF 最多 5 页 A4）
- `Semester 1 Marking CriteriaV3.md`（LO1/LO2/LO3/LO4 评分细则）

---

## 0) “高分作品”在本次作业中应具备的特征

即使是 Introduction Assessment，也需要让评阅者相信你已经具备“项目级”的学术表达与研究意识：

- **LO1（数学理解与内容）：** 数学表述正确、严谨；假设清晰；能指出细微区别/边界情况（例如 marginal vs conditional coverage、exchangeability 被破坏时的影响）。
- **LO1（广度/深度/复杂度）：** 体现一定范围的阅读，并对你选择的方法有“有重点的深挖”（不是堆方法，而是理解到位）。
- **LO2/LO4（结构与版式）：** 专业的报告结构；良好的排版；图表有标题与说明；符号与记号一致。
- **LO3（表达流畅与沟通）：** 叙事清晰、术语统一、逻辑顺畅；能用简洁语言解释结果“意味着什么”。
- **LO2/LO4（独立性/研究性/专业性）：** 高质量引用；尽量用自己的语言写作；可复现性强；实验方案严谨。

---

## 1) 立刻就做的高收益改动（对评分提升最明显）

### 1.1 把报告改成“可提交”的格式（符合 PDF 要求）

当前报告为 Markdown，并使用外链图片与 HTML 表格。最终**提交的 PDF**建议做到：

- 使用 **LaTeX**（优先）或 RMarkdown/Quarto 生成**单一 PDF**。
- 用代码生成的 LaTeX 表格替代 HTML 表格：
  - 正文主表用 `the result i run/wdbc_table_2x2_key.tex`
  - 附录（如需要更全的列）用 `the result i run/wdbc_table_2x2_full.tex`
- 用本地图片替代外链图片：
  - `the result i run/wdbc_coverage_curve.png`
  - `the result i run/wdbc_efficiency_curve.png`
  - `the result i run/wdbc_empty_curve.png`
  - `the result i run/wdbc_fallback_curve.png`
- 为每张图/表加上“自解释”的 caption（写清实验设置：分割比例、seed 数量、误差条含义等）。

重要性（对应 rubric）：结构与版式、专业性是“低成本高回报”的提分点；内容相同也能显著提升整体档次。

### 1.2 在开头加入“Executive summary / 已完成工作概述”

在标题/姓名之后增加 4–6 条要点，快速让评阅者抓住全貌：

- 一句话说明 conformal prediction 的核心输出（预测集合）与意义。
- 你已实现的方法（SplitCP、Mondrian、APS smoothing；以及两种分类器）。
- 数据集与协议（WDBC；60/20/20；30 个 seeds；α 的取值）。
- 一个“headline finding”（例如 coverage 接近目标、效率随 α 变化、empty/fallback 诊断）。
- Semester 2 的计划（Bank Marketing；时间顺序拆分；控制 leakage；研究 shift 下 coverage 的变化）。

这能显著提升“叙事清晰度”（communication/fluency）与“专业感”（structure/layout）。

### 1.3 修复一个关键概念风险：明确哪些是“conformal 有效性”的对象

你已经写到 APS(+fallback) 是 post-processing。建议进一步更明确地写成“严谨版本”：

- **APS（allow-empty）**：是方法原始输出的 conformal prediction set（在假设下具有有效性保证）。
- **APS（+fallback）**：为避免空集合而做的后处理，是**不同的程序**；可能导致 coverage 被“抬高”（但不再是同一意义上的原始 conformal set）。
- 在结果讨论中避免暗示 “fallback 更 conformal/更好”，推荐表述为：
  - “fallback 是提升可用性的 baseline（避免 abstention），但它改变了输出对象，属于实用上的折中。”

这能体现对细节的理解（LO1 depth）。

---

## 2) 按评分指标逐条给出可操作的改进

### 2.1 LO1：数学理解与正确性（把“正确”提升到“严谨且有深度”）

整体数学表述不错。若要冲更高档次，可做以下增强：

1) **明确概率空间与条件化对象（1–2 句即可）。**
   - 说明：训练集用于拟合模型；校准集与测试集在**给定拟合模型**后满足 exchangeability。
   - 说明随机拆分的角色。

2) **加入一个简短的“Assumptions（假设）”框。**
   - Exchangeability（i.i.d. 足够）。
   - 模型可以是任意的，只需要给出分数/概率用于构造 nonconformity score。
   - 覆盖率保证是 **marginal coverage**（并解释“marginal”的含义）。

3) **明确写出“不保证什么”。**
   - 不保证对特征条件化的 coverage（即 coverage conditional on \(X\)）。
   - 在时间顺序/协变量漂移（Bank Marketing）下，exchangeability 可能失效，从而名义 coverage 可能下降。

4) **把二分类情形的解释写成一个小命题（mini-proposition）。**
   - 你已给出 SplitCP 的阈值形式；可以整理成简短命题+证明要点。
   - 用它解释：当阈值超过 0.5 时，size=2 的集合为何几乎不会出现（由 \(p_0+p_1=1\) 决定）。

5) **统一记号，减少读者负担。**
   - \(\mathcal{Y}\) 与 \(\mathcal{V}\) 选其一并保持一致。
   - \(m\) 始终表示校准集大小。
   - 公式编号风格统一（例如都用 `\tag{}`）。

6) **更清楚地说明 APS 的“纳入规则”。**
   - 目前定义了分数，但文字上还可以更明确“如何构造集合”：
   - 建议加 2–3 句：对每个候选标签 \(y\) 计算 \(s_{\mathrm{APS}}(x,y)\)，若 \(s_{\mathrm{APS}}(x,y)\le \hat q_{1-\alpha}\) 则把 \(y\) 放入集合。
   - 说明 smoothing（随机 \(U\)）用于打破 tie、降低离散导致的过保守。

### 2.2 LO1：广度/深度/复杂度（在 5 页限制内展示“有分寸的文献广度”）

你已引用几篇关键综述/教程。要更像“研究型写作”，建议：

1) 加一段非常短的 “Related work positioning（相关工作定位）”：
   - Split conformal vs full conformal vs jackknife+/CV+（各用一句话说明）。
   - 说明你在 Semester 1 用 split conformal 做基线的理由（简洁、计算成本低、常用）。

2) 补一个“专门针对 conformal classification”的参考来源（选 1 个即可）：
   - 目的不是堆引用，而是展示你知道分类问题与一般 conformal 的连接点。

3) 加一段把 **概率校准（calibration）** 与 **效率（set size）** 联系起来：
   - 有效性不要求概率校准，但效率通常受概率“锋利度/校准程度”影响。
   - 这能解释为何比较 LR 与 HGB 是有意义的。

### 2.3 LO2/LO4：结构与版式（让它看起来像一篇小论文）

1) 增补标准论文元素（不一定加内容长度，而是重排结构）：
   - Introduction（动机 + 问题表述 + 你做了什么）。
   - Methods（已具备）。
   - Experiments（数据集/协议/指标；已具备）。
   - Results & discussion（把“结果”和“解释/局限性”分开）。
   - Plan for Semester 2（已具备）。
   - Bibliography（已具备，但建议统一格式）。

2) 强化交叉引用：
   - 文中明确引用 “Equation (3)”“Figure 1”“Table 1”。
   - caption 自包含：读 caption 就能知道实验配置。

3) 用 LaTeX 表格替代 HTML 表格：
   - 当前 HTML 表格尾部出现 “0.” 一列，看起来像格式残留。
   - 改用 `the result i run/wdbc_table_2x2_key.tex` 会显著更专业。

4) 使用本地图片（避免外链在 PDF 中断裂）：
   - 最终提交建议把图放在 `figures/` 文件夹并在 LaTeX 中引用。

### 2.4 LO3：表达与流畅度（让叙事“读者免疫”）

1) 在结果后加入 1 段 “So what?”：
   - “coverage 接近目标”在实际含义是什么？
   - 效率随 α 变化说明什么？
   - empty-set 与 fallback-trigger 诊断应该如何解释？

2) 正确解释理论 coverage 与实证 coverage 的差异：
   - 定理是对随机抽样（以及随机拆分）意义下的概率保证。
   - 你的 empirical coverage 来自有限测试集，所以会波动；30 次拆分的均值也可能在目标线附近上下浮动。
   - 增加一句类似：“误差条反映不同拆分的波动，而不是理论保证的误差。”

3) 对关键术语加括号解释（减少门槛）：
   - exchangeability、calibration set、marginal coverage、class-conditional coverage。

4) 语言精炼：
   - 删除重复的缓冲词（如反复出现的“more precisely”“intuitively”）。
   - 方法部分尽量“短句 + 公式”，提高可读性。

### 2.5 LO2/LO4：独立性、研究性、专业性

1) 参考文献格式统一：
   - 推荐 BibTeX + `natbib`/`biblatex`，避免格式不一致。
   - 网页引用如含访问日期，统一为 “Accessed: …” 的格式。

2) 加一个简短的 “Reproducibility（可复现性）”框（2–3 行）：
   - 给出你自己的环境下的命令（Mac 路径）与依赖包。
   - 简要说明会输出哪些关键文件以及放在哪里。

3) 增加 “Limitations / risks（局限性/风险）”小列表：
   - 有效性依赖 exchangeability。
   - 概率质量影响效率（集合大小）。
   - 空集合作为 abstention：可解释性/部署层面的权衡。

---

## 3) 不增加篇幅但显著提分的“内容升级”策略

以下是“替换式升级”：用更强的表达替换较弱段落，避免超页数。

1) 把部分 proof sketch 压缩为“结论 + 最核心一句 rank argument + 引用”。
   - SplitCP 保留 1 个简短 rank argument 足够；APS smoothing 可用引用+2 行解释替代长段落。

2) 用一个 “Algorithm（伪代码）框”取代长篇描述：
   - Algorithm 1: SplitCP
   - Algorithm 2: APS（smoothed）
   - Algorithm 3: Mondrian SplitCP

3) Figure 1 的优化：
   - 要么保留 2×2，但放大字体、清理 legend；
   - 要么正文只放 coverage+efficiency 两张，diagnostics 放附录。

4) Semester 2 计划写得更“可考核”（deliverables 可量化）：
   - “实现按时间顺序的 train→cal→test 拆分。”
   - “α ∈ {0.05, 0.10, 0.20}，报告 marginal 与 per-class coverage。”
   - “比较基线方法；如时间允许加入一个 shift-aware conformal baseline（例如加权/在线）。”

---

## 4) 录制展示（3–5 分钟）详细方案：结构、幻灯片与讲稿

### 4.1 评阅者希望你在展示里做到什么

展示应当：

- 用通俗语言讲清楚核心思想（conformal 输出“集合”以及为什么重要）。
- 展示你已经做了什么（一个清晰的实验 + 关键结果）。
- 体现数学理解（展示一个关键公式并解释含义/假设）。
- 给出可信的 Semester 2 计划（具体步骤 + 这个问题的挑战在哪里）。

### 4.2 幻灯片设计（保持简洁、可读）

推荐 **最多 3 张内容页**（另加标题页）。原则：

- 大字号（≥ 24 pt），每页文字尽量少（≤ 6 条要点）。
- 每页最多 1 张图（避免四宫格太小看不清）。
- 记号统一：\(1-\alpha\)、coverage、set size。
- 内容页页脚可放小字号标题与姓名，保持专业一致。

### 4.3 推荐幻灯片结构（标题 + 3 张内容页）

**标题页（0:00–0:10）**
- 标题、姓名、学号、日期（必要时加导师）。
- 一句 tagline：“用 conformal prediction 为表格分类提供可靠不确定性。”

**第 1 页：问题与保证（0:10–1:15）**
- 动机：“单标签预测掩盖不确定性。”
- 输出对象：\(\widehat{\Gamma}_\alpha(x)\subseteq\{0,1\}\)。
- 保证：只展示 Equation (1)，并用一句话解释 α 的含义。
- 一句强调：在 exchangeability 下有效、无需分布假设。

**第 2 页：我做了什么 + WDBC 基线结果（1:15–3:10）**
- 方法（3 条）：SplitCP、Mondrian、APS（smoothed）。
- 模型（1 条）：logistic regression 与 gradient boosting。
- 展示 1 张最清晰的图：
  - 推荐 coverage vs α（最能对齐理论保证），或
  - efficiency vs α（若你能简洁解释 trade-off）。
- 讲清一条主结论：
  - “coverage 大体贴近 \(1-\alpha\)；α 越大集合越小；允许空集合的方法 empty rate 上升；fallback-trigger 提供额外诊断。”

**第 3 页：Semester 2 计划（Bank Marketing）与难点（3:10–4:40）**
- 方案（3 条）：
  - 时间顺序拆分 train→cal→test。
  - 主实验去掉 duration 防泄漏；单独做 leakage benchmark。
  - 报告 coverage、集合大小、per-class coverage 与 diagnostics。
- 难点（1 条）：
  - 时间顺序会破坏 exchangeability，名义 coverage 可能下降。
- 交付物（1 条）：
  - “完成基线比较；如时间允许加入 shift-aware conformal 方法。”

结尾（4:40–5:00）：一句总结 + 致谢。

### 4.4 带时间的讲稿模板（可直接改写）

建议控制在 ~4:30，避免超时。

**0:00–0:10（标题页）**
“大家好，我是 Jinxin Zhou。本项目研究用于表格二分类的 conformal prediction，让模型输出可靠的不确定性。”

**0:10–1:15（第 1 页）**
“传统分类器只输出一个标签，但这会隐藏模型的不确定性。Conformal prediction 输出一个标签集合。在 exchangeability 假设下，这个集合以至少 \(1-\alpha\) 的概率包含真实标签。这里 \(\alpha\) 是允许的误覆盖率：\(\alpha\) 越小，集合越保守、通常也越大。”

**1:15–3:10（第 2 页）**
“我实现了三种 split-conformal 方法：SplitCP、Mondrian（按类别校准）以及 APS，并使用 smoothing 来避免 tie。基线实验使用 WDBC 数据集，采用 60/20/20 的 train/cal/test 拆分，并对 30 个随机 seeds 重复。图中虚线是目标 \(1-\alpha\)。总体来看，经验 coverage 接近目标水平，同时随着 \(\alpha\) 增大，集合更小但空集合比例上升；对 APS 的 fallback-trigger 我单独作为诊断指标报告。”

**3:10–4:40（第 3 页）**
“Semester 2 我会转向 Bank Marketing 数据集，它时间有序且类别不平衡，并含有已知泄漏特征 duration。我会使用按时间顺序的 train→cal→test 拆分；主实验剔除 duration，并增加一个泄漏对照实验；报告 marginal 与 per-class coverage、集合大小与相关诊断。由于时间顺序可能破坏 exchangeability，我预计 coverage 可能下降；我会量化这种下降并比较基线方法，若时间允许再加入一个 shift-aware 的 conformal 方法进行对照。”

**4:40–5:00（结尾）**
“总结来说：我已经完成 WDBC 上的可复现基线，并将进一步在更贴近真实场景的时间序列分布漂移下评估可靠性。谢谢。”

### 4.5 录制检查清单（避免低级失误扣分）

- 视频时长严格控制在 **3–5 分钟**（最好先彩排计时）。
- 语速适中，不要赶；每页之间留一点停顿。
- 幻灯片在笔记本屏幕上清晰可读（legend 不要太小）。
- 幻灯片导出为 **PDF** 一并提交（作业要求）。
- 先做一次测试录制，检查音量与公式是否看得清。

---

## 5) 书面 PDF 的最终“合规”清单（Submission compliance）

- 单一 **PDF**，**≤ 5 页 A4**（参考文献计入 5 页）。
- 页边距 ≥ 2 cm；字体 ≥ 11 pt。
- 包含：标题与姓名、引言、带数学内容的主体结构、Semester 2 计划、参考文献。
- 图表：有 caption、在正文中引用、编号一致、信息自包含。
- PDF 中没有断开的外链图片/链接。
- 全文校对：错别字/语法/记号一致性。

