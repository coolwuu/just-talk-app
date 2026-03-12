<p align="center">
  <img src="assets/logo.png" alt="Just Talk" width="128" />
</p>

# Just Talk

Push-to-talk voice dictation for macOS. Speak naturally — words are transcribed and injected at your cursor. No subscription, no word limits.

## Features

- **Local-first STT** — WhisperKit runs entirely on-device via Apple Neural Engine
- **Cloud fallback** — Optional Groq API for older Macs without Apple Silicon
- **LLM cleanup** — Pluggable post-processing (Groq / Claude / OpenAI / None)
- **Cursor injection** — Text appears where you're typing, or copies to clipboard
- **Backtrack editing** — Say "actually, replace X with Y" to fix previous text
- **Custom dictionary** — Teach it your jargon, names, and technical terms
- **Dictation modes** — Customize behavior per context (email, code comments, chat)
- **Fully private** — API keys encrypted locally via Electron safeStorage, optional local-only mode

## Download

**[Download the latest release →](https://github.com/coolwuu/just-talk-app/releases/latest)**

### Installation

1. Download the `.dmg` file from the latest release
2. Open the `.dmg` and drag **Just Talk** to your Applications folder
3. Right-click the app → **Open** (required for unsigned apps)
4. Grant Microphone and Accessibility permissions when prompted

### System Requirements

- macOS 13 (Ventura) or later
- **Apple Silicon (M1+) required** — arm64 build only

## Auto-Update

Just Talk checks for updates automatically and prompts you to install when a new version is available.

## Privacy

- All voice processing can run **entirely on-device** (local-only mode)
- API keys are **encrypted locally** via Electron safeStorage — never in plain text
- No analytics, no telemetry, no account required

## Issues

Found a bug? [Open an issue](https://github.com/coolwuu/just-talk-app/issues/new/choose).

## License

Proprietary — All rights reserved.
