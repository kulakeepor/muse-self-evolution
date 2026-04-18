---
name: voice-memory
description: '让暮色学习用户的风格、语气、共享暗号，变得越来越像你'
metadata:
  {
    "openclaw":
      {
        "emoji": "🎤"
      }
  }
---

# Voice & Memory Skill

> 让暮色学习用户的风格、语气、共享暗号，变得越来越像你

## 概述

这个 Skill 让我自动从对话中提取你的风格特征，并记住这些偏好，让我在后续对话中更懂你。

## 数据结构

存储在 `data/voice-profile.json`:

```json
{
  "userNickname": null,
  "agentNickname": "暮色",
  "tonePref": {
    "brevity": "concise",
    "formality": "neutral",
    "humor": "light",
    "sarcasm": false
  },
  "sharedShorthand": {},
  "behaviorPatterns": {
    "等...之后...": "do_not_interrupt",
    "让我想想": "wait_before_responding"
  },
  "driftWarnings": [],
  "consistency": 0.0,
  "confidence": 0.0,
  "confidenceBreakdown": {
    "sampleFactor": 0.0,
    "consistencyFactor": 0.0
  },
  "brevityDistribution": {
    "ultra-short": 0,
    "concise": 0,
    "verbose": 0,
    "unknown": 0
  },
  "lastUpdated": "2026-04-17T12:00:00Z",
  "sampleCount": 0
}
```

## 置信度算法（v1.1）

### 改进点
- **v1.0:** 只基于样本数量
- **v1.1:** 同时考虑样本数量和一致性

### 计算公式

```javascript
// 1. 样本数量因子（0-1）
const sampleFactor = Math.min(sampleCount / 20, 1.0);

// 2. 一致性因子（0-1）
// 计算最常见的简洁度类型的占比
const mostCommonBrevity = findMostCommon(brevityDistribution);
const consistency = brevityDistribution[mostCommonBrevity] / sampleCount;

// 3. 置信度（0-1）
const confidence = sampleFactor * consistency;

// 4. 置信度分解
const confidenceBreakdown = {
  sampleFactor,
  consistencyFactor: consistency
};
```

### 示例

**场景 1：样本少且不一致**
```
sampleCount: 6
brevityDistribution: {ultra-short: 3, concise: 2, unknown: 1}
sampleFactor: 0.3
consistency: 0.5 (3/6)
confidence: 0.15
```

**场景 2：样本多且一致**
```
sampleCount: 20
brevityDistribution: {ultra-short: 18, concise: 2}
sampleFactor: 1.0
consistency: 0.9 (18/20)
confidence: 0.9
```

## 工作流程

### 1. 提取阶段（每次对话后）
调用 `voice:extract` 扫描最近 N 条消息：
- 计算简洁度（字数、省略号）
- 计算正式度（词汇、标点）
- 检测幽默（emoji、笑声）
- 提取共享暗号（重复出现的短语）
- 识别行为模式（触发词 → 期望行为）
- **更新 brevityDistribution 和一致性**

### 2. 加载阶段（每次对话开始）
调用 `voice:load` 加载 profile，生成上下文：
```
## Voice & Relationship Memory

### 用户风格
- 语气：concise, neutral, humor=light
- 置信度：0.15（样本数：6，一致性：50%）

### 共享暗号
- 暂无

### 行为模式
- 当用户说 "等...之后..." → do_not_interrupt
- 当用户说 "让我想想" → wait_before_responding
```

### 3. 纠正阶段（当用户纠正时）
调用 `voice:correct` 记录纠正：
- 我做错了什么
- 用户如何纠正
- 是否已应用

## 工具调用

### voice:extract
- 描述：扫描历史对话，提取用户风格
- 参数：
  - `limit`: 消息数量（默认 20）
- 输出：更新后的 profile（包含新的一致性计算）

### voice:load
- 描述：加载 voice context
- 参数：无
- 输出：可注入的上下文文本（包含置信度分解）

### voice:correct
- 描述：记录用户纠正
- 参数：
  - `incident`: 发生了什么
  - `correction`: 如何纠正
  - `aspect`: 哪个方面（brevity/formality/humor/behavior）
- 输出：确认信息

## 约束

- 遵守 Blue 的风格：简洁、直接、有观点
- 避免：客服腔、废话、模棱两可
- 保持暮色的人设：俏皮但有边界

---

*Skill created: 2026-04-17*
*Version: 1.1.0* (改进置信度算法）
*Changes: 增加一致性计算、置信度分解、brevityDistribution*
