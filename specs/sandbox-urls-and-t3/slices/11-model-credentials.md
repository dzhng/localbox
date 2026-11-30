# 11 Model credentials

## Contract

`localbox t3` can give a sandbox the same model access the Mac's Claude Code and
Codex have, without Localbox ever carrying a loopback port:
- An endpoint the sandbox can reach: settings copied as they are.
- A loopback endpoint (`localhost`, `*.localhost`, 127.0.0.0/8, `::1`,
  `0.0.0.0`, link-local, names resolving to loopback): replaced by the
  sandbox-reachable URL set once with `localbox t3 endpoint set <loopback> <url>`;
  without one, refused with a reason naming that command.
- Default Claude login: a `claude setup-token` token, given once with
  `localbox t3 login claude` and remembered.
- Default Codex ChatGPT login: per spike 49 (copy, an OpenAI API key, or a
  refusal naming the choices).
- Linux sandboxes only; a macOS sandbox answers `unsupported`.

This Mac: Claude Code `ANTHROPIC_BASE_URL=http://127.0.0.1:8318` with
`ANTHROPIC_AUTH_TOKEN`; Codex provider `cliproxy`,
`base_url = "http://127.0.0.1:8318/v1"`, key in `~/.codex/cliproxy-api-key`.
Both map to the user's public Tailscale URL for CLIProxyAPI.

## Seam

- `apps/cli/src/agent-credentials/`: pure `planCredentials(macSettings,
  endpointMap, tokens) -> {files: [{path, mode, content: SecretValue}], refusals}`
  reading `~/.claude/settings.json` (`env`), `~/.codex/config.toml` (the active
  `model_provider` block and its auth) and referenced key files; and an applier
  that writes the files into the guest through the local daemon (`fs.write`).
- Endpoint map and setup-token: `machinePaths().agentCredentials`
  (`<root>/agent-credentials.json`, 0600) on each Mac, written only by the CLI
  commands `localbox t3 endpoint set` and `localbox t3 login claude` run on that
  Mac. Like `localbox t3 allow` (slice 08) they are not contract operations, so
  nothing can relay them and the file never leaves that Mac.
- Host op `sandbox.credentials.apply {agents: ["claude" | "codex"]}`
  (`HOST_SANDBOX`, no secrets in it): on the sandbox's own Mac the daemon checks
  consent (`CredentialConsent.check`, slice 08) and that the sandbox is Linux,
  then runs the planner and applier through the existing daemon → CLI door: the
  op joins `AGENT_SETUP_OPERATIONS` in `packages/contract`, and
  `SandboxHost.runAgentSetup` hands it to `AgentSetupCLI.operation`
  (`localbox agents op sandbox.credentials.apply --input-json {sandbox_id,
  agents}`), whose doc comment widens from "the skill and the link" to "agent
  setup on this Mac and in its sandboxes". Files are written at 0600 for the
  T3 user in the guest. The record keeps names only
  (`SandboxRecord.heldCredentials: [String]`). A Mac without the needed
  settings refuses, naming what to set up there.
- `image.create --from` refuses a sandbox that holds credentials (the same
  check as 09's grant), with the reason.
- `localbox t3 endpoint set` warns when the URL resolves to any address outside
  the private, CGNAT (100.64.0.0/10) and loopback ranges (for example a
  Tailscale Funnel URL): such an endpoint is guarded only by its key.

## Human can see

`localbox t3 endpoint set http://127.0.0.1:8318 https://<mac>.<tailnet>.ts.net`
once; afterwards Claude Code and Codex in a T3 sandbox answer prompts.

## Verify

- u: planner tables, including fixtures shaped like this Mac's settings (values
  fake); loopback detection; refusals name the fix; the public-endpoint warning.
- l, probe 56: a canary `lbcanary-<random>` placed in fixture machine b's agent
  settings (b's daemon runs with its own scratch `HOME`) ends up in b's guest
  at 0600 and nowhere else: a grep of Convex `requests` and `responses` rows,
  relay, connector and daemon logs, operation journals, the guest's mutation
  journal, and machine a finds nothing; with consent off, the operation is
  refused.
- v, probe 56: `claude -p hi` and `codex exec hi` inside a real sandbox against
  a fixture model endpoint; image capture refused while credentials are held.

## Spike 49

Codex ChatGPT login handling.

## Delegated

The in-guest file layout for the T3 user; the agent-credentials file format.

## Must stay green

Probe 14 (agent setup through the same door); `tests/agent-setup.test.ts`,
`tests/skill-manager.test.ts` and the `AgentSetupCLI` cases in
`HostDaemonCoreTests`.
