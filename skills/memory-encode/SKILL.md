---
name: memory-encode
description: Contradiction-aware memory writing — classify, detect conflicts, resolve, and write with audit trail
version: 1.0.0
author: fuxiangting
tags: [memory, encode, conflict-detection, contradiction, cognitive]
---

# memory-encode

## 中文

### 何时调用
当Agent需要写入新记忆时调用。典型场景：
- 用户表达了偏好、事实或工作流程
- Agent从对话中提取了值得长期保留的信息
- 需要更新已有记忆（而非简单追加）
- 对话中出现了与已知信息可能矛盾的新信息

### 核心原则
记忆写入不是简单的存储操作——每次写入都应该检查是否与已有记忆矛盾。无冲突检测的写入会导致矛盾信念在记忆库中并存，随时间推移产生不可预测的行为偏差。

### 操作流程

**Step 1: 分类（Classify）**
将内容分为四种类型，每种类型有不同的生命周期策略：
- `fact`：客观事实（"项目使用PostgreSQL"）— 默认重要性0.7，半衰期30天
- `preference`：用户偏好（"偏好简洁回答"）— 默认重要性0.8，半衰期60天
- `procedure`：操作流程（"部署步骤：build→test→push"）— 默认重要性0.6，半衰期15天
- `context`：临时状态（"正在调试认证模块"）— 默认重要性0.3，半衰期3天
同时提取1-5个语义标签。

**Step 2: 冲突候选检索**
- 向量相似度搜索Top-5语义相关记忆
- FTS5关键词搜索Top-5精确匹配
- 合并去重，排除已归档的记忆

**Step 3: 冲突检测**
对每个候选，判断是否存在冲突：
- `explicit_conflict`：直接逻辑矛盾（"使用PostgreSQL" vs "使用MySQL"）
- `implicit_conflict`：语境不一致（"Rust项目" vs "Go后端服务"——需要推理才能发现的矛盾）
- `no_conflict`：兼容或无关
置信度≥0.5时认为存在冲突。

**Step 4: 冲突解决**
- `newer_wins`：新信息取代旧信息（归档旧记忆并记录原因）
- `merge`：两者各有部分正确，合并内容
- `ambiguous`：无法判断，标记待用户确认
每次解决都写入ConflictResolution审计记录。

**Step 5: 写入**
- 计算重要性分数
- 生成向量嵌入
- 初始强度设为1.0
- 写入元数据存储 + 向量存储
- 返回EncodeResult

### 输出格式
```json
{
  "memory_id": "uuid",
  "status": "created | updated | merged",
  "conflicts": [
    {
      "existing_id": "uuid",
      "existing_content": "...",
      "conflict_type": "explicit | implicit",
      "confidence": 0.85,
      "resolution": {
        "strategy": "newer_wins | merge | ambiguous",
        "resolved_content": "...",
        "reasoning": "..."
      }
    }
  ],
  "memory_type": "fact | preference | procedure | context",
  "importance": 0.7
}
```

### 规则
1. **默认开启冲突检测** — `conflict_detection: true`，除非用户明确关闭
2. **自动解决需谨慎** — `auto_resolve: true`时仅处理`newer_wins`和`merge`，`ambiguous`情况必须标记待确认
3. **归档而非删除** — 冲突的旧记忆标记为`is_archived`，保留审计轨迹，不物理删除
4. **分类优先级** — 如果无法确定类型，优先标记为`context`（半衰期最短，宁可遗忘也不让错误分类长期存在）
5. **重要性上限** — 自动编码的重要性不超过0.9，0.9以上需用户显式指定

### 反模式
- **无冲突检测的批量写入** — 一次性灌入大量记忆跳过冲突检测，会导致矛盾累积
- **所有内容都标为fact** — 临时上下文不应获得长半衰期，否则记忆库会膨胀
- **忽略implicit conflict** — 逻辑上不矛盾但语境冲突的记忆最危险，因为不容易被注意到
- **解决冲突后不归档旧记忆** — 两个矛盾记忆同时存在于检索池，会随机召回

### 示例

**示例1：无冲突编码**
```
用户: "我下个项目打算用Rust"
Agent调用memory-encode:
  分类: fact, tags: ["rust", "project"], importance: 0.6
  冲突检测: 无相关记忆
  写入: status="created"
```

**示例2：显式冲突**
```
已有记忆: "项目数据库使用PostgreSQL"
新内容: "我们迁移到MySQL了"
冲突检测: explicit_conflict, confidence=0.95
解决: newer_wins — 归档旧记忆，写入新记忆
  status="updated", resolution记录保留
```

**示例3：隐式冲突 → 合并**
```
已有记忆: "用户偏好Python做数据分析"
新内容: "用户说R更适合做脚本"
冲突检测: implicit_conflict, confidence=0.6
解决: merge — "用户偏好Python做数据分析，R做脚本"
```

---

## English

### When to Invoke
Invoke when an Agent needs to write a new memory. Typical scenarios:
- User expressed a preference, fact, or workflow
- Agent extracted information worth long-term retention from conversation
- Need to update existing memory (not just append)
- New information may contradict what is already known

### Core Principle
Memory writing is not a simple storage operation — every write should check for contradictions with existing memories. Writes without conflict detection allow contradictory beliefs to coexist, causing unpredictable behavioral drift over time.

### Operation Pipeline

**Step 1: Classify**
Categorize content into four types, each with different lifecycle policies:
- `fact`: Objective statement ("Project uses PostgreSQL") — default importance 0.7, half-life 30 days
- `preference`: User's likes/dislikes ("Prefers concise answers") — default importance 0.8, half-life 60 days
- `procedure`: Steps/workflow ("Deploy: build→test→push") — default importance 0.6, half-life 15 days
- `context`: Temporary state ("Currently debugging auth module") — default importance 0.3, half-life 3 days
Also extract 1-5 semantic tags.

**Step 2: Conflict Candidate Retrieval**
- Vector similarity search for Top-5 semantically related memories
- FTS5 keyword search for Top-5 exact matches
- Merge and deduplicate, excluding archived memories

**Step 3: Conflict Detection**
For each candidate, determine if a conflict exists:
- `explicit_conflict`: Direct logical contradiction ("uses PostgreSQL" vs "uses MySQL")
- `implicit_conflict`: Contextual inconsistency ("Rust project" vs "Go backend service" — contradiction requiring inference)
- `no_conflict`: Compatible or unrelated
Conflict is recognized when confidence ≥ 0.5.

**Step 4: Conflict Resolution**
- `newer_wins`: New information supersedes old (archive old memory with reason)
- `merge`: Both contain partial truth, combine content
- `ambiguous`: Cannot determine, flag for user confirmation
Every resolution writes a ConflictResolution audit record.

**Step 5: Write**
- Compute importance score
- Generate vector embedding
- Set initial strength to 1.0
- Write to metadata store + vector store
- Return EncodeResult

### Output Format
```json
{
  "memory_id": "uuid",
  "status": "created | updated | merged",
  "conflicts": [
    {
      "existing_id": "uuid",
      "existing_content": "...",
      "conflict_type": "explicit | implicit",
      "confidence": 0.85,
      "resolution": {
        "strategy": "newer_wins | merge | ambiguous",
        "resolved_content": "...",
        "reasoning": "..."
      }
    }
  ],
  "memory_type": "fact | preference | procedure | context",
  "importance": 0.7
}
```

### Rules
1. **Conflict detection on by default** — `conflict_detection: true`, unless explicitly disabled by user
2. **Cautious auto-resolve** — When `auto_resolve: true`, only handle `newer_wins` and `merge`; `ambiguous` cases must be flagged for confirmation
3. **Archive, don't delete** — Conflicting old memories are marked `is_archived` with audit trail, not physically deleted
4. **Classification priority** — If type is uncertain, default to `context` (shortest half-life — better to forget than let misclassification persist)
5. **Importance cap** — Auto-encoded importance never exceeds 0.9; above 0.9 requires explicit user specification

### Anti-patterns
- **Batch writes without conflict detection** — Dumping memories in bulk while skipping conflict detection causes contradictions to accumulate
- **Marking everything as fact** — Temporary context should not get long half-lives, or the memory store will bloat
- **Ignoring implicit conflicts** — Logically non-contradictory but contextually conflicting memories are the most dangerous because they're hard to notice
- **Not archiving old memories after resolution** — Two contradictory memories in the retrieval pool causes random recall

### Examples

**Example 1: No-conflict encoding**
```
User: "My next project will use Rust"
Agent calls memory-encode:
  Classify: fact, tags: ["rust", "project"], importance: 0.6
  Conflict detection: no related memories
  Write: status="created"
```

**Example 2: Explicit conflict**
```
Existing memory: "Project database uses PostgreSQL"
New content: "We migrated to MySQL"
Conflict detection: explicit_conflict, confidence=0.95
Resolution: newer_wins — archive old memory, write new memory
  status="updated", resolution record preserved
```

**Example 3: Implicit conflict → merge**
```
Existing memory: "User prefers Python for data analysis"
New content: "User says R is better for scripting"
Conflict detection: implicit_conflict, confidence=0.6
Resolution: merge — "User prefers Python for data analysis, R for scripting"
```