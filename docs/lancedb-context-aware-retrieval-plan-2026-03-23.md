# LanceDB 轻量上下文增强检索方案

> **文档版本**: v1.0  
> **创建时间**: 2026-03-23  
> **作者**: 小千  
> **范围**: 在不引入新系统、不启用 auto-injection 的前提下，为现有记忆体系设计 context-aware retrieval 轻量方案

---

## 1. 目标

本方案用于解决一个现实问题：

> 现有 `memory_recall` 已能做长期记忆检索，但还缺少“结合当前任务目标、当前步骤、近期候选经验”做更贴身排序”的机制。

因此，本方案的目标不是增加新的数据库，也不是直接把记忆自动塞进 prompt，而是：

- 基于现有 `current-task.yaml`
- 基于现有 `candidate / episode-like summary`
- 基于现有 LanceDB `memory_recall`
- 组合出一个 **轻量上下文增强检索包（context packet）**

---

## 2. 基本原则

### 2.1 不引入新系统

上下文增强检索只是**现有系统的组合检索层**，不创造新的真相源。

### 2.2 不做自动注入

当前阶段只做：

- 手动触发
- 显式生成上下文包
- 由主 Agent 决定是否采用

不做：

- 自动拼接进 system prompt
- 每轮对话强制注入

### 2.3 先排序，后收束

流程应为：

```text
用户请求 / 当前任务
→ 生成 task-aware query
→ 分层检索
→ 合并去重
→ 生成 context packet
→ 主 Agent 决定是否引用
```

---

## 3. 检索输入层

建议使用 3 层输入：

### Layer A：当前任务状态层
来源：`.working-memory/current-task.yaml`

提供：
- 当前任务 goal
- 当前步骤
- 当前阶段重点
- 当前决策 / 风险 / 阻塞

### Layer B：候选经验层
来源：
- `.working-memory/archive/candidates/*.yaml`
- `tmp/memory-stage2-bridge/examples/episode-like-*.yaml`

提供：
- 最近高价值任务经验
- 与当前目标相似的结构化经验摘要

### Layer C：长期记忆层
来源：
- `memory_recall(category=decision|fact|error)`

提供：
- 稳定方法论
- 可复用事实
- 历史避坑经验

---

## 4. task-aware query 生成方式

检索前，不直接使用用户原句做唯一查询，而是构造一个 task-aware query：

```text
task-aware query = 用户当前请求 + 当前任务 goal + 当前步骤 action + 关键领域关键词
```

### 示例

当前任务：
- goal: "基于现有 LanceDB 设计上下文增强检索方案"
- current step: "定义 context packet 格式"

用户请求：
- "完成上下文增强检索方案"

则生成查询可以是：

```text
LanceDB context-aware retrieval candidate episode-like summary task-aware query context packet 检索增强
```

---

## 5. 检索流程

### Step 1：读取当前任务状态
从 `current-task.yaml` 提取：
- `goal`
- `current_step`
- `plan[current_step]`
- `decisions`
- `risks`

### Step 2：检索近期候选经验
优先检查：
- 是否存在与当前 goal 相近的 candidate
- 是否已有对应 episode-like summary

### Step 3：查询 LanceDB 长期记忆
使用 task-aware query 调用：
- `memory_recall(category=decision)`
- `memory_recall(category=fact)`
- 必要时 `memory_recall(category=error)`

### Step 4：合并与去重
按照以下规则合并：

1. 当前任务状态优先级最高
2. episode-like summary 高于普通 fact
3. decision 高于 fact
4. 重复结论只保留表达更稳定的一条

### Step 5：生成 context packet
输出一个结构化包，供主 Agent 读取。

---

## 6. 排序与权重建议

### 6.1 默认优先级

| 层级 | 权重建议 |
|---|---:|
| 当前任务状态 | 1.00 |
| episode-like summary | 0.85 |
| decision | 0.75 |
| fact | 0.60 |
| error | 0.70（仅当明显相关时） |

### 6.2 降权规则

以下内容应降权：

- 与当前任务 goal 无直接相关性的旧 facts
- 与当前 task step 无关的 episode-like summary
- 只提供背景、不能指导下一步动作的泛化结论

### 6.3 截断规则

为避免上下文膨胀，建议每次生成的 context packet 最多包含：

- 当前任务摘要：1 份
- episode-like summaries：1~2 份
- decisions：3 条以内
- facts：3 条以内
- errors：1~2 条以内（仅需要时）

---

## 7. context packet 标准格式

建议格式如下：

```yaml
query: ""
task_goal: ""
current_step: ""
current_risks: []
relevant_episode_like:
  - source: ""
    summary: ""
relevant_decisions: []
relevant_facts: []
relevant_errors: []
operator_notes: ""
created_at: "2026-03-23T00:00:00+08:00"
```

用途：

- 不直接注入系统 prompt
- 作为主 Agent 的“显式参考包”
- 保持可见、可审、可裁剪

---

## 8. 触发条件

以下情况建议触发 context-aware retrieval：

1. 当前任务为复杂任务（≥3 步）
2. 任务涉及设计 / 调试 / 重构 / 规则制定
3. 当前问题明显依赖历史决策或类似经验
4. 当前任务已存在 candidate 或 episode-like 样本可供参考

以下情况不建议触发：

- 一句话简单操作
- 无需历史经验即可完成的直接执行
- 当前任务本身上下文极其简单

---

## 9. 最小落地路径

阶段 2 建议只做最小落地：

1. 定义格式（本文件）
2. 建立模板
3. 建立一个真实示例
4. 不写自动脚本
5. 由主 Agent 需要时手动组装 context packet

---

## 10. 当前阶段边界

本方案当前只定义：

- 输入层
- 查询生成逻辑
- 排序规则
- context packet 输出格式

当前不做：

- 自动 context packet 生成器
- 自动检索工具包装器
- 自动 prompt 注入
- 多 Agent 联动检索

---

## 11. 一句话原则

> 上下文增强检索不是再造一套记忆系统，而是让当前任务、候选经验和长期记忆在一次检索里更有秩序地协同。 

---

*文档版本 v1.0 | 创建时间 2026-03-23 | 作者：小千*
