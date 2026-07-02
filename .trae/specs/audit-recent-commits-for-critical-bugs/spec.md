# 提交后正确性检查 Spec

## Why
代码审查可能遗漏高影响缺陷。需要对最近 24 小时内的提交进行定向审计，发现数据丢失、应用崩溃、安全漏洞或严重功能退化等关键 Bug，并在确认后实施最小化修复。

## What Changes
- 对过去 24 小时内的 git 提交进行差异审查
- 追踪可疑变更的完整执行路径（上游调用方与下游影响）
- 对确认的高影响 Bug 实施定向修复并补充测试
- 未发现关键 Bug 时输出明确结论

## Impact
- Affected specs: 代码质量、安全性、稳定性
- Affected code: 过去 24 小时内变更的文件与模块

## ADDED Requirements
### Requirement: 提交审计
The system SHALL 审计过去 24 小时内的所有提交，识别以下高影响缺陷类别：

#### Scenario: 发现关键缺陷
- **WHEN** 某提交存在数据完整性、并发、崩溃、安全或资源管理问题
- **THEN** 输出具体触发场景、影响范围、修复方案，并实施最小化修复与测试

#### Scenario: 未发现关键缺陷
- **WHEN** 过去 24 小时内无提交，或提交经审查后无高影响缺陷
- **THEN** 输出："过去 24 小时的提交中未发现关键缺陷。"

## MODIFIED Requirements
无

## REMOVED Requirements
无
