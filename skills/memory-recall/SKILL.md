---
name: memory-recall
description: Confidence-aware memory retrieval with adaptive depth and reconsolidation
version: 1.0.0
author: fuxiangting
tags: [memory, recall, retrieval, confidence, adaptive, reconsolidation]
---

# memory-recall

## 中文

### 何时调用
当Agent需要从记忆库中检索信息时调用。典型场景：
- 回答用户问题需要回忆之前的对话或偏好
- 执行任务前检索相关的工作流程或约束
- 判断当前上下文是否与已知信息一致
- 需要确认"我知道什么"和"我不知道什么"

### 核心原则
检索不是简单的关键词匹配——低置信度的结果应该触发更深层搜索，而非直接返回。Retrieval should know when it doesn't know.

### 三阶段自适应检索

**Stage 1: 标准检索**
- 并行执行向量相似度搜索（Top-20）和FTS5全文搜索（Top-20）
- 合并去重，排除已归档记忆
- 综合评分公式：
  ```
  score = 0.4 × semantic_similarity
        + 0.2 × recency
        + 0.2 × importance
        + 0.2 × min(access_count/10, 1.0)
  ```
  - `recency`：指数衰减，半衰期7天，1.0→0.5衰减
  - 过滤：score < 0.3 的结果直接丢弃
- 置信度 = mean(score) × (1 - score_variance)

**Stage 2: 置信度检查与扩展搜索**
当置信度 < 0.6 时：
- 降低相似度阈值0.1
- 扩展时间窗口至全历史
- 包含所有记忆类型（不限匹配类型）
- 重新搜索并合并Stage 1结果
- 扩展结果施加0.9的惩罚系数
- search_depth标记为2（扩展搜索）

**Stage 3: 再巩固检查**
对每个Top结果：
- 检查记忆内容是否与当前对话上下文矛盾
- 矛盾的记忆标记为`is_stale`
- 可选触发encode操作更新过时信息（检索触发的再巩固）
- 更新last_accessed和access_count

### 输出格式
```json
[
  {
    "memory": {
      "id": "uuid",
      "content": "...",
      "memory_type": "fact | preference | procedure | context",
      "importance": 0.7,
      "strength": 0.85,
      "tags": ["tag1", "tag2"]
    },
    "score": 0.78,
    "confidence": 0.72,
    "is_stale": false,
    "search_depth": 1
  }
]
```

### 规则
1. **自适应深度默认开启** — `adaptive_depth: true`，低置信度时自动扩展搜索范围
2. **评分权重可配置** — 默认(0.4, 0.2, 0.2, 0.2)，可根据场景调整语义vs时效性的权衡
3. **stale记忆仍返回** — 标记`is_stale`但不丢弃，让调用方决定是否使用
4. **access_count上限** — 归一化时access_count封顶10次，防止高频访问的记忆永远霸占Top位置
5. **再巩固默认开启** — `reconsolidation_on_recall: true`，检索时发现过时记忆应主动标记

### 反模式
- **只做向量搜索** — 向量搜索对精确术语匹配差，FTS5补充不可省略
- **低置信度直接返回** — 置信度低说明记忆库对这个话题不确定，应该扩展搜索或诚实说明
- **忽略stale标记** — stale记忆可能已经过时，直接使用会传播错误信息
- **搜索深度无限制** — 只做两阶段扩展，不是无限搜索；两阶段后仍低置信度应报告"不确定"

### 示例

**示例1：标准高置信度检索**
```
查询: "用户偏好什么编程语言"
Stage 1: 向量搜索命中3条，FTS命中2条，去重后4条
  评分: [0.82, 0.75, 0.68, 0.61]
  置信度: 0.72 > 0.6 → 跳过Stage 2
Stage 3: 无矛盾 → is_stale=false
返回: Top 5条结果
```

**示例2：低置信度触发扩展搜索**
```
查询: "上次部署出过什么问题"
Stage 1: 仅1条弱匹配，score=0.35
  置信度: 0.28 < 0.6 → 进入Stage 2
Stage 2: 扩展搜索，找到3条相关记忆
  合并后Top 5: [0.58, 0.52, 0.45, 0.35]
返回: search_depth=2的结果，调用方知悉这是扩展搜索
```

**示例3：检索触发再巩固**
```
查询: "项目用的什么数据库"
记忆库: "使用PostgreSQL" (6个月前编码)
当前上下文: "我们刚完成MySQL迁移"
Stage 3: 检测到矛盾 → is_stale=true
  → 触发encode更新: "使用MySQL" (迁移自PostgreSQL)
```

---

## English

### When to Invoke
Invoke when an Agent needs to retrieve information from the memory store. Typical scenarios:
- Answering user questions that require recalling previous conversations or preferences
- Retrieving relevant workflows or constraints before task execution
- Checking if current context is consistent with known information
- Determining "what I know" and "what I don't know"

### Core Principle
Retrieval is not simple keyword matching — low-confidence results should trigger deeper search, not be returned as-is. Retrieval should know when it doesn't know.

### Three-Stage Adaptive Retrieval

**Stage 1: Standard Retrieval**
- Parallel vector similarity search (Top-20) and FTS5 full-text search (Top-20)
- Merge and deduplicate, excluding archived memories
- Composite scoring formula:
  ```
  score = 0.4 × semantic_similarity
        + 0.2 × recency
        + 0.2 × importance
        + 0.2 × min(access_count/10, 1.0)
  ```
  - `recency`: Exponential decay, 7-day half-life, 1.0→0.5 decay
  - Filter: results with score < 0.3 are discarded
- Confidence = mean(score) × (1 - score_variance)

**Stage 2: Confidence Check & Expanded Search**
When confidence < 0.6:
- Lower similarity threshold by 0.1
- Expand time window to full history
- Include all memory types (not just matched type)
- Re-search and merge with Stage 1 results
- Expanded results receive a 0.9 penalty factor
- search_depth marked as 2 (expanded search)

**Stage 3: Reconsolidation Check**
For each top result:
- Check if memory content contradicts current conversation context
- Contradictory memories are flagged `is_stale`
- Optionally trigger encode to update stale information (retrieval-triggered reconsolidation)
- Update last_accessed and access_count

### Output Format
```json
[
  {
    "memory": {
      "id": "uuid",
      "content": "...",
      "memory_type": "fact | preference | procedure | context",
      "importance": 0.7,
      "strength": 0.85,
      "tags": ["tag1", "tag2"]
    },
    "score": 0.78,
    "confidence": 0.72,
    "is_stale": false,
    "search_depth": 1
  }
]
```

### Rules
1. **Adaptive depth on by default** — `adaptive_depth: true`, automatically expands search range on low confidence
2. **Configurable scoring weights** — Default (0.4, 0.2, 0.2, 0.2), adjustable for semantic vs. recency tradeoffs
3. **Stale memories still returned** — Flag `is_stale` but don't discard; let the caller decide whether to use
4. **Access count cap** — Normalize access_count at 10 to prevent high-frequency memories from permanently dominating the top
5. **Reconsolidation on by default** — `reconsolidation_on_recall: true`, actively flag stale memories on retrieval

### Anti-patterns
- **Vector search only** — Vector search is poor at exact term matching; FTS5 supplementation is not optional
- **Returning low-confidence results directly** — Low confidence means the memory store is uncertain about this topic; expand search or honestly report uncertainty
- **Ignoring stale flags** — Stale memories may be outdated; using them directly propagates incorrect information
- **Unlimited search depth** — Only two expansion stages, not infinite search; if still low confidence after two stages, report "uncertain"

### Examples

**Example 1: Standard high-confidence retrieval**
```
Query: "What programming language does the user prefer"
Stage 1: Vector search hits 3, FTS hits 2, 4 after dedup
  Scores: [0.82, 0.75, 0.68, 0.61]
  Confidence: 0.72 > 0.6 → skip Stage 2
Stage 3: No contradictions → is_stale=false
Return: Top 5 results
```

**Example 2: Low confidence triggers expanded search**
```
Query: "What went wrong in the last deployment"
Stage 1: Only 1 weak match, score=0.35
  Confidence: 0.28 < 0.6 → enter Stage 2
Stage 2: Expanded search finds 3 related memories
  Merged Top 5: [0.58, 0.52, 0.45, 0.35]
Return: search_depth=2 results, caller aware this is expanded search
```

**Example 3: Retrieval-triggered reconsolidation**
```
Query: "What database does the project use"
Memory store: "Uses PostgreSQL" (encoded 6 months ago)
Current context: "We just completed the MySQL migration"
Stage 3: Contradiction detected → is_stale=true
  → Trigger encode update: "Uses MySQL" (migrated from PostgreSQL)
```