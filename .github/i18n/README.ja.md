<div align="center">

<img src="../logo.png" alt="libultrahand のロゴ" width="96">

# libultrahand — rachosol fork

**NS Parental Control が全画面のロック画面を表示するために使う、ペアレンタルロック要求を追加した libultrahand 2.6.4。**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#動作確認環境)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## このフォークについて

このフォークは libtesla に**ペアレンタルロック要求**を追加し、プレイ時間が終了したときに [NS Parental Control](https://github.com/rachosol/NSParentalControl)（NSPC）が Ultrahand メニューを通じて全画面のロック画面を表示できるようにします。[Ultrahand-Overlay フォーク](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) と NSPC のオーバーレイで使われています。

- フォークの作業はすべてブランチ [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock) にあります。
- `main` は upstream をそのままミラーし、GitHub の **Sync fork** で同期しています。

libultrahand のその他の情報については [upstream の README](https://github.com/ppkantorski/libultrahand#readme) を参照してください。

---

## upstream からの変更点

ベース：upstream のコミット `f407bac`（タグ `v2.6.4`、Ultrahand 2.6.4 が使う libultrahand）。ブランチ `rachosol/parental-lock` は 2 つのコミットを追加しており、どちらも `libtesla/include/tesla.hpp` への変更です（+49 行）。

| Commit | 変更内容 |
|---|---|
| `f3fd7bf` | NS Parental Control からのペアレンタルロック要求 |
| `ca294e0` | `std::exchange` のための `#include <utility>`（NSPC のように `tesla.hpp` を最初にインクルードするオーバーレイがビルドできなかった） |

`f3fd7bf` が名前空間 `tsl` に追加するもの：

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` と `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`。
- `std::atomic<bool> parentalLockActive` — ペアレンタルコントロールのオーバーレイが、ロック画面を表示している間セットします。
- `bool forceFullscreenLayer` — セットされると、レイヤーが画面全体を覆い（`LayerWidth`/`LayerHeight` = 画面サイズ、位置 0,0）、フレームバッファがそれに合わせてスケーリングされます。
- バックグラウンドループで 500 ms ごとに：`lock.request` が存在し、すでにロック画面が表示されている場合は、要求を削除するだけです。そうでない場合は、起動時の fast-swap のしきい値を過ぎた後（Ultrahand メニューでは、インタープリターが実行中でなく、設定が初期化済みのとき）に要求を削除し、`parental_control.ovl` が存在すれば、戻りコンテキストをクリアし、Ultrahand の設定で `in_overlay` と `to_packages` を `false` にして、新たに起動コンボを押したときと同じように `--lock --direct` でオーバーレイを起動します。

追加箇所にはすべて `rachosol:` コメントが付いています。

---

## ダウンロードとインストール

これはライブラリです。本体にインストールするものはありません。次のものに組み込まれてビルドされます。

- [Ultrahand-Overlay フォーク](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) のメニュー `ovlmenu.ovl`（サブモジュール `lib/libultrahand`）。NS Parental Control のリリース [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3) のアセットとして配布。
- NS Parental Control のオーバーレイ。

これを使うプロジェクトは**コミット `ca294e0` に固定**してください。

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## 動作確認環境

| コンポーネント | バージョン |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand（rachosol フォーク） | 2.6.4 + libultrahand `ca294e0` |

---

## ソースからのビルド

libultrahand は単体ではビルドしません。利用するプロジェクトが Makefile から `ultrahand.mk` をインクルードし（例：`include ${TOPDIR}/lib/libultrahand/ultrahand.mk`）、`common`、`libultra`、`libtesla` をソースとインクルードのパスに追加します。

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

このフォークで Ultrahand 2.6.4 をビルドするには、**Ultrahand 作者の libnx フォーク**、[`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) のコミット `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` を使ってください（`devkitpro/devkita64:latest` の libnx は古すぎ、switchbrew libnx の `master` / v4.12.0 は Ultrahand 2.6.4 が使う名前と一致しません）。Ultrahand フォークの CI ワークフロー [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml) に、動作する完全なビルド手順があります。このリポジトリには独自の CI はありません。

---

## upstream との同期

- `main` は upstream のミラーです。GitHub の **Sync fork** で更新してください。`main` には決してコミットしないでください。
- Ultrahand が新しいバージョンを公開したら、そのバージョンが固定している libultrahand のコミット上に `rachosol/parental-lock` を rebase するか作り直し、`f3fd7bf` と `ca294e0` を適用し直します。
- その後、Ultrahand-Overlay フォークと NS Parental Control で新しいコミットに固定し、NSPC の参照（"Tested with"、"Linked with"）を更新します。

詳しい手順は [MAINTAINING.md](../MAINTAINING.md) にあります。

---

## 作者とライセンス

フォークのメンテナー：**Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

オリジナルプロジェクト：[ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand)。

upstream と同じく [GPLv2](../../LICENSE) でライセンスされています。`libultra` ライブラリは [CC-BY-4.0](../../SUB_LICENSE) です。
