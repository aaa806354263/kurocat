# Security Policy

## Supported versions

Only the latest released version receives security fixes. KuroCat is a desktop pet —
please keep it updated.

| Version | Supported |
|:--|:--|
| 5.3.x | ✅ |
| < 5.3 | ❌ |

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

Use GitHub's private vulnerability reporting:
[Report a vulnerability](https://github.com/aaa806354263/kurocat/security/advisories/new)

If that is unavailable, open an issue titled `SECURITY:` with **no technical details**
and ask for a private channel.

Please include:
- What an attacker can achieve, and what access they need first.
- Reproduction steps or a proof of concept.
- Affected version and platform.

**Response targets**: acknowledgement within 72 hours, assessment within 7 days.
We will credit you in the release notes unless you prefer otherwise.

## Threat model

KuroCat runs as a normal-user desktop app. Understanding what it deliberately does
helps judge what counts as a vulnerability.

### Local
- **Global keyboard hook** — reads key events to animate the pet. Key *content* is only
  used for on-screen rendering and is not persisted or transmitted. The privacy guard
  (detect password fields) is documented in the README.
- **Click-through / always-on-top window** — a transparent overlay window. It does not
  capture input when click-through is enabled.
- **Autostart** — writes `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\KuroCat`
  (current user only, no admin rights). Startup self-heal reconciles this entry with the
  saved setting; it never writes outside HKCU.
- **Single-instance mutex** — `Local\KuroCatPet_<USERNAME>`, per-user, no cross-user impact.

### Network
- **Update check** — fetches release metadata from GitHub. No telemetry, no analytics.
- **Local MCP server** — `127.0.0.1:27420` (stdio and Streamable HTTP), loopback only.
  It lets an AI client create cat skins. **It must never bind a non-loopback interface.**
  A change that does so is a vulnerability — report it.
- **OBS overlay server** — `127.0.0.1:27421`, loopback only, same rule.

### Secrets
No API keys or credentials are required or stored. If you find a hardcoded secret in the
repository, treat it as a vulnerability and report it.

## Hardening notes for contributors

- Never widen a loopback-only listener to `0.0.0.0`.
- Anything writing to the registry must stay under `HKCU` and be reversible.
- `unsafe` blocks need a comment justifying the invariant.
- When adding a new IPC command, consider whether it should be callable at all — the
  webview is the only expected caller.
