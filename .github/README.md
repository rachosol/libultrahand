<div align="center">

<img src="logo.png" alt="libultrahand logo" width="96">

# libultrahand — rachosol fork

**libultrahand 2.6.4 with the parental lock request that NS Parental Control uses to show its full-screen lock screen.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#tested-with)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../LICENSE)

<p><strong>English</strong> · <a href="i18n/README.es.md">Español</a> · <a href="i18n/README.pt.md">Português</a> · <a href="i18n/README.fr.md">Français</a> · <a href="i18n/README.de.md">Deutsch</a> · <a href="i18n/README.it.md">Italiano</a> · <a href="i18n/README.zh-CN.md">简体中文</a> · <a href="i18n/README.ja.md">日本語</a> · <a href="i18n/README.ko.md">한국어</a> · <a href="i18n/README.ru.md">Русский</a></p>

</div>

---

## About this fork

This fork adds a **parental lock request** to libtesla so that [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) can show a full-screen lock screen through the Ultrahand menu when the play time is over. It is consumed by the [Ultrahand-Overlay fork](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) and by the NSPC overlay.

- All of the fork's work lives on the branch [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).
- `main` mirrors upstream unchanged and is kept in sync with GitHub's **Sync fork**.

For everything else about libultrahand, read the [upstream README](https://github.com/ppkantorski/libultrahand#readme).

---

## Changes from upstream

Base: upstream commit `f407bac` (tag `v2.6.4`, the libultrahand used by Ultrahand 2.6.4). The branch `rachosol/parental-lock` adds two commits, both in `libtesla/include/tesla.hpp` (+49 lines):

| Commit | Change |
|---|---|
| `f3fd7bf` | Parental lock request from NS Parental Control |
| `ca294e0` | `#include <utility>` for `std::exchange` (overlays that include `tesla.hpp` first, such as NSPC, failed to build) |

What `f3fd7bf` adds to namespace `tsl`:

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` and `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`.
- `std::atomic<bool> parentalLockActive` — set by the parental control overlay while its lock screen is shown.
- `bool forceFullscreenLayer` — when set, the layer covers the whole screen (`LayerWidth`/`LayerHeight` = screen size, position 0,0) and the framebuffer is scaled to it.
- In the background loop, every 500 ms: if `lock.request` exists and the lock screen is already shown, the request is only deleted. Otherwise, once the startup fast-swap threshold has passed (and, in the Ultrahand menu, when no interpreter is running and settings are initialized), the request is deleted and, if `parental_control.ovl` exists, the return context is cleared, `in_overlay` and `to_packages` are set to `false` in the Ultrahand config, and the overlay is launched with `--lock --direct`, like a fresh launch combo.

All additions are marked with `rachosol:` comments.

---

## Download & Install

This is a library: there is nothing to install on the console. It is built into:

- the menu `ovlmenu.ovl` of the [Ultrahand-Overlay fork](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) (submodule `lib/libultrahand`), distributed as an asset of the NS Parental Control release [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3);
- the NS Parental Control overlay.

Projects that use it should **pin commit `ca294e0`**:

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## Tested With

| Component | Version |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (rachosol fork) | 2.6.4 + libultrahand `ca294e0` |

---

## Build from Source

libultrahand is not built on its own: the consuming project includes `ultrahand.mk` from its Makefile (for example `include ${TOPDIR}/lib/libultrahand/ultrahand.mk`), which adds `common`, `libultra` and `libtesla` to the sources and include paths.

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

To build Ultrahand 2.6.4 against this fork, use the **libnx fork of the Ultrahand author**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) at commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` (the libnx of `devkitpro/devkita64:latest` is too old, and switchbrew libnx `master` / v4.12.0 do not match the names Ultrahand 2.6.4 uses). The Ultrahand fork's CI workflow [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) shows the full, working build. This repository has no CI of its own.

---

## Keeping in Sync with Upstream

- `main` mirrors upstream: update it with **Sync fork** on GitHub. Never commit to `main`.
- When Ultrahand publishes a new version, rebase or recreate `rachosol/parental-lock` on the libultrahand commit that version pins, re-applying `f3fd7bf` and `ca294e0`.
- Then pin the new commit in the Ultrahand-Overlay fork and in NS Parental Control, and update NSPC's references ("Tested with", "Linked with").

The full procedure is in [MAINTAINING.md](MAINTAINING.md).

---

## Author & License

Fork maintained by **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Original project by [ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand).

Licensed under [GPLv2](../LICENSE), like upstream; the `libultra` library is under [CC-BY-4.0](../SUB_LICENSE).
