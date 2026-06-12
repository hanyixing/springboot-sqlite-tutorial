# Changelog

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/) 与 [语义化版本 SemVer](https://semver.org/lang/zh-CN/)。

## [1.0.0] - 2026-06-12

### Added
- 根 `pom.xml` 升级为聚合 + 父工程（`packaging=pom`、`<modules>`），统一管理 demo01–demo04。
- 父 POM 集中管理依赖版本（MyBatis-Plus 3.5.2、sqlite-jdbc 3.32.3.3、sqlite-dialect 0.1.1）与构建插件。
- 每个模块新增 `dev/test/prod` 三套环境配置（`application.yml` + `application-{dev,test,prod}.yml`）。
- 新增 SQLite HikariCP 连接池配置；prod 环境启用 WAL、`synchronous=NORMAL`、`busy_timeout`、`foreign_keys`。
- 构建产物加入版本与构建时间戳：`META-INF/build-info.properties` 及 `MANIFEST.MF` 元数据。
- 新增根 `README.md`、`CHANGELOG.md`、`.env.example`，并补全各模块 README（含版本头与变更记录）。

### Changed
- 各 demo 的 POM 改为继承统一父工程，去除重复的版本号、`java.version` 与编译插件配置。
- 统一坐标：`groupId=com.example`、`version=1.0.0-SNAPSHOT`。
- 统一 Java 版本为 8（修正父 POM 中与各模块不一致的 17 声明）。
- 数据库路径、连接池参数改为环境变量参数化，移除硬编码。

### Fixed
- 移除 `demo04` 中重复声明的 `spring-boot-starter` 依赖。
- 修复 `demo03` 失效的数据初始化：从已被移除的 `spring.datasource.initialization-mode` / `spring.datasource.data`
  迁移到 `spring.sql.init.*`，并设置 `spring.jpa.defer-datasource-initialization=true`，使 `data.sql` 在建表后正确执行。

[1.0.0]: #100---2026-06-12
