# 阶段三：长期记忆读取流程（层级检索）

> 本文档讲解 OpenViking 如何从大量记忆和资源中精准检索出 Agent 当前需要的内容。

---

## 为什么不用普通的向量检索？

普通 RAG 的问题：**把所有内容扔进一个大向量库，全量 Top-K 检索**。
- 数据量大时，噪声多、准确率低
- 没有全局视图，不知道信息在哪个"位置"

OpenViking 的思路：**先锁定目录（范围），再精细搜索内容**。  
类比：找书不是在整个图书馆乱找，而是先确定楼层 → 书架 → 再找具体书。

---

## 检索入口（hierarchical_retriever.py）

**源码位置：** `openviking/retrieve/hierarchical_retriever.py` → `retrieve()` 方法

```python
async def retrieve(self, query, ctx, limit=5):
    # Step 1: 确定起始根目录
    root_uris = self._get_root_uris_for_type(query.context_type, ctx)
    # 例如：["viking://user/{uid}/memories", "viking://agent/{aid}/memories"]

    # Step 2: 全局向量搜索（找最相关的顶层目录）
    global_results = await self._global_vector_search(...)
    # 取前 GLOBAL_SEARCH_TOPK=3 个目录

    # Step 3: 合并起始点（根目录 + 全局搜索结果）
    starting_points = self._merge_starting_points(query, root_uris, global_results)

    # Step 4: 层级递归搜索（核心！）
    candidates = await self._recursive_search(
        starting_points=starting_points,
        limit=limit,
        ...
    )

    # Step 5: 热度加权 + 转换结果
    matched = await self._convert_to_matched_contexts(candidates, ctx)
    return QueryResult(matched_contexts=matched[:limit])
```

---

## 核心：层级递归搜索（_recursive_search）

这是整个检索机制的关键算法，使用**优先队列（最大堆）**实现高分优先探索：

```python
async def _recursive_search(self, starting_points, limit, ...):
    dir_queue = []   # 优先队列（按分数从高到低）
    collected = {}   # 收集到的候选结果（uri → 数据）
    visited = set()  # 已访问目录

    # 初始化：把起始目录入队
    for uri, score in starting_points:
        heapq.heappush(dir_queue, (-score, uri))

    while dir_queue:
        score, current_uri = heapq.heappop(dir_queue)

        # 在当前目录下做向量搜索
        results = await vector_store.search_children_in_tenant(
            parent_uri=current_uri, ...
        )

        for result in results:
            # 分数传播：子节点最终分 = α×子节点分 + (1-α)×父目录分
            final_score = alpha * child_score + (1 - alpha) * parent_score

            if final_score > threshold:
                collected[uri] = result

            # 如果是目录节点（L0/L1），继续入队递归
            if result["level"] != 2:  # L2 是叶子，不递归
                heapq.heappush(dir_queue, (-final_score, uri))

        # 收敛检测：topK 连续3轮不变 → 提前退出
        if topk_unchanged_for_3_rounds:
            break

    return sorted(collected, by=final_score)[:limit]
```

### 关键参数

| 参数 | 值 | 含义 |
|------|-----|------|
| `SCORE_PROPAGATION_ALPHA` | 0.5 | 父子分数各占 50% |
| `GLOBAL_SEARCH_TOPK` | 3 | 全局搜索取前 3 个目录作为起点 |
| `MAX_CONVERGENCE_ROUNDS` | 3 | topK 连续3轮不变则提前停止 |
| `HOTNESS_ALPHA` | 0.2 | 热度分数占最终分 20% |

### 分数传播的意义

```
                                              viking://user/memories/
                                               score = 0.7（全局搜索得到）
                                                     │
                     ┌───────────────────────────────┤
                     │                               │
        preferences/（score=0.6）         entities/（score=0.3）
   父分=0.7  子分=0.6                  父分=0.7  子分=0.3
   最终分 = 0.5×0.6 + 0.5×0.7 = 0.65   最终分 = 0.5×0.3 + 0.5×0.7 = 0.5
```

父目录的高分会"传导"一部分给子节点，避免深层节点因「分数衰减」而被过滤掉。

---

## 热度加权（active_count）

检索结果排序时，加入"热度"因子：

```python
# session.py：记录被引用的记忆
session.used(contexts=["viking://user/memories/preferences/coding.md"])

# commit() 时：该 URI 的 active_count += 1

# 检索时（hierarchical_retriever.py）：
semantic_score = result["_final_score"]  # 语义相似度

h_score = hotness_score(
    active_count=result["active_count"],  # 被引用次数
    updated_at=result["updated_at"],      # 最近更新时间
)

# 最终分 = 80% 语义分 + 20% 热度分
final_score = (1 - HOTNESS_ALPHA) * semantic_score + HOTNESS_ALPHA * h_score
```

**效果：** 被 Agent 频繁使用的记忆，下次检索会排名更靠前，实现"越用越准"。

---

## 意图分析（intent_analyzer.py）

在检索前，先分析查询意图，可以生成多个子查询，提高检索覆盖面：

**源码位置：** `openviking/retrieve/intent_analyzer.py`

```python
# 例如查询："帮我写一个 Python 装饰器"
# 意图分析后可能生成多个 TypedQuery：
# - query="Python 装饰器用法"，context_type=RESOURCE
# - query="用户Python编码习惯"，context_type=MEMORY
# - query="代码生成技能"，context_type=SKILL
```

多个查询分别检索，结果聚合，实现跨类型的全面上下文召回。

---

## 检索结果中的关联关系

检索到一条记忆后，还会查找它的**关联资源**（在 commit() 时建立的 relations）：

```python
async def _convert_to_matched_contexts(self, candidates, ctx):
    for candidate in candidates:
        # 读取该记忆关联的其他 URI
        related_uris = await viking_fs.get_relations(candidate["uri"], ctx)

        # 读取关联资源的 L0 摘要
        related_abstracts = await viking_fs.read_batch(related_uris[:5], level="l0")

        relations = [RelatedContext(uri=uri, abstract=abstract) ...]

        result.append(MatchedContext(
            uri=...,
            score=final_score,
            relations=relations,   # 相关资源列表
        ))
```

**关联关系的建立：** 在 `compressor.py` 的 `_create_relations()` 中，提取记忆后会建立：
- 记忆 → 本次对话引用的资源（双向）
- 记忆 → 本次调用的技能（双向）

---

## 完整检索流程图

```
client.find("用户喜欢哪种代码风格")
     │
     ├─ [意图分析] → 生成多个 TypedQuery
     │     └─ "用户代码偏好"（MEMORY类型）
     │
     └─ HierarchicalRetriever.retrieve()
           │
           ├─ 根目录：viking://user/{uid}/memories
           │          viking://agent/{aid}/memories
           │
           ├─ 全局搜索：找最相关的 3 个目录
           │     └─ preferences/（score=0.85）← 最高分！
           │
           └─ 递归搜索：
                 │
                 ├─ 进入 preferences/
                 │     └─ 搜索子节点
                 │           ├─ coding.md（score=0.92）← 命中！
                 │           └─ ui_design.md（score=0.45）← 低分，pass
                 │
                 ├─ 分数传播：coding.md 最终分 = 0.5×0.92 + 0.5×0.85 = 0.885
                 │
                 ├─ 热度加权：coding.md active_count=12
                 │     最终分 = 0.8×0.885 + 0.2×hotness(12) = ~0.92
                 │
                 └─ 返回：[coding.md, ...]
                           + 关联资源（这条记忆对应的项目文档）
```

---

## 关键源码文件

| 文件 | 包含内容 |
|------|----------|
| `openviking/retrieve/hierarchical_retriever.py` | 层级递归检索算法，分数传播，热度加权 |
| `openviking/retrieve/intent_analyzer.py` | 查询意图分析，多子查询生成 |
| `openviking/retrieve/memory_lifecycle.py` | `hotness_score()` 热度计算公式 |

---

## 阶段三 自测题

1. 为什么说层级检索比普通全量向量检索效果更好？
2. 分数传播公式 `α×child + (1-α)×parent`，如果 α=0.5，父目录分=0.8，子节点分=0.2，最终分是多少？
3. `active_count` 在哪里被增加？在检索时权重是多少（`HOTNESS_ALPHA`）？
4. 一条记忆和哪些资源建立了"关联关系"（relations）？这个关系是什么时候建立的？
5. 收敛检测是什么，为什么需要它？

---

## 下一步

→ **[阶段四：存储层 VikingFS](./04-storage-layer.md)**  
了解 `viking://` URI 背后的实际存储机制：文件内容与向量索引如何分离存储。
