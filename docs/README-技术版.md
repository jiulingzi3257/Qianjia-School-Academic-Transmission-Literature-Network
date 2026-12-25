# 乾嘉学派学术传承文献网络 / Qianjia School Academic Transmission Literature Network

> 构建乾嘉学派学术传承文献网络，锚定近现代中文学术诚信标准，为 AI 时代的古籍整理提供可计算的规则底座。
> Building a scholarly transmission network of the Qianjia (Qianlong-Jiaqing) School of Qing philology to anchor modern Chinese academic integrity standards, and to provide a computable rule-base for classical text processing in the AI era.
>
> **技术版说明（2026-12-25）**：本文是技术版，保留完整字段表、指标口径与文献核验分级，供维护者与审稿人查证。面向普通读者的通俗版在仓库根目录 [`README.md`](../README.md)——先读那一份，需要抠细节再回到这里。同日订正了两条边的标注（E-004 师承授受→方法继承、E-009 师承授受→同派同源），本文若有与此不一致的表述，以通俗版与边表为准。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](../LICENSE)
[![License: CC-BY-4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](../LICENSE-CC-BY-4.0)
[![Standard: GB/T 7714-2025](https://img.shields.io/badge/Standard-GB%2FT%207714--2025-blue.svg)](https://openstd.samr.gov.cn/)
[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)

---

## 目录 / Table of Contents

- [项目概述 / Overview](#项目概述--overview)
- [核心创新点 / Key Innovations](#核心创新点--key-innovations)
- [数据规模 / Data Scale](#数据规模--data-scale)
- [文件结构 / File Structure](#文件结构--file-structure)
- [节点表字段 / Node Table Fields](#节点表字段--node-table-fields)
- [边表字段 / Edge Table Fields](#边表字段--edge-table-fields)
- [权重计算方法 / Weight Calculation](#权重计算方法--weight-calculation)
- [网络统计 / Network Statistics](#网络统计--network-statistics)
- [快速开始 / Quick Start](#快速开始--quick-start)
- [分析代码模块 / Analysis Modules](#分析代码模块--analysis-modules)
- [使用方法 / Usage](#使用方法--usage)
- [著录与核验口径 / Cataloging & Verification Notes](#著录与核验口径--cataloging--verification-notes)
- [引用 / Citation](#引用--citation)
- [许可证 / License](#许可证--license)
- [联系方式 / Contact](#联系方式--contact)

---

## 项目概述 / Overview

**中文**：本项目构建了清代乾嘉学派学术传承的文献网络，包含 **40 个文献节点** 与 **41 条关系边**，覆盖从先秦两汉原典（《说文解字》《尔雅》《诗经》等）、魏晋至宋字书韵书（《切韵》《广韵》《集韵》等）到近现代语文规范化著作（黎锦熙《新著国语文法》《国语辞典》）的学术传承脉络。节点著录参照 GB/T 7714-2025《信息与文献 参考文献著录规则》（武汉大学牵头编制，2026 年 7 月 1 日实施），边表关系设计参考新国标对"图书中的析出文献"的灵活化规定。仓库同时提供完整的 Python 社会网络分析（SNA）管线，可复现所有指标与可视化报告。

**English**: This project constructs a scholarly transmission network of the Qianjia School of Qing-dynasty philology, containing **40 literature nodes** and **41 relational edges**, spanning from pre-Qin and Han classics, through medieval character and rhyme dictionaries, to modern Chinese language standardization works (Li Jinxi's *New Grammar of the National Language*, *Mandarin Dictionary*). Node cataloging references **GB/T 7714-2025** *Information and Documentation — Bibliographic References* (led by Wuhan University, effective July 1, 2026). The repository also ships a complete Python social-network-analysis (SNA) pipeline reproducing all metrics and visualizations.

---

## 核心创新点 / Key Innovations

1. **双轨脉络 / Dual-track lineage**：黎锦熙代表的「国语运动与语文规范化」路径，与袁吉六等地方教育家代表的「教育传承」路径，共同构成乾嘉学术诚信精神向现代转化的双轨脉络。
2. **国标驱动 / GB/T 7714-2025-driven**：节点著录参照 GB/T 7714-2025；析出文献标识符的处理参照新国标灵活化规定，具体条款表述以标准原文为准。
3. **AI 规则底座 / Computable rule-base for AI**：以文献网络锚定学术诚信规则，减少 AI 幻觉，使乾嘉"无征不信"传统转化为可计算的 AI 训练约束。
4. **可复现分析管线 / Reproducible analysis pipeline**：从 `data/` 源数据到 17 份分析 CSV、交互式 HTML 报告，全部由 `run_analysis.py` 一键复现。/ From source data in `data/` to 17 result CSVs and interactive HTML reports, all reproducible via `run_analysis.py`.

---

## 数据规模 / Data Scale

| 指标 / Metric | 数值 / Value |
| --- | --- |
| 节点数 / Nodes | 40（NODE-001 ~ NODE-040） |
| 边数 / Edges | 41（E-001 ~ E-041） |
| 节点层级 / Node Levels | 一级（完整著作）· 二级（单篇析出）· 三级（残卷） |
| 关系大类 / Relation Categories | 版本源流 · 注疏阐释 · 学术传承 · 方法支撑 · 引文参考 |
| 分析产物 / Analysis outputs | 17 份 CSV + 6 张分析图 + 交互式网络图 + 双 HTML 报告 |

---

## 文件结构 / File Structure

> **目录分层状态（2026-12-25）**：`data/` 源数据、`results/tables/` 分析 CSV、两份交互 HTML 快照、论文 PDF 与历史草稿 xlsx 已完成分层归档；代码、配置与说明文件置于仓库根目录，本技术版与配图归入 `docs/`。下方结构树为当前落点。

```
.
├── data/                                        # 源数据：管线读取的主数据
│   ├── 乾嘉学派学术传承网络节点表1.csv           # 节点表（40 行）
│   ├── 乾嘉学派学术传承网络边表1.csv             # 边表（41 行）
│   ├── gephi_nodes.csv                          # Gephi 节点导入（40 行）
│   └── gephi_edges.csv                          # Gephi 边导入（41 行）
├── results/                                     # 预生成分析快照（不运行代码即可取用）
│   ├── tables/                                  # 17 份分析结果 CSV（00_~16_）【已分层】
│   ├── network_interactive.html                 # 交互式网络图（pyvis，快照）
│   └── report_standalone.html                   # 自包含分析报告（~2 MB，快照）
├── paper/
│   └── 乾嘉学派...学术诚信标准的影响.pdf          # 论文 / 文献综述
├── legacy/                                      # 历史草稿归档（管线不读取，仅存档对照）
│   ├── README.md
│   └── 乾嘉学派学术传承网络（GB_T_7714-2025）.xlsx
├── docs/                                        # 文档与配图
│   ├── README-技术版.md                          # 本文件（字段口径、逐表说明、核验分级）
│   └── figures/                                 # fig_network.png（网络总览）、fig_chain-example.png（溯源链示例）、fig_era_flow.png（时代流向）
├── qianjia_sna/                                # 分析包 / Analysis package
│   ├── __init__.py
│   ├── config.py                               # 全局配置（路径、关系编码、时代分组）
│   ├── data_loader.py                          # CSV 读取、数据质检与图构建
│   ├── topology.py                             # 整体拓扑指标
│   ├── centrality.py                           # 节点中心性 + Gephi 交叉校验
│   ├── communities.py                          # Louvain 社区、k-核分解
│   ├── lineage.py                              # 师承谱系与最长溯源链
│   ├── multilayer.py                           # 五类关系层对比与跨层参与
│   ├── temporal.py                             # 成书时代流向矩阵
│   ├── robustness.py                           # 蓄意攻击/随机失效鲁棒性
│   ├── visualization.py                         # matplotlib 静态图 + pyvis 交互图
│   └── report.py                               # 中文 HTML 报告组装
├── run_analysis.py                             # SNA 分析入口（python run_analysis.py）
├── requirements.txt                            # Python 依赖
├── README.md                                   # 通俗版（多数人先读这份）
├── CITATION.cff / LICENSE (MIT) / LICENSE-CC-BY-4.0
└── .gitignore / .gitattributes
```

> **快照口径说明**：`results/` 下的 CSV 与 HTML 为预生成快照，便于不运行代码直接取用；`output/` 是运行 `run_analysis.py` 生成的完整产物目录（已在 `.gitignore` 中忽略，不入库），复跑后产物写入 `output/tables/`、`output/figures/`、`output/interactive/`。快照与复跑产物的口径一致；个别派生指标（秩相关系数、社区标签排序）可能因依赖版本不同出现极小数值抖动，详见 `03_Gephi一致性校验.csv`、`05_社区画像.csv`。

> **编码口径**：入库 CSV 均为无 BOM 的 UTF-8（Linux 侧核对）。在 Windows 下复跑，部分表格可能带 UTF-8 BOM，Excel 打开正常，但逐字节比会显示首列差异；这是编码标记，不是数据变化。个别浮点尾数（如 0.17241379310344827 与 …483）属浮点打印精度差异，不影响结论。

---

## 节点表字段 / Node Table Fields

| 字段 / Field | 说明 / Description | GB/T 7714-2025 |
| --- | --- | --- |
| ID | 节点唯一编号（NODE-XXX） | — |
| label | 文献题名 | 7.2 题名 |
| 责任者 / Creator | 文献责任者 | 7.1 责任者 |
| 责任方式 / Responsibility | 撰/注/编/主编等 | 7.1 责任者 |
| 版本 / Edition | 版本说明 | 7.4 版本 |
| 出版者 / Publisher | 出版机构 | 7.5.3 出版者 |
| 出版年 / Year | 公元纪年 | 7.5.4 出版日期 |
| 永久标识符 / Persistent ID | ISBN | 7.9 永久标识符 |
| 节点层级 / Node Level | 一级/二级/三级 | — |

---

## 边表字段 / Edge Table Fields

| 字段 / Field | 说明 / Description |
| --- | --- |
| 边ID / Edge ID | E-XXX |
| Source / Target | 源/目标节点编号 |
| Type | Directed（有向） |
| Weight | 双因子权重 |
| 关系大类 / Category | 五大类之一 |
| 关系细分 / Subtype | 师承授受/同派同源/方法继承/学术同源/直接引用/暗用化用/注疏解经/密码本支撑等 |
| 析出层级 / Analytic Level | 一级（版本层）/二级（阐释传承层）/三级（引用层） |
| 证据位置 / Evidence Location | 卷次/序/全书 |
| 证据类型 / Evidence Type | 文本内证/学术史定论/目录著录/后人推断 |

---

## 权重计算方法 / Weight Calculation

**公式**: 权重 = 关系类型基准值 + 证据类型修正值，限定在该关系类型上下限内。

| 关系大类 / Category | 权重区间 | 典型关系 |
| --- | --- | --- |
| 版本源流 / Version Lineage | 0.85 ~ 0.95 | 底本源流、增订衍生 |
| 注疏阐释 / Commentary & Exegesis | 0.85 ~ 0.92 | 注疏解经 |
| 学术传承 / Scholarly Transmission | 0.65 ~ 0.88 | 师承授受、同派同源、方法继承、学术同源 |
| 方法支撑 / Methodological Support | 0.75 ~ 0.88 | 密码本支撑 |
| 引文参考 / Citation Reference | 0.30 ~ 0.72 | 直接引用、暗用化用 |

---

## 网络统计 / Network Statistics

由 Gephi 与 Python（NetworkX）双重计算，两种口径并列如下 / Computed by both Gephi and Python (NetworkX):

**Gephi 口径**（含 11 个孤立节点的全图，手工配色 5 组 / full graph incl. 11 isolates, 5 hand-colored groups）:

- 平均度（单侧）/ Average Degree: **1.025**
- 网络直径 / Network Diameter: **5**
- 模块化系数 / Modularity: **0.521**
- 平均路径长度 / Average Path Length: **2.05**
- 手工配色分组 / Hand-colored groups: 乾嘉核心派（绿）· 训诂辞书派（紫）· 古音学派（蓝）· 十三经原典（灰）· 近现代派（橙）

**Python（NetworkX）口径**（详见 `results/tables/01_整体拓扑指标.csv`、`results/tables/05_社区画像.csv`）:

- 平均总度（入+出）/ Average Total Degree: **2.05**（Gephi 的 1.025 为单侧均值）
- 主分量直径（无向）/ Diameter of Largest Component: **6**
- 平均路径长度（主分量）/ Avg Path Length: **2.8**（最大弱连通分量 26 节点）
- Louvain 模块度 Q: **0.521**，活跃子图聚为 **4 个学群**，与节点表内置 Gephi modularity_class 划分的 NMI = **1.0**（交叉验证）
- 度 / 介数 / 聚类系数与 Gephi 结果 Spearman 秩相关 **ρ = 1.0**（`results/tables/03_Gephi一致性校验.csv`）

> **口径说明 / Note**：Gephi 的连通性指标在含孤立节点的全图上计算，Python 主分量口径仅计入 26 节点的最大弱连通分量，故直径与平均路径数值不同；两套引擎共有的指标（度、介数、聚类、模块度）完全一致。Gephi 的 modularity_class 在 29 个活跃节点上恰为 4 类，其余 11 个孤立节点各自成类，与 Louvain 结果一一对应。

---

## 快速开始 / Quick Start

### 环境要求 / Requirements

- Python 3.10+

### 一键复现 / Reproduce

```bash
# 1. 克隆仓库
# Clone the repository
git clone https://github.com/jiulingzi3257/Qianjia-School-Academic-Transmission-Literature-Network.git
cd Qianjia-School-Academic-Transmission-Literature-Network

# 2. 安装依赖
# Install dependencies
pip install -r requirements.txt

# 3. 运行完整分析管线
# Run the full analysis pipeline
python run_analysis.py
```

运行后会在 **`output/` 目录**生成完整产物 / Full outputs are written to `output/`:

- `output/tables/`：00_数据质量核查.csv ~ 16_原典被承继谱.csv 共 17 份分析 CSV
- `output/figures/`：6 张 matplotlib 分析图（网络总览、中心性、社区、鲁棒性、时代流向、关系层）
- `output/interactive/network_interactive.html`：交互式网络图
- `output/report.html` 与 `output/report_standalone.html`：多文件版与单文件自包含版报告

仓库 `results/` 下的 CSV、`network_interactive.html`、`report_standalone.html` 为**预生成快照**（已含全部内嵌图片），不运行代码也可直接取用。

---

## 分析代码模块 / Analysis Modules

| 模块 / Module | 职责 / Responsibility |
| --- | --- |
| `qianjia_sna/data_loader.py` | 从 CSV 读取节点表与边表，数据质检，构建 NetworkX DiGraph |
| `qianjia_sna/topology.py` | 整体拓扑：节点数、边数、密度、直径、平均路径、度分布 |
| `qianjia_sna/centrality.py` | 度/接近/中介/特征向量中心性排行，与 Gephi 指标 Spearman 交叉校验 |
| `qianjia_sna/communities.py` | Louvain 社区检测、k-核分解、核心-边缘识别 |
| `qianjia_sna/lineage.py` | 师承授受明线、最长溯源链、溯源深度排行 |
| `qianjia_sna/multilayer.py` | 五类关系层对比、跨层参与度、析出层级交叉表 |
| `qianjia_sna/temporal.py` | 成书时代流向矩阵、时代援引画像、原典被承继谱 |
| `qianjia_sna/robustness.py` | 蓄意攻击/随机故障下的鲁棒性衰减曲线与半衰阈值 |
| `qianjia_sna/visualization.py` | pyvis 交互式网络图、matplotlib 静态图 |
| `qianjia_sna/report.py` | 汇总生成自包含中文 HTML 报告 |

---

## 使用方法 / Usage

### Gephi 可视化 / Gephi Visualization

1. 安装 Gephi（https://gephi.org）
2. 导入 `data/gephi_nodes.csv`（节点表）和 `data/gephi_edges.csv`（边表）
3. 运行 Statistics（平均度、模块化、路径长度）
4. 节点着色按 Modularity Class，大小按 Degree
5. 布局：ForceAtlas2（先勾选 "Prevent Overlap"，再调 "Approximate Repulsion"）

### 数据复用 / Data Reuse

- 节点表与边表可直接用于 NetworkX、igraph、Cytoscape 等工具
- 节点著录信息可作为古籍引用的 GB/T 7714-2025 规范模板
- 权重计算方法可迁移至其他学术传承网络构建

---

## 著录与核验口径 / Cataloging & Verification Notes

### 永久标识符缺失口径

- 40 个节点中 22 个未著录永久标识符（ISBN/DOI）。其中多数为先秦两汉原典与魏晋至宋字书韵书，古籍原典本身无现代 ISBN，属正常著录情形，不视为缺失错误。
- 4 个节点责任者著录为"佚名"；早期成书时代、作者不可考的文献，责任者著录惯例以标准原文与通行古籍整理体例为准。

### 论文文末参考文献核验状态

`paper/` 论文文末文献表共 79 条，已按题名/作者/出处/年期/页码逐条外部核验（维普/露禾、知网提要、公开学术检索多渠道交叉），分级口径如下：

| 核验分级 | 条数 | 处置原则 |
| --- | --- | --- |
| corroborated（一致） | 53 | 题名、作者、出处、年期、页码与数据库记录一致 |
| conflict（冲突） | 14 | PDF 著录与数据库记录不符（作者名/期刊名/题名/期号等）；保留 PDF 原值，待人工对照原刊确认，**不擅自订正、不猜补页码** |
| partial（部分核实） | 3 | 题名/作者/期刊命中，年份或起止页码未能从公开条目独立核实 |
| unresolved（未核到） | 9 | 多渠道未检索到对应记录，待知网或馆内目录复核；查不到的条目如实标注 |

冲突条目多为形近字、期刊版本名或合著者排序差异；正式投稿前需逐条对照原刊页码复核。

### AI 辅助创作与披露

- 本数据集与配套论文在整理、标注与文稿撰写过程中使用了 AI 辅助工具；论文页眉已标注 AI 生成属性，仓库侧在此一并披露：AI 仅承担整理与辅助撰写，著录事实、关系判定与最终结论由作者负责。
- 文内引用与参考文献著录应在投稿前按 GB/T 7714-2025 终校一遍；标注"待核"的条目不得直接作为定稿引用。

### 运行依赖（实际使用）

- 数据处理：pandas、numpy
- 网络建模：networkx
- 可视化：matplotlib、pyvis
- 统计计算：scipy

> 早期文档中罗列的 MarkItDown、seaborn、DGL、PyTorch Geometric、requests、openai-python、openpyxl 等包未在当前代码与 `requirements.txt` 中使用，已从依赖口径中移除；如需扩展深度学习图模型分析，可另行引入。

---

## 引用 / Citation

**中文**：

> 林俊森. 乾嘉学派学术传承文献网络数据集[DS/OL]. 2026. https://doi.org/10.5281/zenodo.XXXXXXX

**English**：

> Lin, J. (2026). *Qianjia School Academic Transmission Literature Network* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

> **注**：DOI 为预留位（zenodo.XXXXXXX），正式发布归档后请替换为实际 DOI；详见 `CITATION.cff`。

### 待补参考文献（README 早期条目）

以下两条早期列入 README 的期刊文献，**起止页码与正式出处待补**；现附链接为对应代码仓库地址，并非文献出处，请勿作为文献引用：

> [1] 舒蕾, 郭懿鸾, 王慧萍, 张学涛, 胡韧奋. 古汉语词义标注语料库的构建及应用研究[J]. 中文信息学报, 2022, 36(05).（待补页码与正式出处）

> [2] 莫凯洁, 丘子靓, 胡韧奋, 王予沛. 古汉语典故资源库的构建及应用研究[J]. 中文信息学报, 2024, 38(11).（待补页码与正式出处）

---

## 许可证 / License

本仓库采用**分层许可**：代码与内容/数据分别授权，归属如下。

| 仓库部分 / Repository Part | 许可证 / License | 说明 / Notes |
| --- | --- | --- |
| 代码：`qianjia_sna/`、`run_analysis.py`、`requirements.txt` | [MIT](../LICENSE) | 软件作品；宽松可商用、修改与分发，保留版权与许可声明 |
| 数据：`data/`、`results/tables/` | [CC-BY-4.0](../LICENSE-CC-BY-4.0) | 文献著录数据集；转载、改编、商用须署名并注明出处 |
| 论文与文档：`paper/`、`README.md`、`results/` 两份 HTML 快照 | [CC-BY-4.0](../LICENSE-CC-BY-4.0) | 文字作品（AI 辅助综述）；署名归作者，AI 辅助披露见上节 |
| 第三方素材与商标 | 不归入上述许可 | 快照内嵌的第三方图片、字体、他人标识等，权利归原权利人 |

- 代码许可全文见 `LICENSE`；数据与内容许可全文见 `LICENSE-CC-BY-4.0`。
- 数据集引用口径见 `CITATION.cff`；复用本数据集时请按其中著录方式署名。
- 快照中若包含第三方受版权保护的素材，其使用仍须遵守原权利人授权条款；上述开放许可不延伸至第三方素材。

---

## 联系方式 / Contact

- 作者 / Author: 林俊森 / Lin Junsen
- 问题与建议 / Issues: https://github.com/jiulingzi3257/Qianjia-School-Academic-Transmission-Literature-Network/issues

---

*最后更新 / Last updated: 2026-12-17*
