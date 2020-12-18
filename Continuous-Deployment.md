> ATTENTION: Migration to Circle CI is currently in progress!

> Changes in this repository will be deployed continuously when merged changes into `canary` or
`release`. Deployment provider is Google Cloud Engine, Flex environment.

| Deployment | Access | Status |
| :--------- | :----- | :----- |
| release    | [planner.otf2021.ch](https://planner.otf2021.ch) | [![CircleCI](https://img.shields.io/circleci/build/github/bbortt/event-planner/release)](https://app.circleci.com/pipelines/github/bbortt/event-planner?branch=release) |
| canary     | [canary.planner.otf2021.ch](https://canary.planner.otf2021.ch) | [![CircleCI](https://img.shields.io/circleci/build/github/bbortt/event-planner/canary)](https://app.circleci.com/pipelines/github/bbortt/event-planner?branch=canary) |

## Tooling

We are currently using [Travis CI](https://travis-ci.com) for building and testing. It is pretty
intuitive and offers the possibility to save configuration as code (see
[`.travis.yml`](https://github.com/bbortt/event-planner/blob/canary/.travis.yml)). Another great
benefit is the support for multiple environments with different dependency versions. That is why we
run a so called main build on OpenJDK 11 and another "preview" build on OpenJDK 13. The main build
runs the following stages:

```
Dependency Check > Build > sonarcloud > Codecov Report
```

Whereas the preview build stops after `Build`. That is it for most of the branches and all pull
requests.

However, if the commit in build has been merged into `canary` or `release` Travis will also take
care of the deployment, running `.travis/deploy_env.sh`.

### sonarcloud

Static code analysis. Free for Open Source projects.

[>> to Project](https://sonarcloud.io/dashboard?id=bbortt_event-planner)

### Codecov

Coverage analysis over time. Free for Open Source projects.

[>> to Project](https://codecov.io/gh/bbortt/event-planner)

### Deployment Scripts

The folder `.travis` contains multiple scripts. We use them in order to minimize lines of code in
the `.travis.yml` configuration.

`install_gcloud_sdk.sh`: Install the Google Cloud SDK into the build environment.

`deploy_env.sh`: Deploy the application to any environment, given by parameters. Trigger
subsequent scripts, see below.

`docker_push_gcr.sh`: Push the prebuilt Docker image to the Google Cloud Repository.

`gae_deploy_env.sh`: Deploy the pushed Docker image to Google App Services Flex. Eencrypted
 configuration saved in `app.yml`, see [reference](#app-yml-reference).

## Secrets in Open Source code

Travis offers the opportunity to save and provide secrets to your build environment. Because we
can configure the branches allowed to decrypt the values this is pretty safe. As long as you
trust Travis CI, of course.

That is why we bundled all secret files into one `gae.tar` file and encrypted it. "gae" stands for
Google App Engine. It contains the relevant login information. The file has been encrypted via
`openssl` library, using the following command:

```bash
openssl enc -aes-256-cbc -base64 -k $YOUR_KEY -S $YOUR_SALT -iv $YOUR_IV -iter 10000 -in gae.tar -out gae.tar.enc
```

When deploying, the scripts add the flag `-d` for decryption.

## Google Cloud Configuration
## Service Account

The service account used to deploy from Travis CI must have the following permissions in your
Google Cloud environment:

![Service Account Permissions](images/gae_service_account_permissions.png?raw)

The login key (in `.json` format) is part of the encrypted `gae.tar` and only decrypted and used at
build time. See [Secrets in Open Source code](#secrets-in-open-source-code) for more information.

### app-*.yml Reference

This is a reference to rebuild the Google App Engine configuration (`app.yml`).

```yaml
env: flex
runtime: custom
env_variables:
  SPRING_PROFILES_ACTIVE: "prod,grants"
  APPL_JWT_SECURITY_KEY: ""
  APPL_JDBC_URL: "jdbc:postgresql:///$YOUR_DATABASE?cloudSqlInstance=$YOUR_CLOUD_SQL_INSTANCE&socketFactory=com.google.cloud.sql.postgres.SocketFactory"
  APPL_JDBC_USERNAME: ""
  APPL_JDBC_PASSWORD: ""
  APPL_FLYWAY_USER: ""
  APPL_FLYWAY_PASSWORD: ""
  APPL_MAIL_HOST: ""
  APPL_MAIL_PORT: ""
  APPL_MAIL_USERNAME: ""
  APPL_MAIL_PASSWORD: ""
  APPL_MAIL_BASE_URL: ""
readiness_check:
  path: "/management/health"
  app_start_timeout_sec: 30
liveness_check:
  path: "/management/health"
  check_interval_sec: 5
  initial_delay_sec: 30
manual_scaling:
  instances: 1
```

Spring will pick up environment variables specified in any `application.yml` at runtime.
