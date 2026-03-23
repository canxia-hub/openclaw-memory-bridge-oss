# Episode Candidates

该目录用于存放从 `.working-memory/archive/` 中人工筛选出的高价值任务经验候选。

命名规范：
- `candidate-YYYY-MM-DD-task_id.yaml`

当前阶段：
- 仅允许人工创建
- 不自动写入 SurrealDB
- 不自动升级为 episodic memory

职责边界：
- `archive/` 保存执行态快照
- `candidates/` 保存高价值经验候选
- 后续 episodic memory 保存最终结构化任务经验
