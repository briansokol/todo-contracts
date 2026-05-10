# todo-contracts

OpenAPI specification for the Todo App. This is the **single source of truth** for all API shapes.

## What lives here

`openapi.yaml` — all request/response schemas and endpoint definitions.

## Rules

- **Update this file first.** Before changing the backend or frontend, update the spec.
- The frontend generates its TypeScript API client from this spec.
- The backend's Pydantic schemas should match this spec (currently hand-written to match; a future task could auto-generate them with `datamodel-code-generator`).

## Generating the frontend API client

From `todo-frontend/`:
```bash
npm run generate-frontend
```

This runs `openapi-ts` and writes TypeScript types + an axios client to `src/api/generated/`.

## Tags

The `Tag` and `TagCreate` schemas are defined. The **tag endpoints are not yet implemented** — see the `# TODO` comment in `openapi.yaml` around line 205. The `tags` array on `Todo` always returns empty until the feature is complete.
