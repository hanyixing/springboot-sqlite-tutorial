# demo03 — Spring Data JPA + data.sql 初始化

> 版本: 1.0.0 ｜ 最后更新: 2026-06-12 ｜ Spring Boot 2.6.11 ｜ Java 8 ｜ sqlite-dialect 0.1.1

## 工程简介

演示用 **Spring Data JPA**（Hibernate）操作 SQLite，并在启动时通过 `data.sql` 初始化数据。

- 实体 `entity/User`（`adminId` → `admin_id`，`userName` → `user_name`），由 Hibernate 依据 `SQLiteDialect` 自动建表。
- 启动脚本 `src/main/resources/data.sql` 在建表后插入示例数据。
- 数据源 `jdbc:sqlite:${SQLITE_DB_PATH:tutorial03.db}`。

> 注意：本工程已将旧的 `spring.datasource.initialization-mode` / `spring.datasource.data`（Spring Boot 2.5 起被移除）迁移为
> `spring.sql.init.*`，并设置 `spring.jpa.defer-datasource-initialization: true`，确保 `data.sql` 在 Hibernate 建表**之后**执行。

## 运行方式

```bash
mvn -pl demo03 spring-boot:run                                   # dev：建表 + 执行 data.sql
mvn -pl demo03 spring-boot:run -Dspring-boot.run.profiles=test   # test：create-drop + 重新初始化
mvn -pl demo03 spring-boot:run -Dspring-boot.run.profiles=prod   # prod：不自动建表/初始化（迁移管理）
```

## 变更记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| 1.0.0 | 2026-06-12 | 纳入统一父 POM 管理；修复并迁移 data.sql 初始化到 `spring.sql.init.*`；新增 dev/test/prod 配置与连接池；构建产物加入版本与时间戳 |

## 延伸阅读

- [Spring Boot Database Initialization](https://docs.spring.io/spring-boot/docs/2.6.x/reference/html/howto.html#howto.data-initialization)
- [gwenn/sqlite-dialect](https://github.com/gwenn/sqlite-dialect)
