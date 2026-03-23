# Context Packet 手动操作清单

> **文档版本**: v1.0  
> **创建时间**: 2026-03-23  
> **作者**: 小千  
> **范围**: 阶段 2 轻量上下文增强检索的人工执行清单

---

## 1. 触发条件

满足以下任一条件时，建议手动组装 `context packet`：

- 当前任务步骤数 ≥ 3
- 任务涉及设计 / 调试 / 重构 / 规则制定
- 当前问题明显依赖历史决策或类似经验
- 已存在 candidate / episode-like 摘要可参考

以下情况不建议触发：

- 一句话简单操作
- 无需历史经验即可完成的直接执行
- 当前问题上下文极其简单

---

## 2. 标准清单

### Step 1：确认当前任务状态
读取：
- `.working-memory/current-task.yaml`

提取：
- `goal`
- `current_step`
- 当前 `decisions`
- 当前 `risks`

### Step 2：确认是否存在经验摘要
优先查看：
- `.working-memory/archive/candidates/`
- `tmp/memory-stage2-bridge/examples/episode-like-*.yaml`

目标：
- 找到与当前任务目标最接近的 1~2 份经验摘要

### Step 3：生成 task-aware query
组合：
- 用户当前请求
- 当前任务 goal
- 当前步骤 action
- 关键领域关键词

### Step 4：查询现有 LanceDB 长期记忆
调用：
- `memory_recall(category=decision)`
- `memory_recall(category=fact)`
- 必要时 `memory_recall(category=error)`

### Step 5：合并与去重
按顺序保留：
1. 当前任务状态
2. episode-like summary
3. decision
4. fact
5. error（仅在明显相关时）

### Step 6：组装 context packet
写入字段：
- `query`
- `task_goal`
- `current_step`
- `current_risks`
- `relevant_episode_like`
- `relevant_decisions`
- `relevant_facts`
- `relevant_errors`
- `operator_notes`

### Step 7：人工裁剪
单次 `context packet` 建议上限：
- 当前任务摘要：1 份
- episode-like：1~2 份
- decisions：≤3
- facts：≤3
- errors：≤2

### Step 8：显式引用，不自动注入
最终原则：
- 由主 Agent 手动参考
- 不自动注入 prompt
- 不把 context packet 当成新的长期记忆

---

## 3. 成功标准

- 当前任务上下文被清晰抽出
- 检索结果没有膨胀成大杂烩
- 经验摘要和长期记忆能互补，而不是重复堆叠
- 没有引入新的真相源

---

## 4. 停止条件

若出现以下情况，应停止组装并回退到普通检索：

- 找不到与当前任务真正相关的 candidate / episode-like
- 检索出来的大多是泛化旧结论
- context packet 已开始明显膨胀
- 当前问题其实用不到历史经验

---

## 5. 一句话原则

> context packet 是“当前任务 + 高价值经验 + 长期结论”的显式参考包，不是新的记忆系统。 
