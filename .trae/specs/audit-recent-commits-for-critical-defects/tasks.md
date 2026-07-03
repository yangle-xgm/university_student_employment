# Tasks
- [ ] Task 1: 获取过去 24 小时提交列表：执行 git log 拉取提交 SHA、作者、时间、消息，确认是否有可审计内容。
- [ ] Task 2: 逐条审阅 diff：对每条提交运行 git show，聚焦数据完整性、并发、崩溃、安全、资源管理五类风险。
- [ ] Task 3: 追踪可疑变更的执行路径：对可疑 diff 使用 SearchCodebase / Grep / Read 追踪调用链与下游影响，构造具体触发场景。
- [ ] Task 4: 评估并报告：确认是否存在具备具体触发场景的关键 Bug；若不存在，输出“过去 24 小时的提交中未发现关键缺陷。”
- [ ] Task 5: 修复确认的 Bug（如存在）：实施最小化定向修复，并添加/更新回归测试。
- [ ] Task 6: 验证修复（如存在）：运行相关测试，确认修复有效且无回归。

# Task Dependencies
- [Task 2] depends on [Task 1]
- [Task 3] depends on [Task 2]
- [Task 4] depends on [Task 3]
- [Task 5] depends on [Task 4]（仅当发现关键 Bug 时）
- [Task 6] depends on [Task 5]（仅当执行修复时）
