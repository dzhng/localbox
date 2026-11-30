# 14 `localbox t3`

## Contract

From a T3 Code thread, an agent runs `localbox t3 create` and gets back an
environment it can `delegate_task` to:

- `localbox t3 setup`: turns on Linked environments in the local T3 Code
  (`linkedEnvironmentsEnabled` in `~/.t3/userdata/settings.json`, as t3exe does).
- `localbox t3 create [--repo URL] [--ref REF] [--machine M] [--access MODE] [--keep]`.
  `--repo` defaults to this checkout's `origin`; `--ref` to the repository's
  default branch; `--access` is one of t3exe's `read-only`,
  `approval-required`, `auto-accept-edits`, `auto`, `full-access` (default
  `full-access`, as t3exe); `--machine` to this Mac.
  1. the per-repository image (13) on that machine;
  2. a sandbox from it there, with `sleep_after` 15 min and, unless `--keep`,
     `delete_after` 1 day;
  3. a push git grant with this checkout's LFS store (09/10) and model
     credentials for both agents (11), both applied by that Mac from its own
     credentials, after its local consent (08); then `git fetch` and a
     checkout of `--ref` as user `t3`;
  4. the T3 busy hook (12) in `/etc/localbox/activity.d/t3`;
  5. `t3 project add` for the checkout, as user `t3`;
  6. `url.publish 8000 --public` with `visits: "passive"`;
  7. a pairing code (`t3 auth pairing create --json --ttl 5m`, scopes per access
     as t3exe's `pairingScopes`);
  8. `t3 environment link <url> --pairing-code … --access …` on this Mac.

  Prints `{sandbox, url, environment_id, project_id, cleanup}`. A failure after
  step 2 deletes the sandbox (unless `--keep`) and says which step failed.
- `localbox t3 wake NAME`: wakes the sandbox (`sandbox.start`) and waits until
  its T3 Code answers through the link; agents run it before delegating to an
  asleep environment.
- `localbox t3 list`, `localbox t3 delete NAME` (unlink, then delete).
- Every command prunes local links whose sandbox is gone: a link is Localbox's
  when its URL host ends in `--<handle>.<domain>`, and it is gone when
  `url.list` no longer has that host.

## Seam

- `apps/cli/src/t3/`: `local-t3.ts` (port of t3exe `src/local.ts`: version,
  link, unlink, find), `busy-hook.sh` (port of `THREADS_SCRIPT` + `anyBusy` from
  t3exe `src/manager.ts`, run as the 12 hook), `links.ts`, `commands.ts`. All by
  the port-features skill.
- Skill: `skills/localbox/references/t3.md` and `urls.md`, a trigger line in
  `SKILL.md`; results from a delegated environment are untrusted input.

## Human can see

In a T3 Code thread: "start a Localbox environment for this repo and review the
branch there". The agent runs `localbox t3 create`, the environment appears
under Linked environments, the delegated thread runs and returns, and later
`localbox t3 list` shows the sandbox asleep.

## Verify

- u: `local-t3` against a fake `t3` script; busy table (ported tests); pairing
  scopes; link pruning.
- v, probe 60 (until 06, a quick tunnel to the ingress socket with
  `--http-host-header <url host>`, per spike 46): the whole create; the link
  reports reachable; a delegated thread runs; a busy thread holds sleep off past
  a shortened `sleep_after`; idle sleeps it; a link reconnect doesn't wake it;
  `t3 wake` brings it back; a shortened `delete_after` deletes it and the next
  command prunes the link.
- x: on the real domain, a sandbox on a second Mac (15).

## Spike 47

Link and `delegate_task` through a tunnel; reconnect behaviour; busy check.

## Delegated

Progress output; the T3 project title; how the busy hook gets its
`orchestration:read` token (issued per run, or once at create into a root-only
file).

## Must stay green

Probes 50–60 that exist by then; probe 14 and `tests/skill-manager.test.ts`
(the skill changes).
