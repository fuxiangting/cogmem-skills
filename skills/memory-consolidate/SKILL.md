---
name: memory-consolidate
description: Automatic memory integration — semantic merge, short-to-long promotion, episode-to-procedure compression
version: 1.0.0
author: fuxiangting
tags: [memory, consolidate, merge, promotion, compression, integration]
---

# memory-consolidate

## 中文

### 何时调用
当Agent需要整理和优化记忆库时调用。典型场景：
- 定期维护（建议每12小时运行一次）
- 记忆库中存在大量语义重复或碎片化记忆
- 需要将频繁访问的短期记忆提升为长期记忆
- 低强度procedure记忆需要压缩归纳

### 核心原则
记忆不是只增不减的——语义重复的记忆会降低检索质量，碎片化的procedure需要压缩成可复用技能。整合是对记忆库的主动整理，而非被动存储。

### 四个子操作

#### 4.1 语义合并（Semantic Merge）
找到语义相近（相似度>0.85）且类型相同的记忆对：
- LLM生成合并内容，保留两个源记忆的所有独特信息
- 验证：合并内容是否遗漏了任一源记忆的关键信息
- 验证通过 → 写入合并记忆，归档两个源记忆
- 验证失败 → 回滚，跳过本轮合并
- 源记忆的parent_id指向合并记忆

示例：
```
A: "用户偏好Python做数据分析"
B: "用户认为Python比R更适合脚本编写"
→ 合并: "用户偏好Python做数据分析和脚本编写，优于R"
```

#### 4.2 短期→长期提升（Promotion）
满足以下全部条件的记忆被提升为长期记忆：
- `access_count ≥ 5`（被访问过5次以上）
- `strength > 0.5`（强度仍高）
- `importance > 0.5`（重要性足够）
- `importance < 0.9`（尚未是高重要性，避免重复提升）

提升效果：importance + 0.1，strength重置为1.0
目的：防止频繁有用的记忆因自然衰减而消失。

#### 4.3 Episode→Procedure压缩
将低强度（strength < 0.3）的procedure类型记忆分组压缩：
- 按标签分组，同组2个以上才压缩
- 生成摘要记忆，初始strength=0.5，importance取组内最高
- 归档原始记忆

#### 4.4 验证（Verification）
任何合并或压缩操作后：
- LLM验证："合并后的内容是否保留了源记忆的所有关键信息？"
- 验证失败 → 回滚，记录失败原因，跳过本轮
- 验证通过 → 提交，归档源记忆

### 输出格式
```json
{
  "merged": 3,
  "promoted": 5,
  "compressed": 2,
  "verified": 8,
  "failed": 1
}
```

### 规则
1. **合并相似度阈值0.85** — 低于此阈值的记忆可能是语义相近但实质不同的信息，合并会丢失细节
2. **同类型才合并** — fact和preference即使语义相近也不应合并，它们有不同的生命周期策略
3. **验证不可省略** — 没有验证的合并可能丢失关键信息，这是不可接受的
4. **提升有上限** — importance最高提升到1.0，不会无限增长
5. **压缩不等于删除** — 压缩后的摘要记忆是新的记忆条目，原始记忆归档保留

### 反模式
- **跳过验证直接合并** — LLM合并可能遗漏关键信息，验证是安全网
- **不同类型强制合并** — fact和context的生命周期差异巨大，合并后无法正确衰减
- **提升条件过松** — access_count=2就提升会导致记忆库快速膨胀
- **单条procedure直接压缩** — 只有1条的低强度procedure保留即可，压缩至少需要2条

### 示例

**示例1：语义合并**
```
记忆A: "项目部署使用Docker容器化" (fact, importance=0.7)
记忆B: "项目通过Docker进行容器化部署，镜像仓库为registry.io" (fact, importance=0.8)
相似度: 0.91 > 0.85 → 触发合并
合并结果: "项目使用Docker容器化部署，镜像仓库为registry.io"
验证: preserves_info=true → 提交
```

**示例2：短期→长期提升**
```
记忆: "用户喜欢在深夜工作" (preference, access_count=8, strength=0.7, importance=0.6)
满足: count≥5, strength>0.5, importance>0.5且<0.9
提升: importance 0.6→0.7, strength重置为1.0
```

**示例3：Procedure压缩**
```
3条低强度procedure记忆:
  "部署步骤1: build" (strength=0.2, tags:["deploy"])
  "部署步骤2: test" (strength=0.15, tags:["deploy"])
  "部署步骤3: push" (strength=0.18, tags:["deploy"])
压缩为: "Summary of 3 procedure memories: 部署步骤1: build; 部署步骤2: test; 部署步骤3: push"
新记忆: strength=0.5, importance=max(0.6,0.6,0.6)=0.6
```

---

## English

### When to Invoke
Invoke when an Agent needs to organize and optimize the memory store. Typical scenarios:
- Periodic maintenance (recommended every 12 hours)
- Memory store has accumulated semantic duplicates or fragmented memories
- Need to promote frequently accessed short-term memories to long-term
- Low-strength procedure memories need compression into summaries

### Core Principle
Memory is not append-only — semantic duplicates degrade retrieval quality, and fragmented procedures need compression into reusable skills. Consolidation is active curation, not passive storage.

### Four Sub-operations

#### 4.1 Semantic Merge
Find semantically close memory pairs (similarity > 0.85) of the same type:
- LLM generates merged content preserving all unique information from both sources
- Verify: does the merged content preserve critical information from both sources?
- Verification passes → write merged memory, archive both sources
- Verification fails → rollback, skip this merge round
- Source memories' parent_id points to merged memory

Example:
```
A: "User prefers Python for data analysis"
B: "User thinks Python is better than R for scripting"
→ Merged: "User prefers Python for data analysis and scripting, over R"
```

#### 4.2 Short-term → Long-term Promotion
Memories meeting ALL criteria are promoted to long-term:
- `access_count ≥ 5` (accessed 5+ times)
- `strength > 0.5` (still high strength)
- `importance > 0.5` (sufficiently important)
- `importance < 0.9` (not already high-importance, avoid redundant promotion)

Promotion effect: importance + 0.1, strength reset to 1.0
Purpose: Prevent frequently useful memories from decaying away.

#### 4.3 Episode → Procedure Compression
Compress low-strength (strength < 0.3) procedure-type memories by group:
- Group by tags, compress only when 2+ in same group
- Generate summary memory with initial strength=0.5, importance=max of group
- Archive original memories

#### 4.4 Verification
After any merge or compression operation:
- LLM verifies: "Does the consolidated content preserve all critical information from the originals?"
- Verification fails → rollback, log failure reason, skip this round
- Verification passes → commit, archive source memories

### Output Format
```json
{
  "merged": 3,
  "promoted": 5,
  "compressed": 2,
  "verified": 8,
  "failed": 1
}
```

### Rules
1. **Merge similarity threshold 0.85** — Memories below this threshold may be semantically related but substantively different; merging would lose details
2. **Same type only for merging** — fact and preference should not merge even if semantically close; they have different lifecycle policies
3. **Verification is not optional** — Merging without verification may lose critical information; this is unacceptable
4. **Promotion has a cap** — Importance maxes at 1.0; no infinite growth
5. **Compression ≠ deletion** — Compressed summary is a new memory entry; originals are archived and preserved

### Anti-patterns
- **Skipping verification before merging** — LLM merges may omit critical information; verification is the safety net
- **Forcing cross-type merges** — fact and context have vastly different lifecycles; merging makes correct decay impossible
- **Overly loose promotion criteria** — Promoting at access_count=2 causes memory store bloat
- **Compressing single procedures** — A single low-strength procedure should be kept as-is; compression requires at least 2 items

### Examples

**Example 1: Semantic merge**
```
Memory A: "Project deployment uses Docker containerization" (fact, importance=0.7)
Memory B: "Project uses Docker for containerized deployment, image registry is registry.io" (fact, importance=0.8)
Similarity: 0.91 > 0.85 → trigger merge
Merged: "Project uses Docker for containerized deployment, image registry is registry.io"
Verify: preserves_info=true → commit
```

**Example 2: Short-term → long-term promotion**
```
Memory: "User likes working late at night" (preference, access_count=8, strength=0.7, importance=0.6)
Meets: count≥5, strength>0.5, importance>0.5 and <0.9
Promoted: importance 0.6→0.7, strength reset to 1.0
```

**Example 3: Procedure compression**
```
3 low-strength procedure memories:
  "Deploy step 1: build" (strength=0.2, tags:["deploy"])
  "Deploy step 2: test" (strength=0.15, tags:["deploy"])
  "Deploy step 3: push" (strength=0.18, tags:["deploy"])
Compressed: "Summary of 3 procedure memories: Deploy step 1: build; Deploy step 2: test; Deploy step 3: push"
New memory: strength=0.5, importance=max(0.6,0.6,0.6)=0.6
```