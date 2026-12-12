<div align="center">

<img src="../logo.png" alt="Logo de libultrahand" width="96">

# libultrahand — rachosol fork

**libultrahand 2.6.4 avec la demande de verrouillage parental que NS Parental Control utilise pour afficher son écran de verrouillage en plein écran.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#testé-avec)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <strong>Français</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## À propos de ce fork

Ce fork ajoute à libtesla une **demande de verrouillage parental** afin que [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) puisse afficher un écran de verrouillage en plein écran via le menu d'Ultrahand lorsque le temps de jeu est écoulé. Il est utilisé par le [fork d'Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) et par l'overlay de NSPC.

- Tout le travail du fork se trouve sur la branche [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).
- `main` reflète upstream sans modification et est tenue à jour avec **Sync fork** de GitHub.

Pour tout le reste concernant libultrahand, consultez le [README d'upstream](https://github.com/ppkantorski/libultrahand#readme).

---

## Changements par rapport à upstream

Base : commit upstream `f407bac` (tag `v2.6.4`, la libultrahand utilisée par Ultrahand 2.6.4). La branche `rachosol/parental-lock` ajoute deux commits, tous deux dans `libtesla/include/tesla.hpp` (+49 lignes) :

| Commit | Changement |
|---|---|
| `f3fd7bf` | Demande de verrouillage parental depuis NS Parental Control |
| `ca294e0` | `#include <utility>` pour `std::exchange` (les overlays qui incluent `tesla.hpp` en premier, comme NSPC, ne compilaient pas) |

Ce que `f3fd7bf` ajoute au namespace `tsl` :

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` et `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`.
- `std::atomic<bool> parentalLockActive` — activé par l'overlay de contrôle parental tant que son écran de verrouillage est affiché.
- `bool forceFullscreenLayer` — lorsqu'il est activé, le calque couvre tout l'écran (`LayerWidth`/`LayerHeight` = taille de l'écran, position 0,0) et le framebuffer est mis à l'échelle en conséquence.
- Dans la boucle d'arrière-plan, toutes les 500 ms : si `lock.request` existe et que l'écran de verrouillage est déjà affiché, la demande est seulement supprimée. Sinon, une fois passé le seuil de fast-swap du démarrage (et, dans le menu d'Ultrahand, lorsqu'aucun interpréteur n'est en cours d'exécution et que les paramètres sont initialisés), la demande est supprimée et, si `parental_control.ovl` existe, le contexte de retour est effacé, `in_overlay` et `to_packages` sont mis à `false` dans la configuration d'Ultrahand, et l'overlay est lancé avec `--lock --direct`, comme un nouveau combo de lancement.

Tous les ajouts sont marqués par des commentaires `rachosol:`.

---

## Téléchargement et installation

C'est une bibliothèque : il n'y a rien à installer sur la console. Elle est compilée dans :

- le menu `ovlmenu.ovl` du [fork d'Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) (sous-module `lib/libultrahand`), distribué comme asset de la release de NS Parental Control [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3) ;
- l'overlay de NS Parental Control.

Les projets qui l'utilisent doivent **fixer le commit `ca294e0`** :

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## Testé avec

| Composant | Version |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (fork rachosol) | 2.6.4 + libultrahand `ca294e0` |

---

## Compiler depuis les sources

libultrahand ne se compile pas seule : le projet qui l'utilise inclut `ultrahand.mk` depuis son Makefile (par exemple `include ${TOPDIR}/lib/libultrahand/ultrahand.mk`), ce qui ajoute `common`, `libultra` et `libtesla` aux chemins des sources et des includes.

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

Pour compiler Ultrahand 2.6.4 avec ce fork, utilisez le **fork de libnx de l'auteur d'Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) au commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` (la libnx de `devkitpro/devkita64:latest` est trop ancienne, et `master` / v4.12.0 de switchbrew libnx ne correspondent pas aux noms qu'utilise Ultrahand 2.6.4). Le workflow de CI du fork d'Ultrahand, [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml), montre la compilation complète qui fonctionne. Ce dépôt n'a pas de CI propre.

---

## Rester synchronisé avec upstream

- `main` reflète upstream : mettez-la à jour avec **Sync fork** sur GitHub. Ne commitez jamais sur `main`.
- Quand Ultrahand publie une nouvelle version, rebasez ou recréez `rachosol/parental-lock` sur le commit de libultrahand que cette version fixe, en réappliquant `f3fd7bf` et `ca294e0`.
- Fixez ensuite le nouveau commit dans le fork d'Ultrahand-Overlay et dans NS Parental Control, et mettez à jour les références de NSPC (« Tested with », « Linked with »).

La procédure complète se trouve dans [MAINTAINING.md](../MAINTAINING.md).

---

## Auteur et licence

Fork maintenu par **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Projet original de [ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand).

Sous licence [GPLv2](../../LICENSE), comme upstream ; la bibliothèque `libultra` est sous [CC-BY-4.0](../../SUB_LICENSE).
