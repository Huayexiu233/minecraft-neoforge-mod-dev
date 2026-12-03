# Minecraft NeoForge Mod Development

一个面向 Codex 的 Minecraft NeoForge 模组与附属模组开发 skill。

它不会代替 NeoForge API 文档，而是约束开发过程中的关键决策：先确认需求、调研已有实现、检查许可证、优先使用公开扩展点、验证服务端权威状态，并把真实测试结果写进交接记录。

当前版本：`v0.1.0`（通用工作流初版）

## 适合处理

- 新建 NeoForge 模组或为已有模组开发附属模组；
- 实现物品、方块、实体、菜单、网络通信和持久化；
- 设计数据包、配置、Codec 和迁移逻辑；
- 判断是否需要 Mixin，并控制兼容性风险；
- 研究和接入原模组的公开 API；
- 处理构建、专用服务器、GameTest 和客户端验证问题；
- 整理模组开发交接文档。

## 设计目标

这个 skill 重点保证以下行为：

1. 开发前确认新模组、附属模组、目标版本、依赖方式和物理端要求。
2. 新项目或新子系统开发前，优先调研原模组和相似开源项目。
3. 只参考许可证允许使用的代码，区分设计参考与代码复制。
4. 优先使用原版和原模组的公开 API、事件及数据结构。
5. 服务端负责验证和修改权威状态，客户端只表达操作意图。
6. 避免在缺少真实测试的情况下宣称功能已经验证。
7. 将详细子系统资料按需加载，避免一次加载所有实现细节。

## 安装

Codex 会从 `$CODEX_HOME/skills` 或默认的 `~/.codex/skills` 目录发现 skill。

将整个 `minecraft-neoforge-mod-dev` 文件夹复制到该目录，确保最终结构如下：

```text
~/.codex/skills/
└── minecraft-neoforge-mod-dev/
    ├── SKILL.md
    ├── README.md
    ├── CHANGELOG.md
    └── references/
```

Windows PowerShell 示例：

```powershell
$source = "C:\path\to\minecraft-neoforge-mod-dev"
$skillsDir = Join-Path $env:USERPROFILE ".codex\skills"

New-Item -ItemType Directory -Force -Path $skillsDir | Out-Null
Copy-Item -LiteralPath $source -Destination $skillsDir -Recurse
```

安装或更新后，重新打开 Codex 会话，让 skill 重新加载。

## 使用示例

```text
使用 $minecraft-neoforge-mod-dev，为指定 Minecraft 和 NeoForge 版本规划一个附属模组。
```

```text
使用 $minecraft-neoforge-mod-dev，检查这个 NeoForge 项目的网络同步和存档路径。
```

```text
使用 $minecraft-neoforge-mod-dev，排查专用服务器启动崩溃，并记录实际运行过的验证。
```

没有明确指定目标版本、原模组或依赖方式时，skill 应先询问这些会改变架构的关键信息。

## 文件结构

```text
minecraft-neoforge-mod-dev/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── .gitignore
└── references/
    ├── addon-and-reuse.md
    ├── handoff-template.md
    ├── neoforge-subsystems.md
    └── testing-and-troubleshooting.md
```

- `SKILL.md`：入口、工作流、核心约束和参考文件路由。
- `references/addon-and-reuse.md`：调研、许可证、相似项目和附属模组兼容策略。
- `references/neoforge-subsystems.md`：菜单、网络、持久化、数据包、配置和 Mixin。
- `references/testing-and-troubleshooting.md`：分层验证、失败分类和构建排障。
- `references/handoff-template.md`：交付与继续开发所需的信息模板。

## 兼容性

本 skill 不绑定某个固定的 Minecraft 或 NeoForge 版本。所有 API 名称、签名、注册方式和 Gradle 配置都应以项目当前依赖源码及同版本文档为准。

NeoForge 跨版本变化较大时，不应直接沿用记忆中的 API。建议在项目中记录：

- Minecraft；
- NeoForge；
- ModDev Gradle；
- Java；
- 原模组及兼容版本；
- 实际测试过的客户端和专用服务器环境。

## 验证状态

`v0.1.0` 已完成静态结构检查：

- frontmatter 和 skill 名称格式有效；
- 入口与参考文件之间的链接有效；
- 已移除特定模组的未完成案例和本机路径；
- 当铺、经济及旧代理脚本相关关键词已清理。

尚未完成真实 NeoForge 项目的端到端 forward-testing，因此本版本适合作为通用工作流初版，不应描述为已经覆盖所有 NeoForge 版本。

## 许可证

本项目采用 [MIT License](LICENSE)。你可以复制、修改、合并、发布、再许可和销售本项目的副本，但需要保留原始版权声明和许可证文本。
