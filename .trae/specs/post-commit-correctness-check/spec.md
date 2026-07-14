# 提交后正确性检查 Spec

## Why
代码审查可能遗漏高影响缺陷。本工具专注于分析最近 24 小时内的提交，主动发现可能导致数据丢失、应用崩溃、安全漏洞或严重功能退化的关键 Bug，并实施最小化修复。

## What Changes
- 分析过去 24 小时内的 Git 提交
- 识别高影响缺陷：数据完整性、并发缺陷、崩溃风险、安全缺口、资源管理问题
- 对确认的 Bug 实施最小化定向修复并补充测试
- 未发现关键 Bug 时，明确报告无缺陷

## Impact
- Affected specs: 代码正确性、稳定性、安全性
- Affected code: 过去 24 小时内所有变更的文件

## ADDED Requirements
### Requirement: 提交范围识别
The system SHALL 获取当前工作区过去 24 小时内的所有 Git 提交及其变更文件。

#### Scenario: 成功识别
- **WHEN** 用户发起提交后正确性检查
- **THEN** 系统列出过去 24 小时内的提交哈希、消息及受影响的文件路径

### Requirement: 高影响缺陷检测
The system SHALL 针对每个变更追踪完整执行路径，识别数据完整性、并发、崩溃、安全、资源管理类缺陷。

#### Scenario: 发现关键 Bug
- **WHEN** 某提交引入了可导致数据损坏、崩溃、安全漏洞或严重功能退化的代码
- **THEN** 系统能描述具体的触发场景，并输出修复方案

#### Scenario: 未发现关键 Bug
- **WHEN** 所有提交均不存在上述高影响缺陷
- **THEN** 系统输出：“过去 24 小时的提交中未发现关键缺陷。”

### Requirement: 最小化修复
The system SHALL 对确认的 Bug 实施最小化、高置信度的定向修复，并添加或更新测试覆盖缺陷行为。

#### Scenario: 修复关键 Bug
- **WHEN** 已确认某关键 Bug
- **THEN** 修复仅针对该缺陷，不混入大范围重构，并补充回归测试

## MODIFIED Requirements
无

## REMOVED Requirements
无
