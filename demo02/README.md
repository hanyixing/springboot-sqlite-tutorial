# demo02 - MyBatis-Plus with SQLite (File-based DB)

## Description

Demonstrates basic CRUD operations using **MyBatis-Plus** with a file-based SQLite database. This variant shows how to use a SQLite database file in the working directory.

## Dependencies

| Dependency | Purpose |
|-----------|---------|
| `spring-boot-starter` | Core Spring Boot (from parent) |
| `mybatis-plus-boot-starter` 3.5.2 | ORM framework |
| `sqlite-jdbc` 3.32.3.3 | SQLite driver (from parent) |

## Key Features

- `UserMapper extends BaseMapper<User>` for zero-code CRUD
- File-based SQLite DB (`tutorial.db` in working directory)
- WAL mode enabled for concurrent read performance

## How to Run

```bash
# Development
mvn spring-boot:run

# Production
mvn spring-boot:run -Dspring.profiles.active=prod

# Test
mvn test -Dspring.profiles.active=test
```

## Entity: User

| Field | Type | DB Column |
|-------|------|-----------|
| `id` | Long | id |
| `name` | String | name |
