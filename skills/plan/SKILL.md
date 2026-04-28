---
name: plan
description: "仅规划阶段：触发 project-planner + doc-evaluator，完成需求文档、技术文档、开发计划的三阶段规划。"
args:
  - name: requirement
    description: "项目需求描述（中文或英文均可）"
    required: true
---

# /plan — 项目规划

## 触发条件

用户输入 `/plan <需求描述>` 时触发。

## 执行流程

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

注意：仅完成规划阶段，不启动代码实现。
规划完成后在文档中添加提示：用户准备好开始实现时，可使用 /implement 命令启动编码。
```

2. **等待 project-planner 完成**（它会内部循环调用 doc-evaluator 和用户交互）
3. 完成后向用户汇报：

```
## 规划完成

### 产出文档
- 需求文档：[路径]
- 技术文档：[路径]
- 开发计划：[路径]

### 下一步
准备好开始实现时，运行：/implement
```

## 重要规则

1. **只做规划** — 不启动 code-generator，规划完成后停止
2. **不替代代理** — 所有规划工作交给 project-planner
3. **保留入口** — 规划完成后提示用户可以用 `/implement` 或 `/dev` 启动编码
