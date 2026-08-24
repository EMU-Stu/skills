# EMU Agent Skills

应急管理大学（EMU）校园相关的 Agent Skills 集合，遵循 [Agent Skills 开放标准](https://agentskills.io/)。

## 已收录 Skills

| Skill | 描述 | 维护者 |
|-------|------|--------|
| [uem-guide](skills/uem-guide/) | 应大校情百科与新生指南：学校概况、来校路线、报到军训、选课、学分绩点、宿舍食堂、学院专业介绍、社团入党、心理健康等 | @learnerCodeZ |

## 什么是 Agent Skills？

Agent Skills 是一种开放标准，用于为 AI 助手（如 Claude Code、Codex CLI、Cursor、ZCode 等）提供结构化的知识和能力。一个 skill 通常包含：

- **SKILL.md**：定义 skill 的名称、描述、使用流程和规则
- **references/**：知识库文件，供 AI 在运行时读取

## 如何使用

将 skill 文件夹放到对应工具的 skills 目录即可：

| 工具 | 全局路径 | 项目路径 |
|------|----------|----------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex CLI | `~/.codex/skills/` | - |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| ZCode | `~/.agents/skills/` | `.agents/skills/` |
| Trae（国内版） | `%userprofile%\.trae-cn\skills\` | `.agents/skills/`（需开启设置） |

其他支持 Agent Skills 标准的工具（Gemini CLI、GitHub Copilot、VS Code、Amp 等 40+ 产品）同样可用，详见各工具文档。

## 如何贡献

欢迎贡献应急管理大学相关的 skill！请遵循以下流程：

1. Fork 本仓库
2. 在 `skills/` 目录下创建你的 skill 文件夹（参考 [uem-guide](skills/uem-guide/) 的结构）
3. 提交 Pull Request

贡献规范：
- 遵循 [OPMC 开源协作指南](https://github.com/EMU-Stu/OPMC)
- PR 必须经过项目负责人审核
- 知识库内容需注明来源和版权协议

## 许可证

各 skill 的许可证见其目录下的说明。未特别注明的，默认采用本仓库的 [LICENSE](LICENSE)。
