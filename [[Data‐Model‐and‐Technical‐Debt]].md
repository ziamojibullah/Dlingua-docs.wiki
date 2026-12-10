# Data Model and Technical Debt

## Overview
This reference documents **DLingua's** Postgres database tables, database helper functions, cloud file storage, browser-side storage, codebase directory map, and known technical debt items as recorded in the v1.0 technical manual[cite: 1, 15, 16, 20, 21]. All database tables run with row-level security (RLS) enabled so learners only read and modify authorized records[cite: 4, 15].

## Database Tables (23 Tables)
Tables are grouped below by access pattern[cite: 4, 15]:

### Account, Access, and Coaching Tables
* `profiles` — Display data and `target_language` per account; owner reads and updates[cite: 15].
* `user_roles` — Roles (`admin`, `user`), kept separate from `profiles`; owner reads, no client writes[cite: 15].
* `subscriptions` — Stripe subscription state per learner and environment; owner reads, webhook writes[cite: 15].
* `beta_testers` — Tester email addresses with optional expiry; owner check only, server writes[cite: 15].
* `user_devices` — Registered devices for enforcing device limits; owner reads and removes, server registers[cite: 15].
* `ai_tutor_usage` — Daily AI Coach message counter; owner reads, server writes[cite: 15].
* `ai_coach_learner_errors` — Recurring error patterns per language; accessible to signed-in owner[cite: 15].
* `ai_coach_mission_attempts` — Mission attempts, outcomes, and reports; accessible to signed-in owner[cite: 15].
* `ai_coach_learning_activity` — Session summaries; accessible to signed-in owner[cite: 15].

### Learning Progress and Personal Lists
* `course_progress` — Per-course summary and streak; owner access[cite: 15].
* `course_day_progress` — Per-day completion records; owner access[cite: 15].
* `user_grammar_progress` — Grammar topic progress; owner access[cite: 15].
* `saved_words` — Learner's saved vocabulary; owner reads, adds, and deletes[cite: 15].
* `favorites` — Saved lessons; owner reads, adds, and deletes[cite: 15].

### Shared Content, Audio Logs, and Legacy Tables
* `daily_themes` — Daily Dose content by date, language, and position; public read, server writes[cite: 15].
* `word_meanings` — Cached Persian word meanings; public read, server writes[cite: 15].
* `word_power_sets` — Cached vocabulary sets; public read, server writes[cite: 15].
* `grammar_topics`, `grammar_examples` — Grammar curriculum and saved examples; public read, server writes[cite: 15].
* `course_content_cache` — Shared permanent generated content store; server access only[cite: 15].
* `course_audio_generations` — Log of generated clips and songs used for daily caps; server writes[cite: 15].
* `street_items`, `street_progress` — Legacy Street Language content and progress; signed-in read, owner progress[cite: 15].

## Database Functions and Triggers
* `get_my_access()` — Returns verified-email state, trial state, admin/tester flags, plan tier, and `can_use` / `can_use_pro` booleans[cite: 16].
* `has_role(user, role)` — `SECURITY DEFINER` role lookup used by policies to prevent recursive policy lookups and unauthorized privilege escalation[cite: 16, 17].
* `has_active_subscription(user, env)` — Returns whether the learner holds a current subscription in the specified environment (`sandbox` or `live`)[cite: 16, 18].
* `consume_ai_tutor_message(user, limit)` — Atomically increments today's AI Coach message count and reports whether the message is allowed (server-callable only)[cite: 11, 16].
* `handle_new_user`, `handle_user_email_confirmed` — Triggers that provision a learner profile on sign-up and respond to email verification[cite: 16].

## File Storage and Browser Storage
* **Cloud storage bucket (`course-audio`):** Public-read bucket storing sentence audio at `v1/{lang}/{gender}/{hash}.wav` and songs at `music/v2/{lang}/{level}/{slot}.mp3` as immutable files cached for one year[cite: 16].
* **Browser storage (device-local):** Stores study language (`learnLang`), appearance theme, an anonymous visitor ID, device ID, and music completion history (a versioned key recording songs played to completion)[cite: 8, 16]. Clearing browser data resets these local items without affecting account records[cite: 16].

## Source Map
* `src/routes/` — 31 route files covering pages, three course layouts, and the Stripe webhook route[cite: 4, 21].
* `src/components/` — Shell, gates, AI Coach panel, speech/translation UI, and feature folders (`course/`, `grammar/`, `wordpower/`, `adventure/`, `ui/`)[cite: 7, 8, 21].
* `src/lib/*.functions.ts` — 20 modules declaring the 34 server functions[cite: 4, 6, 21].
* `src/lib/*.server.ts` — Server-only engines (`aiTutor`, `aiCoachPrompt`, `specialCourse`, `contextEngine`, `grammar`, `wordPower`, `words`, `adventure`, `cheapAi`, `contentStore`, `stripe`)[cite: 6, 21].
* `src/lib/` (shared) & `src/lib/accessMiddleware.ts` — Curricula, game/sync/progress rules, TTS helpers (`tts`, `ttsKey`), copy modules, and `requireAppAccess` / `requireProAccess`[cite: 6, 8, 9, 13, 21].
* `src/integrations/`, `src/styles.css`, `public/`, `supabase/migrations/` — Generated backend client/types, Midnight Academic design tokens, PWA manifest/service worker/icons, and database migration history[cite: 6, 8, 21].
* `capacitor.config.json`, `scripts/ios-privacy.mjs`, `.github/workflows/ios-build.yml`, `AGENTS.md` — iOS wrapper config, microphone privacy script, macOS/TestFlight workflow, and binding architecture rules[cite: 18, 19, 21].

## Known Technical Debt and Recommendations

| Area | Current State | Recommended Direction |
| :--- | :--- | :--- |
| **Default study language** | Home loader, shared picker, and header resolve language separately[cite: 20]. | Consolidate into one shared module for supported languages and defaults[cite: 20]. |
| **Music catalogue identity** | Songs are identified by position; translated labels use positional lists[cite: 20]. | Use stable song IDs carrying their own localized labels[cite: 20]. |
| **Music revisions** | Saved timings are accepted when line counts match even after track regeneration[cite: 20]. | Bind timings to the exact track and lyric revision[cite: 20]. |
| **Course cache fallback** | Dialogue and exercise generators fall back to older keys independently[cite: 20]. | Centralize revision fallback policy per lesson section[cite: 20]. |
| **Streaks** | Course streak counts UTC completion dates; reminders count local activity days[cite: 20]. | Update summary and day records from one event and keep measures explicit[cite: 20]. |
| **Trial length** | Enforced in `get_my_access()`, while UI countdown/copy are computed separately[cite: 20]. | Return trial duration and expiry from the access function[cite: 20]. |
| **Plan descriptions** | Pricing copy is maintained apart from module gates and references a retired module[cite: 20]. | Drive copy and gates from a single module-to-plan catalogue[cite: 20]. |
| **Audio quotas** | Songs count toward the course-audio cap, but clips do not count toward the song cap[cite: 20]. | Use a shared quota helper with explicit counters[cite: 20]. |
| **Public AI lookups** | Word lookup is public and can trigger AI generation on a cache miss[cite: 9, 20]. | Require sign-in for uncached lookups or cap per visitor[cite: 20]. |
| **Grammar model** | Grammar in Context uses `google/gemini-3.7-flash`, marked deprecated in the gateway catalogue[cite: 12, 20]. | Migrate to a current economical model before retirement (saved lessons remain unaffected)[cite: 20]. |
| **Legacy modules** | Street Language, telephone, and Call a Local code remains after replacement[cite: 7, 20]. | Remove or archive once saved content is no longer needed[cite: 20]. |

## Related Topics
* [[DLingua-System-Architecture]]
* [[Generate-Once-AI-Pipeline]]
* [[Access-Control-and-Security-Model]]
* [[Server-Functions-and-API-Reference]]