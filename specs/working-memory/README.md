# Working Memory（阶段 1）

> 版本：v0.3  
> 创建时间：2026-03-23  
> 最后更新：2026-03-23 16:20  
> 目标：为 OpenClaw 主 Agent 提供轻量、可恢复、可人工审阅的当前任务状态持久化层。

## 1. 定位

`working-memory` 用于记录**当前正在执行的复杂任务状态**，解决以下问题：

- 长任务中断后无法快速恢复
- 多步骤任务执行中上下文容易漂移
- 关键决策、临时 learnings、待办缺少统一落点

它不是长期档案层，不替代：

- `MEMORY.md`
- `memory/*.md`
- 每日完整记录与重点摘要
- `memory_store` / `memory_recall`

它的定位是：

> **运行时状态层（Tier 1.5）**

## 2. 目录约定

```text
.working-memory/
├── README.md                    # 本说明
├── current-task.yaml            # 当前任务状态（唯一活动任务）
├── current-task.template.yaml   # 模板文件
└── archive/
    ├── README.md                # 归档目录说明
    ├── ARCHIVE-RULES.md         # 归档规则与命名规范
    ├── EPISODE-CANDIDATE-RULES.md # archive -> episode 候选映射规则
    └── candidates/
        ├── README.md            # 候选目录说明
        └── candidate.template.yaml # 候选模板
```

## 3. 使用规则

1. 同一时刻默认仅维护一个 `current-task.yaml`
2. 仅记录复杂任务，不记录日常一句话操作
3. 所有字段应保持人工可读、可手动修复
4. 不在该目录中存储密码、token、密钥等敏感信息
5. 任务完成后，不直接作为长期记忆真相；需要再决定是否同步到：
   - `memory/*.md`
   - `memory_store`
   - 后续 `episode` 结构
6. 若任务已完成或放弃，必须按归档规则处理，不允许长期悬挂为 `in_progress`

## 4. 推荐字段

- `task_id`：任务唯一 ID，格式为 `wm-YYYY-MM-DD-简短主题`（小写 + 连字符）
- `goal`：任务目标
- `status`：任务状态（planned / in_progress / blocked / completed / abandoned）
- `priority`：优先级
- `owner`：任务归属，默认 `agent:main`；后续可扩展为 `agent:main:subagent:xxx`
- `current_step`：当前步骤编号
- `plan`：步骤列表
- `decisions`：关键决策
- `learnings`：临时经验
- `risks`：风险点
- `blockers`：阻塞项
- `artifacts`：输出产物路径
- `next_actions`：下一步动作
- `outcome`：任务结果（success / partial / failure / cancelled）
- `completed_at`：完成时间
- `created_at` / `updated_at`：时间戳

## 5. 时间与命名约束

- 所有时间戳统一使用 ISO 8601 + `+08:00`（Asia/Shanghai）
- `task_id` 使用小写 kebab-case，避免空格、中文与驼峰
- 归档文件名与候选文件名必须保留完整 `task_id`

## 6. 状态定义

| 状态 | 含义 |
|---|---|
| `planned` | 已定义任务，但尚未实际执行 |
| `in_progress` | 正在执行 |
| `blocked` | 被外部条件或依赖阻塞 |
| `completed` | 任务已完成，等待归档或已归档 |
| `abandoned` | 任务被主动终止或不再推进 |

## 7. 标准使用流程

### 6.1 创建任务

收到复杂任务后：

1. 复制 `current-task.template.yaml`
2. 填写 `task_id / goal / priority / plan`
3. 将 `status` 设为 `planned` 或 `in_progress`

### 6.2 执行中更新

在任务推进时，持续更新：

- `current_step`
- `plan[*].status`
- `decisions`
- `learnings`
- `risks`
- `blockers`
- `artifacts`
- `updated_at`

### 6.3 完成任务

任务完成时：

1. 将 `status` 改为 `completed`
2. 写入 `outcome` 与 `completed_at`
3. 补齐关键产物与收尾说明
4. 按 `archive/ARCHIVE-RULES.md` 归档

## 8. 阶段 1 边界

当前阶段只做：

- 建立目录结构
- 固化 YAML 模板
- 规定状态流转与归档规则
- 用真实任务验证可用性

当前阶段不做：

- 自动注入 prompt
- 自动同步 SurrealDB
- 自动归档 working memory
- 多任务并发 working memory 管理
- 自动生成 episodic memory

## 9. 后续演进方向

- 阶段 2：完成任务后正式归档到 `archive/`
- 阶段 3：将高价值任务从 archive 提炼为 episode 候选
- 阶段 4：接入 SurrealDB `working_memory` 表
- 阶段 5：接入 context-aware retrieval
- 阶段 6：将高价值候选正式写入 episodic memory
