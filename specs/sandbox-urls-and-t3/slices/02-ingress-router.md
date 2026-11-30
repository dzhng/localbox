# 02 Ingress router

## Contract

A request reaches a sandbox only when its Host exactly matches a route and the
access check passes; everything else gets one fixed 404 that doesn't reveal
whether a sandbox exists. HTTP/1.1 and WebSockets work. This slice ships with
routes set by tests, an authority that denies every private route, and no wake
(a sleeping sandbox answers 503); 03 feeds real routes, 04 wakes, 05 signs in.

## Seam

- New SwiftPM target `SandboxIngress` in `apps/macos/HostDaemon/Package.swift`,
  never importing `HostDaemonCore` (the `ImageTransfer` precedent). No new
  third-party dependency: it parses request and response heads only.
- `RequestHead.parse(bytes) -> .needMore | .head(RequestHead, rest) | .refused(reason)`
  with a 32 KiB head limit and a header-count cap; `ResponseHead.parse`.
- Hygiene, all in the pure target:
  - Host lowercased, port stripped, exactly one label under the domain from
    `ingress.config` (below); duplicate Host, absolute-form URIs whose authority
    differs, folded headers, and requests with both Content-Length and
    Transfer-Encoding refused.
  - Client `Forwarded`, `X-Forwarded-*`, `X-Localbox-*` dropped;
    `X-Forwarded-For` from `Cf-Connecting-IP` only; `X-Forwarded-Proto: https`.
  - `__Host-lb_*` cookies removed in both directions; `/__localbox/*` reserved.
- One request per guest stream: the router forwards the head with
  `Connection: close` (unless it is an Upgrade), then splices bytes until either
  side closes. No body framing, and pooled `cloudflared` connections never carry
  two visitors into one guest stream.
- `IngressRouter` actor in `HostDaemonCore` listens on
  `machinePaths().ingressSocket` (`<root>/ingress.sock`, 0600). The path is
  added to `MachinePaths` in `packages/config/src/machine-paths.ts`, printed by
  `localbox app paths`, decoded by `AppPaths` and passed by `DaemonLaunch` as
  `LOCALBOX_INGRESS_SOCKET`, like every other daemon path.
- Ingress configuration: this slice adds the internal host op
  `ingress.config {domain, issuer, jwks}` (beside `sandbox.mirror`, not in the
  contract catalog); 03 adds Convex `urls:ingressForMachine` and the connector
  push that feeds it; 05 uses `issuer` and `jwks`. The daemon keeps the last
  push in `machinePaths().ingressConfig` (`<root>/ingress.json`; public keys
  only, no secret), so a restarted daemon serves before the connector is back.
  Until a push names a domain, the router doesn't listen, so a daemon on a
  stack with no URL domain runs exactly as today.
- Types: `IngressRoute {host, urlID, sandboxID, port, access: .private|.public,
  visits: .wake|.passive}` (the same names as the Convex row);
  `protocol IngressAuthority`.
- Routes: the router looks routes up in a whole snapshot it is handed
  (`IngressRouter.replaceRoutes`); tests set it here, and from 03 on
  `SandboxHost` hands it one built from `SandboxRecord.urls` at start and after
  every `sandbox.mirror`. Its only
  way into the lifecycle is `SandboxHost.openGuestStream(sandboxID:port:visit:)`,
  which in this slice dials an awake sandbox through 01's `GuestStreamDialer`
  and refuses an asleep one; 04 adds the wake and the visit.
- Splices run on detached tasks; only `openGuestStream` touches the
  `SandboxHost` actor, so a stuck connection can never block it.

## Human can see

`curl --unix-socket <root>/ingress.sock -H 'Host: web--abc123.localbox.localhost' http://x/`
returning a fixture sandbox's page, or the 404.

## Verify

- s: parser fixtures (GET, chunked POST, WebSocket upgrade, oversize head) and a
  smuggling corpus (CL/TE in both orders, two Hosts, `Host: a.localbox.host.evil.com`,
  trailing dot, punycode); bounded header fuzzing; WebSocket echo through the
  fixture backend; a hung guest stream doesn't stall other routes; no domain
  pushed → no socket.

## Delegated

Socket server internals (Network.framework or POSIX), buffer sizes, the 404 and
503 page bodies.

## Spike 46

Confirms whether `cloudflared` reuses origin connections across hosts; one
request per guest stream is the design either way, so no verdict changes this
slice.

## Must stay green

`swift test`; probes 40 and 10 (the daemon starts and serves unchanged when no
domain is configured); `tests/machine-paths.test.ts`, `tests/app-paths.test.ts`.
