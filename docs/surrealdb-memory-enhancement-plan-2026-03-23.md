# 基于 SurrealDB 技术的记忆系统增强计划方案

> **文档版本**: v1.0  
> **创建时间**: 2026-03-23  
> **作者**: 小千  
> **目标**: 在不破坏现行记忆系统稳定性的前提下，引入 SurrealDB 的 Working Memory、Episodic Memory、知识图谱、上下文检索等能力，形成“文件记忆主账本 + 结构化增强层”的双层架构。

---

## 1. 方案定位

本方案不是“整体替换当前记忆系统”，而是：

> **以当前文件型记忆系统为主账本，以 SurrealDB 增强层为运行时记忆引擎。**

### 1.1 总体原则

1. **主账本不动摇**：`MEMORY.md` + `memory/*.md` + 每日整理/归档仍为主系统
2. **增强层渐进接入**：分阶段启用，不一步到位
3. **先局部能力，后全自动闭环**：先 Working / Episode / 检索，再考虑自动注入
4. **默认保守**：默认不全量抽取，不默认自动注入，不默认开放多 Agent 共享
5. **先修一致性，再加复杂度**：现行系统索引/归档规则先收束

---

## 2. 增强目标

### 2.1 现行系统需要增强的部分

当前最值得增强的点有四个：

1. **当前任务状态持久化不足**
2. **历史任务经验难以结构化复用**
3. **记忆检索对“当前任务语境”的感知较弱**
4. **缺少实体/关系层，知识无法形成图谱**

### 2.2 引入 SurrealDB 后希望得到的能力

| 能力 | 预期收益 |
|---|---|
| Working Memory | 长任务中断恢复、任务状态快照 |
| Episodic Memory | 相似任务复用、经验萃取 |
| Context-Aware Search | 检索时结合当前任务上下文排序 |
| Entity / Relation | 让事实可连接、可追溯、可发现隐含联系 |
| Scoped Memory | 未来多 Agent 时支持隔离记忆池 |
| Confidence / Decay | 对旧事实、错误事实、成功事实做动态调节 |

---

## 3. 目标架构

## 3.1 双层记忆架构

```text
┌───────────────────────────────────────────────┐
│                第一层：主账本层                │
│  MEMORY.md / memory/*.md / 月度归档 / 日重点    │
│  作用：可靠存档、人工审计、长期留痕              │
└───────────────────────────────────────────────┘
                     ↓ 选择性同步
┌───────────────────────────────────────────────┐
│               第二层：增强记忆层                │
│  SurrealDB facts / entities / relations /      │
│  episodes / working_memory                     │
│  作用：语义检索、任务复用、关系发现、恢复支持     │
└───────────────────────────────────────────────┘
                     ↓ 受控调用
┌───────────────────────────────────────────────┐
│              Agent 运行时上下文层               │
│  context-aware retrieval / optional injection  │
│  作用：执行中调用最相关记忆                      │
└───────────────────────────────────────────────┘
```

### 3.2 数据职责划分

| 层级 | 数据类型 | 是否人工可读 | 是否作为唯一真相 |
|---|---|---|---|
| 主账本层 | 原始会话、每日重点、完整日记、归档 | 是 | 是 |
| 增强记忆层 | fact / entity / relation / episode / working memory | 部分可读 | 否 |
| 运行时层 | 检索结果 / 注入上下文 | 否 | 否 |

结论：

- **文件层是“最终留痕”**
- **SurrealDB 层是“运行时加速与结构化理解”**
- **运行时注入层是“即时消费层”，不是长期真相层**

---

## 4. 迁移策略

采用 **六阶段渐进增强**。

---

## 5. 阶段 0：现行系统收束（前置条件）

### 5.1 目标

在引入 SurrealDB 前，先把当前系统的基本一致性修正到可承载增强层的程度。

### 5.2 必做事项

1. 修复 `memory/2026-03/INDEX.md` 与实际文件名漂移
2. 统一完整日记 / 重点摘要命名规范
3. 明确哪些内容写入结构化长期记忆、哪些只保留在文件层
4. 建立“任务完成总结”的统一模板，为后续 episode 化做准备
5. 确认敏感信息不进入待抽取文件区

### 5.3 验收标准

- 根目录文件与索引一致
- 月度索引与实际文件一致
- 最近 7 日文件可完整追溯
- 敏感配置不混入普通记忆文件

---

## 6. 阶段 1：引入 Working Memory（最低风险、高收益）

### 6.1 目标

先引入 **当前任务状态持久化**，解决长任务中断恢复问题。

### 6.2 实施方式

第一阶段不要求立刻接 SurrealDB，可先采用兼容 SurrealDB 设计的本地 YAML 结构：

- 路径：`.working-memory/current-task.yaml`
- 内容包括：
  - 任务目标
  - 任务分解步骤
  - 当前步骤
  - 已完成步骤
  - 关键决策
  - 临时 learnings
  - 最近更新时间

### 6.3 数据结构建议

```yaml
goal: "为记忆系统产出对比报告与增强方案"
status: in_progress
current_step: 3
plan:
  - step: 1
    action: "调研 SurrealDB 文档"
    status: complete
  - step: 2
    action: "评估现行记忆系统"
    status: complete
  - step: 3
    action: "撰写正式技术报告"
    status: in_progress

decisions:
  - "不直接替换现行记忆系统"
learnings:
  - "自动注入必须最后启用"
updated_at: "2026-03-23T15:30:00+08:00"
```

### 6.4 预期收益

- 长任务掉线恢复
- 多步骤任务状态连续性提升
- 为后续 `working_memory` 表接入打基础

---

## 7. 阶段 2：接入 SurrealDB 实验环境（不接主流程）

### 7.1 目标

先把 SurrealDB 跑起来，但**不让它进入主链路**。

### 7.2 技术动作

1. 安装 SurrealDB
2. 仅绑定 localhost
3. 修改默认凭据，禁止 `root/root` 直用
4. 初始化 schema
5. 单独配置 Python venv 和 MCP server
6. 不接 auto-injection
7. 不接全量 cron 自动抽取

### 7.3 运行模式

此阶段 SurrealDB 只做：

- 手动写入 facts
- 手动写入 episodes
- 手动查看 stats
- 验证 schema / 查询性能 / 维护复杂度

### 7.4 验收标准

- 能手动存储/检索 fact
- 能创建/读取 episode
- 能创建 working_memory 记录
- 不影响现行系统运行

---

## 8. 阶段 3：建立“选择性同步”机制

### 8.1 目标

只把高价值内容同步到 SurrealDB，而不是全量喂入。

### 8.2 同步策略

#### 同步到 fact 的内容

- 稳定用户偏好
- 高价值技术决策
- 重要配置事实（脱敏后）
- 常见错误及修复方案
- 通用方法论结论

#### 同步到 episode 的内容

- 完整任务闭环
- 复杂 Bug 处理过程
- 技术选型过程
- 搜索/抓取/调试任务总结

#### 不同步的内容

- 日常闲聊
- 一次性临时上下文
- 含敏感凭据的原文
- 尚未确认真假的推测

### 8.3 推荐同步方式

优先级从低风险到高风险：

1. **人工摘要后同步**（首选）
2. 半自动从日报/总结中抽取
3. 全量自动抽取原始记忆文件（暂不推荐）

### 8.4 数据映射建议

| 当前系统 | SurrealDB 目标表 |
|---|---|
| `memory_store(category=fact)` | `fact` |
| `memory_store(category=decision)` | `fact` + tags |
| 每日重点中的任务结论 | `episode` |
| 任务进行状态 | `working_memory` |
| 人物/项目/技术关键词 | `entity` |
| 决策之间的支持/矛盾关系 | `relates_to` |

---

## 9. 阶段 4：引入 Episodic Memory

### 9.1 目标

把“完成过的任务”从文件叙述变成可检索的结构化经验。

### 9.2 Episode 模板建议

```yaml
goal: "修复 SearXNG 启动失败"
outcome: success
context:
  - Windows Server 2022
  - 本地 SearXNG 实例
problems:
  - "服务未启动"
  - "JSON 输出编码异常"
decisions:
  - "统一设置 PYTHONIOENCODING=utf-8"
solutions:
  - "通过 start_searxng.cmd 拉起服务"
key_learnings:
  - "调用搜索前先做健康检查"
artifacts:
  - "docs/search-methodology-report-2026-03-21.md"
```

### 9.3 使用方式

后续执行类似任务时：

- 先查 `episode_search`
- 再查 `episode_learnings`
- 最后结合当前任务上下文排序

### 9.4 收益

- 经验复用效率提升
- 失败案例不容易被遗忘
- 搜索与修复类任务会越做越稳

---

## 10. 阶段 5：引入 Context-Aware Retrieval

### 10.1 目标

让检索不只是“搜相似文本”，而是“结合当前任务目标、领域、上下文去排序”。

### 10.2 设计原则

不直接做 prompt 注入，先做“受控检索返回”。

调用路径建议：

1. 用户发起复杂任务
2. 系统生成 task_context
3. 执行：
   - 当前系统 `memory_recall`
   - SurrealDB `context_aware_search`
4. 将结果展示给主 Agent 作为执行参考
5. 由主 Agent 决定是否采用

### 10.3 与 auto-injection 的区别

| 方式 | 特点 |
|---|---|
| 受控检索 | 可见、可审、主 Agent 可筛选 |
| 自动注入 | 直接进入 prompt，速度快但风险高 |

### 10.4 建议

先把 context-aware search 做成熟，再决定是否值得打开自动注入。

---

## 11. 阶段 6：关系图谱与自动维护

### 11.1 目标

当 facts / episodes 足够多后，再开启知识图谱维护能力。

### 11.2 可逐步开启的能力

1. 关系发现 `discover-relations`
2. 去重 `dedupe`
3. 衰减 `decay`
4. 对账/清理 `reconcile`

### 11.3 开启顺序建议

```text
手动 relation discovery
→ 定期人工审核后 relation discovery
→ dedupe
→ decay
→ reconcile
```

### 11.4 关键限制

- 不允许直接对主账本做 destructive 修改
- 图谱层的 dedupe 只能影响增强层，不影响原始文件
- 任意自动清理必须先能回滚

---

## 12. Auto-Injection 启用条件（最后阶段）

### 12.1 为什么放最后

因为它风险最高：

- 直接影响 system prompt
- 可能把过时/错误/偏置内容带入回答
- 一旦事实提取质量不稳，会污染整体行为

### 12.2 启用前置条件

必须全部满足：

1. facts 质量稳定
2. episodes 样本足够
3. entity/relations 未出现明显脏图
4. 检索误召回率可接受
5. 已有清晰的人工审查流程
6. 已验证敏感信息不会进入图谱

### 12.3 初始配置建议

- `max_facts = 3`
- `max_episodes = 1`
- `include_relations = false`
- `confidence_threshold = 0.92`
- 仅对单一 agent 开启
- 保留一键关闭开关

---

## 13. 安全控制方案

### 13.1 数据边界

严禁自动抽取以下内容：

- 密码
- API Key
- OAuth Token
- 私密聊天原文
- 对外不应扩散的敏感配置

### 13.2 运行边界

- SurrealDB 仅监听 `127.0.0.1`
- 独立凭据，不使用默认 root/root
- MCP server 限制仅本地调用
- 抽取任务与主会话隔离

### 13.3 同步边界

采用三层白名单：

1. **源白名单**：仅允许指定目录参与抽取
2. **字段白名单**：仅提取标题、摘要、决策、经验、稳定偏好
3. **类型白名单**：仅写入 `fact / episode / entity` 的允许字段

### 13.4 审计边界

每次批量同步都要记录：

- 输入来源
- 写入条目数
- 失败条目数
- 重复条目数
- 可能敏感条目数

---

## 14. Cron 与调度建议

### 14.1 初期（保守模式）

- 不启用全量自动抽取
- 仅启用手动任务
- 或每周一次半自动同步

### 14.2 中期（稳定后）

建议节奏：

| 任务 | 频率 | 初始建议 |
|---|---|---|
| selected-fact-sync | 每日 1 次 | 可开 |
| episode-sync | 每日 1 次 | 可开 |
| relation-discovery | 每周 1 次 | 谨慎开启 |
| dedupe | 每周 1 次 | 谨慎开启 |
| reconcile | 每两周 1 次 | 最后开启 |

### 14.3 不建议的早期开法

- 每 6 小时全量抽取整个 memory 目录
- 默认开启 auto-injection
- 多 Agent 共享全局 facts

---

## 15. 实施清单

### 15.1 第一批交付物

1. `working-memory` 目录与 YAML 规范
2. episode 模板文档
3. SurrealDB 实验环境部署说明
4. facts / episodes 白名单同步规则
5. 人工同步脚本或命令封装

### 15.2 第二批交付物

1. context-aware retrieval 适配层
2. relation discovery 审核流程
3. 数据健康检查脚本
4. 回滚策略文档

### 15.3 第三批交付物

1. 单 Agent auto-injection 开关
2. 注入质量评估标准
3. 多 Agent 隔离接入规范

---

## 16. 验收标准

### 16.1 第一阶段验收

- 任务中断后可恢复当前状态
- 不影响现有记忆归档流程
- 不引入额外安全暴露

### 16.2 第二阶段验收

- 能成功检索相关 facts
- 能用 episode 返回相似任务 learnings
- facts/episodes 质量可人工抽检通过

### 16.3 第三阶段验收

- context-aware search 的结果优于单纯关键词检索
- relation discovery 不产生明显脏关系
- dedupe 不误删关键事实

### 16.4 最终验收

在不损害现行系统可靠性的前提下，实现：

1. 任务状态可恢复
2. 相似任务可复用
3. 检索更贴近当前任务语境
4. 增强层可维护、可回滚、可审计

---

## 17. 推荐实施顺序

### 推荐顺序（强烈建议）

```text
阶段 0：收束现行系统
→ 阶段 1：Working Memory
→ 阶段 2：SurrealDB 实验环境
→ 阶段 3：选择性同步 facts
→ 阶段 4：Episodic Memory
→ 阶段 5：Context-Aware Retrieval
→ 阶段 6：图谱维护能力
→ 最后：Auto-Injection
```

### 不推荐顺序

```text
直接安装技能
→ 全量抽取全部 memory 文件
→ 打开 auto-injection
→ 再回头治理数据质量
```

这条路看似快，实则最容易把系统拖进脏数据和高耦合泥潭。

---

## 18. 最终建议

### 18.1 核心建议

- **保留当前文件型记忆系统为唯一主账本**
- **把 SurrealDB 定位为运行时增强层**
- **先取其高收益低风险能力，不急于接全自动闭环**

### 18.2 优先级排序

1. Working Memory
2. Episodic Memory
3. Context-Aware Search
4. Entity / Relation
5. Confidence / Decay
6. Auto-Injection

### 18.3 一句话方案定义

> 用当前系统守住“可靠、清晰、可审计”，用 SurrealDB 补上“可计算、可联想、可复用”。

---

## 19. 配套文档

- 对比报告：`docs/surrealdb-memory-comparison-report-2026-03-23.md`

---

*文档版本 v1.0 | 创建时间 2026-03-23 | 作者：小千*