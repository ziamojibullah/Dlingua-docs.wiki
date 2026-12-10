# Using AI Coach and Voice Features

## Overview
This task explains how a learner interacts with the **DLingua AI Coach**, manages daily message allowances, and uses browser-based speech playback and live voice input during lessons and coaching sessions.

## Prerequisites
* A signed-in DLingua account with a **verified email address** (required by `sendTutorMessage`) and active app access (7-day trial, Basic or Pro subscription, or admin/tester role).
* Browser microphone permission enabled when using live voice input.

## Step-by-Step Instructions

1. **Launch the AI Coach**
   * Open the **AI Coach** launcher in the application shell header (`src/routes/_root.tsx`) or launch it directly from inside an active lesson page.
   * *Result:* The app calls `getCoachHome` to load your recent coaching activity and top recurring error patterns, and calls `getTutorUsage` to display your remaining daily allowance. When launched from a lesson page, your current lesson context (language, level, module, topic, and vocabulary) overrides the general header context.

2. **Select a coaching mode and persona**
   * Choose one of the three coaching modes (**Mission**, **Ask**, or **Method**) and one of the two coach personas (**Sara** or **Daniel**).
   * *Result:* `aiCoachPrompt.server.ts` configures the session prompt with your chosen mode, persona, active lesson context, recent saved words, and learner error history.

3. **Send a message or speak using live voice input**
   * Type a prompt (up to **700 input characters**) or activate microphone speech recognition (`useCoachVoice.ts`) to speak your input live. Voice input is processed directly in the browser and is never uploaded or stored on the server.
   * *Result:* `sendTutorMessage` atomically reserves one message from your daily allowance (`consume_ai_tutor_message`)—**5 messages/day** for free accounts or **50 messages/day** for subscribers, admins, and testers (counted in UTC days)—and streams a structured reply from `openai/gpt-6-astra` (up to **1,100 output tokens** across the last **12 messages** of conversation history). If the AI call fails, your message credit is refunded automatically.

4. **Listen to narrated replies and review vocabulary**
   * Listen as the coach reply is narrated before the text is revealed, then review the target-language response and separate translated vocabulary list.
   * *Result:* Detected errors and mission reports are stored in your learner profile (`ai_coach_learner_errors` and `ai_coach_mission_attempts`) without saving raw voice audio.

5. **Play sentence audio in lessons**
   * Tap the audio button on any course sentence to hear pronunciation (`src/lib/tts.ts`).
   * *Result:* The browser computes the deterministic audio path (`v1/{lang}/{gender}/{sha256-40}.wav`) and plays the cached recording from the public `course-audio` bucket. On a cache miss, `ensureCourseAudio` generates the clip once (up to **600 characters**, capped at **400 new clips per learner per 24 hours**); if the cap is reached or generation fails, playback falls back automatically to your device's built-in speech engine.

## Related Topics
* [[Generate-Once-AI-Pipeline]]
* [[Navigating-Courses-and-Lessons]]
* [[Exploring-Music-Games-and-Daily-News]]