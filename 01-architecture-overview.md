# 阶段一：架构全貌

> 本文档对应学习路径第一阶段，目标是建立对 OpenViking 的整体认知框架。

---

## 一、OpenViking 解决的问题

传统 AI Agent 开发面临四大痛点：

| 问题 | 表现 |
|------|------|
| **上下文碎片化** | 记忆在代码里、资源在向量库里、工具分散各处 |
| **上下文超限** | 长对话超出大模型 context window，截断会丢失信息 |
| **检索像黑盒** | 传统 RAG 扁平存储，不知道为什么检索到这个结果 |
| **记忆不进化** | 只是简单记录对话，不能从经验中学习 |

OpenViking 的核心答案：**用"文件系统范式"统一管理所有上下文，用层级结构实现按需加载，用 Session 机制让记忆自动进化。**

---

## 二、三种上下文类型

OpenViking 把所有上下文抽象为三类，对应人类认知的三个维度：

```
┌──────────────────────────────────────────────────────┐
│  Resource（资源）                                      │
│  → 外部知识：API文档、代码库、产品手册                   │
│  → 由用户主动添加，内容基本静态                          │
│  → 存储路径：viking://resources/{project}/            │
├──────────────────────────────────────────────────────┤
│  Memory（记忆）← 本系列学习的重点                       │
│  → Agent 从对话中学习到的用户偏好和工作经验              │
│  → 由 Agent 自动提取，动态更新                          │
│  → 存储路径：viking://user/.../  或  viking://agent/... │
├──────────────────────────────────────────────────────┤
│  Skill（技能）                                         │
│  → Agent 可调用的能力（类似 MCP 工具）                  │
│  → 用户配置，运行时基本不变                              │
│  → 存储路径：viking://agent/skills/                   │
└──────────────────────────────────────────────────────┘
```

**记忆（Memory）详细分类：**

| 类别 | 归属 | 说明 | 可合并 | 存储路径 |
|------|------|------|--------|----------|
| `profile` | 用户 | 用户身份画像 | ✅ 追加合并 | `user/memories/profile.md` |
| `preferences` | 用户 | 偏好设置 | ✅ 追加合并 | `user/memories/preferences/` |
| `entities` | 用户 | 人物/项目/概念 | ✅ 追加合并 | `user/memories/entities/` |
| `events` | 用户 | 决策/里程碑记录 | ❌ 只追加 | `user/memories/events/` |
| `cases` | Agent | 具体问题+解决方案 | ❌ 只追加 | `agent/memories/cases/` |
| `patterns` | Agent | 可复用的流程/方法 | ✅ 可合并 | `agent/memories/patterns/` |
| `tools` | Agent | 工具使用统计 | ✅ Python累加 | `agent/memories/tools/` |
| `skills` | Agent | 技能执行记录 | ✅ Python累加 | `agent/memories/skills/` |

> **为什么分这么多类？** 不同类别的记忆有不同的"新鲜度"要求：
> - `events`（事件）不可被覆盖，历史就是历史，不该被修改
> - `profile`（用户画像）应该持续合并，越来越完整
> - `tools`（工具统计）用 Python 直接累加数值，不用 LLM，节省成本

---

## 三、L0/L1/L2 三层结构

这是 OpenViking **最重要的设计之一**，解决"Token 太贵"的核心问题。

```
viking://resources/my-project/docs/auth/
├── .abstract.md   ← L0：一句话（≈100 tokens）
├── .overview.md   ← L1：结构概览（≈2K tokens）
├── oauth.md       ← L2：完整内容（无限制）
├── jwt.md         ← L2
└── api-keys.md    ← L2
```

**三层的核心用途：**

| 层级 | Token 量 | 主要用途 | 由谁生成 |
|------|---------|----------|----------|
| **L0** | ~100 | 向量索引、快速相关性过滤 | LLM 自动生成 |
| **L1** | ~2000 | Agent 决策、内容导航（L1 里告诉你"想要详情，读哪个 L2"） | LLM 自动生成 |
| **L2** | 无限制 | 完整原始内容，按需加载 | 原始文件本身 |

**类比理解：**
> 就像在图书馆找书：先看书脊（L0），再翻目录（L1），真正要看才读正文（L2）。   
> 大多数检索只需要 L0+L1，节省了 90%+ 的 Token 消耗。

**L0/L1 由谁来写？**
- 添加资源时：`SemanticProcessor` 自底向上遍历目录，用 LLM 为每个目录生成 L0/L1
- 会话归档时：`SessionCompressor` 为历史对话生成 L0/L1 摘要

---

## 四、Viking URI 寻址体系

所有内容通过 `viking://` 统一寻址，就像 Linux 文件路径：

```
viking://{scope}/{path}
```

**完整目录结构：**

```
viking://
├── resources/                         ← 用户添加的外部知识
│   └── {project}/
│       ├── .abstract.md               ← L0
│       ├── .overview.md               ← L1
│       └── {具体文件...}              ← L2
│
├── user/
│   └── memories/                      ← 用户记忆
│       ├── profile.md                 ← 用户画像（单文件持续合并）
│       ├── preferences/               ← 偏好（每个主题一个文件）
│       ├── entities/                  ← 实体（每条独立文件）
│       └── events/                    ← 事件（每条独立文件）
│
├── agent/
│   ├── skills/                        ← 可调用的能力
│   └── memories/                      ← Agent 工作经验
│       ├── cases/
│       ├── patterns/
│       ├── tools/
│       └── skills/
│
└── session/{session_id}/             ← 当前会话（临时）
    ├── messages.jsonl                 ← 实时对话记录
    ├── history/archive_NNN/          ← 归档的历史对话
    └── tools/{tool_id}/tool.json     ← 工具调用记录
```

**为什么用 URI 范式？**

Agent 可以通过确定性路径找到信息，而不只靠语义相似：
```python
# 确定性寻址（精准）
client.read("viking://user/memories/profile.md")

# 语义搜索（模糊，但覆盖面广）
client.find("用户界面偏好", target_uri="viking://user/memories/")
```

---

## 五、系统整体数据流

```
                    ┌─────────────────────────────────┐
                    │           两条数据流              │
                    └─────────────────────────────────┘

【写入 - 会话提交】
用户对话
  └→ session.add_message()   ← 实时追加到 messages.jsonl
  └→ session.commit()         ← 触发以下流程：
       ├─ 1. 归档当前对话
       │      └→ history/archive_NNN/（含 L0/L1 摘要）
       ├─ 2. LLM 提取长期记忆（8个类别）
       │      └→ user/memories/ 或 agent/memories/
       ├─ 3. 向量化（存入向量库，用于检索）
       └─ 4. 更新 active_count（记忆热度）

【写入 - 主动添加资源】
用户调用 add_resource(URL/文件)
  └→ Parser 解析内容
  └→ 自底向上生成 L0/L1（LLM）
  └→ 向量化

【读取 - 检索】
查询 → 意图分析 → 层级递归检索 → 热度加权 → 返回结果
  └→ 具体机制见阶段三
```

---

## 六、系统模块职责速查

| 模块 | 核心职责 | 关键类/方法 |
|------|----------|------------|
| **Client** | 对外统一入口 | `OpenViking`, `SyncHTTPClient` |
| **Session** | 会话生命周期管理 | `Session.commit()` |
| **Compressor** | 记忆提取协调（分类路由） | `SessionCompressor.extract_long_term_memories()` |
| **Retrieve** | 意图分析 + 层级检索 | `HierarchicalRetriever.retrieve()` |
| **Parse** | 文档解析（PDF/MD/HTML → L0/L1/L2） | `SemanticProcessor` |
| **Storage** | 虚拟文件系统 + 向量索引 | `VikingFS`, `VikingVectorIndexBackend` |

---

## 七、阶段一 自测题

读完本文档后，尝试回答以下问题（不看答案）：

1. `viking://user/memories/` 和 `viking://agent/memories/` 各存什么？有什么区别？
2. `.abstract.md` 和 `.overview.md` 各有多少 Token？各用于什么场景？
3. 调用 `session.commit()` 之后，系统会做哪几件事情？
4. `events`（事件记忆）为什么不支持合并，而 `profile`（用户画像）支持？
5. 为什么用文件系统范式，而不是把所有内容全部塞进向量库？

---

## 下一步

阶段一理解后，进入 **[阶段二：长期记忆写入流程](./02-memory-write-flow.md)**，深入源码追踪一条记忆从对话到落盘的完整路径。
