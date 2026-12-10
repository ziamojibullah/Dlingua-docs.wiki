# Deploying and Operating the App

## Overview
This task explains how maintainers configure environment settings, run automated rule tests and browser checks, publish web updates, build the iOS wrapper, and monitor operational health for **DLingua**.

## Prerequisites
* Access to the DLingua repository, Lovable Cloud / edge worker environment, and CI/CD secrets (for iOS signing and TestFlight uploads).
* Local development tooling (`Bun`, `TypeScript`, `Vite`, and `Capacitor 8`) for running rule tests and mobile builds.
* Review `AGENTS.md` at the project root before modifying caching, AI tiers, audio rules, course identities, or language persistence.

## Step-by-Step Instructions

1. **Configure environment variables and non-secret constants**
   * Ensure server-only secrets (`LOVABLE_API_KEY`, Cloud service key, `STRIPE_SANDBOX_API_KEY`, `STRIPE_LIVE_API_KEY`, `PAYMENTS_SANDBOX_WEBHOOK_SECRET`, `PAYMENTS_LIVE_WEBHOOK_SECRET`) are stored in the server/platform environment and never committed to the repository or exposed to the browser.
   * Configure client-safe values (`VITE_PAYMENTS_CLIENT_TOKEN`, Cloud URL and publishable key) and review non-secret constants in source code (such as AI coach limits, model identifiers, and daily quotas).

2. **Run rule tests and browser checks**
   * Run the 15 rule-test files with the Bun test runner to verify core logic (course identities, grammar copy, lyric alignment, music completion, news translation policy, progress and streaks, right-or-wrong scoring, telephone situations, audio paths, zombie game rules, coach configuration, and language selection).
   * Verify user journeys in an automated browser across phone and desktop viewports before shipping changes.

3. **Publish web changes**
   * Preview code changes during development, then publish front-end updates and deploy back-end changes (server functions and database migrations).
   * Keep in mind that the preview and published app share one backend instance, so test data and live data share that backend environment.

4. **Build and distribute the iOS app**
   * Configure Capacitor (`capacitor.config.json`, app ID `org.aslfront.dailylingua`, display name `DLingua`) and ensure `scripts/ios-privacy.mjs` sets the real-time microphone privacy notice and layout insets below the Dynamic Island.
   * Run `.github/workflows/ios-build.yml` on a macOS runner to produce an unsigned simulator build on every run, and a signed build with TestFlight upload when signing secrets are configured. Because the native shell loads the live site, web updates appear in the iOS app without an App Store resubmission.

5. **Monitor logs and AI credit balance**
   * Monitor server logs for provider errors (which record module and language context without exposing raw provider details to learners) and confirm runtime findings against code before applying fixes.
   * Watch the workspace AI credit balance: if credits reach zero (HTTP 402), new generation pauses while previously cached content and device voice fallbacks continue working.

## Related Topics
* [[DLingua-System-Architecture]]
* [[Generate-Once-AI-Pipeline]]
* [[Data-Model-and-Technical-Debt]]