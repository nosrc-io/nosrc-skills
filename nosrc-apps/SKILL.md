---
name: nosrc-apps
description: Build, verify and deploy small HTTPS endpoints on nosrc.io through its MCP tools (SPEC.md plus handler.js, with hosted key-value storage and per-app secrets). Use when asked to create, update, roll back or debug a nosrc app.
---

# nosrc.io apps

nosrc.io turns a SPEC (what the endpoints do, with test cases) plus a JavaScript handler into a live HTTPS app at `https://nosrc.app/a/<slug>`. The service runs your test cases before publishing. If any fail, nothing goes live and the previous version keeps running.

## Source of truth
Limits and the handler ABI change over time. Before writing code, call `get_handler_contract`. Call `validate_spec` to check a SPEC without deploying. If this skill and the tools disagree, the tools win.

## Workflow
1. Write the SPEC. Check it with `validate_spec`.
2. Call `get_handler_contract` and write `handler_js` against it.
3. `deploy_app` with `spec` and `handler_js`. Read the failure list if it is refused. It says which case failed.
4. To update a live app, call `get_app` for its current `version`, then `deploy_app` with `replace_version` (and `name` for the slug). The old version stays live unless the new one passes.
5. `rollback_app` returns to an earlier retained version. Storage and secrets are kept.
6. `delete_app` takes the app offline and purges its storage and secrets. Ask the user before deleting.

## SPEC format
```
# Service: my-service

## Endpoints
### GET /hello/:name
- Response 200

## Verification
### GET /hello/ann
- Response 200
- Body contains: ann
- JSONPath: $.hello = "ann"
```
- Required sections: `## Endpoints` and `## Verification`.
- Endpoint bullets are `- Response <status>`. List every status the handler can return, including 500 or 404 if used.
- Every endpoint needs at least one verification case, and every case must match exactly one endpoint. A case's status must be declared on that endpoint.
- Route parameters are `:name` segments and match one non-empty segment. There is no catch-all.
- Verification bullets: `Response <status>` (or `2xx`), `Request body:`, `Header: name=value` (request), `Response header: name=value`, `Body contains:` (response text), `JSONPath: $.a = "x"`. `Body:` means request input, not a response check.
- Verification proves only the cases you declare.

## Handler contract (summary, confirm with get_handler_contract)
```js
export async function handle(request, env) {
  // request: { method, scheme, authority, path, query, headers: [{name, value: Uint8Array}], body: Uint8Array, bodyText: string|null }
  return {
    status: 200,
    headers: [{ name: "content-type", value: new TextEncoder().encode("application/json") }],
    body: { tag: "text", val: JSON.stringify({ ok: true }) },
  };
}
```
- `body` is `{ tag: "text", val: string }` for text or `{ tag: "bytes", val: Uint8Array }` for binary data.
- Use `request.path` (percent-encoded), not a URL. `query` is the raw string without `?`, or null.
- Header values are `Uint8Array`, not strings. Headers are a list of `{name, value}`, not pairs.
- No imports, no network, no filesystem, no timers. Module state is volatile.
- Handle unknown paths and malformed input without throwing. The service sends malformed-input probes during verification.
- Hosted handlers can use `TextEncoder`, `TextDecoder`, `crypto.subtle` and `encodeURIComponent`.

## Storage: env.kv
- `await env.kv.get(key)`, `put(key, jsonValue)`, `delete(key)`, `list({prefix, limit, cursor})`.
- Per-app, persists across replace and rollback. Deleting the app purges it. Free apps keep storage 7 days after expiry, and a redeploy in that window restores it.
- Values must be JSON. Storage limits are defined by `get_handler_contract`. Storage errors are catchable `StorageError`s.
- Verification runs against a scratch store, never real data, so a case cannot rely on previously stored data. Make the first request in a case set up what it needs.
- Reads and writes are not transactional across requests. Do not assume atomic read-modify-write.

## Secrets: env.secrets
- `await env.secrets.get("NAME")` returns a string or `null`. Names use uppercase letters, digits and underscores, and start with a letter; consult `get_handler_contract` for constraints.
- **Never ask the user to paste a secret into chat, the SPEC or the handler.** Tell them to add secret `NAME` in the nosrc.io dashboard (App secrets panel on the app page). You can check which names exist with `list_secrets` (names only, never values).
- During verification every valid name returns the fixed text `nosrc-verification-secret`. Do not assert on a real value in a case.
- Never return a secret in a response. Exact copies in the status, headers or body make the service return HTTP 500 with `x-nosrc-error: secret-leak`. This scan is best-effort and does not catch encoded or transformed values, so do not rely on it. Use the secret only to call out or to compute a result.
- Missing secret: return a clear non-secret error (for example 503 with "secret NAME not configured") and declare that status in the SPEC.
- Secrets stay on replace and rollback. They are purged on explicit deletion and 7 days after Free expiry.

## Plans and lifetime
- Free: apps expire about 24 hours after the latest successful deploy. The URL is generated, so omit `name` for new apps.
- Starter and Pro do not expire and may pass `name` for a custom slug.
- Free workspaces also have smaller app, storage and secret counts. Read the contract for the numbers.
- Check https://nosrc.io/#pricing for current plans and availability.

## Common mistakes
- Using `request.url` or `new URL(request.url)` (use `request.path`).
- Returning headers as `[["k","v"]]` or strings.
- Handler throws on a bad path or empty body, so verification probes fail.
- Declaring a case status that the endpoint does not list.
- Echoing a secret in a response, even while debugging.
- Putting secrets in the SPEC or code.
- Forgetting `replace_version` when updating, which creates a new app instead.

## Exports
`export_app` produces a standalone project that runs on workerd. There, `env.kv` is in-memory (lost on restart) and `env.secrets.get(name)` reads an optional text binding named `SECRET_<name>`, otherwise `null`.
