# INSTALL.md — AI Agent 自助安装指南

安装 `creator-evolution` 前先问三件事，再按工具放文件、建数据目录并自检。Agent 每次命令可能在新 shell 中运行，每个代码块开头请用绝对路径或 `$HOME` 重设变量（勿将 `~` 放进引号）。

## 1. 先问用户三件事
1. **数据目录**（`DATA_DIR`，默认 `$HOME/creator-evolution-data`，与本仓分离）。
2. **使用平台**（说明数据由用户导出或自备合规工具提供，本仓不抓取）。
3. **谁来看稿与拍板**（并说明两条建议护栏：不动代码/提示词、换版报一行，请用户决定是否启用）。

## 2. 按工具放入 Skill
先克隆仓库：`SKILL_SRC="$HOME/.creator-evolution-skill"; git clone "https://github.com/Gdragonleo/creator-evolution-skill" "$SKILL_SRC"`（已下载则设本地绝对路径）。
- **Claude Code**：个人级放 `$HOME/.claude/skills/creator-evolution`，项目级放 `.claude/skills/creator-evolution`。
- **Codex**：个人级放 `$HOME/.agents/skills/creator-evolution`，项目级放 `.agents/skills/creator-evolution`（可选在项目 `AGENTS.md` 追加入口说明）。
- **Antigravity**：项目级放 `.agents/skills/creator-evolution`；全局目录以官方文档当前写法为准（版本间有变化，不写死）；是否读取 `AGENTS.md` 未核实。
```bash
: "${SKILL_SRC:?请先设 SKILL_SRC 为本仓绝对路径}" "${TARGET:?请先设上方对应工具目录}"
mkdir -p "$TARGET"
cp -R "$SKILL_SRC/SKILL.md" "$SKILL_SRC/INSTALL.md" "$SKILL_SRC/LICENSE" "$SKILL_SRC/templates" "$SKILL_SRC/examples" "$TARGET/"
```
- **Cursor**：在项目根建 `.cursor/rules/creator-evolution.mdc`（写绝对路径，挪动仓库或数据目录后需重新生成）：
```bash
: "${SKILL_SRC:?请先设 SKILL_SRC 为本仓绝对路径}" "${DATA_DIR:?请先设 DATA_DIR 为数据目录绝对路径}"
mkdir -p .cursor/rules
cat <<EOF > .cursor/rules/creator-evolution.mdc
---
description: 自媒体内容自我进化工作流
alwaysApply: false
---
处理写稿吐槽、对标拆解、留存复盘或方法卡迭代时，先读 $SKILL_SRC/SKILL.md，个人数据只读写 $DATA_DIR。
EOF
```

## 3. 初始化数据目录（目标不存在才复制）
```bash
: "${SKILL_SRC:?请先设 SKILL_SRC 为本仓绝对路径}" "${DATA_DIR:?请先设 DATA_DIR 为数据目录绝对路径}"
mkdir -p "$DATA_DIR/methods/archive" "$DATA_DIR/reviews"
init_file() { [ -e "$2" ] || cp "$1" "$2"; }
init_file "$SKILL_SRC/templates/method-card.md" "$DATA_DIR/methods/hook-v1.0.md"
init_file "$SKILL_SRC/templates/method-card.md" "$DATA_DIR/methods/script-v1.0.md"
init_file "$SKILL_SRC/templates/method-card.md" "$DATA_DIR/methods/edit-v1.0.md"
init_file "$SKILL_SRC/templates/method-card.md" "$DATA_DIR/methods/checklist-v1.0.md"
init_file "$SKILL_SRC/templates/feedback-log.md" "$DATA_DIR/feedback-log.md"
init_file "$SKILL_SRC/templates/gap-and-block.md" "$DATA_DIR/gap-and-block.md"
init_file "$SKILL_SRC/templates/retro-order.md" "$DATA_DIR/reviews/TEMPLATE-retro-order.md"
```
复制后删去模板里的占位示例，与用户逐张填好 4 张方法卡的指标、考核线与最低样本量（按账号情况定，确认后启用），并在卡片头记下平台、拍板人与护栏选择。

## 4. 装完自检（3 项全过才算完成）
1. 数据目录 7 份初始化文件逐个 `test -f` 全部打印 `PASS`。
2. 装入目标目录的 `SKILL.md` 存在且 `grep -q '^name: creator-evolution$'` 打印 `PASS`（Cursor 另核 `.cursor/rules/creator-evolution.mdc` 存在）。
3. 已向用户说明两条建议护栏并记录选择，4 张方法卡的考核线已由用户确认。
```bash
: "${DATA_DIR:?请先设 DATA_DIR}" "${TARGET:?请先设装入目录（Cursor 填 SKILL_SRC）}"
for f in methods/hook-v1.0.md methods/script-v1.0.md methods/edit-v1.0.md methods/checklist-v1.0.md feedback-log.md gap-and-block.md reviews/TEMPLATE-retro-order.md; do
  test -f "$DATA_DIR/$f" && echo "PASS: $f" || echo "FAIL: $f"
done
test -f "$TARGET/SKILL.md" && grep -q '^name: creator-evolution$' "$TARGET/SKILL.md" && echo "PASS: SKILL.md" || echo "FAIL: SKILL.md"
```
> 发布后读数提醒：Agent 不会自己到点提醒，请用户在日历或所用工具里设 6/12/24/48/72 小时 5 个提醒（需用户同意）；每次收到数据先跑 `date` 算出距发布的实际小时数再记录。
