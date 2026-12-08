# Local development

## Prerequisites

- JDK 21
- Maven (or your IDE’s Maven runner)
- Docker and Docker Compose

## Infrastructure

From the repository root:

```bash
docker compose up -d
```

[`docker-compose.yml`](../docker-compose.yml) starts:

| Service | Port | Used by |
|---------|------|---------|
| Postgres (PostGIS 16) | `5432` | passport, adhub |
| Redis 7 | `6379` | passport (refresh tokens, rate limits) |
| Elasticsearch 9 | `9200` | adhub search |
| Kafka 4 | `9092` | adhub search indexing |

Create the databases your local config expects (compose starts a single Postgres instance with an `adhub` database by default). Passport expects a separate `passport` database and user on the same host — create them once to match the credentials in passport’s `application.yml` (do not copy secrets into docs or commits beyond what that file already holds).

## Application ports

| Module | Default port | Config file |
|--------|--------------|-------------|
| gateway | `8080` | [`gateway/src/main/resources/application.yaml`](../gateway/src/main/resources/application.yaml) |
| passport | `9090` | [`passport/src/main/resources/application.yml`](../passport/src/main/resources/application.yml) |
| adhub | `9091` | [`adhub/src/main/resources/application.yaml`](../adhub/src/main/resources/application.yaml) |

Gateway upstream defaults:

- `PASSPORT_URI` → `http://localhost:9090`
- `ADHUB_URI` → `http://localhost:9091`

## Startup order

1. `docker compose up -d` and wait until healthchecks pass
2. Start **passport**
3. Start **adhub**
4. Start **gateway**

Clients should use the gateway base URL (`http://localhost:8080`), not the service ports.

Example health checks:

```bash
curl -s http://localhost:9090/actuator/health
curl -s http://localhost:9091/actuator/health
curl -s http://localhost:8080/actuator/health
```

## Profiles and config

- Passport activates the `dev` profile by default; extra logging lives in `application-dev.yml`.
- Adhub activates the `dev` profile by default.
- Flyway runs on startup for passport and adhub (`classpath:db/migration`).
- JWT settings (`jwt.secret`, token expiry) must match between gateway and passport for validation to succeed.

## Building and tests

Each module is a separate Maven project. From a module directory:

```bash
mvn test
```

Integration tests in adhub use Testcontainers where configured; Docker must be available for those tests.

## API exploration

- [Gateway overview](../gateway/docs/api.md)
- [Passport auth](../passport/docs/api.md)
- [Adhub ads](../adhub/docs/api.md)
- Local request collection: [`Nextbuy.yml`](../Nextbuy.yml) (Bruno). Treat it as a helper, not as API documentation.
