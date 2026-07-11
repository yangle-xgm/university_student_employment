# Tasks
- [ ] Task 1: 扫描并收集过去 24 小时内的提交列表
  - [ ] SubTask 1.1: 执行 `git log --since="24 hours ago" --all` 获取提交清单
  - [ ] SubTask 1.2: 若清单为空，直接输出预期结论并结束
- [ ] Task 2: 对每条提交执行高影响缺陷分析
  - [ ] SubTask 2.1: 查看提交 diff，识别数据完整性、并发、崩溃、安全、资源管理等方面的可疑变更
  - [ ] SubTask 2.2: 对可疑变更追踪上游调用方与下游影响，构造具体触发场景
  - [ ] SubTask 2.3: 若无法构造可信触发场景，则不予标记
- [ ] Task 3: 修复确认的缺陷（如存在）
  - [ ] SubTask 3.1: 实施最小化定向修复
  - [ ] SubTask 3.2: 添加或更新测试覆盖缺陷行为
- [ ] Task 4: 汇总并输出审计结论

# Task Dependencies
- [Task 2] depends on [Task 1]
- [Task 3] depends on [Task 2]
- [Task 4] depends on [Task 2] and [Task 3]
