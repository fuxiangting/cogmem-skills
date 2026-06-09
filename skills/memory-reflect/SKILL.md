---
name: memory-reflect
description: Memory-driven self-improvement — gap detection, contradiction clustering, skill extraction, and health reporting
version: 1.0.0
author: fuxiangting
tags: [memory, reflect, self-improvement, gap-detection, skill-extraction, health-report]
---

# memory-reflect

## 中文

### 何时调用
当Agent需要对记忆系统进行自我审视时调用。典型场景：
- 定期自检（建议每48小时运行一次）
- 用户反馈"你忘了"或"你记错了"
- 需要识别知识盲区并主动补救
- 从成功的任务执行中提取可复用技能
- 生成记忆系统健康报告用于调试

### 核心原则
记忆系统的价值不在于存了多少，而在于它知道自己不知道什么。Reflect是记忆系统的元认知能力——通过分析使用模式来发现盲区、提取技能、生成改进建议。

### 四个分析任务

#### 4.1 知识盲区检测（Gap Detection）
分析检索模式，找出Agent知识不足的领域：
- 找出strength < 0.3且access_count > 0的记忆（说明检索过但质量差）
- 按标签分组，统计每组的低置信度检索次数
- 计算紧迫度：urgency = min(1.0, total_low_conf / 20.0)
- 建议行动：
  - urgency > 0.7 → `ask_user`（直接问用户）
  - urgency > 0.4 → `observe_more`（继续观察）
  - urgency ≤ 0.4 → `search_external`（外部搜索）
- 最多返回Top 10盲区

输出：
```json
[
  {
    "topic": "deploy,docker",
    "low_confidence_recall_count": 15,
    "urgency": 0.75,
    "suggested_action": "ask_user"
  }
]
```

#### 4.2 矛盾聚类（Contradiction Clustering）
发现未解决或部分解决的冲突：
- 找出conflict_ids非空但resolution_history为空的记忆
- 如果某个主题有>2条冲突记忆，标记为"需要解决"
- 建议："关于[主题]的记忆存在多个版本，请确认哪个正确。"

#### 4.3 技能提取（Skill Extraction）
从成功的任务执行轨迹中提取可复用技能：
- 找出access_count ≥ 3且strength ≥ 0.5的procedure类型记忆
- 生成技能文档（Markdown格式），包含：
  - Trigger：何时激活此技能
  - Steps：编号的操作流程
  - Pitfalls：需要避免的问题
  - Verification：如何确认成功
- 存入Skill Store，按需加载（不注入每个prompt）

技能文档格式：
```markdown
# Skill: Deploy to Production
## Trigger
User asks to deploy the project
## Steps
1. Run test suite: `pytest tests/`
2. Build: `docker build -t myapp .`
3. Push: `docker push registry/myapp:latest`
4. Deploy: `kubectl rollout restart deployment/myapp`
## Pitfalls
- Always run tests first — skipping caused rollback on 2026-03-15
- Check disk space before build
## Verification
`kubectl get pods` should show new image version
```

#### 4.4 健康报告（Health Report）
生成记忆系统的全面诊断：

```json
{
  "total_memories": 150,
  "active_memories": 95,
  "dimmed_memories": 35,
  "compressed_memories": 20,
  "pinned_memories": 8,
  "unresolved_conflicts": 3,
  "knowledge_gaps": [...],
  "avg_strength": 0.67,
  "avg_importance": 0.58,
  "consolidation_runs": 42,
  "skills_extracted": 7,
  "decay_rate_7d": 0.18,
  "recommendations": [
    "3 unresolved conflicts detected. Run consolidation or manually review.",
    "More dimmed than active memories. Consider running forget to compress stale entries.",
    "Critical knowledge gaps in: deploy,docker. Ask user for clarification."
  ]
}
```

推荐规则：
- unresolved_conflicts > 5 → 建议运行consolidate或人工审查
- dimmed_count > active_count → 建议运行forget压缩过时条目
- 高紧迫度盲区存在 → 建议向用户确认

### 输出格式
完整的MemoryHealthReport（见4.4节）。

### 规则
1. **技能渐进式加载** — 技能索引始终可用，完整技能内容只在匹配时加载，不全量注入prompt
2. **盲区检测不依赖外部知识** — 仅基于内部检索模式分析，不需要联网
3. **建议必须可操作** — 每条recommendation都应包含具体行动，不是泛泛而谈
4. **技能提取需要3次以上验证** — access_count≥3确保这不是一次性操作
5. **健康报告包含衰减率** — decay_rate_7d反映7天内平均strength损失，是记忆库健康的核心指标

### 反模式
- **把所有技能注入prompt** — 技能应该是按需加载，不是每次对话都带上全部技能文档
- **忽视低紧迫度盲区** — urgency低不代表不重要，可能是"还没频繁遇到但遇到了就很麻烦"的领域
- **健康报告只看总量** — total_memories多不代表好，关键是active占比和avg_strength
- **技能提取过于激进** — 1次成功的任务执行不足以提取技能，至少需要3次重复验证

### 示例

**示例1：知识盲区检测**
```
分析发现:
  "deploy"标签: 8条记忆strength<0.3且被访问过
  urgency = 8/20 = 0.4 → observe_more
  "auth"标签: 12条记忆strength<0.3且被访问过
  urgency = 12/20 = 0.6 → observe_more (接近ask_user)
  "database"标签: 15条记忆strength<0.3且被访问过
  urgency = 15/20 = 0.75 → ask_user
建议: "Critical knowledge gaps in: database. Ask user for clarification."
```

**示例2：技能提取**
```
procedure记忆: "部署流程：先跑测试→构建Docker→推送→kubectl rollout"
  access_count=6, strength=0.8
提取为技能:
  Trigger: "User asks to deploy the project"
  Steps: 1. pytest 2. docker build 3. docker push 4. kubectl rollout
  Pitfalls: "Always run tests first"
  Verification: "kubectl get pods shows new version"
```

**示例3：健康报告触发改进**
```
报告: dimmed=60, active=45, unresolved_conflicts=8
推荐:
  1. "8 unresolved conflicts. Run consolidation."
  2. "More dimmed than active. Run forget to compress stale entries."
执行consolidate + forget后:
  下次报告: dimmed=25, active=50, unresolved_conflicts=1 → 健康改善
```

---

## English

### When to Invoke
Invoke when an Agent needs to perform self-examination of its memory system. Typical scenarios:
- Periodic self-check (recommended every 48 hours)
- User feedback like "you forgot" or "you got it wrong"
- Need to identify knowledge gaps and proactively address them
- Extracting reusable skills from successful task executions
- Generating memory system health reports for debugging

### Core Principle
A memory system's value is not in how much it stores, but in knowing what it doesn't know. Reflect is the memory system's metacognitive capability — analyzing usage patterns to discover gaps, extract skills, and generate improvement recommendations.

### Four Analysis Tasks

#### 4.1 Gap Detection
Analyze retrieval patterns to find areas where the Agent lacks knowledge:
- Find memories with strength < 0.3 and access_count > 0 (recalled but poor quality)
- Group by tags, count low-confidence recalls per group
- Calculate urgency: urgency = min(1.0, total_low_conf / 20.0)
- Suggested action:
  - urgency > 0.7 → `ask_user` (ask user directly)
  - urgency > 0.4 → `observe_more` (continue observing)
  - urgency ≤ 0.4 → `search_external` (external search)
- Return Top 10 gaps maximum

Output:
```json
[
  {
    "topic": "deploy,docker",
    "low_confidence_recall_count": 15,
    "urgency": 0.75,
    "suggested_action": "ask_user"
  }
]
```

#### 4.2 Contradiction Clustering
Find unresolved or partially-resolved conflicts:
- Find memories with non-empty conflict_ids but empty resolution_history
- If a topic has > 2 conflicting entries, flag as "needs resolution"
- Suggest: "Memories about [topic] have multiple versions. Please confirm which is correct."

#### 4.3 Skill Extraction
Extract reusable skills from successful task execution trajectories:
- Find procedure-type memories with access_count ≥ 3 and strength ≥ 0.5
- Generate skill document (Markdown format) with:
  - Trigger: When to activate this skill
  - Steps: Numbered procedure
  - Pitfalls: What to avoid
  - Verification: How to confirm success
- Store in Skill Store, loaded on-demand (not injected into every prompt)

Skill document format:
```markdown
# Skill: Deploy to Production
## Trigger
User asks to deploy the project
## Steps
1. Run test suite: `pytest tests/`
2. Build: `docker build -t myapp .`
3. Push: `docker push registry/myapp:latest`
4. Deploy: `kubectl rollout restart deployment/myapp`
## Pitfalls
- Always run tests first — skipping caused rollback on 2026-03-15
- Check disk space before build
## Verification
`kubectl get pods` should show new image version
```

#### 4.4 Health Report
Generate a comprehensive diagnostic of the memory system:

```json
{
  "total_memories": 150,
  "active_memories": 95,
  "dimmed_memories": 35,
  "compressed_memories": 20,
  "pinned_memories": 8,
  "unresolved_conflicts": 3,
  "knowledge_gaps": [...],
  "avg_strength": 0.67,
  "avg_importance": 0.58,
  "consolidation_runs": 42,
  "skills_extracted": 7,
  "decay_rate_7d": 0.18,
  "recommendations": [
    "3 unresolved conflicts detected. Run consolidation or manually review.",
    "More dimmed than active memories. Consider running forget to compress stale entries.",
    "Critical knowledge gaps in: deploy,docker. Ask user for clarification."
  ]
}
```

Recommendation rules:
- unresolved_conflicts > 5 → suggest running consolidate or manual review
- dimmed_count > active_count → suggest running forget to compress stale entries
- High-urgency gaps exist → suggest asking user for clarification

### Output Format
Full MemoryHealthReport (see section 4.4).

### Rules
1. **Progressive skill loading** — Skill index is always available; full skill content loaded only on match, not bulk-injected into every prompt
2. **Gap detection doesn't require external knowledge** — Based solely on internal retrieval pattern analysis, no internet needed
3. **Recommendations must be actionable** — Each recommendation should include specific actions, not vague statements
4. **Skill extraction requires 3+ verifications** — access_count ≥ 3 ensures this isn't a one-off operation
5. **Health report includes decay rate** — decay_rate_7d reflects average strength loss over 7 days; the core metric of memory store health

### Anti-patterns
- **Injecting all skills into every prompt** — Skills should be loaded on-demand, not appended to every conversation
- **Ignoring low-urgency gaps** — Low urgency doesn't mean unimportant; it may be an area that's rare but critical when encountered
- **Health report looking at totals only** — High total_memories doesn't mean good; the key metrics are active ratio and avg_strength
- **Overly aggressive skill extraction** — One successful task execution isn't enough to extract a skill; minimum 3 repeated verifications required

### Examples

**Example 1: Gap detection**
```
Analysis finds:
  "deploy" tag: 8 memories with strength<0.3 and accessed
  urgency = 8/20 = 0.4 → observe_more
  "auth" tag: 12 memories with strength<0.3 and accessed
  urgency = 12/20 = 0.6 → observe_more (approaching ask_user)
  "database" tag: 15 memories with strength<0.3 and accessed
  urgency = 15/20 = 0.75 → ask_user
Recommendation: "Critical knowledge gaps in: database. Ask user for clarification."
```

**Example 2: Skill extraction**
```
Procedure memory: "Deploy flow: run tests→build Docker→push→kubectl rollout"
  access_count=6, strength=0.8
Extracted as skill:
  Trigger: "User asks to deploy the project"
  Steps: 1. pytest 2. docker build 3. docker push 4. kubectl rollout
  Pitfalls: "Always run tests first"
  Verification: "kubectl get pods shows new version"
```

**Example 3: Health report triggers improvement**
```
Report: dimmed=60, active=45, unresolved_conflicts=8
Recommendations:
  1. "8 unresolved conflicts. Run consolidation."
  2. "More dimmed than active. Run forget to compress stale entries."
After running consolidate + forget:
  Next report: dimmed=25, active=50, unresolved_conflicts=1 → Health improved
```