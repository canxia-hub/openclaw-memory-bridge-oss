# LanceDB Episode-like 摘要格式规范

> **文档版本**: v1.0  
> **创建时间**: 2026-03-23  
> **作者**: 小千  
> **范围**: 阶段 2 桥接增强中，candidate 样本到现有 LanceDB 的 episode-like 摘要规范

---

## 1. 目标

本规范用于解决一个实际问题：

> 现有 LanceDB 长期记忆层没有原生 `episode` 表结构，但我们又需要承接“任务经验”这种比单条 fact 更丰富的内容。

因此，阶段 2 采用折中方案：

- 不直接引入新的 episode 数据库模式
- 不强行把完整 candidate 全量塞进长期记忆层
- 而是先定义一个 **episode-like 摘要格式**，作为文件层与现有 LanceDB 之间的桥

---

## 2. 设计原则

### 2.1 单文件承接任务经验摘要

episode-like 摘要是一个独立 YAML 文件，用于承接：

- 任务目标
- 任务结果
- 关键决策
- 关键问题
- 核心 learnings
- 可复用产物

### 2.2 进入 LanceDB 的不是整包，而是“拆解后的稳定结论”

LanceDB 当前仍只承接：

- `decision`
- `fact`
- 必要时的 `error`

即：

> **episode-like 摘要是中间结构，不是新的长期真相源。**

### 2.3 先摘要，后拆解

推荐流程：

```text
candidate -> episode-like summary -> decision/fact 拆解 -> memory_store
```

---

## 3. 文件存放位置

建议存放于：

```text
tmp/memory-stage2-bridge/examples/
```

命名规范：

```text
episode-like-YYYY-MM-DD-task_id.yaml
```

示例：

```text
episode-like-2026-03-23-wm-2026-03-23-surrealdb-phase1.yaml
```

---

## 4. 标准字段

```yaml
source_task_id: "wm-YYYY-MM-DD-topic"
source_candidate: "candidate-YYYY-MM-DD-task_id.yaml"
goal: ""
outcome: "success"
summary: ""
decisions: []
problems: []
key_learnings: []
reusable_artifacts: []
recommended_memory_writes:
  decisions: []
  facts: []
  errors: []
created_at: "2026-03-23T00:00:00+08:00"
notes: ""
```

---

## 5. 字段解释

| 字段 | 含义 |
|---|---|
| `source_task_id` | 原始 working-memory 任务 ID |
| `source_candidate` | 来源 candidate 文件名 |
| `goal` | 任务目标 |
| `outcome` | 任务结果 |
| `summary` | 对整个任务经验的浓缩摘要 |
| `decisions` | 关键决策清单 |
| `problems` | 关键问题 / 风险 / 阻塞 |
| `key_learnings` | 可复用经验 |
| `reusable_artifacts` | 可直接复用的产物 |
| `recommended_memory_writes.decisions` | 建议写入 LanceDB 的 decision 条目 |
| `recommended_memory_writes.facts` | 建议写入 LanceDB 的 fact 条目 |
| `recommended_memory_writes.errors` | 建议写入 LanceDB 的 error 条目 |
| `notes` | 额外备注 |

---

## 6. 与 candidate 的关系

candidate 更像“高价值任务经验候选”，而 episode-like 摘要更像“为现有 LanceDB 量身裁剪后的桥接摘要”。

二者关系：

| 层级 | 作用 |
|---|---|
| candidate | 判断这份任务经验值不值得进入更高层处理 |
| episode-like summary | 把高价值 candidate 收束成可拆解、可写入 LanceDB 的桥接摘要 |
| memory_store | 承接最终拆解出的稳定 decision / fact / error |

---

## 7. 使用规则

1. 不要把原始 archive 直接转成 episode-like summary
2. episode-like summary 只从 candidate 生成
3. `recommended_memory_writes` 中只保留稳定结论，不保留过程流水账
4. 如果一个 candidate 很难拆成少量稳定 decision/facts，说明它还不适合写入长期记忆

---

## 8. 何时值得创建 episode-like 摘要

建议满足以下条件时创建：

- candidate 已评为 A 级
- 任务经验可稳定拆成 1~3 条 decision 和 2~5 条 facts
- 任务结论未来具备复用价值

不建议创建的情况：

- candidate 只是保留观察样本
- 任务经验仍然过于依赖上下文原文
- 拆解后只剩零散、脆弱、低复用结论

---

## 9. 当前阶段边界

阶段 2 只定义：

- 格式规范
- 示例文件
- 手动拆解流程

阶段 2 不做：

- 自动从 candidate 生成 episode-like summary
- 自动批量写入 LanceDB
- 用 episode-like summary 替代主账本或 candidate

---

## 10. 一句话原则

> episode-like 摘要不是新的记忆系统，而是把高价值 candidate 变成现有 LanceDB 可消化结构的桥接层。

---

*文档版本 v1.0 | 创建时间 2026-03-23 | 作者：小千*
