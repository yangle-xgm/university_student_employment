# Tasks
- [ ] Task 1: 识别过去 24 小时内的提交范围
  - [ ] SubTask 1.1: 执行 `git log --since="24 hours ago" --all` 获取提交列表
  - [ ] SubTask 1.2: 若列表为空，输出“过去 24 小时的提交中未发现关键缺陷。”并结束
  - [ ] SubTask 1.3: 若列表非空，记录每个提交的哈希、作者、时间及摘要

- [ ] Task 2: 逐条分析提交的潜在高影响缺陷
  - [ ] SubTask 2.1: 获取每个提交的 diff（`git show <hash>`）
  - [ ] SubTask 2.2: 对 Java/SQL/配置文件变更追踪调用链与下游影响
  - [ ] SubTask 2.3: 重点检查数据完整性、并发缺陷、崩溃路径、安全缺口、资源管理

- [ ] Task 3: 评估缺陷触发场景并决策
  - [ ] SubTask 3.1: 对可疑代码构造具体触发条件
  - [ ] SubTask 3.2: 无法构造可信触发条件的不报告
  - [ ] SubTask 3.3: 确认的高影响缺陷进入修复流程

- [ ] Task 4: 实施定向修复并补充测试（仅当发现确认缺陷时）
  - [ ] SubTask 4.1: 编写最小化修复
  - [ ] SubTask 4.2: 添加或更新测试覆盖缺陷行为
  - [ ] SubTask 4.3: 运行相关测试验证修复

# Task Dependencies
- [Task 2] depends on [Task 1]
- [Task 3] depends on [Task 2]
- [Task 4] depends on [Task 3]
