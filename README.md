<div align="center">

<img src="docs/banner.svg" alt="venule — Clone edges drawn as an SVG grid." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-f472b6?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-f472b6?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-f472b6?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-f472b6?style=flat-square)](https://novaterraventures.digital/venule/)

**Clone edges drawn as an SVG grid.**

Site: https://novaterraventures.digital/venule/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

Scans Blood source for `.clone()` bindings, turns each into an owner to clone edge, and renders an SVG.

![venule running in a terminal](docs/screenshot.png)

## What it does

- `edges()` reads `let b = a.clone()` lines and returns `a -> b` edges.
- `svg()` lays the edges out as boxes on a 560x320 canvas.
- With an output path, `main()` writes the SVG and reports the edge count.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build
```

## Usage

```sh
$ ./blood_ownership_graph own.blood edges.svg
wrote edges.svg (2 edges)
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=2 executed=0 passed=2 failed=0 skipped=0 refused=0 cached=2`

## Originality

The first Blood tool that turns clone bindings into a shareable SVG graph.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Package manifest |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/venule/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
