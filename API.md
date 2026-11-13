# REST API

Everything Arkivector does is a JSON-over-HTTP call to the daemon, so any language (or a shell) can use it without an SDK. These pages document every endpoint with `curl`, its request fields and its response. Responses shown were captured from a real daemon.

## Conventions

| | |
| :--- | :--- |
| Base URL | `http://127.0.0.1:8080` (wherever `arkivectord` listens) |
| Request bodies | `Content-Type: application/json`, UTF-8. Unknown fields are rejected (`400 bad_request`), so typos fail loudly |
| Responses | `application/json`; errors are `application/problem+json` ([Errors](API-Errors)) |
| Auth | Off by default. With an [API-key file](Operations-Security), send `Authorization: Bearer <key>` |
| Block | Data responses carry `as_of_block` and the `Arkivector-As-Of-Block` header ([Consistency](API-Consistency)) |
| Request id | Send `X-Request-Id` (≤ 64 chars) or get a generated one back; it is echoed in errors |
| Field names | `snake_case`. Keys are lowercase hex; addresses come back in EIP-55 case |
| Limits | Body 32 MiB, `k` ≤ 1000, `offset + k` ≤ 1000, 1000 entities per write, 64 searches per batch |

The examples use:

```bash
export AV=http://127.0.0.1:8080
```

## Endpoints

| Method | Path | Page |
| :--- | :--- | :--- |
| GET | `/healthz`, `/readyz` | [Health and version](API-Health) |
| GET | `/v1/version`, `/v1/sync`, `/metrics` | [Health and version](API-Health) |
| GET, POST | `/v1/collections` | [Collections](API-Collections) |
| GET, DELETE | `/v1/collections/{name}` | [Collections](API-Collections) |
| POST | `/v1/collections:follow` | [Collections](API-Collections) |
| POST | `/v1/collections/{name}/entities` | [Upsert entities](API-Entities-Upsert) |
| GET | `/v1/collections/{name}/entities/{ref}` | [Get an entity](API-Entities-Get) |
| DELETE | `/v1/collections/{name}/entities/{ref}` | [Delete and extend](API-Entities-Delete-Extend) |
| POST | `/v1/collections/{name}/entities:delete` | [Delete and extend](API-Entities-Delete-Extend) |
| POST | `/v1/collections/{name}/entities:extend` | [Delete and extend](API-Entities-Delete-Extend) |
| POST | `/v1/collections/{name}/entities:prepare` | [Prepare](API-Entities-Prepare) |
| POST | `/v1/collections/{name}/entities:submit` | [Submit](API-Entities-Submit) |
| POST | `/v1/collections/{name}/search` | [Search](API-Search) |
| POST | `/v1/collections/{name}/search:batch` | [Batch search](API-Search-Batch) |
| POST | `/v1/collections/{name}/scroll` | [Scroll](API-Scroll) |
| POST | `/v1/collections/{name}/count` | [Count](API-Count) |
| POST | `/mcp` | [MCP server](MCP-Server) |
| * | `/qdrant/*` | [Qdrant compatibility](API-Qdrant) |

Shared request pieces: [Filters](API-Filters), [Vectors](API-Vectors), [Consistency](API-Consistency).

## Capabilities

`GET /v1/version` lists what this daemon supports (`capabilities`). Managed writes need a daemon signer (`writes_enabled: true`); writes signed by your own wallet ([prepare](API-Entities-Prepare) + [submit](API-Entities-Submit)) don't. A feature that is absent returns `501 not_implemented`. The SDKs check capabilities before calling.

## Machine-readable contract

[`spec/openapi.yaml`](https://github.com/DikshitRJ/arkivector/blob/main/spec/openapi.yaml) (OpenAPI 3.1) describes every endpoint and schema; [`spec/error-codes.json`](https://github.com/DikshitRJ/arkivector/blob/main/spec/error-codes.json) lists error codes. You can mock the API without a daemon:

```bash
npx --yes @stoplight/prism-cli@5.12.0 mock -p 4010 spec/openapi.yaml
```
