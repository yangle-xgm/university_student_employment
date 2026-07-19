# Checklist

- [ ] `DataInitializer` 不再包含硬编码的 `admin`/`hr1` 默认密码 `123456`
- [ ] `DataInitializer` 不在应用启动时自动检测并重置已存在用户的密码
- [ ] `AuthServiceImpl.login` 不通过 `System.out.println` 输出明文密码或密码哈希
- [ ] `init.sql` 中 `admin`、`hr1`、`student1` 的密码哈希统一且可被认证通过
- [ ] 新增/更新测试覆盖登录凭据不泄露场景
- [ ] 新增/更新测试覆盖启动时不覆盖已有密码场景
- [ ] `employment-auth` 模块编译与测试通过
