# demo04 — JPA 与 MyBatis-Plus 混合使用

> 版本: 1.0.0 ｜ 最后更新: 2026-06-12 ｜ Spring Boot 2.6.11 ｜ Java 8 ｜ MyBatis-Plus 3.5.2 ｜ sqlite-dialect 0.1.1

## 工程简介

综合示例：同一个 SQLite 库上**同时使用 JPA 实体映射与 MyBatis-Plus Mapper**。

- 实体 `entity/User`（`@Entity(name="user")`，字段 `admin_id` / `user_name`）由 Hibernate 建表。
- `mapper/UserMapper extends BaseMapper<User>` 提供 MyBatis-Plus 查询能力（测试 `selectList`）。
- 附带示例数据文件 `user.csv`，可作为手工导入素材。
- 数据源 `jdbc:sqlite:${SQLITE_DB_PATH:tutorial04.db}`。

## 运行方式

```bash
mvn -pl demo04 spring-boot:run                                   # dev（默认）
mvn -pl demo04 spring-boot:run -Dspring-boot.run.profiles=prod   # prod：WAL + 大连接池，不自动建表
```

## 变更记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| 1.0.0 | 2026-06-12 | 纳入统一父 POM 管理；移除重复依赖；新增 dev/test/prod 配置与连接池；prod 启用 WAL；构建产物加入版本与时间戳 |

## 延伸阅读

- [MyBatis-Plus 与 JPA 混用注意事项](https://baomidou.com/)
- [Hibernate Naming Strategies](https://docs.jboss.org/hibernate/orm/5.6/userguide/html_single/Hibernate_User_Guide.html#naming)
