# 07 Abuse controls and go-live gate

## Contract

The operator can take any URL offline in under a minute without touching the
Mac; accounts have caps; browser visits to public URLs see a one-time warning
page until the Public Suffix List entry lands. This slice is the gate before
public URLs are announced.

## Seam

- Internal mutations `urls:takedown({host, reason})` and
  `accounts:suspendUrls({account, reason})`, run only with `npx convex run`
  (like `admin:wipe`): set `blockedReason`, schedule the reconciler (06) at once
  to delete the DNS record, and leave the row out of `sandboxes:forMachine`, so
  the route leaves the Mac with the next mirror push; a later `url.publish`
  answers `forbidden` with the reason. Lifting a block is deleting the row.
- Caps: URLs per account and public URLs per account, checked in `url.publish`;
  publish rate limits through the existing `rateLimits` table.
- Warning page in `VisitAuthorizer`'s public path, for browser navigations only:
  `Sec-Fetch-Mode: navigate` with `text/html` in `Accept`. "Continue" sets
  `__Host-lb_ok` for that host. Webhooks, APIs, WebSockets and the T3 link are
  not navigations (spike 47 confirms the link's), so they pass straight
  through by this rule; no route kind is special-cased.
- Apex `localbox.host`: a page saying what it is, `/.well-known/security.txt`,
  the abuse address; reserved labels (`www`, `api`, `abuse`, …) refused by
  `urlLabel` callers in `urls.ts`.
- Public Suffix List handoff: the PR text and the `_psl` TXT record, in this
  spec's README once the domain resolves.

## Human can see

`npx convex run urls:takedown …` and the URL stops answering; the warning page in
a browser.

## Verify

- u: takedown converges with `FakeEdge`; caps and rate limits.
- s: the warning page never touches non-navigations, WebSockets, or a request
  shaped like the T3 link's (from spike 47's capture).
- Visual: the warning page. Run screenshot-critique, then compare-screenshots
  against the sign-in page from 05 (same family; slice variable: copy and
  action). Non-blocking checkpoint with preview-shots, about 5 minutes; record
  the call in choices.md.
- x: probe 55 extended with a real takedown, timed.

## Delegated

Cap values (document them in SECURITY.md); page copy; where the apex page is
served from (a Vercel project or a Cloudflare rule).

## Must stay green

Probes 51–53.
