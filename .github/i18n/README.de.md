<div align="center">

<img src="../logo.png" alt="libultrahand-Logo" width="96">

# libultrahand — rachosol fork

**libultrahand 2.6.4 mit der Kindersicherungs-Sperranfrage, über die NS Parental Control seinen Vollbild-Sperrbildschirm anzeigt.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#getestet-mit)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <strong>Deutsch</strong> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## Über diesen Fork

Dieser Fork ergänzt libtesla um eine **Kindersicherungs-Sperranfrage**, damit [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) über das Ultrahand-Menü einen Vollbild-Sperrbildschirm anzeigen kann, wenn die Spielzeit abgelaufen ist. Genutzt wird er vom [Ultrahand-Overlay-Fork](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) und vom NSPC-Overlay.

- Die gesamte Arbeit des Forks liegt im Branch [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).
- `main` spiegelt Upstream unverändert und wird mit GitHubs **Sync fork** aktuell gehalten.

Für alles Weitere zu libultrahand siehe das [Upstream-README](https://github.com/ppkantorski/libultrahand#readme).

---

## Änderungen gegenüber Upstream

Basis: Upstream-Commit `f407bac` (Tag `v2.6.4`, die von Ultrahand 2.6.4 verwendete libultrahand). Der Branch `rachosol/parental-lock` fügt zwei Commits hinzu, beide in `libtesla/include/tesla.hpp` (+49 Zeilen):

| Commit | Änderung |
|---|---|
| `f3fd7bf` | Kindersicherungs-Sperranfrage von NS Parental Control |
| `ca294e0` | `#include <utility>` für `std::exchange` (Overlays, die `tesla.hpp` zuerst einbinden, etwa NSPC, ließen sich nicht bauen) |

Was `f3fd7bf` dem Namespace `tsl` hinzufügt:

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` und `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`.
- `std::atomic<bool> parentalLockActive` — wird vom Kindersicherungs-Overlay gesetzt, solange sein Sperrbildschirm angezeigt wird.
- `bool forceFullscreenLayer` — wenn gesetzt, deckt die Ebene den ganzen Bildschirm ab (`LayerWidth`/`LayerHeight` = Bildschirmgröße, Position 0,0) und der Framebuffer wird darauf skaliert.
- In der Hintergrundschleife, alle 500 ms: Existiert `lock.request` und wird der Sperrbildschirm bereits angezeigt, wird die Anfrage nur gelöscht. Andernfalls wird die Anfrage, sobald die Fast-Swap-Schwelle des Starts überschritten ist (und im Ultrahand-Menü, wenn kein Interpreter läuft und die Einstellungen initialisiert sind), gelöscht; existiert `parental_control.ovl`, wird der Rückkehrkontext geleert, `in_overlay` und `to_packages` werden in der Ultrahand-Konfiguration auf `false` gesetzt und das Overlay wird mit `--lock --direct` gestartet, wie bei einer frischen Start-Tastenkombination.

Alle Ergänzungen sind mit `rachosol:`-Kommentaren markiert.

---

## Download und Installation

Dies ist eine Bibliothek: Auf der Konsole gibt es nichts zu installieren. Sie wird eingebaut in:

- das Menü `ovlmenu.ovl` des [Ultrahand-Overlay-Forks](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) (Submodul `lib/libultrahand`), verteilt als Asset des NS-Parental-Control-Releases [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3);
- das NS-Parental-Control-Overlay.

Projekte, die sie verwenden, sollten **Commit `ca294e0` fixieren**:

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## Getestet mit

| Komponente | Version |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (rachosol-Fork) | 2.6.4 + libultrahand `ca294e0` |

---

## Aus dem Quellcode bauen

libultrahand wird nicht eigenständig gebaut: Das nutzende Projekt bindet `ultrahand.mk` aus seinem Makefile ein (zum Beispiel `include ${TOPDIR}/lib/libultrahand/ultrahand.mk`), wodurch `common`, `libultra` und `libtesla` zu den Quell- und Include-Pfaden hinzugefügt werden.

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

Um Ultrahand 2.6.4 mit diesem Fork zu bauen, verwende den **libnx-Fork des Ultrahand-Autors**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) im Commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` (die libnx von `devkitpro/devkita64:latest` ist zu alt, und switchbrew libnx `master` / v4.12.0 passen nicht zu den Namen, die Ultrahand 2.6.4 verwendet). Der CI-Workflow des Ultrahand-Forks, [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml), zeigt den vollständigen, funktionierenden Build. Dieses Repository hat keine eigene CI.

---

## Mit Upstream synchron halten

- `main` spiegelt Upstream: Aktualisiere ihn mit **Sync fork** auf GitHub. Committe nie auf `main`.
- Wenn Ultrahand eine neue Version veröffentlicht, rebase `rachosol/parental-lock` auf den libultrahand-Commit, den diese Version fixiert, oder erstelle den Branch neu, und wende `f3fd7bf` und `ca294e0` erneut an.
- Fixiere danach den neuen Commit im Ultrahand-Overlay-Fork und in NS Parental Control und aktualisiere die Verweise von NSPC („Tested with“, „Linked with“).

Das vollständige Verfahren steht in [MAINTAINING.md](../MAINTAINING.md).

---

## Autor und Lizenz

Fork gepflegt von **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Originalprojekt von [ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand).

Lizenziert unter [GPLv2](../../LICENSE), wie Upstream; die Bibliothek `libultra` steht unter [CC-BY-4.0](../../SUB_LICENSE).
