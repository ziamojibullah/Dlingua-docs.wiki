# Exploring Music, Games, and Daily News

## Overview
This task explains how learners use DLingua's interactive practice modules—**Daily Dose** news stories (`/theme/$id`), **Learn by Music** (`/music`), and **Zombie Defense** (`/zombie-defense`)—to build reading, listening, and vocabulary skills in their target language.

## Prerequisites
* A web browser, installed web app, or the DLingua iOS app (`dailylingua.aslfront.org`).
* Public read access allows viewing **Daily Dose** themes and stories and tapping words for short Persian meanings (`lookupWord`); **app access** (signed in with verified email plus trial, Basic/Pro plan, or admin/tester access) is required for **Learn by Music**, **Zombie Defense**, and vocabulary sets (`getWordPower`).

## Step-by-Step Instructions

1. **Read a Daily Dose news lesson**
   * Open the home screen (`/`) to view today's Daily Dose themes (`getTodayThemes`), or navigate directly to a story at `/theme/$id`.
   * Tap any word in the story to look up a short Persian meaning (`lookupWord`).
   * *Result:* Headlines from public BBC RSS feeds are rewritten for your target language and proficiency level on the first daily visit (with full Persian article translations generated only at A1, and tap-to-translate used on other levels). Cached word meanings are served from `word_meanings` or generated once on a cache miss.

2. **Listen and follow lyrics in Learn by Music**
   * Open **Learn by Music** (`/music`) and choose a target language, level, and song slot.
   * Play the track (`music.tsx`) and follow the synced lyric lines displayed one large verse at a time along the audio clock.
   * *Result:* Saved lyrics (`getMusicSong`) and audio tracks (`getMusicSync` / `ensureMusicTrack`, stored at `music/v2/{lang}/{level}/{slot}.mp3`) load from cache or generate once (up to **10 new songs per learner per 24 hours**, with unlimited playback of saved songs). Finishing playback to the end records completion locally on the device (`musicListening.ts`).

3. **Play Zombie Defense listening rounds**
   * Open **Zombie Defense** (`/zombie-defense`) to start a listening challenge (`getZombieWave`).
   * Listen to the spoken sentence before answer choices unlock, then fill in the two-blank sentence before time runs out.
   * *Result:* You play across seven three-minute stages with three lives as the pace increases each minute, accompanied by Web Audio sound effects (`zombieSound.ts`).

4. **Review and save vocabulary**
   * Open **Word Power** (`/word-power`) to browse vocabulary sets by topic area and level (`getWordPower`), or save words and favorite lessons (`/my-words`, `/favorites`) while signed in.
   * *Result:* Vocabulary sets are cached in `word_power_sets`, and personal saved words and favorites are stored under your account (`saved_words` and `favorites`).

## Related Topics
* [[Generate-Once-AI-Pipeline]]
* [[Navigating-Courses-and-Lessons]]
* [[Using-AI-Coach-and-Voice-Features]]
```[cite: 4, 7, 8, 9, 10, 13, 14, 15, 16]

---