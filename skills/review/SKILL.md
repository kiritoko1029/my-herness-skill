---
name: review
description: "仅审查阶段：触发 code-reviewer 对当前代码变更进行安全和质量审查。"
args:
  - name: scope
    description: "审查范围：all（全部变更文件）、recent（最近一次提交）、<文件路径>（指定文件）。默认 all。"
    required: false
---

# /review — 代码审查

## 触发条件

用户输入 `/review` 或 `/review <scope>` 时触发。

## 执行流程

### Step 1：确定审查范围

1. 如果 `scope` 为空或 `all`：
   - 运行 `git diff --name-only HEAD`（已暂存）和 `git diff --name-only`（未暂存）获取变更文件列表
   - 如果是干净的工作区，运行 `git diff --name-only HEAD~1` 获取最近一次提交的变更
2. 如果 `scope` 为 `recent`：
   - 运行 `git diff --name-only HEAD~1` 获取最近一次提交的变更
3. 如果 `scope` 是文件路径：
   - 直接使用指定文件

### Step 2：启动 code-reviewer

使用 Agent 工具启动 `code-reviewer` 代理，prompt 格式：

```
请对以下代码变更进行全面的安全和质量审查：

## 变更文件列表
[文件列表，每行一个]

## 审查要求
1. 安全审查（最高优先级）：注入漏洞、认证授权、数据暴露、输入验证、OWASP Top 10
2. Bug 检测：逻辑错误、空值处理、竞态条件、资源泄漏
3. 边界条件：输入边界、数值边界、集合边界
4. 代码质量：错误处理、命名、复杂度、重复代码

## 输出格式
按照 code-reviewer 代理的标准审查报告格式输出，包含：
- 整体判定：PASS / PASS WITH CONCERNS / FAIL
- 按严重度分类的问题列表（Critical/High/Medium/Low/Info）
- 每个问题的具体文件、行号和修复建议
- 如有 Critical/High 问题，提供反馈给 code-generator 的修复清单
```

### Step 3：处理审查结果

- **PASS**：告知用户代码质量合格
- **PASS WITH CONCERNS**：告知用户 Medium/Low 问题，询问是否需要修复
- **FAIL**：告知用户 Critical/High 问题，询问是否需要修复：
  - 如果用户同意修复，启动 `code-generator` 代理进行修复：

```
code-reviewer 发现以下 Critical/High 问题需要修复：

[粘贴 code-reviewer 的 Fix Required 部分]

请修复以上所有问题，修复完成后不需要重新提交审查。
```

## 重要规则

1. **必须读取实际代码** — 审查前确保 code-reviewer 能读取到变更文件
2. **不替代代理** — 审查工作交给 code-reviewer
3. **修复是可选的** — 向用户展示结果，由用户决定是否修复
4. **范围明确** — 只审查指定的变更文件，不做全项目扫描
