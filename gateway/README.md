# Gateway

HTTP edge for Nextbuy. Clients send all traffic here; the gateway routes to passport or adhub, validates JWTs on secured routes, and injects trusted identity headers so downstream services know who is calling.

## What it owns

- Path-based routing: `/passport/...` and `/adhub/...` (service prefix stripped before forward)
- JWT validation for secured routes
- Identity header injection via the shared [`security`](../security/README.md) library (`X-User-Id`, email, roles, permissions)

## Defaults

| | |
|--|--|
| Port | `8080` |
| Upstream passport | `PASSPORT_URI` (default `http://localhost:9090`) |
| Upstream adhub | `ADHUB_URI` (default `http://localhost:9091`) |

Config: [`src/main/resources/application.yaml`](src/main/resources/application.yaml). Routes: [`GatewayRouteConfiguration`](src/main/java/com/nextbuy/gateway/config/GatewayRouteConfiguration.java).

## Docs

- [API overview](docs/api.md) — how to call the gateway, headers, response envelope
- [Workspace architecture](../docs/architecture.md)
- [Local development](../docs/local-development.md)
