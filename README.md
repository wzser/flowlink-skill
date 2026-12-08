# 42流云 flowlink 官方 Skill

让你的 AI 客户端（Claude Code / Cursor / Codex / WorkBuddy）在连接 [42流云 flowlink](https://flowlink.42kuajing.com) MCP 网关后，开箱即懂 **9 大跨境数据源分工**、**三大核心分析视角（竞品视角 / 评论诊断 / 趋势分析）的 6 套跨源交叉 SOP**，以及**省积分与反幻觉读数纪律**。

> 本 Skill 为推荐选装（不含任何个人一码通或密钥）；即使不装 Skill，裸连 42流云 MCP 也可直接开箱使用。

## 快速安装

- **Claude Code**：
  ```bash
  mkdir -p ~/.claude/skills/flowlink-data && curl -fsSL https://flowlink.42kuajing.com/api/v1/public/skill -o ~/.claude/skills/flowlink-data/SKILL.md
  ```
- **Cursor**：
  ```bash
  mkdir -p ~/.cursor/skills/flowlink-data && curl -fsSL https://flowlink.42kuajing.com/api/v1/public/skill -o ~/.cursor/skills/flowlink-data/SKILL.md
  ```
- **Codex**：
  ```bash
  mkdir -p ~/.agents/skills/flowlink-data && curl -fsSL https://flowlink.42kuajing.com/api/v1/public/skill -o ~/.agents/skills/flowlink-data/SKILL.md
  ```
- **WorkBuddy**：
  ```bash
  mkdir -p ~/Downloads/flowlink-data && curl -fsSL https://flowlink.42kuajing.com/api/v1/public/skill -o ~/Downloads/flowlink-data/SKILL.md
  ```
  下载后在 WorkBuddy 桌面端「Skills 市场 → 本地技能上传」选择 `flowlink-data` 文件夹导入（升级时先删除旧版 `flowlink-data` 再重新上传）。

## 了解更多

- 官网与公开价格目录：https://flowlink.42kuajing.com
- 在线最新版 `SKILL.md`：https://flowlink.42kuajing.com/api/v1/public/skill
