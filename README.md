# Buzz (Intel Mac fork)

**Upstream (original project):** https://github.com/chidiwilliams/buzz

Fork of [chidiwilliams/buzz](https://github.com/chidiwilliams/buzz) — same app, **Buzz**.
This fork is distributed under **GPL-3.0-or-later** (see [License](#license)).

**Goal:** keep the *current* Buzz working on **Intel (x86_64) Macs** and ship a
ready-to-run **`.dmg`** on [Releases](https://github.com/webgkv/buzz/releases)
(no conda/pixi for end users).

Upstream no longer supports Intel Macs (last Intel-capable release: **1.4.5**).
This fork restores that platform on the modern codebase.

[![Upstream](https://img.shields.io/badge/upstream-chidiwilliams%2Fbuzz-blue)](https://github.com/chidiwilliams/buzz)
[![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
[![CI](https://github.com/webgkv/buzz/actions/workflows/ci.yml/badge.svg)](https://github.com/webgkv/buzz/actions/workflows/ci.yml)

![Buzz](https://raw.githubusercontent.com/chidiwilliams/buzz/refs/heads/main/buzz/assets/buzz-banner.jpg)

## Download

| Platform | Get it from |
|---|---|
| **Intel Mac** | **[This fork’s Releases](https://github.com/webgkv/buzz/releases)** (`.dmg`) |
| Apple Silicon / Windows / Linux | [Upstream Buzz](https://github.com/chidiwilliams/buzz) (or build from this source) |

Until the first Intel build is published here, use source (below) or upstream **1.4.5**.

## Why this fork exists

Modern Buzz needs a recent `torch`. PyPI has no Intel-macOS wheels for those
versions. We build with **conda-forge torch** (via pixi) and bundle everything
into the app so users just install the `.dmg`.

Also included: OpenMP fix so **Faster Whisper** works with torch on Intel Mac
without manual environment variables.

## Source tree: Windows & Linux

We **keep** full Windows and Linux support in the source tree (same as upstream).

- Useful if you want to build/run from *this* fork’s patches on those OSes
- Makes merging upstream updates straightforward
- Our **published binaries** prioritize Intel Mac; Win/Linux installers remain upstream’s job unless we add them later

## Features

Unchanged from upstream Buzz: file/YouTube transcription, live mic, multiple
Whisper backends, exports (TXT/SRT/VTT), viewer, folder watch, CLI, plugins.

Docs: [upstream documentation](https://chidiwilliams.github.io/buzz/).

## Build & run (Intel Mac, developers)

```bash
git clone --recursive https://github.com/webgkv/buzz.git
cd buzz
# install pixi (https://pixi.sh) and uv if needed
pixi install
pixi run sync
pixi run make buzz/whisper_cpp
pixi run buzz
```

Unsigned `.dmg`:

```bash
pixi run bundle-unsigned   # → dist/
```

More detail: [CONTRIBUTING.md](CONTRIBUTING.md) → **Intel Mac**.

Other platforms from source: use upstream CONTRIBUTING steps against this repo.

## Upstream

- **Original repository:** [https://github.com/chidiwilliams/buzz](https://github.com/chidiwilliams/buzz)
- **Documentation:** [https://chidiwilliams.github.io/buzz/](https://chidiwilliams.github.io/buzz/)
- We track upstream and maintain the Intel packaging path

## License

This fork is licensed under the **[GNU GPL v3 or later](LICENSE)**.

Original Buzz code by Chidi Williams was released under the **[MIT License](LICENSE.MIT)**;
that notice is retained as required. See [NOTICE](NOTICE) for how the licenses relate.
