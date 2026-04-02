---
title: Welcome
description: Alephant BYO-KEY SaaS HTTP API documentation
---

# Alephant SaaS API

This site documents the **Alephant SaaS** management API: workspaces, members, agents, virtual keys, billing, analytics, and related endpoints.

The API reference is generated from the OpenAPI definition in this repository (`docs/openapi/openapi.json`), kept in sync with the Gin service via Swagger.

## TypeScript SDK

The Fern-generated client is published as **`@alephantai/saas-api`**. Generate or refresh the SDK from the service root:

```bash
make fern-sdk-local
```

## Related

- **Authentication**: Use the auth and workspace routes described in **API Reference**; follow your product’s login and workspace context rules.
- **OpenAPI source**: Regenerate with `make swagger` before exporting or publishing SDKs.
