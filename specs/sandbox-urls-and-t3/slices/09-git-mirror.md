# 09 Host service lane and git mirror

## Contract

`localbox git grant <repo> --sandbox S [--push] [--allow-workflows]` lets that
sandbox fetch (and with `--push`, push) one repository, with no GitHub
credential inside it. Inside the sandbox, `origin` keeps its github.com URL.
Pushes to the default branch, deletes of it, tags, and (without
`--allow-workflows`) changes under `.github/workflows/` are refused with a
reason. The Mac's own git does the talking to GitHub, so HTTPS and SSH remotes
both work. `localbox git revoke --sandbox S` ends it, including open
connections. Linux sandboxes only; a macOS sandbox answers `unsupported`.

`<repo>` is a github.com remote URL in either form
(`https://github.com/<owner>/<repo>(.git)` or `git@github.com:<owner>/<repo>.git`);
the Mac fetches and pushes with exactly that URL, so its own git config and
credential helper or SSH key decide how it authenticates. `localbox t3` passes
the checkout's `origin` URL.

This slice lands in two passes, each merged after its own gate, because the lane
is the first guest → host interface and an unproven assumption (a listener that
survives hibernate and restore) that the mirror must not be built on blind.

## Pass 1: the guest → host lane

- `GuestPort.git = 1027` beside `ingress`. `HostServices` (`HostDaemonCore`)
  registers a `VZVirtioSocketListener` on the VM's socket device for 1027,
  re-registered at every boot and restore (a restore makes a new
  `VZVirtualMachine`). The sandbox is identified by which VM accepted the
  connection; no token. It listens only while the sandbox's record holds a
  grant, and drops the listener and every open connection at revoke.
- The process fixture backend bridges 1027 over a localhost socket.
- **Grant record.** `SandboxRecord.gitGrant {repo, push, allowWorkflows,
  defaultBranch}` (10 adds `lfsStores`), written only by host ops `git.grant` /
  `git.revoke` (`HOST_SANDBOX`, in the contract with `localbox git grant` and
  `localbox git revoke`), which carry only the repository and options.
  `git.grant` checks the Mac's consent (`CredentialConsent.check`, slice 08)
  first. `image.create --from` refuses a sandbox whose record holds a grant,
  naming `localbox git revoke`. Pass 2 adds the guest-side config to both ops.
- Pass 1 answers each connection with a fixed echo service so its gate needs
  no git; pass 2 replaces it with the mirror and deletes it (a short-lived
  seam, not a feature).
- Gate (probe 57, first part): v — a guest connects to vsock CID 2 port 1027
  and is echoed; again after hibernate and restore and after a cold boot;
  refused with no grant; dropped at revoke; another sandbox can't reach it
  (vsock is per VM; NAT has no such port). s — listener registry tables. If the
  listener can't survive restore, stop and reslice before pass 2.

## Pass 2: the mirror

- **Mirror.** `HostDaemonCore/GitMirror/`: one bare mirror per repository URL
  under `machinePaths().gitMirrors` (`<root>/git/<host>/<owner>/<repo>.git`),
  shared by every sandbox granted that repository, with one lock per mirror
  around fetch and push. It is fetched from GitHub with the Mac's git before
  serving a fetch.
- **Wire.** The guest's first line names the service, `upload-pack` or
  `receive-pack`; the repository comes from the grant, never from the guest.
  The Mac runs `git upload-pack` / `git receive-pack` on the mirror with fixed
  argv and a scrubbed environment (`receive.fsckObjects`,
  `receive.maxInputSize`, `receive.denyDeletes`), and splices the stream.
- **Policy.** Pure `GitPolicy.check([RefUpdate], defaultBranch, changedPaths,
  grant) -> .allow | .refuse(reason)`, run as the mirror's pre-receive check.
  Default branch read with `git ls-remote --symref` at grant time and before each
  forward. Accepted refs are pushed to GitHub with the Mac's own `git push`
  (credential helper or `ssh -o BatchMode=yes`) before receive-pack reports
  success; a GitHub refusal is passed back to the sandbox's push and the
  mirror's refs are left as GitHub has them.
- **Guest side**, written by `git.grant` through the guest agent (`fs.write`)
  and removed by `git.revoke` (so a captured image never carries it): `git-remote-localbox` (git finds a remote helper
  for `localbox::…` by that name), a remote helper with the `connect`
  capability that opens vsock 1027 and speaks the line above, plus system git
  config `url."localbox::<owner>/<repo>".insteadOf` for both the HTTPS and SSH
  forms, so `origin` keeps its URL.
- SECURITY.md: a section "The git mirror" (the first guest → host interface)
  beside "The host remains outside the VM boundary".

## Human can see

In a sandbox: `git clone https://github.com/OWNER/REPO` works for a private
repository with no token anywhere in the guest; `git push origin HEAD:main` is
refused with a clear message; `git push origin HEAD:feature` reaches GitHub.

## Verify

- s: `GitPolicy` tables (default branch update/create/delete, tags, mixed
  command lists, workflow paths, `--allow-workflows`); the mirror against a local
  bare upstream (`git daemon` or file URL) with both the HTTPS-style and SSH-style
  `insteadOf` forms.
- u: `git.grant` refused without consent; refused on a macOS sandbox.
- v, probe 57 (hostile sandbox; after pass 1's checks): clone, fetch, push a
  branch; refused: default branch (direct, `HEAD:main`, delete), tags, workflow
  change, a repository name smuggled in the first line, an oversized pack,
  connecting to 1027 without a grant, holding a connection across revoke,
  reaching 1027 from another sandbox over NAT; image capture refused while
  granted; no credential canary on the guest disk.
- x, probe 58: a real private repository over HTTPS and over SSH
  (`LOCALBOX_PROOF_GITHUB_REPO`; exits 2 without it).

## Spike 48

Whether the supervised daemon can use the Mac's SSH key and HTTPS credential
helper with no prompt, and whether the `gh` token can push workflow files.

## Delegated

Whether the mirror borrows objects from the user's checkout (alternates); the
fetch staleness bound; the remote helper's language (sh + socat is enough);
error wording.

## Must stay green

Probe 12 (hibernation with the new listener), 28 (image capture); `swift test`.
