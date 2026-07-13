# Tasks

- [ ] Task 1: 实现提交检索模块
  - [ ] SubTask 1.1: 获取过去 24 小时的 Git 提交列表（含作者、时间、消息）
  - [ ] SubTask 1.2: 提取每次提交的变更文件与 diff 内容
  - [ ] SubTask 1.3: 处理空仓库或无提交情况并给出友好提示

- [ ] Task 2: 实现差异解析与高影响模式识别
  - [ ] SubTask 2.1: 解析 diff 为结构化变更单元（文件、行范围、新增/删除代码）
  - [ ] SubTask 2.2: 定义五类高影响缺陷的风险模式与启发式规则
  - [ ] SubTask 2.3: 对每次提交计算风险分类与优先级

- [ ] Task 3: 实现执行路径追踪器
  - [ ] SubTask 3.1: 建立代码索引以支持跨文件调用关系查询
  - [ ] SubTask 3.2: 对可疑变更追踪上游调用方与下游影响
  - [ ] SubTask 3.3: 生成从入口到潜在缺陷点的调用链报告

- [ ] Task 4: 实现触发场景验证器
  - [ ] SubTask 4.1: 对每处可疑变更构造最小触发条件
  - [ ] SubTask 4.2: 过滤无法构造可信触发场景的误报
  - [ ] SubTask 4.3: 为确认的缺陷生成人类可读的场景描述

- [ ] Task 5: 实现修复工作流
  - [ ] SubTask 5.1: 根据缺陷类型选择最小化修复策略
  - [ ] SubTask 5.2: 生成并应用定向代码修改
  - [ ] SubTask 5.3: 验证修复不会引入新的编译或测试失败

- [ ] Task 6: 实现回归测试生成
  - [ ] SubTask 6.1: 为每个确认的缺陷生成复现测试
  - [ ] SubTask 6.2: 将测试集成到现有测试套件
  - [ ] SubTask 6.3: 确保修复前测试失败、修复后测试通过

- [ ] Task 7: 实现最终报告与默认结论
  - [ ] SubTask 7.1: 汇总所有确认的缺陷、修复与测试
  - [ ] SubTask 7.2: 未发现关键缺陷时输出标准结论
  - [ ] SubTask 7.3: 提供命令行入口与退出码约定

# Task Dependencies
- [Task 3] depends on [Task 2]
- [Task 4] depends on [Task 3]
- [Task 5] depends on [Task 4]
- [Task 6] depends on [Task 5]
- [Task 7] depends on [Task 6]
