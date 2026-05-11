# todo-contracts

OpenAPI specification for the Todo App. This is the **single source of truth** for all API shapes.

## What's here

`openapi.yaml` — all request/response schemas and endpoint definitions.

## Rules

- **Update this file first.** Before changing the backend or frontend, update the spec.
- The frontend TypeScript client is generated from this spec.
- The backend Pydantic schemas are hand-written to match this spec.

## Generating the frontend API client

From `todo-frontend/`:

```bash
npm run generate-api
```

This runs `openapi-ts` and writes TypeScript types + an axios client to `src/api/generated/`.

## Validating the spec

```bash
npm run validate   # runs spectral or similar linter (see package.json)
```
