> Changes in this repository will be deployed continuously when merged changes into `canary` or
`release`. Deployment provider is Google Cloud Platform (GCP), Cloud Run environment.

| Deployment | Access | Status |
| :--------- | :----- | :----- |
| `release`    | [planner.otf2021.ch](https://planner.otf2021.ch) | [![CircleCI](https://img.shields.io/circleci/build/github/bbortt/event-planner/release)](https://app.circleci.com/pipelines/github/bbortt/event-planner?branch=release) |
| `canary`     | [canary.planner.otf2021.ch](https://canary.planner.otf2021.ch) | [![CircleCI](https://img.shields.io/circleci/build/github/bbortt/event-planner/canary)](https://app.circleci.com/pipelines/github/bbortt/event-planner?branch=canary) |

## Tooling

This project is currently using a combination of
[GitHub Actions](https://github.com/features/actions) and [CircleCI](https://circleci.com/) for
building and testing.

It uses..

### GitHub Actions

.. for Unit-Testing on Pushes on every Branch.

```bash
$ # Test
$ ./gradlew -Pprod --no-daemon -i test
```

.. for Integration-Testing and code analysis on Pull-Requests.

```bash
$ # Dependency Check > Build > sonarcloud > Codecov Report
$ ./gradlew -Pprod --no-daemon -i ... dependencyUpdates check jacocoTestReport sonarqube
$ bash <(curl -s https://codecov.io/bash)
```

### CircleCI

.. for the deployment onto GCP. This build triggers, as soon as any commit has been merged into
`canary` or `release`.

Its configuration is saved in
[`.circleci/config.yml`](https://github.com/bbortt/event-planner/blob/canary/.circleci/config.yml).

### sonarcloud

.. for static code analysis.

[>> to Project](https://sonarcloud.io/dashboard?id=bbortt_event-planner)

### Codecov

.. for coverage analysis over time.

[>> to Project](https://codecov.io/gh/bbortt/event-planner)

### Deployment Scripts

The `.circleci` folder does also contain multiple scripts used in the deployment process. They save
up some lines of code in the `.config.yml` configuration.

`docker_push_gcr.sh`: Push the prebuilt Docker image to the Google Cloud Registry.

`git_tag_and_push.sh`: Create a git tag `circle_[BUILD_NUMBER]` and push it onto GitHub.

## Secrets in Open Source code

There are two types of secrets which we need to cover.
1. Login Tokens
2. Runtime Configuration

There are different approaches in use for both of them, a mixture between CircleCi environment
variables (login tokens) and [SecretHub](https://secrethub.io/) (runtime configuration).

### Login Tokens

Login tokens are securely stored in CircleCI environment variables. CircleCI does also guarantee
to strip out those secrets from any logs. These secrets include initial login information for
SecretHub (deployment configuration), GCP (deployment) and GitHub (tagging).

### SecretHub

SecretHub is a secrets management platform which integrates great with both CircleCI and GCP,
respectively Docker.

As soon as the Cloud Run environment spins up, it does substitute the secrets template
[`src/main/docker/secrets.env.tpl`](https://github.com/bbortt/event-planner/blob/canary/src/main/docker/secrets.env.tpl)
with the current runtime environment (`$APPL_ENV`) set through GCP. SecretHub will look up the
given values and inject them into the container as environment variables. Spring will pick them up
through `application.yml` as normal.

## Google Cloud Platform (GCP)
### Cloud Run

The application does run in a Cloud Run managed environment. It requires the following initial
environment variables in order to boot:
- name: `APPL_ENV`
  value: `canary`
- name: `SECRETHUB_IDENTITY_PROVIDER`
  value: `gcp`
- name: `SPRING_PROFILES_ACTIVE`
  value: `prod,grants`

> A non-default runtime service account is necessary! The container must be able to connect to
SecretHub using keys according to [this documentation](https://secrethub.io/docs/start/deploy/gcp/).

### Service Accounts
#### CircleCI Deployment

The deployment service account, let's name it `deployer`, must have the following permissions:

```bash
$ gcloud projects get-iam-policy $GCP_PROJECT_ID
bindings:
- members:
  - serviceAccount:deployer@$GCP_PROJECT_ID.iam.gserviceaccount.com
  role: roles/compute.storageAdmin
- members:
  - serviceAccount:deployer@$GCP_PROJECT_ID.iam.gserviceaccount.com
  role: roles/iam.serviceAccountUser
- members:
  - serviceAccount:deployer@$GCP_PROJECT_ID.iam.gserviceaccount.com
  role: roles/run.admin
- members:
  - serviceAccount:deployer@$GCP_PROJECT_ID.iam.gserviceaccount.com
  role: roles/storage.admin
version: 1
```

The login key (in `.json` format) is part of the encrypted environment variables in CircleCI. See
[Secrets in Open Source code](#secrets-in-open-source-code) for more information.

#### Cloud Run Runtime

The Cloud Run runtime service account, let's name it `runner`, must have the following permissions:

```bash
$ gcloud projects get-iam-policy $GCP_PROJECT_ID
bindings:
- members:
  - serviceAccount:runner@$GCP_PROJECT_ID.iam.gserviceaccount.com
  role: roles/cloudsql.client
version: 1
```
