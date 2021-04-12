The application runs on PostgreSQL 13. You'll have to install and provide an instance by yourself.

## Connections
### Backend

The database for the legacy backend being called `backend`. While in `dev` profile the application
will try to connect using the default port (5432) and the user `backend_user:backend_password`.

![Backend Schema](images/schema_diagram_backend.png?raw)

You can always override the default configuration using environment variables. They will be picked
up by Spring in the `application-prod.yml`:
```yml
spring:
  datasource:
    url: ${APPL_JDBC_URL:${APPL_JDBC_USERNAME}}
    username: ${APPL_JDBC_USERNAME}
    password: ${APPL_JDBC_PASSWORD:${APPL_JDBC_USERNAME}}
```

#### integration testing

The application uses a separate database connection during the integration tests. The database's
being called `backend_integration`, but port and user remain the same.

### Services Users

The user microservice uses the `service_user` database. While in `dev` profile the application
will try to connect using the default port (5432) and the user `service_user_user:service_user_password`.

![Services Users Schema](images/schema_diagram_service_user.png?raw)

You can always override the default configuration using environment variables. They will be picked
up by Spring in the `application-prod.yml`:
```yml
spring:
  datasource:
    url: ${APPL_JDBC_URL:${APPL_JDBC_USERNAME}}
    username: ${APPL_JDBC_USERNAME}
    password: ${APPL_JDBC_PASSWORD:${APPL_JDBC_USERNAME}}
```

#### integration testing

The application uses a separate database connection during the integration tests. The database's
being called `service_user_integration`, but port and user remain the same.

## Migrations

You must use [Flyway](https://flywaydb.org/) for database migrations. It's all configured in Gradle.
For example to migrate the `backend` database run `./gradlew :backend:flywayMigrate`.

> Note 1: It's unsecure to use a single database connection for Flyway and the application in
production! Use `$APPL_FLYWAY_USER` and `$APPL_FLYWAY_PASSWORD` to configure a second connection.

For productive use you could also run a Flyway container. See the
[docker samples](https://github.com/bbortt/event-planner/blob/canary/docker/event-planner.yml) for
more information.
