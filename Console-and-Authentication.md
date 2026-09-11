# Console and authentication

The React/TanStack Start console provides workflow browsing, instance monitoring, and definition submission. Live instance changes use SSE. Definition authoring includes a YAML/JSON editor, file import, persisted drafts, schema validation, and controller dry-run preview.

## Request path

The shared Gateway serves the console and routes `/dws-admin/*` through Dapr's bearer-gated service-invocation path to admin. Admin relays deployment requests to the controller. Browser calls stay on one origin; the current admin service does not provide browser CORS headers.

The console uses OIDC Authorization Code + PKCE. Its token boundary obtains a fresh access token for each read, write, and SSE connection. Admin queries wait for sign-in; token acquisition failures and `401` responses are session outcomes, not anonymous retry opportunities. SSE uses fetch streaming so it can send authorization headers and refresh tokens on reconnect.

Tokens remain in memory, outside web storage, cookies, URLs, query keys, and logs.

## Configuration

| Setting | Meaning |
|---|---|
| `VITE_DWS_ADMIN_URL` | Build-time API base; default `/dws-admin` |
| `VITE_OIDC_ISSUER_URI` | Build-time issuer/discovery URL; must match the provider |
| `VITE_OIDC_CLIENT_ID` | Public client registered at the provider |
| `VITE_OIDC_SCOPES` | Extra scopes; `openid` is supplied by the client library |
| `DWS_ADMIN_PROXY_TARGET` | Development-only Vite proxy target; default `http://127.0.0.1:3001` |
| `PORT` | Production Node host port; default `3000` |

Vite embeds `VITE_*` values during build. Changing pod environment values after building does not reconfigure the browser bundle. Register the console's exact root URL, including its trailing slash, as the provider redirect URI (`dex.consoleRedirectURI` for bundled Dex).

## Local and production runs

Run admin on port `3001` when the console uses its default development port `3000`. Configure a reachable OIDC provider, install dependencies, and run `pnpm dev` in the console directory. Use the console origin for API requests through the Vite proxy.

For production, `pnpm build` creates client assets and a server fetch handler; `node server.js` hosts both and exposes `/healthz`.

Bundled-provider browser sessions, logout, and remaining live interoperability checks are tracked in the [auth roadmap](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/dws-auth.md). Their acceptance is separate from the implemented bearer transport.

Sources: [console transport guide](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-console/README.md#admin-transport-authentication), [submission roadmap](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/dws-console-submission.md), [admin guide](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-admin/README.md).
