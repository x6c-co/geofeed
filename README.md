# geofeed

RFC 8805 self-published IP geolocation feed for **AS46733** (x6c LLC / x6cnet).

Raw file: https://raw.githubusercontent.com/x6c-co/geofeed/main/geofeed.csv

## What's declared

| Prefix | Location | Why |
|---|---|---|
| `153.76.7.0/24` | *(no claim)* | Shared anycast v4 — announced identically from all 6 POPs, no single true location |
| `2602:f9f4:10::/48` | *(no claim)* | Shared anycast v6 — same as above |
| `2602:f9f4:20::/48` | Indianapolis, IN, US | Single-homed to r18.ind (Circle VM AS11990) |
| `2602:f9f4:24::/48` | London, England, GB | Single-homed to r65.lhr (ParadoxNetworks AS52025 / LONAP) |
| `23.165.136.0/24` | North Kansas City, MO, US | Single-homed x6c range (ARIN-registered, org x6c/XL-116); already public via the PeeringDB facility entry ("1530 SWIFT - NOCIX") for AS46733 |

The "no claim" rows use RFC 8805's explicit blank-fields mechanism — keeping
the prefix but leaving every location field empty — rather than omitting
these prefixes from the feed entirely. That's a deliberate assertion that
geoIP consumers should not associate this space with any single region, as
opposed to silence (which just leaves each consumer's own guess in place).

## Activation

Publishing this file isn't enough on its own. Each prefix's RIR object needs
a pointer to this file's raw URL so RIR-crawling consumers discover it.
Verified via whois (2026-08-01) — this is the reverse of what you'd guess
from IP family:
- **ARIN**, org x6c (XL-116), mnt-by `MNT-XL-116` — `2602:f9f4:10::/48`,
  `2602:f9f4:20::/48`, `2602:f9f4:24::/48`, **and** `23.165.136.0/24`. ARIN
  has no dedicated geofeed attribute — add `remarks: Geofeed <url>` via
  ARIN's Public Comments / NET object update, under x6c's own ARIN Online
  account.
- **RIPE** — only `153.76.7.0/24`, and not directly on an x6c-controlled
  object: it's sub-allocated under `ORG-GI100-RIPE` (GoCodeIT). Confirm
  whether x6c holds its own mntner on this specific inetnum before assuming
  it can be edited directly — it may require asking GoCodeIT to add the
  `geofeed:` attribute (or `remarks: Geofeed <url>`) on x6c's behalf.

Either way, that step needs the account/mntner credentials that own each
object — not done from here.
