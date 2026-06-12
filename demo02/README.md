# demo02 — MyBatis-Plus 操作文件数据库

> 版本: 1.0.0 ｜ 最后更新: 2026-06-12 ｜ Spring Boot 2.6.11 ｜ Java 8 ｜ MyBatis-Plus 3.5.2 ｜ sqlite-jdbc 3.32.3.3

## 工程简介

在 demo01 的基础上，把只读的打包数据库换成**可写的文件数据库**。

- 数据源指向工作目录下的文件库 `jdbc:sqlite:${SQLITE_DB_PATH:tutorial.db}`。
- 实体与 Mapper 与 demo01 相同（`User{id,name}` + `UserMapper`）。
- 适合演示真实的读写场景，可结合 test/prod 环境观察连接池与 WAL 行为。

关键文件：`src/main/resources/application-dev.yml`、`application-prod.yml`。

## 运行方式

```bash
mvn -pl demo02 spring-boot:run                                   # dev（默认）
mvn -pl demo02 spring-boot:run -Dspring-boot.run.profiles=prod   # prod：WAL + 大连接池
SQLITE_DB_PATH=./data/my.db mvn -pl demo02 spring-boot:run       # 自定义库路径
```

## 变更记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| 1.0.0 | 2026-06-12 | 纳入统一父 POM 版本管理；新增 dev/test/prod 配置与 HikariCP 连接池；prod 启用 WAL/busy_timeout；构建产物加入版本与时间戳 |

## 延伸阅读

- [SQLite WAL 模式](https://www.sqlite.org/wal.html)
- [HikariCP 配置项](https://github.com/brettwooldridge/HikariCP#configuration-knobs-baby)
