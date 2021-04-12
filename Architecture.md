After PR [#206](https://github.com/bbortt/event-planner/pull/206) the application was divided
into a microservice architecture. The decision was made for the following reasons:
* Build times grew massively (the deployment build did timeout most of the time)
* We wanted to increase division of responsibilities
* We wanted to decouple certain things in order to improve maintainability
* And we were curious :)

## Blueprint

![Achitectural Overview](images/architectural_overview.png?raw)

## Components

Each component contains a `README.md` stating out what exactly it needs in order to run. A brief overview at this point:

### Gateway

A Spring Cloud Gateway: The central entry point, proxying all services and managing OAuth2 login.

[Link](https://github.com/bbortt/event-planner/tree/canary/gateway).

### Frontend

An Angular web application. Wrapped into Nginx container for productive environments.

[Link](https://github.com/bbortt/event-planner/tree/canary/frontend).

### Legacy Backend

The original Event-Planner, still in use although slowly migrated into microservices.

[Link](https://github.com/bbortt/event-planner/tree/canary/backend).

### Services
#### Users

The very first microservice. Manages application users.

[Link](https://github.com/bbortt/event-planner/tree/canary/services/users).
