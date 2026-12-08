# Architecture

Nextbuy is a small set of Spring Boot services behind one gateway. Clients never call passport or adhub directly in normal use; they call the gateway, which strips the service prefix and forwards the request.

```mermaid
flowchart LR
  Client[Client]
  Gateway[gateway :8080]
  Passport[passport :9090]
  Adhub[adhub :9091]
  Postgres[(Postgres / PostGIS)]
  Redis[(Redis)]
  Kafka[Kafka]
  Es[(Elasticsearch)]

  Client --> Gateway
  Gateway -->|"/passport/api/v1/*"| Passport
  Gateway -->|"/adhub/api/v1/ads/**"| Adhub
  Passport --> Postgres
  Passport --> Redis
  Adhub --> Postgres
  Adhub --> Kafka
  Kafka --> Adhub
  Adhub --> Es
```

## Request path

1. The client sends a request to the gateway (default `http://localhost:8080`).
2. Gateway matches a route, strips the first path segment (`passport` or `adhub`), and forwards to the upstream URI.
3. For secured routes, gateway validates the JWT and injects trusted identity headers (`X-User-Id`, `X-User-Email`, `X-User-Roles`, `X-User-Permissions`) so downstream services can authorize without re-parsing the token for identity.

Routes are defined in [`GatewayRouteConfiguration`](../gateway/src/main/java/com/nextbuy/gateway/config/GatewayRouteConfiguration.java):

| Gateway path | Upstream |
|--------------|----------|
| `/passport/api/v1/login`, `/register`, `/refresh-token` | passport (public) |
| `/passport/api/v1/profile`, `/logout` | passport (authenticated) |
| `/adhub/api/v1/ads/**` | adhub |

Upstream base URIs come from `nextbuy.gateway.passport-uri` and `nextbuy.gateway.adhub-uri` (overridable with `PASSPORT_URI` / `ADHUB_URI`).

## Service ownership

### gateway

HTTP edge: routing, JWT validation for secured routes, and identity-header injection via the shared `security` library.

- [API overview](../gateway/docs/api.md)

### passport

Identity and session:

- Register, login, refresh token, logout, profile
- Access tokens (JWT) and refresh tokens (opaque, stored in Redis)
- Login rate limiting (Bucket4j, Redis-backed)
- Own Postgres schema (`passport` database)

- [API](../passport/docs/api.md) · [Conventions](../passport/docs/conventions.md)

### security

Shared library (not a runnable service):

- JWT claim parsing and filters
- `IdentityHeadersFilter` — gateway sets headers from the authenticated principal; spoofed client headers are stripped

- [Security docs](../security/docs/README.md)

### adhub

Classifieds domain:

- **Ads** — draft create, submit for moderation, approve (and a fuller status machine in the domain; see [LIFECYCLE.md](../adhub/src/main/java/com/nextbuy/adhub/ad/LIFECYCLE.md))
- **Categories** and **locations** — validation and hierarchy used when creating ads
- **Search** — indexes activated ads into Elasticsearch; listens for activation on Kafka topic `adhub.ad.activated`
- Write store: Postgres with PostGIS for locations
- Domain events go through Spring Modulith; activation drives search indexing

- [API](../adhub/docs/api.md) · [Conventions](../adhub/docs/conventions.md)

### platform

Shared libraries:

- **bom** — dependency versions
- **observability** — `X-Correlation-Id` filter and MDC logging
- **test** — MockMvc helpers and JSON path matchers for controller tests

- [Platform docs](../platform/docs/README.md)

## Data and messaging

| Concern | Technology |
|---------|------------|
| Ad writes and geometry | Postgres / PostGIS (`adhub` DB) |
| Passport users | Postgres (`passport` DB) |
| Refresh tokens and login rate limits | Redis |
| Ad search documents | Elasticsearch |
| Ad activated → search indexing | Kafka (`adhub.ad.activated`) |

Draft create persists to Postgres only. The first integration / outbox publication for an ad happens when it is submitted for moderation; search indexing reacts when the ad is activated.
