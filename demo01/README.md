# demo01 — MyBatis-Plus 操作打包数据库

> 版本: 1.0.0 ｜ 最后更新: 2026-06-12 ｜ Spring Boot 2.6.11 ｜ Java 8 ｜ MyBatis-Plus 3.5.2 ｜ sqlite-jdbc 3.32.3.3

## 工程简介

最小化示例：演示如何用 **MyBatis-Plus** 操作随 jar 一起打包的 SQLite 数据库。

- 数据源指向 classpath 资源库 `jdbc:sqlite::resource:tutorial.db`（只读，随 `src/main/resources/tutorial.db` 发布）。
- 实体 `entity/User`（`id`、`name`）+ `mapper/UserMapper extends BaseMapper<User>`，无需编写 SQL 即可 CRUD。
- 测试 `mapper/UserMapperTest` 演示 `selectList` 与 `insert`。

关键文件：`src/main/java/com/example/demo01/mapper/UserMapper.java`、`src/main/resources/application-dev.yml`。

## 运行方式

```bash
# 默认 dev 环境（沿用打包数据库）
mvn -pl demo01 spring-boot:run

# 指定环境
mvn -pl demo01 spring-boot:run -Dspring-boot.run.profiles=prod
```

环境变量（见根目录 `.env.example`）：`SPRING_PROFILES_ACTIVE`、`SQLITE_DB_PATH`、`DB_POOL_MAX`。

## 变更记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| 1.0.0 | 2026-06-12 | 纳入统一父 POM 版本管理；新增 dev/test/prod 配置与 HikariCP 连接池；构建产物加入版本号与构建时间戳 |

## 延伸阅读

- [MyBatis-Plus 官方文档](https://baomidou.com/)
- [xerial/sqlite-jdbc](https://github.com/xerial/sqlite-jdbc)
