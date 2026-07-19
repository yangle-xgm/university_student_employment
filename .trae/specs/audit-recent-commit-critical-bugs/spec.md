# 过去24小时提交关键缺陷审计与修复 Spec

## Why
过去24小时内仓库的唯一提交（`921c2ac`）引入了就业平台初始代码库。经初步审查，认证模块存在高影响安全问题：硬编码默认凭据并在每次启动时自动重置管理员密码，同时在登录流程中打印明文密码与哈希值。这些问题构成安全后门、凭据泄露与功能退化风险，必须定向修复。

## What Changes
- **修复 `DataInitializer` 硬编码默认密码与自动重置逻辑**：移除运行时根据固定哈希自动重置 `admin`/`hr1` 密码的行为，避免形成已知默认口令的后门。
- **修复 `AuthServiceImpl.login` 凭据泄露**：删除登录调试代码，禁止在日志/控制台输出用户明文密码与数据库密码哈希。
- **修复 SQL 初始化脚本中测试账号密码哈希不一致**：为 `admin`、`hr1`、`student1` 提供统一可用的 BCrypt 哈希，或在初始化脚本中直接使用 `PasswordEncoder` 生成正确哈希，避免部分账号无法登录。
- **新增/更新测试**：覆盖登录调试信息不泄露、初始化逻辑不覆盖用户自定义密码等关键行为。
- **BREAKING**: 移除 `DataInitializer` 的运行时密码重置能力后，若数据库中仍存在旧无效哈希，需通过显式迁移脚本或手动重置修复，而不再由应用自动修复。

## Impact
- Affected specs: 用户认证、数据初始化、系统安全基线
- Affected code:
  - `backend/employment-auth/src/main/java/com/example/employment/auth/config/DataInitializer.java`
  - `backend/employment-auth/src/main/java/com/example/employment/auth/service/impl/AuthServiceImpl.java`
  - `backend/sql/init.sql`
  - 相关测试文件

## ADDED Requirements
### Requirement: 安全的数据初始化
系统 SHALL 仅在首次初始化或显式数据迁移时设置默认账号密码，不得在每次应用启动时无条件检测并重写已存在用户的密码。

#### Scenario: 应用重启不覆盖用户密码
- **GIVEN** 用户 `admin` 已存在且密码已被管理员修改
- **WHEN** 应用重新启动
- **THEN** `admin` 的密码保持原值，不被重置为任何硬编码默认值

### Requirement: 登录凭据不泄露
系统 SHALL 在登录认证流程中不将用户输入的明文密码、数据库存储的密码哈希输出到控制台、日志或任何外部可观测介质。

#### Scenario: 登录失败不泄露凭据
- **GIVEN** 用户提交任意用户名/密码
- **WHEN** 认证失败或成功
- **THEN** 控制台/日志中不包含该用户的明文密码或密码哈希

## MODIFIED Requirements
### Requirement: 测试账号可登录
原提交声称修复 `admin`/`hr1` 登录密码问题，但 `student1` 仍使用同一“无效”哈希且未被 `DataInitializer` 处理。修改后，所有预置测试账号在初始化后均能使用统一公布的默认密码登录，或明确标记为需单独配置。

## REMOVED Requirements
### Requirement: 运行时自动检测并重置无效密码哈希
**Reason**: 运行时无条件重置特定账号密码会形成持久性默认口令后门，任何获得旧哈希或重置数据库的部署都将重新暴露已知口令，违反最小权限与不可预测口令原则。
**Migration**: 在 `init.sql` 中直接写入正确的 BCrypt 哈希；生产环境首次部署后要求强制修改默认密码，后续密码修改通过管理员/用户自助流程完成。
