<div align="center">

<img src="../logo.png" alt="libultrahand logo" width="96">

# libultrahand — rachosol fork

**libultrahand 2.6.4 com a solicitação de bloqueio parental que o NS Parental Control usa para exibir sua tela de bloqueio em tela cheia.**

[![Platform](https://img.shields.io/badge/Platform-Nintendo%20Switch-E60012?style=for-the-badge&logo=nintendoswitch&logoColor=white)](https://www.nintendo.com/switch/)
[![Upstream](https://img.shields.io/badge/Upstream-ppkantorski%2Flibultrahand-181717?style=for-the-badge&logo=github)](https://github.com/ppkantorski/libultrahand)
[![Based on](https://img.shields.io/badge/Based%20on-v2.6.4-blue?style=for-the-badge)](https://github.com/ppkantorski/libultrahand/tree/v2.6.4)
[![Firmware](https://img.shields.io/badge/Firmware-21.1.0-brightgreen?style=for-the-badge)](#testado-com)
[![License](https://img.shields.io/badge/License-GPL--2.0-189c11?style=for-the-badge)](../../LICENSE)

<p><a href="../README.md">English</a> · <a href="README.es.md">Español</a> · <strong>Português</strong> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.ru.md">Русский</a></p>

</div>

---

## Sobre este fork

Este fork adiciona à libtesla uma **solicitação de bloqueio parental** para que o [NS Parental Control](https://github.com/rachosol/NSParentalControl) (NSPC) possa exibir uma tela de bloqueio em tela cheia por meio do menu do Ultrahand quando o tempo de jogo acaba. Ele é usado pelo [fork do Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) e pelo overlay do NSPC.

- Todo o trabalho do fork fica no branch [`rachosol/parental-lock`](https://github.com/rachosol/libultrahand/tree/rachosol/parental-lock).
- `main` espelha o upstream sem alterações e é mantido em dia com o **Sync fork** do GitHub.

Para todo o resto sobre a libultrahand, consulte o [README do upstream](https://github.com/ppkantorski/libultrahand#readme).

---

## Alterações em relação ao upstream

Base: commit do upstream `f407bac` (tag `v2.6.4`, a libultrahand usada pelo Ultrahand 2.6.4). O branch `rachosol/parental-lock` adiciona dois commits, ambos em `libtesla/include/tesla.hpp` (+49 linhas):

| Commit | Alteração |
|---|---|
| `f3fd7bf` | Solicitação de bloqueio parental do NS Parental Control |
| `ca294e0` | `#include <utility>` para `std::exchange` (overlays que incluem `tesla.hpp` primeiro, como o NSPC, não compilavam) |

O que `f3fd7bf` adiciona ao namespace `tsl`:

- `PARENTAL_LOCK_REQUEST_PATH` = `sdmc:/config/parental_control/lock.request` e `PARENTAL_LOCK_OVERLAY_PATH` = `sdmc:/switch/.overlays/parental_control.ovl`.
- `std::atomic<bool> parentalLockActive` — ativado pelo overlay de controle parental enquanto sua tela de bloqueio é exibida.
- `bool forceFullscreenLayer` — quando ativo, a camada cobre a tela inteira (`LayerWidth`/`LayerHeight` = tamanho da tela, posição 0,0) e o framebuffer é escalado para ela.
- No loop de segundo plano, a cada 500 ms: se `lock.request` existe e a tela de bloqueio já está sendo exibida, a solicitação é apenas apagada. Caso contrário, depois de passado o limite de fast-swap da inicialização (e, no menu do Ultrahand, quando nenhum interpretador está em execução e as configurações estão inicializadas), a solicitação é apagada e, se `parental_control.ovl` existe, o contexto de retorno é limpo, `in_overlay` e `to_packages` são definidos como `false` na configuração do Ultrahand e o overlay é aberto com `--lock --direct`, como um novo combo de abertura.

Todas as adições estão marcadas com comentários `rachosol:`.

---

## Download e instalação

É uma biblioteca: não há nada para instalar no console. Ela é compilada dentro de:

- o menu `ovlmenu.ovl` do [fork do Ultrahand-Overlay](https://github.com/rachosol/Ultrahand-Overlay/tree/rachosol/parental-lock) (submódulo `lib/libultrahand`), distribuído como asset da release do NS Parental Control [v2.6.1-rs3](https://github.com/rachosol/NSParentalControl/releases/tag/v2.6.1-rs3);
- o overlay do NS Parental Control.

Projetos que a utilizam devem **fixar o commit `ca294e0`**:

```sh
git submodule add https://github.com/rachosol/libultrahand lib/libultrahand
git -C lib/libultrahand checkout ca294e0
```

---

## Testado com

| Componente | Versão |
|---|---|
| Atmosphère | 1.10.1 |
| Firmware | 21.1.0 (emuMMC) |
| NS Parental Control | 2.6.1-rs3 |
| Ultrahand (fork rachosol) | 2.6.4 + libultrahand `ca294e0` |

---

## Compilar a partir do código-fonte

A libultrahand não é compilada sozinha: o projeto que a usa inclui `ultrahand.mk` no seu Makefile (por exemplo `include ${TOPDIR}/lib/libultrahand/ultrahand.mk`), o que adiciona `common`, `libultra` e `libtesla` aos caminhos de fontes e includes.

```sh
git clone -b rachosol/parental-lock https://github.com/rachosol/libultrahand.git
```

Para compilar o Ultrahand 2.6.4 com este fork, use o **fork da libnx do autor do Ultrahand**, [`ppkantorski/libnx`](https://github.com/ppkantorski/libnx) no commit `b5e84ea076bd9388c2b21624ac5126c6f99b2d48` (a libnx de `devkitpro/devkita64:latest` é antiga demais, e o `master` / v4.12.0 da switchbrew libnx não correspondem aos nomes que o Ultrahand 2.6.4 usa). O workflow de CI do fork do Ultrahand, [`build-parental-lock.yml`](https://github.com/rachosol/Ultrahand-Overlay/blob/rachosol/parental-lock/.github/workflows/build-parental-lock.yml), mostra a compilação completa que funciona. Este repositório não tem CI própria.

---

## Mantendo-se em dia com o upstream

- `main` espelha o upstream: atualize-o com o **Sync fork** no GitHub. Nunca faça commits em `main`.
- Quando o Ultrahand publicar uma nova versão, faça rebase de `rachosol/parental-lock` sobre o commit da libultrahand fixado por essa versão, ou recrie-o, reaplicando `f3fd7bf` e `ca294e0`.
- Depois fixe o novo commit no fork do Ultrahand-Overlay e no NS Parental Control, e atualize as referências do NSPC ("Tested with", "Linked with").

O procedimento completo está em [MAINTAINING.md](../MAINTAINING.md).

---

## Autor e licença

Fork mantido por **Ramiro Choperena** — [github.com/rachosol](https://github.com/rachosol)

Projeto original de [ppkantorski](https://github.com/ppkantorski) — [libultrahand](https://github.com/ppkantorski/libultrahand).

Licenciado sob a [GPLv2](../../LICENSE), como o upstream; a biblioteca `libultra` está sob [CC-BY-4.0](../../SUB_LICENSE).
