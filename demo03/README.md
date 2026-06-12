# demo03 - JPA/Hibernate with SQLite

## Description

Demonstrates entity management using **JPA/Hibernate** with SQLite. Features auto DDL generation and data initialization via `data.sql`.

## Dependencies

| Dependency | Purpose |
|-----------|---------|
| `spring-boot-starter` | Core Spring Boot (from parent) |
| `spring-boot-starter-data-jpa` | JPA/Hibernate ORM |
| `sqlite-dialect` 0.1.1 | SQLite dialect for Hibernate |
| `sqlite-jdbc` 3.32.3.3 | SQLite driver (from parent) |

## Key Features

- Full JPA entity with `@Entity`, `@Table`, `@Column` annotations
- Hibernate SQLite dialect integration
- Auto DDL (`ddl-auto: update` in dev, `none` in prod)
- Data initialization via `data.sql` (dev only)
- Standard naming strategy (no snake_case conversion)

## How to Run

```bash
# Development (with SQL logging)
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

## Data Initialization

The `data.sql` file inserts sample users on startup (dev profile only):
```sql
INSERT INTO user (user_name) VALUES ('James');
INSERT INTO user (user_name) VALUES ('Hopbourn');
```
