# MultiKmwan Wiki

A LuCI web UI for **GL.iNet's built-in multi-WAN engine (`kmwan`)**, plus the things `kmwan` can't do on its own: per-client WAN preference, speed-ranked failover/balancing, metered/backup links, your own speed-test servers, and 90 days of history.

MultiKmwan drives the stock `kmwan` module (reads and writes `/etc/config/kmwan`); it does **not** replace or fork it.

## Contents

- **[[Features]]** — what every page does
- **[[Installation]]** — install, where LuCI lives, first run
- **[[Configuration]]** — every setting, the UCI schema, examples
- **[[CLI]]** — the `multikmwan` command
- **[[How it works|How-it-works]]** — modes, ranking, policy routing, history storage
- **[[Building]]** — build the `.ipk` with no SDK
- **[[FAQ]]** — including *how do I use speedtest.net?*

## Tested on

GL-AX1800 (Flint), OpenWrt 23.05 / GL SDK4, `kmwan` 5.4.164, three wired WANs.

## A note on authorship

This project was written end-to-end by **Claude (Anthropic's AI)** against a live router over SSH, directed by a human and tested on real hardware — but not hand-written by a person. The source carries the design reasoning in its comments. Review it before running it on a network you care about. Public domain, no warranty.
