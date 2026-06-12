# SQLite Tutorial Suite

> 版本: 1.0.0 ｜ Spring Boot 2.6.11 ｜ Java 8 ｜ Maven 多模块（统一父 POM 管理）

一套循序渐进的 SQLite + Spring Boot 教学示例，由根 `pom.xml` 作为父工程统一管理依赖版本、
构建插件与构建元数据。

## 模块索引

| 模块 | 主题 | 关键技术 | 数据库 |
| --- | --- | --- | --- |
| [demo01](demo01/README.md) | MyBatis-Plus 操作打包数据库 | MyBatis-Plus | classpath 资源库（只读） |
| [demo02](demo02/README.md) | MyBatis-Plus 操作文件数据库 | MyBatis-Plus | 文件库（可写） |
| [demo03](demo03/README.md) | JPA + data.sql 初始化 | Spring Data JPA | 文件库 + 启动初始化 |
| [demo04](demo04/README.md) | JPA 与 MyBatis-Plus 混用 | JPA + MyBatis-Plus | 文件库 |

## 构建

```bash
# 构建并测试全部模块（reactor）
mvn clean package

# 查看依赖版本是否统一、有无冲突
mvn -pl demo04 dependency:tree
```

所有模块共享父 POM 中集中管理的版本：MyBatis-Plus `3.5.2`、sqlite-jdbc `3.32.3.3`、sqlite-dialect `0.1.1`。
各 demo 的 POM 不再重复声明版本号。

## 运行与环境配置

每个模块提供三套环境：`dev`（默认）/ `test` / `prod`，对应 `application.yml` 基础配置 +
`application-{dev,test,prod}.yml`。通过 `SPRING_PROFILES_ACTIVE` 或 `-Dspring-boot.run.profiles=` 切换：

```bash
mvn -pl demo02 spring-boot:run                                   # dev
mvn -pl demo02 spring-boot:run -Dspring-boot.run.profiles=prod   # prod
```

- `dev`：贴近原教程行为，小连接池，打开 `show-sql`。
- `test`：独立的测试库，JPA `create-drop`。
- `prod`：可写文件库，启用 SQLite WAL / `synchronous=NORMAL` / `busy_timeout`，更大连接池，关闭 `show-sql`。

数据库路径、连接池大小等通过环境变量参数化，避免在配置文件中硬编码。可参考 [`.env.example`](.env.example)。

## 构建元数据（版本与时间戳）

`mvn package` 后，每个模块的 jar 都包含：

- `META-INF/build-info.properties`：由 `spring-boot-maven-plugin` 的 `build-info` 生成，含 `build.version`、`build.time`、`java.version` 等，可通过 `BuildProperties` Bean 读取。
- `MANIFEST.MF`：含 `Implementation-Version`、`Build-Time`、`Build-Jdk`、`Built-By`，便于追踪与回滚。

## 版本策略

- 遵循 [语义化版本 SemVer](https://semver.org/lang/zh-CN/)；当前 `1.0.0-SNAPSHOT`。
- 变更记录见 [CHANGELOG.md](CHANGELOG.md)，各模块文档亦含独立的「变更记录」表。
