# Skills Bench Index

Agent Skills 基准测试（Agent Skills Benchmarks）跨领域索引：软件工程、金融、医疗。

## 背景

[Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) 是结构化的程序性知识包（SKILL.md + 资源），在推理时注入 agent 上下文，无需微调即可扩展模型能力。以下基准通过配对评估（with/without Skills）量化 Skills 的边际效用。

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

