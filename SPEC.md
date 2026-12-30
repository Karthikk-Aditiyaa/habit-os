# Behavioral Habit OS — Technical Specification

## 1. Core Philosophy & Stack
- **Goal:** Solo, zero-friction, offline-first PWA designed around behavioral psychology (Implementation Intentions, Tiered Floors, Urge Surfing, Anti-AVE Scoring, Kaizen Progression).
- **Stack:** React 18+, TypeScript, Vite, Tailwind CSS, Dexie.js (IndexedDB), Lucide Icons, `vite-plugin-pwa`.
- **Design:** Utilitarian dark mode (`#09090b` background, `#18181b` cards, crisp borders, high-contrast typography). Mobile thumb-friendly bottom nav + desktop keyboard shortcuts (`j`/`k` navigate, `Space` check-in, `u` urge timer).
- **Data Ownership:** 100% local IndexedDB via Dexie. Full JSON export/import with schema validation + CSV export.

## 2. Custom Day Cutoff
- Configurable `dayCutoffHour` (default: `4`, meaning 4:00 AM).
- Any timestamp before `04:00` local time belongs to the previous calendar date (`YYYY-MM-DD`). All date logic MUST go through a single pure helper `getEffectiveDate(date, cutoffHour)`.

## 3. Data Schema (Dexie)
- `identities`: `{ id, name, color, icon }`
- `habits`:
  - `id`, `title`, `identityId`, `kind` (`'build' | 'break'`)
  - `measurement` (`'binary' | 'quantitative' | 'tiered'`)
  - `unit?`, `floorTarget?`, `standardTarget?`, `eliteTarget?`, `quickIncrements?` (e.g., `[5, 10, 25]`)
  - `cue` (string: "After X / When Y"), `replacementAction?` (for `'break'` habits)
  - `stackParentId?` (optional linked habit)
  - `timeBucket` (`'morning' | 'afternoon' | 'evening' | 'anytime'`)
  - `schedule`: `{ type: 'daily' | 'weekdays' | 'x_per_week' | 'interval', days?: number[], targetPerWeek?: number, intervalDays?: number }`
  - `archived`, `createdAt`, `lastRatchetPromptAt?`
- `logs`:
  - `id`, `habitId`, `date` (`YYYY-MM-DD`), `status` (`'floor' | 'target' | 'elite' | 'missed' | 'skipped' | 'clean' | 'slip'`)
  - `value?` (number for quantitative), `triggerTag?` (`'low_energy' | 'no_time' | 'distracted' | 'forgot' | 'hungry' | 'angry' | 'lonely' | 'tired' | 'bored' | 'stressed'`)
  - `note?`, `updatedAt`
- `urgeLogs`:
  - `id`, `habitId`, `timestamp`, `date`, `durationSeconds`, `triggerTag`, `outcome` (`'resisted' | 'slipped'`)
- `settings`: `{ id: 'user', dayCutoffHour: 4, weeklyAuditDay: 0 }`

## 4. Behavioral Algorithms (Pure, Unit-Tested Utilities)
- **Habit Strength (0–100% EMA):**
  - Decay factor per scheduled day: `m = 0.93` (half-life ~10 days; smooth, forgiving, responsive).
  - Daily score `v`: `elite = 1.0`, `target = 1.0`, `floor = 0.65`, `clean = 1.0`, `missed/slip = 0.0`.
  - If `status === 'skipped'` or unscheduled day: `S_t = S_{t-1}` (no penalty).
  - Otherwise: `S_t = S_{t-1} * m + v * (1 - m)`.
- **Never Miss Twice Flag:** True if habit was scheduled on the previous effective day and status was `'missed'` (or unlogged).
- **Kaizen Auto-Ratchet:** Trigger suggestion if `kind === 'build'`, quantitative/tiered, strength >= 85%, and last 14 scheduled days have >= 85% `target`/`elite` completion (and not prompted in last 14 days).

## 5. Views
1. **Today (Default):** Grouped by Time Bucket (auto-expands current bucket). Shows Cue under title, 1-tap Floor/Target/Elite or Quick-Increment logging, "Never Miss Twice" amber badge, and 1-tap "Urge" button on `'break'` habits.
2. **Urge Surfing Modal:** Full-screen dark focus overlay. 10-min countdown timer (with option to finish early), 4-4-4-4 box breathing circle, displays habit's `replacementAction`, 1-tap HALT trigger selector, logs `resisted` or `slipped`.
3. **Analytics:** 365-day custom SVG GitHub-style heatmap (overall + per-habit), Habit Strength trend, Identity Votes bar, Day-of-Week completion chart, and Friction/Trigger frequency breakdown.
4. **Weekly Audit:** Auto-generated Sunday review card showing top habit, top friction trigger, resisted urges count, and 1-click Kaizen ratchet actions.
5. **Settings & Data:** Cutoff hour, Identity manager, JSON backup/restore, CSV export.
