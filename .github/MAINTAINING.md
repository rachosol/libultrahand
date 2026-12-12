# Maintaining the rachosol fork of libultrahand

## Where the fork's work lives

| Repository | Branch | Content |
|---|---|---|
| [rachosol/libultrahand](https://github.com/rachosol/libultrahand) | `main` | Mirror of upstream. Updated only with **Sync fork**; never commit here. |
| [rachosol/libultrahand](https://github.com/rachosol/libultrahand) | `rachosol/parental-lock` | Upstream `f407bac` (tag `v2.6.4`, libultrahand of Ultrahand 2.6.4) + `f3fd7bf` (parental lock request) + `ca294e0` (`#include <utility>`). Only `libtesla/include/tesla.hpp` changes. |
| [rachosol/Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay) | `rachosol/parental-lock` | Ultrahand `v2.6.4` with the `lib/libultrahand` submodule pinned to `ca294e0` and the CI workflow `build-parental-lock.yml` that builds `ovlmenu.ovl`. |
| [rachosol/NSParentalControl](https://github.com/rachosol/NSParentalControl) | release `v2.6.1-rs3` | Consumes this library in its overlay and distributes the built `ovlmenu.ovl` (with `SHA256SUMS`). The forks have no releases of their own. |

Every addition in `tesla.hpp` is marked with a `rachosol:` comment, so `git grep -n "rachosol" libtesla/include/tesla.hpp` lists the blocks to carry forward.

## Updating to a new upstream version

1. **Sync `main`** in both forks with GitHub's **Sync fork** (libultrahand and Ultrahand-Overlay).
2. **Find the base commit.** In the new Ultrahand tag (for example `vX.Y.Z`), read the libultrahand commit its submodule points to: `git ls-tree vX.Y.Z lib/libultrahand`. Use that commit as the base, not libultrahand `main`.
3. **Re-apply the fork here.** Create the branch from that commit (or rebase `rachosol/parental-lock` onto it) and `git cherry-pick f3fd7bf ca294e0`. On conflicts keep the upstream code and re-insert the `rachosol:` blocks: the `PARENTAL_LOCK_*` constants, `parentalLockActive` and `forceFullscreenLayer`; the full-screen layer block after the layer position clamp; the 500 ms `lock.request` check before the launch-combo check in the background loop; `#include <utility>`. Drop `ca294e0` if upstream already includes `<utility>`. Push the branch.
4. **Ultrahand-Overlay.** Rebase or recreate its `rachosol/parental-lock` on the new tag, keep `.gitmodules` pointing at `https://github.com/rachosol/libultrahand`, pin `lib/libultrahand` to the new commit from step 3 and keep `.github/workflows/build-parental-lock.yml`. Check whether the new version needs a different `ppkantorski/libnx` commit (2.6.4: `b5e84ea076bd9388c2b21624ac5126c6f99b2d48`) and update the workflow.
5. **CI.** Push; the workflow runs on `rachosol/**` branches and uploads the artifact `ovlmenu-parental-lock`. Note the `sha256sum` it prints.
6. **NS Parental Control.** Pin its libultrahand to the new commit and rebuild its overlay; the overlay uses `tsl::parentalLockActive` and `tsl::forceFullscreenLayer`, so any rename here must be mirrored there.
7. **Verify on a console.** Install the new `ovlmenu.ovl` (`/switch/.overlays/ovlmenu.ovl`) and the rebuilt NSPC, hide sys-clk and sys-patch (`config/ultrahand/overlays.ini`, `hide=true`), and confirm that the full-screen lock screen appears when the play time is over. A green build proves nothing about the lock screen.
8. **Publish through NSPC.** Attach `ovlmenu.ovl` to the NS Parental Control release and add its hash to `SHA256SUMS`.
9. **Update NSPC's README**: "Tested with" (Atmosphère, firmware, Ultrahand version) and "Linked with" (this fork's commit).
10. Update this fork's READMEs (see below): base commit, changes table, the pinned commit in Download & Install, Tested With.

## Updating the README

- The English `.github/README.md` is the source. Ten languages, like [HyperShield](https://github.com/rachosol/HyperShield): English, Spanish (`es`), Portuguese (`pt`), French (`fr`), German (`de`), Italian (`it`), Simplified Chinese (`zh-CN`), Japanese (`ja`), Korean (`ko`) and Russian (`ru`). The translations `.github/i18n/README.<code>.md` keep an identical structure (same sections, tables, code blocks and badges) and are updated **in the same commit** as the English text.
- Never translate identifiers, paths, commit ids, branch names or symbol names.
- **Adding a language**: create `.github/i18n/README.<lang>.md` from the English file and add its entry to the language switcher of **every** README (English and all translations), with the current language in `<strong>`.
- **Badges** (in this order): Platform · Upstream · Based on · Firmware · License. The static ones (base version, firmware) change only after the build has been tested on a console. This repository has no CI, so it has no Build badge.
- Never edit upstream's root `README.md`: GitHub shows `.github/README.md` instead, and leaving the root untouched keeps **Sync fork** free of conflicts.
- No credentials, tokens or private hostnames in any README.
- Check every relative link after editing: from `.github/` repository files are `../LICENSE`, `../SUB_LICENSE`, `MAINTAINING.md`; from `.github/i18n/` they are `../../LICENSE`, `../../SUB_LICENSE`, `../MAINTAINING.md`, `../README.md`. In-page anchors differ per language (`#tested-with`, `#probado-con`, `#testado-com`, …).
- **Icon:** every README (English and all translations) starts with `.github/logo.png` (cropped from upstream's `.pics/` logo) centred above the title: `logo.png` from `.github/`, `../logo.png` from `.github/i18n/`.
- Release notes, if any, are written in the same ten languages: English first, then `## Español`, `## Português`, `## Français`, `## Deutsch`, `## Italiano`, `## 简体中文`, `## 日本語`, `## 한국어` and `## Русский`, separated by `---`.
