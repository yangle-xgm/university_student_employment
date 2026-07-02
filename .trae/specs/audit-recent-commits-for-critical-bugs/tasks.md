# Tasks
- [x] Task 1: 获取过去 24 小时提交列表 - 使用 git log 提取提交哈希、时间与摘要
- [x] Task 2: 审查提交差异 - 若存在提交，逐条检查 diff 并追踪可疑变更的执行路径
- [x] Task 3: 判定是否存在关键缺陷 - 仅报告可构造具体触发场景的高影响 Bug
- [ ] Task 4: 实施修复与测试（如确认缺陷）- 对确认 Bug 进行最小化修复并补充/更新测试
- [x] Task 5: 输出审计结论 - 报告发现的关键缺陷，或输出无缺陷结论

# Task Dependencies
- [Task 2] depends on [Task 1]
- [Task 3] depends on [Task 2]
- [Task 4] depends on [Task 3]
- [Task 5] depends on [Task 3] 与 [Task 4]
