# 15 Real-edge acceptance

Needs every missing input in the README. Tier x (probes 55, 58 and 60 against
the real domain) and a manual run, recorded in `evidence/`.

1. Publish a private web app on this Mac; open it in a real browser; sign in;
   an incognito window is sent to sign in.
2. Publish it `--public`; the warning page shows once; a webhook `curl` passes
   straight through.
3. Visit after it sleeps: it wakes; `--keep-awake` keeps it up.
4. Publish from a sandbox on a second Mac; it answers through that Mac's tunnel.
5. `localbox t3 allow` on both Macs, then `localbox t3 create` on this Mac and
   with `--machine` the second Mac; a delegated thread runs on each; model
   calls go through the user's Tailscale URL; a branch is pushed and a PR opened
   from the Mac; a push to `main` is refused.
6. Takedown of one URL takes under a minute.
7. Cloudflare record count after the run, against the free plan's 200.

Done when every step passes and the README's status says the feature shipped;
then close the spec with close-spec.
