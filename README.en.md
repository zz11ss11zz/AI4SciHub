<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/wordmark-dark.svg">
    <img src="assets/wordmark.svg" alt="AI4SCI" width="260">
  </picture>
</p>

**[简体中文](README.md) · English**

# Special: Four years of foundation models for interatomic potentials (2022.11.28–2026.11.28)

| Claude Fable 5.2 | GPT6 Astra | Gemini 4 Carbon |
| --- | --- | --- |
| https://github.com/user-attachments/assets/4610ac1d-d926-491c-8ffc-de0dc898e112 | https://github.com/user-attachments/assets/86a9e26b-ca36-411a-8f7b-0b2ac91dc5b8 | https://github.com/user-attachments/assets/6dc35325-f65d-46ca-ac2b-98ac35aeb865 |

[Read the original video production prompt in Chinese](README.md).

# AI4SCI · Research intelligence for computational science and industrial simulation

AI4SciHub curates research that uses AI or scientific computing in materials science, chemistry, medicine, condensed-matter physics, and related industrial applications. It also tracks benchmarks, software releases, and industry research. Follow the source links to the paper, benchmark, or official announcement.

**[Open the English site][home] · [打开中文站](https://ai4scihub.com/?lang=zh) · [Suggest a source][suggest]**

Use the site’s language switch to browse the same sections in English or Chinese. English paper pages show the author’s original abstract where available. The Chinese edition provides abstract translations and explains why papers are worth reading. Selected open-access papers also have reading guides.

[![English AI4SCI feed showing date groups, filters, and paper cards](assets/feed-en.png)][home]

*English research feed, captured December 5, 2026.*

## Which studies do we cover?

Studies must directly address materials, chemistry, medicine, condensed matter physics or their industrial applications and use at least one method below. Reviews and perspectives must discuss how these methods are applied in those fields.

| Method family | Methods we cover |
| --- | --- |
| **Simulation & Scientific Computing** | First-principles calculations, quantum chemistry, molecular dynamics, finite element methods and engineering simulation, and other scientific computing methods such as combinatorial optimization, statistical inference and numerical solvers. |
| **Artificial Intelligence** | AI for Science (scientific discovery, prediction and studies of underlying mechanisms)<br>AI for Industry (industrial R&D, design and process optimization) |

A study can carry several labels. For example, a molecular dynamics simulation using a machine-learned potential qualifies for both Molecular Dynamics and AI for Science.

We exclude purely experimental studies, work limited to routine statistics or plotting, and articles that mention AI or simulation without using or discussing the methods.

[Explore the methods and articles on AI4SciHub](https://ai4scihub.com/about?lang=en#scope)

## Explore AI4SCI

| Section | What you can do |
| --- | --- |
| [Research feed][home] | Browse by original publication date and narrow the results by field, method, or keyword. |
| [Reporting & opinion][magazine] | Filter news, features, and commentary by publication and follow links to the original articles. |
| [Researchers & labs][groups] | Find groups by name, institution, or research area and open their homepages. |
| [Machine-learning force fields][mlff] | Start with Matbench Discovery, browse source leaderboards for tasks such as stability, structure relaxation, dynamics, phonons, and thermal conductivity, or open the NIST CHIPS-FF and MatCalc-Bench benchmarks. |
| [Agent4Science][agents] | Explore agents, tools, and papers by research task, including experiment design and data analysis. |
| [Journal tracker][journals] | Browse specialist AI for Science journals and journals grouped by publisher. |
| [Conference tracker][conferences] | Browse events by month or follow the NeurIPS, AI4X, and AI4Mat series to their programmes and past editions. |
| [Software][software] and [repositories][repositories] | Switch between the two directories to find projects such as VASP, LAMMPS, MOOSE, or FAIRChem, see when they were last checked, and follow official updates. |
| [Industry tracker][industry] | Filter updates in materials, chemistry, and drug discovery by company or research task and follow the official evidence. |
| [Skills tracker][skills] | Find research skills collections such as Academic Research Skills and Nature Skills, along with their official releases where available. |
| [Bookmarks][bookmarks] | Reopen saved items. Bookmarks are stored in the current browser. |

## Three ways to use AI4SCI

### Read a paper, from the research question to the original source

For a worked example, open [Kirigami Auxetic Metamaterial Sheets Based on Archimedean Tilings][paper]. Its four author keywords are *auxeticity*, *kirigami*, *metamaterials*, and *tessellations*. The card gives these terms before the section explaining why the paper matters.

Suppose you are looking at molecular simulation for drug delivery. Start in the [research feed][home] with the medicine and simulation filters. Open a paper and read the abstract to see what the authors simulated and what their results support. Follow the paper link to check the methods and conditions. If you want to discuss it at a lab meeting, [bookmark it][bookmarks]. Bookmarks are stored in the current browser.

Advanced search lets you combine journal, research topic, and original publication date. Paper cards show author keywords when they can be verified against the paper or a matching DOI record.

AI4SCI organizes research by original publication date. It uses the author’s abstract to check the subject, the AI or simulation methods used, and the main findings. Selected open-access papers also have full-text reading guides.

### Choose a force field, starting with the task

The [machine-learning force field page][mlff] opens with the overall Matbench Discovery leaderboard. If you care about structure relaxation or thermal conductivity, switch to the relevant task. To explore model size, open the Pareto frontier. It plots trainable parameter count against the Matbench composite performance score (CPS). The frontier helps identify which models lead on CPS at different parameter budgets.

The page keeps the source rankings and links, including separate entries for NIST CHIPS-FF and MatCalc-Bench. Follow those links to check the test set, metric, and model version before comparing scores.

[![English machine-learning force field leaderboard and task tabs](assets/mlff-en.png)][mlff]

### Follow a tool, from its name to the official release notes

In the [Software tab][software], look for VASP, Quantum ESPRESSO, or LAMMPS to see what the tool is used for, which changes AI4SCI tracks, and where maintainers publish updates. Switch to [Repositories][repositories] for projects such as MOOSE or FAIRChem. The directory shows the reported update date and when AI4SCI last checked. To decide whether to upgrade, use the official release notes to check for fixes or changes that affect your calculations.

## Which sources does AI4SCI track?

**[AI4SCI v0.5.0](https://ai4scihub.com/changelog)** · Select the solid electrolyte benchmark on the [MLFF leaderboard][mlff] to compare model results and find the paper title and authors in the source notes. We also added release tracking for 10 research skill repositories and 7 open-source scientific tools.

The [About page][about] lists the journals, conferences, software, repositories and skills we track today. The [source snapshot](SOURCES.md) preserves the November 10, 2026 list.

| Type | Examples | Live directory |
| --- | --- | --- |
| Journals and conferences | Physical Review Letters, Materials Today Physics, NeurIPS proceedings | [Journals][journals] · [Conferences][conferences] |
| Scientific software | VASP, Quantum ESPRESSO, LAMMPS | [Software][software] |
| Code repositories | MOOSE, FAIRChem, MatGL | [Repositories][repositories] |
| Industry research | Google DeepMind, NVIDIA, Meta FAIR | [Industry tracker][industry] |
| Research skills | Academic Research Skills, Nature Skills | [Skills tracker][skills] |

**[Browse the source directory snapshot](SOURCES.md)**

## Suggest a source

Check the [journal directory][journals], [conference tracker][conferences], the [software and repositories tracker][software], or the [source directory snapshot](SOURCES.md) before [submitting a suggestion][suggest]. Include the official link, a category, and why the source is worth following.

For example, “We use this library to train interatomic potentials. Its release notes tell us which model weights are compatible with the ASE interface, so we check them before upgrading.” This context helps maintainers know where to look and which changes matter. To correct a paper entry or suggest a feature, use the [feedback page][feedback] to open a GitHub issue and include the relevant page link. See [About AI4SCI][about] for the editorial approach.

[home]: https://ai4scihub.com/?lang=en
[groups]: https://ai4scihub.com/groups?lang=en
[mlff]: https://ai4scihub.com/mlff?lang=en
[agents]: https://ai4scihub.com/agent4science?lang=en
[journals]: https://ai4scihub.com/sources?lang=en
[software]: https://ai4scihub.com/software?lang=en
[repositories]: https://ai4scihub.com/software?lang=en#repositories
[industry]: https://ai4scihub.com/enterprise?lang=en
[skills]: https://ai4scihub.com/skills?lang=en
[bookmarks]: https://ai4scihub.com/starred?lang=en
[about]: https://ai4scihub.com/about?lang=en
[suggest]: https://github.com/zz11ss11zz/AI4SciHub/issues/new?template=source.yml
[magazine]: https://ai4scihub.com/magazine?lang=en
[conferences]: https://ai4scihub.com/conferences?lang=en
[feedback]: https://ai4scihub.com/feedback?lang=en
[paper]: https://ai4scihub.com/item/0badaf58-ab35-4d70-9b52-a1ae819738d9?lang=en
