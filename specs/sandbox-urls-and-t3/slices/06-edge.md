# 06 Cloudflare edge and `cloudflared`

## Contract

A published URL answers at `https://<host>` with Cloudflare's certificate,
through the tunnel of the Mac holding the sandbox, on any of the account's Macs.
Each Mac decides its own tunnel routing: one rule to its ingress socket.

## Seam

- Convex `edge.ts`: `interface EdgeProvider { ensureTunnel(machineId);
  tunnelCredentials(tunnelId); putHost(host, tunnelId); removeHost(host) }` with
  `CloudflareEdge` (API v4: tunnels created with `config_src: "local"`, one
  proxied CNAME per host to `<tunnelId>.cfargotunnel.com`) and `FakeEdge`
  (records calls; development only). `FakeEdge` runs only when Convex env
  `LOCALBOX_EDGE=fake`, which only the local stack (`scripts/proof/stack.ts`)
  sets; any other stack without the Cloudflare variables answers `unsupported`.
- A reconciler (cron each minute in `crons.ts` plus runs scheduled by URL
  changes) creates a machine's tunnel at its first URL (`machines.tunnelId`),
  moves `urls.edge` pending → live and removing → row deleted, and deletes any
  record not backed by a live row (except the apex and reserved names).
- The Cloudflare token lives only in the Convex environment; never returned,
  logged or sent to a Mac or Vercel.
- Machine-scoped action `edge:tunnelCredentials` returns the calling machine's
  tunnel credentials (fetched from Cloudflare each time, stored in no row);
  machine A can never fetch B's. Machine removal deletes the tunnel and its
  records.
- Mac: when `urls:ingressForMachine` (03) names a `tunnelId` that
  `machinePaths().tunnel` (`<root>/tunnel/`) doesn't hold, the connector calls
  `edge:tunnelCredentials` and writes `credentials.json` and `config.yml`
  (0600). `config.yml` has exactly `*.<domain>` →
  `unix:<machinePaths().ingressSocket>`, then `http_status:404`; written locally,
  never by the server.
- App: a fourth `ChildProcess` (`"cloudflared"`, beside the daemon, the
  connector and `image-ensure`) in `apps/macos/App/Sources/Localbox/main.swift`,
  launched as `localbox app tunnel run` (`BundledCLI.tunnel(log:)`, like
  `connector(log:)`). That command waits for `config.yml` the way
  `connector run` waits for a sign-in, then runs the bundled `cloudflared` with
  `--config`, `--no-autoupdate` and diagnostics off (per spike 46) as its
  child, and stops it when its stdin closes. Policy `.connector`, restart
  `.always`. `Lifetime` starts it after the daemon and stops it with the
  connector, before the daemon. No secret on argv.
- Bundle: pinned and checksummed in `apps/macos/App/cloudflared/upstream.json`
  (like `sparkle/upstream.json`), bundled by `scripts/build-app.mjs`, signed by
  `scripts/sign.mjs`, checksum in the release manifest, Apache-2.0 entry in
  `THIRD_PARTY_NOTICES.md`.
- `localbox app status` (`apps/cli/src/app-facts.ts`) reports the tunnel child;
  `AppFacts` and the popover gain a "Sandbox URLs: online/offline" row.
- Rewrite SECURITY.md's "nothing outside the Mac can connect in" (The host
  remains outside the VM boundary).

## Human can see

Once the inputs exist: a real `https://…localbox.host` URL from a sandbox on
another Mac. Before that, `FakeEdge`'s records and `edge: live` in
`localbox url list`.

## Verify

- u: reconciler tables with `FakeEdge`; `CloudflareEdge` against recorded API
  fixtures; the token never in a returned value or log; cross-machine
  credential refusal.
- a, probe 54: the app supervising a stand-in `cloudflared` that records argv
  and env (waits for config, start order, stop order, restart backoff, no token
  on argv). `npm run test:app`.
- Visual: `npm run app:shots`; screenshot-critique, then compare-screenshots
  against `specs/done/menu-bar-app/assets` (slice variable: the new row only).
  Non-blocking checkpoint with preview-shots, about 5 minutes; record the call
  in choices.md.
- x, probe 55 (exits 2 without the token): publish, reach, unpublish, machine
  remove, against the real zone.

## Spike 46

`unix:` origin, local config with a wildcard rule, diagnostics off.

## Delegated

Retry backoff for Cloudflare calls; how the stand-in `cloudflared` is built for
probe 54.

## Must stay green

Probes 40, 41, 42, 44; `tests/app-facts.test.ts`, `tests/connector.test.ts`.
