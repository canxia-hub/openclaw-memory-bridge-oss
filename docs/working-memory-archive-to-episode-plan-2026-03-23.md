# Working Memory Archive → Episode 候选方案说明

> **文档版本**: v1.1  
> **创建时间**: 2026-03-23  
> **最后更新**: 2026-03-23 16:20  
> **作者**: 小千

---

## 1. 文档目的

本说明用于收紧 Working Memory 第一阶段的最后一个关键口子：

- 归档后的任务如何进入后续 episodic memory 设计
- 哪些归档任务值得被进一步结构化
- 如何避免把大量低价值执行记录污染 episode 层

---

## 2. 核心结论

本次明确建立如下分层：

| 层级 | 作用 |
|---|---|
| `current-task.yaml` | 当前执行态 |
| `.working-memory/archive/*.yaml` | 历史执行态快照 |
| `episode candidate` | 高价值任务经验候选 |
| `episodic memory` | 最终结构化任务经验层 |

这意味着：

> **archive 不是 episode，archive 只是 episode 的候选来源之一。**

---

## 3. 为什么必须加这一层

如果没有 candidate 层，系统会很容易出现两个问题：

1. 把所有归档任务都塞进 episode，导致 episode 层变成流水账
2. 为了避免污染 episode，又完全不做提炼，导致 archive 的价值无法上升

因此最佳做法不是二选一，而是增加一层人工筛选：

```text
archive -> candidate -> episode
```

---

## 4. 候选筛选标准

进入候选池的任务，至少应满足以下一种价值：

- 有复杂决策
- 有可复用 learnings
- 有失败/阻塞/绕坑经验
- 有正式产物可供后续直接参考
- 未来有较高复现概率

反过来，简单机械任务、临时试探、无结论记录，不应进入候选池。

---

## 5. 本轮新增成果

本轮已新增规则文件：

- `.working-memory/archive/EPISODE-CANDIDATE-RULES.md`
- `.working-memory/archive/candidates/README.md`
- `.working-memory/archive/candidates/candidate.template.yaml`

该文件明确了：

- 候选进入条件
- 排除条件
- 字段映射关系
- 人工筛选流程
- 当前阶段边界

---

## 6. 对第一阶段的意义

补上这份规则后，Working Memory 第一阶段现在已经具备：

- 目录结构
- 模板
- 当前任务样例
- 状态定义
- 使用流程
- 归档规则
- archive → episode candidate 映射规则

换句话说，第一阶段已经不再只是“写得出来”，而是具备了：

> **开始、推进、结束、归档、筛选升级** 的完整人工闭环。

---

## 7. 下一步最合理的推进方向

第一阶段现在已经足够收紧，后续建议正式转入阶段 2 准备：

1. 设计 SurrealDB 实验环境说明
2. 定义最小试点范围
3. 先只验证 Working Memory / Fact / Episode 的手动映射
4. 暂不碰 auto-injection

---

*文档版本 v1.0 | 创建时间 2026-03-23 | 作者：小千*
