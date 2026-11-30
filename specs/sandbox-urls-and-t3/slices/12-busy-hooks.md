# 12 Guest busy hooks

## Contract

Software in a sandbox can tell Localbox it is busy, which holds sleep off the way
a running Localbox job does. `localbox t3` uses it for busy T3 threads; any
long-running server can too.

## Seam

- `packages/guest-gateway` `guest.activity` → `{running_jobs, busy: {<name>: n}}`
  (output schema in `packages/contract`): runs each executable in
  `/etc/localbox/activity.d/` (`<name>` is its file name) with a 5 s timeout,
  caching results about 30 s; stdout is a non-negative integer.
- A hook that fails, times out or prints anything else is reported as failing
  and counts as busy (`1`) until it has failed continuously for 15 minutes; then
  it counts as idle and stays reported. A sleep in the middle of real work is
  undone by the next wake, but a broken hook that held a sandbox forever would
  also block its `delete_after` — a T3 sandbox whose `t3 serve` died must still
  be cleaned up.
- Host: `SandboxRuntime.runningJobs()` becomes `busy() -> [String: Int]?`, the
  guest's hooks plus `"jobs": running_jobs`; `looked(runningJobs:)` becomes
  `looked(busy:)` and `idleTick` treats any non-zero source as busy. Admission's
  `AdmissionRefused.Holder` reports the sources (`busy`) instead of
  `running_jobs`. Agent self-updates still wait only for Localbox jobs
  (`busy()["jobs"]`), because hooks name work the agent doesn't own.
  `IdlePolicy` is unchanged.
- `sandbox.status` shows the busy sources and failing hooks.

## Human can see

`echo 'echo 1' > /etc/localbox/activity.d/hold; chmod +x …` in a sandbox keeps it
awake past `sleep_after`; `sandbox status` shows `busy: {hold: 1}`.

## Verify

- u: gateway with hook fixtures (integer, garbage, timeout, failure, failure
  past 15 minutes with an injected clock).
- s: runtime sums busy sources; admission holders report them; an agent update
  waits for jobs only.
- v, probe 12 extended: a hook printing 1 holds sleep off; removing it lets the
  sandbox sleep.

## Spike 47

The T3 busy check the hook will run works from inside the guest.

## Delegated

Cache interval (about 30 s); status formatting.

## Must stay green

Probes 12, 32 (agent updates); contract snapshots; `tests/guest-jobs.test.ts`,
`tests/guest-gateway.test.ts`.
