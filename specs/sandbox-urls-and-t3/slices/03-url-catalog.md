# 03 URL catalog and publish

## Contract

`localbox url publish PORT [--sandbox S] [--public] [--keep-awake]`,
`localbox url unpublish PORT [--sandbox S]`, `localbox url list`. Convex owns
published URLs; each Mac holds only its own sandboxes' routes, which arrive with
the sandbox mirror it already receives. `sandbox.status` and `sandbox.list`
show URLs. Without a configured domain and edge, deployed `url.publish` answers
`unsupported` naming what's missing.

Publishing a port that already has a URL on that sandbox answers with that URL
(idempotent, whatever the options were; change them by unpublishing first).
A host already held by another URL of the account (a renamed sandbox's old
label, or a sandbox named `web-8000` beside port 8000 of `web`) is refused with
`name_conflict`, naming the URL that holds it.

## Seam

- Contract (`packages/contract/src/index.ts`): `url.publish {port, public?,
  keep_awake?, visits?}` (route `ACCOUNT_THEN_SANDBOX`, mutation, idempotency
  required), `url.unpublish {port}` (`ACCOUNT_THEN_SANDBOX`), `url.list`
  (`ACCOUNT`). `visits` is `"wake"` (default: a visit wakes the sandbox and
  counts as activity) or `"passive"` (serves only while awake, never wakes,
  never counts); it is documented in the contract but `localbox url publish`
  doesn't offer it, and only `localbox t3` sends `"passive"`. One field, because
  no writer ever sets "wakes" and "counts" apart. Regenerate snapshots
  (`npm run generate:snapshots`).
- `packages/names`: `accountHandle()` (random 6 × `[a-z0-9]`) and
  `urlLabel(sandboxName, port, primary)`: the sandbox name when `primary` (the
  sandbox has no other URL at publish), else `<sandbox>-<port>`; host =
  `<label>--<handle>.<domain>`. Sandbox names are at most 40 characters, so a
  label is at most 54 by construction; no runtime length refusal.
- Convex `accounts.handle` (required), set in `signin.ts`'s `accountFor` when the
  account is created and never changed; a handle collision retries the draw.
  Existing deployments are wiped when this schema deploys (no migration).
- Convex `urls {urlId, accountId, sandboxId, machineId, host, port, access:
  private|public, keepAwake, visits: wake|passive, edge: pending|live|removing,
  blockedReason?, createdAt}`, indexes `by_host` (unique), `by_sandbox`,
  `by_machine`, `by_account`; `packages/state/convex/urls.ts` owns it and
  `relayStateSchema` lists it.
- Cascades in the same mutations: one row-deletion helper in `sandboxes.ts` is
  used by `sandboxes:remove`, `sandboxes:removeIdle` and `machines.ts`'s
  `dropSandboxes` (machine remove, `revokeSelf`, `dropRevokedSandboxes`), and
  marks the sandbox's URLs `removing` (06's reconciler deletes them once their
  records are gone; before 06, they are deleted at once). A rename does not
  move a host.
- To the Mac, no new mirror: `sandboxes:forMachine` rows gain
  `urls: [{url_id, host, port, access, keep_awake, visits}]` (rows `removing` or
  blocked left out), the connector's existing `sandbox.mirror` push carries
  them, and the daemon stores them on `SandboxRecord.urls`, replaced per push.
  A Mac therefore holds routes only for sandboxes it holds. `SandboxHost`
  rebuilds the router's snapshot after each push (02).
- Ingress configuration: machine-scoped query `urls:ingressForMachine` →
  `{domain, issuer, jwks, tunnelId}` (`domain` from Convex env
  `LOCALBOX_URL_DOMAIN`, `issuer` and `jwks` from `LOCALBOX_API_ORIGIN` and
  `LOCALBOX_JWKS`, which `auth.config.ts` already reads; `tunnelId` from 06).
  The connector subscribes like its other mirrors and pushes `ingress.config`
  (02) when it changes.
- The machine's part of `url.publish` answers `{listening, sandbox_state}`
  without waking the sandbox: `listening` dials the port through 01's lane when
  the sandbox is awake and is `null` when it sleeps.
- `packages/config`: `urlDomain()`, default `localbox.localhost` in development;
  the local stack sets `LOCALBOX_URL_DOMAIN` from it.

## Human can see

`localbox url publish 8000 --sandbox web` prints
`https://web--k3x9qa.localbox.localhost` (edge `pending` until 06) and
`localbox url list` shows it.

## Verify

- u: `urlLabel`/handle tables (54-character worst case, ports, primary and
  secondary labels), convex-test for the unique index, the `name_conflict` refusal,
  idempotent republish and every deletion path's cascade, catalog/relay parity,
  snapshots.
- l, probe 51: two fixture machines; publishing for a sandbox on machine b puts
  the route only in b's record; a's socket answers 404; unpublish removes it;
  deleting the sandbox removes its URL.

## Delegated

CLI output wording; `url.list` column order.

## Must stay green

Probes 05, 07, 09, 13; contract snapshots; `tests/catalog-relay-parity.test.ts`,
`tests/connector.test.ts`, `tests/sandbox-catalog.test.ts`.

## Feedback that would change it

Wanting custom labels, or several hostnames per port.
