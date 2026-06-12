# demo04 - MyBatis-Plus + JPA Combined with SQLite

## Description

Demonstrates using **both MyBatis-Plus and JPA/Hibernate simultaneously** on the same entity. This shows how the two frameworks can coexist in a single module.

## Dependencies

| Dependency | Purpose |
|-----------|---------|
| `spring-boot-starter` | Core Spring Boot (from parent) |
| `mybatis-plus-boot-starter` 3.5.2 | MyBatis-Plus ORM |
| `spring-boot-starter-data-jpa` | JPA/Hibernate ORM |
| `sqlite-dialect` 0.1.1 | SQLite dialect for Hibernate |
| `sqlite-jdbc` 3.32.3.3 | SQLite driver (from parent) |

## Key Features

- Dual-annotated entity: JPA `@Entity` + MyBatis-Plus `@TableId`
- `UserMapper extends BaseMapper<User>` for MyBatis-Plus CRUD
- JPA auto DDL and repository support
- Unified HikariCP connection pool shared by both frameworks
- SQLite WAL mode for concurrent read performance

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
| `adminId` | Long | admin_id |
| `userName` | String | user_name |
