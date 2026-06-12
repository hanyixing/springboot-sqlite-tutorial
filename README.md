# SpringBoot SQLite Tutorial

> **Version:** 1.0.0-SNAPSHOT | **Doc Version:** 1.0.0 | **Spring Boot:** 2.6.11 | **Java:** 1.8

## Project Overview

A multi-module Maven tutorial project demonstrating Spring Boot integration with SQLite database using different ORM frameworks.

## Module Structure

| Module | ORM Framework | Description |
|--------|--------------|-------------|
| `demo01` | MyBatis-Plus 3.5.2 | Basic CRUD with MyBatis-Plus, classpath-based SQLite DB |
| `demo02` | MyBatis-Plus 3.5.2 | Basic CRUD with MyBatis-Plus, file-based SQLite DB |
| `demo03` | JPA/Hibernate | Entity management with JPA, auto DDL and data initialization |
| `demo04` | MyBatis-Plus + JPA | Combined approach using both frameworks on the same entity |

## Tech Stack

- **Spring Boot** 2.6.11
- **Java** 1.8
- **SQLite** (sqlite-jdbc 3.32.3.3)
- **MyBatis-Plus** 3.5.2 (demo01, demo02, demo04)
- **Hibernate** with sqlite-dialect 0.1.1 (demo03, demo04)
- **HikariCP** connection pool (auto-configured, optimized for SQLite)
- **Lombok** for boilerplate reduction

## Quick Start

### Prerequisites
- JDK 1.8+
- Maven 3.6+

### Build All Modules
```bash
mvn clean package -DskipTests
```

### Run a Specific Module
```bash
# Development mode (default)
mvn -pl demo01 spring-boot:run

# Production mode
mvn -pl demo01 spring-boot:run -Dspring.profiles.active=prod

# Test mode
mvn -pl demo01 spring-boot:run -Dspring.profiles.active=test
```

### Run Tests
```bash
mvn test -Dspring.profiles.active=test
```

## Configuration Profiles

Each module supports three environment profiles:

| Profile | DB File | DDL Mode | SQL Logging | Use Case |
|---------|---------|----------|-------------|----------|
| `dev` (default) | `*-dev.db` | update | Enabled | Local development with verbose output |
| `test` | `:memory:` | create-drop | Disabled | Fast, isolated testing |
| `prod` | `*.db` | none | Disabled | Production with optimized settings |

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `SPRING_PROFILES_ACTIVE` | `dev` | Active Spring profile |
| `DB_FILE` | varies per module | SQLite database file path |
| `SHOW_SQL` | `false` | Show SQL statements (JPA modules) |
| `DDL_AUTO` | `update` | Hibernate DDL auto mode (JPA modules) |

## SQLite Optimization

The project includes SQLite-specific optimizations via HikariCP:

- **Connection Pool Size:** 1 (SQLite's file-level locking requires single-writer)
- **WAL Mode:** Enabled via `PRAGMA journal_mode=WAL` for concurrent reads
- **Busy Timeout:** 5 seconds via `PRAGMA busy_timeout=5000`
- **Synchronous Mode:** NORMAL in production for better write performance

## Build Artifacts

Each module produces an executable JAR with the following metadata in `META-INF/MANIFEST.MF`:
- `Build-Time` — Build timestamp
- `Tutorial-Version` — Project version
- `Doc-Version` — Documentation version
- `Implementation-Version` — Maven artifact version

Build info is also available at `META-INF/build-info.properties`.

## Project Structure

```
springboot-sqlite-tutorial/
├── pom.xml                    # Parent POM (dependency & plugin management)
├── CHANGELOG.md               # Version history
├── demo01/                    # MyBatis-Plus (classpath DB)
│   ├── pom.xml
│   └── src/main/
│       ├── java/              # Application, Entity, Mapper
│       └── resources/         # application*.yml, tutorial.db
├── demo02/                    # MyBatis-Plus (file DB)
│   ├── pom.xml
│   └── src/main/
│       ├── java/              # Application, Entity, Mapper
│       └── resources/         # application*.yml
├── demo03/                    # JPA/Hibernate
│   ├── pom.xml
│   └── src/main/
│       ├── java/              # Application, Entity
│       └── resources/         # application*.yml, data.sql
└── demo04/                    # MyBatis-Plus + JPA
    ├── pom.xml
    └── src/main/
        ├── java/              # Application, Entity, Mapper
        └── resources/         # application*.yml
```

## License

This project is for educational purposes.
