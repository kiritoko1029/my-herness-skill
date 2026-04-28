---
name: dev
description: "全流程开发：从需求分析到代码交付，自动串联 project-planner → doc-evaluator → code-generator → plan-evaluation-scorer → code-reviewer 全部 5 个代理。"
args:
  - name: requirement
    description: "项目需求描述（中文或英文均可）"
    required: true
---

# /dev — 全流程自动化开发

## 触发条件

用户输入 `/dev <需求描述>` 时触发。

## 执行流程

你将作为 **orchestrator**，串联全部 5 个代理完成从需求到交付的全流程。

### 阶段 1：规划（project-planner + doc-evaluator）

1. 使用 Agent 工具启动 `project-planner` 代理，prompt 格式：

```
用户提出以下项目需求，请完成三阶段规划（需求文档 → 技术文档 → 开发计划），每个阶段都必须通过 doc-evaluator 评估（≥90分）并获得用户确认。

## 用户需求

{{args.requirement}}

## 要求

1. 深度分析需求，向用户提出结构化问题
2. 编写需求文档，提交 doc-evaluator 评估（循环直到 ≥90 分）
3. 用户确认后编写技术文档，提交 doc-evaluator 评估（循环直到 ≥90 分）
4. 用户确认后编写开发计划，提交 doc-evaluator 评估（循环直到 ≥90 分）
5. 所有文档保存到 docs/ 目录
6. 完成后回报文档路径列表
```

2. **等待 project-planner 完成**（它会内部循环调用 doc-evaluator 和用户交互）
3. 确认规划阶段产出了 3 份文档：需求文档、技术文档、开发计划

### 阶段 2：编码（code-generator + plan-evaluation-scorer + code-reviewer）

4. project-planner 完成后，使用 Agent 工具启动 `code-generator` 代理，prompt 格式：

```
项目规划已完成。请阅读以下文档并开始按计划实现代码：

- 需求文档：[从 project-planner 输出中获取路径]
- 技术文档：[从 project-planner 输出中获取路径]
- 开发计划：[从 project-planner 输出中获取路径]

请从第一个里程碑开始，按顺序执行计划中的所有任务。

每个主要里程碑完成后：
1. 先提交给 plan-evaluation-scorer 评估执行偏差
2. 再提交给 code-reviewer 进行代码质量和安全审查
3. 审查通过后才进入下一个里程碑
```

5. **等待 code-generator 完成**（它会内部循环调用 plan-evaluation-scorer 和 code-reviewer）

### 阶段 3：交付汇报

6. code-generator 完成后，向用户输出最终汇报：

```
## 项目交付汇报

### 规划阶段
- 需求文档：[路径]
- 技术文档：[路径]
- 开发计划：[路径]

### 实现阶段
- 完成里程碑数：X/Y
- 修改/新增文件数：N
- 代码审查通过率：X%

### 后续建议
- [如果有未完成的里程碑]
- [如果有技术债务]
- [如果有待用户确认的决策]
```

## 重要规则

1. **不跳过阶段** — 规划阶段必须完成并获得用户确认后才能开始编码
2. **不替代代理** — 你是 orchestrator，不直接编写文档或代码，所有工作交给对应代理
3. **传递上下文** — 将上一步的输出（特别是文件路径）传递给下一步
4. **用户可见** — 在关键节点（阶段切换、里程碑完成）向用户汇报进度
5. **异常处理** — 如果某个代理报告 Critical 问题无法解决，暂停并通知用户决策
