# AGENTS.md

## Cursor Cloud specific instructions

`bitbucket-client` is a small JavaScript **library** (not a server/app) that wraps
Bitbucket's REST API using `axios`. There are no local services, database, or dev
server to run. Package manager is **Yarn** (`yarn.lock`).

Standard commands (see `package.json`):
- Install: `yarn install`
- Build: `yarn build` (runs `rollup -c`, emits `dist/main.js`)
- Test: `yarn test` is a placeholder that intentionally exits 1 — there is **no test suite**.
- Lint: none configured (no ESLint / no `.flowconfig`, despite `// @flow` annotations).

Non-obvious notes:
- The library entry point is `src/index.js`; consumers `require('dist/main.js')` after building.
- `BitBucketClient(username, password)` always attaches a Basic `Authorization` header,
  so every request is treated as authenticated. Hitting the live API without valid
  credentials returns `401` from `AtlassianEdge` (the round-trip still proves the client works).
  A `200` with data requires valid Bitbucket credentials (username + app password).
- `getAll(...)` sends a GET request **with a body** (`{ data: options }`); CloudFront
  rejects GET-with-body with `403`. Prefer body-less methods (e.g. `pullRequests.get(...)`)
  when smoke-testing connectivity.
- Quick end-to-end smoke test: build, then in Node
  `const C = require('./dist/main.js'); new C('u','p').repos.pullRequests.get('atlassian','aui',1)`.
- The build warning "'axios' ... treating it as an external dependency" is expected
  (axios is intentionally external in the CommonJS bundle).
