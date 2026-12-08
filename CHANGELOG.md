# Changelog

All notable changes to KuroCat are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Versioning note** — every user-visible change bumps the patch version, even a
> one-line constant tweak. This guarantees two builds with different behavior never
> share a version number (see the v5.3.3/v5.3.4 confusion this rule was created to prevent).

## [Unreleased]

### Engineering
- Added `.editorconfig`, `.gitattributes` (line-ending normalization — the repo is now
  byte-identical on Windows and Unix), `.nvmrc`, `rust-toolchain.toml`, `clippy.toml`.
- Added `.github/workflows/ci.yml`: type-check + `cargo fmt --check` + `cargo clippy` +
  `cargo test` on every push/PR. Previously only a release workflow existed, so a broken
  commit could reach a tag.
- Added `CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`.
- Extended `.gitignore` (secrets, editor files, local build scratch, PDBs).

---

## [5.4.0] — 2026-12-08

### Changed
- **Performance: 30 FPS active render cap** in both the 2D and 3D engines. Previously the
  pet rendered on every display refresh (60–144 FPS); anything above ~30 FPS at pet scale
  is imperceptible but proportionally burns WebView2/Chromium GPU and compositor time.
- **Idle pacing fixed.** Global mouse-move and cursor events were calling `wake()` on
  every move, which kept the render loop pinned at full frame rate even while the pet was
  idle. They now only nudge a throttled idle frame (≥200 ms) and never promote to the
  active loop unless the pointer actually hovers the pet. Eye/face-follow springs were
  excluded from the "active animation" test for the same reason.
- **Software-GPU downgrade.** The 3D engine detects SwiftShader/WARP/basic-render via
  `WEBGL_debug_renderer_info` and, when present, clamps DPR to 1, disables MSAA, and
  relaxes idle intervals (~100 ms awake, ~165 ms asleep). Hardware GPUs keep DPR ≤1.5.
- `antialias: false` on the WebGL context; `transparent` window preserved.

### Note
- The dominant cost is the WebView2/Chromium process tree itself, not the cat's JS loop.
  These changes cut render work and idle churn; they cannot yield a literal 100× drop in
  process memory/CPU without replacing the webview runtime with a native renderer.

---

## [5.3.8] — 2026-12-03

### Fixed
- **Autostart never actually started the app.** The persisted `autostart: true` in
  `settings.json` was out of sync with the registry: `HKCU\...\CurrentVersion\Run` had no
  `KuroCat` entry. The old `update_settings` only wrote the registry when the flag
  *changed*, so once the entry was removed (cleaner, uninstall/reinstall) it was never
  recreated — a permanent, silent failure.
  - New `windows_autostart_registered()` reads the **real** registry state and validates
    the entry points at the current executable (detects stale entries from an old install dir).
  - Startup now **reconciles** the two: settings file is the source of truth for intent,
    the registry is the mechanism. Intent on + entry missing → write; intent off + entry
    present → remove.
  - `update_settings` now writes the registry unconditionally (idempotent) instead of
    only on change.

### Added
- **Single-instance guard** (Windows named mutex `Local\KuroCatPet_<USERNAME>`). With
  autostart enabled, launching at logon while a copy was already running produced two cats
  and two MCP servers fighting over the same port. The self-update relaunch
  (`--wait-pid` / `--cleanup-old-exe`) is explicitly exempt.

---

## [5.3.7] — 2026-11-30

### Changed
- Slingshot (double-click + drag) speed **−15%**: `SLINGSHOT_POWER_MULTIPLIER`
  `1.3 → 1.105`. The plain drag-throw is unchanged.

---

## [5.3.6] — 2026-11-30

### Added
- `SLINGSHOT_POWER_MULTIPLIER = 1.3` — the slingshot gets its own power multiplier,
  applied to the launch vector **before** the shared `soft_clamp` so the boost is not
  eaten by the speed cap. Decoupled from the drag-throw so each can be tuned independently.

### Fixed
- Delivered the v5.3.5 fixes (+40% launch power, mid-air left-click catch) that had been
  stuck behind a disabled GitHub Actions runner and were never installed.

---

## [5.3.5] — 2026-11-30

### Added
- **Mid-air catch**: a fresh left-click over the pet during flight stops it dead, matching
  the reference "蓝鲸桌宠" behavior. The flight window is kept click-through-OFF via a
  shared `ballistic: Arc<AtomicBool>`; edge detection (was-up → now-down) prevents the
  release that *started* the throw from instantly re-catching the pet.

### Changed
- Launch power **+40%**: `MAX_SPEED` 3000 → 4200, `SLINGSHOT_LAUNCH_FACTOR` 9.0 → 12.6.
  Gravity is unchanged, so a stronger launch carries the pet further along the same arc.

---

## [5.3.4] — 2026-11-30

### Changed
- **Ballistic physics ported from the reference implementation.** The old friction-only
  model had no gravity — the pet glided horizontally and bled speed uniformly, never arcing
  to the taskbar or bouncing. Replaced with a gravity throw-body:
  `GRAVITY = 1400`, per-axis `RESTITUTION = 0.68`, ground-only `GROUND_FRICTION = 2.5`,
  `WALL_STOP_VX` / `BOUNCE_STOP_VY` thresholds, and a "slow **and** on the floor" rest
  condition.
- `soft_clamp(speed, cap)` replaces hard speed caps — a hard pull eases toward the limit
  instead of clipping, so the launch never feels like it hit a ceiling.

---

## [5.3.3] — 2026-11-29

### Fixed
- Softened ballistic friction so a throw actually carries instead of dying immediately.

## [5.3.2] — 2026-11-29

### Added
- File logger for the throw/slingshot gesture pipeline (`kurocat_gesture.log`) to make
  launch velocity and bounds observable.

## [5.3.1] — 2026-11-27

### Fixed
- Throw and slingshot gestures now actually trigger (previously the native drag path
  swallowed the double-click's second press).

## [5.3.0] — 2026-11-27

### Added
- Throw-on-release inertia and double-click slingshot launch physics.

## [5.2.2] — 2026-11-27

### Fixed
- Draw the BigFish aura outside the body clip so it blooms beyond the silhouette.

## [5.2.1] — 2026-11-25

### Added
- Stronger BigFish body glow.

## [5.2.0] — 2026-11-25

### Added
- Ocean-blue breathing glow behind the BigFish body.

## [5.1.0] — 2026-11-10

### Added
- 4×–8.7× GPU/CPU performance overhaul.
- Two-tab settings menu.
- Domestic fast-updater pill.
- `clickThroughLocked` now persists across restarts (Issue #41).

## [5.0.2] — 2026-10-22

### Fixed
- macOS universal ad-hoc signing.
- Sleep GPU idle — the 2D and 3D pet now drop frames when asleep.

## [5.0.1] — 2026-10-20

### Fixed
- macOS: sign PKCS#12 directly via SHA256-pinned rcodesign + csreq, eliminating CI hangs
  caused by Keychain/SecurityAgent.

---

[Unreleased]: https://github.com/aaa806354263/kurocat/compare/v5.4.0...HEAD
[5.4.0]: https://github.com/aaa806354263/kurocat/compare/v5.3.8...v5.4.0
[5.3.8]: https://github.com/aaa806354263/kurocat/compare/v5.3.7...v5.3.8
[5.3.7]: https://github.com/aaa806354263/kurocat/compare/v5.3.6...v5.3.7
[5.3.6]: https://github.com/aaa806354263/kurocat/compare/v5.3.5...v5.3.6
[5.3.5]: https://github.com/aaa806354263/kurocat/compare/v5.3.4...v5.3.5
[5.3.4]: https://github.com/aaa806354263/kurocat/compare/v5.3.3...v5.3.4
[5.3.3]: https://github.com/aaa806354263/kurocat/compare/v5.3.2...v5.3.3
[5.3.2]: https://github.com/aaa806354263/kurocat/compare/v5.3.1...v5.3.2
[5.3.1]: https://github.com/aaa806354263/kurocat/compare/v5.3.0...v5.3.1
[5.3.0]: https://github.com/aaa806354263/kurocat/compare/v5.2.2...v5.3.0
[5.2.2]: https://github.com/aaa806354263/kurocat/compare/v5.2.1...v5.2.2
[5.2.1]: https://github.com/aaa806354263/kurocat/compare/v5.2.0...v5.2.1
[5.2.0]: https://github.com/aaa806354263/kurocat/compare/v5.1.0...v5.2.0
[5.1.0]: https://github.com/aaa806354263/kurocat/compare/v5.0.2...v5.1.0
[5.0.2]: https://github.com/aaa806354263/kurocat/compare/v5.0.1...v5.0.2
[5.0.1]: https://github.com/aaa806354263/kurocat/releases/tag/v5.0.1
