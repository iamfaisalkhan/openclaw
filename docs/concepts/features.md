---
summary: "OpenClaw capabilities across channels, routing, tools, media, apps, and extensibility."
read_when:
  - You want a full list of what OpenClaw supports
  - You want to understand what OpenClaw can do
title: "Features"
---

## Highlights

<Columns>
  <Card title="22+ Channels" icon="message-square">
    WhatsApp, Telegram, Discord, Slack, Signal, iMessage, and more with a single Gateway.
  </Card>
  <Card title="Plugins and Skills" icon="plug">
    Add MS Teams, Matrix, LINE, and more with extensions. Discover skills on ClawHub.
  </Card>
  <Card title="Multi-Agent Routing" icon="route">
    Isolated sessions per workspace or sender with model failover.
  </Card>
  <Card title="Rich Media" icon="image">
    Images, audio, video, and documents in and out with vision and transcription.
  </Card>
  <Card title="Web and Desktop Apps" icon="monitor">
    Web Control UI, WebChat, and macOS menu bar companion app.
  </Card>
  <Card title="Mobile Nodes" icon="smartphone">
    iOS and Android companion apps with Canvas, Voice Wake, Talk Mode, and camera.
  </Card>
</Columns>

---

## Messaging Channels

### Built-in channels

| Channel | Integration | Notes |
|---------|-------------|-------|
| WhatsApp | WhatsApp Web (Baileys) | QR pairing, DM and group support |
| Telegram | grammY bot | Full bot API with group and DM support |
| Discord | discord.js | Threads, reactions, emojis, voice status |
| Slack | Bolt SDK | Threads, reactions, channel management |
| Google Chat | Native API | Workspace integration |
| Signal | signal-cli | Secure messaging with QR pairing |
| BlueBubbles | REST API | iMessage integration (recommended) |
| iMessage | imsg CLI (macOS) | Legacy local-only integration |
| WebChat | Gateway browser UI | Direct chat in browser, no channel setup needed |

### Extension channels (plugins)

Microsoft Teams, LINE, Matrix, Mattermost, Nextcloud Talk, Nostr, Tlon (Urbit), Twitch, Zalo, Zalo Personal, and Feishu/Lark. Extensions are installed separately and live under `extensions/`.

### Channel features

- **DM pairing** with allowlist-based approval (secure by default)
- **Group routing** with mention-based activation and per-channel chunking
- **Media support** for images, audio, and documents across channels
- **Streaming and chunking** for long responses
- **Typing indicators** and presence signals
- **Usage tracking** per channel and per sender

See [Channels](/channels) for setup guides.

---

## Gateway Control Plane

- Always-on WebSocket-based control plane on a single port (default `ws://127.0.0.1:18789`)
- Multiplex HTTP and WebSocket on the same port
- Configuration hot-reload with in-process restarts (SIGUSR1)
- Service management via launchd (macOS) and systemd (Linux)
- Auth token or password protection
- Tailscale integration with Serve and Funnel modes
- Multiple isolated gateways with profile separation

See [Architecture](/concepts/architecture) and [Configuration](/gateway/configuration) for details.

---

## Agent Runtime

- **Pi agent runtime** in RPC mode with tool streaming and block streaming
- **Multi-agent routing** with isolated sessions per workspace or sender
- **Direct chat sessions** (`main`) that collapse multiple conversations
- **Group chat support** with configurable activation (mention, always-on, manual)
- **Model failover** with subscription auth profile rotation
- **Per-agent overrides** for model, tools, skills, and configuration
- **Sub-agent spawning** with isolated runs and reply-back messaging

See [Agent](/concepts/agent) and [Multi-Agent](/concepts/multi-agent) for details.

---

## Model Providers

OpenClaw supports 25+ model providers:

**Subscription services**: Anthropic (Claude API, Claude Max/Pro), OpenAI (ChatGPT, GPT models)

**Additional providers**: Qwen, OpenRouter, Vercel AI Gateway, Cloudflare AI Gateway, Moonshot AI (Kimi), OpenCode Zen, Amazon Bedrock, Z.AI, Xiaomi, GLM, MiniMax, Venice (privacy-focused), Ollama (local models), xAI, Groq, Mistral (via OpenRouter)

**Transcription**: Deepgram for audio transcription

**Key capabilities**:
- Subscription OAuth or API key authentication
- Model failover with profile rotation
- Per-agent model selection
- Long-context support

See [Models](/concepts/models) for the full list and configuration.

---

## Built-in Tools

### Browser control

Dedicated Chrome/Chromium instance with multi-profile support:
- Screenshots, PDF generation, and accessibility tree snapshots
- Full UI automation: click, type, press, hover, drag, select, fill, resize, wait, evaluate
- Tab management and navigation
- Console access and dialog handling
- Browser profile management (create, delete, reset)

### Canvas

Agent-driven visual workspace:
- A2UI component rendering for dynamic interfaces
- Canvas hosting on a separate port (default 18793)
- Present, hide, navigate, eval, and snapshot operations

### Shell execution

- Run shell commands with background support and process management
- Background sessions with list, poll, log, kill, and clear operations
- Exec approval policies: allowlist, ask, or full
- Elevated exec for gateway-level commands
- Per-node execution isolation

### Web and content

- **Web search** via Brave Search API
- **Web fetch** with HTML-to-markdown extraction and caching
- Firecrawl fallback for anti-bot pages
- **Vision** model integration for image analysis
- Media understanding for images, audio, and video transcription

### Scheduling and automation

- **Cron** with persistent job scheduling (at, every, cron expressions)
- One-shot reminders and recurring tasks
- Heartbeat wakeups
- Webhooks for external event triggers
- Gmail Pub/Sub integration for email monitoring

### Sessions and memory

- List, inspect, and search sessions
- Send messages to other sessions with reply-back
- Spawn sub-agents with isolated runs
- Persistent memory with vector search and retrieval
- Per-agent memory isolation

### Messaging tools

- Send, poll, react, read, edit, delete, pin, and search messages
- Channel-specific actions (member info, role management, events, voice status)
- Discord, Slack, and MS Teams specific tools (threads, emojis, timeouts)

---

## Companion Apps and Nodes

### macOS app

- Menu bar control plane with one-click gateway management
- **Voice Wake**: always-on speech recognition (ElevenLabs)
- **Talk Mode**: voice overlay with push-to-talk
- WebChat interface built in
- Canvas display surface
- Node mode for remote gateway control
- Remote gateway access via SSH tunnel

### iOS node

- Canvas surface for visual output
- Voice Wake and Talk Mode
- Camera access (front and back)
- Screen recording
- Bonjour pairing
- Location services

### Android node

- Canvas surface for visual output
- Talk Mode with voice interaction
- Camera access
- Screen recording
- Optional SMS sending

### Headless node hosts

- Cross-platform remote system execution
- Device pairing and approval system

---

## Web Interfaces

### Control UI

Full browser-based management console:
- Chat with streaming tool call output
- Channel management with status and QR login
- Session, cron job, skills, and config management
- Live gateway log tailing
- Node discovery and device pairing approval
- Exec approval editing
- Update runner with restart reporting

### WebChat

- Direct browser-based chat without channel setup
- Real-time streaming responses
- File uploads

### Dashboard

- Quick-open command (`openclaw dashboard`) for the Control UI

---

## Skills and Plugins

### Skills

- **Bundled skills** shipped with the install
- **Managed and local skills** in `~/.openclaw/skills`
- **Workspace skills** in `<workspace>/skills`
- AgentSkills-compatible format (SKILL.md with YAML frontmatter)
- **ClawHub** registry for discovering, installing, and syncing community skills
- Per-agent vs shared skill organization
- Skill gating and API key management

### Plugin system

- Extension architecture for custom channels and tools
- Plugin-specific dependencies kept separate from core
- Plugin-provided tools and CLI commands
- Plugin SDK with TypeScript support
- Configuration schemas per plugin

---

## Media Processing

| Capability | Details |
|------------|---------|
| Images | PNG, JPG, WebP with size optimization and vision analysis |
| Audio | Voice note transcription (Deepgram), text-to-speech (ElevenLabs) |
| Video | Screen recording (macOS/iOS/Android), camera clips (up to 60s) |
| Documents | Inbound and outbound document support across channels |
| QR codes | Display and generation |

---

## Security and Privacy

- **Self-hosted**: runs entirely on your own devices with no cloud lock-in
- **DM pairing** with allowlist-based approval (secure by default)
- **Exec approvals** with configurable policies (allowlist, ask, full)
- **Tool policies**: global allow and deny lists with tool profiles (minimal, coding, messaging, full)
- **Sandbox support** for untrusted tasks
- **Tailscale identity** verification for network security
- **Device pairing** with manual approval flow

---

## Installation and Deployment

### Package options

- npm global install (`npm i -g openclaw`)
- pnpm and Bun support
- Docker deployment
- Nix declarative configuration
- Ansible automation

### Cloud platforms

GCP, Hetzner, DigitalOcean, Oracle Cloud, Fly.io, and exe.dev

### Platform support

macOS (Intel and Apple Silicon), Linux (Ubuntu, Debian, Fedora, and more), Windows (via WSL2), Raspberry Pi, iOS (native app), and Android (native app)

### Release channels

- **stable**: tagged releases (e.g. `vYYYY.M.D`), npm dist-tag `latest`
- **beta**: prerelease tags, npm dist-tag `beta`
- **dev**: moving head on `main`

---

## OpenAI-Compatible APIs

The gateway exposes OpenAI-compatible HTTP endpoints:

- `/v1/chat/completions` for chat completions
- `/v1/responses` for OpenResponses protocol
- `/tools/invoke` for direct tool invocation

---

## CLI

OpenClaw provides 120+ CLI commands for full control:

**Core**: `openclaw onboard`, `gateway`, `agent`, `dashboard`, `message send`, `status`, `health`, `configure`, `doctor`, `update`

**Management**: `agents`, `channels`, `sessions`, `cron`, `nodes`, `devices`, `config`, `models`, `skills`, `approvals`

**Advanced**: `setup`, `daemon`, `tui`, `sandbox`, `reset`, `uninstall`, `signal-install`, `node run`

Run `openclaw --help` for the full command list.
