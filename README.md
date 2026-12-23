<p align="center">
  <a href="https://mithraeums.github.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-mithraeum-night.png"/>
      <img src="assets/banner-mithraeum.png" alt="Mithraeum: tools for the inner chamber" width="100%"/>
    </picture>
  </a>
</p>

<p align="center">
  <em>Tools for the inner chamber. Quiet software for people who write code by hand.</em>
</p>

<p align="center">
  <a href="https://mithraeums.github.io"><img src="https://img.shields.io/badge/site-mithraeums.github.io-ece7da?style=flat-square&labelColor=14130f" alt="site"/></a>
  <a href="https://github.com/mithraeums"><img src="https://img.shields.io/badge/org-github.com%2Fmithraeums-ece7da?style=flat-square&labelColor=14130f" alt="org"/></a>
  <img src="https://img.shields.io/badge/license-GPL--3.0-ece7da?style=flat-square&labelColor=14130f" alt="GPL-3.0"/>
  <img src="https://img.shields.io/badge/year-MMXXVI-ece7da?style=flat-square&labelColor=14130f" alt="MMXXVI"/>
</p>

<br>

<p align="center"><sub><b>—— I ——</b></sub></p>

## Suite

<table>
  <tr>
    <td width="40" align="center"><sub><b>I</b></sub></td>
    <td width="200"><b><a href="https://github.com/mithraeums/hako-edit">hako-edit</a></b><br/><sub>箱 · the box · <code>hake</code></sub></td>
    <td>Modal text editor in a single C file: vim's keys, or emacs' or nano's. 20 themes, a runner pane for the compile/fix loop, and <code>ctrl-]</code> opens the agent beside your code.</td>
    <td align="right"><sub><a href="https://github.com/mithraeums/hako-edit/releases"><img src="https://img.shields.io/github/v/tag/mithraeums/hako-edit?sort=semver&style=flat-square&label=&color=ece7da" alt="latest hako-edit tag"/></a></sub></td>
  </tr>
  <tr>
    <td align="center"><sub><b>II</b></sub></td>
    <td><b><a href="https://github.com/mithraeums/hako-code">hako-code</a></b><br/><sub>箱 · the agent · <code>hako</code></sub></td>
    <td>Standalone terminal AI agent. Same C99 stack. Local hako models, or 14 cloud providers when you want them; sessions, skills, MCP, sha-verified self-update, and <code>:remote on</code> to pick it up from your phone.</td>
    <td align="right"><sub><a href="https://github.com/mithraeums/hako-code/releases"><img src="https://img.shields.io/github/v/tag/mithraeums/hako-code?sort=semver&style=flat-square&label=&color=ece7da" alt="latest hako-code tag"/></a></sub></td>
  </tr>
  <tr>
    <td align="center"><sub><b>III</b></sub></td>
    <td><b><a href="https://github.com/mithraeums/hako">hako</a></b><br/><sub>箱 · the engine · <code>hakm</code></sub></td>
    <td>A C inference engine written from scratch: own loader, quantizer, kernels and tokenizer. Runs <code>hako-sho</code> (3B) and <code>hako-koi</code> (7B) from <a href="https://huggingface.co/mithraeum">Hugging Face</a>, Qwen3 and Qwen3.5.</td>
    <td align="right"><sub><a href="https://github.com/mithraeums/hako/releases"><img src="https://img.shields.io/github/v/tag/mithraeums/hako?sort=semver&style=flat-square&label=&color=ece7da" alt="latest hako tag"/></a></sub></td>
  </tr>
  <tr>
    <td align="center"><sub><b>IV</b></sub></td>
    <td><b><a href="https://github.com/mithraeums/hako-studio">hako-studio</a></b><br/><sub>箱 · in a browser · <a href="https://hako.mithraeum.studio">hako.mithraeum.studio</a></sub></td>
    <td>The same agent, compiled to WebAssembly, in a tab. Static page, no backend; also served by <code>hako --serve</code>.</td>
    <td align="right"><sub><a href="https://github.com/mithraeums/hako-studio/releases"><img src="https://img.shields.io/github/v/tag/mithraeums/hako-studio?sort=semver&style=flat-square&label=&color=ece7da" alt="latest hako-studio tag"/></a></sub></td>
  </tr>
  <tr>
    <td align="center"><sub><b>V</b></sub></td>
    <td><b><a href="https://github.com/mithraeums/skills">skills</a></b><br/><sub>箱 · behaviors</sub></td>
    <td>Markdown skills in the open <a href="https://agentskills.io">Agent Skills</a> format, for the whole suite and any agent that reads them. PR-driven catalog.</td>
    <td align="right"><sub>pre-1.0</sub></td>
  </tr>
  <tr>
    <td align="center"><sub><b>VI</b></sub></td>
    <td><b><a href="https://github.com/mithraeums/spelaeum">spelaeum</a></b><br/><sub>one model, many machines · <a href="https://spelaeum.mithraeum.studio">spelaeum.mithraeum.studio</a></sub></td>
    <td>One open model, trained in rounds by whoever shows up. A browser tab is enough to join. Beside the suite, not part of it.</td>
    <td align="right"><sub><a href="https://github.com/mithraeums/spelaeum/tags"><img src="https://img.shields.io/github/v/tag/mithraeums/spelaeum?sort=semver&style=flat-square&label=&color=ece7da" alt="latest spelaeum tag"/></a></sub></td>
  </tr>
</table>

<p align="center"><sub><b>—— II ——</b></sub></p>

## Install

### hako · the agent

```sh
curl -fsSL https://mithraeums.github.io/hako.sh | sh
```

### hake · the editor

```sh
curl -fsSL https://mithraeums.github.io/hake.sh | sh
```

### hakm · the engine: native C, no ollama, no llama.cpp

```sh
curl -fsSL https://mithraeums.github.io/hakm.sh | sh
hakm pull hako-sho        # 3B weights from huggingface.co/mithraeum
```

### all three

```sh
curl -fsSL https://mithraeums.github.io/install.sh | sh
```

### Windows, Homebrew, Nix

```powershell
irm https://mithraeums.github.io/hako.ps1 | iex      # also hake.ps1, hakm.ps1
```

```sh
brew install mithraeums/tap/hako mithraeums/tap/hake mithraeums/tap/hakm
nix profile install github:mithraeums/hako-code github:mithraeums/hako-edit
```

Where there is no release binary (iSh is 32-bit x86) each installer builds from source.

<p align="center">
  <sub><b>macOS</b> universal2 &nbsp;·&nbsp; <b>Linux</b> x86_64 / arm64 &nbsp;·&nbsp; <b>FreeBSD</b> x86_64 &nbsp;·&nbsp; <b>Windows</b> x86_64 &nbsp;·&nbsp; <b>iSh</b> (source build)</sub>
</p>

<p align="center"><sub><b>—— III ——</b></sub></p>

## Motive

<table>
  <tr>
    <td width="33%" valign="top"><b>I · Local first.</b><br/><sub>Your text, your keys, your weights. No telemetry. No silent network. The cursor is a private place.</sub></td>
    <td width="33%" valign="top"><b>II · Single binary.</b><br/><sub>One file. One C source. No JavaScript runtime to swallow your editor. The tool fits in a head.</sub></td>
    <td width="33%" valign="top"><b>III · Bring your own model.</b><br/><sub>Any model. Any provider. Any prompt. The agent is a peer at your terminal, not a stranger in the cloud.</sub></td>
  </tr>
</table>

<p align="center"><sub><b>—— IV ——</b></sub></p>

## Site

`index.html` is the whole interactive site, one hand-written static file: inline CSS, inline vanilla JS, **no build step, no framework, no third-party script or font, no tracker** (its three fonts are in `assets/fonts/`). It's a pane-switcher: a home pane, and nav tabs that slide between Suite / Install / Skills / Releases / Spelaeum.

**One source of truth.** A single `MITH` object at the top of `index.html` holds every version, repo URL, the product copy, releases, and skills. Everything dynamic renders from it: bump a version *there*, once. The badges in this README read the repos' own tags, so they need no edit either.

**Plain mirror.** `html/index.html` is a **generated**, JavaScript-free mirror for emacs `eww`, lynx/w3m, screen readers, and offline reading, live at [`/html`](https://mithraeums.github.io/html). Do **not** hand-edit it:

```sh
node tools/build-mirror.mjs    # reads MITH out of index.html, rewrites html/index.html
```

`.github/workflows/mirror.yml` runs this on every push that touches `index.html`, so the mirror can't go stale. Custom domain `mithraeum.studio` points at this same Pages site, so `/html` is served on both.

`install.sh` is the suite installer (a menu, or `--all` / `--hako` / `--hake` / `--hakm`), and `uninstall.sh` its reverse. `hake.sh` / `hako.sh` / `hakm.sh` are one-line proxies to each repo's own `install.sh`, so a short URL never goes stale. The banners in `assets/`, one for light and one for dark, are what every project README shows.

<p align="center"><sub><a href="LICENSE">— SEE LICENSE —</a> &nbsp;·&nbsp; GPL-3.0 &nbsp;·&nbsp; copyleft</sub></p>

<p align="center"><sub><em>— deus sol invictus mithras —</em></sub></p>
