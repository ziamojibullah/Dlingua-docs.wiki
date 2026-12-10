
# DLingua System Architecture

## Overview
**DLingua (Daily Lingua)** is a single-codebase, mobile-first language-learning platform built for Persian-speaking learners studying English, French, German, Spanish, Italian, Portuguese, and Arabic. Rather than separating front-end and back-end repositories, the system runs as a unified full-stack application that serves a responsive web application, an installable web app (PWA), and a native iOS wrapper.

## How the Architecture Works
On initial page load, pages render on the server and then run interactively in the browser. Back-end operations are implemented as typed server functions that the browser calls directly; the framework serializes each call into an HTTP request executed inside a stateless edge worker runtime. Because the runtime keeps no state in memory between requests, all persistent data resides in the cloud database or object storage.

<img width="720" height="367" alt="Screenshot 2026-12-10 at 21 41 07" src="https://github.com/user-attachments/assets/6c6f33f6-74be-4427-b72b-2c26a1a233d5" />
<img width="720" height="367" alt="Screenshot 2026-12-10 at 21 43 51" src="https://github.com/user-attachments/assets/105515f5-1002-49a9-93b6-3a55ac513bdd" />


### Client Delivery Forms
* **Web browser:** Responsive site hosted at `dailylingua.aslfront.org`.
* **Installed web app:** Progressive web app backed by `public/manifest.json` and a versioned service worker (`public/sw.js`).
* **iOS app:** Native Capacitor 8 wrapper (`org.aslfront.dailylingua`) that loads the live published site inside a native shell so updates appear without an App Store resubmission.

> **[Insert Figure 1 here]** — Screenshot **Figure 1 (System architecture)** from Page 5 of `DLingua_Technical_Manual_v1.pdf` and drag-and-drop it into this line in the GitHub Wiki editor.

## Layering Rules
The codebase enforces strict separation of responsibilities across six layers:

| Layer | Location | Architectural Rule |
| :--- | :--- | :--- |
| **Pages** | `src/routes/` | One file per URL (`31` route files). Handles presentation and calls server functions; holds no secrets or direct privileged access. |
| **Components** | `src/components/` | Reusable interface elements organized by feature (`course/`, `grammar/`, `wordpower/`, `adventure/`, `ui/`). |
| **Server functions** | `src/lib/*.functions.ts` | Declares input validation schemas, access middleware, and thin handlers (`34` functions across `20` modules). Safe for browser import as RPC stubs. |
| **Server-only logic** | `src/lib/*.server.ts` | Contains AI prompts, AI gateway calls, and privileged database operations. Never reachable from browser bundles. |
| **Shared rules** | `src/lib/*.ts` | Pure logic shared across client and server, including curricula, game rules, lyric alignment, audio path hashing, and UI copy. |
| **Integrations** | `src/integrations/` | Generated cloud client, database types, and sign-in middleware. |

## Core Technology Stack

| Concern | Technology | Role in DLingua |
| :--- | :--- | :--- |
| **Language** | TypeScript 5.8 (strict) | Shared type safety between browser and server |
| **Framework & Routing** | TanStack Start 1.168, React 19.2, TanStack Router 1.170 | Server rendering, typed server functions, file-based routing |
| **Client Data & UI** | TanStack Query 5, Tailwind CSS 4, Radix UI | Client query caching, Midnight Academic design tokens, accessible components |
| **Validation** | Zod 3, `react-hook-form` | Input validation on server functions and forms |
| **Backend & Storage** | Lovable Cloud (Postgres + Storage) | 23 Postgres tables with row-level security and public `course-audio` bucket |
| **AI Gateway** | Lovable AI Gateway (`@lovable.dev/ai-gateway`) | Unified server-side access to text, speech, music, and transcription models |
| **Payments** | Stripe SDK 22, Stripe.js 9 | Embedded checkout, billing portal, and webhook event processing |
| **Mobile & Tooling** | Capacitor 8, Vite 7, Bun | iOS wrapper, bundling, and automated rule testing |

## Related Topics
* [[Generate-Once-AI-Pipeline]]
* [[Access-Control-and-Security-Model]]
* [[Server-Functions-and-API-Reference]]