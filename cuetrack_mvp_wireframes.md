# CueTrack — MVP Wireframes & UX Specifications

**Platform:** Native Android (Kotlin, Jetpack Compose, Material 3)  
**Design Paradigm:** Offline-first, Dim-Lighting Dark Mode, One-Handed Table-Side Ergonomics  

---

## Core Ergonomic Constraints

1. **Dim-Lighting Dark Mode First:** High-contrast hierarchy over decorative borders or gradients.
2. **One-Handed Thumb Zone:** Primary, repetitive actions sit in the lower 45% of the screen; read-only metrics and navigation sit in the upper 55%.
3. **Physical-Environment Hit Targets:** Standard controls $\ge 48\text{dp}$; primary logging actions $\ge 120\text{dp}$ height with generous spacing for chalky hands.
4. **3-Foot Glanceability:** Critical live stats (score, streak, rating) remain readable from arm's length.
5. **Non-Blocking Secondary Flows:** Optional inputs (e.g., miss reasons) never trap the user in a modal or block the next primary tap.

---

## Screen 1: Chalk-Proof Session Logger (`SessionLoggerScreen`)

**Goal:** Log 15+ shots with zero friction, optional miss diagnostics, and instant undo while standing at the table.  
**Entry:** Tap "Start Drill" from Drill Detail.  
**Exit:** Tap "Finish Set" (opens `SetSummarySheet`) or Back (with confirmation if $> 0$ shots logged).

```text
+------------------------------------------+
| [<]  Stop Shot Ladder       [9ft | Std]  | <- Top Bar (56dp)
|      Target: 500  |  Mode: [Tap v]       |    (Tap/Summary toggle)
+------------------------------------------+
|  +------------------------------------+  |
|  |  o         (1) -> [X]       ( )    |  | <- Collapsible
|  |  CB: 2.0, 2.0   OB: 4.0, 2.0       |  |    PoolTableCanvas
|  +------------------------------------+  |    (Compact 140dp)
+------------------------------------------+
|    SHOTS       ACCURACY       STREAK     | <- Glanceable HUD
|    11 / 15       73%           4 🔥      |    (Large 28sp nums)
+------------------------------------------+
| [Overcut][Undercut][Speed][Pos][Scratch] | <- Appears ONLY after
|          (tap to tag last miss)          |    a Miss; auto-hides
+------------------------------------------+    on next Make/Miss
|  +-----------------+ +----------------+  |
|  |                 | |                |  |
|  |                 | |                |  |
|  |      MISS       | |      MAKE      |  | <- Primary Thumb Zone
|  |                 | |                |  |    (45% screen height,
|  |    (Muted Red)  | |  (Felt Green)  |  |     min 180dp tall)
|  |                 | |                |  |
|  +-----------------+ +----------------+  |
+------------------------------------------+
|   [ ↺ Undo Last ]      [ Finish Set > ]  | <- Utility Bar (64dp)
+------------------------------------------+
```

### Interaction & State Rules
* **Keep-Screen-On:** Active (`FLAG_KEEP_SCREEN_ON`) while on this screen.
* **Haptics:** Distinct vibration patterns—short crisp tick for `MAKE`, double low thud for `MISS`.
* **Non-Blocking Miss Chips:** Tapping `MISS` reveals the 5-chip diagnostic row for the shot just logged. If the player ignores it and taps `MAKE` or `MISS` on their next shot, it silently saves `miss_reason = null` and moves on.
* **Quick-Summary Fallback:** Tapping `[Tap v]` in the header swaps the lower half to a simple `Made / Attempted` number stepper for players who forgot to log mid-set.

### Jetpack Compose Layout Mapping
* `Scaffold` with `Column(Modifier.fillMaxSize())`
* Top `PoolTableCanvas` inside `AnimatedVisibility`
* Primary buttons in a `Row(Modifier.weight(1f))` with `12.dp` gutter to prevent accidental cross-taps

---

## Screen 2: 5-Pillar Dashboard (`DashboardScreen`)

**Goal:** Give players immediate proof of progress (Practice Rating + Weekly Ring) and 1-tap entry into practice or Ghost Mode.  
**Entry:** App launch (post-onboarding).  
**Exit:** Bottom Nav (`Dashboard`, `Skill Tree`, `History`) or Primary CTA.

```text
+------------------------------------------+
|  CueTrack                     [Settings] |
+------------------------------------------+
|  +-----------------+  +---------------+  |
|  |  PRACTICE RTG   |  |  WEEKLY GOAL  |  | <- Hero Row
|  |                 |  |     ( 2/2 )   |  |    (132dp height)
|  |      459        |  |   [● Ring]    |  |
|  |  ▲ +9 this wk   |  |  4-Wk Streak  |  |
|  |  [Provisional]  |  |               |  |
|  +-----------------+  +---------------+  |
+------------------------------------------+
|  SKILL PILLARS                           |
|  Stroke & Potting    482  [████████░░]   | <- Tapping any bar
|  Cue Ball Control    459  [███████░░░]   |    jumps straight to
|  Position & Patterns 440  [██████░░░░]   |    that Pillar in the
|  Safeties & Defense  415  [█████░░░░░]   |    Skill Tree
|  Kicking & Banking   390  [████░░░░░░]   |
+------------------------------------------+
|  [ 👻 Play the Ghost ]   Best: 7-Ball    | <- Secondary Action
+------------------------------------------+
|  [       ▶  START PRACTICE SESSION    ]  | <- Primary CTA (56dp)
+------------------------------------------+
|  [ Dashboard ]  [ Skill Tree ] [ History]| <- NavigationBar
+------------------------------------------+
```

### Interaction & State Rules
* **Provisional Tag:** Displays `[Provisional]` pill until `total_shots_logged >= 100` across the profile; tapping it opens a 2-sentence tooltip explaining $K = 48 \rightarrow 24$.
* **Off-Week Pause:** If paused in Settings, the Weekly Ring displays a neutral "Paused" state while preserving the `4-Wk Streak` count.
* **Pillar Deep-Links:** Tapping `Kicking & Banking (390)` immediately opens the Skill Tree filtered to Kicking drills so players naturally gravitate toward their weakest pillar.

### Jetpack Compose Layout Mapping
* `Scaffold` with Material 3 `NavigationBar`
* `LazyColumn` for the body
* `Canvas` radial arc for the Weekly Goal Ring
* `Button` pinned above the nav bar for thumb-friendly session launch

---

## Screen 3: Start Session Bottom Sheet (`StartSessionSheet`)

**Goal:** Lock in table conditions (`table_size`, `pocket_size`) once per visit in under 2 seconds.  
**Entry:** Tap `START PRACTICE SESSION` on Dashboard.  
**Exit:** Tap `Confirm & Pick Drill` (opens Skill Tree with active session banner).

```text
+------------------------------------------+
|                 ------                   | <- Drag Handle
|  Table Conditions                        |
|  Adjusts drill difficulty for this visit |
|                                          |
|  TABLE SIZE                              |
|  [ 7ft (-35) ] [ 8ft (0) ] [ 9ft (+40) ] | <- Single-select
|                             ^^^^^^^^^^^  |    SegmentedButton
|                                          |
|  POCKET TIGHTNESS                        |
|  [ Loose -15 ] [ Std (0) ] [ Tight +30 ] | <- Pre-filled from
|                 ^^^^^^^^^                |    last session
|                                          |
|  Effective Modifier: +40 pts             | <- Live preview
|                                          |
|  [         Confirm & Pick Drill       ]  | <- Primary CTA (56dp)
+------------------------------------------+
```

### Interaction & State Rules
* Always pre-selects the player's last-used table and pocket size so repeat visits at the same pool hall require just **one tap** (`Confirm & Pick Drill`).
* Showing the numeric modifier (`+40`, `-35`) directly on the chips builds instant trust in the rating system without needing a help manual.

### Jetpack Compose Layout Mapping
* Material 3 `ModalBottomSheet`
* Two `SingleChoiceSegmentedButtonRow` groups
* Full-width `FilledButton` (`56.dp` height)

---

## Screen 4: 5-Pillar Skill Tree (`SkillTreeScreen`)

**Goal:** Browse all 30 drills across 5 pillars and 3 tiers without hard locks, using live effective difficulty tags (`Warm-Up`, `Target`, `Stretch`) to guide drill selection.  
**Entry:** Bottom nav (`Skill Tree`), Dashboard pillar tap, or `Confirm & Pick Drill` from `StartSessionSheet`.  
**Exit:** Tap any drill card to open `DrillDetailScreen`.

```text
+------------------------------------------+
|  Skill Tree             [● 9ft | Std ✎]  | <- Top Bar + Active
+------------------------------------------+    Session pill (56dp)
| [Potting][Cue Ball][Position][Safeties]> | <- Scrollable Pillar
|    482      459       440       415      |    Tabs (52dp)
+------------------------------------------+
|  CUE BALL CONTROL: 459   [T2: 1/3 Silver]| <- Pillar Status Strip
+------------------------------------------+
|  TIER 1: FOUNDATION (200-400)   Mastered✓|
|  +------------------------------------+  |
|  | 🥇 Short Stop Shots      [Warm-Up] |  | <- Drill Card (76dp)
|  |    Eff: 300  •  Best: 93% (14 strk)|  |    (R_sub - D_eff > 150)
|  +------------------------------------+  |
|                                          |
|  TIER 2: INTERMEDIATE (400-600)          |
|  +------------------------------------+  |
|  | 🥈 90° Tangent Line       [Target] |  | <- Subtle accent border
|  |    Eff: 510  •  Best: 80% (6 strk) |  |    for Target drills
|  +------------------------------------+  |
|  +------------------------------------+  |
|  | ⚪ Speed Control Box      [Target] |  |
|  |    Eff: 530  •  Not played yet     |  |
|  +------------------------------------+  |
|                                          |
|  TIER 3: ADVANCED (600-800)              |
|  +------------------------------------+  |
|  | ⚪ Full-Table Power Draw [Stretch] |  | <- Accessible anytime;
|  |    Eff: 740  •  Best: 33% (2 strk) |  |    labeled Stretch
|  +------------------------------------+  |
+------------------------------------------+
|  [ Dashboard ] [● Skill Tree] [ History] | <- NavigationBar
+------------------------------------------+
```

### Interaction & State Rules
* **Dynamic Difficulty Tags:** Recalculated live using the active session's table modifiers (or the user's default table if browsing outside a session):
  * `Warm-Up` (Muted Gray): $R_{\text{sub}} - D_{\text{eff}} > 150$
  * `Target` (Felt Green): Within $\pm 150$ points of $R_{\text{sub}}$
  * `Stretch` (Amber): $D_{\text{eff}} - R_{\text{sub}} > 150$
* **Active Session Pill:** Tapping `[● 9ft | Std ✎]` in the top-right opens `StartSessionSheet` to adjust table conditions mid-visit or end the session. If no session is active, this slot shows the user's default table in a muted outline.
* **Tier Mastery Indicator:** Displays `Mastered ✓` once the user holds Silver (75%+) or Gold (90%+) on at least 3 drills in that tier.
* **Deep-Link State:** Entering via a Dashboard pillar bar auto-selects that pillar tab and scrolls smoothly to the first `Target` tier.

### Jetpack Compose Layout Mapping
* `Scaffold` with `TopAppBar`
* `SecondaryScrollableTabRow` (min `48.dp` touch height per tab)
* `LazyColumn` using `stickyHeader` for Tier dividers and `ElevatedCard(Modifier.fillMaxWidth().heightIn(min = 76.dp))` for drill rows

---

## Screen 5: Post-Set Rating Summary (`SetSummarySheet`)

**Goal:** Deliver immediate, pool-authentic feedback (animated rating delta, expected vs. actual accuracy, medal upgrades) and keep momentum going with 1-tap drill restarts.  
**Entry:** Tap `Finish Set >` on `SessionLoggerScreen`.  
**Exit:** `Run Drill Again`, `Pick Next Drill`, `End Session` (triggers Shareable Session Card option), or `Undo Set`.

```text
+------------------------------------------+
|                 ------                   | <- Drag Handle
|  Stop Shot Ladder            9ft • Std   |
|  SET COMPLETE                            |
+------------------------------------------+
|         CUE BALL CONTROL RATING          |
|                                          |
|            450  ──▶  459                 | <- Animated Counter
|              ▲ +9.3 pts                  |    (32sp bold)
|                                          |
|     (or: [Warm-Up • Rating Capped])      | <- Shown if is_warmup
+------------------------------------------+
|    ACTUAL      EXPECTED      BEST STRK   | <- Glanceable Stats
|   80% (12/15)    41%           6 🔥      |    (Validates the math)
+------------------------------------------+
|  +------------------------------------+  |
|  |  🥈 SILVER MEDAL UNLOCKED! (75%+)  |  | <- Conditional PR /
|  |  New Personal Best Accuracy        |  |    Medal Banner
|  +------------------------------------+  |
+------------------------------------------+
|                                          |
|  [         ↻  Run Drill Again         ]  | <- Primary CTA (56dp)
|                                          |    Thumb Zone
|  [          Pick Next Drill           ]  | <- Secondary CTA (52dp)
|                                          |
|   [ ↺ Undo Set ]       [ End Session ]   | <- Utility Row (48dp)
+------------------------------------------+
```

### Interaction & State Rules
* **Rating Animation:** Animates from `rating_before` to `rating_after` over `600ms` with a subtle haptic pulse on completion. Positive deltas render in felt green (`▲ +9.3 pts`), negative deltas in muted coral (`▼ -4.2 pts`).
* **Warm-Up Transparency:** When `is_warmup == true` and the player outperformed expectations, the delta shows `0.0 pts` with a `[Warm-Up • Rating Capped]` pill so players never think the math is broken.
* **Small-Set Warning:** If fewer than 10 shots were logged, medals are not awarded; the conditional banner displays a subtle note: *"Log 10+ shots in a set to unlock Medals."*
* **Atomic Undo (`Undo Set`):** Deletes the `drill_attempts` row and child `shot_logs`, reverts `user_skill_ratings` to `rating_before`, subtracts `shots_attempted` from `total_shots_logged`, and returns the player to `SessionLoggerScreen` or `SkillTreeScreen` with a confirmation snackbar.
* **Prevent Accidental Dismiss:** `ModalBottomSheet` disables tap-outside dismissal (`confirmValueChange`) until the user explicitly picks an action so they don't lose the `Undo Set` option.

### Jetpack Compose Layout Mapping
* Non-dismissible Material 3 `ModalBottomSheet`
* `animateFloatAsState` for the rating counter
* `Row` of three equal-weight stat columns
* `AnimatedVisibility` for the Medal/PR card
* Bottom-pinned `Column` with `FilledButton` (`56.dp`), `FilledTonalButton` (`52.dp`), and two `TextButton`s (`48.dp`)