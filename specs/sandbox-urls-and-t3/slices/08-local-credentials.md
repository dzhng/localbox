# 08 Credentials stay on their Mac (consent gate)

## Contract

A sandbox's model access and git access always come from the Mac that runs it
(user: "you can just take them from the other mac"). Operations that give a
sandbox credentials (`git.grant` in 09, `sandbox.credentials.apply` in 11)
carry only names and choices, never a secret: the target Mac reads its own
settings and credentials and applies them locally. So T3 sandboxes work on any
of the account's Macs and nothing secret ever crosses the relay or lands in
Convex.

Each Mac opts in locally: `localbox t3 allow` turns on "sandboxes may use this
Mac's agent logins and git access"; `localbox t3 allow --off` turns it off.
Without it, those operations are refused on that Mac with a reason naming the
command. This stops a compromised Localbox server from telling a Mac to copy its
credentials into a sandbox the server can then read through `shell.exec`.

This slice builds the gate; 09 and 11 are its consumers and prove it end to end
(11's probe 56 is the canary).

## Seam

- `localbox t3 allow [--off]` is a CLI command, not a contract operation: it
  writes `machinePaths().credentialConsent` (`<root>/credential-consent.json`,
  0600) directly, needs no sign-in and no daemon. Because no operation exists
  for it, neither the relay, MCP nor the agent API can name it; no route kind
  or envelope flag is added for "local-only". The same holds for 11's
  `localbox t3 endpoint set` and `localbox t3 login claude`.
- The daemon is the file's only reader: `DaemonLaunch` passes its path
  (`LOCALBOX_CREDENTIAL_CONSENT`), and one function in `HostDaemonCore`,
  `CredentialConsent.check() -> nil | refusal`, answers `forbidden` with "run
  `localbox t3 allow` on <this Mac's name>". It is read per operation, never
  cached, so `--off` takes effect at once.
- A `SecretValue` type in `apps/cli/src/agent-credentials/secret-value.ts` (the
  CLI is its only user) that redacts itself in `JSON.stringify`, `util.inspect`
  and string conversion; 11's planner returns file contents as `SecretValue`.
  The daemon never parses a secret, so Swift gets no counterpart.

## Human can see

`localbox t3 allow` and `localbox t3 allow --off` on a Mac, each printing the
state; `localbox t3 allow --status` printing it without changing it.

## Verify

- u: `localbox t3 allow` writes the consent file at 0600 with no sign-in and no
  daemon; `SecretValue` never appears in `JSON.stringify`, `console.log`,
  template strings or error messages.
- s: `CredentialConsent.check` allows, refuses (missing file, `--off`) with the
  command named, and sees `--off` at once.

## Delegated

Consent file format; refusal wording.

## Must stay green

`tests/machine-paths.test.ts`, `tests/app-paths.test.ts`, `swift test`.
