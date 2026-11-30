# 13 Per-repository T3 image

## Contract

`localbox t3 image ensure [--repo URL] [--machine M]` makes (or reuses) an image
holding the same T3 Code version as the Mac (`t3 --version`), Node, Claude
Code, Codex, a non-root `t3` user, the repository cloned through a fetch-only
git grant (with LFS), and the `localbox-t3` systemd unit. It holds no
credentials, no grant and no T3 Code state. Sandboxes from it start with the
repository present and fetch only what changed. `--repo` defaults to this
checkout's `origin`; `--machine` to where the T3 sandbox will run (this Mac by
default), so the image is built there and other Macs get it by the existing
image copy when a create needs it.

## Seam

- `apps/cli/src/t3/repo-image.ts` `ensureRepoImage({repo, t3Version, machine})
  -> imageId`: sandbox from `linux` on `machine`, a fetch-only grant with the
  checkout's LFS store (09, 10), run the setup script, revoke the grant (which
  removes its guest-side config), `image create --from`, delete the build
  sandbox.
- Identity is the image name, `t3-<slug>-<r>-<v>`: `<r>` the first 8 hex of
  SHA-256 of the normalized repository URL, `<v>` the T3 version with dots as
  hyphens, `<slug>` the repository name cut so the whole name fits the 40
  characters image names allow. Reuse is an exact name match; a different local
  T3 version is a different name, so it builds a new image, then deletes the
  same repository's images for other versions (same `<r>`).
- `apps/cli/src/t3/setup.sh`: a port of t3exe `vm/setup.sh` with the
  port-features skill (installer with checksums, Node, agent CLIs, the
  `localbox-t3` unit running `t3 serve --host 127.0.0.1 --port 8000 --base-dir
  ~t3/.t3 --no-browser` as user `t3`, `linkedEnvironmentsEnabled`), minus
  exe.dev's LLM proxy and GitHub integration, which slices 09–11 replace. The
  clone goes through slice 09's lane; `origin` keeps its github.com URL so T3
  Code matches the project. The `--host` address follows spike 47.
- No T3 state in the image: the build stops the unit and removes `~t3/.t3`
  before capture, so each sandbox's T3 Code makes its own identity, pairing
  secrets and project ids at first start (14 runs `t3 project add`).
- Attribution: t3exe (MIT) in `THIRD_PARTY_NOTICES.md`.

## Human can see

`localbox t3 image ensure` in a checkout prints the image and its T3 version;
`localbox image list` shows it.

## Verify

- v, probe 59: build the image for a fixture repository; a sandbox from it has
  the repository, the unit, no credentials, no grant config and no `~t3/.t3`; a
  second ensure reuses it; a version bump builds a new one and deletes the old;
  create-from-image time is reported (target: seconds).

## Spike 47

Whether `t3 serve` binds `127.0.0.1` or the guest's own address.

## Delegated

Slug details; whether project setup scripts (T3 `scripts` with
`runOnWorktreeCreate`) run at build time.

## Must stay green

Probes 28, 29, 43, 57.
