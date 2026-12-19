---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://resend.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://resend.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Building an OAuth client for Resend

> Implement an OAuth 2.1 + PKCE client against the Resend API, from scratch or with a library.

Resend implements OAuth 2.0 and 2.1, including Proof Key for Code Exchange (PKCE) for authorization code exchanges. A client's `client_id` comes from one of three places:

1. Pre-registration: Resend issues a fixed `client_id`, plus a `client_secret` if the client has a backend.
2. [Client ID Metadata Document](#client-id-metadata-documents) (CIMD): the `client_id` is the HTTPS URL of a JSON document you host, which Resend fetches to read the client's metadata.
3. Dynamic Client Registration (DCR): the client registers itself at runtime via POST /oauth/register and is issued a `client_id` then.

**Prefer CIMD over DCR:** it gives the client one identity across every install instead of a new registration each time, and the consent screen can name the host that published the document rather than a name the client picked for itself.

Resend supports both **public** and **confidential** clients. PKCE is required on every authorization code exchange regardless of type:

* **Public clients** authenticate with PKCE alone. Register them with `token_endpoint_auth_method: "none"` (the default), or declare that value in the metadata document. Use a public client when it can't keep a secret, such as native apps, CLIs, and single-page apps.
* **Confidential clients** additionally authenticate at the token and revocation endpoints. A registered client presents a `client_secret`: register it with `token_endpoint_auth_method: "client_secret_basic"` (or `client_secret_post`) to have Resend issue the secret. A CIMD client can't carry a secret, since its document is world-readable, so it signs a JWT with its own private key instead ([`private_key_jwt`](#private-key-jwt)). Use a confidential client when it has a backend that can keep a credential private, such as a server-side web app.

Because Resend does not offer self-service verification or domain-ownership checks yet, pre-register remote third-party clients rather than registering them dynamically, but you can register them with the same register endpoint.

The Resend dashboard hosts the login and consent screen. Your client only needs to open the authorization URL in a browser and handle the callback. You don't build any consent UI yourself.

## Recommended implementation paths

The standard case is registering beforehand, and the worked examples below use it. A metadata document is the next best thing for clients that can't predict their own deployment details ahead of time, like an MCP server: it works for hosted apps and local tools alike, and one document serves every install. Register dynamically only when the client can't host a document.

Also decide whether the client is public or confidential. A client running entirely on the user's machine, such as a native app, CLI, or single-page app, can't hide a secret, so register it as public (`none`). A client with a server-side backend should register as confidential (`client_secret_basic`) and keep the issued `client_secret` out of any user-facing code. A CIMD client makes the same choice in its document: `none` for a public client, or [`private_key_jwt`](#private-key-jwt) for a confidential one. The [pre-registered remote client](#pre-registered-remote-client) section below covers the confidential path, and the [local client](#local-client) section covers the public one.

## Scopes

Use the smallest scope that works for your integration:

* `emails:send` is enough for send-only routes. It works like an API key with [Sending access](https://resend.com/docs/dashboard/api-keys/permissions.md#sending-access) and can call only these routes:
  * [`POST /emails`](https://resend.com/docs/api-reference/emails/send-email)
  * [`POST /emails/batch`](https://resend.com/docs/api-reference/emails/send-batch-emails)
  * [`POST /broadcasts/:broadcast_id/send`](https://resend.com/docs/api-reference/broadcasts/send-broadcast)
  * [`POST /inboxes/:inbox_id/threads/:thread_id/emails/:email_id/reply`](https://resend.com/docs/api-reference/inboxes/reply-thread-email)
  * [`POST /inboxes/:inbox_id/drafts`](https://resend.com/docs/api-reference/inboxes/create-draft)
  * [`POST /inboxes/:inbox_id/drafts/:draft_id/send`](https://resend.com/docs/api-reference/inboxes/send-draft)
* `full_access` is required for every other API route.

A client that omits `scope` gets both scopes by default, whether it registered dynamically or declared no `scope` in its metadata document. Pass `scope` explicitly during registration and authorization instead of relying on that default.

## Request encoding and `resource`

Dynamic client registration uses JSON, and so does a metadata document. The token and revocation endpoints accept both JSON and `application/x-www-form-urlencoded`, but prefer form encoding for `/oauth/token` and `/oauth/revoke`, since that's what most OAuth libraries send by default.

Resend does not support RFC 8707 resource indicators yet. Don't send or rely on `resource` in authorization or token requests. It's accepted but ignored.

## Generating PKCE values and state

Before starting the authorization request, generate three values:

* `code_verifier`: a high-entropy random string kept only by the client. See
  [Token](https://resend.com/docs/api-reference/oauth/token.md#pkce) for the length and character set it
  must use.
* `code_challenge`: the base64url-encoded SHA-256 hash of the `code_verifier`.
* `state`: a high-entropy random string used to bind the callback to the request that started the flow.

The `code_verifier` is sent only during the token exchange. The `code_challenge` is sent during authorization. The `state` is sent during authorization and must come back unchanged on the callback.

```javascript theme={"theme":{"light":"github-light","dark":"vesper"}}
import { createHash, randomBytes } from 'node:crypto';

function base64url(input) {
  return Buffer.from(input).toString('base64url');
}

const codeVerifier = base64url(randomBytes(64));
const codeChallenge = base64url(
  createHash('sha256').update(codeVerifier).digest(),
);
const state = base64url(randomBytes(24));
```

For a remote client, store `state` and `codeVerifier` server-side before redirecting the user to us. For a local client, keep them in memory while the temporary callback server is running.

## Client ID Metadata Documents

Instead of registering, host a JSON document that describes the client and pass its HTTPS URL as the `client_id`:

```
GET /oauth/authorize?client_id=https%3A%2F%2Fexample.com%2Foauth%2Fclient.json&response_type=code&...
```

Resend fetches that URL, reads the client metadata from it, and runs the rest of the flow exactly as it does for a registered client. There's no registration call and no issued `client_id` to store. The client hardcodes its own document URL, and sends the same value as `client_id` at `/oauth/token` and `/oauth/revoke`.

This follows the [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/) draft. The rules below are the parts specific to Resend.

Host the document on a site you control, whatever the client is. A hosted app serves it next to the app and lists its own `https` callback. A CLI or desktop app serves it on the vendor's website and lists loopback callbacks, since the document only has to name the client, not run it.

### The document

```json theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "client_id": "https://example.com/oauth/client.json",
  "client_name": "Example App",
  "client_uri": "https://example.com",
  "logo_uri": "https://example.com/logo.png",
  "redirect_uris": ["https://example.com/oauth/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none",
  "scope": "emails:send"
}
```

The fields are the [registration](https://resend.com/docs/api-reference/oauth/register.md) fields, with extra rules:

| Field | Rule |
| - | - |
| `client_id` | Required. Must equal the document's own URL, character for character. |
| `client_name` | Required, 1–200 characters. |
| `redirect_uris` | Required, 1 to 10 entries. An `https` URI must be on the same host as the document. See [Redirect URIs](#redirect-uris-in-a-document). |
| `token_endpoint_auth_method` | `none` (or omitted) for a public client, or `private_key_jwt`. A document is public, so it can't authenticate with a secret. |
| `client_secret` | Must be absent. |
| `jwks_uri` | Required with `private_key_jwt`, and must be absent otherwise. Same URL rules as the document URL, on the same host as the document. |
| `jwks` | Must be absent. Publish the key set at `jwks_uri` instead. |
| `token_endpoint_auth_signing_alg` | Optional, with `private_key_jwt` only. One of `RS256`, `PS256`, or `ES256`. When set, assertions signed with any other algorithm are rejected. |
| `grant_types` | Must include `authorization_code`. Values Resend doesn't support are ignored rather than rejected. |
| `response_types` | If present, `["code"]` only. |
| `scope` | Space-delimited, and every value must be [supported](#scopes). Pass it explicitly: an omitted `scope` gives the client both scopes. |
| `logo_uri` | Optional, `http` or `https`. Shown on the consent screen only when it's served from the same host as the document. |
| `client_uri` | Optional. Read but not otherwise used. |

Apart from `grant_types`, a declaration Resend can't honor fails the whole document rather than being dropped from it. A client that declares `client_secret_basic`, for instance, gets an error rather than being downgraded to an unauthenticated one.

### The document URL

The URL is the client's identity, and it's compared as an exact string with no normalization. Serve the document at a URL that survives a parse-and-serialize round trip: lowercase host, no explicit `:443`, no `.` or `..` segments. It must use `https`, have a path (`https://example.com` alone won't do), and carry no fragment and no userinfo. Maximum 2048 characters.

Treat the URL as permanent. Moving the document makes a different client, and every user has to authorize again.

### Redirect URIs in a document

A document proves that you control its host, and nothing else:

* An `https` redirect URI must be on the same host as the document URL. A document at `https://example.com/oauth/client.json` can't name a callback on `app.example.net`.
* Loopback `http` URIs (`127.0.0.1`, `localhost`, `[::1]`) are exempt. A loopback address names the user's own machine rather than a publisher, so there's nothing to compare. Port variance works the same way it does for a registered client.
* Private-use URI schemes (e.g. `cursor://`) are exempt too, since they carry no web host at all.

### Private key JWT

A CIMD client with a backend can authenticate with a key pair instead of a secret, following [RFC 7523](https://datatracker.ietf.org/doc/html/rfc7523). The private key never leaves the client, so it can live in a hardware security module, and Resend only ever sees the public key.

Declare it in the document, and publish the public key set at `jwks_uri`, on the same host:

```json theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "client_id": "https://example.com/oauth/client.json",
  "client_name": "Example App",
  "redirect_uris": ["https://example.com/oauth/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "token_endpoint_auth_method": "private_key_jwt",
  "token_endpoint_auth_signing_alg": "ES256",
  "jwks_uri": "https://example.com/oauth/jwks.json",
  "scope": "emails:send"
}
```

The key set is a standard JWK Set (`{"keys": [...]}`). Give each key a `kid` and put it in the JWT header, so Resend can pick the right key. Resend fetches the key set without following redirects, with a 16 KB limit and a 5 second timeout.

On every call to `/oauth/token` and `/oauth/revoke`, send a newly signed JWT in place of a secret:

```
client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
client_assertion=<signed JWT>
```

| Part | Value |
| - | - |
| `alg` (header) | `RS256`, `PS256`, or `ES256`, matching `token_endpoint_auth_signing_alg` when it's declared. |
| `kid` (header) | The `kid` of a key in the key set. |
| `iss` and `sub` | Both the document URL, the same value as `client_id`. |
| `aud` | `https://api.resend.com`. |
| `jti` | A unique random value. Each one is accepted once, so a replayed assertion fails. |
| `exp` | Required, at most 10 minutes ahead. A minute is plenty. |

`client_id` can be omitted from the request body, since the assertion carries it.

To rotate a key, publish the new key next to the old one, then start signing with the new `kid`. Resend refetches the key set when it sees a `kid` it doesn't know, at most once every 30 seconds, so wait 30 seconds after publishing before switching. Then remove the old key.

An ES256 signature from an HSM or a cloud KMS usually comes back DER-encoded. Convert it to the raw 64-byte `R || S` form a JWT expects before base64url-encoding it.

### Hosting and caching

Resend fetches the document when a browser hits `/oauth/authorize`.

* Redirects aren't followed. Serve the document at the exact URL with a `2xx`.
* 5 KB maximum, 5 second timeout. A real document is a few hundred bytes.
* The document must be reachable. A fetch that fails, or a document that doesn't validate, fails the authorization with `invalid_client`. Resend won't fall back to an older copy, since a stale document can name a redirect URI you no longer control.
* `cache-control: max-age` is honored, clamped between 5 minutes and 24 hours. A document sent with `no-store` still gets the 5-minute floor.

Only `/oauth/authorize` fetches. Token, refresh, and revoke requests use the copy Resend already holds, so a document that's briefly unreachable doesn't break clients that already have a grant.

Because of the 5-minute floor, allow time for an edit to take effect. If a CDN caches the file too, the two windows stack.

### On the consent screen

Resend has no self-service verification yet, so a CIMD client is unverified. The consent screen headlines the document's host rather than `client_name`, since the host is the part Resend can check. `client_name` is shown as the client's own claim about itself.

Being unverified affects errors too. Once `client_id` and `redirect_uri` are validated, `/oauth/authorize` redirects an error back to the callback only when the target is a loopback address, a private-use scheme, or a verified client. An unverified `https` callback gets a JSON error instead, which stops the endpoint from being used as an open redirect. Handle both.

## Pre-registered remote client

A remote client must use an HTTPS redirect URI owned by the app, for example `https://example.com/oauth/callback`.

Because a remote client has a backend that can keep a secret, register it as confidential: pass `token_endpoint_auth_method: "client_secret_basic"` and store the `client_secret` Resend returns. That secret is shown only once at registration, so persist it securely and never expose it in browser or client-side code. It's then presented on every token and revocation call, in addition to PKCE.

For remote apps, you can still use [POST /oauth/register](https://resend.com/docs/api-reference/oauth/register.md) manually while we don't have a central place in the app to create clients.

```mermaid theme={"theme":{"light":"github-light","dark":"vesper"}}
sequenceDiagram
    autonumber
    participant C as App backend
    participant B as User browser
    participant AS as Resend OAuth API
    participant D as Resend dashboard

    Note over C: Generate PKCE values and state<br>Store alongside the user's session

    C->>B: 302 redirect to /oauth/authorize URL
    B->>AS: GET /oauth/authorize<br>client_id, redirect_uri, scope,<br>state, code_challenge
    AS-->>B: 302 redirect to dashboard consent URL
    B->>D: User reviews and approves request
    D-->>B: 302 redirect_uri with code + state
    B->>C: Callback with code + state

    Note over C: Verify state against the stored session value

    C->>AS: POST /oauth/token<br>Basic auth (client_id + client_secret)<br>grant_type=authorization_code<br>code, redirect_uri, code_verifier
    AS-->>C: access_token + refresh_token
```

**1. Load the pre-issued client\_id and client\_secret**

**2. Generate PKCE and state**

`code_verifier`, `code_challenge`, and `state`. See
[above](#generating-pkce-values-and-state).

**3. Store state and code\_verifier server-side**

Tie them to the user's session.

**4. Redirect the user's browser to /oauth/authorize**

**5. Handle the callback on the app's backend**

**6. Reject invalid callbacks**

A missing `code`, mismatched or missing `state`, or an `error` query
parameter should all be treated as failures.

**7. Exchange the code server-side**

Use the original `code_verifier`, and present the `client_secret` via HTTP
Basic auth.

**8. Store the refresh token securely**

**9. Serialize refreshes**

Atomically replace the stored refresh token after every refresh.

Example authorization URL:

```
GET /oauth/authorize?client_id=550e8400-e29b-41d4-a716-446655440000&response_type=code&redirect_uri=https%3A%2F%2Fexample.com%2Foauth%2Fcallback&scope=emails%3Asend&state=STATE_VALUE&code_challenge=CODE_CHALLENGE_VALUE&code_challenge_method=S256 HTTP/1.1
Host: api.resend.com
```

Example code exchange. The `-u` flag sends the `client_id` and `client_secret` as HTTP Basic auth, so `client_id` isn't repeated in the body:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/oauth/token' \
     -H 'Content-Type: application/x-www-form-urlencoded' \
     -u '550e8400-e29b-41d4-a716-446655440000:CLIENT_SECRET' \
     -d 'grant_type=authorization_code&code=AUTHORIZATION_CODE&redirect_uri=https%3A%2F%2Fexample.com%2Foauth%2Fcallback&code_verifier=CODE_VERIFIER_VALUE'
```

## Local client

A local client must use a loopback redirect URI or a private-use URI scheme, per RFC 8252. Prefer `127.0.0.1` with a random local port, for example `http://127.0.0.1:49152/oauth/callback`. A native app the operating system routes to can use its own scheme instead, such as `cursor://oauth/callback`.

Loopback redirect URIs allow port variance, whether they come from registration or from a metadata document. The host, path, and query string must still match, and `localhost` and `127.0.0.1` count as different hosts. For example, a client can declare `http://127.0.0.1/oauth/callback` and later authorize with `http://127.0.0.1:49152/oauth/callback`.

The sequence below registers dynamically. With a [metadata document](#client-id-metadata-documents), skip the registration step: the `client_id` is the document's URL, and the loopback redirect URI is listed in the document.

```mermaid theme={"theme":{"light":"github-light","dark":"vesper"}}
sequenceDiagram
    autonumber
    participant C as Local client
    participant B as User browser
    participant AS as Resend OAuth API
    participant D as Resend dashboard

    Note over C: Bind loopback callback server<br>Generate PKCE values and state

    C->>AS: POST /oauth/register<br>loopback redirect_uri, minimum scope
    AS-->>C: client_id

    C->>B: Open /oauth/authorize URL
    B->>AS: GET /oauth/authorize<br>client_id, redirect_uri, scope,<br>state, code_challenge
    AS-->>B: 302 redirect to dashboard consent URL
    B->>D: User reviews and approves request
    D-->>B: 302 redirect_uri with code + state
    B->>C: Callback with code + state

    Note over C: Verify state, then close the server

    C->>AS: POST /oauth/token<br>grant_type=authorization_code<br>code, redirect_uri, code_verifier
    AS-->>C: access_token + refresh_token
```

**1. Bind a temporary callback server**

Pick a random high port and bind it to `127.0.0.1` or `[::1]`, never
`0.0.0.0`.

**2. Generate PKCE and state**

`code_verifier`, `code_challenge`, and `state`. See
[above](#generating-pkce-values-and-state).

**3. Get a client\_id**

Use the URL of a [metadata document](#client-id-metadata-documents) that
lists the loopback redirect URI and the minimum required scope. If the
client can't host one, register dynamically with the same values instead.
See [Register Client](https://resend.com/docs/api-reference/oauth/register.md).

**4. Open the authorize URL in the user's browser**

Don't prefetch `/oauth/authorize` from your process and follow the redirect
yourself. The user needs to see the consent screen.

**5. Let the browser follow the redirect to the dashboard consent screen**

**6. Handle exactly one callback, then close the server**

**7. Reject invalid callbacks**

A missing `code`, mismatched or missing `state`, or an `error` query
parameter should all be treated as failures.

**8. Exchange the code**

Use the original `code_verifier`. See [Token](https://resend.com/docs/api-reference/oauth/token.md).

**9. Store the newest refresh token after every token response**

Close the loopback server after success or timeout.

### Dynamic client registration

Pass `scope` explicitly. If DCR omits `scope`, Resend registers the client with both scopes by default.

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/oauth/register' \
     -H 'Content-Type: application/json' \
     -d $'{
  "client_name": "Example Local OAuth Client",
  "redirect_uris": ["http://127.0.0.1/oauth/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none",
  "scope": "emails:send"
}'
```

The response returns a UUID `client_id`:

```json theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "client_id": "550e8400-e29b-41d4-a716-446655440000",
  "client_id_issued_at": 1750000000,
  "client_name": "Example Local OAuth Client",
  "redirect_uris": ["http://127.0.0.1/oauth/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none",
  "scope": "emails:send"
}
```

### Authorization request

Do not have a backend or CLI process prefetch `/oauth/authorize` and then open the returned dashboard URL. Instead, open the authorization URL in the user's browser and let the browser follow the redirect to the dashboard.

```javascript theme={"theme":{"light":"github-light","dark":"vesper"}}
const authorizationUrl = new URL('https://api.resend.com/oauth/authorize');
authorizationUrl.search = new URLSearchParams({
  client_id: '550e8400-e29b-41d4-a716-446655440000',
  response_type: 'code',
  redirect_uri: 'http://127.0.0.1:49152/oauth/callback',
  scope: 'emails:send',
  state,
  code_challenge: codeChallenge,
  code_challenge_method: 'S256',
}).toString();

openBrowser(authorizationUrl.toString());
```

After approval, Resend redirects back to the exact `redirect_uri` used in the authorization request:

```
GET /oauth/callback?code=AUTHORIZATION_CODE&state=STATE_VALUE HTTP/1.1
Host: 127.0.0.1:49152
```

Verify that the returned `state` matches the original `state` before exchanging the code.

### Authorization code exchange

The `redirect_uri` in the token request must match the `redirect_uri` from the authorization request.

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/oauth/token' \
     -H 'Content-Type: application/x-www-form-urlencoded' \
     -d 'grant_type=authorization_code&client_id=550e8400-e29b-41d4-a716-446655440000&code=AUTHORIZATION_CODE&redirect_uri=http%3A%2F%2F127.0.0.1%3A49152%2Foauth%2Fcallback&code_verifier=CODE_VERIFIER_VALUE'
```

The response includes a JWT access token and an opaque refresh token:

```json theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "access_token": "eyJhbGciOiJFUzI1NiIsImtpZCI6Im9hdXRoX2tleSIsInR5cCI6ImF0K2p3dCJ9...",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_token": "JcL7aYfE7S9h3L4qv0o2e1w8m6n5b3x9RkP2tD4uV6Q",
  "scope": "emails:send"
}
```

### Refresh token exchange

Refresh tokens rotate on every successful refresh. Serialize refresh operations for a grant, and store the new refresh token atomically with the rest of the response. If refresh succeeds but the new refresh token isn't persisted, you'll need to reauthorize. Retrying an old token from multiple workers can revoke the whole grant: a replay fails with `invalid_grant` either way, and it also revokes the grant unless the rotation happened within the last minute. Don't rely on that window. See [Token](https://resend.com/docs/api-reference/oauth/token.md) for the reuse-detection details.

Each refresh resets the new token's 60-day lifetime, so a client that refreshes regularly never has to reauthorize.

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/oauth/token' \
     -H 'Content-Type: application/x-www-form-urlencoded' \
     -d 'grant_type=refresh_token&client_id=550e8400-e29b-41d4-a716-446655440000&refresh_token=JcL7aYfE7S9h3L4qv0o2e1w8m6n5b3x9RkP2tD4uV6Q'
```

## Revoking access

To disconnect a client, revoke the refresh token:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/oauth/revoke' \
     -H 'Content-Type: application/x-www-form-urlencoded' \
     -d 'client_id=550e8400-e29b-41d4-a716-446655440000&token=JcL7aYfE7S9h3L4qv0o2e1w8m6n5b3x9RkP2tD4uV6Q&token_type_hint=refresh_token'
```

A confidential client must authenticate this request too, the same way it does at the token endpoint. For example, pass its `client_secret` with `curl -u 'CLIENT_ID:CLIENT_SECRET'` instead of sending `client_id` in the body.

Access tokens are JWTs and can't be revoked individually. Revoking the refresh token revokes the grant. See [Revoke Token](https://resend.com/docs/api-reference/oauth/revoke.md).
