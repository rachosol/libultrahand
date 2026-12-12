<div align="center">

<img src="../logo.png" alt="libultrahand logo" width="96">

# libultrahand — rachosol fork

**libultrahand 2.6.4 con la solicitud de bloqueo parental que NS Parental Control usa para mostrar su pantalla de bloqueo a pantalla completa.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#probado-con)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)

<p><a href="../README.md">English</a> · <strong>Español</strong> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## Acerca de este fork

Este fork añade a libtesla una **solicitud de bloqueo parental** para que [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) pueda mostrar una pantalla de bloqueo a pantalla completa a través del menú de Ultrahand cuando se acaba el tiempo de juego. Lo consumen el [fork de Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) y el overlay de NSPC.

- Todo el trabajo del fork vive en la rama [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).
- `main` refleja upstream sin cambios y se mantiene al día con **Sync fork** de GitHub.

Para todo lo demás sobre libultrahand, consulta el [README de upstream](https://github.com/ppkantorski/libultrahand#readme).

---

## Cambios respecto a upstream

Base: commit de upstream `f407bac` (etiqueta `v2.6.4`, la libultrahand que usa Ultrahand 2.6.4). La rama `rachosol/parental-lock` añade dos commits, ambos en `libtesla/include/tesla.hpp` (+49 líneas):

| Commit | Cambio |
|---|---|
| `f3fd7bf` | Solicitud de bloqueo parental desde NS Parental Control |
| `ca294e0` | `#include <utility>` para `std::exchange` (los overlays que incluyen `tesla.hpp` primero, como NSPC, no compilaban) |

Lo que `f3fd7bf` añade al namespace `tsl`:

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` y `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`.
- `std::atomic<bool> parentalLockActive` — lo activa el overlay de control parental mientras muestra su pantalla de bloqueo.
- `bool forceFullscreenLayer` — si está activo, la capa cubre toda la pantalla (`LayerWidth`/`LayerHeight` = tamaño de pantalla, posición 0,0) y el framebuffer se escala a ella.
- En el bucle de fondo, cada 500 ms: si existe `lock.request` y la pantalla de bloqueo ya se muestra, la solicitud solo se borra. Si no, una vez superado el umbral de fast-swap del arranque (y, en el menú de Ultrahand, cuando no hay un intérprete en ejecución y la configuración está inicializada), la solicitud se borra y, si existe `parental_control.ovl`, se limpia el contexto de retorno, se ponen `in_overlay` y `to_packages` en `false` en la configuración de Ultrahand y se lanza el overlay con `--lock --direct`, como un combo de lanzamiento nuevo.

Todas las adiciones están marcadas con comentarios `rachosol:`.

---

## Descarga e instalación

Es una biblioteca: no hay nada que instalar en la consola. Va compilada dentro de:

- el menú `ovlmenu.ovl` del [fork de Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) (submódulo `lib/libultrahand`), distribuido como asset de la release de NS Parental Control [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3);
- el overlay de NS Parental Control.

Los proyectos que la usen deben **fijar el commit `ca294e0`**:

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## Probado con

| Componente | Versión |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (fork rachosol) | 2.6.4 + libultrahand `ca294e0` |

---

## Compilar desde el código fuente

libultrahand no se compila por separado: el proyecto que la consume incluye `ultrahand.mk` desde su Makefile (por ejemplo `include ${TOPDIR}/lib/libultrahand/ultrahand.mk`), lo que añade `common`, `libultra` y `libtesla` a las rutas de fuentes e includes.

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

Para compilar Ultrahand 2.6.4 con este fork, usa el **fork de libnx del autor de Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) en el commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` (la libnx de `devkitpro/devkita64:latest` es demasiado antigua, y la `master` / v4.12.0 de switchbrew libnx no coinciden con los nombres que usa Ultrahand 2.6.4). El workflow de CI del fork de Ultrahand, [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml), muestra la compilación completa que funciona. Este repositorio no tiene CI propia.

---

## Mantenerse al día con upstream

- `main` refleja upstream: actualízala con **Sync fork** en GitHub. Nunca hagas commits en `main`.
- Cuando Ultrahand publique una versión nueva, haz rebase de `rachosol/parental-lock` sobre el commit de libultrahand que esa versión fija, o recréala, aplicando de nuevo `f3fd7bf` y `ca294e0`.
- Después fija el commit nuevo en el fork de Ultrahand-Overlay y en NS Parental Control, y actualiza las referencias de NSPC ("Tested with", "Linked with").

El procedimiento completo está en [MAINTAINING.md](../MAINTAINING.md).

---

## Autor y licencia

Fork mantenido por **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Proyecto original de [ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand).

Licenciado bajo [GPLv2](../../LICENSE), igual que upstream; la biblioteca `libultra` está bajo [CC-BY-4.0](../../SUB_LICENSE).
