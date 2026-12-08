# Product Requirements Document (PRD): American Pool Practice Tracker

|**Field**|**Specification**|
|---|---|
|**Working Title**|**CueTrack** (American Pool Practice & Drill Tracker)|
|**Version**|1.0 (MVP)|
|**Platform**|Native Android (Kotlin, Jetpack Compose, Room SQLite)|
|**Architecture**|Offline-First, Zero-Login Local Storage|
|**Target Discipline**|American Pool (8-Ball, 9-Ball, 10-Ball on 7ft, 8ft, and 9ft tables)|

## 1. Executive Summary & Problem Statement

### The Problem

Most existing billiard drill apps function as digitized textbooks: static lists of diagrams with tiny buttons and no feedback loop. Players abandon them within two sessions because:

  

1. **Table-Side Friction:** Fiddling with complex menus in a dim pool hall with chalky hands breaks stroke rhythm.
    
2. **Unrealistic Retention Mechanics:** Daily streak mechanics punish players who only visit a pool hall 1–3 times per week, triggering guilt-driven churn.
    
3. **Lack of Measurable Progress:** Logging shots without a skill-calibrated rating makes solo practice feel aimless.
    

### The Solution

An offline-first Android app designed as the **"Strong / Hevy" for the pool table**. It pairs a chalk-proof, high-contrast session logger with an authentic **200–800 Fargo-style Practice Rating engine**, a **5-Pillar Sub-Skill Tree**, and pool-native gamification (**Weekly Session Rings**, **Mastery Medals**, and **Ghost Mode**).

  

## 2. Target Audience & Personas

- **The League Competitor (Primary):** Plays APA/BCA/tap leagues 1–2 nights a week. Obsessed with skill ratings, wants structured 30-to-60-minute practice sessions, and practices on both 7ft bar boxes and 9ft tables.
    
- **The Solo Grinder:** Practices 3–5 times a week alone. Needs match-like pressure (Ghost races, progressive ladders) and granular tracking to break through skill plateaus.
    
- **The Improving Bar-Box Regular:** Understands basic rules, wants to learn fundamentals (stop shots, tangent line, basic shape) without getting overwhelmed by pro-level jargon.
    

## 3. Success Metrics (MVP KPIs)

|**Category**|**Metric**|**MVP Target**|
|---|---|---|
|**Activation**|% of new users who complete onboarding and log at least 1 full drill set (10+ shots)|60% or higher|
|**Retention**|Weekly Active Practice Rate (users hitting their weekly session goal for 3+ consecutive weeks)|35% at Week 4|
|**Engagement**|Average shots logged per practice session|45+ shots|
|**Reliability**|Offline crash-free session rate|99.5% or higher|
|**Performance**|Cold app launch to active logging screen|Under 1.5 seconds|

## 4. Functional Requirements (MVP Scope)

### 4.1 Onboarding & Cold-Start Calibration

- **Zero Login Wall:** Users enter the app immediately with a local profile.
    
- **Skill Anchor Selection:** Users pick an initial tier (_Beginner: 280_, _League Player: 420_, _Advanced: 560_) to seed all 5 sub-skill ratings as **Provisional**.
    
- **Weekly Cadence Setup:** Users select a realistic weekly goal (1 to 5 sessions/week, default 2) to initialize their Weekly Session Ring.
    
- **Default Table Setup:** Users pick their most common table size (`7ft`, `8ft`, `9ft`) and pocket tightness (`loose`, `standard`, `tight`) to pre-fill future sessions.
    

### 4.2 5-Pillar Sub-Skill Tree & Drill Library

- **Curated Starter Library:** 30 foundational American Pool drills seeded locally via JSON across 5 weighted pillars:
    
    1. **Stroke & Potting** (25%)
        
    2. **Cue Ball Control** (25%)
        
    3. **Position & Patterns** (25%)
        
    4. **Safeties & Defense** (15%)
        
    5. **Kicking & Banking** (10%)
        
- **No Hard Locks:** All 3 Tiers per pillar (Foundation, Intermediate, Advanced) are accessible immediately. Each drill displays a dynamic badge (**Warm-Up**, **Target**, or **Stretch**) based on the gap between the user's current sub-skill rating and the drill's effective difficulty.
    
- **Interactive Table Diagram (`PoolTableCanvas`):** Renders every drill dynamically from an 8×4 normalized diamond-coordinate JSON payload, displaying exact diamond setup coordinates, cue ball, numbered object balls, target zones, and intended pocket.
    

### 4.3 Table-Side Session Logger

- **Session-Level Table Modifiers:** Table size and pocket tightness are confirmed once at session start and applied to all drill attempts in that session.
    
- **Chalk-Proof Tap Mode:** High-contrast dark UI with oversized split-screen tap targets (Left = Miss, Right = Make), haptic feedback, live streak counter, and single-tap **Undo**.
    
- **Optional Miss Diagnostics:** Tapping "Miss" optionally reveals a quick-tap bottom bar for miss reason (`Overcut`, `Undercut`, `Bad Speed`, `Bad Position`, `Scratch`) that auto-dismisses on the next shot so it never blocks pace.
    
- **Quick-Summary Fallback:** Users who practice without tapping every shot can log a set directly by entering total Makes / Attempts (e.g., _11 / 15_).
    
- **Scoring Modes:** Supports `make_miss` (standard set), `ladder` (advance on streak, drop on consecutive misses), and `ghost_race` (Race to 5 against 6-ball through 9-ball Ghost).
    

### 4.4 Practice Rating Engine (200–800)

- **Effective Difficulty:** $D_{\text{eff}} = \text{clamp}(D_{\text{base}} + M_{\text{table}} + M_{\text{pocket}}, 200, 800)$ using `7ft (-35)`, `8ft (0)`, `9ft (+40)` and `loose (-15)`, `standard (0)`, `tight (+30)`.
    
- **Expected Success Rate:** Fargo-style logistic curve $E = \frac{1}{1 + 2^{(D_{\text{eff}} - R_{\text{sub}}) / 100}}$.
    
- **Rating Delta:** $\Delta R = K \cdot W_n \cdot (A - E)$ where $K = 48$ during the Provisional Phase (fewer than 100 shots in that sub-skill) and $K = 24$ once established; sample weight $W_n = \min(1.0, \sqrt{n / 15})$.
    
- **Anti-Farming Guardrail:** If $R_{\text{sub}} - D_{\text{eff}}$ is greater than 150, flag the attempt as `is_warmup = true` and cap positive $\Delta R$ at `0`.
    
- **Composite Overall Rating:** Weighted average across the 5 pillars (25/25/25/15/10).
    

### 4.5 Gamification & Retention

- **Weekly Session Rings:** Visual progress ring tracking weekly sessions completed against the user's goal, plus an **Active Week Streak** counter with a built-in "Off-Week Pause" toggle.
    
- **Drill Mastery Medals:** Awarded on sets of 10 or more shots: **Bronze** (50%+), **Silver** (75%+), **Gold** (90%+). Achieving Silver+ on 3 drills in a tier marks that tier **Mastered**.
    
- **Ghost Mode Tracker:** Dedicated screen for Races to 5 against the 6-, 7-, 8-, and 9-ball Ghost, storing lifetime W/L records and highest Ghost defeated.
    
- **Shareable Session Card:** Generates a clean, dark-mode summary image (Total Shots, Accuracy %, Rating Delta, New PRs) via Android Share Sheet for league group chats.
    

## 5. Non-Functional Requirements & Tech Stack

- **Offline-First Reliability:** 100% of MVP features must work in Airplane Mode. Room (SQLite) is the single source of truth.
    
- **UI & Accessibility:** Material 3 Dark Theme by default; minimum 48dp touch targets (120dp+ for primary Make/Miss buttons); Keep-Screen-On option during active drill logging.
    
- **Architecture:** Clean Architecture / MVVM with pure Kotlin `domain/` module (zero Android imports) so the rating engine is 100% unit-testable and portable to KMP later.
    
- **Libraries:** Jetpack Compose, Compose `Canvas`, Room, Kotlin Coroutines/`StateFlow`, Navigation Compose, Kotlinx Serialization, Hilt (or Koin), Vico (sparklines).
    

## 6. Out of Scope (Post-MVP Roadmap)

- User accounts, cloud sync, and cross-device backup (Phase 2).
    
- Custom drill builder and shareable QR links (Phase 2).
    
- Hands-free voice logging ("Made / Missed") (Phase 2).
    
- CameraX / Computer Vision shot detection and trajectory overlay (Phase 3).
    
- Snooker, English 8-Ball, and Carom/3-Cushion rulesets (Phase 3).
    

# MVP Product Backlog

Story points use the Fibonacci scale (1 = trivial, 2 = half-day, 3 = 1 day, 5 = 2–3 days, 8 = full week). Priorities: **P0** (MVP Blocker), **P1** (Core Differentiator), **P2** (Polish / Fast-Follow).

## EPIC-1: Architecture, Local Database & Rating Engine

|**ID**|**User Story**|**Acceptance Criteria**|**Priority**|**Points**|
|---|---|---|---|---|
|**US-1.1**|As a developer, I need the Android project scaffolded with Compose, Room, DI, and a pure-Kotlin `domain` module.|Gradle builds cleanly; `domain/` has zero `android.*` imports; CI/local JUnit tests execute.|P0|3|
|**US-1.2**|As a system, I need the 7-table Room database schema (`users`, `user_skill_ratings`, `drills`, `practice_sessions`, `drill_attempts`, `shot_logs`, `user_drill_mastery`).|All entities, foreign keys, check constraints, and indexes are implemented; DAO unit tests pass using in-memory Room DB.|P0|5|
|**US-1.3**|As a player, I want my Practice Rating to update accurately using the 200–800 Fargo-style formula after every drill set.|`PracticeRatingEngine` calculates $D_{\text{eff}}$, $E$, $W_n$, Provisional $K$ (48 vs. 24), anti-farming Warm-Up cap, and weighted overall rating; 100% JUnit coverage on edge cases.|P0|5|
|**US-1.4**|As a player, I want 30 curated American Pool drills pre-loaded on first launch.|App seeds 30 drills (6 per pillar, 2 per tier) from bundled JSON into Room on first DB creation without blocking UI thread.|P0|5|

## EPIC-2: Pool Table Canvas & 5-Pillar Skill Tree

|**ID**|**User Story**|**Acceptance Criteria**|**Priority**|**Points**|
|---|---|---|---|---|
|**US-2.1**|As a player, I want to see a crisp visual diagram of every drill with exact diamond setup coordinates.|`PoolTableCanvas` parses `setup_json` and renders felt, rails, 8×4 diamonds, cue ball, numbered object balls, target zones, and target pocket at 60fps across screen sizes.|P0|8|
|**US-2.2**|As a player, I want to browse drills organized by the 5 Pillars and 3 Tiers with Warm-Up / Target / Stretch tags.|Skill Tree screen displays pillar ratings, tier groupings, mastery medals, and dynamic difficulty badges calculated against the user's live sub-skill rating.|P0|5|
|**US-2.3**|As a player, I want a Drill Detail screen showing setup instructions, my Personal Best, and my past accuracy trend.|Displays `PoolTableCanvas`, diamond coordinates list, Bronze/Silver/Gold thresholds, best streak, and a "Start Drill" CTA.|P0|3|

## EPIC-3: Table-Side Session Logger

|**ID**|**User Story**|**Acceptance Criteria**|**Priority**|**Points**|
|---|---|---|---|---|
|**US-3.1**|As a player, I want to set my table size and pocket tightness once when starting a practice session.|"Start Session" sheet defaults to last-used table settings, allows 1-tap override (`7ft/8ft/9ft`, `loose/standard/tight`), and creates a `practice_sessions` record.|P0|3|
|**US-3.2**|As a player with chalky hands, I want oversized Make/Miss tap zones with haptic feedback and instant Undo.|Logger screen keeps screen awake, splits lower half into large Miss/Make buttons, updates live accuracy and streak, and supports undoing the last shot.|P0|5|
|**US-3.3**|As a player, I want to optionally tag why I missed a shot without slowing down my routine.|Tapping Miss displays a non-blocking 5-chip bar (`Overcut`, `Undercut`, `Speed`, `Position`, `Scratch`) that writes to `shot_logs` and auto-clears on the next tap.|P1|3|
|**US-3.4**|As a player who forgot to tap during a set, I want a Quick-Summary entry mode.|Toggle switches logger to a numeric `Made / Attempted` picker that saves directly to `drill_attempts` and triggers the rating engine.|P1|2|
|**US-3.5**|As a player, I want to undo an entire accidentally logged drill set.|Post-set summary toast/screen offers "Undo Set," deleting the `drill_attempts` row and reverting `user_skill_ratings` to `rating_before`.|P1|3|

## EPIC-4: Gamification, Mastery & Ghost Mode

|**ID**|**User Story**|**Acceptance Criteria**|**Priority**|**Points**|
|---|---|---|---|---|
|**US-4.1**|As a player, I want to see my post-set Rating Delta, Medal upgrades, and Personal Bests immediately after finishing a drill.|Set Summary modal animates `rating_before` to `rating_after`, highlights Warm-Up status if applicable, and celebrates new Bronze/Silver/Gold medals or streak PRs.|P0|5|
|**US-4.2**|As a player, I want a Profile / Dashboard showing my Overall Rating, 5-Pillar radar/bar breakdown, and Weekly Session Ring.|Dashboard displays Overall Rating (with Provisional tag if under 100 shots), 5 sub-skill ratings, Vico rating-history sparkline, and Weekly Session Ring + Active Week Streak.|P0|5|
|**US-4.3**|As a player, I want to play a Race to 5 against the 6-, 7-, 8-, or 9-Ball Ghost to simulate match pressure.|Dedicated Ghost Mode screen tracks Player vs. Ghost rack score, logs the completed race into Position & Patterns rating, and updates lifetime Ghost W/L record.|P1|5|
|**US-4.4**|As a player, I want to pause my weekly streak during vacations or off-weeks without losing my progress.|Settings toggle enables "Off-Week Pause" for the current week, preserving `active_week_streak` without incrementing it.|P2|2|

## EPIC-5: Onboarding, Sharing & Release Prep

|**ID**|**User Story**|**Acceptance Criteria**|**Priority**|**Points**|
|---|---|---|---|---|
|**US-5.1**|As a first-time user, I want a 30-second onboarding flow to calibrate my starting rating and weekly goal.|3-step flow (Skill Anchor, Weekly Goal, Default Table) populates `users` and `user_skill_ratings` and drops the user directly onto the Dashboard.|P0|3|
|**US-5.2**|As a player, I want to share a clean summary graphic of my practice session to my league group chat.|"Share Session" renders a dark-mode Compose card to a Bitmap (date, table size, total shots, accuracy, rating change, PRs) and triggers the Android Share Sheet.|P1|5|
|**US-5.3**|As a player, I want to review my past practice sessions and miss-reason breakdown.|History tab lists past `practice_sessions` chronologically with drill breakdowns and a simple percentage breakdown of logged `miss_reason` tags.|P2|3|

## Suggested 3-Sprint MVP Roadmap (6 Weeks)

|**Sprint**|**Focus**|**Stories Included**|**Total Points**|**Milestone**|
|---|---|---|---|---|
|**Sprint 1 (Weeks 1–2)**|Core Engine, DB & Table Canvas|US-1.1, US-1.2, US-1.3, US-1.4, US-2.1|**26 pts**|Pure-Kotlin rating engine tested; 30 drills render on Compose Canvas.|
|**Sprint 2 (Weeks 3–4)**|Skill Tree & Table-Side Logger|US-2.2, US-2.3, US-3.1, US-3.2, US-3.3, US-3.4, US-3.5|**24 pts**|End-to-end usable alpha at a real pool table (dogfooding milestone).|
|**Sprint 3 (Weeks 5–6)**|Gamification, Onboarding & Polish|US-4.1, US-4.2, US-4.3, US-4.4, US-5.1, US-5.2, US-5.3|**28 pts**|Closed beta release for local league players on Google Play Internal Testing.|