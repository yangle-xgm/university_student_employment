# 提交后正确性检查 Spec

## Why
代码审查可能遗漏高影响缺陷。本工具旨在扫描过去 24 小时内的提交，主动发现数据完整性、并发、崩溃、安全和资源管理方面的关键 Bug，并在确认后实施最小化修复。

## What Changes
- 引入对过去 24 小时 Git 提交的自动化/人工审查流程
- 仅针对高影响缺陷（数据丢失、崩溃、安全漏洞、严重功能退化）生成修复
- 对确认的缺陷补充回归测试
- 不引入大范围重构

## Impact
- Affected specs: 代码提交审查、缺陷修复、回归测试
- Affected code: 过去 24 小时内发生变更的源码、配置、SQL、前端文件

## ADDED Requirements
### Requirement: 提交扫描
The system SHALL retrieve all commits from the past 24 hours in the repository.

#### Scenario: 存在近期提交
- **WHEN** 仓库在过去 24 小时内有提交
- **THEN** 列出每个提交的 hash、时间、作者、提交信息

#### Scenario: 无近期提交
- **WHEN** 仓库在过去 24 小时内无提交
- **THEN** 输出 "过去 24 小时的提交中未发现关键缺陷。"

### Requirement: 高影响缺陷识别
The system SHALL analyze each changed file's diff and trace execution paths to identify defects in the following categories:
- 数据完整性：数据损坏、静默截断、错误的数据转换
- 并发缺陷：竞态条件、死锁、不安全的共享状态
- 崩溃风险路径：关键流程中的空引用/未定义引用、未处理的异常
- 安全缺口：认证或权限绕过、输入校验遗漏
- 资源管理：泄漏（内存、文件句柄、连接）、无限循环或无界分配

#### Scenario: 可疑变更
- **WHEN** 发现潜在风险代码
- **THEN** 构造具体的触发场景；若无法构造，则不进行修复

### Requirement: 最小化修复
The system SHALL implement targeted, high-confidence fixes for confirmed bugs only.

#### Scenario: 确认 Bug
- **WHEN** 缺陷可被具体触发场景复现或逻辑上必然发生
- **THEN** 实施最小化修复，并添加/更新回归测试覆盖缺陷行为

#### Scenario: 未确认风险
- **WHEN** 仅存在可疑模式但无具体触发场景
- **THEN** 不修复、不报告为 Bug

## MODIFIED Requirements
无

## REMOVED Requirements
无
