<div align="center">

<img src="../logo.png" alt="Logo di libultrahand" width="96">

# libultrahand — rachosol fork

**libultrahand 2.6.4 con la richiesta di blocco parentale che NS Parental Control usa per mostrare la sua schermata di blocco a schermo intero.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#testato-con)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <strong>Italiano</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## Informazioni su questo fork

Questo fork aggiunge a libtesla una **richiesta di blocco parentale** affinché [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) possa mostrare una schermata di blocco a schermo intero tramite il menu di Ultrahand quando il tempo di gioco è finito. Viene usato dal [fork di Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) e dall'overlay di NSPC.

- Tutto il lavoro del fork si trova nel branch [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).
- `main` rispecchia upstream senza modifiche e viene mantenuto aggiornato con **Sync fork** di GitHub.

Per tutto il resto su libultrahand, consulta il [README di upstream](https://github.com/ppkantorski/libultrahand#readme).

---

## Modifiche rispetto a upstream

Base: commit upstream `f407bac` (tag `v2.6.4`, la libultrahand usata da Ultrahand 2.6.4). Il branch `rachosol/parental-lock` aggiunge due commit, entrambi in `libtesla/include/tesla.hpp` (+49 righe):

| Commit | Modifica |
|---|---|
| `f3fd7bf` | Richiesta di blocco parentale da NS Parental Control |
| `ca294e0` | `#include <utility>` per `std::exchange` (gli overlay che includono `tesla.hpp` per primo, come NSPC, non si compilavano) |

Cosa aggiunge `f3fd7bf` al namespace `tsl`:

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` e `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`.
- `std::atomic<bool> parentalLockActive` — impostato dall'overlay di controllo parentale mentre mostra la sua schermata di blocco.
- `bool forceFullscreenLayer` — se impostato, il layer copre l'intero schermo (`LayerWidth`/`LayerHeight` = dimensione dello schermo, posizione 0,0) e il framebuffer viene scalato di conseguenza.
- Nel ciclo in background, ogni 500 ms: se `lock.request` esiste e la schermata di blocco è già visibile, la richiesta viene solo eliminata. Altrimenti, superata la soglia di fast-swap dell'avvio (e, nel menu di Ultrahand, quando nessun interprete è in esecuzione e le impostazioni sono inizializzate), la richiesta viene eliminata e, se `parental_control.ovl` esiste, il contesto di ritorno viene azzerato, `in_overlay` e `to_packages` vengono impostati a `false` nella configurazione di Ultrahand e l'overlay viene avviato con `--lock --direct`, come una nuova combinazione di avvio.

Tutte le aggiunte sono contrassegnate da commenti `rachosol:`.

---

## Download e installazione

È una libreria: non c'è nulla da installare sulla console. È compilata all'interno di:

- il menu `ovlmenu.ovl` del [fork di Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) (sottomodulo `lib/libultrahand`), distribuito come asset della release di NS Parental Control [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3);
- l'overlay di NS Parental Control.

I progetti che la usano devono **fissare il commit `ca294e0`**:

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## Testato con

| Componente | Versione |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (fork rachosol) | 2.6.4 + libultrahand `ca294e0` |

---

## Compilare dai sorgenti

libultrahand non si compila da sola: il progetto che la usa include `ultrahand.mk` dal proprio Makefile (per esempio `include ${TOPDIR}/lib/libultrahand/ultrahand.mk`), che aggiunge `common`, `libultra` e `libtesla` ai percorsi dei sorgenti e degli include.

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

Per compilare Ultrahand 2.6.4 con questo fork, usa il **fork di libnx dell'autore di Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) al commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` (la libnx di `devkitpro/devkita64:latest` è troppo vecchia, e `master` / v4.12.0 di switchbrew libnx non corrispondono ai nomi usati da Ultrahand 2.6.4). Il workflow di CI del fork di Ultrahand, [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml), mostra la compilazione completa e funzionante. Questo repository non ha una CI propria.

---

## Mantenere la sincronizzazione con upstream

- `main` rispecchia upstream: aggiornalo con **Sync fork** su GitHub. Non fare mai commit su `main`.
- Quando Ultrahand pubblica una nuova versione, fai il rebase di `rachosol/parental-lock` sul commit di libultrahand fissato da quella versione o ricrealo, applicando di nuovo `f3fd7bf` e `ca294e0`.
- Poi fissa il nuovo commit nel fork di Ultrahand-Overlay e in NS Parental Control, e aggiorna i riferimenti di NSPC ("Tested with", "Linked with").

La procedura completa è in [MAINTAINING.md](../MAINTAINING.md).

---

## Autore e licenza

Fork mantenuto da **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Progetto originale di [ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand).

Distribuito con licenza [GPLv2](../../LICENSE), come upstream; la libreria `libultra` è sotto [CC-BY-4.0](../../SUB_LICENSE).
