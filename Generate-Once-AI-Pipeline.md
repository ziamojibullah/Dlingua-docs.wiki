Markdown
# Generate-Once AI Pipeline

## Overview
**DLingua** controls AI generation costs and latency through a **generate once, serve everyone** architecture. When a learner requests fixed learning content—such as a lesson, song, or game wave—the platform checks a shared cache first. If the item already exists, it is returned immediately at no additional AI cost; if not, the server generates it once through the Lovable AI Gateway, validates and normalizes the output, stores it permanently, and serves that same result to all learners.

## How the Content Pipeline Works
Content generation runs through `contentStore.server.ts` and the `course_content_cache` table using a deterministic identity key built from the module, language, level, and slot (including a version tag such as `music:v2:fr:B1:7` or `grammar-explain-v1`). Writes never overwrite an existing key, so concurrent requests for the same item resolve to a single saved version.

For the three 50-day structured courses (`150` total days), each day has a server-resolved communicative task and CEFR band (`courseLessonIdentity.ts`), and `courseContentValidation.server.ts` checks new sections against related saved content to reject recycled material.

> **[Insert Figure 3 here]** — Screenshot **Figure 3 (Shared content pipeline)** from Page 12 of `DLingua_Technical_Manual_v1.pdf` and drag-and-drop it into this line in the GitHub Wiki editor.

## AI Models and Cost Controls
All AI calls route through the Lovable AI Gateway (`@lovable.dev/ai-gateway`) using a single server-side key, with structured output (JSON schemas or forced tool calls) enforced across text generation.

| Capability | Model | Interface | Primary Usage |
| :--- | :--- | :--- | :--- |
| **Premium lessons & coaching** | `openai/gpt-6-astra` | Responses API (strict JSON schema) | Special, Professional, and Academic course packs; AI Coach; grammar-linked context dialogues |
| **Economical generation** | `google/gemini-3-flash-preview` | Chat completions (forced tool call) | Shared `cheapAi.server.ts` helper for news, music lyrics, Zombie Defense waves, Call a Local, telephone, adventure, word lookup, and Word Power |
| **Grammar module** | `google/gemini-3.7-flash` | Chat completions | Grammar in Context topics and lessons |
| **Speech synthesis** | `google/gemini-3.1-flash-tts-preview` | SDK (`generateSpeech`) | Course sentence audio (voices `Kore` and `Charon`) |
| **Music generation** | `google/lyria-3-pro-preview` | SDK (`generateMusic`) | One-minute sung tracks for Learn by Music |
| **Transcription** | `openai/gpt-transcribe` | SDK (`transcribeAudio`) | Measuring lyric line timings in stored music tracks |

## Quotas and Graceful Degradation
To protect workspace AI credits and keep learners moving when upstream services hiccup, DLingua combines per-learner caps with automatic fallbacks:

* **Per-learner generation caps:** AI Coach allows **5 messages/day** on free accounts and **50 messages/day** for subscribers, admins, and testers (UTC day, atomically checked via `consume_ai_tutor_message`, with refunds on AI failure). Audio generation caps new clips at **400 per 24 hours** and new songs at **10 per 24 hours** per learner.
* **Out of credits (HTTP 402):** Skips new text generation while keeping saved or fallback content available; audio falls back to the device voice.
* **Rate limited (HTTP 429):** Fails softly so the learner can retry on a subsequent request.
* **Content refusal (HTTP 400):** Discards the refused item without saving so the learner can retry or choose another item.

## Related Topics
* [[DLingua-System-Architecture]]
* [[Using-AI-Coach-and-Voice-Features]]
* [[Exploring-Music-Games-and-Daily-News]]
```[cite: 4, 12, 13, 14]