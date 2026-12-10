# Server Functions and API Reference

## Overview
This reference documents **DLingua's** back-end server functions, access-control middleware, error conventions, the public Stripe webhook endpoint, and the two reference endpoints modeled in Swagger for course assignment documentation[cite: 9, 10, 11].

Rather than exposing a separate hand-written REST API for general client traffic, DLingua defines **34 typed server functions across 20 modules** (`src/lib/*.functions.ts`) created with `createServerFn`[cite: 4, 9, 21]. The browser imports and calls these functions like typed RPC stubs; the framework turns each call into a serialized internal request while keeping server-only logic (`*.server.ts`) and secrets off the client[cite: 5, 6, 9].

## Access Middleware Levels
Every server function can attach input validation (`Zod` schemas or manual checks) and access middleware[cite: 5, 6, 9]:

| Access Level | Middleware | Requirement |
| :--- | :--- | :--- |
| **Public** | *(none)* | Anyone, including visitors who are not signed in |
| **Signed in** | `requireSupabaseAuth` | Valid session token; handler receives the learner ID and a learner-scoped database client |
| **App access** | `requireAppAccess` | Signed in with an active 7-day trial (verified email), Basic or Pro subscription, admin role, or beta tester status |
| **Pro** | `requireProAccess` | Signed in with a trial, Pro subscription, admin role, or beta tester status |

App and Pro checks delegate to the database function `get_my_access()`[cite: 9, 16]. Missing sessions return **HTTP 401**, and insufficient rights return **HTTP 403**[cite: 9, 11].

## Server Function Reference by Module Group

### Daily Content and Vocabulary
* `getTodayThemes` (`Public`, GET) — Returns today's Daily Dose themes for a language, generating missing or outdated categories on the first daily request and saving them to `daily_themes`[cite: 9, 15].
* `regenerateDialogue` (`App access`) — Generates a fresh dialogue for a theme on demand[cite: 9].
* `lookupWord` (`Public`) — Returns a short Persian meaning for a tapped word from `word_meanings`, generating it once on a cache miss[cite: 9, 15].
* `getWordPower` (`App access`) — Returns a vocabulary set for a topic area and level from `word_power_sets`[cite: 9, 15].
* `getLevelTest` (`App access`) — Returns placement-test questions for a language[cite: 9].

### Grammar and Context
* `getGrammarTopics` (`Public`) — Lists grammar topics for a language and level[cite: 10].
* `getGrammarLesson` (`App access`) — Returns the explanation, structure formula, and examples for a grammar topic[cite: 10].
* `trackGrammarProgress` (`Signed in`) — Saves a learner's progress on a grammar topic[cite: 10].
* `getContextDialogue` (`Pro`) — Generates a situational dialogue linked to a grammar focus using the premium model[cite: 10, 12].

### Structured Courses
* `getCoursePack` (`App access`) — Returns the day's lesson pack (dialogue and exercises) for a course, day, language, and level[cite: 10].
* `getCourseGame` (`App access`) — Returns sentence-game content for the day[cite: 10].
* `getCourseGrammar` (`App access`) — Returns the first five saved grammar examples plus the cached explanation[cite: 10].
* `getCourseWords` (`App access`) — Returns the day's vocabulary[cite: 10].
* `getCourseTopicLabel` (`Public`) — Returns the localized title of a course topic[cite: 10].
* `loadCourseProgress` (`Signed in`) — Reads the learner's course summary and completed days[cite: 10].
* `completeCourseDay` (`Signed in`) — Records a completed day and updates the learner's streak[cite: 10].

### Audio, Music, and Games
* `ensureCourseAudio` (`Signed in`) — Returns or generates once a sentence audio clip (up to `600` characters; max `400` new clips per learner per 24 hours)[cite: 10, 13].
* `getMusicSong` (`App access`) — Returns saved lyrics for a language, level, and slot, generating them once if absent[cite: 10, 13].
* `ensureMusicTrack` (`Signed in`) — Returns or generates once a sung music track (max `10` new songs per learner per 24 hours)[cite: 10, 13].
* `getMusicSync` (`App access`) — Returns measured line timings for a stored track, computing them once[cite: 10, 13].
* `getZombieWave` (`App access`) — Returns a validated wave of two-blank sentences for Zombie Defense[cite: 10].
* `getCultureCall` (`App access`) — Returns a Call a Local phone dialogue for a topic and level[cite: 10].
* `getDailyTelephoneLesson` (`App access`) — Returns the day's telephone lesson from the 30-situation bank[cite: 10].
* `getStreetDay` (`App access`) — Returns legacy Street Language content (module retired from the home page)[cite: 10].
* `getNextQuestion` (`Pro`) — Returns the next adventure question from the current round history[cite: 10].
* `getPersonalityInsight` (`Pro`) — Returns the personality result at the end of an adventure[cite: 10].

### AI Coach
* `getTutorUsage` (`Signed in`) — Returns today's AI Coach message count, daily limit, and remaining allowance[cite: 11].
* `getCoachHome` (`Signed in`) — Returns the learner's top recurring errors and recent coach activity[cite: 11].
* `sendTutorMessage` (`Signed in`, verified email) — Consumes one message from the daily allowance, builds the prompt with lesson context and learner memory, invokes the premium model, and saves detected errors and reports[cite: 11, 13].

### Account, Devices, and Payments
* `registerDevice` (`Signed in`) — Registers the current device and rejects registration beyond `3` devices (`5` for admins)[cite: 11, 17].
* `listDevices` / `removeDevice` (`Signed in`) — Lists or removes devices registered to the learner's account[cite: 11].
* `createCheckoutSession` (`Signed in`) — Creates an embedded Stripe subscription checkout session for a price key[cite: 11, 18].
* `createPortalSession` (`Signed in`) — Opens the Stripe billing portal for the learner's customer record[cite: 11, 18].

## Error Handling Conventions
* **Access and session errors:** Thrown as **HTTP 401** (unauthenticated) or **HTTP 403** (unauthorized) and handled by page/access gates[cite: 9, 11].
* **Recoverable provider errors:** Returned as typed result objects rather than uncaught exceptions—such as `{ ok: false, reason: "limit" | "unavailable" }` from the AI Coach or `{ path: null, reason: "limit" | "failed" }` from music generation[cite: 11].
* **Log privacy:** Detailed provider errors are logged on the server only and are never exposed to learners[cite: 11, 19].

## Public HTTP Endpoint: Stripe Webhook
DLingua exposes one public HTTP endpoint for Stripe subscription events (`src/routes/api/public/payments/webhook.ts` and `src/lib/stripe.server.ts`)[cite: 9, 11]:

| Property | Specification |
| :--- | :--- |
| **Endpoint** | `POST /api/public/payments/webhook?env=sandbox \| live` |
| **Caller** | Stripe |
| **Authentication** | Stripe signature header verified against the environment webhook secret before processing |
| **Handled Events** | Subscription created, updated, and deleted |
| **Database Effect** | Upserts `subscriptions` (status, price key, period dates, cancel flag) keyed by Stripe subscription ID using learner ID from subscription metadata; deletion marks the subscription canceled |
| **Response** | Returns an acknowledgment only; never returns account data |

## Swagger API Specification (2 Documented Endpoints)
Because DLingua's core client operations run through internal `createServerFn` RPC calls rather than a hand-written public REST API, the Swagger project models two representative REST endpoints aligned with DLingua's daily themes and AI Coach workflows[cite: 9, 11, 13]:

1. **`GET /api/v1/themes/today`** — Retrieves today's Daily Dose learning themes for a target study language (`lang` query parameter, e.g., `fr`, `de`, `es`, `it`, `pt`, `ar`, or `en`) and returns a `200 OK` JSON payload of daily themes[cite: 1, 9].
2. **`POST /api/v1/coach/messages`** — Submits a learner coaching prompt (`message`, optional `mode` such as `Mission | Ask | Method`, and `persona` such as `Sara | Daniel`) and returns a `200 OK` JSON response containing the streamed/structured coach reply, vocabulary notes, and remaining daily message allowance[cite: 11, 13].

> **[Insert Swagger Screenshot here]** — Capture a screenshot of your Swagger API editor/project showing both documented endpoints (`GET /api/v1/themes/today` and `POST /api/v1/coach/messages`) and drag-and-drop it here.
<img width="1440" height="900" alt="Screenshot 2026-12-10 at 21 37 13" src="https://github.com/user-attachments/assets/c13e109a-dcab-4858-b957-386d3bfe5a5d" />

## Related Topics
* [[DLingua-System-Architecture]]
* [[Access-Control-and-Security-Model]]
* [[Subscribing-and-Managing-Plans]]
* [[Data-Model-and-Technical-Debt]]