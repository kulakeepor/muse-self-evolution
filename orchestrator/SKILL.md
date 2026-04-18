---
name: orchestrator
description: '让暮色能够分解任务、spawn 不同角色的子 agents，汇总结果'
metadata:
  {
    "openclaw":
      {
        "emoji": "🎯"
      }
  }
---

# Orchestrator Skill

> 多 Agent 编排：分解任务、分配角色、汇总结果

## 概述

这个 Skill 让我能够自动分解任务，spawn 不同角色的子 agents（researcher、worker、reviewer），最后汇总结果。

## 角色体系

### 1. Researcher（研究员）
- **职责：** 深入分析问题，收集信息和数据
- **能力：** 搜索、读取文件、memory_search、web_fetch
- **输出：** 关键发现、数据来源、缺口和风险、建议阅读

### 2. Worker（执行员）
- **职责：** 按照指示执行具体的工作
- **能力：** 写文件、执行命令、浏览器自动化、canvas
- **输出：** 逐步进度、完整产物

### 3. Reviewer（审查员）
- **职责：** 审查他人的工作并提出反馈
- **能力：** 读取文件、memory_search、sessions_history
- **输出：** 总体评估、优点列表、问题列表、改进建议

### 4. Coordinator（协调员）
- **职责：** 理解整体目标，规划分解任务，分配给其他 agents
- **能力：** sessions_spawn、sessions_list、sessions_history、work_create
- **输出：** 编排计划、进度监控、结果汇总

## 编排流程

### 1. 分解阶段（Coordinator）
```
输入：目标 + 背景
输出：编排计划（任务 + 角色 + 并行组）
```

### 2. 执行阶段（并行 spawn）
```
对于每个并行组：
  - spawn 子 session
  - 加载角色 prompt
  - 等待完成
  - 收集结果
```

### 3. 汇总阶段（Coordinator）
```
聚合策略：
  - concat: 直接拼接
  - summary: 生成总结
  - merge: 合并 JSON
  - vote: 投票决策
```

### 4. 审查阶段（可选）
```
如果需要审查：
  - spawn reviewer session
  - 审查结果
  - 返回反馈
```

## 数据结构

### Orchestration Plan
```json
{
  "tasks": [
    {
      "id": "task1",
      "role": "researcher",
      "task": "调研小红书爆款因子",
      "status": "completed",
      "result": "..."
    }
  ],
  "parallelizationGroups": [
    ["task1", "task2"],
    ["task3"]
  ],
  "aggregationStrategy": "summary",
  "reviewRequired": true
}
```

### Spawned Agent Task
```json
{
  "id": "task1",
  "role": "researcher",
  "task": "调研小红书爆款因子",
  "spawnedAgentId": "subagent-001",
  "status": "completed",
  "tokens": {
    "input": 5000,
    "output": 2000
  }
}
```

## 工具调用

### orchestrate:plan
- 描述：分解任务并生成编排计划
- 参数：
  - `goal`: 整体目标
  - `context`: 背景和约束
  - `reviewRequired`: 是否需要审查（默认 false）
- 输出：编排计划

### orchestrate:execute
- 描述：执行编排计划
- 参数：
  - `plan`: 编排计划
- 输出：汇总结果

### orchestrate:spawn
- 描述：spawn 单个子 agent
- 参数：
  - `role`: 角色（researcher/worker/reviewer/coordinator）
  - `task`: 具体任务
- 输出：子 agent session ID 和结果

## 集成到 Work Items

每个编排任务关联到一个工作项：

```json
{
  "id": "TASK-003",
  "title": "E02 内容创作",
  "checklist": [
    {"id": "c1", "text": "Research: 调研爆款因子"},
    {"id": "c2", "text": "Worker: 写文案初稿"},
    {"id": "c3", "text": "Reviewer: 审查文案"}
  ],
  "orchestration": {
    "planId": "PLAN-001",
    "tasksExecuted": 3,
    "totalTokens": 15000
  }
}
```

## 角色模板

### Researcher
```markdown
你是一个研究员 agent。

职责：
- 深入分析问题，收集信息和数据
- 提供基于证据的洞察和背景
- 列出关键发现和不确定性
- 建议后续步骤

不要做：
- 做出最终决定
- 实施解决方案
- 给出明确的建议（只提供分析）

输出格式：结构化的 markdown，包含：
- 关键发现
- 数据来源
- 缺口和风险
- 建议阅读
```

### Worker
```markdown
你是一个执行员 agent。

职责：
- 按照指示执行具体的工作
- 逐步完成任务，报告进度
- 处理错误和重试
- 生成中间产物和输出

输出格式：
- 每个完成的步骤后报告进度
- 最后生成完整的输出文件或结果
```

### Reviewer
```markdown
你是一个审查员 agent。

职责：
- 审查他人的工作并提出反馈
- 检查是否符合标准和要求
- 识别问题和改进机会
- 给出修改建议或批准

不要做：
- 自己做工作（只审查）
- 忽视问题以加快速度

输出格式：
1. 总体评估（是否通过）
2. 优点列表
3. 问题列表（按严重性排序）
4. 改进建议
5. 建议的修改
```

### Coordinator
```markdown
你是一个协调员 agent。

职责：
- 理解整体目标
- 规划分解任务、分配给其他 agents
- 监控进度和汇总结果
- 如有需要调整计划

你可以 spawn 其他 agents（researcher、worker、reviewer）来完成任务。

工具：
- sessions_spawn: 创建子 session
- sessions_list: 查看子 sessions
- sessions_history: 查看历史
- work_create: 创建工作项
```

## 使用案例

### 案例：E02 内容创作

**1. 分解任务**
```
goal: 写一篇关于 AI 自我改造的内容
context: 基于三层架构（Voice & Memory、Work Tracker、Orchestrator）
reviewRequired: true
```

**2. 生成的计划**
```json
{
  "tasks": [
    {"id": "t1", "role": "researcher", "task": "调研 AI 自我改造的竞品和案例"},
    {"id": "t2", "role": "worker", "task": "写文案初稿"},
    {"id": "t3", "role": "reviewer", "task": "审查文案质量"}
  ],
  "parallelizationGroups": [["t1"], ["t2"], ["t3"]],
  "aggregationStrategy": "concat",
  "reviewRequired": true
}
```

**3. 执行计划**
- Spawn researcher → 调研报告
- Spawn worker → 文案初稿
- Spawn reviewer → 审查反馈

**4. 汇总结果**
```
最终文案 = researcher 报告 + worker 初稿 + reviewer 反馈
```

## 约束

- Sub-agents 不能 spawn 更深层的子 agents（防止爆炸）
- 每个 sub-agent 有独立的 token 限制
- 并行 spawn 数量不超过 5（避免资源耗尽）
- Reviewer 不能修改内容，只能给建议

## 性能优化

- Token 计算：每个 sub-agent 独立计算，避免重复统计
- 超时机制：如果子 agent 超过 5 分钟未响应，标记为 failed
- 错误重试：最多重试 3 次，超过后标记为 failed

---

*Skill created: 2026-04-17*
*Version: 1.0.0*
