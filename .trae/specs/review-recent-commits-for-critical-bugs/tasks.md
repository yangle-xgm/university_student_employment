# Tasks
- [ ] Task 1: 获取过去 24 小时提交列表：执行 `git log --since="24 hours ago"` 并提取提交哈希、作者、时间、消息。
  - [ ] SubTask 1.1: 检查仓库 git 状态与可访问性。
  - [ ] SubTask 1.2: 运行时间限定日志命令并解析结果。
- [ ] Task 2: 获取每次提交的 diff 与变更文件：使用 `git show <hash>` 或 `git diff <parent>..<hash>` 收集完整 diff。
  - [ ] SubTask 2.1: 对 Task 1 中的每个提交生成 diff。
  - [ ] SubTask 2.2: 记录新增、修改、删除文件列表。
- [ ] Task 3: 高影响缺陷初审：逐文件检查变更，标记涉及数据完整性、并发、崩溃路径、安全、资源管理的可疑代码。
  - [ ] SubTask 3.1: 扫描 Java 后端代码中的可疑变更。
  - [ ] SubTask 3.2: 扫描 Vue/JS 前端代码中的可疑变更。
  - [ ] SubTask 3.3: 扫描 XML Mapper / SQL / 配置中的可疑变更。
- [ ] Task 4: 可疑变更执行路径追踪：对初审标记的每一处代码，追踪调用链、输入来源、异常处理与时序条件，确认是否存在可构造的触发场景。
  - [ ] SubTask 4.1: 为每个可疑点构造最小触发条件。
  - [ ] SubTask 4.2: 排除无法构造触发条件的问题。
- [ ] Task 5: 修复确认的关键 Bug：对确认的问题实施最小化、定向修复。
  - [ ] SubTask 5.1: 修改对应源码。
  - [ ] SubTask 5.2: 添加或更新单元/集成测试覆盖缺陷行为。
- [ ] Task 6: 输出检查结论：若未发现关键 Bug，输出“过去 24 小时的提交中未发现关键缺陷。”；若发现，汇总问题、修复与验证结果。

# Task Dependencies
- Task 2 depends on Task 1
- Task 3 depends on Task 2
- Task 4 depends on Task 3
- Task 5 depends on Task 4
- Task 6 depends on Task 5（或 Task 4 若无确认 Bug）
