# Security

Shared library (not a runnable service) for JWT handling and trusted identity headers. Used by the [gateway](../gateway/README.md) and available to other Nextbuy services.

## What it provides

- JWT claim parsing and authentication filters
- `IdentityHeadersFilter` — injects `X-User-Id`, `X-User-Email`, `X-User-Roles`, `X-User-Permissions` from the authenticated principal and strips client-spoofed values of those names

Clients calling through the gateway should send `Authorization: Bearer <accessToken>` only; they should not set identity headers themselves.

## Docs

- [Library notes](docs/README.md)
- [Gateway API overview](../gateway/docs/api.md)
- [Workspace architecture](../docs/architecture.md)
