# Building from source

No OpenWrt SDK required — the packer is pure Python + `tar`, and works on Linux, macOS, or Windows (Git Bash).

```sh
git clone https://github.com/tr00p3r/luci-app-multikmwan
cd luci-app-multikmwan
./build.sh          # produces luci-app-multikmwan_<ver>_all.ipk
```

## What `build.sh` does

It calls `pack_ipk.py`, which writes a **tar.gz-style `.ipk`** (a gzipped tar of `debian-binary` + `control.tar.gz` + `data.tar.gz`) with:

- Unix modes set **explicitly by path** (so a Windows checkout still ships runnable scripts),
- `Installed-Size` filled from the data payload,
- file mtimes stamped to the build time (or `SOURCE_DATE_EPOCH` if set) so LuCI's cache invalidates on upgrade.

The older Debian `ar` container is **not** used — modern `opkg` on GL.iNet rejects it as *"Malformed package file"*.

## Repository layout

```
control/            opkg control + postinst/prerm
root/               files installed onto the router (etc/, usr/, ...)
  etc/uci-defaults/99-multikmwan   seeds config once, never clobbers
  usr/sbin/multikmwan              the engine (shell)
  usr/libexec/rpcd/luci.multikmwan the ubus backend LuCI calls
htdocs/luci-static/resources/view/multikmwan/   the four LuCI views (JS)
pack_ipk.py         the SDK-free packer
build.sh            wrapper
Makefile            optional OpenWrt SDK build (root/ + htdocs/ luci.mk layout)
```

## Installing your build

```sh
scp luci-app-multikmwan_*.ipk root@192.168.8.1:/tmp/
ssh root@192.168.8.1 "opkg install --force-reinstall /tmp/luci-app-multikmwan_*.ipk"
```

`--force-reinstall` is safe for your data here: config and history are not package-owned, so they aren't touched.

## Line endings

A `.gitattributes` forces **LF** on all shipped files. Don't disable it — CRLF in shell scripts breaks busybox and `opkg` on the router.
