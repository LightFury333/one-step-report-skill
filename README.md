# One-Step Report Skill（临床文献组会汇报技能）

**One-Step Report v0.1** · 中文临床文献组会汇报技能。输入临床研究论文及可用补充材料，一次生成**可编辑 PowerPoint（`.pptx`）**、**逐页填充稿（`.docx`）**与**演讲人汇报稿（`.docx`）**三件套；既支持参考自己最新的组会幻灯片，也可直接使用[随包通用模板](assets/clinical-journal-club.potx)。

> **本技能完全由 AI 打造（100% AI-built）。** AI 根据用户提供的组会范例与反馈，制作了技能流程、文档、通用 PowerPoint 模板及结构检查脚本，并完成发布前验收。用户确定了目标、版式要求并授权公开发布。实际汇报中的研究结论、数据与图表均以所提供论文为出处。项目采用 [MIT 许可证](LICENSE)开源。

---

## 核心特性

- **证据先行**：从临床问题出发，先逐项核对分析人群、分母、终点、时点、效应量、置信区间与原图出处，再落版成页，区分作者解释与汇报者评价。
- **三件套严格同步**：以定稿 PPT 的实际放映顺序为基准，同步输出可复制上屏的**逐页填充 Word** 与含设计思路、读图要点和过渡转场的**演讲人 Word**。
- **支持整套生成与精准局部修订**：既能从零完成整场组会汇报，也能针对已有三件套精准修改指定页并同步联动两份 Word。
- **内置模板与结构自检**：附带[通用临床组会模板](assets/clinical-journal-club.potx)及[结构检查脚本](scripts/check_report.py)，并要求在放映视图与打印布局下完成最终视觉核对。

---

## 版本与目录

| 版本 | 说明 | 主要内容 |
| :--- | :--- | :--- |
| **v0.1（当前）** | 首个公开发布版本（[v0.1 Release](https://github.com/LightFury333/one-step-report-skill/releases/tag/v0.1)） | 临床组会全流程规范、通用 `.potx` 模板、文字/版式/交付细则及 Python 结构检查脚本 |

```text
one-step-report-skill/
├── SKILL.md                           # 技能主规范（证据核对、页序规划、三件套交付与验收）
├── README.md                          # 中文使用说明
├── LICENSE                            # MIT 开源许可证
├── agents/
│   └── openai.yaml                    # 技能界面元信息
├── assets/
│   └── clinical-journal-club.potx     # 通用临床文献组会 PowerPoint 模板
├── references/
│   ├── editorial.md                   # 临床证据提取与文字表达规范
│   ├── layout.md                      # 幻灯片版式、用色、字体与文字密度规范
│   └── handoff.md                     # 配套 Word 文稿与验收规范
└── scripts/
    └── check_report.py                # 三件套结构一致性检查脚本
```

---

## 安装与调用

### 安装方式

从 [v0.1 Release](https://github.com/LightFury333/one-step-report-skill/releases/tag/v0.1) 下载 `one-step-report-v0.1.zip`（或直接 `git clone` 本仓库），将解压后的整个 `one-step-report` 文件夹放入你所用 AI 助手的技能目录，确保 `one-step-report/SKILL.md` 与 `one-step-report/assets/` 同级存在：

| 客户端 | 推荐技能目录 |
| :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/one-step-report/` |
| **Codex** | `~/.codex/skills/one-step-report/`（Windows：`%USERPROFILE%\.codex\skills\one-step-report\`） |
| **Claude Code** | `~/.claude/skills/one-step-report/` |

### 调用示例

在支持读取论文与生成 Office 文件的新会话中调用：

```text
用 $one-step-report 解读附上的主文与补充材料，为临床组会制作 20 分钟的中文 PPT、逐页填充稿及演讲稿，另存到独立子文件夹。
```

已有三件套时，也可直接指定局部修订范围：

```text
用 $one-step-report 把第 8 页的原图放大，补充读图说明，并同步两份 Word 的第 8 页段。
```

完整制作规则与验收方式见 [SKILL.md](SKILL.md)。运行时页数随论文内容与汇报时长自动调整，通用模板可在 PowerPoint 中新建为普通 `.pptx` 继续编辑。

---

## 来源与许可

项目技能文档、模板与检查脚本采用 [MIT 许可证](LICENSE)。使用本技能生成具体文献汇报时，所引用论文的原始数据、图表与文字版权归原出版方与作者所有。
