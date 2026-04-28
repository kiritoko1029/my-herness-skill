---
name: implement
description: "仅编码阶段：基于已有计划文档，触发 code-generator + plan-evaluation-scorer + code-reviewer，按计划实现代码。"
args:
  - name: plan_path
    description: "计划文档路径（可选，默认自动搜索 docs/ 目录）"
    required: false
---

# /implement — 代码实现

## 触发条件

用户输入 `/implement` 或 `/implement <计划文档路径>` 时触发。

## 执行流程

### Step 1：定位计划文档

1. 如果用户提供了 `plan_path` 参数，直接使用
2. 如果没有提供，自动搜索以下位置：
   - `docs/PLAN.md`、`docs/plan.md`、`docs/IMPLEMENTATION_PLAN.md`
   - `PLAN.md`、`plan.md`（项目根目录）
   - 使用 Glob 和 Read 工具查找
3. 同时查找需求文档和技术文档（通常在同一目录）
4. 如果找不到计划文档，提示用户先运行 `/plan` 命令

### Step 2：启动 code-generator

使用 Agent 工具启动 `code-generator` 代理，prompt 格式：

```
项目规划已完成。请阅读以下文档并开始按计划实现代码：

- 需求文档：[路径]
- 技术文档：[路径]
- 开发计划：[路径]

请从第一个未完成的里程碑开始，按顺序执行计划中的所有任务。

每个主要里程碑完成后：
1. 先提交给 plan-evaluation-scorer 评估执行偏差
2. 再提交给 code-reviewer 进行代码质量和安全审查
3. 审查通过后才进入下一个里程碑

完成后回报所有实现结果和文件清单。
```

### Step 3：汇报结果

code-generator 完成后，向用户输出：

```
## 实现完成

### 执行概况
- 完成里程碑数：X/Y
- 修改/新增文件：[文件列表]
- 代码审查结果：[PASS/PASS WITH CONCERNS]

### 后续
- 如需进一步审查，运行：/review
- 如需查看详细变更，运行：git diff
```

## 重要规则

1. **需要计划文档** — 没有计划文档时提示用户先运行 `/plan`
2. **不替代代理** — 所有编码工作交给 code-generator
3. **从断点继续** — 如果部分里程碑已完成，从第一个未完成的开始
4. **传递准确路径** — 确保将正确的文档路径传递给 code-generator
