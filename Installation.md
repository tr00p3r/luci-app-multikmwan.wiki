# Installation

## Requirements

- A GL.iNet router on their OpenWrt 4.x firmware with:
  - `kmwan` (`kmod-gl-sdk4-kmwan`) — the multi-WAN kernel module, present by default on GL 4.x,
  - **LuCI** (`luci` / `luci-base`),
  - `curl` (installed automatically as a dependency).
- The package is `Architecture: all` (shell + JS), so it installs on any CPU.

## Install

Download the latest `.ipk` from the [Releases page](https://github.com/tr00p3r/luci-app-multikmwan/releases), then:

```sh
# dropbear has no sftp, so use scp
scp luci-app-multikmwan_*.ipk root@192.168.8.1:/tmp/
ssh root@192.168.8.1 "opkg install /tmp/luci-app-multikmwan_*.ipk"
```

## Opening it

**LuCI on GL.iNet is served on port 8080** — port 80 is GL's own admin panel.

```
http://192.168.8.1:8080/cgi-bin/luci   →   Network → MultiKmwan
```

If the menu doesn't appear right after install, clear the LuCI cache and reload:

```sh
rm -f /tmp/luci-indexcache*
```

## What runs after install

- A `uci-defaults` script seeds `/etc/config/multikmwan` **once** (it never overwrites existing settings — see [[How it works|How-it-works]] on why this matters for upgrades).
- The background service `/etc/init.d/multikmwan` starts: it records health, keeps client rules applied, refreshes geo/ISP data, folds daily history to flash, and runs auto-rank when enabled.

## Upgrading

Install a newer release the same way. Your settings (`/etc/config/multikmwan`) and your history (`/etc/multikmwan/history.csv`) are **not** shipped in the package, so they survive upgrades, reinstalls and even `opkg remove`.

## Uninstall

```sh
opkg remove luci-app-multikmwan
```

This stops the service and removes the app. It leaves `/etc/config/multikmwan` and `/etc/multikmwan/history.csv` in place; delete them by hand if you want them gone.
