# 00 Spikes

Four cheap experiments, each a probe with a pass/fail verdict, run before any
product code. Each verdict is written into the slice files it names.

## 46 Tunnel (no Cloudflare account needed)

A `cloudflared` quick tunnel (`cloudflared tunnel --url …`, `trycloudflare.com`)
in front of a stub origin on a unix socket.
- Does `cloudflared` accept a `unix:` origin, and does it reuse one origin
  connection for requests to different hosts? (Informs slice 02; one request
  per guest stream is the plan either way.)
- With `--http-host-header <host>`, does the origin see that Host? (Probe 60
  reaches the router through a quick tunnel this way until slice 06 lands,
  because the router matches Host exactly.)
- Does every request carry `Cf-Connecting-IP` (slice 02 builds
  `X-Forwarded-For` from it alone)?
- WebSocket upgrade and long-lived connection through it.
- Can its management/diagnostics endpoint be turned off, and which flags
  (`--no-autoupdate`, metrics address) does a supervised run need?
- With a token (exits 2 until slice 06's inputs exist): a tunnel created with
  `config_src: "local"` honours a locally written `config.yml` with a
  `*.<domain>` rule plus the `http_status:404` catch-all, and several proxied
  CNAMEs route through it.

Verdict feeds: [02](02-ingress-router.md), [06](06-edge.md), [14](14-localbox-t3.md).

## 47 T3 link (tier v, real Linux sandbox)

`t3 serve --host 127.0.0.1 --port 8000` in a sandbox as a non-root user, behind
the quick tunnel (reaching the guest however is quickest for a spike, e.g.
`shell.exec`-started `socat`), linked from this Mac's T3 Code with
`t3 environment link <url> --pairing-code <code>`.
- `delegate_task` to that environment runs a thread there and returns.
- Does `t3 serve` treat loopback peers specially (skips pairing or trusts
  them)? If it does, every tunnel visitor arriving from `127.0.0.1` would be
  trusted: slice 01's guest side then dials the guest's own address and slice
  13's unit binds that address instead of `127.0.0.1`.
- How the linked T3 Code reconnects when the origin disappears (sandbox asleep):
  interval, back-off, and what a reconnect looks like on the wire. Confirms the
  never-wake rule for T3 URLs (slice 04).
- Are the link's requests browser navigations (`Sec-Fetch-Mode: navigate`,
  `Accept: text/html`)? They must not be, so slice 07's warning page passes them
  by its general rule.
- t3exe's busy check works from inside the guest: `GET /api/orchestration/shell`
  with an `orchestration:read` session token and `x-t3-orchestration-protocol: 2`.
- Pairing code lifetime and any rate limiting.

Verdict feeds: [01](01-guest-ingress-lane.md), [04](04-visits-and-wake.md),
[07](07-abuse-and-go-live.md), [12](12-busy-hooks.md),
[13](13-repo-image.md), [14](14-localbox-t3.md).

## 48 Host credentials (this Mac, no secret values read or printed)

From a process launched like the app's children (`--supervised`, launchd env):
- `ssh -o BatchMode=yes -T git@github.com` succeeds with no prompt
  (`SSH_AUTH_SOCK` from launchd, keychain-stored keys; note what 1Password or
  Touch ID agents do).
- `git ls-remote` over HTTPS succeeds through the Mac's credential helper
  (`gh auth git-credential` or osxkeychain).
- `gh auth status` scopes: does the token include `workflow`?

Verdict feeds: [09](09-git-mirror.md).

## 49 Codex ChatGPT login (docs and source, plus a scratch login)

Does a refresh in one copy of `~/.codex/auth.json` invalidate another copy
(refresh-token rotation)? Use a scratch `CODEX_HOME` and a throwaway login, never
the user's real file. Outcomes: copy works → copy; rotation → OpenAI API key for
sandboxes, or a refusal naming the choices.

Verdict feeds: [11](11-model-credentials.md).

## Done when

Each probe prints its verdict line, and each named slice file has a "Spike
verdict" paragraph. A failed 47 (link or `delegate_task` through a tunnel) stops
the T3 half: reslice before building 12–14.

The guest → host vsock listener (slice 09) has no spike here: slice 09's first
pass proves it on its own before the mirror is built.
