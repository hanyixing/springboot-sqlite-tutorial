# Changelog

All notable changes to this tutorial project will be documented in this file.

## [1.0.0-SNAPSHOT] - 2026-06-12

### Added
- Multi-module Maven project structure with parent POM dependency management
- Unified application configuration with environment profile separation (dev/test/prod)
- SQLite connection pool optimization via HikariCP (pool-size=1, WAL mode, busy_timeout)
- Build metadata in JAR artifacts (version, build timestamp, doc version)
- Spring Boot Application classes for all demo modules
- Environment-specific configuration files (application-dev/test/prod.yml)
- Root README with project overview and quick start guide
- Tutorial documentation version management

### Fixed
- Removed duplicate dependency declarations from child POMs
- Fixed demo03 entity using incorrect MyBatis-Plus annotation in JPA-only module
- Fixed data.sql multi-row INSERT for SQLite compatibility
- Standardized database file naming across modules

### Configuration
- All DB file paths parameterized via `DB_FILE` environment variable
- Active profile configurable via `SPRING_PROFILES_ACTIVE`
- SQL logging and DDL mode configurable per environment
- HikariCP tuned for SQLite single-writer constraint
