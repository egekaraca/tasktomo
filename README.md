<div align="center">

<img src="assets/screenshots/banner.png" alt="Today's plan, the focus timer with Tomo hugging it, and an exam estimate against its target">

# TaskTomo

**An AI-assisted study companion for students: tasks, focus sessions, exam prep and studying together, in one app.**

[![App Store](https://img.shields.io/badge/App_Store-Download-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6760112507)
[![Google Play](https://img.shields.io/badge/Google_Play-Download-34A853?logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.tasktomo.studyapp)
![Platforms](https://img.shields.io/badge/platforms-iOS%20%7C%20iPadOS%20%7C%20Android-lightgrey)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20TR%20%7C%20DE%20%7C%20NL%20%7C%20JA-blue)
[![Website](https://img.shields.io/badge/website-tasktomo.com-FF9600)](https://tasktomo.com)

</div>

> **Note:** TaskTomo is a closed-source product. This repository is a technical showcase that describes what the app does and how it is built. It does not contain the source code.

---

## Screenshots

From version 1.2, with demo data.

| Home | Study room | Target analysis |
|:---:|:---:|:---:|
| <img src="assets/screenshots/home.png" width="240" alt="Home screen"> | <img src="assets/screenshots/study-room.png" width="240" alt="Campfire study room"> | <img src="assets/screenshots/target-analysis.png" width="240" alt="Target analysis for the SAT"> |

| Focus timer | Schedule | Tomo (AI assistant) |
|:---:|:---:|:---:|
| <img src="assets/screenshots/focus-timer.png" width="240" alt="Focus timer"> | <img src="assets/screenshots/schedule.png" width="240" alt="Weekly class schedule"> | <img src="assets/screenshots/tomo-chat.png" width="240" alt="Chat with Tomo, with a mock exam chart"> |

**On iPad**

| Home | Study room | Focus timer |
|:---:|:---:|:---:|
| <img src="assets/screenshots/ipad-home.png" width="240" alt="Home screen on iPad"> | <img src="assets/screenshots/ipad-study-room.png" width="240" alt="Study room on iPad"> | <img src="assets/screenshots/ipad-focus-timer.png" width="240" alt="Focus timer on iPad"> |

---

## About

TaskTomo brings the tools a student usually spreads across several apps into one place: a task planner, a Pomodoro timer, a class timetable with GPA tracking, mock exam tracking, and shared study rooms. An AI assistant called **Tomo** sits on top of all of it. Tomo can see the student's own tasks and statistics and turn a conversation into concrete actions, such as adding a task or starting a focus session, with a single tap.

The app is designed and built solo, from the mobile client and native iOS widgets to the backend, the AI layer, the admin panel and the marketing website.

---

## Features

### Tasks and planning
- Create, edit, complete and reschedule tasks with due dates, times and reminders on a horizontal day calendar.
- A block-based notes editor inside every task, with debounced auto-save.
- An overdue sheet for rescheduling or clearing unfinished work from earlier days.
- A customizable home screen where cards can be reordered or hidden.

### Tomo, the AI study assistant
- A conversational assistant that works with the student's real tasks and statistics.
- Knows the student's classes, exams and recent week, so answers fit the actual plan.
- Replies can carry one-tap **actions** to add, complete or reschedule tasks, or to start a focus session. Deletion is deliberately never offered.
- In-chat charts for focus time, task completion and mock exam trends. The numbers are computed by the app, not by the model.
- Exam coaching with web search, restricted to official sources for each exam and cited inline.
- Stored chat history.

### Exam preparation
- Exam students get a tab of their own, showing the exam's name and the days left. It opens the **Exam Hub**: countdown, target, today's tasks, mock results and tools.
- Seven countries, each exam with its own scoring logic:

| Country | Exams |
|---|---|
| Türkiye | YKS, LGS, KPSS, ALES |
| United States | SAT |
| United Kingdom | GCSE, A level |
| Germany | Abitur, with calendars for all 16 states |
| Netherlands | havo and vwo final exams |
| Japan | 共通テスト (Common Test) |
| India | JEE Main, JEE Advanced, NEET-UG |

- Mock exam logging with trend charts, plus single-subject mocks for YKS and KPSS.
- **Target analysis**: an AI read of all logged mocks against the student's target.
- **University preference list** for YKS: up to 24 programmes, each marked Hard, Target or Safe against the student's score, with PDF, CSV and text export.
- Exam dates are looked up monthly by a scheduled function and can be corrected from the admin panel.

### Classes and grades
- A weekly class timetable with colour-coded courses and an upcoming agenda.
- Term grades for school students, and a full university mode.
- Per-course grade components, credit-weighted GPA (ECTS or US credit hours), and absolute or curved (T-score) grading.
- A "What do I need?" calculator for the average required on remaining exams to reach a target letter grade.
- Syllabus import: upload a syllabus PDF and let AI extract the schedule and grading breakdown.
- Attendance tracking against each course's absence limit.

### Focus and study rooms
- A Pomodoro timer whose completed sessions feed streaks and statistics, with a daily focus goal and an AI-written session debrief.
- **Study until the ice melts:** an alternative timer face where a block of ice melts during the round and releases a collectible. There are 30 items in five sets, and a completed set unlocks a reward.
- A **Live Activity** on the iOS Lock Screen and in the Dynamic Island, with pause and end controls.
- **Matchmaking** that seats a student with others studying something similar, respecting blocks.
- **Study rooms** for up to four people, joined by match, invite or a 6-character code, where members follow a shared group timer or run their own.
- Room intents: members state a goal for the round and confirm at the break whether they finished it.
- Room chat with read receipts, AI translation for members who speak different languages, and moderation tools (rules on first entry, profanity filtering, report and block).
- An illustrated campfire scene with optional ambient sound.

### Social and progress
- Mutual-consent friends, one-to-one messages between friends, presence ("online" or "studying") and room invites.
- Server-calculated XP and levels, a study streak with streak freezes, and unlockable avatars, banners, frames, titles and accent colours.
- **Full themes** (Winter night and Glacier) that change the colours, home decorations, launch screen, notification sounds and, on iOS, the app icon.
- Daily, weekly and monthly statistics and a profile progress board.
- Push and local notifications (reminders, daily plan, streak at risk, exam countdown), each switchable on or off, with adjustable times and quiet hours.

### Account and platform
- Questions-first onboarding, sign-in with email, Google or Apple, and automatically generated usernames.
- **iOS widgets** for the Home Screen and Lock Screen: streak, exam countdown, daily goal, next class, focus, tasks, week and schedule.
- Layouts designed for iPad, Android tablets and the iPhone Duo foldable, not stretched from the phone.
- A readable HTML export of the user's data, and account deletion with re-authentication.
- A web **admin panel** for exam dates, auto-translated broadcasts, and a force-update version gate.
- A multi-language marketing website with a B2B page for institutions.

---

## Tech stack

| Layer | Technologies |
|---|---|
| Mobile client | React Native 0.88, React 19.3, Expo SDK 58 (managed workflow, custom dev client), React Compiler, TypeScript 6.0 (strict) |
| Navigation & state | Expo Router (file-based); domain-split React Context providers |
| UI | Reanimated 4, Skia, Gesture Handler, custom UI kit and theming (light/dark, unlockable palettes), Lucide icons |
| Native iOS | Swift and SwiftUI: WidgetKit extension, ActivityKit Live Activity, local Expo modules |
| Localization | i18next, react-i18next, expo-localization |
| Backend | Firebase Auth, Cloud Firestore, Cloud Functions (2nd gen, Node 22, TypeScript), Cloud Storage, Firebase Hosting, App Check |
| AI | Anthropic Claude API (Claude Sonnet 5 for Tomo's chat, Claude Sonnet 4.6 for target analysis, Claude Haiku 4.5 for fast tasks), server-side web search tool |
| Web | Vite + Preact (study web app), static HTML/JS (admin panel, marketing site) |
| Monitoring & delivery | Sentry, EAS Build, EAS Submit, EAS Update (over-the-air updates) |
| Payments | RevenueCat (integrated, currently switched off) |

---

## Architecture

```mermaid
flowchart LR
    subgraph Client
        A[React Native app<br/>context providers + offline outbox]
        W[Admin panel & web apps]
    end

    subgraph Firebase
        FS[(Cloud Firestore<br/>+ security rules)]
        CF[Cloud Functions<br/>callables, triggers, scheduled jobs]
        ST[(Cloud Storage)]
    end

    AI[Anthropic Claude API]

    A -- real-time listeners,<br/>rules-checked writes --> FS
    A -- callables --> CF
    W --> CF
    CF --> FS
    FS -- triggers --> CF
    CF -- AI proxy --> AI
    A --> ST
```

The client is a thick React Native app. Each domain (tasks, timer, courses, exams, rooms, friends, notifications and so on) has its own context provider that exposes typed actions; those backed by Firestore subscribe in real time.

The backend follows one rule: **anything that grants value or costs money goes through Cloud Functions, never through direct client writes.** Firestore security rules authorize the data the client owns directly (tasks, courses, profile basics, social edges, room membership). XP, levels, streaks, AI calls, matchmaking and push delivery are handled on the server. Firestore triggers take care of side effects such as push notifications and public profile mirroring, and scheduled functions clean up stale rooms and aggregate activity.

### How an AI action works

1. The student asks Tomo something, for example to plan their week.
2. The app builds a dated snapshot of the student's tasks. Each task gets a short reference (`t1`, `t2`, ...) instead of its database ID.
3. The request goes to a single authenticated **AI proxy** function. The API key never leaves the server.
4. The proxy validates the request, applies budgets and quotas, and calls Claude.
5. Claude answers in prose plus a structured action block.
6. The app validates every action. Dates and times are checked, and any action that points to a reference not in the snapshot is dropped as invented.
7. Valid actions appear as one-tap buttons. Tapping one writes the change (or queues it offline), and the real-time listeners update every screen.

---

## Engineering highlights

**Server-authoritative progression.** XP, levels, study minutes, streaks and streak freezes can only be written by the server. Claimed focus time is checked against real elapsed time, and task completion only counts when the task actually changes state, so progress cannot be inflated from a modified client.

**Layered AI cost control.** The AI proxy applies a policy per feature (allowed models, answer length, whether a PDF is accepted), caps on input and PDF size, per-feature quotas, a per-user daily cap, and an app-wide daily ceiling with a manual kill-switch. A failed upstream call refunds the user's quota. When the AI provider is unreachable, the app says the feature is temporarily offline instead of blaming the student's limit.

**Grounded AI output.** The model never sees database IDs, never receives a delete action, and cannot produce chart data. Charts are rendered from the same functions the statistics screen uses, so the assistant and the stats screen can never disagree.

**Offline-first on the Firebase JS SDK.** A custom local-first layer keeps a persistent outbox of pending changes, a cached task list for offline startup, and an overlay that shows pending changes immediately. On reconnect the queue is replayed in order, including the server-side callables.

**Real-time study rooms.** Room data is readable by members only, and security rules let each user insert or edit only their own membership entry within the room's capacity. Read receipts use one "last read" timestamp per member instead of one write per message, and a scheduled job removes orphaned message subcollections.

**Native widgets fed by facts, not by timers.** The app writes one snapshot of dated facts (minutes per day, class times, tasks, the timer's end) to a shared App Group. SwiftUI works out "today" for each timeline entry, so widgets stay correct after midnight without the app running.

**One codebase, many screen shapes.** Layout decisions follow the window size, not the device name, so the same screens adapt to phones, tablets, split view and a foldable that changes size mid-session.

**Attested clients.** Firebase App Check is enforced on the app's callable functions, Firestore and Storage, on top of authentication and security rules.

**Local-day streaks.** Streaks follow the student's own midnight rather than UTC, which matters for late-night studying. The client-supplied date is clamped on the server so a modified client cannot invent extra days.

**Safe social features.** Friendships require mutual consent, direct messages require an existing friendship and no block on either side, and presence shows only whether a friend is studying, never which room they are in.

**Shipping switched off.** Unreleased features such as leagues, quests and custom timers sit behind feature flags, with server-side switches where they grant value, so finished work can ship dark. A force-update gate managed from the admin panel sets minimum and latest builds, and EAS Update delivers JavaScript fixes over the air.

---

## Testing and release

- **Client tests:** more than 1,250 Jest tests covering pure logic such as AI action extraction, the offline outbox, GPA and grading, exam scoring, widget snapshots, onboarding and username rules.
- **Backend tests:** more than 330 Jest tests for awards, streaks and freezes, leagues, matchmaking, quotas, AI proxy policy and exam date lookups.
- **Security rules:** around 100 checks against the Firestore and Storage emulators, replaying the app's real writes and forged versions of them.
- **Store screenshots:** scripted. A runner seeds local emulators with a demo student per country, drives the app through its screens on dedicated simulators and composes the store images, without touching production.
- **Static checks:** ESLint, TypeScript strict mode and Knip for dead code.
- **Release:** EAS Build profiles for development, preview and production, EAS Submit for store submission, and EAS Update channels for over-the-air fixes. Each version is developed on a release branch and tagged when it ships.

---

## Localization

TaskTomo is available in **English, Turkish, German, Dutch and Japanese**. The UI, notifications and AI prompts are all localized, and the device language is detected automatically. Notifications are stored as translation keys, so each device renders them in its own language.

---

## Status and roadmap

TaskTomo is live on the App Store and Google Play, and its core features are free. The current release is **1.2** (December 2026).

| Version | Highlights |
|---|---|
| 1.2 | Exam support for five more countries, Japanese, the exam tab, the ice collection, winter themes, notification sounds |
| 1.1.1 | Home and Lock Screen widgets, Live Activity, a calmer look and a new icon |
| 1.1 | Study room matchmaking, a redesign of every screen, iPad, tablet and iPhone Duo layouts |

In progress:
- **TaskTomo Study:** a tutor that solves a question hint by hint and turns lecture notes into an interactive lesson, in the app and on the web.
- **TaskTomo+:** an optional subscription with higher AI allowances.
- **Weekly leagues and quests:** built and tested, behind feature flags.

---

## Author

Designed and developed by **Ege Karaca**, Computer Engineering student at TED University.

[LinkedIn](https://www.linkedin.com/in/egekaraca) · [Email](mailto:karacaegee1@gmail.com)
