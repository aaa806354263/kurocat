# Contributing to KuroCat

Thanks for helping out. This file covers the parts that aren't obvious from the code.

## Prerequisites

| Tool | Version | Notes |
|:--|:--|:--|
| Node.js | 22 (`.nvmrc`) | `nvm use` picks it up |
| Rust | stable (`rust-toolchain.toml`) | needs `rustfmt` + `clippy` components |
| Tauri prerequisites | see [Tauri docs](https://tauri.app/start/prerequisites/) | WebView2 on Windows |

## Getting started

```bash
npm ci
npm run tauri:dev        # hot-reload dev build
```

## Before you open a PR

Run the same gates CI runs — `.github/workflows/ci.yml`:

```bash
npm run build                       # tsc type-check + vite bundle
cd src-tauri
cargo fmt --all -- --check          # formatting
cargo clippy --all-targets -- -D warnings
cargo test
```

## Versioning — read this before changing behavior

**Every user-visible change bumps the patch version**, even a one-line constant tweak.
Bump all three together or they will drift:

- `package.json`
- `src-tauri/tauri.conf.json`
- `src-tauri/Cargo.toml`

> Why this is strict: v5.3.3 shipped two different builds under one number. A fix was
> released as "5.3.3", the user already had a different 5.3.3, and the symptom looked
> like "the fix doesn't work". Version numbers must uniquely identify behavior.

Add a `CHANGELOG.md` entry under `## [Unreleased]` describing the change and its reason.

## Code style

- `.editorconfig` and `.gitattributes` are authoritative. **The repo stores LF**; let Git
  normalize. Do not commit CRLF — a mixed tree produces whole-file phantom diffs.
- Rust: `cargo fmt` defaults, 4-space indent. `unsafe` is allowed (this project does raw
  Win32 work) but each block should say *why* it's safe.
- TypeScript: `strict` is on. `noUnusedLocals` / `noUnusedParameters` are intentionally
  **off** — don't re-enable them without discussion.
- Comments explain **why**, not what. If a constant has a tuning history (see the
  `SLINGSHOT_POWER_MULTIPLIER` block), keep that history — it's how future changes avoid
  re-litigating settled decisions.

## Platform-specific code

Changes under `#[cfg(windows)]` only compile on the Windows CI job. **A green macOS or
Linux job does not prove Windows code compiles** — always check the Windows job result
after touching Windows-only code. (This bit us once: a deleted constant broke only the
Windows build, and the other jobs were green.)

## Building a release

CI builds on tag push:

```bash
git tag v5.x.y && git push origin v5.x.y
```

For a local build without GitHub Actions, see [docs/ENGINEERING.md](docs/ENGINEERING.md).

## Commit messages

Conventional Commits, with the version in the subject when applicable:

```
fix(autostart): self-heal registry entry + single-instance guard (v5.3.8)
```

Explain the **root cause** in the body, not just the change. Several of this project's
bugs were "fix applied but never delivered" or "config says on, mechanism says off" —
the body is where that context survives.

## Reporting bugs

Include:
- OS + version, KuroCat version (right-click pet → About).
- `kurocat_gesture.log` for throw/slingshot issues — it records launch velocity and bounds.
- Steps to reproduce.

Security issues: see [SECURITY.md](SECURITY.md), **not** a public issue.
