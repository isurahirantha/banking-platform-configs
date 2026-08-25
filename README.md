# Banking Platform Config — README

## Overview

This repository contains Spring Cloud Config files for a banking microservices platform. A Config Server (separate project) reads these YAML files and serves them to client microservices (gateway and individual services).

## How the Config Server is configured (example)

The Config Server `application.yml` (in the config-server project) controls how it reads this repo. Relevant settings:

- `spring.application.name: config-server` — service name
- `server.port: 8888` — HTTP port
- `spring.profiles.active: git` — use the Git-backed profile by default (switch to `native` to read classpath files)
- `spring.cloud.config.server.git.uri` — the Git repository URL (for example, the remote repo that contains these files)
- `spring.cloud.config.server.native.search-locations` — for the `native` profile (e.g. `classpath:/config`)

The server exposes endpoints like `/{application}/{profile}/{label}`. For example:

```bash
curl http://localhost:8888/account-service/default
curl http://localhost:8888/api-gateway/default/master
```

## Git vs Native profiles

- Git profile (`on-profile: git`): Config Server clones the Git repo and serves files. Useful for staging/production.
- Native profile (`on-profile: native`): Config Server reads local files from the classpath. Useful for local development without Git connectivity.

Switching between profiles is done on the Config Server side (e.g. `spring.profiles.active`).

## How files in this repo map to services

The Config Server maps the `{application}` path segment to filenames in the repo. Use these naming patterns:

- `{application}-{profile}.yml` (e.g. `account-service-prod.yml`)
- `{application}.yml` (e.g. `api-gateway.yml`)
- `application.yml` (global defaults applied to all services)

Examples in this repo:

- `application.yml` — global configuration (Eureka client URL, logging levels, management endpoints)
- `api-gateway.yml` — API Gateway configuration (routes, discovery settings, server port)
- `account-service.yml`, `customer-service.yml`, `audit-service.yml`, etc. — per-service configs (ports, names, logging, management)

When a client named `api-gateway` requests configuration, the Config Server will return the contents of `api-gateway.yml` (or the appropriate profile/label variant).

## Client setup (how services load config)

Modern Spring Boot uses `spring.config.import` to import remote config. Example in a service `application.yml`:

```yaml
spring:
  application:
    name: api-gateway
  config:
    import: optional:configserver:http://localhost:8888
```

Notes:
- `optional:` lets the app start with local config if the Config Server is unreachable.
- Older setups used `bootstrap.yml` with `spring.cloud.config.uri`.

## API Gateway example (routes and discovery)

In this repo, `api-gateway.yml` holds all gateway-specific settings including routes and discovery-based routing.

Example snippet (how route mapping looks in the remote `api-gateway.yml`):

```yaml
spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true
          lower-case-service-id: true
      routes:
        - id: auth-service
          uri: lb://auth-service
          predicates:
            - Path=/api/v1/auth-service/**
            - Method=GET,POST
server:
  port: 8080
```

Because the gateway imports config from the Config Server, this `api-gateway.yml` file in this repo is the authoritative place to declare routes.

## Refreshing config at runtime

- Simple change flow: update the Git repo → (optionally) push → restart the client service to pick up changes.
- For dynamic updates without restart, use Actuator endpoint `/actuator/refresh` (requires `spring-boot-starter-actuator` and `spring-cloud-starter` support) or Spring Cloud Bus to broadcast changes.

Example refresh request:

```bash
curl -X POST http://localhost:8080/actuator/refresh
```

## Troubleshooting & notes

- Ensure the Config Server can reach the Git repository (network, auth for private repos).
- Confirm Eureka (if used) is running at the URL in `application.yml` (default `http://localhost:8761/eureka/`).
- If a service does not receive config, check its `spring.application.name` and the file names in this repo.
- The `README.md` entry was previously an empty folder; this file replaces that folder with documentation.

## Suggested next steps

- Add a short `docker-compose.yml` (optional) to bring up Eureka + Config Server + a sample service for local testing.
- Add a simple CONTRIBUTING or RUNNING.md with developer steps if multiple people will use this repository.

---
Generated from discussion: explains how the Config Server reads this repo, how clients import config, where to declare gateway routes, and refresh strategies.
