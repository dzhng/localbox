# 05 Owner sign-in

## Contract

A private URL (the default) serves only its account's signed-in user. A browser
without a session is sent to sign in at `api.localbox.sh` (never on
`localbox.host`) and comes back with a cookie valid for that one URL. Requests
that aren't navigations get 401. `--public` URLs skip this.

## Seam

- Server: `apps/relay/src/url-auth.ts`, routed from `handleIdentity` in
  `apps/relay/api/[...path].ts` (the existing `/api/auth/*` rewrite in
  `vercel.json` already reaches it), pages from `oauth-pages.ts`:
  - `GET /api/auth/url?host&n&r` needs a browser session `__Host-lb_account`
    (new Convex `browserSessions {tokenHash, accountId, expiresAt}`; expired
    rows go in the existing daily `relay:cleanupExpired`). Without one, the
    existing email-code sign-in runs with its limits, through
    `signin:verifyForAgent` — renamed `signin:verifyAccount`, since it now
    serves every sign-in that creates no machine (MCP and browsers alike), with
    its consumers (`packages/state/src/index.ts`, `repository-oauth.ts`,
    `tests/fixtures/convex-public-functions.ts`).
  - It checks the host's row is private, not blocked and owned by that
    account, then mints an ES256 grant (`tokens.signUrlGrant`: `{aud:
    "localbox-url", host, url, sandbox, nonce, jti, exp: +60 s}`) and delivers
    it in a form POST to `https://<host>/__localbox/callback`, submitted by one
    inline script with a visible "Continue" button as the no-script fallback,
    so the grant never appears in a URL, Referer or log.
- Daemon `VisitAuthorizer` (implements 02's `IngressAuthority`):
  - A navigation without a session gets a `__Host-lb_n` nonce cookie
    (`SameSite=None; Secure; HttpOnly`, 5 minutes: the callback is a cross-site
    POST, which a `Lax` cookie would not ride) and a 302 to the server.
  - The callback checks signature against the `jwks` and `issuer` of the last
    `ingress.config` push (02), `aud`, host, current `urlId`, nonce, unused
    `jti` (remembered in memory until `exp`).
  - It sets `__Host-lb_s` = HMAC(`machinePaths().ingressKey`, {url, sandbox,
    exp}), Secure, HttpOnly, SameSite=Lax. The key (`<root>/ingress-key`, 32
    random bytes, 0600) is made by the daemon on first use, passed by
    `DaemonLaunch` like the other paths, and never leaves the Mac.
  - `r` must start with `/` and not `//` or `/\`.
  - Private routes refuse `Sec-Fetch-Site: same-site|cross-site` unless it is a
    GET navigation or the `/__localbox/callback` POST (until the PSL entry,
    every `*.localbox.host` is same-site).
- Grants and Convex tokens can't be swapped: a URL grant is refused by Convex
  (`applicationID` `localbox-convex`) and a Convex token is refused as a grant.

## Human can see

Open a private URL in a browser, sign in, see the app; a second private URL of
the same account needs no new code; an incognito window is sent to sign in.

## Verify

- u: grant matrix (expired, wrong audience, host, url, account, replayed jti),
  token-swap refusals both ways, open-redirect cases.
- s: tampered HMAC; URL A's cookie on host B; cookie stripped before the guest;
  the nonce cookie's attributes.
- l, probe 53: the whole flow with a curl cookie jar through the stand-in.
- Visual: the sign-in page variant. Run screenshot-critique on the shot, then
  compare-screenshots against today's `renderCodePage`; the slice variable is
  the copy naming the host, layout out of scope. Non-blocking checkpoint: open
  the shots with preview-shots, wait about 5 minutes, then decide, record it in
  choices.md, and close them.

## Delegated

Page wording; browser-session lifetime (≤ 30 days) and URL cookie lifetime
(≤ 12 h), written into SECURITY.md.

## Must stay green

OAuth and MCP sign-in tests (`tests/oauth-mcp.test.ts`,
`tests/oauth-email-flow.test.ts`, `tests/signin.test.ts`); probes 08, 51.
