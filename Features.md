# Features

Each WAN gets a **stable colour** used consistently across every page — the card's left edge, the graph bars and legend, and the history charts and tables all use the same colour for the same WAN.

## Status & Speed

- A card per WAN, its **left edge coloured** to match that WAN everywhere else.
- Health grade: **healthy / degraded / checking / down**. `kmwan` re-probes for ~7 s after any restart; during that window a WAN shows **checking**, not a false outage.
- Public IP, ISP and rough location (looked up out of each WAN, cached 6 h).
- Ping **latency** and **loss**, measured out of that WAN's own device.
- **Live throughput** (from interface byte counters, updated between polls).
- The last **speed-test** result, and two graphs of the **last 10 runs — download and upload split**.
- Buttons: run a speed test, rank WANs by measured speed, check health now, refresh location, sync client rules.
- The **client rules** list shows every configured device rule with a live/pending/off badge and coloured WAN order — even when client preference is globally off (it tells you so).

## Client Preference

- Send specific LAN devices out a WAN, either as a **specific fall-through order** or by a **role that tracks measurements** — Fastest, Slowest, or Backup (metered-first) — via Linux policy routing on top of `kmwan`.
- Pick a device from a **dropdown of known DHCP hosts** (static reservations first, dynamic leases flagged), or type an IP/CIDR.
- A down WAN's routing table is emptied, so the client automatically falls through to its next choice.
- Settings persist to flash (see [[How it works|How-it-works]] on persistence).

## Mode & Priority

- **Mode**: Failover, Load balance, or **Fastest** — "Fastest" is failover plus auto-rank, so the fastest measured link is always primary.
- Per-WAN **priority** (failover order) and **ratio** (load-balance weight).
- **Backup only / metered** flag — such a link is never speed-tested, is ranked last, and is given ratio 0.
- **Auto-rank** every N minutes with a **switch margin** (a new leader must win by X % before `kmwan` is reconfigured, so near-ties don't flap).
- **Rank by** download, upload, or the sum.
- Selectable **test sizes** (5–250 MB) for manual and scheduled tests.
- **Your own speed-test servers**: named server profiles + fallback URLs, plus a **Browse speedtest.net** button that adds the nearest Ookla servers with one click (see [[Configuration]] and [[FAQ]]).

## History (90 days)

- One rolled-up row per WAN per day, kept 90 days on flash (a few KB).
- Per-WAN **uptime %**, **outage count**, **average/peak download**, **average latency**, a **trend sparkline**, and a recent-days table — all in each WAN's colour.
