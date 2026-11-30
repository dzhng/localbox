# Brief: sandbox URLs and T3 Code environments

> **Superseded in part.** This is the interview record as it stood before the
> drafts. [README.md](README.md) wins where they differ: URL shape
> (`<label>--<handle>`), per-URL DNS records instead of a wildcard, tunnel
> routing written by each Mac (`config_src: local`, not remotely managed), git
> as a mirror on the Mac (not an inline HTTP proxy, `insteadOf` to a proxy port,
> or `ssh` stand-in), T3 URLs never wake or count, credentials always taken from
> the sandbox's own Mac with a per-Mac opt-in, and the public warning page. See
> README › Decisions. The "Known spikes" below are superseded by
> [slice 00](slices/00-spikes.md).

The interview record every drafter starts from. Decisions here are the user's;
a draft may argue against one, but must say so and why.

## Goal

1. **Sandbox URLs.** Any sandbox can publish a port at its own HTTPS URL on a
   Localbox-owned domain, so web apps, previews, webhooks and T3 Code servers
   can be hosted on Localbox.
2. **T3 Code environments.** A T3 Code agent can start a Localbox sandbox that
   runs its own T3 Code, linked to the user's T3 Code as an environment, and
   hand it work with T3 Code's `delegate_task`, the way exe.dev's t3exe does
   with exe.dev VMs.

One spec; sandbox URLs are its first slices (user's call: "B", one spec).

## Reference implementation

exe.dev's t3exe, MIT, cloned at `~/src/upstream/t3exe` @ `370bec2` (0.1.4,
2026-11-21). Read `src/manager.ts`, `src/local.ts`, `vm/setup.sh`, `src/mcp.ts`,
`src/agents.ts`, `src/login.ts`. How it works:

- `t3exe login`: an exe.dev API key limited to VMs tagged `t3exe`; registers an
  MCP server with Claude Code and Codex; turns on T3 Code's Linked environments
  by writing `linkedEnvironmentsEnabled: true` into `~/.t3/userdata/settings.json`.
- `exe_vm_create`: new VM; port 8000 shared publicly over exe.dev's HTTPS proxy
  (`<vm>.exe.xyz`); `vm/setup.sh` over SSH installs the *same* T3 Code version as
  the local one (`t3.codes/install.sh`), Node, Claude Code, Codex; points the
  agents at exe.dev's LLM proxy unless keys are forwarded (`T3EXE_FORWARD_ENV`
  → systemd EnvironmentFile); writes `linkedEnvironmentsEnabled` there too;
  runs `t3 serve --host 0.0.0.0 --port 8000 --base-dir ~/.t3 --no-browser` as a
  systemd service; clones the repo (private GitHub through exe.dev's GitHub
  integration via `url.<proxy>.insteadOf`, origin keeps its github.com URL so
  T3 Code matches the project); `t3 project add`; `t3 auth pairing create
  --json --ttl 5m --scope …` → pairing code.
- Locally: `t3 environment link <url> --pairing-code <code> --access <mode>` →
  environment id (`t3 environment list --json`). The agent then calls
  `delegate_task` with `target.environmentId` and `target.projectId`.
- Cleanup: a reaper every 60 s reads each VM's threads from
  `GET /api/orchestration/shell` (bearer token from `t3 auth session issue
  --scope orchestration:read`, header `x-t3-orchestration-protocol: 2`); busy =
  any thread status in preparing/queued/starting/running/waiting or a pending
  runtime request. Idle 15 min → delete (or pause); TTL 8 h unless kept.

The local `t3` here is v0.1.11 at `/opt/homebrew/bin/t3` and has `serve`
(`--host`, `--port`, `--base-dir`, `--no-browser`, `--lan`,
`--tailscale-serve`), `environment link|list|unlink`, `auth pairing create
--scope --ttl --label --base-url --json`, `project add`, `thread`.

## Localbox today (verify in code; don't trust this summary blindly)

- Swift host daemon `localbox-hostd` (`apps/macos/HostDaemon`) on Apple
  Virtualization; sandboxes use `VZNATNetworkDeviceAttachment`, so the Mac can
  reach a sandbox's NAT address; nothing publishes sandbox ports today.
- The guest agent (`apps/guest-agent`, TS; darwin parts in `darwin/`) talks to
  the host over vsock and gives the host a root shell. Operations: `shell.exec`
  (with `background`), jobs, `fs.*`, browser, desktop (see
  `snapshots/catalog.json`).
- Relay: Vercel functions (`api/relay.ts`, `api/mcp.ts`, 60 s max) over Convex
  (`packages/state/convex`); Macs reach it by long-poll through the connector
  (`localbox connector run --supervised`). It cannot carry web traffic or
  WebSockets. `localbox.sh` DNS is on Vercel.
- The menu bar app (`apps/macos/App`) supervises `localbox-hostd --supervised`
  and the connector as child processes; signed self-update via Sparkle; release
  tooling in `scripts/release/`.
- Idle policy: a sandbox sleeps after `sleep_after_ms` (default 5 min) with no
  request and no running Localbox job; sleep hibernates where the Mac supports
  it; `delete_after_ms` deletes after idle time. The daemon keeps the Mac awake
  while sandboxes run.
- Images: per account; `image create --from SANDBOX` saves a sandbox's disk;
  per-image minimum disk size; `sandbox create --disk` grows. The built-in Linux
  image is Ubuntu arm64 with systemd, Node, git, gh, Chrome; Localbox's shell
  runs as root.
- CLI ops are contract-first (`packages/contract`, snapshots in `snapshots/`),
  routed through the relay to the machine. Proof harness: `npm run proof -- NN
  --tier u,s,l,a,v,m,x` (DEVELOPMENT.md); tier v = real Linux VMs.
- Skill for agents: `skills/localbox/` (installed globally by the daemon).

## Decisions (the user's)

**Sandbox URLs**
- Ingress: Cloudflare Tunnel. One tunnel per Mac created through Cloudflare's
  API by Localbox's server; the app runs `cloudflared` as a third supervised
  process; a wildcard DNS record and Cloudflare's certificates; WebSockets work.
- Domain: `localbox.host` (to be registered by the user, DNS on Cloudflare's
  free plan, plus an API token limited to that zone's tunnels and DNS). Not
  `localbox.sh` (reputation and cookie isolation; `localbox.sh` hosts the site,
  install script and update feed). Goes on the Public Suffix List (weeks). Until
  the domain and token exist, everything builds and is proven against a stand-in
  (missing input → placeholder + handoff list).
- URL shape: `<sandbox>-<account>.localbox.host` (drafts may refine).
- Traffic path: tunnel → the Localbox daemon on the Mac → the sandbox (not the
  tunnel straight to the sandbox), so the daemon can wake, count, authorize and
  turn off URLs.
- Sleeping sandbox: a visit wakes it and counts as activity (default). A
  per-URL option keeps the sandbox awake while published (user: "A default,
  with configurable B").
- Access: by default only the signed-in Localbox user (redirect to sign in,
  then a cookie scoped to that one sandbox, Vercel deployment-protection style).
  `--public` opens a URL to everyone.
- Sandboxes on any of the account's Macs, not only this one.

**T3 Code environments**
- Packaging: `localbox t3 …` commands (CLI + the Localbox skill), not an MCP
  server.
- Link: the sandbox's T3 Code is published `--public` (a T3 Code link cannot
  sign in), protected by T3 Code's one-time pairing code, as exe.dev does.
- Lifecycle: one sandbox per task, created from a per-repository image so it
  starts in seconds; sleeps after 15 min with no busy T3 Code thread; deleted
  after a day without activity; `--keep` turns cleanup off. Activity for a T3
  sandbox = a busy thread (t3exe's check), never link traffic, because a linked
  T3 Code keeps a connection open.
- Model access: copy the Mac's agent settings into the sandbox. Endpoints the
  sandbox can reach are copied as-is. A loopback endpoint (this Mac: Claude Code
  `ANTHROPIC_BASE_URL=http://127.0.0.1:8318` + `ANTHROPIC_AUTH_TOKEN`; Codex
  provider `cliproxy`, `base_url = "http://127.0.0.1:8318/v1"`, key in
  `~/.codex/cliproxy-api-key`, CLIProxyAPI) needs a sandbox-reachable URL given
  once and remembered (e.g. the Mac's public Tailscale URL); without one,
  `localbox t3` refuses and says why. Localbox never carries loopback ports
  ("you shouldn't have to deal with loopback ports"). Default Claude login →
  a `claude setup-token` token copied in. Default Codex ChatGPT login → a spike
  decides (copying `~/.codex/auth.json` may sign the Mac out if refresh tokens
  rotate): copy, OpenAI API key, or proxy Codex only.
- Git access: a git proxy on the Mac (user chose "A"). The sandbox never holds
  a GitHub credential. Inside: `url.<proxy>.insteadOf` for the one repository
  (origin keeps its github.com URL), the proxy port carried to the Mac over
  vsock. On the Mac the daemon forwards to GitHub adding the Mac's credentials,
  for that repository only, refusing pushes to the default branch. Follows the
  Mac's own git: HTTPS remotes use `gh auth token`; SSH remotes go through an
  `ssh` stand-in in the sandbox (`GIT_SSH_COMMAND`) that forwards
  `git-upload-pack`/`git-receive-pack '<repo>'` over vsock, and the Mac runs its
  real `ssh` with its keys (never agent forwarding). Spike: the daemon can use
  the key without a prompt (ssh-agent/keychain). `gh`/API calls are not proxied:
  PRs are opened from the Mac's side after the branch is pushed. Git LFS goes
  through the same proxy, which serves objects from the Mac's local LFS store
  (verified by SHA-256) before asking GitHub. A sandbox on another Mac uses
  that Mac's credentials.
- Per-repository image: the repository cloned once (with LFS) into an image so
  later sandboxes start with it and fetch only what changed.

**Process**
- No backward compatibility, no migrations (unlaunched product).
- Implementation will use Opus subagents.

## Missing inputs (placeholders, not blockers)

- `localbox.host` registration, Cloudflare account, scoped API token.
- Public Suffix List entry.
- A sandbox-reachable URL for this Mac's CLIProxyAPI (the user's Tailscale URL).

## Known spikes

- Codex ChatGPT login: do refresh tokens rotate (copy vs API key vs proxy)?
- The daemon using the Mac's SSH key with no prompt.
- T3 Code link and `delegate_task` through Cloudflare Tunnel (WebSockets,
  pairing) to a sandbox's `t3 serve`.
- T3 Code idle detection through its orchestration API (t3exe's check) from the
  Mac, without SSH.
- Cloudflare Tunnel per Mac created and routed by Localbox's server (remotely
  managed ingress), `cloudflared` supervised by the app.
