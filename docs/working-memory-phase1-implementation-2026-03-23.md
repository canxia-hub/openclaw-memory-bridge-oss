# Working Memory 第一阶段实施说明

> **文档版本**: v1.3  
> **创建时间**: 2026-03-23  
> **最后更新**: 2026-03-23 16:20  
> **作者**: 小千  
> **范围**: 记忆系统增强计划 - 阶段 1

---

## 1. 实施目标

根据《基于 SurrealDB 技术的记忆系统增强计划方案》，第一阶段的目标是：

- 建立本地 `working-memory` 目录
- 固化 `current-task.yaml` 模板
- 形成统一字段规范
- 以真实任务进行首轮验证

该阶段强调：

> **低风险、低耦合、可人工修复。**

---

## 2. 已完成内容

### 2.1 目录结构

已新增：

```text
.working-memory/
├── README.md
├── current-task.yaml
├── current-task.template.yaml
└── archive/
```

### 2.2 文件说明

| 文件 | 用途 |
|---|---|
| `.working-memory/README.md` | 说明定位、边界、状态定义与使用流程 |
| `.working-memory/current-task.template.yaml` | 通用模板，用于后续任务初始化 |
| `.working-memory/current-task.yaml` | 当前活动任务状态 |
| `.working-memory/archive/` | 归档目录 |
| `.working-memory/archive/ARCHIVE-RULES.md` | 归档触发条件、命名规范与人工归档流程 |
| `.working-memory/archive/EPISODE-CANDIDATE-RULES.md` | archive -> episode 候选映射标准与筛选流程 |
| `.working-memory/archive/candidates/README.md` | candidate 目录说明 |
| `.working-memory/archive/candidates/candidate.template.yaml` | candidate 模板 |
| `docs/working-memory-usage-and-archive-rules-2026-03-23.md` | 阶段 1 的使用流程与归档规则补充说明 |
| `docs/working-memory-archive-to-episode-plan-2026-03-23.md` | archive 到 episode candidate 的方案说明 |

---

## 3. 设计原则

### 3.1 不替代主账本

Working Memory 只记录执行态，不承担长期归档职责。以下仍是记忆系统真相层：

- `MEMORY.md`
- `memory/*.md`
- 每日重点摘要与完整记录
- 结构化长期记忆接口

### 3.2 单活动任务优先

第一阶段采用保守策略：

- 同一时刻默认只有一个 `current-task.yaml`
- 避免多任务并发导致状态竞争和人工维护负担

### 3.3 字段少而稳定

优先保留以下字段：

- 任务标识
- 任务目标
- 当前状态
- 分步骤计划
- 关键决策
- 临时 learnings
- 风险与阻塞
- 产物路径

不在第一阶段引入：

- 自动状态机
- 多级依赖图
- 复杂分支任务
- 自动同步数据库

---

## 4. 当前模板结构

模板当前使用如下结构：

```yaml
task_id: "wm-YYYY-MM-DD-topic"
goal: ""
status: planned
priority: medium
owner: "agent:main"
source: "user-request"
created_at: "..."
updated_at: "..."
current_step: 1
plan:
  - step: 1
    action: "定义任务"
    status: pending
    notes: ""
decisions: []
learnings: []
risks: []
blockers: []
artifacts: []
next_actions: []
notes: ""
```

### 4.1 字段解释

| 字段 | 含义 |
|---|---|
| `task_id` | 任务唯一 ID |
| `goal` | 当前任务目标 |
| `status` | 当前任务总体状态 |
| `current_step` | 当前所在步骤 |
| `plan` | 分步骤执行计划 |
| `decisions` | 执行中做出的关键决策 |
| `learnings` | 临时经验与提醒 |
| `risks` | 风险项 |
| `blockers` | 阻塞项 |
| `artifacts` | 输出产物路径 |
| `next_actions` | 下一步动作 |
| `notes` | 其他备注 |

---

## 5. 验证方式

第一阶段已使用当前“SurrealDB 记忆增强计划推进任务”作为首个验证样例，写入：

- `.working-memory/current-task.yaml`

验证点包括：

1. 能否表达复杂任务的阶段性进展
2. 能否明确记录关键决策与风险
3. 中断后能否依靠文件直接恢复上下文
4. 是否足够轻量，不压垮现有工作流

---

## 6. 阶段 1 的收益

### 6.1 已获得的能力

- 当前复杂任务拥有统一状态入口
- 可以在中断后快速恢复执行现场
- 关键决策与临时 learnings 不再散落在对话里
- 为后续接入 episodic memory / SurrealDB working_memory 提供字段映射基础

### 6.2 当前限制

- 仍是单任务模式
- 已定义人工归档规则，但尚未自动归档已完成任务
- 尚未与 `memory_store` 打通
- 尚未进入 context-aware retrieval 流程

---

## 7. 下一步建议

建议按如下顺序继续推进：

1. 观察 3-5 个复杂任务，验证模板是否稳定
2. 根据真实使用情况微调字段
3. 设计已完成任务转入 `archive/` 的规则
4. 衔接阶段 2：SurrealDB 实验环境与映射规范

---

## 8. 结论

第一阶段已经启动，并完成了最小可用骨架：

- 有目录
- 有模板
- 有真实任务样例
- 有明确边界
- 有状态定义
- 有使用流程
- 有人工归档规则
- 有 archive -> episode candidate 映射规则
- 有 candidate 存储目录与模板

这意味着后续增强工作终于不再只停留在方案层，而是开始有了可以持续迭代的运行时状态层。

---

## 9. 配套文档

- `docs/surrealdb-memory-comparison-report-2026-03-23.md`
- `docs/surrealdb-memory-enhancement-plan-2026-03-23.md`

---

*文档版本 v1.0 | 创建时间 2026-03-23 | 作者：小千*
