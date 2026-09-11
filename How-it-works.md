# How it works

## kmwan has only two real modes

`kmwan` is GL.iNet's in-kernel multi-WAN module. Its `mode` string was tested empirically: `failover` gives metric-ordered default routes (one WAN at a time); **any other value** — `balancing`, or even a nonsense string — produces the same weighted-ECMP multipath route. So MultiKmwan only ever writes `failover` or `balancing`. ECMP is **per-flow hashed**, meaning a single connection stays on one WAN — one download never exceeds one line's speed. "Fastest" is not a kmwan mode; it's `failover` plus scheduled auto-rank.

## Ranking

A speed test binds `curl` to each WAN's own device (`--interface`), so the result is that link's throughput regardless of which WAN routing currently prefers. Ranking then writes the order into `kmwan` as **metrics** (failover order) and **weights** (balance ratio). Metered links are forced last with weight 0.

## Auto-rank with hysteresis

On a schedule, MultiKmwan re-tests with a smaller payload and only reconfigures `kmwan` when the **leader actually changes** *and* the new leader beats the current one by `auto_margin` percent. Every applied change restarts `kmwan` (~7 s re-probe + a route reload), so the margin exists to stop two similar lines flip-flopping.

## Per-client preference

Pure Linux policy routing on top of `kmwan`:

- One routing table per WAN, mirroring the main table's default route.
- `ip rule from <client-src> lookup <that-table>` at priorities **below** kmwan's own rules (kmwan uses 6000/9000; client rules sit at 2000+).
- A **down WAN's table is left empty**, so the kernel falls through to the client's next preference automatically.

The background service re-syncs on a timer and on interface hotplug events, because `kmwan` changes routes without always emitting an event.

## Health & the "checking" state

Health pings each WAN's tracked IP **out of that WAN's device**, so a reading reflects that link. Right after any `kmwan` restart the module re-probes for ~7 s and reports every WAN as down; the UI shows that transient as **checking**, not a false outage.

## Persistence — why settings and history survive

Two deliberate choices:

- **Config is not a conffile.** Instead of shipping `/etc/config/multikmwan` (which `opkg remove` and `--force-reinstall` would delete), a `uci-defaults` script seeds it once and never overwrites existing values. So settings survive upgrades, reinstalls, and removals.
- **History is not package-owned.** `/etc/multikmwan/history.csv` is created at runtime, so `opkg` never touches it.

## History storage — small but useful

Logging every sample for 90 days would be large and thrash flash. Instead:

- An **in-RAM accumulator** (`/tmp`) is updated each health/speed cycle in a single `awk` pass.
- The service **folds it to flash at most hourly** (and immediately on a date change) as **one row per WAN per day**, then prunes to 90 days.
- Result: a few hundred rows, a couple of KB, ~24 flash writes a day.

Each daily row carries: online/offline sample counts (→ uptime %), outage edges, latency and loss sums/counts, and download/upload sum/count/max (→ averages and peaks).

## Packaging

The `.ipk` is a **gzipped tar** of `debian-binary` + `control.tar.gz` + `data.tar.gz`. Modern `opkg` on GL.iNet rejects the older Debian `ar` container as *"Malformed package file"*. The Python packer sets Unix modes explicitly (Windows can't represent the exec bit), so shipped scripts are runnable.
