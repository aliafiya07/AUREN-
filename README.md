# AUREN-
Privacy-first hybrid AI workspace: on-device Gemini Nano with Cloud Gemini fallback, built with React 19, Vite, TypeScript, Tailwind v4 and Firebase.
<div align="center">

# Auren Mark 

### Private Hybrid AI Workspace

Privacy-first AI chat that runs on-device with **Gemini Nano** and escalates to **Cloud Gemini** only when needed, with sensitive data redacted before it ever leaves the browser.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-AI_Logic-FFCA28?logo=firebase&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)
- [Deployment](#deployment)
- [Security & Privacy](#security--privacy)
- [License](#license)

---

## Overview

Most AI assistants send every prompt to the cloud. **Auren Mark 12** takes a different approach: prompts are handled on-device by Gemini Nano whenever possible, and only escalate to Cloud Gemini when the task needs it. Before any escalation, a built-in **Privacy Shield** detects and redacts personal information such as emails, phone numbers, Aadhaar/SSN IDs and financial figures.

The result is a fast, private and customizable AI workspace with isolated per-user sessions, live controls and a polished multi-theme interface.

## Key Features

| Feature | Description |
| --- | --- |
| **Hybrid AI routing** | Runs on-device Gemini Nano first, escalates to Cloud Gemini (`gemini-3.5-flash-lite`) when needed. |
| **Privacy Shield & PII scrubber** | Detects sensitive prompts and redacts emails, phone numbers, Aadhaar/SSN IDs and financial figures before cloud escalation. |
| **Per-user isolated sessions** | Firestore (`users/{uid}/sessions`) and `localStorage` are scoped by Firebase Auth `uid`, so sessions never leak between users. |
| **Streaming pause control** | Interrupt a response mid-stream with the pause button or `Esc`; partial output is preserved via `AbortController`. |
| **Control Lab** | Drawer for policy settings, Remote Config values and live metrics. |
| **Authentication** | Email/password and Google sign-in through Firebase Auth. |
| **Themes & typefaces** | Six themes (Obsidian, Classic, Lavender, Royal, Ivory, Midnight) and a typeface toggle, switchable from the command palette (`Ctrl/⌘ + K`). |
| **Resilient UI** | Error boundary for crash recovery, toast notifications and auto-resizing composer. |

## How It Works

```text
            ┌───────────────┐
  Prompt ──▶│ Privacy Shield│── sensitive? ──▶ redact PII
            └──────┬────────┘                        │
                   ▼                                 ▼
          ┌─────────────────┐   cannot handle   ┌──────────────────┐
          │ On-device Gemini│ ────────────────▶ │   Cloud Gemini   │
          │      Nano       │                   │ (flash-lite)     │
          └────────┬────────┘                   └────────┬─────────┘
                   └──────────────┬──────────────────────┘
                                  ▼
                     Streamed response + telemetry
                     saved to per-user Firestore session
```

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4
- **AI:** Firebase AI Logic (on-device Gemini Nano + Cloud Gemini)
- **Backend services:** Firebase Auth, App Check (reCAPTCHA Enterprise), Remote Config, Firestore, Hosting

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- A Firebase project with Auth, Firestore, App Check and AI Logic enabled
- [Firebase CLI](https://firebase.google.com/docs/cli) for deployment: `npm install -g firebase-tools`

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/aliafiya07/auren-.git
cd auren-

# 2. Install dependencies
npm install

# 3. Create your local environment file
cp .env.example .env.local
# then fill in your own Firebase and reCAPTCHA values

# 4. Start the dev server
npm run dev
```

The app runs at `http://localhost:5173`.

## Environment Variables

Create a `.env.local` file in the project root (never commit it). Use `.env.example` as the template.

| Variable | Purpose |
| --- | --- |
| `VITE_FIREBASE_API_KEY` | Firebase web API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase Auth domain |
| `VITE_FIREBASE_PROJECT_ID` | Firebase project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | Cloud Storage bucket |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Messaging sender ID |
| `VITE_FIREBASE_APP_ID` | Firebase app ID |
| `VITE_RECAPTCHA_ENTERPRISE_SITE_KEY` | reCAPTCHA Enterprise key for App Check |

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run typecheck` | Run the TypeScript compiler without emitting files |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build locally |

## Project Structure

```text
auren-/
├── public/                     # Logo, badge avatar and favicon
├── src/
│   ├── components/
│   │   ├── AuthModal.tsx       # Email/password & Google auth modal
│   │   ├── Chat.tsx            # Scroll-managed message feed
│   │   ├── Companion.tsx       # Ambient status indicator
│   │   ├── Composer.tsx        # Auto-resizing prompt input + pause button
│   │   ├── ControlLab.tsx      # Policy, Remote Config & live metrics drawer
│   │   ├── ErrorBoundary.tsx   # Crash recovery boundary
│   │   ├── PrivacyShield.tsx   # PII redaction & escalation guard
│   │   ├── Sidebar.tsx         # Navigation, filters & user profile
│   │   ├── ThemePalette.tsx    # Command palette for themes & fonts
│   │   └── ...                 # Message, Metric, Toast, Toggle, Icon, etc.
│   ├── App.tsx                 # Workspace state, routing & auth sync
│   ├── firebaseBridge.ts       # Auth, App Check, Remote Config, Firestore, AI Logic
│   ├── index.css               # Tailwind v4 & custom themes
│   ├── main.tsx                # React entrypoint
│   └── types.ts                # Shared TypeScript types
├── .env.example                # Environment variable template
├── firebase.json               # Hosting SPA rewrite config
├── vite.config.ts
└── package.json
```

## Deployment

```bash
npm run typecheck
npm run build
firebase deploy --only hosting
```

`firebase.json` is preconfigured with a single-page-app rewrite so client-side routes resolve correctly.

## Security & Privacy

- Sensitive values are redacted **before** any cloud escalation.
- Sessions are isolated per authenticated user in both Firestore and `localStorage`.
- App Check with reCAPTCHA Enterprise helps protect backend resources from abuse.
- Secrets live in `.env.local`, which is git-ignored. Do not commit real credentials.

## License

Released under the [MIT License](LICENSE).

---

<div align="center">

Built by [@aliafiya07](https://github.com/aliafiya07)

</div>
