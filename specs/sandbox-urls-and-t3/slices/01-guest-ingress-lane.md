# 01 Guest ingress lane

## Contract

The host can open a byte stream to any TCP port inside exactly one VM, including
ports bound to `127.0.0.1` or `::1`, over vsock. Nothing reaches a sandbox by
NAT address.

## Seam

- `GuestPort.ingress = 1026` beside `request` and `control`
  (`HostDaemonCore/FramedGuestChannel.swift`).
- `protocol GuestStreamDialer { func dial(tcpPort: UInt16) async throws -> GuestStream }`
  where `GuestStream` is the `(reader: FileHandle, writer: FileHandle)` pair
  `VirtualMachine.connect(port:within:)` already returns. Implemented by
  `AppleVirtualizationBackend` (through `VirtualMachine.connect`) and by
  `ProcessFixtureBackend` (direct `127.0.0.1:port`). Only `SandboxHost` calls it.
- Header: the host writes one ASCII line `<port>\n` (1–65535, decimal; never an
  address); the guest answers one line, `ok\n` or `error <reason>\n`, then raw
  bytes both ways. A line keeps both guest implementations trivial. A pure
  `IngressHeader` codec in Swift, mirrored in each guest side.
- The guest dials `127.0.0.1:<port>`, then `[::1]:<port>` if that is refused
  (dev servers that bind `localhost` often listen on `::1` only), and answers
  `error refused` when neither accepts. Which address family it tries first, and
  whether it dials the guest's own address instead, follows spike 47.
- Guest side, Linux: a systemd unit for vsock 1026 in
  `packages/vm-image/Dockerfile.arm64` beside `localbox-vsock.service` (1024)
  and `localbox-control-vsock.service` (1025), running a small connector per
  connection that reads the header and splices to the port. It is not the guest
  agent process, so agent self-updates and the control lane never touch it.
- Guest side, darwin: `localbox-vsock` (`Sources/localbox-vsock/main.swift`)
  today maps a port to a Unix socket only; it gains a TCP mode for 1026
  (`1026=tcp`) that reads the header and dials as above, and
  `apps/guest-agent/darwin/sh.localbox.vsock.plist` adds the mapping.
- A sandbox whose image predates this slice has nothing on 1026: the dial fails
  within a few seconds and callers report "this sandbox's image predates
  sandbox URLs; create it from a current image".

## Human can see

`localbox-vmlab` (or a probe) opening a stream through a real VM to
`python3 -m http.server --bind 127.0.0.1 8000` and printing the page.

## Verify

- s: header codec fixtures; fixture dialer.
- v, probe 50: a loopback-bound server reached from the host, and one bound to
  `::1` only; again after hibernate and restore; a 64 MiB transfer checksum;
  ports 0 and 65536 refused; nothing listening answers `error refused`; sandbox
  A changing its address to B's changes nothing.
- m: the same on a macOS guest.

## Delegated

The Linux connector's language (sh + socat, or the agent's runtime as a
separate process), unit file names, retry timing, the old-image dial timeout
(at most 5 s).

## Must stay green

`swift test`; probes 12 (sleep lifecycle), 19 (darwin vsock forwarder), 27 and
32 (control lane, agent updates), 43 (built-in image, which changes).

## Feedback that would change it

None expected; it is plumbing for 02.
