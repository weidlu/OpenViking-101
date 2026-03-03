# 阶段二：长期记忆写入流程（源码精读）

> 本文档是整个学习系列的**核心**，完整追踪一条记忆从会话对话到最终落盘的全路径。

---

## 总览：记忆写入的完整链路

```
session.commit()
    │
    ├─ Step 1: 归档当前对话（archive）
    │     └─ session.py → _write_archive()
    │
    ├─ Step 2: 调用记忆提取
    │     └─ compressor.py → extract_long_term_memories()
    │           │
    │           ├─ 2a. LLM 提取候选记忆
    │           │     └─ memory_extractor.py → extract()
    │           │
    │           ├─ 2b. 按类别路由处理
    │           │     ├─ PROFILE → 直接合并到 profile.md
    │           │     ├─ TOOLS/SKILLS → Python 累加统计数据
    │           │     └─ 其他 → 去重判断（deduplicator）
    │           │
    │           └─ 2c. 写入 VikingFS + 向量化
    │
    └─ Step 3: 更新热度（active_count）
```

---

## Step 1：Session 归档（session.py）

**源码位置：** `openviking/session/session.py` → `commit()` 方法（约第221行）

```python
def commit(self):
    # 1. 递增归档编号
    self._compression.compression_index += 1
    messages_to_archive = self._messages.copy()

    # 2. 用 LLM 生成本轮对话的摘要（L0 + L1）
    summary = self._generate_archive_summary(messages_to_archive)

    # 3. 写入归档目录
    self._write_archive(
        index=self._compression.compression_index,
        messages=messages_to_archive,
        abstract=archive_abstract,   # L0
        overview=archive_overview,   # L1
    )

    # 4. 清空当前会话消息（归档后不再持有）
    self._messages.clear()

    # 5. 触发长期记忆提取 ← 核心！
    memories = run_async(
        self._session_compressor.extract_long_term_memories(...)
    )
```

**归档目录结构：**
```
viking://session/{session_id}/
├── messages.jsonl            ← 当前对话（清空后为空）
├── history/
│   ├── archive_001/
│   │   ├── messages.jsonl    ← 这轮完整对话
│   │   ├── .abstract.md      ← L0：一句话摘要
│   │   └── .overview.md      ← L1：结构化摘要（LLM生成）
│   └── archive_002/
└── tools/{tool_id}/tool.json ← 工具调用详情
```

**摘要格式（LLM 生成的 L1 结构）：**
```markdown
# 会话摘要

**一句话概述**: [主题]: [意图] | [结果] | [状态]

## Analysis
- 关键步骤 1
- 关键步骤 2

## Primary Request and Intent
用户的核心目标

## Key Concepts
涉及的关键技术概念

## Pending Tasks
未完成的任务
```

---

## Step 2a：LLM 提取候选记忆（memory_extractor.py）

**源码位置：** `openviking/session/memory_extractor.py` → `extract()` 方法（约第229行）

### 候选记忆数据结构

```python
@dataclass
class CandidateMemory:
    category: MemoryCategory   # 8个类别之一
    abstract: str              # L0：一句话摘要
    overview: str              # L1：中等详细度
    content: str               # L2：完整内容（Markdown）
    source_session: str        # 来源会话ID
    user: str
    language: str              # 自动检测（zh-CN / en / ja...）
```

### LLM 提取流程

```python
async def extract(self, context, user, session_id):
    # 1. 格式化所有消息（含工具调用）
    formatted_messages = 格式化([user消息, assistant消息, 工具调用...])

    # 2. 检测用户语言（只看 user 消息内容）
    output_language = self._detect_output_language(messages)

    # 3. 调用 LLM（Prompt: compression.memory_extraction）
    response = await vlm.get_completion_async(prompt)

    # 4. 解析 JSON 返回
    data = parse_json_from_response(response)

    # 5. 构造 CandidateMemory 列表
    for mem in data["memories"]:
        category = MemoryCategory(mem["category"])
        ...
```

**关键设计 - 语言检测只看用户消息：**
```python
def _detect_output_language(self, messages):
    # 只取 role=="user" 的消息内容
    # 不用 assistant 的文本，避免偏差
    user_text = 合并(m.content for m in messages if m.role == "user")
    # 检查 CJK 字符 / 韩文 / 俄文 / 阿拉伯文
    # 返回 "zh-CN" / "en" / "ja" / "ko" 等
```

**LLM Prompt 模板：**
- 文件路径：`openviking/prompts/` 目录下的 `compression.memory_extraction`
- 告诉 LLM：分析对话，按8个类别分类，每条记忆给出 abstract/overview/content

---

## Step 2b：分类路由（compressor.py）

**源码位置：** `openviking/session/compressor.py` → `extract_long_term_memories()` 方法

### 三条不同路由

```python
for candidate in candidates:

    # 路由1：PROFILE → 直接合并（不去重，总是 merge）
    if candidate.category == MemoryCategory.PROFILE:
        memory = await extractor.create_memory(candidate, ...)
        await self._index_memory(memory)
        continue

    # 路由2：TOOLS / SKILLS → Python 累加统计
    if candidate.category in {TOOLS, SKILLS}:
        if skill_name:
            memory = await extractor._merge_skill_memory(skill_name, ...)
        elif tool_name:
            memory = await extractor._merge_tool_memory(tool_name, ...)
        await self._index_memory(memory)
        continue

    # 路由3：其他类别 → 先去重，再决策
    result = await deduplicator.deduplicate(candidate)
    # 执行 CREATE / MERGE / DELETE ...
```

### 为什么 TOOLS 用 Python 累加，不用 LLM？

因为工具统计是纯数值：调用次数、成功率、平均耗时。用 LLM 做加法既慢又多余。

```python
# Python 直接累加，不调用 LLM
merged_stats = {
    "total_calls": old["total_calls"] + new["total_calls"],
    "success_count": old["success_count"] + new["success_count"],
    "total_time_ms": old["total_time_ms"] + new["total_time_ms"],
    ...
}
```

生成的工具记忆文件（`viking://agent/.../memories/tools/{tool_name}.md`）内容：
```markdown
## 工具信息
- **名称**: search_web

## 调用统计
- **总调用次数**: 23
- **成功率**: 87.0%（20 成功，3 失败）
- **平均耗时**: 1234.567ms
- **平均Token**: 512

（这里是 LLM 提取的定性描述内容）
```

---

## Step 2b：去重决策（memory_deduplicator.py）

**源码位置：** `openviking/session/memory_deduplicator.py`

### 去重流程

```
新候选记忆
    │
    ├─ 向量搜索：在同类别的已有记忆中找相似的
    │
    ├─ 找到相似记忆？
    │     ├─ 是 → 将 {已有记忆摘要 + 新记忆摘要} 送给 LLM 判断
    │     │         → LLM 返回决策：
    │     │               CREATE  → 内容不同，创建新的
    │     │               MERGE   → 有重叠，合并到现有
    │     │               DELETE  → 旧的过期了，删旧建新
    │     │               SKIP    → 完全重复，跳过
    │     │
    │     └─ 否 → 直接 CREATE
```

### 哪些类别支持 MERGE？

```python
# 可合并（新+旧内容有增量价值）
MERGE_SUPPORTED_CATEGORIES = {
    PREFERENCES,  # 偏好：可以叠加
    ENTITIES,     # 实体：可以补充信息
    PATTERNS,     # 模式：可以完善方法
}

# 不支持 MERGE（历史事实不能被修改）
# EVENTS（事件记录）→ 只能 CREATE 新的或 DELETE 旧的
# CASES（案例）→ 每个案例独立存在
```

---

## Step 2c：写入 VikingFS + 向量化

**源码位置：** `openviking/session/memory_extractor.py` → `create_memory()` 方法

```python
async def create_memory(self, candidate, user, session_id, ctx):
    # 1. 确定写入路径
    # PROFILE → viking://user/{space}/memories/profile.md（单文件）
    # 其他    → viking://user/{space}/memories/{category}/{id}.md

    memory_uri = f"{parent_uri}/mem_{uuid4()}.md"

    # 2. 写入内容（L2 完整内容）
    await viking_fs.write_file(memory_uri, candidate.content, ctx=ctx)

    # 3. 构造 Context 对象（含 L0 摘要，用于向量化）
    memory = Context(
        uri=memory_uri,
        abstract=candidate.abstract,  # L0：用于向量索引
        context_type="memory",
        category=candidate.category.value,
        ...
    )
    memory.set_vectorize(Vectorize(text=candidate.content))

    # 4. 这个 memory 对象会被 compressor 送队列等待向量化
    return memory
```

### PROFILE 的特殊处理（合并写入）

```python
async def _append_to_profile(self, candidate, viking_fs, ctx):
    uri = "viking://user/{space}/memories/profile.md"

    existing = await viking_fs.read_file(uri)

    if not existing:
        # 首次：直接写入
        await viking_fs.write_file(uri, candidate.content)
    else:
        # 已有内容：用 LLM 合并（Prompt: compression.memory_merge_bundle）
        payload = await self._merge_memory_bundle(
            existing_content=existing,
            new_content=candidate.content,
            category="profile",
        )
        await viking_fs.write_file(uri, payload.content)
```

**合并 Prompt（`compression.memory_merge_bundle`）：**
- 输入：已有内容（L0/L1/L2）+ 新内容（L0/L1/L2）
- 输出：合并后的（L0/L1/L2）+ 决策原因
- LLM 返回 JSON：`{"abstract": ..., "overview": ..., "content": ..., "decision": "merge", "reason": ...}`

---

## Step 3：热度更新（active_count）

`commit()` 结束时，更新这次会话中被"引用使用"过的记忆的热度：

```python
def _update_active_counts(self):
    # 收集 session.used() 记录的所有 URI
    uris = [usage.uri for usage in self._usage_records]

    # 批量 +1 active_count
    await self._vikingdb_manager.increment_active_count(ctx, uris)
```

`active_count` 会在检索时作为排序权重，让"被频繁引用的记忆"在下次检索时排名更靠前（详见阶段三）。

---

## 完整流程图（一图总结）

```
用户对话
   ↓
session.add_message()     → messages.jsonl（实时追加）
session.used(uri=...)     → 记录哪些记忆/技能被引用
   ↓
session.commit()
   │
   ├─ [归档] messages → history/archive_NNN/
   │                    + LLM 生成 L0/L1 摘要
   │
   ├─ [提取] compressor.extract_long_term_memories()
   │     │
   │     ├─ LLM 分析对话 → CandidateMemory[] （8类）
   │     │
   │     ├─ PROFILE → _append_to_profile()
   │     │             └─ LLM 合并新旧内容 → 覆盖写入 profile.md
   │     │
   │     ├─ TOOLS/SKILLS → _merge_tool_memory()
   │     │                  └─ Python 累加统计 → 覆盖写入 {tool}.md
   │     │
   │     └─ 其他 → deduplicator.deduplicate()
   │               ├─ 向量搜索找相似记忆
   │               ├─ LLM 判断 CREATE/MERGE/DELETE/SKIP
   │               └─ 执行动作 → 写入 {id}.md
   │
   ├─ [向量化] 所有新记忆 → 入队 embedding → 建索引
   │
   └─ [热度] 更新被引用的记忆的 active_count
```

---

## 关键源码文件

| 文件 | 包含内容 |
|------|----------|
| `openviking/session/session.py` | `commit()` 触发入口，归档逻辑 |
| `openviking/session/compressor.py` | 分类路由，协调提取和去重 |
| `openviking/session/memory_extractor.py` | LLM 提取，写入 VikingFS，PROFILE/TOOLS 特殊合并 |
| `openviking/session/memory_deduplicator.py` | 向量搜索 + LLM 去重决策 |

---

## 阶段二 自测题

1. `commit()` 会调用 LLM 几次？（归档摘要 1 次 + 记忆提取 1 次 + 去重 N 次 + 可能的合并）
2. 为什么 `tools` 类别的记忆合并不需要 LLM？
3. 一条 `preferences` 记忆，发现跟现有记忆相似，会走哪条代码路径？
4. `profile.md` 和 `preferences/{id}.md` 的区别在哪里？
5. `active_count` 在哪里被加一，在检索时起什么作用？

---

## 下一步

→ **[阶段三：长期记忆读取流程](./03-memory-retrieval.md)**  
了解层级递归检索算法如何在数百条记忆中精准找到你需要的那几条。
