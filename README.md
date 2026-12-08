# 42流云 flowlink 官方 Skill v2

连接 42流云 MCP 后，官方 Skill 帮你按预算使用 9 家跨境数据源，把调研结果整理成可用于决策的商业报告。[42流云官网与公开工具目录](https://flowlink.42kuajing.com)

需求宽泛时，Skill 会一次确认**报告视角、站点与研究对象、详略与预算**。视角和研究对象明确时可直接开始，达到高耗或额度不足条件时先确认。

| 模板 | 报告 |
| --- | --- |
| A | 多平台对比 |
| B | 站外趋势 |
| C | 竞品广告与掉量诊断 |
| D | 评论、舆情与微创新 |
| E | 综合立项与 Go / No-Go |

## 单文件安装

按客户端复制命令。`SKILL.md` 内置五份报告的章节、表头和算账口径，单文件即可生成整份报告。重复执行命令会更新同一路径的 Skill 文件。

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
  下载后在 WorkBuddy 桌面端的「Skills 市场 → 本地技能上传」选择 `flowlink-data` 文件夹。升级时先删除旧版，再上传新版文件夹。

## 完整文件夹安装

下载本仓库后，把 `skills/flowlink-data/` 整个文件夹放到对应客户端的 Skill 目录，或在 WorkBuddy 上传这个文件夹。使用仓库根目录安装的客户端也可直接读取根目录的 `SKILL.md` 和 `references/templates/`。两处都带有五份完整样板，Skill 只读取当次选中的模板。

使用数据工具前，请在客户端完成 42流云 MCP 连接。安装或升级 Skill 后继续使用客户端已有连接。[在线最新版 SKILL.md](https://flowlink.42kuajing.com/api/v1/public/skill)

## English

Flowlink Skill v2 turns cross-border ecommerce research into decision-ready reports. For broad requests, it asks about the report angle, marketplace and research target, and desired depth and budget. It offers five full-report templates covering **A** multi-marketplace comparison, **B** off-platform trends, **C** competitor ads and traffic drops, **D** reviews, sentiment and product improvements, and **E** launch viability and go/no-go.

Install the standalone `SKILL.md` using one of the commands above, or install the entire `skills/flowlink-data/` folder to add the detailed templates. WorkBuddy users can import that folder from the Skills marketplace. For a repository-root install, keep `SKILL.md` beside `references/templates/`. Connect your client to Flowlink MCP before running research.
