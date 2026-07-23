# Tasks
- [x] Task 1: 加载上下文并确认待检查提交范围
  - [x] SubTask 1.1: 列出 .trae/specs 下现有 spec，确认无重复变更
  - [x] SubTask 1.2: 执行 git log --since="24 hours ago" 获取待检查提交
- [x] Task 2: 对过去 24 小时内提交进行影响分析
  - [x] SubTask 2.1: 确认过去 24 小时内无新增提交，无需逐条 diff
  - [x] SubTask 2.2: 因无提交，高影响维度排查无对象
- [x] Task 3: 报告检查结果
  - [x] SubTask 3.1: 无 Bug 需修复
  - [x] SubTask 3.2: 输出明确结论

# Task Dependencies
- [Task 2] depends on [Task 1]
- [Task 3] depends on [Task 2]
