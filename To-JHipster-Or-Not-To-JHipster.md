> https://www.jhipster.tech/

## The Why
JHipster is a great choice to kick-start your projects. However it sometimes is simply too much stuff going on! That's why, in the process of development, we made some adaptions. Removed boilerplate code. Addes or refactored stuff. This page is a documentatoin of changes made to the plain framework.

## Frontend
### Generated Entities

It's not of much use, a developer (application `ADMIN`) would probably access the database in a
direct way anyways. And if the administrator is technically less active, he would need a search
for this amount of data. So, unless we implement a search functionality, we're not gonna introduce
the entity overview again.

Removed in [#69](https://github.com/bbortt/event-planner/pull/69).

### Admin Section

The JHipster Administrative Section contained many pages like Logs, Metrics and so on which are
not very useful in a scalable environment. They would show information about the current pod only.

Removed in [#70](https://github.com/bbortt/event-planner/pull/70).

## Backend
## Build
### Frontend via Gradle

Automatic Frontend build via Gradle is not very useful when developing on your local machine. Because
every build (`compileJava`) will also trigger a `npm build` (in `webpack`). Thus, this was separated
into the `-Pprod` Gradle profile.

Removed in [#49](https://github.com/bbortt/event-planner/pull/46).

## Microservices

After PR [#206](https://github.com/bbortt/event-planner/pull/206) the application was divided
into a microservice architecture. The [Architectural Overview](https://github.com/bbortt/event-planner/wiki/Architecture)
is a good point for getting started.
