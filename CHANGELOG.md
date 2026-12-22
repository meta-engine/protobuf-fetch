# Changelog

All notable changes to `@metaengine/protobuf-fetch` will be documented in this file.

## [2.0.0]

Generated Fetch clients preserve singleton oneof presence, encode 64-bit integers as decimal strings and reject unsafe numbers. Streams use Connect JSON envelopes and report terminal errors. With `--date-transformation`, the generated codec converts timestamp fields to `Date` objects.

**Migration** Regenerate clients, codecs and models together. Check singleton members for `undefined` before using their value. Use a Connect server and supply a duplex-capable transport for bidirectional calls. Replace granular timeout settings with a single request budget such as `WithTimeout(0.05)` for 50 milliseconds.

[Generator 2.0.0](https://www.nuget.org/packages/MetaEngine.TypeScript.Protobuf.Fetch/2.0.0)

## [1.0.1] - 2026-12-01

Maintenance release. Updated package publishing metadata.

### Bug Fixes

- `--options-threshold` now reads its value as a decimal number. Values such as `5` were rejected, and `10` was applied as `4`.

### Changes

- The npm README links the package guide and shows how to pin the MetaEngine CLI in a project.
- The package homepage points to the package guide on metaengine.eu.

## [1.0.0] - 2026-05-28

Initial public release.

### Features

- **Framework-agnostic** — runs on Node, browsers, Vite, SvelteKit, Next.js, Bun, Deno, and any TS runtime that ships `fetch`
- **Native Fetch API** — no runtime dependencies in generated code
- **gRPC/Connect transport** — services, messages, and enums generated directly from `.proto` sources
- **Tree-shakeable** — separate file per model and per service
- **Production-ready out of the box** — Bearer/Basic auth, timeouts, custom headers from env vars, middleware hooks, and gRPC-native error handling, all available via CLI flags

### CLI Flags

#### Core
- `--base-url-env <name>` — environment variable name for base URL (default: `API_BASE_URL`)
- `--service-suffix <suffix>` — service naming suffix (default: `Service`)
- `--options-threshold <n>` — parameter count threshold for options object (default: `4`)
- `--documentation` — generate JSDoc comments
- `--date-transformation` — convert `google.protobuf.Timestamp` response fields to `Date` objects
- `--clean` — clean output directory (remove files no longer in generation)
- `--verbose` — verbose logging

#### Production essentials

- `--bearer-auth <env-var-name>` — Bearer token authentication. Exposes an `auth` config field accepting a token string or async token provider, and adds `Authorization: Bearer <token>` to every request.

  ```bash
  npx @metaengine/protobuf-fetch service.proto ./src/api --bearer-auth API_TOKEN
  ```

- `--basic-auth <userEnv:passEnv>` — Basic authentication. Reads username and password from the two named env vars and sends `Authorization: Basic <base64(user:password)>`.

  ```bash
  npx @metaengine/protobuf-fetch service.proto ./src/api --basic-auth API_USER:API_PASS
  ```

- `--timeout <seconds>` — per-request timeout via `AbortSignal.timeout`.

  ```bash
  npx @metaengine/protobuf-fetch service.proto ./src/api --timeout 30
  ```

- `--custom-header <header=envVarName>` — static header from env var. Repeatable.

  ```bash
  npx @metaengine/protobuf-fetch service.proto ./src/api \
    --custom-header X-Tenant-ID=TENANT_ID \
    --custom-header X-App-Id=APP_ID
  ```

#### Fetch-distinctive

- `--import-meta-env` — use `import.meta.env` for env access (Vite, SvelteKit) instead of `process.env`
- `--result-pattern` — return `ApiResult<T>` instead of throwing, for structured error handling without exceptions
- `--middleware` — emit `Middleware` interface (`onRequest`, `onResponse`, `onError`) and accept a middleware array on `ClientConfig`
- `--error-handling` — gRPC-native error handling. Emits a `GrpcError` type and a `GrpcStatusCode` taxonomy, classifying errors by gRPC status code: `NOT_FOUND` / `PERMISSION_DENIED` → null, `INVALID_ARGUMENT` / `ALREADY_EXISTS` / `FAILED_PRECONDITION` → error body, `UNAUTHENTICATED` / `INTERNAL` / `UNAVAILABLE` → throw
- `--types-barrel` — emit an `index.ts` barrel per folder plus a root `index.ts` re-exporting everything

#### Type mapping

- `--type-mapping <name=target>` — opt-in override for the TypeScript type emitted for a protobuf type, keyed by its fully-qualified name. Repeatable. Unsupported targets are hard errors — no silent fallbacks.

  | Target | Emitted TS type |
  |--------|-----------------|
  | `string` | `string` |
  | `number` | `number` |
  | `Date` | `Date` |
  | `boolean` | `boolean` |

  ```bash
  npx @metaengine/protobuf-fetch service.proto ./src/api \
    --type-mapping google.protobuf.Timestamp=string \
    --type-mapping google.protobuf.Duration=string
  ```

  > Integer scalars (including `int64` / `uint64`) map to `number` by design so request bodies survive `JSON.stringify` and parsed responses match the wire shape. A `bigint` target is therefore not offered.
