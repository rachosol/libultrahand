<div align="center">

<img src="../logo.png" alt="Логотип libultrahand" width="96">

# libultrahand — rachosol fork

**libultrahand 2.6.4 с запросом родительской блокировки, через который NS Parental Control показывает полноэкранный экран блокировки.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#протестировано-с)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <strong>Русский</strong></p>

</div>

---

## Об этом форке

Этот форк добавляет в libtesla **запрос родительской блокировки**, чтобы [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) мог показывать полноэкранный экран блокировки через меню Ultrahand, когда время игры закончилось. Его используют [форк Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) и оверлей NSPC.

- Вся работа форка находится в ветке [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).
- `main` зеркалирует upstream без изменений и синхронизируется через **Sync fork** на GitHub.

Всё остальное о libultrahand описано в [README upstream](https://github.com/ppkantorski/libultrahand#readme).

---

## Изменения относительно upstream

База: коммит upstream `f407bac` (тег `v2.6.4`, libultrahand, которую использует Ultrahand 2.6.4). Ветка `rachosol/parental-lock` добавляет два коммита, оба в `libtesla/include/tesla.hpp` (+49 строк):

| Commit | Изменение |
|---|---|
| `f3fd7bf` | Запрос родительской блокировки от NS Parental Control |
| `ca294e0` | `#include <utility>` для `std::exchange` (оверлеи, которые подключают `tesla.hpp` первым, например NSPC, не собирались) |

Что `f3fd7bf` добавляет в пространство имён `tsl`:

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` и `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`.
- `std::atomic<bool> parentalLockActive` — устанавливается оверлеем родительского контроля, пока показан его экран блокировки.
- `bool forceFullscreenLayer` — если установлен, слой занимает весь экран (`LayerWidth`/`LayerHeight` = размер экрана, позиция 0,0), а framebuffer масштабируется под него.
- В фоновом цикле каждые 500 мс: если `lock.request` существует и экран блокировки уже показан, запрос просто удаляется. Иначе, после того как пройден порог fast-swap при запуске (а в меню Ultrahand — когда не работает интерпретатор и настройки инициализированы), запрос удаляется и, если существует `parental_control.ovl`, контекст возврата очищается, `in_overlay` и `to_packages` устанавливаются в `false` в конфигурации Ultrahand, и оверлей запускается с `--lock --direct`, как при новом нажатии комбинации запуска.

Все добавления помечены комментариями `rachosol:`.

---

## Загрузка и установка

Это библиотека: на консоль ничего устанавливать не нужно. Она встроена в:

- меню `ovlmenu.ovl` из [форка Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) (подмодуль `lib/libultrahand`), которое распространяется как asset релиза NS Parental Control [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3);
- оверлей NS Parental Control.

Проекты, которые её используют, должны **закрепить коммит `ca294e0`**:

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## Протестировано с

| Компонент | Версия |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (форк rachosol) | 2.6.4 + libultrahand `ca294e0` |

---

## Сборка из исходников

libultrahand не собирается отдельно: использующий её проект подключает `ultrahand.mk` из своего Makefile (например, `include ${TOPDIR}/lib/libultrahand/ultrahand.mk`), что добавляет `common`, `libultra` и `libtesla` в пути исходников и заголовков.

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

Чтобы собрать Ultrahand 2.6.4 с этим форком, используйте **форк libnx автора Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) на коммите `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` (libnx из `devkitpro/devkita64:latest` слишком старая, а `master` / v4.12.0 switchbrew libnx не совпадают с именами, которые использует Ultrahand 2.6.4). Workflow CI форка Ultrahand, [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml), показывает полную рабочую сборку. Собственной CI у этого репозитория нет.

---

## Синхронизация с upstream

- `main` зеркалирует upstream: обновляйте её через **Sync fork** на GitHub. Никогда не коммитьте в `main`.
- Когда Ultrahand выпускает новую версию, сделайте rebase `rachosol/parental-lock` на коммит libultrahand, закреплённый в этой версии, или создайте ветку заново, повторно применив `f3fd7bf` и `ca294e0`.
- Затем закрепите новый коммит в форке Ultrahand-Overlay и в NS Parental Control и обновите ссылки NSPC («Tested with», «Linked with»).

Полная процедура описана в [MAINTAINING.md](../MAINTAINING.md).

---

## Автор и лицензия

Форк поддерживает **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Оригинальный проект — [ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand).

Распространяется по лицензии [GPLv2](../../LICENSE), как и upstream; библиотека `libultra` — под [CC-BY-4.0](../../SUB_LICENSE).
