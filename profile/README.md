<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-cmath/brand/main/social/go-ruby-cmath.png" alt="go-ruby-cmath" width="640"></p>

<h1 align="center">go-ruby-cmath</h1>
<p align="center"><strong>Ruby's <code>CMath</code> in pure Go — complex-aware sqrt / exp / log / trig, MRI-compatible, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-cmath.github.io">Website</a> ·
  📚 <a href="https://go-ruby-cmath.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-cmath.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-cmath/cmath/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-cmath is a pure-Go (no cgo) reimplementation of Ruby's **`CMath`** standard library — the complex-aware trigonometric and transcendental functions of MRI 4.0.5's `cmath` gem. CMath accepts real *or* complex arguments and returns a **real** result when the input lies on the real branch of the function and a **complex** result otherwise, so `CMath.sqrt(4)` is `2.0` while `CMath.sqrt(-4)` is `(0+2i)`. This library reproduces that exact real-vs-complex decision and MRI's principal branch cuts and float formulas — **without any Ruby runtime** — over a small explicit `Number` value model (the Go analogue of Ruby's `Float`-or-`Complex`). It is a CMath backend for [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby), a standalone sibling of go-ruby-regexp, go-ruby-marshal and go-ruby-yaml — differential-tested against MRI, 100% coverage, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**cmath**](https://github.com/go-ruby-cmath/cmath) | the library: Ruby's CMath in pure Go |
| [**docs**](https://github.com/go-ruby-cmath/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-cmath.github.io/docs/) |
| [**go-ruby-cmath.github.io**](https://github.com/go-ruby-cmath/go-ruby-cmath.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-cmath/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **Extracted from rbgo, reusable by anyone.** A standalone library; `rbgo` binds
  it as a native module, the same pattern as go-ruby-regexp and go-ruby-yaml.
- **MRI byte-exact.** The real-vs-complex shape and the float components match
  reference Ruby, validated by a differential oracle against `ruby -rcmath`.
- **Same expressions as the gem.** Outside the real branch each function uses the
  same closed-form expression CMath's Ruby source uses — `Asin` from this
  package's own `Log` and `Sqrt`, exactly as `CMath.asin` is — so the branch cuts
  agree.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI byte-exact.** Every function mirrors the same-named method of
Ruby's `CMath`: **`Sqrt`, `Cbrt`, `Exp`, `Log` (optional base), `Log2`, `Log10`**;
**`Sin` / `Cos` / `Tan`**, **`Sinh` / `Cosh` / `Tanh`**, and the inverses
**`Asin` / `Acos` / `Atan` / `Atan2` / `Asinh` / `Acosh` / `Atanh`** — taking and
returning the `Number` real-or-complex value model. Validated by a **differential
oracle** against the system `ruby -rcmath` over a broad real / negative /
out-of-domain / complex corpus, at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x) and three operating systems (Linux, macOS, Windows). It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
