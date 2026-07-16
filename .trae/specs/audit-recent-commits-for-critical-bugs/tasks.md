# Tasks
- [ ] Task 1: 获取过去 24 小时内的提交记录
  - [ ] SubTask 1.1: 确认当前目录为 Git 仓库
  - [ ] SubTask 1.2: 使用 git log 获取过去 24 小时内所有 commit（含 SHA、作者、时间、标题、受影响文件）
  - [ ] SubTask 1.3: 若范围内无提交，直接输出结论并结束

- [ ] Task 2: 分析每笔提交的关键缺陷风险
  - [ ] SubTask 2.1: 对每笔提交生成 diff，标记数据完整性、并发、崩溃、安全、资源管理相关变更
  - [ ] SubTask 2.2: 对可疑变更追踪完整执行路径，构造具体触发场景
  - [ ] SubTask 2.3: 记录所有高置信度缺陷及对应触发条件

- [ ] Task 3: 对确认缺陷实施最小化修复并补充测试
  - [ ] SubTask 3.1: 按缺陷优先级逐个实施定向代码修复
  - [ ] SubTask 3.2: 为每个修复添加或更新测试用例
  - [ ] SubTask 3.3: 运行相关测试验证修复

- [ ] Task 4: 输出审计结论
  - [ ] SubTask 4.1: 汇总已修复缺陷及测试结果
  - [ ] SubTask 4.2: 若未发现关键缺陷，输出“过去 24 小时的提交中未发现关键缺陷。”

# Task Dependencies
- [Task 2] depends on [Task 1]
- [Task 3] depends on [Task 2]
- [Task 4] depends on [Task 2] 和 [Task 3]
