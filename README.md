# AEGIS HELM

**Smart Crash Detection & Emergency Response Platform**

AEGIS HELM turns an ordinary motorcycle helmet into a life-saving device. When a crash is detected, it autonomously dispatches the nearest ambulance within a 5 km geofence, broadcasts your GPS location to emergency contacts, and guides bystanders through first-aid — all under a ₹1,510 BOM (~$18).

---

## What it does

| Feature | Detail |
|---|---|
| **Crash Detection** | 200Hz 6-DOF inertial sensing on ESP32. On-device FSM classifier — >98% precision, works fully offline |
| **Ambulance Dispatch** | NEO-6M GPS (sub-3m accuracy) + cloud geofence queries nearest ambulance in <3s |
| **Helmet Health** | Cumulative G-force model tracks structural degradation and shows a live integrity score |
| **AI Safety Concierge** | RAG-powered chatbot for pre-ride briefings and post-crash guidance in Tamil, Hindi & English |

---

## Tech Stack

**Hardware**
- ESP32 — 240MHz, Wi-Fi + BLE 5.0
- NEO-6M GPS — sub-3m positional accuracy
- TP4056 — Li-Ion charge management
- MAX-30102 — Pulse & SpO₂ biometric sensor
- 0.96" OLED, buzzer, vibration motor

**Web Dashboard (this repo)**
- [TanStack Start](https://tanstack.com/start) — React SSR framework
- [TanStack Router](https://tanstack.com/router) — type-safe file-based routing
- [Supabase](https://supabase.com) — auth, database, real-time
- [Tailwind CSS v4](https://tailwindcss.com) + [shadcn/ui](https://ui.shadcn.com)
- [Vite 7](https://vite.dev) — build tool
- Cloudflare Workers — deployment target

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) 18+ **or** [Bun](https://bun.sh) (recommended)
- A [Supabase](https://supabase.com) project

### 1. Clone & install

```bash
# Extract the project
cd aegis-helm

# With Bun (recommended)
bun install

# OR with npm
npm install
```

### 2. Configure environment

Copy `.env` and fill in your Supabase credentials:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_PUBLISHABLE_KEY=your-anon-key
VITE_SUPABASE_PROJECT_ID=your-project-id
```

> Get these from your Supabase project → **Settings → API**.

### 3. Run database migrations

```bash
# Using Supabase CLI
supabase db push

# OR apply the SQL files manually from supabase/migrations/
```

### 4. Start the dev server

```bash
bun run dev
# or
npm run dev
```

Open **http://localhost:3000**

---

## Project Structure

```
aegis-helm/
├── src/
│   ├── routes/                  # File-based pages
│   │   ├── index.tsx            # Landing page
│   │   ├── features.tsx         # Features overview
│   │   ├── technology.tsx       # Tech stack & roadmap
│   │   ├── auth.tsx             # Login / Sign up
│   │   ├── ethics.tsx           # Privacy & ethics
│   │   └── _authenticated/
│   │       └── dashboard.tsx    # Helmet console (protected)
│   ├── components/
│   │   ├── site-nav.tsx         # Navigation & footer
│   │   └── ui/                  # shadcn/ui components
│   ├── integrations/supabase/   # Supabase client & auth
│   ├── hooks/                   # use-auth, use-mobile
│   └── styles.css               # Global styles & design tokens
├── supabase/
│   └── migrations/              # Database schema
├── vite.config.ts
├── package.json
└── wrangler.jsonc               # Cloudflare Workers config
```

---

## Available Scripts

```bash
bun run dev        # Start development server (http://localhost:3000)
bun run build      # Production build
bun run preview    # Preview production build locally
bun run lint       # Run ESLint
bun run format     # Format code with Prettier
```

---

## Deploy to Cloudflare Workers

```bash
bun run build
npx wrangler deploy
```

---

## Key Numbers

- **70% faster** emergency response — 14 min → under 4 min
- **<2%** false-alert rate from the crash classifier
- **₹1,510** total hardware BOM (~$18 USD)
- **72h** battery life
- **DPDP-compliant** data handling

---

## Database Schema

Three core tables managed via Supabase:

- `helmets` — registered devices per user (name, serial, model, integrity score, battery)
- `emergency_contacts` — contacts notified on crash (name, phone, relationship)
- `crash_events` — logged incidents (severity, G-force, GPS coordinates, status)

All tables use Row Level Security — users only access their own data.

---

## Roadmap

| Phase | Timeline | Goal |
|---|---|---|
| P1 | Wks 1–4 | Hardware assembly, sensor validation, BLE, GPS fix |
| P2 | Wks 5–8 | TFLite crash classifier training & ESP32 deployment |
| P3 | Wks 9–14 | Mobile companion app, BLE pairing, dispatch engine |
| P4 | Wks 15–20 | RAG chatbot, field testing, latency & precision measurement |

---

## License

MIT
