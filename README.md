
# Echo Claw 🦞🔊

**An open-source Jarvis-style AI voice assistant built with OpenClaw, Home Assistant, and Claude.**

Echo Claw combines the intelligence of Claude (via OpenClaw) with the smart home power of Home Assistant and the display of an Amazon Echo Show 21 to create a voice-controlled AI assistant you run on your own hardware.

Say "Jarvis" and it listens. Ask a question and it thinks. Tell it to control your home and it acts.

---

## Architecture

Voice ("Jarvis") → openWakeWord → Whisper (STT) → OpenClaw → Claude Sonnet 4.5 → Piper (TTS) → Echo Show Speaker ↕ Home Assistant (smart home)

## What's Running

| Component | Role | Port |

|-----------|------|------|

| **Home Assistant** | Smart home hub & orchestrator | 8123 |

| **OpenClaw Gateway** | AI agent framework (Claude bridge) | 18789 |

| **Whisper** | Speech-to-text (Wyoming) | 10300 |

| **Piper** | Text-to-speech (Wyoming) | 10200 |

| **openWakeWord** | Wake word detection ("Jarvis") | 10400 |

| **Dashboard** | Jarvis UI for Echo Show (1080p) | 8080 |

## Hardware

- **Compute:** Apple M1 Max MacBook Pro (32GB RAM) — runs all services

- **Display & Speaker:** Amazon Echo Show 21 (1920×1080)

- **Microphone:** External USB mic for wake word detection

- **Smart Devices:** TP-Link Kasa smart bulb (starter device)

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running

- [OpenClaw](https://github.com/openclaw/openclaw) installed npm install -g openclaw)

- [Anthropic API key](https://console.anthropic.com/) with a funded account

- A GitHub account (for HACS integration)

## Quick Start

1. **Clone the repo:**

```bash

   git clone https://github.com/YOUR_USERNAME/echo-claw.git

   cd echo-claw

```

2. **Set up environment variables:**

```bash

   cp .env.example .env

   # Edit .env with your API keys and tokens

```

3. **Configure OpenClaw:**

```bash

   openclaw onboard

   # Choose Anthropic as your provider

   # Enable the chatCompletions HTTP endpoint (see docs/phase-1-setup.md)

```

4. **Start Home Assistant:**

```bash

   docker compose up -d homeassistant

```

5. **Complete HA onboarding** at http://localhost:8123

6. **Install HACS** and the OpenClaw Conversation integration (see docs/)

7. **Create a Jarvis voice assistant** in HA Settings → Voice assistants

## Project Phases

- [x] **Phase 0** — Prerequisites (OpenClaw, Docker, Claude API)

- [x] **Phase 1** — Home Assistant + OpenClaw integration (text conversation)

- [ ] **Phase 2** — Voice pipeline (Whisper + Piper + openWakeWord)

- [ ] **Phase 3** — Echo Show dashboard (Jarvis UI)

- [ ] **Phase 4** — Smart device control (Kasa bulb)

- [ ] **Phase 5** — Jarvis personality & custom skills

- [ ] **Phase 6** — Polish, documentation & demo video

## Current Status

**Phase 1 Complete** — Jarvis responds to text commands through Home Assistant's Assist panel, powered by Claude Sonnet 4.5 via OpenClaw. The full pipeline (HA → OpenClaw → Claude → response) is working.

## Tech Stack

- **AI Framework:** [OpenClaw](https://github.com/openclaw/openclaw) (gateway + agent runtime)

- **AI Model:** Claude Sonnet 4.5 (primary) / Claude Haiku 4.5 (voice fallback)

- **Smart Home:** [Home Assistant](https://www.home-assistant.io/) (Docker)

- **Voice STT:** [Whisper](https://github.com/rhasspy/wyoming-whisper) (Wyoming protocol)

- **Voice TTS:** [Piper](https://github.com/rhasspy/wyoming-piper) (Wyoming protocol)

- **Wake Word:** [openWakeWord](https://github.com/rhasspy/wyoming-openwakeword) ("Jarvis")

- **Display:** Amazon Echo Show 21 via Silk browser

## License

MIT

## Author

Jovi Ukwade — Data Science grad student,

