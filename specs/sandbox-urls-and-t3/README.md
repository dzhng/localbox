# Sandbox URLs and T3 Code environments

Any sandbox can publish a port at its own HTTPS URL on `localbox.host`, private to
its owner by default, so web apps, previews, webhooks and T3 Code servers run on
Localbox. On top of that, `localbox t3` starts a sandbox running its own T3 Code,
links it to the user's T3 Code as an environment, and lets an agent hand it work
with `delegate_task`, the way exe.dev's t3exe does with cloud VMs.

[brief.md](brief.md) is the interview record. Where this README differs, this
README wins; the changes are listed under [Decisions](#decisions).

## Next Agent Prompt

*Status 2026-11-30: planned, nothing built.* You are implementing this spec with
Opus subagents, one slice per pass, each in its own worktree, merged after its
gates pass.

1. Start with [slice 00](slices/00-spikes.md). Its four spikes can kill or reshape
   later slices, and none needs product code. Record each verdict in the slice
   files it names before starting them.
2. Then take the ladder in the order of the [slice graph](#slice-graph), running
   the parallel lanes side by side where worktrees allow.
3. Before every slice: read its file, the [owners](#one-owner-per-concept) and
   [firewalls](#firewalls). After every slice: run the review skill
   (refactor-change, code-review, write-docs), record any decision the slice file
   didn't settle in [choices.md](choices.md), tick the TODO below, and rewrite
   this section's status and next pickup point.

Warnings:
- The domain, Cloudflare account and token don't exist yet. Build and prove
  everything against the stand-ins in [Missing inputs](#missing-inputs); tier x
  probes exit 2 naming what they need.
- Manual `localbox-hostd` runs need `HOME` set to a scratch directory. Never
  `pkill` Colima, Virtualization or VM processes. Never touch
  `.release-signing/` or the keychain identity "Agent Computer Local".
- No backward compatibility and no migrations: images saved before slice 01
  lack the ingress lane and fail with a reason that says so; slice 03 makes
  `accounts.handle` required, so existing Convex deployments are wiped
  (`npx convex run admin:wipe`) when it deploys.

TODO:
- [ ] 00 spikes: tunnel, T3 link, host credentials, Codex login
- [ ] 01 guest ingress lane
- [ ] 02 ingress router
- [ ] 03 URL catalog and publish
- [ ] 04 visits, wake and activity
- [ ] 05 owner sign-in
- [ ] 06 Cloudflare edge and `cloudflared`
- [ ] 07 abuse controls and go-live gate
- [ ] 08 credentials stay on their Mac (consent gate)
- [ ] 09 host service lane (pass 1), then git mirror (pass 2)
- [ ] 10 LFS from the Mac's local store
- [ ] 11 model credentials
- [ ] 12 guest busy hooks
- [ ] 13 per-repository T3 image
- [ ] 14 `localbox t3`
- [ ] 15 real-edge acceptance (tier x, needs the missing inputs)

## Slice graph

```
00 spikes ─────── informs 01, 02, 04, 06, 07, 09, 11, 12, 13, 14

URLs   01 ingress lane ─┬─► 02 router ──┬─► 04 visits/wake
                        └─► 03 catalog ─┼─► 05 sign-in ─┐
                                        └─► 06 edge ────┴─► 07 abuse ──────────► 15 acceptance
Git    08 consent ─► 09 lane + git mirror ─► 10 LFS ─► 13 repo image ─┐           ▲
Models 08 ─────────► 11 credentials ─────────────────────────────────┼─► 14 ────┘
T3     12 busy hooks ────────────────────────────────────────────────┘
```

Dependencies: 02 and 03 need 01 (02 dials through its `GuestStreamDialer`; 03's
publish reports whether the port listens through the same lane); 04, 05 and 06
need 02 and 03; 07 needs 05 and 06; 09 and 11 need 08; 10 needs 09; 13 needs
10; 14 needs 03, 04, 11, 12 and 13, and proves itself through a quick tunnel
until 06 lands; 15 needs everything.

Parallel lanes once 00 is done: {01, then 02 and 03 side by side}, {08, 12}.

| # | Slice | Unlocks | Proof |
|---|---|---|---|
| 00 | [spikes](slices/00-spikes.md) | verdicts that fix 01, 02, 04, 06, 07, 09, 11, 12, 13, 14 | probes 46–49 |
| 01 | [guest ingress lane](slices/01-guest-ingress-lane.md) | the host opens a stream to any guest TCP port over vsock | s, v, m |
| 02 | [ingress router](slices/02-ingress-router.md) | exact Host routing with request hygiene, one request per guest stream | s |
| 03 | [URL catalog](slices/03-url-catalog.md) | `localbox url publish/unpublish/list`, labels, routes in the sandbox mirror | u, l |
| 04 | [visits and wake](slices/04-visits-and-wake.md) | visit wakes and counts; keep-awake; T3's never-wake | s, l, v |
| 05 | [owner sign-in](slices/05-owner-sign-in.md) | private-by-default URLs | u, s, l, visual |
| 06 | [edge](slices/06-edge.md) | real `https://…localbox.host` through each Mac's tunnel | u, a, visual, x |
| 07 | [abuse and go-live](slices/07-abuse-and-go-live.md) | takedown, caps, public warning page, PSL | u, s, visual, x |
| 08 | [credentials stay on their Mac](slices/08-local-credentials.md) | the per-Mac consent gate that 09 and 11 check | u, s |
| 09 | [git mirror](slices/09-git-mirror.md) | the guest → host lane (pass 1); one repository, fetch and push, no credential in the sandbox (pass 2) | u, s, v, x |
| 10 | [LFS](slices/10-lfs.md) | LFS objects served from the Mac's store by hash | s, v |
| 11 | [model credentials](slices/11-model-credentials.md) | the Mac's Claude Code and Codex access, copied into a sandbox | u, l, v |
| 12 | [busy hooks](slices/12-busy-hooks.md) | guest-defined "busy" holds sleep off | u, s, v |
| 13 | [repo image](slices/13-repo-image.md) | a per-repository T3 image; sandboxes start in seconds | v |
| 14 | [`localbox t3`](slices/14-localbox-t3.md) | a linked T3 Code environment per task | u, v, x |
| 15 | [acceptance](slices/15-acceptance.md) | the whole thing on the real domain and two Macs | x, manual |

Probes start at 46 (45 is the last today); each slice file names its number.
Slices without a number of their own extend another probe: 07's tier x
extends 55, 10 extends 57, 12 extends the existing probe 12; 08 has no probe
(tiers u and s; its canary is 11's probe 56); 15 runs 55, 58 and 60 at tier x plus a manual
pass.

## Decisions

From the interview ([brief.md](brief.md)), unchanged:
- One spec, URLs first. Ingress through Cloudflare Tunnel, one tunnel per Mac,
  `cloudflared` supervised by the app. Domain `localbox.host` (user registers it,
  DNS on Cloudflare), never `localbox.sh`. Public Suffix List entry.
- Traffic goes through the Localbox daemon on the Mac, never straight from the
  tunnel to a sandbox.
- A visit wakes a sleeping sandbox and counts as activity; a per-URL option keeps
  it awake while published.
- Private to the signed-in owner by default; `--public` opens a URL to everyone.
- URLs and T3 sandboxes on any of the account's Macs (user: "3 should be b").
- `localbox t3 …` commands plus the skill, not an MCP server. One sandbox per
  task from a per-repository image; sleeps after 15 min with no busy thread,
  deleted after a day idle, `--keep` turns cleanup off.
- Model access: copy the Mac's agent settings; a loopback endpoint needs a
  sandbox-reachable URL given once (this Mac: its public Tailscale URL for
  CLIProxyAPI); Localbox never carries loopback ports. Default Claude login → a
  `claude setup-token` token. Default Codex ChatGPT login → spike 00 decides.
- Git: no GitHub credential ever inside a sandbox; one repository per sandbox;
  no pushes to the default branch; follows the Mac's own git (HTTPS or SSH);
  LFS served from the Mac's local store by SHA-256.
- No backward compatibility, no migrations.

Changed after the drafts (user accepted "all recommended except 3"):
- **DNS:** one proxied CNAME per published URL to its Mac's tunnel, because a
  wildcard can point at one tunnel only. Free plan to start (200 records per zone
  for zones created after 2024-09-01), Pro (3,500) when it fills.
- **URL shape:** `<label>--<handle>.localbox.host`. `handle` is a random
  6-character `[a-z0-9]` code fixed when the account is created; `label` is the
  sandbox name for its first URL, `<sandbox>-<port>` for others; fixed at publish
  and never moved by a rename. Longest host label 54 characters; no collisions
  across accounts; the account name isn't shown.
- **T3 sandboxes on any Mac (3b), with that Mac's own credentials:** model
  access and git access always come from the Mac running the sandbox (user: "you
  can just take them from the other mac"). Operations carry names, never
  secrets, so nothing secret crosses the relay. Each Mac opts in locally with
  `localbox t3 allow`, so a compromised server can't make a Mac copy its logins
  into a sandbox ([slice 08](slices/08-local-credentials.md)). Endpoint
  mappings and setup-tokens are set on each Mac.
- **Git: a mirror on the Mac, not an inline proxy.** The sandbox speaks git over
  vsock to a bare mirror on its Mac; the Mac checks each push and forwards
  accepted refs to GitHub with its own `git`. One path for HTTPS and SSH remotes;
  nothing in the sandbox talks HTTP to the Mac. Pushes that change
  `.github/workflows/` are refused unless the grant allows them (a pushed
  workflow could read the repository's secrets).
- **Warning page on public URLs:** a one-time "this is a sandbox on someone's
  Mac" page on browser navigations to `--public` URLs, until the PSL entry lands.
  Webhooks, APIs, WebSockets and the T3 link pass straight through.

Adopted from the drafts without a question (all three Opus drafts agreed):
- **T3 URLs never wake the sandbox and never count as activity.** A linked T3
  Code reconnects constantly; with wake-on-visit the sandbox would never sleep or
  be deleted. `localbox t3` wakes it before handing it work. Every other URL
  keeps the user's default.
- **Ingress over a vsock lane, never the sandbox's NAT address:** reaches apps
  bound to `127.0.0.1` (most dev servers) and macOS guests; NAT addresses can be
  spoofed between sandboxes.
- **Each Mac writes its own tunnel routing** (`config_src: local`): the server
  never decides where a Mac's tunnel sends traffic, so it can't point it at the
  Mac's own services.
- **T3 Code runs as a non-root user in the sandbox:** Claude Code refuses
  full-access mode as root.
- **The T3 lifecycle is the existing idle policy, not a new reaper:**
  `sleep_after_ms` 15 min, `delete_after_ms` 1 day, plus a guest busy hook
  ([slice 12](slices/12-busy-hooks.md)) that reports busy T3 threads.

## Reviewer notes for the user

From the spec review (2026-11-30). None of these reverses a decision above; each
is a consequence worth a look, with the plan's current answer. The user accepted
the plan's answers to 1–3 as written (2026-11-30: "all 3 is fine"): the blanket
per-Mac opt-in, wiping Convex (production included) for slice 03, and Cloudflare
Pro before public URLs are announced.

1. **Consent protects only Macs that never opt in.** Once a Mac runs
   `localbox t3 allow`, a compromised server can still send
   `sandbox.credentials.apply` (or `git.grant`) for any sandbox on it and read
   the copied logins with `shell.exec`; T3 sandboxes on other Macs need exactly
   that remote path. This Mac will opt in, so on it the opt-in is a speed bump,
   not a wall. Narrower options, if that matters: consent that expires (for
   example a day), or consent per sandbox confirmed in the menu bar app. The
   plan keeps the blanket opt-in as decided.
2. **`accounts.handle` is required from slice 03 on.** With no migrations,
   deploying that schema means wiping each Convex deployment, production
   included, and signing every Mac in again. If production already holds
   accounts you want to keep, say so before slice 03 (the alternative is a
   handle drawn on first publish, which changes "fixed when the account is
   created").
3. **DNS records are shared by every account.** One proxied CNAME per URL, and
   every `localbox t3 create` publishes one, so the free plan's 200 records
   fill after a few active users' day of T3 tasks (deleted after a day idle).
   Plan on Pro before announcing public URLs, not after it fills.
4. **A broken busy hook can't hold a sandbox forever** (slice 12): it counts as
   busy for 15 minutes of continuous failure, then as idle. This was a gap the
   reviewer settled, so a T3 sandbox whose `t3 serve` died is still slept and
   deleted; reversible if you'd rather never sleep on an unknown.
5. **Simplifications the reviewer made** (no decision changed): URLs reach each
   Mac inside the existing sandbox mirror instead of a second `url.mirror`;
   `localbox t3 allow`, `endpoint set` and `login claude` are CLI commands that
   write files, not contract operations, so there is no "local-only" route; a
   URL's wake and activity are one field (`visits: wake | passive`), since no
   writer sets them apart.

## One owner per concept

| Concept | Owner | Readers |
|---|---|---|
| Published URL (label, port, access, visits, keep-awake) | Convex `urls` table (`packages/state/convex/urls.ts`) | `sandboxes:forMachine` rows → the existing `sandbox.mirror` push → `SandboxRecord.urls` |
| A sandbox's routes, grant and held credentials on its Mac | `SandboxRecord` (`urls`, `gitGrant`, `heldCredentials`), the one per-sandbox record | `IdlePolicy`, `IngressRouter` (route snapshot), `HostServices`, `image.create` |
| URL label and account handle | `packages/names` (`urlLabel`, `accountHandle`) | `urls.ts` (unique `by_host`), `signin.ts` (account creation) |
| Sandbox row deletion (every path) | one helper in `sandboxes.ts` used by `remove`, `removeIdle` and `machines.ts`'s `dropSandboxes` | it marks the sandbox's URLs `removing` |
| Ingress configuration (domain, issuer, JWKS, tunnel id) | Convex `urls:ingressForMachine` | the connector: host op `ingress.config` to the daemon, tunnel files |
| Cloudflare (tunnels, DNS records) | `EdgeProvider` in Convex `edge.ts`, run by its reconciler | nobody else calls Cloudflare |
| Tunnel credentials and `config.yml` on the Mac | the connector writes them (0600) | the app's `cloudflared` child |
| `cloudflared` process | `ChildProcess` in `apps/macos/App`, ordered by `Lifetime`, launched through `localbox app tunnel run` | `AppFacts` |
| Machine paths (ingress socket, ingress key, tunnel, git mirrors, consent, agent credentials) | `machinePaths()` in `packages/config` | `AppPaths`/`DaemonLaunch` hand them to the daemon; the CLI and connector call it |
| HTTP parsing and request hygiene | `SandboxIngress` Swift target (pure, no `HostDaemonCore` import) | `IngressRouter` |
| Routing, wake and visits | `IngressRouter` in `HostDaemonCore`; the lifecycle only through `SandboxHost.openGuestStream` | — |
| Sleep and delete decisions | `IdlePolicy` (unchanged owner; reads `record.urls` for keep-awake) | `idleTick` |
| Busy sources in the guest | `packages/guest-gateway` `guest.activity` | `SandboxRuntime.busy()` |
| Visit authorization | minted only by relay `url-auth.ts` (`tokens.signUrlGrant`); verified only by the daemon's `VisitAuthorizer` | — |
| Host → guest streams | `GuestPort.ingress` (1026), dialled through `GuestStreamDialer` | `IngressRouter`, `url.publish`'s listening check |
| Guest → host services | `HostServices`: per-VM `VZVirtioSocketListener` registry (`GuestPort.git` = 1027) | `GitMirror` |
| Git grant and policy | `SandboxRecord.gitGrant`, written only by `git.grant`/`git.revoke`; pure `GitPolicy` | `GitMirror` |
| Per-Mac consent | `machinePaths().credentialConsent`, written only by the CLI command `localbox t3 allow` on that Mac (no contract operation), read only by the daemon | `git.grant`, `sandbox.credentials.apply` |
| Daemon → CLI door | `AgentSetupCLI` (`localbox agents op`), the existing door; `sandbox.credentials.apply` joins `AGENT_SETUP_OPERATIONS` | — |
| Agent credential plan | `apps/cli/src/agent-credentials/` (pure planner + applier), run only through that door | `localbox t3` |
| Local T3 Code | `apps/cli/src/t3/local-t3.ts`, the only code that runs the local `t3` | `localbox t3` |
| Per-repository image | `apps/cli/src/t3/repo-image.ts` | `localbox t3 create` |

Not built, on purpose: no `url.mirror` op, `UrlTable` or `urls.json` (URLs ride
the sandbox mirror into the record); no `routing: "local"` route or `relayed`
envelope flag (commands that only write files on their Mac are CLI commands,
not contract operations, so nothing can relay them); no Swift `SecretValue`
(the daemon never parses a secret); no `git-grant.json` beside `sandbox.json`.

## Firewalls

- No ingress or git traffic by NAT address; only vsock lanes into exactly that VM.
- No user traffic through the connector or the guest agent process.
- No secret in a relay payload, Convex row, log, argv or exec environment, ever:
  credentials are read and applied on the sandbox's own Mac
  ([slice 08](slices/08-local-credentials.md)); no credential baked into an image.
- No GitHub credential inside a guest, ever.
- The server never writes a Mac's tunnel routing, never reads the daemon's
  cookie key, and never chooses `cloudflared`'s binary or arguments.
- `IdlePolicy` stays the only sleep and delete decision.
- An anonymous visit never makes room by sleeping the owner's other sandboxes.
- Everything T3-specific lives in the CLI (`localbox t3`) and the guest; the
  daemon and contract gain only generic pieces (URLs, busy hooks, git grants,
  credential consent, `sandbox.credentials.apply`). No daemon file, field or
  operation is named after T3.
- Every new path on the Mac comes from `machinePaths()`; nothing derives one.
- Git grants and agent credentials are Linux-only in this spec; on a macOS
  sandbox they answer `unsupported`. URLs work on both.
- Deployed stacks fail closed: without the domain and edge configuration,
  `url.publish` answers `unsupported` and names what's missing.

## Missing inputs

| Input | Stand-in until then | Handoff |
|---|---|---|
| `localbox.host` (register ≥ 2 years), a dedicated Cloudflare account, zone on its free plan | `LOCALBOX_URL_DOMAIN=localbox.localhost`, `FakeEdge` (`LOCALBOX_EDGE=fake`), quick tunnels with `--http-host-header` (`trycloudflare.com`) in probes | the user registers it and adds the zone |
| API token: Account › Cloudflare Tunnel:Edit, Zone › DNS:Edit (`localbox.host`) | none; deployed publish answers `unsupported` | Convex env `CLOUDFLARE_{API_TOKEN,ACCOUNT_ID,ZONE_ID}`, `LOCALBOX_URL_DOMAIN` |
| Public Suffix List entry | warning page on public URLs; `__Host-` cookies | PR text and the `_psl` TXT record (slice 07) |
| Sandbox-reachable URL for this Mac's CLIProxyAPI | probes use a fixture endpoint | `localbox t3 endpoint set …` with the user's Tailscale URL |
| `claude setup-token` token | refusal naming the command | the user runs it once |
| A scratch private GitHub repository with LFS | local `git daemon`/bare repository upstream | `LOCALBOX_PROOF_GITHUB_REPO` |
| Abuse mailbox | `abuse@localbox.sh` | mail routing |

## Reference

- exe.dev t3exe, MIT, `~/src/upstream/t3exe` @ `370bec2`: [deploy page](https://exe.dev/deploy/t3exe),
  [source](https://github.com/boldsoftware/t3exe). Slice 14 ports `src/local.ts`,
  `vm/setup.sh` and the busy check (`THREADS_SCRIPT`, `anyBusy`) with the
  port-features skill; attribution in `THIRD_PARTY_NOTICES.md`.
- Cloudflare: [Tunnel setup](https://developers.cloudflare.com/tunnel/get-started/),
  [Tunnels API](https://developers.cloudflare.com/api/typescript/resources/zero_trust/subresources/tunnels/),
  [ingress rules](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/configuration-file/),
  [DNS record limits](https://developers.cloudflare.com/dns/faq/).
- Drafts: three independent Opus drafts (fewest slices, seam quality, security)
  were merged into this plan, then reviewed with refactor-change. A fourth,
  risk-first draft on Codex GPT 6.2 Sol couldn't read the repository (its tool
  host was missing) and added one check: concurrent visits wake a sandbox once
  (slice 04).
