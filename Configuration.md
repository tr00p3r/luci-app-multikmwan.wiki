# Configuration

Everything is editable in the UI. Settings live in `/etc/config/multikmwan` (on flash, so they survive reboots and upgrades). `kmwan`'s own settings stay in `/etc/config/kmwan` — MultiKmwan reads/writes them but doesn't own that file.

## Global options (`config global 'global'`)

| Option | Default | Meaning |
|---|---|---|
| `enabled` | `0` | Master switch for per-client rules. Off = every device follows the normal mode. |
| `interval` | `20` | Seconds between health checks / rule re-syncs. |
| `rank_by` | `sum` | What ranking optimises: `sum`, `down`, or `up`. |
| `auto_rank` | `0` | Minutes between scheduled speed-rank runs. `0` = off. (Fastest mode sets this.) |
| `auto_margin` | `15` | A new leader must beat the current one by this % before `kmwan` is reconfigured. |
| `auto_bytes` | `10000000` | Bytes per direction per WAN for the scheduled test. |
| `st_bytes` | `25000000` | Bytes per direction for the manual **Run speed test** button. |
| `st_timeout` | `25` | Seconds per direction; the rate reached before the cut-off is still recorded. |
| `st_streams` | `4` | Parallel connections per test. Raise for fast lines or distant servers — a single TCP stream can't fill a fast link over latency. |
| `busy_skip` | `1` | Skip a scheduled/auto test on a link already in use (keeps the last result). Manual runs always test. |
| `busy_mbps` | `20` | Current traffic (down+up, Mbps) above which a link counts as busy. |
| `active_server` | _(blank)_ | Id of a `config server` profile to test against; blank = fallback URLs. |
| `st_down_url` | Cloudflare | Fallback download URL. `{bytes}` is replaced with the test size. |
| `st_up_url` | Cloudflare | Fallback upload URL (must accept a raw POST body). |

## Modes

The Mode dropdown offers three choices, translated to `kmwan` on save:

- **Failover** → `kmwan` mode `failover`, auto-rank left as set.
- **Load balance** → `kmwan` mode `balancing` (weighted ECMP).
- **Fastest** → `kmwan` mode `failover` **plus** auto-rank on (defaults to 15 min if it was 0). The scheduled speed test keeps the fastest measured link primary.

## Metered / backup-only WAN

Per-WAN, stored as `config wan '<iface>'` with `metered '1'`. A metered link is never speed-tested, is ranked last, and gets ratio 0. In load-balance mode a ratio-0 link is never used at all — if you need a true last resort, use failover or Fastest mode.

## Speed-test server profiles

Point tests at your own server instead of a public one:

```
config server 'nas'
	option label 'Home NAS'
	option down_url 'http://192.168.0.60/test/100MB.bin'
	option up_url   'http://192.168.0.60/upload'
```

- `{bytes}` in `down_url` is replaced with the test size; a plain fixed-size file URL works too (then the size dropdowns don't matter).
- A blank field in a profile falls back to the global `st_down_url` / `st_up_url`.
- Select the active profile with `active_server` (or the dropdown on the Mode page). See the [[FAQ]] for LibreSpeed / speedtest.net specifics.

## Client rules

```
config client
	option enabled '1'
	option label 'David PC'
	option src '192.168.0.50'      # IP or CIDR
	option mode 'order'            # order | fastest | slowest | backup
	list order 'wan2'              # (mode=order only) try wan2, then wan, then wan3
	list order 'wan'
	list order 'wan3'
```

`mode` picks how the WAN list is resolved:
- **order** — the explicit `list order` you set.
- **fastest** / **slowest** — non-metered WANs sorted by the latest speed test; recomputed every sync, so the client follows the best (or worst) line as speeds change.
- **backup** — metered/backup links first, then the rest as fallback.

Rules only take effect when `global.enabled = 1`. Give targeted devices a static DHCP lease so their address doesn't change out from under the rule.
