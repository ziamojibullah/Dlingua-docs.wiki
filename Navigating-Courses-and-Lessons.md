# Navigating Courses and Lessons

## Overview
This task explains how a learner selects a study language and moves through DLingua's 50-day structured courses (**Special Course**, **Professional Course**, and **Academic Course**) across the web app, installed web app, and iOS wrapper.

## Prerequisites
* A supported web browser, installed web app, or the DLingua iOS app (`dailylingua.aslfront.org`).
* **App access** (a signed-in account with a verified email and an active 7-day trial, an active Basic or Pro subscription, or admin/tester access) to open 50-day course days; public visitors can browse the home screen (`/`) and public topics.

## Step-by-Step Instructions

1. **Choose your target study language**
   * Open the language picker in the application shell (`LanguageSelect.tsx`) or use the home screen language chooser (`/`).
   * Select one of the seven supported languages (**English, French, German, Spanish, Italian, Portuguese, or Arabic**).
   * *Result:* The active study language updates in the `lang` URL parameter and browser storage (`learnLang`). If you are signed in, `profileLanguage.ts` syncs it with `profiles.target_language` (the account setting takes precedence over the local browser value, and an empty account setting adopts your device selection). Right-to-left layout is applied per element when working with Arabic or Persian content.

2. **Open a 50-day course**
   * From the home screen (`/`) or bottom navigation (`AppBottomNav`), select one of the three 50-day course tracks:
     * **Special Course** (`/special-course`)
     * **Professional Course** (`/professional-course`)
     * **Academic Course** (`/academic-course`)
   * *Result:* `CourseHomePage` loads the course overview and tracks your course summary and completed days (`loadCourseProgress`).

3. **Select a course day and level**
   * Choose a day (`/$day`, from day 1 to day 50) and level band. Each day is mapped on the server to a defined communicative task and CEFR band (`courseLessonIdentity.ts`).
   * *Result:* `CourseDayPage` loads that day's lesson pack (`getCoursePack`) along with supporting vocabulary (`getCourseWords`), grammar examples (`getCourseGrammar`), and sentence-game content (`getCourseGame`). A request-sequence guard discards late responses if you switch days or levels quickly.

4. **Complete the seven daily sections in order**
   * Work through the fixed daily sequence one section at a time:
     * Context dialogue
     * Grammar
     * Words
     * Sentence game
     * Right-or-wrong
     * Speaking
     * Daily mission
   * *Result:* Each section loads on demand and must be marked complete before the next section unlocks.

5. **Finish the day to record progress and streak**
   * Complete all seven sections of the day's lesson.
   * *Result:* The app calls `completeCourseDay` to record the completed day (`course_day_progress`) and update your course summary and streak (`course_progress`).

## Related Topics
* [[DLingua-System-Architecture]]
* [[Using-AI-Coach-and-Voice-Features]]
* [[Access-Control-and-Security-Model]]