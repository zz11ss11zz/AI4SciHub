<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
    <img src="assets/wordmark.svg" alt="AI4SCI" width="260">
  </picture>
</p>

**简体中文 · [English](README.en.md)**

# Special: 致敬基础势函数四周年 (2022.11.28-2026.11.28)

| Claude Fable 5.2 | GPT6 Astra | Gemini 4 Carbon |
| --- | --- | --- |
| https://github.com/user-attachments/assets/4610ac1d-d926-491c-8ffc-de0dc898e112 | https://github.com/user-attachments/assets/86a9e26b-ca36-411a-8f7b-0b2ac91dc5b8 | https://github.com/user-attachments/assets/6dc35325-f65d-46ca-ac2b-98ac35aeb865 |

<details>
<summary>查看视频制作提示词</summary>

清除记忆，新建一个项目。假设你是一个导演与 AI for Science 领域的资深人士。

用你最好的能力做一支 40 秒到 1 分钟的 MLFF foundational potential 四周年致敬动效视频（2022.11.28–2026.11.28），16:9 横版，无旁白，配原创音乐。

内容自己联网查证，讲这四年 MLFF foundational potential 的关键模型、里程碑、模型架构迭代（最好用示意图的形式展示，比如不变与等变，后续有的模型考虑了磁矩，如 CHGNet，以及电荷，如 [QET](https://arxiv.org/abs/2511.07249)），数据集的进步（比如多样性、数据规模、数据采集方法改进等，包括 OMat24、MatPES 等），对 AI for Science 领域的贡献（高通量筛选、加快分子动力学等）和相关研究数目的增长，不得杜撰。不要展示无意义或空洞的图片。

动手前先去 [Google](https://www.google.com/) 和 [Matbench Discovery](https://github.com/janosh/matbench-discovery) 等查找关于这些模型的详细资料。视觉结果要给人科技飞速进步的感觉。Matbench Discovery 如果出现，一定要在最后，因为它不是模型，而是对模型的总览与对比打分。

作为科研领域，相关的所有图片、表述等一定要严谨正确。节奏要快，动效密、画面饱满，消除 AI 感，随音乐卡点。

</details>

# AI4SCI · 科研计算与工业仿真情报

做电池材料的分子动力学模拟，今天有哪些论文值得读？选机器学习力场时，哪个模型在关心的任务上表现更好？常用的科学软件最近发布了什么版本？

AI4SciHub 的中英文站点汇集论文、刊物报道、评测榜单和工具更新，面向材料、化学、医药、凝聚态物理及相关工业应用的研究者。你可以从一个研究问题出发，找到论文、模型或软件，再沿链接回到作者原文、评测榜单或官方公告。

**[打开中文站][home] · [Open English site][english] · [浏览信源目录](SOURCES.md) · [推荐一个信源][suggest]**

站内可以切换「中文 / EN」。英文学术条目在可取得时展示作者原始英文摘要，便于沿原文核对研究问题、方法与结论。

[![AI4SCI 中文信息流，展示领域筛选、原始发表日期和论文卡片](assets/feed.png)][home]

*线上中文信息流，2026 年 12 月 5 日。*

## 哪些研究会被收录？

研究须直接涉及材料、化学、医药、凝聚态物理或这些领域的工业应用，并实际使用下列至少一种方法。综述和观点文章须具体讨论这些方法在相关领域中的应用。

| 方法方向 | 收录的方法 |
| --- | --- |
| **仿真与科学计算**（Simulation & Scientific Computing） | 第一性原理、量子化学、分子动力学、有限元与工程仿真、其他科学计算（如组合优化、统计推断和数值求解） |
| **人工智能**（Artificial Intelligence） | AI for Science（用于科学发现、预测或机理研究）<br>AI for Industry（用于工业研发、设计或工艺优化） |

一篇论文可以有多个标签。用机器学习势函数做分子动力学模拟，可同时标注「分子动力学」和「AI for Science」。

纯实验研究、只做常规统计或绘图的工作，以及仅提及 AI 或仿真的文章不在收录范围内。

[查看网站收录范围及各类文章](https://ai4scihub.com/about#scope)

## 从你的研究问题开始

| 你现在想做什么 | 从这里开始 |
| --- | --- |
| 看今天有哪些论文值得细读 | [科研动态][home]，按领域和研究主题缩小范围 |
| 看期刊如何报道一项进展 | [报道与观点][magazine]，按刊物筛选新闻、特写和评论，再读原文 |
| 找领域内的会议 | [会议追踪][conferences]，按月查看活动，或沿 NeurIPS、AI4X、AI4Mat 系列查看当届日程和往届资料 |
| 为模拟挑选机器学习力场 | [MLFF 榜单][mlff]，切换稳定性、结构优化、动力学或声子与热导等任务 |
| 跟进常用软件或模型仓库 | [软件仓库追踪][software]，在「软件」和「仓库」之间切换，找到维护者的官方发布入口 |
| 跟进企业科研进展 | [企业追踪][enterprise]，按公司或科研任务筛选材料、化学与药物研发动态 |
| 寻找科研工作流和技能 | [Skill 追踪][skills]，查看科研技能集合、近期检查和正式版本 |
| 寻找做相近方向的团队 | [学者与课题组][groups]，搜索姓名、机构或研究方向，再访问课题组主页 |
| 找某个科研环节可用的 Agent | [Agent4Science][agents]，按实验设计、数据分析等任务浏览工具和对应文献 |

## 三种实际用法

### 读论文：从研究问题找到原文

想看一个具体例子，可以打开[基于阿基米德镶嵌的剪纸负泊松比超材料片材][paper]。摘要介绍了剪纸片材的设计，关键词保留原文的 *auxeticity*、*kirigami*、*metamaterials* 和 *tessellations*；下方的「关注理由」解释这项工作为什么值得读。

如果你关心分子模拟在药物递送中的应用，进入[科研动态][home]，从「医药」和「仿真」筛选入手。看到感兴趣的论文，先读中文摘要，判断模拟研究了什么对象、支持了什么结论，再通过原文链接核对方法与条件。想留到组会讨论，可以加入[收藏][starred]；收藏保存在当前浏览器。

高级搜索可以组合期刊、研究方向和原始发表日。论文原文或同 DOI 的权威记录提供可核实的作者关键词时，信息流会在「关注理由」之前展示。

站点按原始发表日整理研究动态。期刊论文依据作者原始摘要核验主题、实际使用的 AI 或仿真方法及主要结论。符合条件的开放获取论文还可补充全文导读。

### 选力场：先看任务，再看模型

在[机器学习力场榜单][mlff]中，Matbench 总榜提供综合表现。若你关心的是结构优化或热导，可以直接切换到对应任务。想比较模型规模时，点击「斩杀线」，横轴是可训练参数量，纵轴是 Matbench 的 CPS 综合分。沿阶梯查找，就能看到给定参数预算下表现最好的模型。

页面保留来源榜单的顺序和入口。NIST CHIPS-FF 和 MatCalc-Bench 各有独立入口。比较数值前，可以回到对应来源核对测试集、指标和模型版本。

[![中文 MLFF 榜单，可按评测任务切换并打开模型来源](assets/mlff.png)][mlff]

### 跟工具：从项目名称找到官方更新

在[软件仓库追踪的「软件」区][software]中搜索 VASP、Quantum ESPRESSO 或 LAMMPS，查看软件用途、关注重点和官方更新入口。切换到[「仓库」区][repos]后搜索 MOOSE 或 FAIRChem，可以找到代码仓库、最近更新时间和本站检查日期。需要判断某次升级会不会影响现有计算时，从官方 Release 的版本说明查起。

## 我们在跟踪哪些来源？

**[AI4SCI v0.5.0](https://ai4scihub.com/changelog)** · 在[机器学习力场榜单][mlff]选择固态电解质评测，可以对照各模型的结果，并在来源说明中查看论文标题和作者。科研工具目录新增 10 个 Skill 仓库和 7 个开源科学软件。

[关于本站][about]列出当前追踪的期刊、会议、软件、仓库和 Skill。仓库中的[信源快照](SOURCES.md)保留了 2026 年 11 月 10 日的名单。

| 类型 | 来源举例 | 去哪里看 |
| --- | --- | --- |
| 期刊与会议 | Physical Review Letters、Materials Today Physics、NeurIPS 论文集 | [期刊追踪][sources] · [会议追踪][conferences] |
| 科研软件 | VASP、Quantum ESPRESSO、LAMMPS | [软件目录][software] |
| 代码仓库 | MOOSE、FAIRChem、MatGL | [仓库目录][repos] |
| 企业研发 | Google DeepMind、NVIDIA、Meta FAIR | [企业追踪][enterprise] |
| 科研技能 | Academic Research Skills、Nature Skills | [Skill 追踪][skills] |

**[查看信源目录快照 →](SOURCES.md)**

## 把你常用的信源推荐给大家

如果你经常读一本专业期刊，或长期关注某个科研工具，欢迎先在[期刊目录][sources]、[会议追踪][conferences]、[软件仓库目录][software]或[信源目录快照](SOURCES.md)按名称或网址查重，再[提交信源推荐][suggest]。表单只需填三项：**官方链接、类别、值得持续关注的理由**。

理由可以具体到你的工作。例如：“我们用这个库做原子间势训练。它的 Release 会说明模型权重和 ASE 接口的兼容性，升级前需要核对。” 这样的背景有助于判断应该跟踪哪个入口、哪些更新值得报道。需要纠正文献内容或提出功能建议时，可从[网站反馈页][feedback]进入 GitHub Issues，并附上相关页面链接。

[home]: https://ai4scihub.com/?lang=zh
[mlff]: https://ai4scihub.com/mlff?lang=zh
[software]: https://ai4scihub.com/software?lang=zh
[repos]: https://ai4scihub.com/software?lang=zh#repositories
[groups]: https://ai4scihub.com/groups?lang=zh
[agents]: https://ai4scihub.com/agent4science?lang=zh
[starred]: https://ai4scihub.com/starred?lang=zh
[sources]: https://ai4scihub.com/sources?lang=zh
[suggest]: https://github.com/zz11ss11zz/AI4SciHub/issues/new?template=source.yml
[english]: https://ai4scihub.com/?lang=en
[enterprise]: https://ai4scihub.com/enterprise?lang=zh
[skills]: https://ai4scihub.com/skills?lang=zh
[magazine]: https://ai4scihub.com/magazine?lang=zh
[conferences]: https://ai4scihub.com/conferences?lang=zh
[feedback]: https://ai4scihub.com/feedback?lang=zh
[about]: https://ai4scihub.com/about?lang=zh
[paper]: https://ai4scihub.com/item/0badaf58-ab35-4d70-9b52-a1ae819738d9?lang=zh
