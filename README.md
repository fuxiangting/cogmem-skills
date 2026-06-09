# cogmem-skills

## 中文

**认知记忆技能集** — 教Agent如何记住、遗忘和自我改进。

当前GitHub上的记忆skills只做"存取"（read/write），没有认知能力。cogmem-skills填补了这个空白：矛盾检测、自适应检索、战略遗忘、知识盲区发现——让Agent的记忆从被动存储变成主动认知系统。

基于 [CogMem](https://github.com/fuxiangting/CogMem) 认知记忆框架的五大操作转化而来。

### 为什么需要认知记忆？

| 问题 | 后果 | cogmem-skills的解决方式 |
|------|------|----------------------|
| 矛盾记忆并存 | 随机输出不一致信息 | memory-encode: 写入时检测并解决冲突 |
| 检索质量差 | 返回过时或无关记忆 | memory-recall: 置信度自适应深度搜索 |
| 记忆无限膨胀 | 检索噪声增大 | memory-consolidate: 合并重复、提升关键记忆 |
| 永不遗忘 | 过时信息干扰决策 | memory-forget: 战略衰减+压缩+归档 |
| 不知道自己不知道 | 重复犯错不自知 | memory-reflect: 盲区检测+技能提取 |

### 技能列表

| 技能 | 定位 | 核心能力 |
|------|------|---------|
| `memory-encode` | 矛盾感知写入 | 冲突检测→分类→解决→审计记录 |
| `memory-recall` | 置信度自适应检索 | 三阶段搜索→扩展→再巩固 |
| `memory-consolidate` | 自动记忆整合 | 语义合并→短期提升→过程压缩 |
| `memory-forget` | 战略衰减遗忘 | 指数衰减→间距强化→Pinned保护→归档 |
| `memory-reflect` | 记忆驱动自我改进 | 盲区检测→矛盾聚类→技能提取→健康报告 |

### 工作流

```
                    ┌──────────────┐
                    │ memory-encode │ ← 写入新记忆（冲突检测）
                    └──────┬───────┘
                           │
              ┌────────────▼────────────┐
              │     memory-recall        │ ← 检索记忆（自适应深度）
              └────────────┬────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
┌───────▼────────┐ ┌───────▼────────┐ ┌──────▼───────┐
│memory-consolidate│ │ memory-forget  │ │memory-reflect│
│   (整合优化)    │ │  (衰减清理)    │ │  (自我审视)  │
└───────┬────────┘ └───────┬────────┘ └──────┬───────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    ┌──────▼───────┐
                    │  健康记忆库   │
                    └──────────────┘
```

### 安装

```bash
# 安装单个技能
npx skills@latest add fuxiangting/cogmem-skills/memory-encode

# 安装全部技能
npx skills@latest add fuxiangting/cogmem-skills/memory-encode
npx skills@latest add fuxiangting/cogmem-skills/memory-recall
npx skills@latest add fuxiangting/cogmem-skills/memory-consolidate
npx skills@latest add fuxiangting/cogmem-skills/memory-forget
npx skills@latest add fuxiangting/cogmem-skills/memory-reflect
```

### 与harness-skills的关系

[harness-skills](https://github.com/fuxiangting/harness-skills) 教Agent **什么时候该停**（约束工程），cogmem-skills 教Agent **怎么正确地记住**（认知记忆）。两者互补：

```
harness-skills (约束)          cogmem-skills (记忆)
├── harness-plan               ├── memory-encode
├── constraint-check           ├── memory-recall
├── sandbox-validate           ├── memory-consolidate
├── delegation-gate            ├── memory-forget
└── learn-from-failure         └── memory-reflect
```

### 记忆类型与生命周期

| 类型 | 半衰期 | 典型内容 | 衰减行为 |
|------|--------|---------|---------|
| `fact` | 30天 | 项目技术栈、API规范 | 高重要性时衰减更慢 |
| `preference` | 60天 | 用户偏好、沟通风格 | 最长半衰期，频繁访问后提升 |
| `procedure` | 15天 | 部署流程、调试步骤 | 压缩为技能文档 |
| `context` | 3天 | 当前任务、临时状态 | 快速衰减，不占用长期空间 |

### License

MIT

---

## English

**Cognitive Memory Skills** — Teaching Agents how to remember, forget, and self-improve.

Current memory skills on GitHub only do "read/write" without cognitive capabilities. cogmem-skills fills this gap: contradiction detection, adaptive retrieval, strategic forgetting, knowledge gap discovery — transforming Agent memory from passive storage into an active cognitive system.

Derived from the five operations of the [CogMem](https://github.com/fuxiangting/CogMem) cognitive memory framework.

### Why Cognitive Memory?

| Problem | Consequence | cogmem-skills Solution |
|---------|-------------|----------------------|
| Contradictory memories coexist | Randomly output inconsistent information | memory-encode: Detect and resolve conflicts on write |
| Poor retrieval quality | Returns stale or irrelevant memories | memory-recall: Confidence-aware adaptive depth search |
| Unbounded memory growth | Increasing retrieval noise | memory-consolidate: Merge duplicates, promote key memories |
| Never forgetting | Stale information interferes with decisions | memory-forget: Strategic decay + compression + archival |
| Doesn't know what it doesn't know | Repeats mistakes unknowingly | memory-reflect: Gap detection + skill extraction |

### Skills List

| Skill | Purpose | Core Capability |
|-------|---------|----------------|
| `memory-encode` | Contradiction-aware writing | Conflict detection → classify → resolve → audit trail |
| `memory-recall` | Confidence-aware retrieval | Three-stage search → expansion → reconsolidation |
| `memory-consolidate` | Automatic memory integration | Semantic merge → short-term promotion → procedure compression |
| `memory-forget` | Strategic decay | Exponential decay → spacing reinforcement → pinned protection → archival |
| `memory-reflect` | Memory-driven self-improvement | Gap detection → contradiction clustering → skill extraction → health report |

### Workflow

```
                    ┌──────────────┐
                    │ memory-encode │ ← Write new memory (conflict detection)
                    └──────┬───────┘
                           │
              ┌────────────▼────────────┐
              │     memory-recall        │ ← Retrieve memory (adaptive depth)
              └────────────┬────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
┌───────▼────────┐ ┌───────▼────────┐ ┌──────▼───────┐
│memory-consolidate│ │ memory-forget  │ │memory-reflect│
│  (integration)  │ │    (decay)     │ │ (introspect) │
└───────┬────────┘ └───────┬────────┘ └──────┬───────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    ┌──────▼───────┐
                    │ Healthy Store │
                    └──────────────┘
```

### Installation

```bash
# Install a single skill
npx skills@latest add fuxiangting/cogmem-skills/memory-encode

# Install all skills
npx skills@latest add fuxiangting/cogmem-skills/memory-encode
npx skills@latest add fuxiangting/cogmem-skills/memory-recall
npx skills@latest add fuxiangting/cogmem-skills/memory-consolidate
npx skills@latest add fuxiangting/cogmem-skills/memory-forget
npx skills@latest add fuxiangting/cogmem-skills/memory-reflect
```

### Relationship with harness-skills

[harness-skills](https://github.com/fuxiangting/harness-skills) teaches Agents **when to stop** (constraint engineering), cogmem-skills teaches Agents **how to remember correctly** (cognitive memory). They are complementary:

```
harness-skills (Constraints)    cogmem-skills (Memory)
├── harness-plan                ├── memory-encode
├── constraint-check            ├── memory-recall
├── sandbox-validate            ├── memory-consolidate
├── delegation-gate             ├── memory-forget
└── learn-from-failure          └── memory-reflect
```

### Memory Types & Lifecycle

| Type | Half-life | Typical Content | Decay Behavior |
|------|-----------|----------------|----------------|
| `fact` | 30 days | Tech stack, API specs | High-importance decays slower |
| `preference` | 60 days | User preferences, communication style | Longest half-life, promoted on frequent access |
| `procedure` | 15 days | Deploy flows, debug steps | Compressed into skill documents |
| `context` | 3 days | Current task, temporary state | Fast decay, doesn't occupy long-term space |

### License

MIT