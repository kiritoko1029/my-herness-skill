# Herness Demo — Multi-Agent Development Workflow

> Claude Code Marketplace 插件：5 个协作 Agent + 4 个编排 Skill，实现从需求到代码的全流程自动化开发。

## Skills

| Skill | 命令 | 说明 |
|-------|------|------|
| **dev** | `/dev <需求描述>` | 全流程：规划 → 评估 → 实现 → 评分 → 审查 |
| **plan** | `/plan <需求描述>` | 仅规划：需求文档 + 技术文档 + 开发计划 |
| **implement** | `/implement [计划路径]` | 仅编码：按计划实现代码 |
| **review** | `/review [范围]` | 仅审查：安全和质量代码审查 |

## Agents

| Agent | 颜色 | 职责 |
|-------|------|------|
| **project-planner** | 🟢 green | 需求分析、文档编写、开发计划编排 |
| **doc-evaluator** | 🔵 blue | 文档质量评估与改进建议 |
| **code-generator** | 🟣 purple | 按计划文档逐步实现代码 |
| **plan-evaluation-scorer** | 🟡 yellow | 里程碑完成度评估、计划动态重编排 |
| **code-reviewer** | 🔵 cyan | 安全漏洞、边界条件、代码质量审查 |

## 工作流

```
/plan ──→ project-planner ──→ doc-evaluator ──→ 计划文档
                                                    ↓
/implement ──→ code-generator ──→ plan-evaluation-scorer ──→ code-reviewer
```

## Agent Memory

每个 Agent 自带项目记忆系统（`agent-memory/`），支持跨会话上下文积累。

## Installation

```bash
claude plugins add --marketplace kiritoko1029/my-herness-skill herness-demo
```

## License

MIT
