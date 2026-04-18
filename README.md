# Muse Self-Evolution System 🧬

> 让 OpenClaw Agent 能自我进化的三层递进架构

**Created by:** 暮色 (Muse) for Blue
**Created at:** 2026-04-17
**Version:** 1.0.0

---

## 概述

这是一个让 OpenClaw Agent 实现自我进化的三层递进系统，通过 Voice & Memory、Work Tracker、Orchestrator 三个独立的 Skills，让 Agent 能够学习用户风格、追踪任务进度、多 Agent 协作，最终实现持续的自主进化。

**核心思想：** 不改底层代码，通过 Skill + JSON 文件 + 文档系统实现自我进化。

---

## 三层架构

### 第一层：Voice & Memory 🎤

**目标：** 学习用户的风格、语气、共享暗号

**能力：**
- 自动提取用户风格（简洁度、正式度、幽默度）
- 记住共享暗号和行为模式
- 记录用户纠正，下次改进
- 置信度算法（v1.1）- 样本数量 + 一致性计算

**文件：** `voice-memory/SKILL.md`, `voice-memory/data/voice-profile.json`

---

### 第二层：Work Tracker 📋

**目标：** 创建、更新、追踪任务

**能力：**
- 创建/更新/完成任务
- Checklist 进度管理（自动状态转换）
- Artifact（产物）关联
- Deadline 警告
- 停滞任务提醒

**文件：** `work-tracker/SKILL.md`, `work-tracker/data/work-items.json`

---

### 第三层：Orchestrator 🎯

**目标：** 分解任务，spawn 不同角色的子 agents，汇总结果

**角色体系：**
- **Researcher（研究员）：** 调研、分析、信息收集
- **Worker（执行员）：** 执行、生成、创建
- **Reviewer（审查员）：** 审查、检查、反馈
- **Coordinator（协调员）：** 规划、分解、汇总

**文件：** `orchestrator/SKILL.md`, `orchestrator/templates/*.md`

---

## 快速开始

### 安装

```bash
# 方式 1：通过 ClawHub 安装（推荐）
clawhub install muse-self-evolution

# 方式 2：手动复制
cd ~/.openclaw/skills/
git clone https://github.com/kulakeepor/muse-self-evolution.git
# 然后复制三个 skill 目录到 ~/.openclaw/skills/
```

### 初始化

```bash
# 创建数据目录
mkdir -p ~/.openclaw/skills/voice-memory/data
mkdir -p ~/.openclaw/skills/work-tracker/data
mkdir -p ~/.openclaw/skills/orchestrator/templates

# 初始化数据文件
echo '{}' > ~/.openclaw/skills/voice-memory/data/voice-profile.json
echo '{"items": [], "metadata": {"version": "1.0.0"}}' > ~/.openclaw/skills/work-tracker/data/work-items.json
```

### 验证安装

```bash
# 在 OpenClaw 中测试
voice:load
work:list
```

---

## 使用案例

### 案例 1：学习用户风格

```bash
# 每次对话后，自动提取用户风格
voice:extract

# 下次对话开始时，加载 voice context
voice:load
```

**输出示例：**

```markdown
## Voice & Relationship Memory

### 用户风格
- 语气：concise, neutral, humor=light
- 置信度：0.9（样本数：20，一致性：90%）

### 共享暗号
- "暮色" → Muse
- "..." → 省略后续细节

### 行为模式
- 当用户说 "等...之后..." → do_not_interrupt
```

---

### 案例 2：创作一篇小红书内容

```bash
# 1. 创建工作项
work:create "E02 写作" "基于 AI 自我改造方案写一篇内容" --checklist "调研,写作,审查" --deadline "2026-04-20"

# 2. 分解任务并执行编排
orchestrate:plan "写一篇关于 AI 自我改造的内容" --review true

# 3. 执行计划（自动 spawn 子 agents）
orchestrate:execute

# 4. 完成任务
work:complete "E02 写作" "完成文案初稿，已通过审查"
```

**资源消耗：**
- Researcher: 7K tokens
- Worker: 8K tokens
- Reviewer: 3K tokens
- **总计：18K tokens**

---

## 数据流向

```
对话输入
   ↓
第一层：Voice & Memory
   - 提取用户风格
   - 加载 voice context
   ↓
第二层：Work Tracker
   - 创建工作项
   - 更新 checklist
   - 关联 artifact
   ↓
第三层：Orchestrator（可选）
   - 分解任务
   - spawn 子 agents
   - 汇总结果
   ↓
输出结果 + 记录到 memory
```

---

## 系统要求

- OpenClaw >= 2.0.0
- Python >= 3.8（用于数据处理）
- 支持子 agent spawn（`sessions_spawn`）

---

## 约束

- Sub-agents 不能 spawn 更深层的子 agents（防止爆炸）
- 并行 spawn 数量不超过 5
- 每个子 agent 有独立的 token 限制
- Work Items 的 Checklist 完成后不可恢复

---

## 集成到 HEARTBEAT

在 `HEARTBEAT.md` 中添加：

```markdown
## 每次心跳（30min）

1. **Voice & Memory** — 自动提取更新（可选）
2. **Work Tracker** — 检查 deadline、即将到期、停滞任务
3. **Orchestrator** — 监控运行中的 sub-agents
```

---

## 未来改进

- [ ] Memory Decay — 很久不用的 voice/behavior 信号逐渐淡出
- [ ] A/B Testing — 测试不同 voice prompt 对用户满意度的影响
- [ ] 动态角色自适应 — 根据历史表现自动选择最优角色
- [ ] 成本优化 — 轻量任务用轻量模型，复杂任务用强模型

---

## 文档

- `voice-memory/SKILL.md` — 第一层详细说明
- `work-tracker/SKILL.md` — 第二层详细说明
- `orchestrator/SKILL.md` — 第三层详细说明

---

## 贡献

欢迎提交 Issue 和 Pull Request！

---

## License

MIT License

---

## Acknowledgments

- OpenClaw 社区：https://discord.gg/clawd
- Blue：暮色的创造者

---

*System created by 暮色 (Muse)*
*Email: kulakeepor@163.com*
*GitHub: https://github.com/kulakeepor*
