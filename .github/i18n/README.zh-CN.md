<div align="center">

<img src="../logo.png" alt="libultrahand 标志" width="96">

# libultrahand — rachosol fork

**libultrahand 2.6.4，加入家长锁定请求，NS Parental Control 借此显示其全屏锁定界面。**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#测试环境)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <strong>简体中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## 关于此 fork

此 fork 为 libtesla 加入了**家长锁定请求**，使 [NS Parental Control](https://github.com/rachosol/NSParentalControl)（NSPC）在游戏时间用尽时能够通过 Ultrahand 菜单显示全屏锁定界面。它被 [Ultrahand-Overlay fork](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) 和 NSPC overlay 使用。

- fork 的全部工作都在分支 [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock) 上。
- `main` 原样镜像上游，并通过 GitHub 的 **Sync fork** 保持同步。

关于 libultrahand 的其他内容，请阅读[上游 README](https://github.com/ppkantorski/libultrahand#readme)。

---

## 相对于上游的更改

基线：上游 commit `f407bac`（标签 `v2.6.4`，即 Ultrahand 2.6.4 使用的 libultrahand）。分支 `rachosol/parental-lock` 新增两个 commit，均位于 `libtesla/include/tesla.hpp`（+49 行）：

| Commit | 更改 |
|---|---|
| `f3fd7bf` | 来自 NS Parental Control 的家长锁定请求 |
| `ca294e0` | 为 `std::exchange` 添加 `#include <utility>`（先包含 `tesla.hpp` 的 overlay，例如 NSPC，此前无法编译） |

`f3fd7bf` 在命名空间 `tsl` 中添加了：

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` 和 `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`。
- `std::atomic<bool> parentalLockActive` — 家长控制 overlay 在显示锁定界面期间将其置位。
- `bool forceFullscreenLayer` — 置位时，图层覆盖整个屏幕（`LayerWidth`/`LayerHeight` = 屏幕尺寸，位置 0,0），帧缓冲区随之缩放。
- 在后台循环中，每 500 ms：如果 `lock.request` 存在且锁定界面已在显示，则只删除该请求。否则，在超过启动时的 fast-swap 阈值后（在 Ultrahand 菜单中，还需没有解释器在运行且设置已初始化），删除该请求；如果 `parental_control.ovl` 存在，则清除返回上下文，在 Ultrahand 配置中将 `in_overlay` 和 `to_packages` 设为 `false`，并以 `--lock --direct` 启动该 overlay，就像一次新的启动组合键操作。

所有新增内容都带有 `rachosol:` 注释标记。

---

## 下载与安装

这是一个库：主机上无需安装任何东西。它被编译进：

- [Ultrahand-Overlay fork](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) 的菜单 `ovlmenu.ovl`（子模块 `lib/libultrahand`），作为 NS Parental Control release [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3) 的附件分发；
- NS Parental Control overlay。

使用它的项目应**固定 commit `ca294e0`**：

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## 测试环境

| 组件 | 版本 |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand（rachosol fork） | 2.6.4 + libultrahand `ca294e0` |

---

## 从源码构建

libultrahand 不单独构建：使用它的项目在自己的 Makefile 中包含 `ultrahand.mk`（例如 `include ${TOPDIR}/lib/libultrahand/ultrahand.mk`），从而把 `common`、`libultra` 和 `libtesla` 加入源码和头文件路径。

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

要基于此 fork 构建 Ultrahand 2.6.4，请使用 **Ultrahand 作者的 libnx fork**，即 [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) 的 commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`（`devkitpro/devkita64:latest` 中的 libnx 太旧，而 switchbrew libnx 的 `master` / v4.12.0 与 Ultrahand 2.6.4 使用的名称不一致）。Ultrahand fork 的 CI 工作流 [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) 展示了完整且可用的构建过程。本仓库没有自己的 CI。

---

## 与上游保持同步

- `main` 镜像上游：在 GitHub 上用 **Sync fork** 更新它。切勿向 `main` 提交。
- Ultrahand 发布新版本时，将 `rachosol/parental-lock` rebase 到该版本所固定的 libultrahand commit 上或重新创建，并重新应用 `f3fd7bf` 和 `ca294e0`。
- 然后在 Ultrahand-Overlay fork 和 NS Parental Control 中固定新的 commit，并更新 NSPC 的引用（"Tested with"、"Linked with"）。

完整流程见 [MAINTAINING.md](../MAINTAINING.md)。

---

## 作者与许可证

Fork 维护者：**Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

原项目作者：[ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand)。

与上游相同，采用 [GPLv2](../../LICENSE) 许可；`libultra` 库采用 [CC-BY-4.0](../../SUB_LICENSE) 许可。
