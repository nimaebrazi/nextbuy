# Security library

Shared JWT and identity-header support used by gateway and services. Not a runnable service.

## Responsibilities

- JWT claim parsing and authentication filters
- `IdentityHeadersFilter` — when enabled on the gateway, injects trusted headers from the authenticated principal (`X-User-Id`, `X-User-Email`, `X-User-Roles`, `X-User-Permissions`) and strips client-spoofed values of those names

Downstream services (for example adhub) authorize using those headers and/or Spring Security authorities. Clients should not set identity headers when calling through the gateway.

See the gateway [API overview](../../gateway/docs/api.md) for how callers authenticate.
