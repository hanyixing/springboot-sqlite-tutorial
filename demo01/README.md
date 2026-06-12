# demo01 - MyBatis-Plus with SQLite (Classpath DB)

## Description

Demonstrates basic CRUD operations using **MyBatis-Plus** with a SQLite database loaded from the classpath resource.

## Dependencies

| Dependency | Purpose |
|-----------|---------|
| `spring-boot-starter` | Core Spring Boot (from parent) |
| `mybatis-plus-boot-starter` 3.5.2 | ORM framework |
| `sqlite-jdbc` 3.32.3.3 | SQLite driver (from parent) |

## Key Features

- `UserMapper extends BaseMapper<User>` for zero-code CRUD
- Classpath-based SQLite DB (`:resource:tutorial.db`)
- Underscore-to-camelCase mapping enabled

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
