# Adhub

Classifieds domain service for Nextbuy: ads, categories, locations, and search indexing. Public commands are reached through the gateway under `/adhub/api/v1/ads/...`.

## What it owns

- Ad lifecycle (draft → moderation → active, and related domain states)
- Category and location validation used when creating ads
- Search indexing after an ad is activated (Kafka → Elasticsearch)
- Write store: Postgres with PostGIS

Domain status rules live next to the aggregate: [LIFECYCLE.md](src/main/java/com/nextbuy/adhub/ad/LIFECYCLE.md).

## Depends on

- Postgres / PostGIS — ads and geometry
- Kafka — e.g. topic `adhub.ad.activated` for search
- Elasticsearch — search documents
- Identity headers from the [gateway](../gateway/README.md) (`X-User-Id` for ownership)

## Defaults

| | |
|--|--|
| Port | `9091` |
| Config | [`src/main/resources/application.yaml`](src/main/resources/application.yaml) |

Code is organized in Spring Modulith-style slices (`ad`, `category`, `location`, `search`, …) with domain / application / infrastructure packages.

## Docs

- [Ads API](docs/api.md) — public create / submit / approve and errors
- [Conventions](docs/conventions.md) — slices, commands, tests
- [Ad lifecycle](src/main/java/com/nextbuy/adhub/ad/LIFECYCLE.md)
- [Workspace architecture](../docs/architecture.md)
- [Local development](../docs/local-development.md)
