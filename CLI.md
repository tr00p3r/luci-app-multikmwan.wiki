# CLI

The engine that the UI drives is also a plain command on the router: `multikmwan`.

```
multikmwan status        # kmwan status + rules + last speed results (JSON-ish via ubus is richer)
multikmwan check         # WANs, routing tables, NAT sanity, active rules, metered flags
multikmwan speedtest [wan ...]   # test every non-metered WAN now (name one to force it)
multikmwan rank [sum|down|up] [both|metric|weight]   # apply the last speed test to kmwan
multikmwan autorank      # re-test small + re-rank only if the leader changed (respects margin)
multikmwan health        # ping latency/loss out of each WAN
multikmwan geo [force]   # public IP / ISP / location per WAN (cached 6h; 'force' ignores cache)
multikmwan history       # print the 90-day daily history CSV
multikmwan sync          # (re)apply client policy-routing rules
multikmwan flush         # remove all rules + per-WAN tables MultiKmwan installed
```

## Useful one-liners

```sh
# what's the current picture?
multikmwan check

# force a full speed test and rank by download only
multikmwan speedtest && multikmwan rank down both

# test a single metered link on purpose (normally skipped)
multikmwan speedtest wan3

# see the raw 90-day data
multikmwan history | column -t -s,
```

## Environment overrides

- `ST_BYTES=<bytes>` overrides the test size for a one-off `speedtest`.

## Files

- Config: `/etc/config/multikmwan`
- History (persistent): `/etc/multikmwan/history.csv`
- Runtime caches (ephemeral, `/tmp`): `multikmwan.speed`, `.speedhist`, `.health`, `.geo`, `.autorank`, `.acc`, `.wanstate`
