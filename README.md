# Nextbuy

Nextbuy is a classifieds backend: users register and sign in, create ad drafts, submit them for moderation, and (once approved) those ads become searchable. Clients talk to a single **gateway**; they do not call passport or adhub directly in normal use.

## How the pieces fit

```text
Client → gateway (:8080)
           ├─ /passport/... → passport (:9090)  — identity & tokens
           └─ /adhub/...    → adhub (:9091)     — ads, places, search
```

The gateway validates JWTs on secured routes and injects trusted identity headers for downstream services. Shared libraries (`security`, `platform`) are used by those apps but are not runnable on their own.

For the full request path, data stores, and ownership diagram, see [Architecture](docs/architecture.md).

## Modules

| Module | What it is | Start here |
|--------|------------|------------|
| [gateway](gateway/README.md) | HTTP edge: routing, JWT check, identity headers | [API](gateway/docs/api.md) |
| [passport](passport/README.md) | Auth: register, login, refresh, logout, profile | [API](passport/docs/api.md) |
| [adhub](adhub/README.md) | Ads, categories, locations, search indexing | [API](adhub/docs/api.md) |
| [security](security/README.md) | Shared JWT + identity-header library | [Docs](security/docs/README.md) |
| [platform](platform/README.md) | BOM, correlation logging, test helpers | [Docs](platform/docs/README.md) |

## Workspace docs

- [Architecture](docs/architecture.md) — services, messaging, and ownership
- [Local development](docs/local-development.md) — Docker, ports, startup order

## Quick start

1. Start infrastructure: `docker compose up -d`
2. Run **passport** (`9090`), then **adhub** (`9091`), then **gateway** (`8080`)
3. Call APIs at `http://localhost:8080` — details in [Local development](docs/local-development.md)

[`Nextbuy.yml`](Nextbuy.yml) is a Bruno collection for local exploration. It is not the API source of truth; use each module’s `docs/` instead.
