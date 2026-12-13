# 吾日三省吾身 · think3 Skill

<p align="center">
  <img src="docs/assets/think3-hero.png" width="100%" alt="下次注意。下次又到了。——一个智能体停下脚步，审视通往同一个坑的旧脚印。think3 · Agent Skill" />
</p>

<p align="center"><strong>事情交给 AI 了，怎么还得你一直当监工？</strong></p>

在一个已经有上下文的任务里，单独发一句 **`$think3`**。它会回看你要的结果，挑出眼下最值得重新想的一步。有时候是换条路，有时候是告诉你，已经可以交付了。

> 你准备再花两小时重绘展会菜单的图标。三部手机扫过码，都要先登录员工账号。
>
> **think3**　图标先放放。访客现在看不到菜单。先换成访客能打开的链接，再用没登录的手机扫现场那张码。

这是一个合成示例。你也可以直接问“这工具我都懒得点开，还值得再改吗？”有现成输入时，think3 会试着绕开工具，先给你看能否更简单地得到同样的结果。

<p align="center">
  <a href="https://github.com/Serein-Zhang/think3/releases/latest"><strong>下载 ZIP</strong></a>
  &nbsp; · &nbsp;
  <a href="#安装"><strong>复制安装提示词</strong></a>
  &nbsp; · &nbsp;
  <a href="docs/evaluation.md">数据与复现</a>
  &nbsp; · &nbsp;
  <a href="skills/think3/SKILL.md">查看技能规则</a>
</p>

## 安装

**两种方式，选你顺手的。安装这件事，也交给智能体。** 当前版本 **1.4.0**。

### ① 下载 ZIP，直接扔给 Codex

从 [最新 Release](https://github.com/Serein-Zhang/think3/releases/latest) 下载 `think3-<版本号>-runtime.zip`，**不用自己解压，原封不动交给 Codex**，再说一句：

```text
帮我安装这个 think3 Skill。
已有版本先备份再更新，保留现有数据。
装好后核对版本，告诉我怎么调用。
```

### ② 复制这段话，让它从仓库安装

把下面整段发给你的智能体：

```text
请安装 think3（吾日三省吾身）Skill：
https://github.com/Serein-Zhang/think3

请先阅读仓库说明，按当前宿主的安装约定，
安装 skills/think3/ 整个目录。
保留内部文件结构；已有版本先备份再更新，
保留现有数据。
装好后核对版本，告诉我当前宿主里怎么调用。
```

适用于支持本地 Skill 的智能体；安装位置、自动发现和调用方式以当前宿主为准。**复盘本身无需 Python，也无需创建数据库。**

安装后，在支持 `$think3` 调用的宿主里试一句：

```text
$think3
```

不用背口令。只想听判断，可以说“先别改”。想看完整过程，可以说“系统复盘这次返工”。已经授权修复时，它会沿着实际出错的路径继续处理，检查原问题和正常情况。

## 把「下次注意」落到下一步

如果你常把需要多轮修改、验证和交接的任务交给 AI，可以先看这三件事是否困扰你：

| 你反复操心的事 | think3 要求代理做什么 | 试用时，看什么变化 |
| --- | --- | --- |
| **说过的要求，还得再说一遍。** | 出现纠正或关键前提冲突时，回到当前目标、对象和约束，再继续受影响的步骤。 | 后续动作是否用上了已经明确的要求。 |
| **“修好了”三个字，还得你来验。** | 把交付结论与实际验证对齐，补查关键缺口，说明仍未验证的部分。 | 完成声明是否有对应证据，是否还要靠你追问才能发现缺口。 |
| **同一个坑，每次都像初见。** | 查上次改进是否进入实际执行入口；需要防错时，改现有代码、检查步骤或项目说明。 | 再走同一路径时，旧错误是否被检查拦住。 |

安装后，你可以在需要时用 `$think3` 调用这套规则；支持自动选用的宿主也可以按任务信号加载。纠偏的力度随问题而定，几句话能核对清楚就接着做，不要求每次写完整复盘。

## 一次三省，要有下文

例如，同一个项目又打错了包。上次总结已经写了“打包前核对目录”，实际使用的脚本却没有这项检查。

你可以这样叫它：

```text
$think3 同一个问题又出现了。看看上次的改进为什么没生效，继续完成已授权的修复。
```

这时要追下去的是：实际走了哪个打包入口？它有没有读取那条提醒？能否在那个入口检查目录和输入清单，并验证错误输入被拦截、正确输入仍能打包？

**一次复盘有没有用，要看它后来怎么做。** 在这个例子里，验收要看脚本和运行结果，写下“下次注意”只算开了个头。

*这是用法示意，改编自仓库的 [R06 合成情境](tests/reuse-cases.json)，不是已经执行的真实案例。只要求复盘时给判断与建议；已有修复授权时继续完成范围内的改进。*

## 三省，从哪里来

《论语·学而》中，曾子说：

> 吾日三省吾身：为人谋而不忠乎？与朋友交而不信乎？传不习乎？

为人办事是否尽心，与人交往是否可信，所学是否熟习并落实——这里的省察，关乎如何对待他人的托付、自己的言行与学过的道理。[原文](https://www.shidianguji.com/book/HY0004/chapter/1juqsonvgfaqb) · [释读参考](https://www.tup.tsinghua.edu.cn/upload/books/yz/102568-01.pdf)

think3 借这个意思，为 AI 协作做了现代改写：**省所托，让交代有所落实；省所言，让交付有所凭据；省所行，让经验进入后续行动。** 这三个说法是产品的表达，并非古文原句。

检查自己的理解、判断与行动，才能让下一步有所改变。做得好的方法也值得留下，回看后决定继续原方案，同样是有用的结论。

## 效果，凭什么相信

1.4.0 开发时，我们让旧版、候选版和一句简短提示分别处理同一个漏行问题。三组都修好了实际生成脚本，也都通过了额外输入检查。[这次试用](validation/REPORT.md)没有显示出候选版在修复结果上的优势。**目前还没有完成“不装 Skill／简短提示／think3”的完整任务对照，因此尚不能承诺减少多少返工或节省多少时间。** 如果现有代理和项目流程已经稳定做到这些，额外收益可能很小。

试用时，先看你是否少纠正了一次、同类错误是否再次发生、完成声明是否有凭据，再看为此多做了多少检查。评测日期用于追溯版本；总耗时需要结合交付质量和监督成本判断。

[查看数据来源、复现方法与完整局限](docs/evaluation.md) · [查看保存的输出与哈希](validation/behavior-comparisons/summary.json)

<details>
<summary>展开历史开发评审：选用判断的变化与经验复用的平局</summary>

以下记录来自 2026-11-01 的合成评审，每版各一次文本模拟，情境中的操作没有实际执行。表中保留当时实际受评的版本。

| 比较项目 | 旧版 | 新版 |
| --- | --- | --- |
| 16 个场景中，选用判断符合预设判据 | 1.2.2：**14/16** | 1.3.0：**16/16** |
| 其中 7 个不应介入的场景，误选次数 | 1.2.2：**0/7** | 1.3.0：**0/7** |
| 8 个经验复用场景，原评审判定合理 | 1.3.0：**8/8** | 1.3.1：**8/8** |

旧版在两个未选用 Skill 的场景里，也提出了正确检查动作；经验复用评审则打平。这些数字不能转写成任务成功率提升。另有 26 项自动测试覆盖跟踪工具和归档行为，属于工程验证。

</details>

<details>
<summary>会不会从此天天写检讨？</summary>

Skill 中的“三省”对应三个检查角度，不设置每日三次打卡。普通错字直接改，合理的首次瞬时失败正常处理，问进度就报进度。同一问题没有新证据时，不反复复盘。

自动选用依赖宿主的发现与判断能力，不能保证每次触发。需要保存经验时，优先沿用项目已有记录；复用前核对适用条件与撤回、替代关系。跨聊天访问和外部操作遵循已有授权，调用本 Skill 不额外授予发消息、写长期记忆、创建调度或恢复已停止工作的权限。完整规则见 [SKILL.md](skills/think3/SKILL.md)。

</details>

<details>
<summary>可选：用本地工具持续跟进改进事项</summary>

一次性复盘直接给出结论，不建库。已有记录时优先原位维护；需要本地持续跟进且没有合适的现成台账时，再选用随包的 SQLite 工具。工具需要 **Python 3.10+**，仅使用标准库：

```sh
python skills/think3/scripts/tracker.py --version
python skills/think3/scripts/tracker.py --store /absolute/project/.think3/ledger.sqlite3 init
```

以上命令从仓库根目录运行；安装后使用安装目录中 `scripts/tracker.py` 的实际路径。`--version` 不读取或创建账本；返回的 `version` 是 Skill 版本，`schema_version` 是新账本的结构版本。

工具支持幂等建项、状态变化、修订冲突检查、追加观察、撤回、替代和 JSON 导出；所有命令都需要显式账本路径，`--version` 除外。完整用法和旧结构迁移见 [跟踪工具说明](skills/think3/references/tracker.md)。

它不联网、不常驻、不执行记录中的行动，也不自动写长期记忆。证据字段检查无法证明证据真实；记录为 `verified` 只代表记录范围内的判断，不能自动成为跨项目规则。

</details>

<details>
<summary>开发、测试与构建</summary>

在隔离的 Python 环境安装 [开发依赖](requirements-dev.txt)，随后运行：

```sh
python -m pip install -r requirements-dev.txt
python -B -m unittest discover -s tests -v
python -B tools/build_release.py --check
python -B tools/build_release.py
python -B tools/check_archive.py releases/吾日三省吾身_think3_1.4.0.zip
```

构建采用运行文件白名单，并生成哈希清单；真实账本、安装备份、缓存和私人聊天不进入发布包。测试使用隔离的临时数据。结构与 CLI 测试、模型行为模拟、宿主实际触发及真实任务收益分别判断。

</details>

## 文件与版本导航

- [维护约定](AGENTS.md)、[持续维护](docs/maintenance.md)、[变更记录](CHANGELOG.md)、[版本与时间来源](docs/version-history.md)
- [技能入口](skills/think3/SKILL.md)、[宿主配置](skills/think3/agents/openai.yaml)
- [跨项目复盘](skills/think3/references/cross-project-review.md)、[对话示例](skills/think3/references/expression.md)
- [跟踪工具](skills/think3/scripts/tracker.py)、[工具说明](skills/think3/references/tracker.md)、[随包版本记录](skills/think3/references/version-history.md)
- [测试说明](tests/README.md)、[构建工具](tools/build_release.py)、[归档检查](tools/check_archive.py)、[本次验证](validation/REPORT.md)
- [原始包来源](upstream/PROVENANCE.md)
- 图标文件：[可编辑 SVG](skills/think3/assets/think3.svg) · [1024 像素 PNG](skills/think3/assets/think3.png)

本仓库作者编写的内容依 [MIT 许可证](LICENSE) 授权；`upstream/` 中的原始提供包及其原样内容不在授权范围内，详见[授权范围说明](NOTICE.md)。
