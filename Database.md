# Database

The application runs on PostgreSQL 13. You'll have to install and provide an instance by yourself.

## Connections
### event_planner

The main database's being called `event_planner`. While in `dev` profile the application will try to
connect using the default port (5432) and the user `event_planner:event_planner_password`.

You can always override the default configuration using environment variables. They will be picked
up by Spring in the `application-prod.yml`:
```yml
spring:
  datasource:
    url: ${APPL_JDBC_URL:${APPL_JDBC_USERNAME}}
    username: ${APPL_JDBC_USERNAME}
    password: ${APPL_JDBC_PASSWORD:${APPL_JDBC_USERNAME}}
```

### event_planner_integration

The application uses a separate database connection during the integration tests. The database's
being called `event_planner_integration`, but port and user remain the same.

## Migrations

The application uses [Flyway](https://flywaydb.org/) for database migrations. It's all configured
and will happen automatically on application startup.

> Note 1: It's unsecure to use a single database connection for Flyway and the application in
production! Use `$APPL_FLYWAY_USER` and `$APPL_FLYWAY_PASSWORD` to configure a second connection.

> Note 2: We're aware of the fact that the automatic migration does not scale! But it's enough for
the moment.

## Schema

The following schema will be created using Flyway:
![Database Schema](images/20201020_schema_event_planner.png?raw)
