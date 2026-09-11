# FAQ

## How do I use speedtest.net (Ookla)?

**Built in.** On **Mode & Priority → Speed-test servers**, click **Browse speedtest.net** — MultiKmwan fetches the nearest Ookla servers (or search by city, ISP or name) and you Add one with a click; it becomes a server profile you can pick as the active Speed-test server. Under the hood each Ookla server speaks the classic HTTP protocol (a `random4000x4000.jpg` download and an `upload.php` upload), which MultiKmwan measures with `curl` bound to each WAN.

If you'd rather not use the picker, the notes below still apply — Ookla has no single fixed URL, so a manual profile needs the per-server download/upload endpoints.

---

**The manual details:** MultiKmwan's speed test fetches a URL out of each WAN (either a `{bytes}` endpoint or a fixed-size file). speedtest.net uses a dynamic server list and its own protocol, so there's nothing to paste into the Download/Upload URL fields. Your options:

1. **Run your own test target (recommended).** MultiKmwan is built for this — you said you don't want public servers. Put a fixed-size file on any box on your LAN or a VPS and point a server profile at it:
   ```
   config server 'nas'
       option label 'NAS 100MB'
       option down_url 'http://192.168.0.60/100MB.bin'
   ```
   Generate the file with `dd if=/dev/zero of=100MB.bin bs=1M count=100` and serve it with any web server. Upload testing needs an endpoint that accepts a raw POST body.

2. **Self-host LibreSpeed** (open-source, has a proper backend):
   ```
   config server 'home'
       option label 'Home LibreSpeed'
       option down_url 'http://192.168.0.50/backend/garbage.php?ckSize={bytes}'
       option up_url   'http://192.168.0.50/backend/empty.php'
   ```

3. **Use the Ookla or LibreSpeed CLI on the router** (`speedtest` / `librespeed-cli`) *outside* MultiKmwan if you specifically want Ookla's numbers. MultiKmwan doesn't shell out to those today — if you want a "command" server type that runs a CLI and parses its result, open an issue (or, since it's public domain, add it — the speed-test code is one function in `usr/sbin/multikmwan`).

The default fallback URL is Cloudflare's `speed.cloudflare.com`, which *does* offer a `{bytes}` endpoint — that's why it's the out-of-box default. Swap it for your own on the Mode page.

## Why are there only Failover / Load balance / Fastest — no round-robin?

`kmwan` has no round-robin mode. Load balance is weighted ECMP, which is per-flow hashed (one connection = one WAN). Equal weights is the closest thing to round-robin, and Fastest keeps the best link primary. See [[How it works|How-it-works]].

## My download looks slower than my line — why?

Two usual causes, both on **Mode & Priority**:

- **Too few streams.** A single TCP connection can't fill a fast link over real latency. Raise **Parallel streams** (default 4; try 8) — MultiKmwan opens several and sums them, like real speed tests. On a Singapore server from the Philippines this went ~99 Mbps (1 stream) to ~650 Mbps (8).
- **A distant server.** Pick a nearby one via **Browse speedtest.net** (search your city).

## A single download won't go faster than one line — why?

Because ECMP balances *connections*, not packets. One download is one connection, so it rides one WAN. Load balance raises **total** throughput across many connections, not the speed of any single transfer.

## My backup SIM is metered — how do I stop it being speed-tested?

Mark it **Backup only** on the Mode & Priority page (or `option metered '1'`). It's then never tested, ranked last, and given ratio 0. Note: a ratio-0 link is unused in load-balance mode even if everything else is down — use Failover or Fastest if it must be a true last resort.

## The menu doesn't show up after installing

Clear the LuCI cache and reload: `rm -f /tmp/luci-indexcache*`. And remember LuCI is on **port 8080** on GL.iNet.

## Does updating wipe my settings or history?

No. Config (`/etc/config/multikmwan`) is seeded by a uci-defaults script rather than shipped as a conffile, and history (`/etc/multikmwan/history.csv`) isn't package-owned — both survive upgrades, reinstalls, and `opkg remove`. See [[How it works|How-it-works]].

## A WAN shows "checking" — is it down?

No — that's the ~7 s window after a `kmwan` restart while it re-probes every link. It clears on its own.

## Was this really written by AI?

Yes — see the note on [[Home]]. The code is heavily commented with its own reasoning; read those before trusting it on a network you care about. Public domain, no warranty.
