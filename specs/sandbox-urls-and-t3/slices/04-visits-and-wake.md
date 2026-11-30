# 04 Visits, wake and activity

## Contract

- `visits: wake` (every user URL): a visit to a sleeping sandbox wakes it and
  the request is held until it answers; each request counts as activity.
- `--keep-awake`: while published, the sandbox neither sleeps nor is deleted for
  idleness.
- `visits: passive` (T3 URLs only): serves only while the sandbox is awake,
  answers 503 "asleep" otherwise, never moves its idle clock.
- An anonymous visit (a `--public` URL, no owner cookie) may wake its own
  sandbox but never makes room by sleeping the owner's other sandboxes, and
  wakes are rate-limited per sandbox.
- The access check (05) runs before any wake: a visit the authority refuses
  never wakes anything.

## Seam

- `SandboxHost.openGuestStream(sandboxID:port:visit: Visit) async throws -> GuestStream`
  where `Visit {visits: .wake|.passive, anonymous: Bool}`: wakes through the
  existing private `start(_:memoryBytes:makeRoom:_:)` path with
  `makeRoom = !anonymous` (a refused admission answers 503 with
  `AdmissionRefused`'s message), records the visit, dials through slice 01.
- `SandboxRuntime.visited(at:)` moves `lastActivityAt` when the request head
  arrives (an open connection does not count, throttled to once a second). It
  never increments `inFlight`, so an open WebSocket never blocks sleep.
- `IdlePolicy` (`SandboxHost.swift`) stays pure and the only decision; it is
  built from the record as today (`IdlePolicy(record)`) and reads
  `record.urls.contains { $0.keepAwake }` as `heldAwake`: no sleep and no delete
  while it holds. `KeepAwake` needs no change: a held sandbox stays `.ready`,
  which already keeps the Mac awake.
- Errors: unknown host 404 (from 02); wake refused or failed 503 with the reason.

## Human can see

A sleeping sandbox's URL reloads after a short wait; `--keep-awake` keeps it up
past `sleep_after`.

## Verify

- s: `IdlePolicy` table with `heldAwake`; runtime with an injected clock (visit
  counts, open socket doesn't, passive doesn't).
- l, probe 52: fixture sandbox asleep, visit wakes it; a passive route answers
  503 and stays asleep; keep-awake fixture never sleeps; an anonymous visit with
  the Mac full is refused rather than evicting; a refused private visit doesn't
  wake; twenty concurrent visits to an asleep sandbox start it exactly once and
  all get answers (or one bounded 503 each).
- v: wake from hibernation by a visit (record the latency in the probe's
  evidence); WebSocket echo after wake.

## Spike 47

How often a linked T3 Code reconnects; confirms `visits: passive` for T3 URLs.

## Delegated

The wake rate-limit value and how long a request is held before 503 (at most
60 s), both named in the code beside `admissionFraction`.

## Must stay green

Probes 10, 12, 35; `KeepAwakeTests`.

## Feedback that would change it

Wanting long-lived WebSockets to hold sleep off.
