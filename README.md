# AirPrompt 🎬

**Your phone is the remote. Any screen is the teleprompter.**

AirPrompt is a real-time teleprompter for creators, speakers and teachers. Write a script, launch it on a laptop or monitor, scan a QR code, and drive the whole thing — play, pause, speed, font size, mirroring — from your phone over WebSockets. No app install, no account, no Bluetooth pairing dance.

**[▶ Try the live demo](https://teleprompter-swz9.onrender.com/)** _(hosted on Render's free tier — the first load can take ~30s while it wakes up)_

---

## ✨ Features

- **Phone-as-remote** — every prompter session gets a 6-character room key and a QR code. Scan it and your phone becomes the controller.
- **Real-time sync** — play/pause, scroll speed, font size, mirroring and reset are broadcast to every device in the room instantly; the server holds the source of truth, so late joiners sync immediately.
- **Smooth auto-scroll** — a `requestAnimationFrame` scroll engine, not CSS hacks, so speed changes feel continuous.
- **Mirror mode** — flip the text for beam-splitter teleprompter glass.
- **Script library** — create, edit and delete scripts, persisted in SQLite.
- **Haptic remote** — the phone vibrates on every press, so you can control it without looking down.
- **Readable room keys** — generated from an alphabet without look-alikes (no `0/O`, `1/I`), so you can read one out loud across a room.
- **Self-healing connection** — PartySocket handles reconnects if Wi-Fi blips mid-take.

### ⌨️ Keyboard shortcuts (prompter screen)

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `↑` / `↓` | Nudge scroll |
| `→` / `←` | Faster / slower |
| `F` | Fullscreen |
| `M` | Mirror text |
| `R` | Reset to top |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    Phone["📱 Remote<br/>/remote/[roomKey]"] -- "WebSocket<br/>control actions" --> Hono
    Hono["⚡ Hono server<br/>REST + WebSocket rooms"] -- "broadcast state" --> Screen["🖥️ Prompter<br/>/prompter/[roomKey]"]
    Screen -- "progress sync" --> Hono
    Hono --- DB[("🗄️ SQLite<br/>scripts + sessions")]
    Hono -- "proxies pages" --> Next["Next.js 14<br/>App Router UI"]
```

- **One public port in production.** `server/start.mjs` boots Next.js on an internal port and Hono on the public one; Hono serves `/api/*` and WebSockets and proxies everything else to Next. One container, one URL, no CORS pain.
- **Rooms live in memory, data lives in SQLite.** Live playback state is an in-memory `Map` of rooms (fast, and empty rooms are cleaned up after 10 minutes); scripts and session records persist in SQLite with WAL mode on.
- **Server-authoritative state.** Remotes send intents (`speedUp`, `togglePlay`, …); the server clamps values, updates room state and broadcasts the result, so devices never disagree.

## 🧰 Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 14 (App Router) · React 18 · TypeScript · Tailwind CSS · Radix UI · lucide-react |
| Backend | Hono · `@hono/node-ws` · Node.js 20 |
| Real-time | WebSockets · PartySocket (auto-reconnect) |
| Data | SQLite via `better-sqlite3` |
| Deploy | Docker (multi-stage) · Render |

---

## 🚀 Run it locally

```bash
git clone https://github.com/palakrukhaya/airprompt.git
cd airprompt
npm install
npm run dev
```

This starts Next.js on **http://localhost:3000** and the Hono API + WebSocket server on **:3001**. Open the app, write a script, hit **Launch Prompter**, then scan the QR code with a phone on the same network.

### With Docker

```bash
docker compose up --build
```

Then open **http://localhost:3001**. Scripts persist to `./data` via a mounted volume.

### Environment variables (all optional)

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3001` | Public port for Hono (API, WebSockets, and the proxied UI in production) |
| `NEXT_PORT` | `3002` | Internal Next.js port in production; when set, Hono proxies page requests to it |
| `NEXT_PUBLIC_WS_HOST` | current host | Override the WebSocket host (e.g. when the API lives on another domain) |
| `NEXT_PUBLIC_WS_PORT` | `3001` locally | WebSocket port when it differs from the page's |

---

## 🛣️ Roadmap

- [x] Real-time phone remote with QR pairing
- [x] Script library with SQLite persistence
- [x] Dockerised single-port deploy
- [ ] Accounts and per-user script ownership _(in progress)_
- [ ] Tiered plans and access control _(in progress)_
- [ ] Script versioning timeline

---

Built by **[Palak Rukhaya](https://github.com/palakrukhaya)** — because reading off a laptop while reaching for the trackpad is not a vibe. 💬 [LinkedIn](https://linkedin.com/in/palakrukhaya)
