<div align="center">

<img src="../logo.png" alt="libultrahand 로고" width="96">

# libultrahand — rachosol fork

**NS Parental Control가 전체 화면 잠금 화면을 표시하는 데 사용하는 자녀 보호 잠금 요청이 추가된 libultrahand 2.6.4.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#테스트-환경)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.ru.md">Русский</a></p>

</div>

---

## 이 포크에 대하여

이 포크는 libtesla에 **자녀 보호 잠금 요청**을 추가하여, 플레이 시간이 끝났을 때 [NS Parental Control](https://github.com/rachosol/NSParentalControl)(NSPC)이 Ultrahand 메뉴를 통해 전체 화면 잠금 화면을 표시할 수 있게 합니다. [Ultrahand-Overlay 포크](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock)와 NSPC 오버레이가 이를 사용합니다.

- 포크의 모든 작업은 브랜치 [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock)에 있습니다.
- `main`은 업스트림을 변경 없이 그대로 미러링하며, GitHub의 **Sync fork**로 동기화합니다.

libultrahand의 그 밖의 내용은 [업스트림 README](https://github.com/ppkantorski/libultrahand#readme)를 참고하세요.

---

## 업스트림 대비 변경 사항

기준: 업스트림 커밋 `f407bac`(태그 `v2.6.4`, Ultrahand 2.6.4가 사용하는 libultrahand). 브랜치 `rachosol/parental-lock`은 커밋 두 개를 추가하며, 둘 다 `libtesla/include/tesla.hpp`를 변경합니다(+49줄).

| Commit | 변경 내용 |
|---|---|
| `f3fd7bf` | NS Parental Control의 자녀 보호 잠금 요청 |
| `ca294e0` | `std::exchange`를 위한 `#include <utility>`(NSPC처럼 `tesla.hpp`를 먼저 포함하는 오버레이가 빌드되지 않던 문제) |

`f3fd7bf`가 네임스페이스 `tsl`에 추가하는 내용:

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` 및 `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`.
- `std::atomic<bool> parentalLockActive` — 자녀 보호 오버레이가 잠금 화면을 표시하는 동안 설정합니다.
- `bool forceFullscreenLayer` — 설정되면 레이어가 화면 전체를 덮고(`LayerWidth`/`LayerHeight` = 화면 크기, 위치 0,0) 프레임버퍼가 그에 맞게 스케일됩니다.
- 백그라운드 루프에서 500 ms마다: `lock.request`가 있고 잠금 화면이 이미 표시 중이면 요청만 삭제합니다. 그렇지 않으면 시작 시 fast-swap 임곗값이 지난 뒤(Ultrahand 메뉴에서는 실행 중인 인터프리터가 없고 설정이 초기화된 경우) 요청을 삭제하고, `parental_control.ovl`이 있으면 복귀 컨텍스트를 지우고 Ultrahand 설정에서 `in_overlay`와 `to_packages`를 `false`로 설정한 뒤, 새로 실행 콤보를 누른 것처럼 `--lock --direct`로 오버레이를 실행합니다.

추가된 모든 부분에는 `rachosol:` 주석이 표시되어 있습니다.

---

## 다운로드 및 설치

이것은 라이브러리이므로 콘솔에 설치할 것은 없습니다. 다음에 포함되어 빌드됩니다.

- [Ultrahand-Overlay 포크](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock)의 메뉴 `ovlmenu.ovl`(서브모듈 `lib/libultrahand`). NS Parental Control 릴리스 [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3)의 에셋으로 배포됩니다.
- NS Parental Control 오버레이.

이를 사용하는 프로젝트는 **커밋 `ca294e0`에 고정**해야 합니다.

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## 테스트 환경

| 구성 요소 | 버전 |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand(rachosol 포크) | 2.6.4 + libultrahand `ca294e0` |

---

## 소스에서 빌드

libultrahand는 단독으로 빌드하지 않습니다. 사용하는 프로젝트가 자신의 Makefile에서 `ultrahand.mk`를 포함하면(예: `include ${TOPDIR}/lib/libultrahand/ultrahand.mk`) `common`, `libultra`, `libtesla`가 소스 및 include 경로에 추가됩니다.

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

이 포크로 Ultrahand 2.6.4를 빌드하려면 **Ultrahand 작성자의 libnx 포크**인 [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx)의 커밋 `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`를 사용하세요(`devkitpro/devkita64:latest`의 libnx는 너무 오래되었고, switchbrew libnx `master` / v4.12.0은 Ultrahand 2.6.4가 사용하는 이름과 맞지 않습니다). Ultrahand 포크의 CI 워크플로 [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml)에서 실제로 동작하는 전체 빌드 과정을 볼 수 있습니다. 이 저장소에는 자체 CI가 없습니다.

---

## 업스트림과 동기화 유지

- `main`은 업스트림의 미러입니다. GitHub의 **Sync fork**로 업데이트하세요. `main`에는 절대 커밋하지 마세요.
- Ultrahand가 새 버전을 게시하면, 그 버전이 고정한 libultrahand 커밋 위로 `rachosol/parental-lock`을 rebase하거나 다시 만들고 `f3fd7bf`와 `ca294e0`을 다시 적용합니다.
- 그런 다음 Ultrahand-Overlay 포크와 NS Parental Control에서 새 커밋에 고정하고, NSPC의 참조("Tested with", "Linked with")를 업데이트합니다.

전체 절차는 [MAINTAINING.md](../MAINTAINING.md)에 있습니다.

---

## 작성자 및 라이선스

포크 관리자: **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

원본 프로젝트: [ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand).

업스트림과 마찬가지로 [GPLv2](../../LICENSE) 라이선스를 따릅니다. `libultra` 라이브러리는 [CC-BY-4.0](../../SUB_LICENSE) 라이선스입니다.
