<div align="center">

<a href="./README.md"><img alt="English (current)" src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-Current-26A5E4?style=for-the-badge" /></a>
<a href="./README.fa.md"><img alt="فارسی" src="https://img.shields.io/badge/%F0%9F%87%AE%F0%9F%87%B7%20%D9%81%D8%A7%D8%B1%D8%B3%DB%8C-View-6e7781?style=for-the-badge" /></a>

</div>

<div align="center">

<img src="assets/banner.jpg" alt="Personal Progress Tracker banner" width="640" />

<br/>

<img src="assets/logo.png" alt="Personal Progress Tracker logo" width="110" />

# Personal Progress Tracker

**You Can Do it · A crafted studio for goals, habits, streaks, and focused time**

A bilingual, installable PWA for daily activity tracking, goal progress, daily rituals, focus sessions, and editorial weekly reviews.

<p>
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=0B1117" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img alt="Firebase Auth and Firestore" src="https://img.shields.io/badge/Firebase-Auth_%26_Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=181512" />
  <img alt="Installable PWA" src="https://img.shields.io/badge/PWA-Installable-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" />
  <img alt="402 of 402 automated tests passing" src="https://img.shields.io/badge/Automated%20Tests-402%20of%20402%20Passing-1BC4B8?style=for-the-badge&logo=checkmarx&logoColor=white" />
  <img alt="Private Source" src="https://img.shields.io/badge/Source-Private-6e7781?style=for-the-badge&logo=github&logoColor=white" />
</p>

<p>
  <a href="https://personal-progress-tracker-nu.vercel.app/"><img alt="Live Demo" src="https://img.shields.io/badge/Live%20Demo-personal--progress--tracker--nu.vercel.app-D8B87B?style=for-the-badge&logo=vercel&logoColor=181512" /></a>
</p>

<p><sub>Note: The live link opens the public app. Choose <b>Try Live Demo</b> for a one-click tour with sample data; no sign up and no secrets required.</sub></p>

</div>

---

## Overview

**Personal Progress Tracker** (titled **You Can Do it** inside the app) is a bilingual, installable progressive web app that turns daily effort into a clear and calm record. The December 2026 release rebuilds the workspace as a seven-part multi-view studio inspired by the calm craft of Things 3, Linear, Amie, and Sunsama: Today, Overview, Streaks & Badges, Goals, Activities, Insights, and the fullscreen Focus Room. Each view opens on its own, so nothing important is buried under an endless scroll. The latest release (service worker cache `ppt-static-v24`) adds weekly and monthly multi-goal recap share cards, instant 1080 × 1350 achievement cards for completed goals and 7, 14, 21, 30, 60, and 100 day streak milestones, a one-line evening journal with seven-day history inside Daily Shutdown, 52 editorial gouache and ink avatars (22 women, 22 men, and 8 matching objects) with a four-tab picker, zero-halo opaque theme surfaces across all eight themes, clean em and en dash display, and an in-app service worker update bar, and the automated suite now stands at 402 of 402 passing tests. The release before it added eight curated themes inside a collapsible Profile accordion, an interactive starter checklist and two-tab Quick Guide, sub-hour goals, a Jalali goal calendar for both start and deadline days, a local-first daily checklist with date, priority and duration, self-hosted Vazirmatn Persian typography that keeps every ZWNJ crisp, a calm auth loading splash, and natural time-of-day Persian greetings. Earlier releases added Personal Challenges with PNG share cards, calm Rest Days inside the consistency heatmap, an hourly timeboxing grid, local-first daily ritual sync with JSON backup and restore, an unscheduled task inbox with one-tap Focus Now, and a mobile heatmap polish pass.

A Daily Ritual anchors the day with Plan Today and Daily Shutdown, including one-tap rollover of unfinished priorities to tomorrow and a one-line evening journal with a seven-day recent-lines strip. Goals and priorities display circular progress rings, and the Goals view pairs them with a Jalali goal calendar that marks both start days and deadlines. A floating Quick Add button opens an instant composer, Linear-style keyboard shortcuts cover the whole workspace, seamless frameless empty states keep quiet days beautiful, and a subtle architectural grid with paper grain adds depth without noise. Eight curated editorial themes, four dark and four light and folded into a collapsible accordion in the Profile Appearance tab, with zero-halo opaque surface tints in every theme, alongside a bespoke basalt and brushed gold compass identity give the product an editorial character that feels personal rather than generic.

The live product runs at [personal-progress-tracker-nu.vercel.app](https://personal-progress-tracker-nu.vercel.app/). Source: private repository (source code kept private). This repository is the bilingual showcase of the finished product: interface, design language, capabilities, and engineering discipline.

---

## New in the Latest Release

The latest release (service worker cache `ppt-static-v24`) brings weekly and monthly multi-goal recap cards, instant goal and streak achievement cards, the one-line evening journal, 52 editorial avatars with a four-tab picker, zero-halo opaque theme surfaces, and an in-app update bar, and the automated suite now stands at 402 of 402 passing tests.

### Weekly and Monthly Multi-Goal Recap Cards

| Feature | Details |
|---|---|
| **Recap share card** | A 1080 × 1350 editorial PNG with focus time, active days, current streak, and up to five completed goals for the chosen week or month |
| **Overflow and fallback** | A sixth or later completed goal folds into a calm `+N` overflow chip; when no goal is complete yet, the card surfaces up to five top in-progress goals instead |
| **Weekly or Monthly toggle** | A quiet Weekly or Monthly toggle in the recap modal, reachable from the Insights and Goals views |
| **Eight palettes, RTL and LTR** | The same eight theme palettes and bilingual captions with RTL and LTR layout, a live preview, one-tap PNG download, and native file sharing where supported |

### Achievement Cards for Goals and Streak Milestones

| Feature | Details |
|---|---|
| **Completed goal card** | Finishing a goal at 100% offers an instant 1080 × 1350 card with the goal title, completion date, total logged time, and the compass medallion |
| **Streak milestone cards** | 7, 14, 21, 30, 60, and 100 day streak milestones celebrate with a matching achievement card and a quiet toast prompt instead of a noisy popup |
| **Share or keep** | PNG download and native file sharing where the browser supports it, drawn with Canvas 2D in the active language and eight palette options |

### One-Line Evening Journal

| Feature | Details |
|---|---|
| **Inside Daily Shutdown** | A single calm line closes the day alongside the shutdown summary; an empty state invites a short note without pressure |
| **Seven-day history** | A quiet recent-lines strip gathers the last seven evening lines with their Jalali dates |
| **Local-first and sync** | Saved on the device first, synced to owner-only Firestore documents, and included in JSON backup and restore while earlier version 1 backups stay valid |

### 52 Editorial Avatars and a Four-Tab Picker

| Feature | Details |
|---|---|
| **52 gouache and ink avatars** | 44 editorial portraits (22 women and 22 men) plus 8 matching gouache and ink object emblems, all drawn in the same warm palette |
| **Four-tab filter** | All, Women, Men, and Objects tabs switch the roster instantly inside the Profile avatar picker |
| **Legacy care** | Four earlier emblem IDs stay valid for existing accounts, so no saved avatar breaks |

### Opaque Theme Surfaces and Clean Display

| Feature | Details |
|---|---|
| **Zero-halo surfaces** | Accent tiles, chips, and status pills are painted with opaque tints across all eight themes (four dark and four light), so no glow or halo bleeds into the surface |
| **Clean em and en dash display** | A display sanitizer (`stripEmDashes`) cleans em and en dashes in titles and captions so imported text reads calmly in both languages, while stored data stays untouched |
| **Held by tests** | Automated tests check the opaque tint tokens, the dash sanitizer, and the 22/22 gender balance of the avatar roster |

### In-App Service Worker Update Bar

| Feature | Details |
|---|---|
| **Polite waiting worker** | A new service worker (`ppt-static-v24`) waits instead of swapping silently; the app checks gently on open and visibility change |
| **Opaque bottom bar** | A calm new-version bar appears above the workspace with a single Update action |
| **One-shot reload** | Tapping Update sends `SKIP_WAITING` and reloads exactly once through a reload guard, so no reload loop can happen |

### Eight Curated Themes and a Collapsible Accordion

The theme registry grows from four to eight balanced themes, four dark and four light: Espresso Studio (default), Forest Night, Obsidian Slate, Burgundy Lounge, Linen Paper, Slate Editorial, Warm Alabaster, and Nordic Mist. The full palette table lives in the themes section below.

| Detail | Behavior |
|---|---|
| **Collapsible theme accordion** | The Profile Appearance tab now shows one calm row with the active swatch and theme name; tapping it unfolds the full picker grouped into Dark and Light sections |
| **Keyboard and focus care** | The accordion trigger exposes `aria-expanded`, closes with `Escape`, and returns focus to the trigger after a keyboard selection |
| **Instant application** | A choice applies immediately across dashboard, modals, login screen, Focus Room, Weekly Edition, share card palettes, and the PWA status bar color |
| **Command palette** | Every theme is reachable from `Ctrl+K` by name in both languages |

### Calm Starter Checklist and Two-Tab Quick Guide

| Feature | Details |
|---|---|
| **Interactive starter checklist** | A slim editorial card on Today for brand new accounts with three gentle steps: add a first priority or goal, try a short Focus Room session, and start a 7-day challenge |
| **Self-completing progress** | Steps are checked automatically as the matching action happens, can be ticked manually, persist per user under `ppt-onboarding-<scope>`, and dismiss with one tap |
| **Never intrusive** | The card never opens on its own, stays out of the way once all three steps are done or dismissed, and is hidden in demo mode |
| **Two-tab help modal** | Pressing `?` opens a single modal with Quick Guide and Keyboard shortcuts tabs; the Quick Guide covers Today and Timebox, Focus Room, Streaks and Challenges, and JSON Backup and offline use |
| **Show checklist again** | The Quick Guide offers a one-tap "Show starter checklist again" action for anyone who wants the checklist back |

### Goals, Daily Checklist and Persian Typography

| Feature | Details |
|---|---|
| **Sub-hour goals** | Goals can be measured in minutes or hours with 15, 20, 30, and 45 minute quick presets; a 20 minute goal reads "20 min" instead of rounding down to "0 h" |
| **Goal start and deadline calendar** | The Jalali goal calendar marks both goal start days (emerald) and deadline days (amber) with distinct dots, a legend, and a grouped day list that jumps to the matching goal |
| **Local-first daily checklist** | Checklist items now carry a Tehran date, a low, medium, or high priority, and an optional duration with 15, 20, 30, and 45 minute chips |
| **Edit, move, and sync** | Items can be edited inline, moved to tomorrow with one tap, and stay local-first in localStorage before syncing to Firestore, with unsynced local edits always winning |
| **Self-hosted Vazirmatn** | Vazirmatn is self-hosted as local woff2 files, together with Inter, JetBrains Mono, and Playfair Display, so Persian shaping and ZWNJ half-spaces stay crisp without a third-party font request |
| **Natural Persian greetings** | Time-of-day greetings now read naturally in Persian (صبح بخیر، ظهر بخیر، عصر بخیر، شب بخیر، بامداد بخیر), with late night distinct from night |
| **Calm auth loading splash** | While the stored session is restoring, a quiet splash shows the emblem, the app title, a gold progress hairline, and a short note, with a soft 4 second timeout so no visitor can hang |

---

## Latest Release Gallery

<table align="center">
  <tr>
    <td align="center"><img src="assets/screenshots/avatar-picker-portraits.webp" alt="Profile avatar picker with All, Women, Men, and Objects tabs and 52 editorial gouache and ink avatars" width="820" /><br/><sub><b>Avatar picker</b> · 52 editorial avatars with All, Women, Men, and Objects tabs</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/avatar-picker-objects.webp" alt="Objects tab of the avatar picker showing eight gouache and ink object emblems" width="820" /><br/><sub><b>Object emblems</b> · eight gouache and ink objects in the Objects tab</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/evening-journal-mobile.webp" alt="Daily Shutdown on mobile with the one-line evening journal and a seven-day recent-lines strip" width="190" /><br/><sub><b>Evening journal</b> · one-line journal and seven-day strip in Daily Shutdown</sub></td>
    <td align="center"><img src="assets/screenshots/recap-modal-mobile.webp" alt="Monthly recap modal on mobile with Weekly and Monthly tabs, eight palettes, and a live card preview" width="190" /><br/><sub><b>Recap modal</b> · Weekly and Monthly tabs, eight palettes, live preview</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/achievement-goal-card.webp" alt="Achievement share card for a completed goal at 100 percent in the Espresso Studio palette" width="230" /><br/><sub><b>Goal achievement card</b> · 1080 × 1350 PNG for a completed 100% goal</sub></td>
    <td align="center"><img src="assets/screenshots/recap-monthly-card.webp" alt="Monthly multi-goal recap share card with focus time, active days, streak, and four completed goals" width="230" /><br/><sub><b>Monthly recap card</b> · 1080 × 1350 PNG with four completed goals</sub></td>
  </tr>
</table>

---

## Challenges, Rest Days, Timeboxing and Backup

An earlier release brought a complete personal challenge system, calm rest days that protect a streak, an hourly timeboxing grid, local-first daily ritual sync with JSON backup and restore, an unscheduled task inbox with one-tap Focus Now, and a mobile heatmap polish pass.

<table align="center">
  <tr>
    <td colspan="2" align="center"><img src="assets/screenshots/today-timebox.webp" alt="Today view with the hourly timeboxing grid from 06:00 to 23:00 and a live current time line" width="820" /><br/><sub><b>Hourly timeboxing grid</b> · 06:00 to 23:00 blocks with a live current time line</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/challenges-widget.webp" alt="Personal Challenges panel with three quick start templates, a custom challenge creator and progress rings" width="410" /><br/><sub><b>Personal Challenges</b> · 7, 14 and 21 day templates, custom creator and progress rings</sub></td>
    <td align="center"><img src="assets/screenshots/inbox-focus-now.webp" alt="Unscheduled task inbox with one-tap Focus Now and schedule buttons" width="410" /><br/><sub><b>Unscheduled Tasks Inbox</b> · one-tap Focus Now and schedule</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/profile-backup.webp" alt="JSON backup and restore tab inside the Profile panel" width="410" /><br/><sub><b>JSON Backup and Restore</b> · profile tab with preview before restore</sub></td>
    <td align="center"><img src="assets/screenshots/challenge-share-card.webp" alt="Challenge PNG share card at 1080 by 1350 drawn with Canvas 2D" width="230" /><br/><sub><b>Challenge share card</b> · 1080 × 1350 PNG with eight palettes and RTL or LTR layout</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/mobile-heatmap-rest-day.webp" alt="Mobile consistency heatmap with centered grid, a calm rest day marker and stacked stat cards" width="190" /><br/><sub><b>Rest days and mobile heatmap</b> · calm rest days with stacked stat cards</sub></td>
    <td align="center"><img src="assets/screenshots/mobile-challenges-english.webp" alt="Personal Challenges in English on a mobile screen" width="190" /><br/><sub><b>Challenges in English</b> · full LTR mobile parity</sub></td>
  </tr>
</table>

### Personal Challenges, Rest Days and Timeboxing

| Feature | Details |
|---|---|
| **Quick start templates** | Three one-tap challenge templates: a 7-day Daily 30 minute study or focus, a 14-day Plan the day and nightly shutdown, and a 21-day Build a daily habit |
| **Custom challenges** | Create a challenge with its own title, short note, and 7, 14, or 21 day duration, up to 24 challenges in the list |
| **Progress ring and day grid** | A circular progress ring, a live `x of y days` counter, and a clickable day grid for marking or unmarking each day inside the challenge window |
| **Edit and delete** | Rename a challenge or update its note inline, and remove it with a calm confirmation step |
| **Challenge PNG share card** | A pure Canvas 2D card at 1080 × 1350 with RTL and LTR layout, eight theme palettes, progress ring, day grid, and one-tap PNG download |
| **Rest days (streak freeze)** | Up to two calm rest days per month inside the consistency heatmap; a rest day preserves the active streak without inflating active days or XP, and a recent rest day can be removed |
| **Hourly timeboxing grid** | An Amie-inspired day grid from 06:00 to 23:00 with a live current-time line, up to 12 blocks, 15, 30, 45, 60, or 90 minute durations, overlap protection, and optional links to priorities and goals |
| **Mobile heatmap polish** | The 112-day grid stays dead-center on small screens, the gold Today ring is never clipped, and the stat cards stack vertically with full labels in both Persian and English |

### Local-First Sync, JSON Backup and Unscheduled Inbox

| Feature | Details |
|---|---|
| **Local-first daily ritual sync** | Daily rituals and timebox blocks save on the device first and sync to Firestore under an owner-only ruleset, where each person can read and write only their own dated documents |
| **JSON backup and restore** | A Backup tab inside Profile exports the workspace as a versioned JSON file and restores it with a preview summary before anything changes |
| **Backup coverage** | Goals, activities, categories, daily rituals, timebox blocks, inbox items, challenges, streak freezes, and settings; restore merges into the current account and leaves other accounts untouched |
| **Backward compatibility** | Earlier backup files that predate inbox items, challenges, or rest days remain valid and restore cleanly |
| **Private by design** | Backup files never include passwords, tokens, or API keys, and a calm note under the card states this plainly |
| **Unscheduled task inbox** | A task inbox for things without a date: add a task with an estimated duration of 15, 30, 45, 60, or 90 minutes, up to 20 items |
| **Focus Now** | One tap on Focus Now in the inbox, today's priorities, or a timebox block opens the Focus Room pre-filled with that task and its duration |
| **Schedule from inbox** | Convert an inbox item into a timebox block at a chosen start hour and clear it from the inbox |

---

## Live Product Screenshots

<table align="center">
  <tr>
    <td colspan="2" align="center"><img src="assets/screenshots/today-espresso-studio.webp" alt="Today workspace in Espresso Studio with Daily Ritual bar, priority rings and Quick Add button" width="820" /><br/><sub><b>Today workspace</b> · Espresso Studio, Daily Ritual bar, priority rings and Quick Add</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/goals-progress-rings.webp" alt="Goals view with circular progress rings and Jalali deadline calendar" width="410" /><br/><sub><b>Goals</b> · circular progress rings and deadline calendar</sub></td>
    <td align="center"><img src="assets/screenshots/today-english-ltr.webp" alt="English LTR dashboard in live demo mode" width="410" /><br/><sub><b>English LTR workspace</b> · live demo mode</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/today-linen-paper.webp" alt="Linen Paper theme with the theme picker in the Profile Appearance tab" width="410" /><br/><sub><b>Linen Paper theme</b> · Appearance tab inside Profile</sub></td>
    <td align="center"><img src="assets/screenshots/today-empty-state.webp" alt="Frameless seamless coffee cup empty state on the Today view" width="410" /><br/><sub><b>Frameless empty state</b> · seamless coffee cup etching</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/daily-ritual-plan.webp" alt="Plan Today modal for choosing up to three priorities" width="410" /><br/><sub><b>Plan Today</b> · choose up to three priorities</sub></td>
    <td align="center"><img src="assets/screenshots/daily-ritual-shutdown.webp" alt="Daily Shutdown modal with summary, note and rollover to tomorrow" width="410" /><br/><sub><b>Daily Shutdown</b> · review, note and roll unfinished priorities to tomorrow</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/keyboard-shortcuts.webp" alt="Linear-style keyboard shortcuts cheat sheet modal" width="410" /><br/><sub><b>Keyboard shortcuts</b> · Linear-style cheat sheet</sub></td>
    <td align="center"><img src="assets/screenshots/quick-add-composer.webp" alt="Things 3-style Quick Add composer for activities and goals" width="410" /><br/><sub><b>Quick Add</b> · instant composer for activities and goals</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/login-mobile.webp" alt="Clean mobile sign in with Google, email and password with show or hide eye toggle" width="190" /><br/><sub><b>Clean sign in</b> · Google and email/password with show/hide eye toggle</sub></td>
    <td align="center"><img src="assets/screenshots/mobile-today-nav.webp" alt="Native mobile shell with five-tab bottom navigation and floating add button" width="190" /><br/><sub><b>Mobile shell</b> · five-tab bottom navigation and floating add button</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/badges-sheet.jpg" alt="Eight matte ceramic and gold achievement badges" width="410" /><br/><sub><b>Achievement cabinet</b> · eight matte ceramic and gold badges</sub></td>
    <td align="center"><img src="assets/screenshots/avatars-sheet.jpg" alt="Editorial gouache and ink avatar sheet" width="330" /><br/><sub><b>Avatar art</b> · gouache and ink editorial portrait style</sub></td>
  </tr>
</table>

---

## Key Highlights

| Highlight | Details |
|---|---|
| **Multi-View Workspace** | Seven calm surfaces: Today, Overview, Streaks & Badges, Goals, Activities, Insights, and the fullscreen Focus Room, each loaded on its own with no endless scrolling |
| **Daily Ritual** | Plan Today picks up to three priorities from active goals; Daily Shutdown reviews the day, takes a one-line evening journal entry with seven-day history, and rolls unfinished priorities over to tomorrow |
| **Circular Goal Rings** | Animated SVG progress rings on today's priorities and goal cards, paired with a Jalali goal calendar on the Goals view that marks both start days and deadlines |
| **Starter Checklist and Quick Guide** | An interactive three-step starter checklist on Today for new accounts and a two-tab help modal opened with `?`, holding the Quick Guide and the Keyboard shortcuts cheat sheet |
| **Local-First Daily Checklist** | Checklist items with a Tehran date, low, medium, or high priority, and optional duration; inline edit, move to tomorrow, and Firestore sync where local edits win |
| **Sub-Hour Goals** | Goal targets in minutes or hours with 15, 20, 30, and 45 minute presets, so a 20 minute goal reads "20 min" instead of "0 h" |
| **Persian Typography and Greetings** | Self-hosted Vazirmatn, Inter, JetBrains Mono, and Playfair Display that keep ZWNJ half-spaces crisp, plus natural time-of-day Persian greetings |
| **Calm Auth Splash** | A quiet emblem splash with a gold hairline while the stored session restores, with a soft 4 second timeout so no visitor can hang |
| **Quick Add Composer** | A floating accent button opens a Things 3-style composer for an activity with 15, 25, 45, or 60 minute presets or a brand new goal with hour, minute, or day targets and 15, 20, 30, and 45 minute presets for sub-hour goals |
| **Keyboard Shortcuts** | Linear-style two-key chords (`G` then `T O S G A I F`), single keys (`C`, `P`, `R`, `?`), a calm two-tab help modal with Quick Guide and Keyboard shortcuts, and the `Ctrl+K` command palette |
| **Eight Curated Themes** | Espresso Studio (default), Forest Night, Obsidian Slate, Burgundy Lounge, Linen Paper, Slate Editorial, Warm Alabaster, and Nordic Mist, four dark and four light, tucked inside a collapsible accordion in the Profile Appearance tab and applied instantly everywhere |
| **Seamless Empty States** | A frameless coffee cup etching on quiet days and a subtle architectural grid with paper grain behind the workspace |
| **Clean Auth and Privacy** | Google Sign-In plus email and password with a monoline show/hide eye toggle, no public user listing, and an instant live demo on the web |
| **Focus Room** | Fullscreen gold dial timer with session lengths, a session goal, and offline Web Audio ambient sounds: Rain, Fireplace, and Brown Noise |
| **Weekly Edition** | A magazine-style weekly report with sessions, deep hours, goals touched, weekly cadence chart, highlight of the week, and a note for next week |
| **Shareable PNG Card** | A 1080 × 1350 collection card drawn with Canvas 2D, ready to copy or download with avatar, streak, heatmap, and badges |
| **Achievement and Recap Cards** | Instant 1080 × 1350 cards for completed 100% goals, 7, 14, 21, 30, 60, and 100 day streak milestones, and weekly or monthly multi-goal recaps with focus time, active days, current streak, up to five completed goals plus `+N` overflow, a calm in-progress fallback, and a Weekly or Monthly toggle |
| **Evening Journal** | A one-line evening journal inside Daily Shutdown with a calm seven-day recent-lines strip, local-first saving, Firestore sync, and JSON backup compatibility |
| **52 Editorial Avatars** | 44 gouache and ink portraits (22 women and 22 men) plus 8 matching object emblems, with an All, Women, Men, and Objects filter in the Profile avatar picker |
| **Zero-Halo Themes and Clean Display** | Opaque tint tokens across all eight themes so no glow or halo bleeds into tiles, chips, or status pills, plus `stripEmDashes` display cleaning for em and en dashes |
| **Achievement Cabinet** | Eight matte ceramic and gold badges up to 90-Day Mastery with `×N` repeat counters, plus 52 editorial avatars with a four-tab picker |
| **Installable PWA and Web Push** | Home screen install, service worker app shell with static asset caching (`ppt-static-v24`), an in-app new-version bar with one-tap update, local timer alerts, and VAPID Web Push streak reminders |
| **Native Mobile Shell** | One-row top bar, five-tab bottom navigation (Today, Focus, Tasks, Goals, Profile), and a grouped drawer for tools and themes |
| **Bilingual and Zero-VPN** | Full Persian (RTL) and English (LTR) experience with Jalali dates, and a same-origin Firebase proxy that needs no VPN |
| **Personal Challenges** | 7, 14 and 21 day challenges with three quick start templates, a custom challenge creator, progress rings, a clickable day grid, edit and delete, and a 1080 × 1350 PNG share card |
| **Rest Days (Streak Freeze)** | Up to two calm rest days per month inside the consistency heatmap that preserve the active streak without inflating active days or XP |
| **Hourly Timeboxing Grid** | A 06:00 to 23:00 day planner with a live current-time line, 15 to 90 minute blocks, and optional links to priorities and goals |
| **Local-First Sync and JSON Backup** | Daily rituals and timebox blocks sync to owner-only Firestore documents, and a Profile backup tab exports or restores the full workspace as a versioned JSON file |
| **Unscheduled Inbox and Focus Now** | A task inbox for unscheduled work with estimated durations, one-tap Focus Now into the Focus Room, and one-tap scheduling into the timebox grid |
| **Verified Reliability** | 402 of 402 automated unit tests passing across challenges, rest days, timeboxing, inbox, backup and sync, rituals and the evening journal, achievement cards and streak milestones, weekly and monthly recap cards, service worker updates, 52 avatars, dash cleaning, zero-halo theme tints, rings, sub-hour goals, goal calendar, shortcuts, quick add, themes and the accordion picker, starter checklist, quick guide, daily checklist, Persian text and ZWNJ, auth splash, auth privacy, admin quotas, gamification, localization, notifications, PWA, and security |

---

## Multi-View Workspace

| View | What it holds |
|---|---|
| **Today** | Natural time-of-day greeting, minutes today, current streak, level, the calm starter checklist for new accounts, the Daily Ritual bar, the hourly timeboxing grid with a live current-time line, the unscheduled task inbox with Focus Now, today's priorities with circular progress rings, quick actions, and the frameless empty state on quiet days |
| **Overview** | A single calm progress summary that answers how the week and the month are going at a glance |
| **Streaks & Badges** | The 112-day consistency heatmap with calm rest days, current and best streak, level progress ring, XP, the eight-badge cabinet, and the Personal Challenges panel with its day grid and PNG share card |
| **Goals** | Filter tabs by time status and tier, a stats strip, the Jalali calendar marking goal start days and deadlines, goal cards with circular rings and sub-hour or multi-hour targets, progress totals, colors, categories, and subtasks |
| **Activities** | Fast activity logging with duration, date, category, and goal link, the searchable history, and the local-first daily checklist with date, priority, and duration |
| **Insights** | The magazine-style Weekly Edition with charts and a printable monthly PDF report, next to the Jalali monthly calendar |
| **Focus Room** | A fullscreen distraction-free timer with the gold dial, calibrated tick marks, session goal, and offline ambient soundscapes |

---

## Daily Ritual and Circular Goal Rings

| Element | Details |
|---|---|
| **Plan Today** | Pick up to three priorities from active and unfinished goals; every row shows its progress ring, a live `2 / 3` counter, a gentle limit message, and clear or update actions |
| **Daily Ritual bar** | A quiet editorial bar inside Today with two halves for Plan Today and Daily Shutdown; planned and closed states show a calm check and nothing pops open on its own |
| **Daily Shutdown** | Today's logged minutes, finished priorities, current and best streak, an optional highlight, the one-line evening journal with a seven-day recent-lines strip, the list of unfinished priorities, and two actions: Move unfinished to tomorrow and Close today |
| **Evening journal** | One calm line per day saved with the shutdown ritual, local-first on the device, synced to owner-only Firestore documents, included in JSON backup, and gathered with Jalali dates in a recent-lines strip for the last seven days |
| **Rollover** | Unfinished priorities roll over to tomorrow with merging and the three-priority cap, stored per user and per day on the device |
| **Circular rings** | Pure SVG rings with rounded line caps, accent color, and reduced-motion aware animation, shared by today's priorities, goal cards, and the Plan Today picker |
| **Goal calendar** | A Jalali month calendar on Goals that marks goal start days in emerald and deadline days in amber with distinct dots, a legend, a grouped day list, and a jump to the matching goal |
| **Sub-hour goals** | Goal targets can be entered in minutes or hours with 15, 20, 30, and 45 minute presets; anything under an hour is shown in whole minutes and progress reads like `20 min of 20 min` |

---

## Quick Add and Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `G` then `T` | Go to Today |
| `G` then `O` | Go to Overview |
| `G` then `S` | Go to Streaks & Badges |
| `G` then `G` | Go to Goals |
| `G` then `A` | Go to Activities |
| `G` then `I` | Go to Insights |
| `G` then `F` | Open the Focus Room |
| `C` | Open Quick Add |
| `P` | Open Plan Today |
| `R` | Open Daily Shutdown |
| `?` | Open the two-tab Quick Guide and keyboard shortcuts modal |
| `Ctrl+K` or `Cmd+K` | Open the command palette |

Two-key chords accept the second key within a short window of 900 ms. Shortcuts pause while typing in fields, while a modal is open, and during text composition, and they follow physical key codes so they also work on a Persian keyboard layout.

Pressing `?` opens one calm modal with two tabs: a Quick Guide that explains Today and Timebox, Focus Room, Streaks and Challenges, and JSON Backup with offline use, and the Keyboard shortcuts cheat sheet. The Quick Guide also offers a one-tap "Show starter checklist again" action for the new-account checklist.

| Quick Add | Details |
|---|---|
| **Floating button** | A round accent `+` button that sits above the chat button on desktop and above the five-tab bar on mobile without overlapping either |
| **Quick activity tab** | Title, 15, 25, 45, or 60 minute presets (25 default), optional goal link, and Enter to save from any field |
| **New goal tab** | Title, hour, minute, or day target with 15, 20, 30, and 45 minute quick presets for sub-hour goals, daily focus hours for day goals, optional category, and Enter to save |
| **Feedback** | Focus lands on the title automatically, Esc and backdrop close the panel, validation is calm, and a small toast confirms the save |
| **Help modal** | A calm two-tab modal with the Quick Guide and monospace key caps split into Navigate and Actions, opened with `?` and closed with Esc |
| **Command palette** | `Ctrl+K` fuzzy search across views and actions, now including Quick Add, the Quick Guide, and all eight themes |

---

## Eight Curated Editorial Themes

| Theme | Polarity | Mood |
|---|---|---|
| **Espresso Studio** (default) | Dark | Dark roast and matte gold |
| **Forest Night** | Dark | Deep green and soft emerald |
| **Obsidian Slate** | Dark | Cool graphite and brushed silver |
| **Burgundy Lounge** | Dark | Deep plum espresso and muted rose-brass |
| **Linen Paper** | Light | Warm paper and quiet olive |
| **Slate Editorial** | Light | Clean slate and petroleum blue |
| **Warm Alabaster** | Light | Ivory sandstone and soft terracotta |
| **Nordic Mist** | Light | Cool dove-gray and muted sage |

The theme picker lives inside the Profile Appearance tab as a collapsible accordion: one quiet row shows the active swatch and name, and tapping it unfolds the picker grouped into Dark and Light sections, closes with Esc, and returns focus to the trigger after a keyboard choice. A selected theme applies instantly across the dashboard, modals, login screen, Focus Room, Weekly Edition, share card palettes, and the PWA status bar color. Every theme paints accent tiles, chips, and status pills with opaque zero-halo tints, so no glow or halo bleeds into the surface.

---

## Experience & Craft

| Craft element | Details |
|---|---|
| **Art Direction** | Carved basalt and brushed gold compass logo, matte ceramic and gold badges, etched editorial typography, and a zero-emoji visual language |
| **Texture and Depth** | A subtle architectural grid and paper grain behind the workspace, a quiet single-row desktop header, and zero clutter in the top bar |
| **Frameless Empty States** | Coffee cup etchings rendered seamlessly without a frame or border on empty Today and Goals surfaces |
| **Starter Checklist** | A slim editorial card on Today for brand new accounts with three gentle steps, automatic completion as the matching action happens, manual ticks, per-user persistence, and a one-tap dismiss; it never opens on its own |
| **Daily Checklist** | Local-first checklist with a Tehran date, low, medium, or high priority, and optional duration with 15, 20, 30, and 45 minute chips; inline edit, move to tomorrow, and Firestore sync where unsynced local edits win |
| **Today** | Natural time-of-day greeting, minutes today, current streak, level and XP, the starter checklist for new accounts, the Daily Ritual bar, priorities with rings, quick actions, and the Quick Add button |
| **Focus Room** | Fullscreen dial ring with calibrated tick marks, 15, 25, 45, or 60 minute sessions, optional session goal, and three offline ambient soundscapes with volume control |
| **Weekly Edition** | Sessions, deep hours, goals touched, comparison with the previous week, weekly cadence bar chart, highlight of the week, personal note, summary copy, and monthly PDF |
| **Shareable PNG Cards** | Canvas 2D cards at 1080 × 1350 for the full profile, any personal challenge, completed 100% goals, 7 to 100 day streak milestones, and weekly or monthly recaps, with RTL and LTR layout, eight theme palettes, copyable caption where relevant, and PNG download |
| **Evening Journal** | A single-line journal inside Daily Shutdown with a calm seven-day recent-lines strip, saving local-first before syncing, and staying compatible with version 1 JSON backups |
| **Zero-Halo Surfaces** | Opaque tint tokens for accent tiles, chips, and status pills across all eight themes, so no glow or halo bleeds into the surface |
| **Dash Sanitizer** | Display-only cleaning of em and en dashes in titles and captions through `stripEmDashes`, leaving stored data and backups untouched |
| **Command Palette** | `Ctrl+K` or `Cmd+K` fuzzy search across views and actions, ranked direct matches, arrow key navigation, and quick ways to start the Focus Room or export a card |
| **Native Mobile Shell** | Single-row top bar, five-tab bottom navigation, grouped drawer, floating Quick Add button, a dead-center heatmap with an unclipped Today ring, stacked stat cards with zero truncation, and complete Persian and English localization with RTL and LTR support |
| **Notifications** | Local browser alerts for Focus Room timer completion, real VAPID Web Push streak reminders, a daily scheduled delivery, and profile notification settings |
| **Bilingual Calendar** | Persian Jalali calendar widgets, date picker, Tehran clock, monthly calendar, and English equivalents |
| **Demo Mode** | One-click web demo isolated under local keys, with sample goals, activities, checklist items, streaks, and all eight themes; never touches a real account |
| **Auth Splash** | While the stored session restores, a quiet splash shows the emblem, the app title, a gold progress hairline, and a short note in both languages, with a soft 4 second timeout |
| **Persian Typography and Greetings** | Self-hosted Vazirmatn, Inter, JetBrains Mono, and Playfair Display as local woff2 files, ZWNJ preserved through display, storage, and backup, and natural time-of-day Persian greetings (صبح بخیر، ظهر بخیر، عصر بخیر، شب بخیر، بامداد بخیر) |

---

## Achievement System

Progress is rewarded with XP, six rank titles from First Stepper to Consistency Legend, an animated level ring, and eight handcrafted matte ceramic and gold badges.

| Badge | Milestone |
|---|---|
| **First Step** | Log your first activity |
| **3-Day Spark** | Three days in a row |
| **7-Day Streak** | Seven days in a row |
| **30-Day Habit** | Thirty days in a row |
| **90-Day Mastery** | Ninety days in a row |
| **Deep Focus** | 120 minutes of focus in one day |
| **Goal Finisher** | Bring one goal to 100 percent |
| **Consistent Builder** | Be active on 20 different days |

Repeatable badges show a `×N` counter each time their milestone is earned again. Completing a goal at 100 percent offers an instant 1080 × 1350 achievement card, and 7, 14, 21, 30, 60, and 100 day streak milestones celebrate with their own card and a quiet toast prompt. Fifty-two editorial gouache and ink avatars (22 women, 22 men, and 8 matching objects) with an All, Women, Men, and Objects filter let each person choose a face for their workspace, while four earlier emblem IDs stay valid for existing accounts.

---

## Accounts, Privacy and Admin Controls

| Area | Details |
|---|---|
| **Sign-in** | Google Sign-In plus email and password for sign in and sign up, with a monoline eye toggle to show or hide every password field, including password change; a calm emblem splash covers the moment while a stored session is restoring |
| **No public user listing** | The sign-in screen opens with empty fields and never lists usernames, avatars, or accounts; loading copy stays calm and human in both languages, and the dashboard greets each person with a natural time-of-day Persian greeting |
| **Live demo** | One-click Try Live Demo on the web, isolated under local keys with its own sample goals, activities, checklist, streaks, and themes; hidden from future app builds by a build flag |
| **API key management** | Admins save the assistant API key through the Firebase Admin SDK with server-side authorization; the raw key is never returned to the browser |
| **Global AI kill switch** | A single admin switch disables the assistant for every user instantly, together with a default daily message quota |
| **Per-user daily quotas** | Each person can get a custom daily limit, with validation, Persian and Arabic digits accepted, a blocked state for zero, and unlimited for admins without a custom limit |
| **Live usage tracking** | The admin panel lists users with today's usage as used over limit, computed per Tehran day, plus the existing Excel export and live user list |
| **Honest AI state** | The AI assistant is labeled Coming Soon until it is enabled, while the kill switch, quotas, and server gate are already in place behind it |

---

## PWA, Web Push and Offline Focus Room Audio

| Capability | Details |
|---|---|
| **Installable PWA** | Web app manifest, custom standard and maskable icons, a service worker app shell with static asset caching (`ppt-static-v24`) that also caches the self-hosted woff2 fonts, and an elegant install prompt with an illustrated guide |
| **In-app update bar** | A waiting service worker is detected politely on open and on visibility change, an opaque bottom bar offers one Update action, and `SKIP_WAITING` plus a one-shot reload guard reloads the page exactly once |
| **Local alerts** | Focus Room timer completion alerts delivered through the service worker so they arrive reliably on Android |
| **Real Web Push** | VAPID Web Push streak reminders with a daily scheduled delivery at 21:00 Tehran time and a notification settings tab in Profile |
| **Offline focus audio** | Rain, Fireplace, and Brown Noise are synthesized offline with the Web Audio API and a volume control; no audio file is downloaded |
| **Offline comfort** | A local cache keeps the workspace usable across reloads, and the Focus Room, rituals, and rings all work without a network |

---

## High-Level Architecture

```mermaid
flowchart LR
    U["Browser or Installed PWA"] --> UI["React 19 Interface<br/>Multi-View Workspace, Ritual, Focus Room"]
    UI --> CACHE["Local Cache, Demo Data and Local-First Sync"]
    UI --> SW["Service Worker<br/>app shell and notifications"]
    UI --> PROXY["Same-Origin Cloud Proxy<br/>auth and data sync"]
    PROXY --> DB[("Cloud Auth and Firestore")]
    UI --> FUNC["Serverless API Layer<br/>health, AI gate, admin quotas"]
    FUNC --> DB
    UI -.->|"coming soon"| AI["Gemini Assistant"]
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | TypeScript 5.8 |
| **Interface** | React 19, Tailwind CSS 4, Motion, Lucide icons, Recharts |
| **Build** | Vite 6 |
| **Backend** | Express 4 and Vercel serverless functions |
| **Auth and Data** | Firebase Authentication and Firestore with a local cache |
| **PWA and Push** | Web App Manifest, service worker, VAPID Web Push |
| **Reports** | jsPDF and SheetJS for monthly PDF reports and Excel audit export |
| **Quality** | 402 automated unit tests and a clean TypeScript check |
| **Typography** | Self-hosted Vazirmatn, Inter, JetBrains Mono, and Playfair Display as local woff2 files |
| **Deployment** | Vercel |

---

## Scope & Engineering Discipline

**Honest scope boundary:** Personal Progress Tracker focuses on personal activity tracking, goal progress, personal challenges, daily rituals, timeboxing, focus sessions, and weekly reflection. The Gemini assistant is visible as a friendly Coming Soon state in the live interface and is not active yet, while its global kill switch and daily quota controls are already wired on the server.

**Engineering discipline:**

- **Test-backed development:** 402 of 402 automated unit tests across 49 files verify personal challenges and share card rendering, rest days, hourly timeboxing, unscheduled inbox and Focus Now, JSON backup and restore, local-first sync, daily rituals and the evening journal, achievement card builders and streak milestone prompts, weekly and monthly recap cards, the service worker update controller and reload guard, the 52-avatar roster and 22/22 gender balance, dash cleaning, zero-halo theme tints, goal rings, sub-hour goals, the goal start and deadline calendar, keyboard shortcuts, Quick Add, themes and the collapsible picker, the starter checklist, the Quick Guide, the local-first daily checklist, Persian text and ZWNJ preservation, the auth splash gate, auth screen privacy, password fields, admin quotas and kill switch, gamification, focus room, weekly edition, localization, notifications, PWA install, and server security
- **Bilingual parity:** Persian (RTL) and English (LTR) share the same feature set and are checked by parity tests, including shortcut behavior on a Persian keyboard layout
- **Offline-first comfort:** a local cache and a service worker keep the workspace usable across reloads, and Focus Room soundscapes are synthesized offline
- **Privacy-minded delivery:** one-click Demo Mode keeps all sample data local, the sign-in screen never exposes user accounts, and the raw admin API key never reaches the browser
- **Verified design system:** a zero-emoji art direction, eight curated themes (four dark, four light) behind a collapsible accordion, reduced-motion support, and a shared ring and modal language keep the interface calm and consistent

---

## Future Vision & Roadmap

- **AI Coach Activation:** enable the Gemini assistant in the interface once a server key is configured (currently marked Coming Soon)
- **Deeper Insights:** richer trend comparisons and printable period summaries
- **Challenge Packs:** more guided challenge templates and seasonal challenge collections
- **Widgets and Companion Surfaces:** optional quick logging surfaces outside the app (planned)
- **Ecosystem Bridges:** optional calendar and desktop bridges (planned)

---

## About the Author

Built by **Fateme Hamdavi**, Computer Science student at Malayer University · GitHub: [@FatemeHamdavi2001](https://github.com/FatemeHamdavi2001)

---

> **Note:** This repository is the bilingual showcase of the live product. Source code lives in a private repository (source code kept private), and no configuration, credentials, or private data are published here.
