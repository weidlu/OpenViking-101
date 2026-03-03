# OpenViking 学习笔记

> 本目录是针对 OpenViking 项目的系统性学习笔记，重点聚焦于 **AI 长期记忆的实现机制**。

## 学习路径

| 阶段 | 主题 | 文件 | 状态 |
|------|------|------|------|
| 阶段一 | 架构全貌 | [01-architecture-overview.md](./01-architecture-overview.md) | ✅ |
| 阶段二 | 长期记忆写入流程 | [02-memory-write-flow.md](./02-memory-write-flow.md) | 🚧 |
| 阶段三 | 长期记忆读取流程 | [03-memory-retrieval.md](./03-memory-retrieval.md) | 🚧 |
| 阶段四 | 存储层 VikingFS | [04-storage-layer.md](./04-storage-layer.md) | 🚧 |

## 核心结论（精华速查）

OpenViking 的长期记忆机制本质上是：

> **用 LLM 蒸馏 + 文件系统范式 + 层级检索** 来实现 AI 的长期记忆。

1. **会话 commit** → 用 LLM 从对话中提取结构化记忆（8个类别）
2. **去重决策** → 新记忆与旧记忆比较，决定 CREATE / MERGE / DELETE
3. **层级检索** → 不是全量扫描，而是递归锁定目录、精细搜索子节点
4. **热度权重** → 被使用越多的记忆，下次检索排名越靠前

## 关键源码文件

```
openviking/
├── session/
│   ├── session.py              # commit() 触发点
│   ├── compressor.py           # 记忆提取协调
│   ├── memory_extractor.py     # LLM提取 + 写入
│   └── memory_deduplicator.py  # 去重决策
├── retrieve/
│   ├── hierarchical_retriever.py  # 层级递归检索
│   └── intent_analyzer.py         # 意图分析
└── core/
    └── context.py              # Context 数据模型
```
