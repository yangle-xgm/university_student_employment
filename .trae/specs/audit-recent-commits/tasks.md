# Tasks
- [ ] Task 1: 枚举过去 24 小时提交
  - [ ] SubTask 1.1: 执行 `git log --since='24 hours ago' --oneline --all`
  - [ ] SubTask 1.2: 记录每个提交的哈希、作者、时间与摘要
- [ ] Task 2: 分析每个提交的关键变更
  - [ ] SubTask 2.1: 通过 `git show <commit>` 获取变更文件列表与 diff
  - [ ] SubTask 2.2: 对关键文件（认证、数据初始化、SQL、核心业务逻辑）进行逐行审查
  - [ ] SubTask 2.3: 追踪调用链，识别上游输入与下游影响
- [ ] Task 3: 识别并确认高影响缺陷
  - [ ] SubTask 3.1: 按五类缺陷标准（数据完整性、并发、崩溃、安全、资源管理）评估变更
  - [ ] SubTask 3.2: 为每个可疑点构造具体触发场景，无法构造则不标记
- [ ] Task 4: 修复确认的缺陷并补充测试
  - [ ] SubTask 4.1: 对确认的缺陷实施最小化修复
  - [ ] SubTask 4.2: 添加或更新单元/集成测试覆盖缺陷行为
  - [ ] SubTask 4.3: 运行相关测试验证修复
- [ ] Task 5: 输出审计结论
  - [ ] SubTask 5.1: 汇总发现的缺陷与修复
  - [ ] SubTask 5.2: 若无缺陷，输出“过去 24 小时的提交中未发现关键缺陷。”

# Task Dependencies
- Task 2 depends on Task 1
- Task 3 depends on Task 2
- Task 4 depends on Task 3
- Task 5 depends on Task 3 and Task 4
