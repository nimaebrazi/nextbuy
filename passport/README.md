# Passport

Identity and session service for Nextbuy. Issues access JWTs, stores refresh tokens, and exposes register / login / refresh / logout / profile through the gateway under `/passport/api/v1/...`.

## What it owns

- User registration and login
- Access tokens (JWT) and refresh tokens (opaque, Redis)
- Login rate limiting (Bucket4j + Redis)
- Profile for the authenticated user
- Own Postgres database (`passport`)

## Depends on

- Postgres — users
- Redis — refresh tokens and rate-limit buckets
- Shared JWT settings that must match the [gateway](../gateway/README.md)

## Defaults

| | |
|--|--|
| Port | `9090` |
| Config | [`src/main/resources/application.yml`](src/main/resources/application.yml) |

## Docs

- [Auth API](docs/api.md) — endpoints, tokens, errors
- [Conventions](docs/conventions.md) — controller → service layout and tests
- [Workspace architecture](../docs/architecture.md)
- [Local development](../docs/local-development.md)
