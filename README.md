# Creator Evolution Skill

> **English Summary**
>
> A lightweight, tool-agnostic AI agent skill that turns a creator's workflow into a self-improving loop without modifying agent code or system prompts. It combines four simple rules—feedback-driven learning, retention-curve postmortems, versioned method cards with two-cycle rollback, and evolving checklists—stored as plain Markdown on your own machine.

一套通用的、面向自媒体创作者的 AI Agent 公开方法。把本仓交给你的 AI Agent，它就能按四条只改方法卡和积木库、不改 Agent 代码的进化规矩，把吐槽、复盘与经验沉淀成可回退的纯文本资产。

## 四条进化规矩

1. **吐槽驱动定向学习**：每次你不满意，当场记缺口，先查积木库；库里没有再由副手合规拆解同类高表现案例，沉淀成带出处与反例的抽象积木供下期复用。
2. **留存曲线当裁判**：发布后在 6、12、24、48、72 小时记录你提供的表现数据，对比基线找出多掉人的位置并倒查前几秒原话与画面，开出下期整改单。
3. **改坏了自动撤回**：每个固定环节配带版本号的方法卡、反馈本与考核线（默认等于上一版水平）；连续两期 72 小时没打过上一版就自动退回，连续两期打过才转正。
4. **检查规矩自己也进化**：检查清单本身也是方法卡，当你指出「越查越假」时升级检查形态，同样走版本号与两期 72 小时结账。

**两条建议护栏**：① 不改 Agent 自身代码和系统提示词，只改方法卡与积木库；② 每次方法卡换版，给用户看一行改动摘要。

## 适合谁

- 自己主导方向与拍板、希望用纯文本沉淀复盘和迭代经验的创作者或小团队。
- 使用 **Claude Code**、**Codex**、**Antigravity** 或 **Cursor** 的用户。
- **前提**：以短视频为主；发布平台支持导出逐秒或分段留存数据（具体指标按账号情况在方法卡里定）；文档与模板均为中文。

## 一句话让你的 Agent 自己装上

把下面这句话发给你的 AI Agent：

> 请克隆 `https://github.com/Gdragonleo/creator-evolution-skill`，读完 `INSTALL.md` 和 `SKILL.md` 后先向我确认三个问题，再帮我装好 `creator-evolution` skill、建好数据目录并完成自检。

## 目录说明

```text
.
├── README.md                 # 总览与快速入口
├── SKILL.md                  # 通用 Skill 定义（四条规矩与护栏）
├── INSTALL.md                # 面向 AI Agent 的安装引导
├── LICENSE                   # MIT 许可
├── templates/
│   ├── method-card.md        # 方法卡模板（含考核线与反馈区）
│   ├── feedback-log.md       # 反馈本模板
│   ├── gap-and-block.md      # 缺口记录与积木条目模板
│   └── retro-order.md        # 五窗口读数、掉点与整改单模板
└── examples/
    └── walkthrough.md        # 全虚构的一轮完整演练
```

## 边界与许可

- 本仓不带任何平台登录、数据抓取、批量下载或自动发布能力；数据由用户自行导出或用自备合规工具提供；最终发布由创作者本人拍板。
- 许可：[MIT License](LICENSE)。
