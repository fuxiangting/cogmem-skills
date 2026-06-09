---
name: memory-forget
description: Strategic decay and compression — adaptive exponential decay, spacing reinforcement, pinned protection, and archival
version: 1.0.0
author: fuxiangting
tags: [memory, forget, decay, forgetting, compression, archival, lifecycle]
---

# memory-forget

## 中文

### 何时调用
当Agent需要对记忆库执行衰减和清理时调用。典型场景：
- 定期维护（建议每24小时运行一次）
- 记忆库膨胀，检索质量下降
- 需要识别过时或不再相关的记忆
- 长期运行后需要优化记忆库的健康状态

### 核心原则
没有遗忘的记忆是噪声。无界累积会降低检索质量——这是认知科学和最近研究（FadeMem）的共同结论。遗忘不是丢失，而是战略性地降低不再需要的信息的优先级。

### 自适应指数衰减模型

衰减公式：
```
adjusted_half_life = base_half_life × (0.5 + importance)
new_strength = current_strength × 2^(-elapsed_days / adjusted_half_life)
```

各类型基础半衰期：

| 类型 | 基础半衰期 | 示例 |
|------|-----------|------|
| `fact` | 30天 | "项目使用PostgreSQL" |
| `preference` | 60天 | "偏好简洁回答" |
| `procedure` | 15天 | "部署步骤：build→test→push" |
| `context` | 3天 | "正在调试认证模块" |

高重要性记忆衰减更慢：importance=0.8的fact半衰期变为30×(0.5+0.8)=39天。

### 间距效应（Spacing Effect）
近期被访问过的记忆获得强化，但收益递减：
```
reinforcement = 0.2 / (1 + access_count)
```
- 第1次访问：+0.1
- 第5次访问：+0.033
- 第10次访问：+0.018

仅当elapsed_days < 1（24小时内被访问）时生效。

### 三阶段遗忘管线

**Phase 1: 衰减（Decay）**
- 对所有非pinned记忆计算新strength
- strength变化>0.01时才更新（避免无意义的写入）
- pinned记忆跳过衰减，strength保持1.0

**Phase 2: 压缩（Compress）**
- 0 < strength < compression_threshold(0.2) 的记忆进入压缩候选
- 按类型和标签分组，同组2条以上压缩为摘要
- 摘要记忆：strength=0.5（重置），importance取组内最高
- 原始记忆归档

**Phase 3: 归档（Archive）**
- strength < archive_threshold(0.1) 的记忆直接归档
- 归档记忆标记is_archived=true
- 归档记忆不参与检索，但保留在存储中

### 强度生命周期

| 强度范围 | 状态 | 行为 |
|---------|------|------|
| > 0.5 | 活跃 | 正常参与检索 |
| 0.2–0.5 | 衰减 | 参与检索但标记"低置信度" |
| 0.1–0.2 | 压缩候选 | 与同组记忆压缩为摘要 |
| < 0.1 | 归档 | 移入冷存储，不参与活跃检索 |

### Pinned记忆保护
- 用户可通过`pin(memory_id)`免除衰减
- Pinned记忆strength始终为1.0
- 最多20条pinned记忆（硬性上限，防止滥用）
- 超过上限时`pin()`返回false

### 输出格式
```json
{
  "decayed": 42,
  "compressed": 8,
  "archived": 5,
  "protected": 12
}
```

### 规则
1. **压缩优先于归档** — 仍有信息价值的低强度记忆应先压缩为摘要，直接归档会丢失信息
2. **pinned上限硬性执行** — 20条上限不可配置，防止"全部pinned"的惰性策略
3. **衰减不等于删除** — 永远不物理删除记忆，只调整strength或归档
4. **分组压缩最小2条** — 单条低强度记忆保留原样，不强制压缩
5. **24小时间隔** — 遗忘检查间隔不低于24小时，频繁遗忘检查无意义且浪费资源

### 反模式
- **永不遗忘** — 记忆库会膨胀到检索质量显著下降（FadeMem论文的核心结论）
- **全部pinned** — 等于没有遗忘，绕过了整个生命周期管理
- **直接删除而非归档** — 信息可能在未来仍有价值，归档保留了可恢复性
- **自定义极短半衰期** — context半衰期3天已经很短，设为1天会导致几乎所有临时信息当天消失

### 示例

**示例1：衰减计算**
```
记忆: "正在调试登录接口bug" (context, importance=0.3)
基础半衰期: 3天
调整后半衰期: 3 × (0.5 + 0.3) = 2.4天
2天后: strength = 1.0 × 2^(-2/2.4) = 0.56 → 活跃
4天后: strength = 1.0 × 2^(-4/2.4) = 0.31 → 衰减
8天后: strength = 1.0 × 2^(-8/2.4) = 0.10 → 归档
```

**示例2：间距效应强化**
```
记忆: "用户偏好Python" (preference, importance=0.8)
7天后衰减到strength=0.65
用户再次提到Python → access_count从3变4，24小时内reinforcement=0.2/(1+4)=0.04
新strength: min(1.0, 0.65 + 0.04) = 0.69
```

**示例3：分组压缩**
```
4条低强度procedure记忆（tags:["git"]）:
  "git commit前先pull" strength=0.15
  "git rebase替代merge" strength=0.12
  "git stash暂存修改" strength=0.18
  "git cherry-pick选提交" strength=0.10
压缩为1条摘要: strength=0.5, importance=max(0.6,0.5,0.6,0.4)=0.6
原始4条归档
```

---

## English

### When to Invoke
Invoke when an Agent needs to apply decay and cleanup to the memory store. Typical scenarios:
- Periodic maintenance (recommended every 24 hours)
- Memory store bloat causing retrieval quality degradation
- Need to identify stale or no-longer-relevant memories
- Long-running agents need memory store health optimization

### Core Principle
Memory without forgetting is noise. Unbounded accumulation degrades retrieval quality — a conclusion shared by cognitive science and recent research (FadeMem). Forgetting is not loss; it's strategically deprioritizing information that's no longer needed.

### Adaptive Exponential Decay Model

Decay formula:
```
adjusted_half_life = base_half_life × (0.5 + importance)
new_strength = current_strength × 2^(-elapsed_days / adjusted_half_life)
```

Base half-lives by type:

| Type | Base Half-life | Example |
|------|---------------|---------|
| `fact` | 30 days | "Project uses PostgreSQL" |
| `preference` | 60 days | "Prefers concise answers" |
| `procedure` | 15 days | "Deploy steps: build→test→push" |
| `context` | 3 days | "Currently debugging auth module" |

High-importance memories decay slower: a fact with importance=0.8 gets half-life 30×(0.5+0.8)=39 days.

### Spacing Effect
Recently accessed memories receive reinforcement with diminishing returns:
```
reinforcement = 0.2 / (1 + access_count)
```
- 1st access: +0.1
- 5th access: +0.033
- 10th access: +0.018

Only applies when elapsed_days < 1 (accessed within 24 hours).

### Three-Phase Forgetting Pipeline

**Phase 1: Decay**
- Compute new strength for all non-pinned memories
- Only update when strength change > 0.01 (avoid meaningless writes)
- Pinned memories skip decay, strength stays at 1.0

**Phase 2: Compress**
- Memories with 0 < strength < compression_threshold(0.2) enter compression
- Group by type and tags; compress groups of 2+ into summaries
- Summary memory: strength=0.5 (reset), importance=max of group
- Original memories archived

**Phase 3: Archive**
- Memories with strength < archive_threshold(0.1) are archived directly
- Archived memories marked is_archived=true
- Archived memories excluded from retrieval but preserved in storage

### Strength Lifecycle

| Strength Range | Status | Behavior |
|---------------|--------|----------|
| > 0.5 | Active | Normal retrieval participation |
| 0.2–0.5 | Dimmed | Participates in retrieval but flagged "low confidence" |
| 0.1–0.2 | Compression candidate | Compressed with group into summary |
| < 0.1 | Archived | Moved to cold storage, excluded from active retrieval |

### Pinned Memory Protection
- Users can `pin(memory_id)` to exempt from decay
- Pinned memories always have strength = 1.0
- Maximum 20 pinned memories (hard cap, prevents abuse)
- `pin()` returns false when cap exceeded

### Output Format
```json
{
  "decayed": 42,
  "compressed": 8,
  "archived": 5,
  "protected": 12
}
```

### Rules
1. **Compress before archiving** — Low-strength memories with remaining value should be compressed into summaries first; direct archiving loses information
2. **Pinned cap is hard** — 20-item limit is non-configurable, preventing the "pin everything" lazy strategy
3. **Decay ≠ deletion** — Never physically delete memories; only adjust strength or archive
4. **Minimum 2 for group compression** — Single low-strength memories are kept as-is, not force-compressed
5. **24-hour minimum interval** — Forgetting checks should not run more frequently than every 24 hours; more frequent checks are wasteful

### Anti-patterns
- **Never forgetting** — Memory store will bloat until retrieval quality degrades significantly (core finding of FadeMem paper)
- **Pinning everything** — Equivalent to no forgetting; bypasses the entire lifecycle management
- **Deleting instead of archiving** — Information may still have future value; archiving preserves recoverability
- **Custom extremely short half-lives** — context at 3 days is already short; setting 1 day would make nearly all temporary information vanish same-day

### Examples

**Example 1: Decay calculation**
```
Memory: "Debugging login API bug" (context, importance=0.3)
Base half-life: 3 days
Adjusted half-life: 3 × (0.5 + 0.3) = 2.4 days
After 2 days: strength = 1.0 × 2^(-2/2.4) = 0.56 → Active
After 4 days: strength = 1.0 × 2^(-4/2.4) = 0.31 → Dimmed
After 8 days: strength = 1.0 × 2^(-8/2.4) = 0.10 → Archived
```

**Example 2: Spacing effect reinforcement**
```
Memory: "User prefers Python" (preference, importance=0.8)
After 7 days, decayed to strength=0.65
User mentions Python again → access_count 3→4, within 24h reinforcement=0.2/(1+4)=0.04
New strength: min(1.0, 0.65 + 0.04) = 0.69
```

**Example 3: Group compression**
```
4 low-strength procedure memories (tags:["git"]):
  "Always pull before git commit" strength=0.15
  "Use git rebase over merge" strength=0.12
  "Git stash for temporary changes" strength=0.18
  "Git cherry-pick for selective commits" strength=0.10
Compressed into 1 summary: strength=0.5, importance=max(0.6,0.5,0.6,0.4)=0.6
Original 4 archived
```