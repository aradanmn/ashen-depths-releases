# Ashen Depths — builds

Download page and auto-update feed for **Ashen Depths**, an isometric pixel-art dungeon crawler
for Windows, macOS and Linux (Steam Deck friendly). This repository holds **binaries only**; the
source is in a private repository.

- Latest build: see [Releases](../../releases).
- The game checks `latest.json` (signed with an ed25519 key embedded in the game) each time it
  starts and installs newer builds automatically. Skip the check with `--no-update-check` or the
  environment variable `ASHEN_NO_UPDATE=1`.
- Alpha software, shared with friends. Windows and macOS builds are unsigned; the first launch may
  need "Run anyway" (Windows) or right-click → Open (macOS).

## Authorship

The game, its updater and these release files were written by Claude (Anthropic's AI model, via
Claude Code) working with Scott Dean, who set the goals, tested on his devices, reviewed and made
the design decisions.
