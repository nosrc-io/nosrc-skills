---
name: nosrc-apps
description: Build, deploy and debug nosrc.io HTTPS apps via MCP (SPEC + handler.js, storage, secrets, allowlisted outbound fetch, custom domains). Use when asked to create, update, roll back or debug a nosrc app.
---

# nosrc.io apps

nosrc.io turns a SPEC (what the endpoints do, with test cases) plus a JavaScript handler into a live HTTPS app at `https://nosrc.app/a/<slug>`. The service runs your test cases before publishing. If any fail, nothing goes live and the previous version keeps running.

## Source of truth
Limits and the handler ABI change over time. Before writing code, call `get_handler_contract`. Call `validate_spec` to check a SPEC without deploying. If this skill and the tools disagree, the tools win.

## Workflow
1. Write the SPEC. Check it with `validate_spec`.
2. Call `get_handler_contract` and write `handler_js` against it.
3. If the task needs an external API:
   - Existing app: call `list_egress_hosts` for its slug first and compare with the hosts the handler needs.
   - New app: deploy it first. Verification needs no allowlist and no real secret, because `fetch` and `env.secrets.get` return synthetic or mocked values.
   - After the app exists, tell the user for each missing host: `Please allow <host> in the dashboard.` (owner or admin, **Outbound access** panel; agents cannot add hosts), and ask them to add any API key as an app secret in the dashboard. Never ask for the key in chat, the SPEC or the handler.
   - Write the handler so a refused fetch or a missing secret returns a clear non-secret error instead of crashing. Then test the real call after the user confirms the host and secret are set.
   - Never assume outbound access works.
4. `deploy_app` with `spec` and `handler_js`. Read the failure list if it is refused. It says which case failed.
5. To update a live app, call `get_app` for its current `version`, then `deploy_app` with `replace_version` (and `name` for the slug). The old version stays live unless the new one passes.
6. `rollback_app` returns to an earlier retained version. Storage and secrets are kept.
7. `delete_app` takes the app offline and purges its storage and secrets. Ask the user before deleting.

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
- Verification bullets: `Response <status>` (or `2xx`), `Request body:`, `Header: name=value` (request), `Response header: name=value`, `Body contains:` (response text), `JSONPath: $.a = "x"`, `Mock fetch: METHOD https://host/path -> STATUS [body]`, `Mock secret: NAME = fake-value`. `Body:` means request input, not a response check.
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
- No imports, no raw sockets; outbound HTTP only through `fetch` and the owner's allowlist. No filesystem or timers. Module state is volatile.
- Handle unknown paths and malformed input without throwing. The service sends malformed-input probes during verification.
- Hosted handlers can use `TextEncoder`, `TextDecoder`, `crypto.subtle` and `encodeURIComponent`.

## Egress (outbound requests)
- Hosted loader handlers use the standard `fetch(url, init)`. There is no `env` API for outbound requests; fetch is routed through nosrc's controlled gateway.
- Only the workspace owner or an admin can allow hosts in the dashboard's **Outbound access** panel on the app page. Agents can read the allowlist with `list_egress_hosts` (hostnames only); they cannot add or remove hosts. If a host is missing, tell the user exactly: `Please allow <host> in the dashboard.`
- Egress is available on paid plans (Starter, Pro and Team). On Free, fetch returns HTTP 403 with `x-nosrc-error: egress-not-available`.
- Allowlist entries are exact hostnames; wildcards are not supported. Requests must use HTTPS on port 443. IP addresses, single-label/local names, nosrc-owned hostnames and other reserved hostnames are refused.
- Redirects are not followed. A 3xx response is returned to the handler; if the handler makes another fetch to the redirect target, that hostname is checked against the allowlist again.
- Refusals are normal fetch responses, not exceptions. Always inspect `response.status` and `response.headers.get("x-nosrc-error")`. The error header values are `egress-not-available`, `egress-host-not-allowed`, `egress-limit`, `egress-response-too-large`, `egress-blocked-address` and `egress-unavailable`. Return a clear, non-secret error to the caller and declare the relevant response status in the SPEC.
- Verification makes no network requests. A `Mock fetch:` bullet sets the response for one exact method and URL. A fetch with no matching mock returns status 200, header `x-nosrc-verification: egress` and body `nosrc-verification-egress`. Do not assert on real remote content in verification. The handler must tolerate that synthetic plain-text body; for example, do not require the response to contain valid JSON. Test real remote calls after deployment.
- Limits apply to outbound calls per handler request, request and response body sizes, request time, per-app rates and workspace daily totals. Read `get_handler_contract` for the current numbers. Storage-write and egress daily caps are enforced only when `STORAGE_WRITE_CAPS_ENABLED` is enabled; it is currently off. Plan for refusals, failures and slow responses.
- Do not send a secret to an external host unless that is the intended operation. Egress plus secrets lets the handler send secret values out; include only the credentials and data the remote API actually needs.
- Standalone exports have no nosrc egress gateway. Their `fetch` is unrestricted by nosrc; the hosted allowlist, plan gate and egress limits do not apply.

## Storage: env.kv
- `env.kv` methods (all async): `get`, `put`, `putIfAbsent`, `incr`, `delete`, `list`, `compareAndSwap`. Read `get_handler_contract` for signatures.
- Per-app, persists across replace and rollback. Deleting the app purges it. Free apps keep storage 7 days after expiry, and a redeploy in that window restores it.
- Per-app limits are Free 16 MiB, Starter 64 MiB, Pro 128 MiB and Team 512 MiB; workspace pools are 16 MiB, 250 MiB, 500 MiB and 10 GiB respectively.
- Values must be JSON. Storage limits are defined by `get_handler_contract`. Storage errors are catchable `StorageError`s.
- Verification runs against a scratch store, never real data, so a case cannot rely on previously stored data. Make the first request in a case set up what it needs.
- For counters, locks and other atomic state use `incr`, `putIfAbsent` or `compareAndSwap`. Never do `get` then `put`.

## Secrets: env.secrets
- `await env.secrets.get("NAME")` returns a string or `null`. Names use uppercase letters, digits and underscores, and start with a letter; consult `get_handler_contract` for constraints.
- **Never ask the user to paste a secret into chat, the SPEC or the handler.** Tell them to add secret `NAME` in the nosrc.io dashboard (App secrets panel on the app page). You can check which names exist with `list_secrets` (names only, never values).
- During verification a name returns the case's `Mock secret:` value, or `nosrc-verification-secret` if there is none. The SPEC is stored with the app, so mock values must be fake.
- Never return a secret in a response. Exact copies in the status, headers or body make the service return HTTP 500 with `x-nosrc-error: secret-leak`. This scan is best-effort and does not catch encoded or transformed values, so do not rely on it. Use the secret only to call out or to compute a result.
- Missing secret: return a clear non-secret error (for example 503 with "secret NAME not configured") and declare that status in the SPEC.
- Secrets stay on replace and rollback. They are purged on explicit deletion and 7 days after Free expiry.

## Custom domains
- Paid plans only: Starter includes 1 custom domain, Pro includes 3, and Team includes 20 per workspace; Free includes none. One hostname per app. Public subdomains such as `api.example.com` work; apex domains such as `example.com` are refused.
- Agents can only read: `list_custom_domains` shows hostnames and state. Agents cannot add, verify or remove a domain.
- To add one, tell the user: `Please add <hostname> under Custom domain on the app page in the dashboard.` The dashboard shows the TXT and CNAME records to create at their DNS provider.
- A domain serves traffic only once its state is Active. Test the real URL before reporting it as working.

## Plans and lifetime
- Free: apps expire about 24 hours after the latest successful deploy. The URL is generated, so omit `name` for new apps.
- Starter, Pro and Team do not expire and may pass `name` for a custom slug.
- Per-app secret limits are Free 5, Starter 20, Pro 50 and Team 50.
- Pricing and limits: Free is $0; Starter is $2/month ($20/year); Pro is $5/month ($50/year); Team is $20/month and Coming soon (not purchasable; no checkout or Stripe price). App slots are 1 / 3 / 10 / 50; test deploys/day are 5 / 15 / 30 / 80; test deploys/month are 15 / 60 / 150 / 300; app requests/day are 500 / 1,500 / 3,500 / 7,500.
- Seats are 1 / 1 / 1 / up to 5 (Team roles coming soon). Workspace daily storage-write caps are 700 / 1,300 / 4,100 / 6,400 and egress caps are 0 / 1,000 / 3,500 / 4,500; both are enforced only when `STORAGE_WRITE_CAPS_ENABLED` is on, currently false.
- Log retention is 1 / 3 / 7 / 30 days; log lines/day are 1,000 / 10,000 / 50,000 / 200,000; log lines/month are 15,000 / 150,000 / 750,000 / 2,000,000; shipping destinations are 0 / 1 / 2 / 4. Log capture/shipping flags are off, so keep describing these features as coming soon.
- Free workspaces also have smaller app, storage and secret counts. Read the contract for the numbers.
- Check https://nosrc.io/#pricing for current plans and availability.

## Common mistakes
- Using `request.url` or `new URL(request.url)` (use `request.path`).
- Returning headers as `[["k","v"]]` or strings.
- Handler throws on a bad path or empty body, so verification probes fail.
- Declaring a case status that the endpoint does not list.
- Echoing a secret in a response, even while debugging.
- Putting secrets in the SPEC or code.
- Fetching a host the user has not allowed.
- Asserting real remote content in a verification case.
- Assuming redirects are followed.
- Ignoring the status of a refused fetch.
- Forgetting `replace_version` when updating, which creates a new app instead.

## Exports
`export_app` produces a standalone project that runs on workerd. There, `env.kv` is in-memory (lost on restart), `env.secrets.get(name)` reads an optional text binding named `SECRET_<name>`, otherwise `null`, and `fetch` is unrestricted by nosrc because standalone exports have no egress gateway.
