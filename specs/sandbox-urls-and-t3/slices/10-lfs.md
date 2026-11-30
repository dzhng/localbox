# 10 LFS from the Mac's local store

## Contract

Git LFS in a granted sandbox works through the same lane. Downloads are served
from the Mac's local LFS stores first (a checkout named with
`git grant --checkout PATH`, which `localbox t3` passes for the checkout it runs
in, then the mirror's own store), each object checked against its SHA-256
before it is served; misses go to GitHub with the Mac's credentials. Uploads
are checked by hash and forwarded.

## Seam

- The lane's first line gains `lfs`; the guest side registers
  `git-remote-localbox` (09's helper, in an LFS mode) as git-lfs's standalone
  transfer agent (`lfs.standalonetransferagent`,
  `lfs.customtransfer.localbox.*`), so git-lfs never calls an LFS API itself.
- `GitMirror/LFS`: for each object the agent asks for, look up
  `<store>/objects/<aa>/<bb>/<oid>` in each store, verify SHA-256 equals the
  OID, serve it; else fetch it through the Mac into the mirror's store
  (`<mirror>/lfs/`), verify, serve.
- `git.grant` input gains `checkout` (a path on the sandbox's Mac).
  `SandboxRecord.gitGrant` gains `lfsStores: [path]`: `<checkout>/.git/lfs` when
  that path is a checkout of the same repository on this Mac, else nothing (a
  path relayed from another Mac means nothing here). A store only ever serves a
  file whose content hashes to the OID asked for, so a wrong path can leak
  nothing the guest doesn't already know the hash of.
- `sandbox.status` shows the grant with LFS counters since the daemon started
  (`served_from_store`, `fetched`).

## Human can see

A clone of an LFS repository in a sandbox finishes without downloading objects
the Mac already has (the counters in `localbox status --sandbox S`).

## Verify

- s: fixture store hits, misses, a corrupted object (refused and refetched), a
  checkout of another repository ignored.
- v: probe 57 extended: clone an LFS fixture; served-from-store count equals
  the object count when the store is warm.

## Delegated

How the Mac fetches a miss (`git lfs fetch` in the mirror vs the batch API with
the Mac's credentials).

## Must stay green

Probe 57.
