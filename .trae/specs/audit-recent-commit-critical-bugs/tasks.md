# Tasks

- [ ] Task 1: 审计并修复 `DataInitializer` 安全后门
  - [ ] SubTask 1.1: 阅读 `DataInitializer.java` 当前实现，确认硬编码密码与自动重置逻辑
  - [ ] SubTask 1.2: 移除运行时自动重置逻辑，保留可选的、不显式重置已存在账号的首次初始化能力
  - [ ] SubTask 1.3: 将默认密码配置外置到 `application.yml` 或通过 SQL 脚本固化，避免硬编码在 Java 源码中
  - [ ] SubTask 1.4: 编译验证 `employment-auth` 模块

- [ ] Task 2: 审计并修复 `AuthServiceImpl.login` 凭据泄露
  - [ ] SubTask 2.1: 阅读 `AuthServiceImpl.java` 登录方法
  - [ ] SubTask 2.2: 删除所有打印 `request.getPassword()`、`user.getPassword()` 的调试代码
  - [ ] SubTask 2.3: 编译验证 `employment-auth` 模块

- [ ] Task 3: 修复 SQL 初始化脚本中测试账号密码哈希
  - [ ] SubTask 3.1: 确认 `init.sql` 中 `admin`、`hr1`、`student1` 的哈希状态
  - [ ] SubTask 3.2: 为三个预置账号生成/写入统一可用的 BCrypt 哈希（如密码为同一默认值）
  - [ ] SubTask 3.3: 确保哈希可被当前 `PasswordEncoder` 正确匹配验证

- [ ] Task 4: 补充安全相关测试
  - [ ] SubTask 4.1: 编写 `AuthServiceImpl` 测试，断言登录流程不输出密码或哈希
  - [ ] SubTask 4.2: 编写 `DataInitializer` 测试，断言已存在用户的密码不被覆盖
  - [ ] SubTask 4.3: 运行 `employment-auth` 模块测试并确保通过

# Task Dependencies
- [Task 2] 可与 [Task 1] 并行执行
- [Task 3] 依赖 [Task 1] 的默认密码策略确定
- [Task 4] 依赖 [Task 1]、[Task 2]、[Task 3] 完成
