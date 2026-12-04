# 游戏发行时间线调研 Skill

以官方消息为主，核实并整理游戏从首曝到发售的主要营销节点。适用于 Codex 等支持 SKILL.md 的智能体。

## 核心标准

- 全部时间统一为北京时间（Asia/Shanghai，UTC+8），区分视频、公告、实际活动和平台解锁时间。
- 优先研发、发行、平台及展会官方来源，保留直接链接与证据说明。
- 收录首曝、心愿单、定档、预购、Demo、上线，以及主要视频、实际试玩和媒体评测。
- 展会试玩仅收录研发或发行方自行组织、运营的活动或自有展台。
- 严格区分已执行、已宣布、未来计划和待核实，不把预告当成活动已举办。
- 按营销阶段合并稀疏年份，顶部关键节点标红；图、Markdown和数据文件同步。

## 安装

将本仓库内容放入 Codex 的技能目录：`~/.codex/skills/game-release-timeline/`。

也可先克隆，再将该目录复制到技能目录：

```bash
git clone https://github.com/luckecho5120-ops/game-release-timeline.git
```

## 使用

```text
使用 $game-release-timeline，按明末格式整理《游戏名》的发行营销时间线。
```

可指定地区、研究截止日、发售后范围和输出格式。默认输出 PDF、图片、Markdown 及 CSV／JSON；需要排版生成时使用运行环境中的 PDF 等工具。本仓库提供研究与交付指令，不包含时间线自动渲染程序。

## 文件

- [SKILL.md](SKILL.md)：研究流程、筛选口径、证据与时区标准。
- [references/delivery.md](references/delivery.md)：版式、数据结构与交付核查。
- [agents/openai.yaml](agents/openai.yaml)：Codex 展示名称及调用示例。

仅发布可复用的研究规范，不包含项目文档、具体游戏调研数据或个人凭证。
