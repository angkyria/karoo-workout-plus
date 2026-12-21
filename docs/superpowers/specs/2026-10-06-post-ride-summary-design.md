# Post-ride interval summary + recovery recommendation — design

Date: 2026-10-06 · Status: approved in brainstorming, awaiting spec review

## Goal

After a workout ride, show the rider how each interval went and how long to
recover, on the Karoo itself, and keep it for later.

- Pops up automatically when the ride ends; a "WORKOUT DONE" chip offers it
  mid-ride as soon as the workout completes.
- Saved, so past summaries can be reopened from the Workout+ app.
- Recovery time: a local estimate immediately, replaced by an intervals.icu-based
  projection once the ride has synced there (fitness / fatigue / form shown too).

Success: after ending a workout ride the rider sees, without touching anything,
per-interval results and a recovery time; reopening it later shows the same plus
the intervals.icu figures once available.

### Decisions made with the rider

| Question | Answer |
|---|---|
| Purpose | Post-ride look + saved history + recovery time |
| Recovery source | Outside service; local estimate first, replaced when available (C1) |
| Services in scope | intervals.icu now. COROS and IntervalCoach are later specs |
| Per-interval content | Planned vs actual time, target, % in range (under / over), average output |
| intervals.icu output | Projected hours to recovery **and** Form / Fatigue / Fitness |
| When it shows | DONE chip mid-ride on workout completion; full summary at ride end |
| Abandoned workouts | Shown, labelled partial |
| UI approach | Compose `SummaryActivity` (focusable: BACK closes, keys scroll) |

### Out of scope

COROS recovery (self-service MCP + OAuth; on-device token handling is its own
spec), IntervalCoach (no public API found), uploads / exports, recovery
accounting for rides intervals.icu doesn't know about, persisting live engine
state across service restarts.

## 1. Capture

### Engine

`WorkoutEngine.Rec` gains `outputSumMs: Double` and `outputTrackedMs: Long`. On
every credited tick where the primary target has an output, add `output * ms` and
`ms`. This uses the same output the status uses (smoothed or instant per
setting), and the same deltas as `inRangeMs`, so pauses never count. On
`restart()` both reset; a target change inside a step (`observe` re-baseline)
does not reset them.

`IntervalRecord` gains `avgOutput: Double?` (`null` when `outputTrackedMs == 0`).
The overlay doesn't use it.

### Ride totals

`WorkoutStreams` gains `RIDE_TOTALS`: `TYPE_TRAINING_STRESS_SCORE_ID`,
`TYPE_INTENSITY_FACTOR_ID`, `TYPE_NORMALIZED_POWER_ID`, `TYPE_AVERAGE_HR_ID`,
`TYPE_ELAPSED_TIME_ID`. They are requested by a new hub owner (`OWNER_TOTALS`)
while a workout is loaded or a summary is pending for the current ride, and read
by name (`DataType.Field.*`), not the first value.

### Moments

1. **Workout completes, ride continues.** `Shown.complete` first true → the
   extension builds a pending summary (ride totals as of now), saves it and
   switches the overlay chip to the DONE variant. Tapping it opens
   `SummaryActivity` for that id with a "ride in progress" note.
2. **Ride ends** (Recording / Paused → Idle) with a `lastShown` from this ride →
   before `engine.reset()`, build the final summary from `lastShown` + the last
   ride totals (`partial = !complete`), save it (overwriting a pending one of the
   same id), launch `SummaryActivity` (`FLAG_ACTIVITY_NEW_TASK`), start the
   intervals.icu fetch.
3. **New workout in the same ride** (engine detects reset with a different step
   count / jump to start) → summarize the previous one as in 2, without
   launching the activity.
4. **Service restarted mid-ride** → only intervals seen since the restart exist;
   the summary is marked partial. No live-state persistence.

Rules in `SummaryBuilder`: under 60 s of total interval time → no summary. Demo
mode summaries carry `demo = true` and are listed only while demo mode is on.

Ride start: the wall clock when `RideState` was first seen turning Recording
from Idle. After a service restart mid-ride that moment wasn't seen: fall back
to `now - ELAPSED_TIME` (pauses make this late, so it's flagged `startApprox`
and matching takes the closest activity that day instead of ±5 min).

Summary id: ride start in epoch ms, plus a suffix `-n` for a second workout in
the same ride.

## 2. Recovery

### Local estimate (`RecoveryEstimate`, pure)

- **TSS available** (> 0): piecewise linear hours over
  `(0, 8) (150, 24) (300, 48) (450, 72)`, capped at 96 h. Source label
  `estimate · TSS n`.
- **No TSS, avg HR + profile:** `hrTss = hours * (avgHr / lthr)^2 * 100`,
  `lthr` = lower bound of HR zone 5, else `0.9 * maxHr`; same curve. Label
  `est. from HR`.
- **Neither:** no estimate, row reads "no load data".

### intervals.icu (`IntervalsIcuClient` pure + `RecoveryFetcher`)

- Auth: HTTP Basic, username `API_KEY`, password = key from settings. Transport
  is karoo-ext `OnHttpResponse.MakeHttpRequest` (WiFi or phone link), injected
  into the client as `suspend (HttpRequest) -> HttpResult`.
- Synced check: `GET /api/v1/athlete/0/activities?oldest=<ride date>&newest=<ride date>`;
  match an activity whose start is within ±5 min of the ride start (closest
  that day when `startApprox`).
- Fitness: `GET /api/v1/athlete/0/wellness/<ride date>` → `ctl`, `atl`;
  `form = ctl - atl`.
- **Verify while writing the plan:** athlete id `0` = key's own athlete; field
  names `start_date_local`, `ctl`, `atl`; whether wellness for the day already
  includes the synced ride's load (if not, add the activity's
  `icu_training_load` to atl / ctl via one day's EWMA step).
- Projection (`FormProjection`, pure): with no more training,
  `atl(t) = atl0 * e^(-t/7d)`, `ctl(t) = ctl0 * e^(-t/42d)`; result = first whole
  hour where `ctl(t) - atl(t) >= -10`, capped at 168 h. Already ≥ −10 → 0
  ("Fresh now").
- Schedule: after ride end at +2, 5, 10, 20, 40 min, then every 30 min up to
  3 h, while the service lives; plus once each time a summary without a result
  is opened. Result stored in the summary file; never refetched once present.
- States shown: no key → nothing; waiting → "intervals.icu: waiting for sync";
  network / 5xx → local estimate stays, "intervals.icu unavailable"; 401 / 403 →
  "intervals.icu: check API key".

## 3. Screens

### `SummaryActivity` (Compose, `WorkoutColors`, Plex Sans Condensed)

1. Header — workout name or date, `COMPLETE` / `PARTIAL 4/8`, workout time,
   workout % in range (large, status color).
2. Recovery — big hours ("~41 h" / "Fresh now"), source label, then
   `Form −24 · Fatigue 88 · Fitness 64` when intervals.icu answered; status line
   otherwise.
3. Ride totals — TSS, IF, NP, avg HR in a 2×2 grid (`--` when missing).
4. Intervals — one row each: `n  actual/planned  target → avg  in-range %`, %
   colored by dominant status, thin under / in / over bar below. Ramps show
   `137→187 W`; shortened (skipped) intervals show actual time muted.

Keys: BACK closes; top-left / top-right (`NAVIGATE_PREVIOUS` / `NEXT`) scroll a
page; touch scroll works. Launched at ride end it sits above Karoo's end-of-ride
screen; closing it returns there.

### DONE chip

When the workout has completed, the overlay chip shows `DONE ✓ 87 %`; tapping it
opens the summary instead of restoring FULL. Other `PanelMachine` rules unchanged.

### Settings

- "Workout history" → list newest first (date, workout, % in range, recovery);
  tap opens `SummaryActivity`; long-press deletes (with confirm).
- "intervals.icu" section — masked API key field, "Test connection" (shows
  athlete name or the error). `icuApiKey` is a new DataStore key; no
  `settings_version` bump (no default changes).

## 4. Components

| Unit | Package | Job |
|---|---|---|
| `WorkoutSummary`, `IntervalSummary`, `RecoveryResult` | `summary/` | `@Serializable` data, `schemaVersion = 1` |
| `SummaryBuilder` | `summary/` | `Shown` + totals + profile → `WorkoutSummary?` |
| `SummaryStore` | `summary/` | `filesDir/summaries/<id>.json`; list / load / save / delete; keep newest 100; `Flow` of changes |
| `RecoveryEstimate` | `summary/` | TSS / HR → hours |
| `FormProjection` | `summary/` | ctl / atl → hours to form ≥ −10 |
| `IntervalsIcuClient` | `summary/icu/` | request building + JSON parsing; transport injected |
| `RecoveryFetcher` | `summary/` | retry schedule, ride matching, write-back |
| `SummaryActivity`, `HistoryScreen` | `summary/ui/` | Compose screens |

Changed: `WorkoutEngine` / `IntervalRecord` (avg output), `WorkoutStreams`
(totals), `WorkoutExtension` (`lastShown`, ride-end hook, totals owner, fetcher,
HTTP transport), `PanelMachine` + `WorkoutOverlayView` (DONE chip),
`SettingsRepo` / `Settings` / `SettingsActivity` (key, history entry), manifest
(`SummaryActivity`), `app/build.gradle.kts` (kotlinx-serialization plugin +
json).

Data flow: streams → engine (`lastShown`) → ride end → builder → store →
activity; fetcher → client → karoo HTTP → store → activity recomposes.

Failures: unreadable / unknown-version files skipped and logged; a failed save
still opens the activity with the in-memory summary; HTTP errors only change the
status line; a fetch interrupted by service death resumes when the summary opens.

## Testing

- JVM: avg output accounting (pauses, restarts, ramps), `SummaryBuilder`
  (partial, < 60 s, demo, second workout), `RecoveryEstimate` curve + HR
  fallback, `FormProjection`, client parsing from recorded JSON fixtures,
  activity matching ±5 min, `SummaryStore` round-trip + pruning + corrupt file,
  fetcher schedule with a fake clock / transport.
- Render: `SummaryActivity` captured under Robolectric into
  `app/build/screenshots` alongside the overlay renders (complete, partial,
  waiting, intervals.icu answered).
- Device: demo-mode workout → end ride → pop-up; BACK returns to Karoo's screen;
  history entry reopens it; real ride with intervals.icu key set.
