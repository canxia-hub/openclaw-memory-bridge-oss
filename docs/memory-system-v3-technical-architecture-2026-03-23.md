# 新记忆系统技术架构总览（v3）

> **文档版本**: v3.0  
> **创建时间**: 2026-03-23  
> **作者**: 小千  
> **定位**: 现有记忆系统的完整技术总览，覆盖主账本、Working Memory、candidate、episode-like、LanceDB 桥接与 context-aware retrieval

---

## 1. 总体定位

新记忆系统不是替换现有体系，而是：

> **以现有 memory 文件层 + LanceDB 为主轴，新增运行时状态层和桥接层，让系统更稳、更会联想、更能复用。**

---

## 2. 六层结构

```text
Layer 0: 会话启动入口
  AGENTS.md / MEMORY.md

Layer 1: 主账本层
  memory/*.md / memory/YYYY-MM/ / highlights / complete

Layer 2: 运行时状态层
  .working-memory/current-task.yaml

Layer 3: 执行态快照层
  .working-memory/archive/*.yaml

Layer 4: 高价值候选与桥接层
  archive/candidates/*.yaml
  episode-like summaries
  context packets

Layer 5: 长期结构化记忆层
  LanceDB (memory_store / memory_recall)
```

---

## 3. 核心数据流

```text
会话进行中
→ current-task
→ 任务完成
→ archive
→ candidate 筛选
→ episode-like 摘要
→ decision/fact/error 拆解
→ LanceDB
→ 复杂任务时再组装 context packet
```

---

## 4. 各层职责

### 4.1 主账本层
- 保存原始过程
- 人工整理
- 长期留痕
- 唯一文件真相源

### 4.2 运行时状态层
- 保存当前复杂任务推进状态
- 支持中断恢复
- 不直接进入长期记忆

### 4.3 archive 层
- 保存执行态快照
- 不直接等于 episode

### 4.4 candidate 层
- 筛掉低价值 archive
- 保留高价值任务经验候选

### 4.5 episode-like 层
- 将高价值 candidate 收束为可桥接摘要
- 仍不是新的长期真相源

### 4.6 LanceDB 层
- 保存稳定 `decision / fact / error`
- 用于长期检索与复用

---

## 5. 会话开始场景

每次新会话开始时，推荐读取链路为：

1. `IDENTITY.md`
2. `SOUL.md`
3. `USER.md`
4. `MEMORY.md`
5. `memory/INDEX.md`
6. 昨日与今日 `complete` 文件
7. 若存在 `.working-memory/current-task.yaml`，则加载当前运行时状态

当当前会话为复杂任务时，再补充：

```text
current-task -> candidate/episode-like -> memory_recall -> context packet
```

---

## 6. 检索策略

### 普通检索
- 直接 `memory_recall`
- 或查看 `memory/*.md`

### 增强检索
- 先看 `current-task`
- 再看 `candidate / episode-like`
- 最后查 LanceDB
- 手动生成 `context packet`

---

## 7. 定时任务闭环

记忆系统定时任务应覆盖：

- 每日整理
- 每日健康检查
- 每周归档
- 每月维护

并新增桥接层检查：

- current-task 是否异常悬挂
- candidate / episode-like 命名与配对是否正常
- LanceDB 检索链路是否仍可用

---

## 8. 系统边界

### 明确允许
- 增强现有 LanceDB 能力
- 引入 Working Memory 与 candidate 桥接层
- 手动组装 context packet

### 明确禁止
- 创造第二套长期真相源
- 自动注入 prompt
- 全量自动抽取原始 memory 文件
- 让 archive / candidate 全量直接进入长期记忆

---

## 9. 一句话总结

> 新记忆系统的本质，不是“加一堆新层”，而是让现有主账本、运行时状态、候选经验和 LanceDB 更有秩序地协同。
