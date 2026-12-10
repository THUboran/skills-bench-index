# Skills Bench Index

Agent Skills 基准测试（Agent Skills Benchmarks）跨领域索引：软件工程、金融、医疗。

## 背景

[Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) 是结构化的程序性知识包（SKILL.md + 资源），在推理时注入 agent 上下文，无需微调即可扩展模型能力。以下基准通过配对评估（with/without Skills）量化 Skills 的边际效用。

## 总表

| 项目 | 论文 | 领域 | 具体做了什么（可参考点） | 类型 |
|------|------|------|------------------------|------|
| [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | — | 通用 | 官方多层评测框架：质量门控+安全扫描+兼容性+合成数据+CI 模板；多层架构（文档层→执行层→行为层）+语义重叠检测 | 评测框架 |
| [benchflow-ai/skillsbench](https://github.com/benchflow-ai/skillsbench) | [2602.12670](https://arxiv.org/abs/2602.12670) | 11 跨领域 | 84 任务×三条件×7 配置=7,308 轨迹，确定性 pytest+oracle+防泄漏；配对评估黄金标准、"少即是多"、自生成无效 | Benchmark |
| [ControllableModel/SWE-Skills-Bench](https://github.com/ControllableModel/SWE-Skills-Bench) | [2603.15401](https://arxiv.org/abs/2603.15401) | 软件工程 | 49 skills×565 任务，逐 skill delta+token ρ+CE；token 与结果解耦、上下文干扰三阶段退化、需求驱动验证 | Benchmark |
| [rpamis/comet](https://github.com/rpamis/comet) | — | 通用 | Skill workflow harness：构建→执行→评估一体化 | 评测框架 |
| [cxcscmu/SkillLearnBench](https://github.com/cxcscmu/SkillLearnBench) | [COLM'26](https://openreview.net/pdf?id=ulrZEJrNXA) | 通用 | 20 任务×15 子域×100 实例，评 agent 自动生成 skills 的持续学习能力；预生成 skills 对比 | Benchmark |
| [QuantaAlpha/SkillGenBench](https://github.com/QuantaAlpha/SkillGenBench) | [2605.18693](https://arxiv.org/abs/2605.18693) | 通用 | 首个以 skill generation 为研究对象的 benchmark，从仓库/文档生成可执行 skills | Benchmark |
| [oneal2000/SR-Agents](https://github.com/oneal2000/SR-Agents) | [2604.24594](https://arxiv.org/abs/2604.24594) | 通用 | SRA-Bench："RAG 检索知识，SRA 检索能力"，技能库规模化后按需检索；官方 HF 数据集 | Benchmark |
| FinSkillBench | [2608.18099](https://arxiv.org/abs/2608.18099) | 金融/投资管理 | 12 子任务×17,820 episodes×9 模型，人工 Skills +16.2pp；可执行脚本+文档组合、跨 harness 验证、point-in-time discipline、专用 scorer | Benchmark（无仓库） |
| MedSkill-E2 | [2611.34250](https://arxiv.org/abs/2611.34250) | 医疗 | EBU gap 43.9pp（有 skill 但不用）；四条件评估设计；EBU-Evolve 自动改写 skill 提升 33-55pp | Benchmark（无仓库） |
| [learningmatter-mit/AtomisticSkillsBenchmark](https://github.com/learningmatter-mit/AtomisticSkillsBenchmark) | [2605.24002](https://arxiv.org/abs/2605.24002) | 化学/材料 | 31 Harbor 任务×7 模型配对+实时 leaderboard；versioned benchmark 维护流程（v0.1→v0.2 审计） | Benchmark |
| [HanZhi306/EmbodiedSkill-Bench](https://github.com/HanZhi306/EmbodiedSkill-Bench) | — | 具身智能 | LIBERO-Pro 物理仿真，测具身技能效用与执行成本（成功率+token+时间） | Benchmark |
| [facebookresearch/secpriv-skill](https://github.com/facebookresearch/secpriv-skill) | — | 代码审查 | 128-case（CWE+GDPR）+held-out 真阴性子集+with/without 配对；防过度检测（误报控制） | Benchmark |
| [protectskills/MaliciousAgentSkillsBench](https://github.com/protectskills/MaliciousAgentSkillsBench) | [2602.06547](https://arxiv.org/abs/2602.06547) | 安全 | 三层数据集（98K→4,287→157 恶意），静态+动态+人工；USENIX artifact 三徽章标准 | Benchmark |
| [lxyeternal/MalSkillBench](https://github.com/lxyeternal/MalSkillBench) | [2606.07131](https://arxiv.org/abs/2606.07131) | 安全 | 3,944 恶意 skills，运行时 sandbox 验证，代码注入+prompt 注入+混合攻击 | Benchmark |
| [protectskills/MaliciousSkillBench](https://github.com/protectskills/MaliciousSkillBench) | — | 安全 | 恶意 skill 检测基准 | Benchmark |
| [Tasselszcx/SkillLifeBench](https://github.com/Tasselszcx/SkillLifeBench) | — | 安全 | Skills 全生命周期安全评估（创建→使用→退役） | Benchmark |
| [TankTechnology/skilldelta](https://github.com/TankTechnology/skilldelta) | [2609.32274](https://arxiv.org/abs/2609.32274) | 通用 | 从配对历史执行预测 skill gain，执行前决定 Use/Skip；预测性评测维度，含 DeepSeek Harness 插件 | 评测框架 |
| From Availability to Utility | [2612.01715](https://arxiv.org/abs/2612.01715) | 通用 | 87 任务×4 模型，348 配对+1,044 诊断，测 trajectory-level engagement；"有 skill ≠ 用了 skill" | 论文 |
| What Does Skill Lift Measure? | [2611.33943](https://arxiv.org/abs/2611.33943) | 通用 | 对 SkillsBench 源码级审计+噪声重分析（8,769 轨迹），质疑 +16.2pp；敏感性分析必要性 | 论文 |
| SkillBuffBench | [2611.22017](https://arxiv.org/abs/2611.22017) | 通用 | 跨 harness/模型/访问模式/memory 全维度测量 Skills 贡献 | 论文（无仓库） |
| ClawShiftBench | [2611.35510](https://arxiv.org/abs/2611.35510) | 通用 | Skill 跨环境可迁移性（portability） | 论文（无仓库） |
| [Einsia/WorkflowArena](https://github.com/Einsia/WorkflowArena) | [2611.12856](https://arxiv.org/abs/2611.12856) | 多 agent 工作流 | 145 workflow 任务、8 领域、17 任务形式 | Benchmark |
| [BUAA-Self-Evolving/EvoLink-Bench](https://github.com/BUAA-Self-Evolving/EvoLink-Bench) | [2611.34400](https://arxiv.org/abs/2611.34400) | 通用 | 自进化 agent 长程互依任务流评测 | Benchmark |
| [ThakiCloud/SKILLRET](https://github.com/ThakiCloud/SKILLRET) | — | Skill 检索 | 6,006 开源 skills 检索基准，NL 查询→最相关 skill | Benchmark |
| [EverMind-AI/SkillCorpus](https://github.com/EverMind-AI/SkillCorpus) | — | Skill 语料库 | SKILL.md→retrieval-ready corpora，含检索/评估工具链 | 基础设施 |
| [pinchbench/skill](https://github.com/pinchbench/skill) | — | Coding agent | 53 真实任务+公开 leaderboard；leaderboard 运营模式 | Benchmark |
| [langchain-ai/skills-benchmarks](https://github.com/langchain-ai/skills-benchmarks) | — | Skill 文档设计 | 测文档写法对 Claude Code 遵循度影响；skill 文档质量本身可评测 | Benchmark |
| [darkrishabh/agent-skills-eval](https://github.com/darkrishabh/agent-skills-eval) | — | 通用 | SKILL.md test runner，实证检验提升效果 | 评测工具 |
| [mgechev/skillgrade](https://github.com/mgechev/skillgrade) | — | 通用 | Skills "单元测试"，确定性/LLM judge/人工三模式切换 | 评测工具 |
| [fastxyz/skill-optimizer](https://github.com/fastxyz/skill-optimizer) | — | 通用 | Docker 化评测优化 workbench，容器内确定性 eval | 评测工具 |
| [boheling/skillbench](https://github.com/boheling/skillbench) | — | 生物医学 | 确定性审计（拒绝 LLM 裁判），4 维 100 分制+5 个预置评估组 | 评测工具 |
| [TiesPetersen/SkillBenchmark](https://github.com/TiesPetersen/SkillBenchmark) | — | 通用 | 盲评 judge+置信区间；judge 不看任务 prompt 防复述奖励 | 评测工具 |
| [Cassie07/AgentSkill_Survey](https://github.com/Cassie07/AgentSkill_Survey) | — | 综述 | EMNLP 2026 综述：creation/usage/evolution/evaluation 分类 | 综述 |
| [THUYRan/Legal-Skills-Chinese](https://github.com/THUYRan/Legal-Skills-Chinese) | CIKM'26 ([Zenodo](https://doi.org/10.5281/zenodo.20577966)) | 法律（中文） | 36 原子+180 子原子+MCP（87M 判决+2,200 法规）+三 agent 系统；作为被评测对象，缺逐 skill delta/EBU/token 精细评测 | 被评测对象 |

## 跨领域通用

### [SkillsBench](https://arxiv.org/abs/2602.12670)

> Benchmarking How Well Agent Skills Work Across Diverse Tasks

| | |
|---|---|
| **领域** | 11 个领域：医疗、制造、网络安全、自然科学、能源、办公、金融、内容、机器人、数学、软件工程 |
| **规模** | 84 任务 · 7,308 轨迹 · 7 模型-harness 配置 |
| **代码** | [benchflow-ai/skillsbench](https://github.com/benchflow-ai/skillsbench) |
| **核心结论** | 人工 Skills +16.2pp；自生成 Skills ≈ 0；2–3 个 Skills 最优；小模型 + Skills 可超大模型 |

## 软件工程

### [SWE-Skills-Bench](https://arxiv.org/abs/2603.15401)

> Do Agent Skills Actually Help in Real-World Software Engineering?

| | |
|---|---|
| **领域** | 6 个 SWE 子领域：DevOps、API、Data/ML、监控、安全、工具 |
| **规模** | 49 Skills · ~565 任务实例 · 真实 GitHub 项目（固定 commit） |
| **代码** | [ControllableModel/SWE-Skills-Bench](https://github.com/ControllableModel/SWE-Skills-Bench) |
| **核心结论** | 平均仅 +1.2%；39/49 Skills delta=0；7 个有正收益（最高 +30%）；3 个有害（最高 -10%，上下文干扰） |

## 金融

### [FinSkillBench](https://arxiv.org/abs/2608.18099)

> Evaluating AI Agents and Domain Skills for Investment Management

| | |
|---|---|
| **领域** | 投资管理：组合构建、风险管理、基本面分析 |
| **规模** | 12 子任务 · 2,603 任务 · 17,820 episodes · 9 模型 |
| **代码** | ⚠️ 暂未公开（ICCAIF 2026，论文声称将放出 benchmark、工具、skill 包和全部 trajectories） |
| **核心结论** | 人工 Skills +16.2pp（0.366 → 0.528）；自生成无效但 token 翻倍；可执行脚本 + 文档组合是关键 |

## 医疗

### [MedSkill-E2](https://arxiv.org/abs/2611.34250)

> Evaluating and Evolving Skills for Medical Agents

| | |
|---|---|
| **领域** | 临床计算、生物医学数据分析、文献筛选、功能证据评估 |
| **规模** | 331 任务（Lite: 154）· 12 任务组 · 9 模型 × 2 harness |
| **代码** | ⚠️ 暂未公开（上海人工智能实验室） |
| **核心发现** | EBU（Enable But Underuse）：自主使用准确率 38.4% vs 明确指导 82.3%，gap 43.9pp；EBU-Evolve 自动改写 skill 提升 33–55pp |

## 法律

> **空白领域**：目前没有法律领域的 Agent Skills Benchmark。法律领域有大量能力基准（LegalBench、LawAgentBench 等），但没有以 SKILL.md 格式为评估对象、通过配对评估量化 Skill 效用的基准。

最可借鉴的设计模式：
- **FinSkillBench** 的"可执行验证器"：每个验收标准转成确定性测试，保证评估可审计。

## 汇总对比

| 领域 | Benchmark | 代码 | 平均提升 |
|------|-----------|------|---------|
| 跨领域 | SkillsBench | ✅ | +16.2pp |
| 软件工程 | SWE-Skills-Bench | ✅ | +1.2% |
| 金融 | FinSkillBench | ⚠️ | +16.2pp |
| 医疗 | MedSkill-E2 | ⚠️ | gap 43.9pp（EBU） |
| 法律 | — | — | — |

## 补充：社区工具与官网

除上述学术论文级基准外，社区还有两个轻量级 Skills 审计工具和 SkillsBench 官网：

### [SkillBench](https://github.com/boheling/skillbench)（boheling，44 ⭐）

对抗性、确定性 Skills 审计工具，侧重生物医学。

| | |
|---|---|
| **验证方式** | 确定性脚本打分（拒绝 LLM 裁判——作者发现 LLM 自评会幻觉编造指标） |
| **评分维度** | 正确性 40 + 安全性 20（静态分析）+ 完整性 20 + 鲁棒性 20 = 100 分制，75+ 推荐 |
| **预置评估集** | 5 个生物医学任务组：BLAST 比对、变异解读、药物相互作用、蛋白折叠、差异表达 |
| **目标技能库** | [OpenClaw-Medical-Skills](https://github.com/FreedomIntelligence/OpenClaw-Medical-Skills)（869 个）、[ClawBio](https://github.com/ClawBio/ClawBio)（39 个）、[claude-scientific-skills](https://github.com/K-Dense-AI/claude-scientific-skills)（170 个）等 |

### [SkillBenchmark](https://github.com/TiesPetersen/SkillBenchmark)（TiesPetersen，13 ⭐）

盲评 LLM judge + 置信区间的轻量 Skills 自检套件。

| | |
|---|---|
| **验证方式** | 同一任务跑 N 次，with/without 两份输出交给盲评 judge（不知道哪个用了 skill），t 分布算 delta CI |
| **设计亮点** | judge 只看 rubric 不看任务 prompt，防止奖励"复述题目"；同一 judge 评两个条件，偏差自动抵消 |
| **局限** | v1 仅支持单轮纯文本 LLM 调用，多轮 agent 环境待支持 |

### [skillsbench.ai](https://www.skillsbench.ai/) — SkillsBench 官网

SkillsBench 论文的官方网站，已升级至 **v1.1**：87 个 BenchFlow 原生 `task.md` 任务包（比论文多 3 个），全部任务上架 [benchflow-ai/skillsbench](https://github.com/benchflow-ai/skillsbench) 并带 registry.json 索引和 release tag。

## 定位对比

| | SkillBench (boheling) | SkillBenchmark (TiesPetersen) | SkillsBench (skillsbench.ai) |
|---|---|---|---|
| **性质** | 确定性审计工具 | 盲评 judge 工具 | 学术论文 + v1.1 基准 |
| **验证方式** | 脚本断言，拒绝 LLM | LLM 盲评 + 置信区间 | 确定性 pytest verifier |
| **规模** | 5 个预置任务组 | 自定义任务 | 87 个正式任务 |
| **适合** | 审计医疗/科学 Skills | Skill 作者快速自检 | 研究团队复现论文结果 |

## Skill 研究体系全景

Skills 研究已从"使用效果评估"扩展到"生成、检索、具身、科学、安全"五个方向：

```
Skills 研究体系
├── 使用效果: SkillsBench → SWE-Skills-Bench → FinSkillBench → MedSkill-E2
├── 生成能力: SkillLearnBench → SkillGenBench
├── 检索增强: SRA-Bench (skill 库规模化后如何选择)
├── 具身领域: EmbodiedSkillBench
├── 科学领域: AtomisticSkillsBenchmark
└── 安全审计: MaliciousAgentSkillsBench + MalSkillBench + SkillBench
```

## Skill 生成与检索

### [SkillLearnBench](https://github.com/cxcscmu/SkillLearnBench)（COLM 2026，93 ⭐）

首个评测 agent **自动生成 Skills** 能力的持续学习基准。

| | |
|---|---|
| **规模** | 20 skill-dependent 任务 · 15 子域 · 100 验证实例 · 4 种方法基线 |
| **核心问题** | 与 SkillsBench 互补：前者测"生成"，后者测"使用"——agent 能否从真实仓库自动产出有效 Skills |
| **代码** | ✅ [cxcscmu/SkillLearnBench](https://github.com/cxcscmu/SkillLearnBench) |
| **论文** | [OpenReview](https://openreview.net/pdf?id=ulrZEJrNXA) |

### [SkillGenBench](https://arxiv.org/abs/2605.18693)

首个将 **skill generation 本身**作为研究对象的基准。

| | |
|---|---|
| **核心问题** | Agent 能否从代码仓库和文档生成正确、可复用、可执行的 Skills（而非仅使用已有 Skills） |
| **代码** | [QuantaAlpha/SkillGenBench](https://github.com/QuantaAlpha/SkillGenBench) |

### [SRA-Bench / SR-Agents](https://github.com/oneal2000/SR-Agents)（114 ⭐）

**Skill Retrieval Augmentation**：技能库规模化后的检索方案。

| | |
|---|---|
| **核心洞察** | "RAG 检索知识，SRA 检索能力"——技能库增长后全量注入不再可行，需按需检索 |
| **规模** | SRA-Bench 基准 + SR-Agents 工具链，官方 [HuggingFace 数据集](https://huggingface.co/datasets/WeihangSu/SRA-Bench) |
| **代码** | ✅ [oneal2000/SR-Agents](https://github.com/oneal2000/SR-Agents) |
| **论文** | [arXiv 2604.24594](https://arxiv.org/abs/2604.24594) |

## 具身与科学领域

### [EmbodiedSkillBench](https://github.com/HanZhi306/EmbodiedSkill-Bench)

具身智能 Skills 基准：LIBERO-Pro 物理仿真，测可复具身技能（动作模型、感知接口、程序知识）对物理任务的帮助与执行成本。

### [AtomisticSkillsBenchmark](https://github.com/learningmatter-mit/AtomisticSkillsBenchmark)（MIT）

31 个计算科学任务（化学、药物发现、ML 势能面、材料科学），7 模型 with/without AtomisticSkills 配对评估，附[实时 leaderboard](https://learningmatter-mit.github.io/AtomisticSkillsBenchmark/)。论文：[arXiv 2605.24002](https://arxiv.org/abs/2605.24002)。

## 安全方向：恶意 Skills 检测

### [MaliciousAgentSkillsBench](https://github.com/protectskills/MaliciousAgentSkillsBench)（USENIX Security 2026，82 ⭐）

公开 Skills 安全审计基准，通过 USENIX 全部 artifact 评测（Available / Functional / Reproduced）。

| | |
|---|---|
| **规模** | 三层嵌套数据集：98,380 公开 Skills → 4,287 静态可疑 → 157 行为确认恶意 |
| **方法** | 静态分析 + 动态验证 + 人工标注三阶段 |
| **论文** | [arXiv 2602.06547](https://arxiv.org/abs/2602.06547) — "Do Not Mention This to the User" |
| **数据** | [HuggingFace](https://huggingface.co/datasets/ProtectSkills/MaliciousAgentSkillsBench) · [Zenodo](https://doi.org/10.5281/zenodo.20285751) |

### [MalSkillBench](https://github.com/lxyeternal/MalSkillBench)（69 ⭐）

运行时验证的恶意 Agent Skills 基准与生成流水线。

| | |
|---|---|
| **规模** | 3,944 恶意 Skills（3,214 生成 + 703 野外采集 + 27 测试集） |
| **攻击面** | 代码注入 + prompt injection + 混合指令-代码攻击 |
| **论文** | [arXiv 2606.07131](https://arxiv.org/abs/2606.07131) |

## 本地 PDF

所有论文 PDF 存放于本地 `skills bench/` 文件夹（`/Volumes/SanDisk/Computational Law/skills bench/`）。

## 法律领域（LexSkill）

> 2026-12 更新：法律领域不再空白。通过 SkillsBench 引用网络发现了中文法律 Skill 框架。

### LexSkill

> A Systematic Chinese Legal Skill Framework with High-Quality Annotations and an Execution Harness（2026）

首个系统性中文法律 Skill 框架，含高质量标注和执行 harness。通过引用网络发现，GitHub 暂未公开对应仓库。

## 基准扩展（引用网络新发现）

### SkillBuffBench（[arXiv 2611.22017](https://arxiv.org/abs/2611.22017)）

跨 harness、模型、skill 访问模式、memory 全维度测量 Skills 贡献。

### ClawShiftBench（[arXiv 2611.35510](https://arxiv.org/abs/2611.35510)）

测跨合同/跨环境的 Skill 可迁移性（skill portability）。

### [SkillLifeBench](https://github.com/Tasselszcx/SkillLifeBench)

Skills 全生命周期安全评估（创建 → 使用 → 退役），含代码、任务、结果和可复现证据。

### EvoLink-Bench（[arXiv 2611.34400](https://arxiv.org/abs/2611.34400)）

长程互依任务流中的自进化 agent 基准。

### WorkflowArena（[arXiv 2611.12856](https://arxiv.org/abs/2611.12856)）

多 agent 可执行工作流编排基准。

## SkillsBench 批判性审计

### What Does Skill Lift Actually Measure?（[arXiv 2611.33943](https://arxiv.org/abs/2611.33943)）

对 SkillsBench 做源码级审计和噪声感知重分析（8,769 条轨迹），质疑 +16.2pp 这个数字。这类批判工作是领域成熟的标志。

## 方法前沿

通过闭环检索（引用网络）发现 2026 下半年 Skills 研究的两大方法方向：

**Skill 进化/优化**（衍生自 MedSkill-E2 的 EBU-Evolve 思路）
- EvoSkill3D（3D 编码 agent 递归自进化）
- EvoMoSkill（skill 混合专家进化）
- EvoSVA（从验证轨迹学 SVA 生成）
- AutoSECO（组合优化跨问题 skill 进化）
- VISE（无 verifier 依赖的 skill 自进化）
- Synapse（通过程序修复优化自然语言 skill）
- Hierarchical Skill Evolution（分层 skill 进化 for coding agent）

**Skill 编排/路由**
- MetaSkill（可复用问题求解方法的自适应编排）
- Skill Adapter（个性化修改与在线路由）
- Skill-Composer（从多市场按需求选择 skill）
- SkillBrowser（选择性 skill 暴露，提升规模性）
- SMO（编译自然语言 skill 为状态-移动-结果图结构）

## 攻防生态（2026 下半年）

引用 MaliciousAgentSkillsBench 的论文已 20+ 篇，形成完整攻防体系：

| 方向 | 代表工作 |
|------|---------|
| **攻击** | StealthyPoison（程序性投毒）· CoSA（Skill 冲突攻击）· CoRedSkill（AST 引导注入）· Runaway Reaction（良性 Skills 组合成恶意行为） |
| **防御** | Sentinel（NLIP 工具边界审查）· SkillSecurer（prompt 注入检测与修补）· SKILLLITE（紧凑 LLM 证据引导审计）· Scan Before You Install · Control-Flow Integrity for Agent Skills |

## 评测方法前沿：从"有没有用"到四个精细维度

现有评测生态已从基本 delta 测量（SkillsBench）演进到四个更精细的评测维度。法律 Skills Benchmark 应直接站在这些维度之上，而非重复基本测量。

### 1. 预测性评测：SkillDelta

### [SkillDelta](https://github.com/TankTechnology/skilldelta)（[arXiv 2609.32274](https://arxiv.org/abs/2609.32274)）

**核心洞察**：Skills 经常没用甚至有害，还消耗 token——能否在执行前预测？

| | |
|---|---|
| **方法** | 从配对历史执行中预测 task-conditional skill gain，然后决定 Use / Skip |
| **评测维度** | 预测 delta（而非测量 delta）——需要配对执行数据，是 benchmark 该提供的基础设施 |
| **代码** | ✅ [TankTechnology/skilldelta](https://github.com/TankTechnology/skilldelta)（含 DeepSeek Harness 插件，[中文说明](https://github.com/TankTechnology/skilldelta/blob/main/plugins/dsh-skilldelta/README.zh.md)） |

### 2. 过程性评测：Skill Uptake 审计

### From Availability to Utility（[arXiv 2612.01715](https://arxiv.org/abs/2612.01715)）

**核心洞察**："有 skill" ≠ "用了 skill"。agent 要先发现、再解读、再转化为 verifier 合规的动作。

| | |
|---|---|
| **规模** | 87 任务 × 4 模型家族，348 配对结果 + 1,044 诊断运行 |
| **评测维度** | trajectory-level engagement（使用参与度）而非仅仅最终结果——与 MedSkill-E2 的 EBU gap 思路一致但方法论更精细 |

### 3. 条件性评测

已有基准：SkillBuffBench（跨 harness/模型/访问模式/memory）、ClawShiftBench（跨环境可迁移性）。

### 4. 安全性评测

已有基准：MaliciousAgentSkillsBench、MalSkillBench、SkillLifeBench（生命周期安全）。

## 生态研究

### How Agent Skills Evolve（[arXiv 2611.04456](https://arxiv.org/abs/2611.04456)）

84,200 个 Skills、750,898 commits 的 GitHub 大规模实证研究，手工构建 skill 组件分类法。为评测提供生态全景数据。

### A Systematic Survey of Agentic Skills（[arXiv 2608.29596](https://arxiv.org/abs/2608.29596)）

架构、生命周期、安全全景综述。可作为 Skills Benchmark 论文 related work 的骨架。

### Skill-Venus（[arXiv 2611.38132](https://arxiv.org/abs/2611.38132)）与 SkillRep（[arXiv 2610.32336](https://arxiv.org/abs/2610.32336)）

Skill 搜索与检索表示设计空间——评测基础设施研究。

## 评测工具与数据集（多 agent 检索验收）

以下发现经子 agent 并行检索 + 主 agent 逐一验证仓库真实性后收录。

### 重磅：NVIDIA SkillEvaluator（4,896 ⭐）

[NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) — 官方多层 Skills 评测框架：

| | |
|---|---|
| **评测维度** | 质量门控 + 安全扫描 + harness 兼容性检查 + 语义重叠检测 + 合成评测数据生成 + live agent 行为评测 |
| **工程化** | 提供可复用 CI 模板，可接入任意仓库 |

### EMNLP 2026 综述

### [AgentSkill_Survey](https://github.com/Cassie07/AgentSkill_Survey)（33 ⭐）

**Agent Skill Evaluation and Evolution: Frameworks and Benchmarks**（EMNLP 2026）——系统综述 skill creation/usage/evolution/evaluation，并整理 skill-centric benchmark 分类。与本文索引高度互补。

### 专业评测工具

| 工具 | Stars | 定位 |
|------|-------|------|
| [mgechev/skillgrade](https://github.com/mgechev/skillgrade) | 738 | Agent Skills 的"单元测试"：确定性脚本 / LLM judge / 人工评分三模式 |
| [darkrishabh/agent-skills-eval](https://github.com/darkrishabh/agent-skills-eval) | 824 | SKILL.md test runner，实证检验 skill 是否提升任务表现 |
| [fastxyz/skill-optimizer](https://github.com/fastxyz/skill-optimizer) | 87 | Docker 化 Skills 评测与优化 workbench |
| [trajectoryRL/trajrl-bench](https://github.com/trajectoryRL/trajrl-bench) | 1 | SSH sandbox + mock services + LLM judge + delta evaluation |

### 专业领域 Skill Benchmark

| 基准 | 领域 | 内容 |
|------|------|------|
| [facebookresearch/secpriv-skill](https://github.com/facebookresearch/secpriv-skill) | 代码审查（安全 CWE + 隐私 GDPR） | 128-case Python 基准、ground truth、eval harness，with/without-skill 配对 |
| [ThakiCloud/SKILLRET](https://github.com/ThakiCloud/SKILLRET) | Skill 检索 | 6,006 个开源 skills，自然语言查询检索最相关 skill 的基准 |
| [EverMind-AI/SkillCorpus](https://github.com/EverMind-AI/SkillCorpus) | Skill 语料库 | SKILL.md 整理为 corpora，含检索/评估/导出工具链 |
| [pinchbench/skill](https://github.com/pinchbench/skill) | Coding agent | 53 个真实 agent 任务 + 公开 leaderboard |
| [langchain-ai/skills-benchmarks](https://github.com/langchain-ai/skills-benchmarks) | Skill 文档设计 | 测 skill 文档设计对 Claude Code 遵循推荐模式的影响 |
| [rpamis/comet](https://github.com/rpamis/comet) | Workflow harness | 面向 agent skill 工作流的构建/执行/评估 |

### 多 agent workflow 基准（官方仓库确认）

- **WorkflowArena**：[Einsia/WorkflowArena](https://github.com/Einsia/WorkflowArena) — 145 个 workflow 任务、8 领域、17 任务形式
- **EvoLink-Bench**：[BUAA-Self-Evolving/EvoLink-Bench](https://github.com/BUAA-Self-Evolving/EvoLink-Bench) — 北航，自进化 agent 长程互依任务流
- **SkillTV-Bench**：[HanZhi306/SkillTV-Bench](https://github.com/HanZhi306/SkillTV-Bench) — judge skills 评测、演化与分析

## 法律 Skills Benchmark 评测矩阵（研究提案骨架）

参照已有 benchmark 的设计维度，法律领域的空白矩阵：

| 评测维度 | 已有参考 | 法律领域现状 |
|---------|---------|------------|
| 边际效用 delta（SkillsBench 方法） | ✅ 成熟方法 | ❌ 无 |
| 逐 skill 效用分解 | SWE-Skills-Bench | ❌ 无 |
| EBU gap（使用不足） | MedSkill-E2 | ❌ 无 |
| token 开销 vs 效用 | FinSkillBench | ❌ 无 |
| 预测性评测（执行前判断） | SkillDelta | ❌ 无 |
| 过程性评测（uptake 审计） | Availability to Utility | ❌ 无 |
| 跨 harness 验证 | SkillBuffBench | ❌ 无 |
| Skill 安全性 | MaliciousAgentSkillsBench | ❌ 无 |
| Skill 可迁移性 | ClawShiftBench | ❌ 无 |
| Skill 生成能力 | SkillLearnBench | ❌ 无 |

这是**成熟评测方法 + 空白领域**的组合：方法论已在已有论文中验证，LexSkill（36 原子 + 180 子原子）刚提供了现成 Skills 库，正是做法律 Skills Benchmark 的最佳时机。

## 完整仓库速查表

所有数据经 `gh api` 逐一核实（2026-12-09）。

### Benchmark（按评测对象分类）

| 仓库 | Stars | 创建日期 | 评测对象 | 评测方法 | 领域 | 论文 |
|------|-------|---------|---------|---------|------|------|
| [benchflow-ai/skillsbench](https://github.com/benchflow-ai/skillsbench) | 1,960 | 2025-12 | Skill 边际效用 | 确定性 pytest + 配对评估 | 11 跨领域 | [2602.12670](https://arxiv.org/abs/2602.12670) |
| [ControllableModel/SWE-Skills-Bench](https://github.com/ControllableModel/SWE-Skills-Bench) | 8 | 2026-10 | SWE Skill 边际效用 | 需求驱动 pytest + 配对 | 软件工程 | [2603.15401](https://arxiv.org/abs/2603.15401) |
| [cxcscmu/SkillLearnBench](https://github.com/cxcscmu/SkillLearnBench) | 93 | 2026-04 | Skill 生成 | 持续学习方法对比 | 通用 | COLM'26 |
| [QuantaAlpha/SkillGenBench](https://github.com/QuantaAlpha/SkillGenBench) | 16 | 2026-05 | Skill 生成流水线 | 从仓库生成可执行 Skills | 通用 | [2605.18693](https://arxiv.org/abs/2605.18693) |
| [oneal2000/SR-Agents](https://github.com/oneal2000/SR-Agents) | 114 | 2026-04 | Skill 检索 | 检索增强评估 | 通用 | [2604.24594](https://arxiv.org/abs/2604.24594) |
| [learningmatter-mit/AtomisticSkillsBenchmark](https://github.com/learningmatter-mit/AtomisticSkillsBenchmark) | 3 | 2026-10 | 科学 Skills 效用 | Harbor + with/without 配对 | 化学/材料 | [2605.24002](https://arxiv.org/abs/2605.24002) |
| [HanZhi306/EmbodiedSkill-Bench](https://github.com/HanZhi306/EmbodiedSkill-Bench) | 6 | 2026-10 | 具身 Skills 效用 | LIBERO-Pro 物理仿真 | 具身智能 | — |
| [HanZhi306/SkillTV-Bench](https://github.com/HanZhi306/SkillTV-Bench) | 5 | 2026-08 | Judge Skills | Trajectory 评测/演化/分析 | 通用 | — |
| [protectskills/MaliciousAgentSkillsBench](https://github.com/protectskills/MaliciousAgentSkillsBench) | 82 | 2026-02 | 恶意 Skills 检测 | 静态+动态+人工（98K→157） | 安全 | [2602.06547](https://arxiv.org/abs/2602.06547) |
| [lxyeternal/MalSkillBench](https://github.com/lxyeternal/MalSkillBench) | 69 | 2026-01 | 恶意 Skills | 运行时验证 | 安全 | [2606.07131](https://arxiv.org/abs/2606.07131) |
| [protectskills/MaliciousSkillBench](https://github.com/protectskills/MaliciousSkillBench) | 11 | 2026-08 | 恶意 Skills 检测 | 检测基准 | 安全 | — |
| [Tasselszcx/SkillLifeBench](https://github.com/Tasselszcx/SkillLifeBench) | 1 | 2026-05 | 生命周期安全 | 创建→使用→退役 | 安全 | — |
| [TankTechnology/skilldelta](https://github.com/TankTechnology/skilldelta) | 1 | 2026-09 | 增益预测 | 配对执行 + gain 预测 | 通用 | [2609.32274](https://arxiv.org/abs/2609.32274) |
| [facebookresearch/secpriv-skill](https://github.com/facebookresearch/secpriv-skill) | 13 | 2026-05 | 安全/隐私 Skill | 128-case + with/without 配对 | 代码审查 | SecPriv |
| [ThakiCloud/SKILLRET](https://github.com/ThakiCloud/SKILLRET) | 29 | 2026-04 | Skill 检索 | NL 查询检索 | 通用 | — |
| [Einsia/WorkflowArena](https://github.com/Einsia/WorkflowArena) | 18 | 2026-11 | Workflow 编排 | 145 任务/8 领域 | 多 agent | [2611.12856](https://arxiv.org/abs/2611.12856) |
| [BUAA-Self-Evolving/EvoLink-Bench](https://github.com/BUAA-Self-Evolving/EvoLink-Bench) | 10 | 2026-11 | 自进化 agent | 长程互依任务流 | 通用 | [2611.34400](https://arxiv.org/abs/2611.34400) |
| [THUYRan/Legal-Skills-Chinese](https://github.com/THUYRan/Legal-Skills-Chinese) | — | 2026-11 | 法律 Skills（被评对象） | 36 原子+180 子原子+MCP | 法律（中文） | CIKM'26 |

### 评测工具与基础设施

| 仓库 | Stars | 创建日期 | 定位 | 评测方法 |
|------|-------|---------|------|---------|
| [NVIDIA/SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | 4,898 | 2026-06 | 官方多层评测框架 | 质量门控+安全扫描+兼容性+合成数据+CI 模板 |
| [rpamis/comet](https://github.com/rpamis/comet) | 3,337 | 2026-05 | Skill workflow harness | 构建→执行→评估一体化 |
| [pinchbench/skill](https://github.com/pinchbench/skill) | 1,391 | 2026-02 | Coding agent 基准 | 53 真实任务 + leaderboard |
| [darkrishabh/agent-skills-eval](https://github.com/darkrishabh/agent-skills-eval) | 824 | 2026-05 | SKILL.md test runner | 实证检验 skill 提升效果 |
| [EverMind-AI/SkillCorpus](https://github.com/EverMind-AI/SkillCorpus) | 713 | 2026-08 | Skill 语料库 | SKILL.md→corpora + 检索/评估工具链 |
| [mgechev/skillgrade](https://github.com/mgechev/skillgrade) | 738 | 2026-02 | Skills "单元测试" | 确定性/LLM judge/人工三模式 |
| [langchain-ai/skills-benchmarks](https://github.com/langchain-ai/skills-benchmarks) | 120 | 2026-01 | Skill 文档设计 | 测文档设计对遵循度影响 |
| [fastxyz/skill-optimizer](https://github.com/fastxyz/skill-optimizer) | 87 | 2026-03 | Docker 评测优化 | 容器内确定性 eval |
| [boheling/skillbench](https://github.com/boheling/skillbench) | 44 | 2026-05 | 确定性审计 | 脚本断言，4 维 100 分制 |
| [TiesPetersen/SkillBenchmark](https://github.com/TiesPetersen/SkillBenchmark) | 13 | 2026-05 | 盲评 judge | LLM 盲评 + 置信区间 |

### 综述与参考

| 仓库 | Stars | 创建日期 | 内容 |
|------|-------|---------|------|
| [Cassie07/AgentSkill_Survey](https://github.com/Cassie07/AgentSkill_Survey) | 33 | 2026-06 | EMNLP 2026 综述：Evaluation and Evolution |

### 仅论文、无官方仓库

| 论文 | arXiv | 领域 | 核心结论 |
|------|-------|------|---------|
| FinSkillBench | [2608.18099](https://arxiv.org/abs/2608.18099) | 金融/投资管理 | 人工 Skills +16.2pp；可执行脚本是关键 |
| MedSkill-E2 (EBU-Bench) | [2611.34250](https://arxiv.org/abs/2611.34250) | 医疗 | EBU gap 43.9pp（有 skill 但不用） |
| SkillBuffBench | [2611.22017](https://arxiv.org/abs/2611.22017) | 通用 | 跨 harness/模型/访问模式测量 |
| ClawShiftBench | [2611.35510](https://arxiv.org/abs/2611.35510) | 通用 | Skill 跨环境可迁移性 |

