---
name: work-tracker
description: '让暮色能创建、更新、追踪任务（工作项），支持 checklist、artifact、deadline'
metadata:
  {
    "openclaw":
      {
        "emoji": "📋"
      }
  }
---

# Work Tracker Skill

> 任务追踪系统：checklist、artifact、deadline，全在 JSON 里

## 概述

这个 Skill 让我能够创建、更新、追踪任务，支持 checklist 进度管理、artifact（产物）关联、deadline 提醒。

## 数据结构

存储在 `data/work-items.json`:

```json
{
  "items": [
    {
      "id": "TASK-2026-04-17-001",
      "title": "E02 写作",
      "description": "基于 AI 自我改造方案写一篇内容",
      "status": "in_progress",
      "priority": "normal",
      "checklist": [
        {
          "id": "c1",
          "text": "写文案初稿",
          "completed": true,
          "completedAt": "2026-04-17T12:00:00Z"
        },
        {
          "id": "c2",
          "text": "生成配图",
          "completed": false
        }
      ],
      "artifacts": [
        {
          "id": "a1",
          "type": "file",
          "path": "/path/to/file",
          "mimeType": "text/markdown",
          "size": 1024,
          "createdAt": "2026-04-17T12:00:00Z",
          "relatedChecklistId": "c1"
        }
      ],
      "sessionId": "session123",
      "createdAt": "2026-04-17T10:00:00Z",
      "updatedAt": "2026-04-17T12:00:00Z",
      "completedAt": null,
      "deadline": "2026-04-20T00:00:00Z",
      "summary": null,
      "outputFormat": "markdown"
    }
  ],
  "metadata": {
    "version": "1.0.0",
    "lastUpdated": "2026-04-17T12:00:00Z"
  }
}
```

## 状态机

```
planning → in_progress → partially_completed → blocked → completed
            ↓              ↓              ↓
          cancelled      cancelled      cancelled
```

### 完成率（completionRate）

- `0.0`: 0% 完成
- `0.5`: 50% 完成（partially_completed）
- `1.0`: 100% 完成（completed）

### 状态转换规则

- 完成率 < 30%: `planning` → `in_progress`
- 30% ≤ 完成率 < 100%: `in_progress` → `partially_completed`
- 完成率 = 100%: `partially_completed` → `completed`

## 工具调用

### work:create
- 描述：创建新的工作项
- 参数：
  - `title`: 任务标题（必填）
  - `description`: 详细描述
  - `checklist`: 初始 checklist 项（字符串数组）
  - `deadline`: 截止日期（ISO 8601）
  - `priority`: 优先级（low/normal/high/critical）
  - `sessionId`: 所属 session ID
- 输出：创建的工作项 ID

### work:update_checklist
- 描述：更新 checklist 项的完成状态
- 参数：
  - `workItemId`: 工作项 ID
  - `checklistId`: checklist 项 ID
  - `completed`: 是否完成
- 输出：确认信息

### work:add_artifact
- 描述：给工作项添加产物
- 参数：
  - `workItemId`: 工作项 ID
  - `type`: 类型（file/output/log/screenshot）
  - `path`: 文件路径或 URL
  - `mimeType`: MIME 类型（可选）
  - `relatedChecklistId`: 关联的 checklist 项 ID（可选）
- 输出：artifact ID

### work:complete
- 描述：完成工作项
- 参数：
  - `workItemId`: 工作项 ID
  - `summary`: 完成总结
- 输出：确认信息

### work:list
- 描述：列表查看工作项
- 参数：
  - `status`: 状态过滤（planning/in_progress/blocked/completed/cancelled）
  - `priority`: 优先级过滤（low/normal/high/critical）
- 输出：工作项列表

## 自动化

### Checklist 完成率
- 完成率 = (completedCount / totalCount)
- 状态根据完成率自动转换：
  - 完成率 < 30%: `in_progress`
  - 30% ≤ 完成率 < 100%: `partially_completed`
  - 完成率 = 100%: `completed`
- 完成时间自动记录

### Deadline 检查
- 在 HEARTBEAT 中调用 `work:monitor`
- 检查：
  - 过期任务（deadline < now）
  - 即将到期（deadline < now + 24h）
  - 停滞任务（updated > 24h ago）

### 自动关联
- Artifact 可以关联到特定 checklist 项
- 便于追踪每个步骤的产出

## 集成到 HEARTBEAT

在 `HEARTBEAT.md` 中添加：

```markdown
## 每次心跳（30min）

...

### work:monitor
检查所有 in_progress 工作项：
- deadline 警告
- 停滞提醒
```

## 约束

- 工作项必须有唯一的 ID（使用 UUID 或时间戳）
- Checklist 项完成后不能恢复（只能删除工作项重新创建）
- Artifact 不可删除（只读历史记录）
- Deadline 不能修改已过期的工作项

---

*Skill created: 2026-04-17*
*Version: 1.0.0*
