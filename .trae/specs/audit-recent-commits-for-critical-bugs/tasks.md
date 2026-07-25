# Tasks

- [ ] Task 1: 获取过去 24 小时提交清单
  - [ ] SubTask 1.1: 使用 `git log --since="24 hours ago" --pretty=format:"%H|%ai|%an|%s"` 获取提交元数据
  - [ ] SubTask 1.2: 对每个提交使用 `git show --stat` 提取变更文件列表与变更摘要
  - [ ] SubTask 1.3: 输出提交清单并确认时间窗口覆盖完整

- [ ] Task 2: 对变更文件进行高影响缺陷定向审计
  - [ ] SubTask 2.1: 逐条阅读 diff，标记涉及数据库写入、用户输入、共享状态、认证授权、资源申请的变更
  - [ ] SubTask 2.2: 对每处可疑变更，使用 SearchCodebase/Grep/Read 追踪上游调用方与下游影响
  - [ ] SubTask 2.3: 针对数据完整性、并发、崩溃、安全、资源管理五类风险，记录可疑点与触发场景分析

- [ ] Task 3: 评估并确认关键 Bug
  - [ ] SubTask 3.1: 对每个可疑点判断是否能构造具体、可信的触发场景
  - [ ] SubTask 3.2: 将可构造触发场景的缺陷标记为“确认的关键 Bug”
  - [ ] SubTask 3.3: 对无法构造触发场景的问题仅作观察记录，不纳入修复范围

- [ ] Task 4: 实施最小化修复与测试覆盖（仅当存在确认 Bug 时执行）
  - [ ] SubTask 4.1: 针对每个确认 Bug 修改最小范围代码
  - [ ] SubTask 4.2: 为每个确认 Bug 添加或更新单元测试/集成测试，覆盖触发场景
  - [ ] SubTask 4.3: 运行相关测试，确保修复不破坏现有行为

- [ ] Task 5: 输出审计结论
  - [ ] SubTask 5.1: 若未发现关键缺陷，输出“过去 24 小时的提交中未发现关键缺陷。”并列出审计范围
  - [ ] SubTask 5.2: 若发现关键缺陷，输出缺陷清单、触发场景、修复位置与测试覆盖情况

# Task Dependencies
- Task 2 depends on Task 1
- Task 3 depends on Task 2
- Task 4 depends on Task 3（仅在存在确认 Bug 时执行）
- Task 5 depends on Task 3 与 Task 4
