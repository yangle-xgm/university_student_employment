# Tasks

- [ ] Task 1: 识别审计范围
  - [ ] SubTask 1.1: 运行 `git log --since='24 hours ago' --oneline --all` 获取候选提交
  - [ ] SubTask 1.2: 确认当前分支与远程分支状态，避免遗漏未推送提交
  - [ ] SubTask 1.3: 输出待审计提交列表或空列表结论

- [ ] Task 2: 逐个提交执行高影响缺陷审计
  - [ ] SubTask 2.1: 对每个提交执行 `git show` 获取完整 diff 与元数据
  - [ ] SubTask 2.2: 检查数据完整性问题（数据损坏、截断、错误转换）
  - [ ] SubTask 2.3: 检查并发缺陷（竞态条件、死锁、不安全共享状态）
  - [ ] SubTask 2.4: 检查崩溃风险路径（空引用、未处理异常、关键流程）
  - [ ] SubTask 2.5: 检查安全缺口（认证绕过、输入校验、敏感数据处理）
  - [ ] SubTask 2.6: 检查资源管理问题（泄漏、无限循环、无界分配）
  - [ ] SubTask 2.7: 对可疑变更追踪上游调用方与下游影响

- [ ] Task 3: 对确认的 Bug 实施修复与测试（如不存在则跳过）
  - [ ] SubTask 3.1: 为每个确认 Bug 编写最小化修复
  - [ ] SubTask 3.2: 为每个修复添加或更新测试用例
  - [ ] SubTask 3.3: 运行相关测试验证修复

- [ ] Task 4: 输出审计结论
  - [ ] SubTask 4.1: 若发现 Bug，输出缺陷描述、触发场景、修复位置与测试覆盖
  - [ ] SubTask 4.2: 若未发现 Bug，输出 "过去 24 小时的提交中未发现关键缺陷。"

# Task Dependencies
- Task 2 依赖 Task 1
- Task 3 依赖 Task 2
- Task 4 依赖 Task 2 与 Task 3
