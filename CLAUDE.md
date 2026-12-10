# The Forge — notes for Claude

Sam's strength + speed training app for himself (adult, former D3 athlete) and his 13-year-old son Max. Live at
https://samahlersmeyer-prog.github.io/the-forge/ (GitHub Pages from `main`, installed on iPhones as a home-screen app).
Pushing to `main` deploys. Built like Big Dawg Daily (`samahlersmeyer-prog/bigdawg`): static files + Google Sheet/Apps Script.

## Working rules
- After any change: `python3 tools/stamp.py`, then commit and push. It runs the engine checks (`node tools/test-engine.mjs`)
  and refuses to stamp if they fail, then bumps `?v=` and the `sw.js` cache so phones update. Never hand-edit `?v=` or `V`/`SHELL` in `sw.js`.
- Try changes with `node tools/dev-server.mjs` (runs the real `server/Code.gs` against an in-memory Sheet; PIN 1234;
  `NO_COACH=1` tests the free Coach mode). Check on a 390px-wide screen — inputs need `min-width:0`/16px font or iPhones zoom and scroll sideways.
  `stamp.py` also runs `node --check` on every js file.
- Commit messages: short, plain, feature-first.
- Keep this file current and about a page.

## Programming rules (Sam's, don't break them)
- ONE core lift per session: Squat, Bench, Clean and Deadlift each get their own day. Never two on one day — this includes
  teen technique variations (goblet squat = squat, DB bench = bench, hang clean pull/hang power clean = clean, trap-bar = deadlift).
- No separate speed days needed: sprints/agility/ladder + jumps/throws open every lifting day. Only a 5-day week adds a light Athletic Day.
- 4 days: adult Mon SQ · Tue BP · Thu CL · Fri DL; teen Mon · Tue · Thu · Sat (clean and deadlift not back to back).
  2–3 days: lifting days rotate SQ → BP → CL → DL (`nextDay` in engine.js).
- Teen: form gate (2 sessions at top of range with form 4–5 before +weight), small jumps, no max-testing language,
  16-lifting-set soft cap, never two lower-body lifting days in a row, parent notes on teen sessions.

## Layout
- Tagline: “As iron sharpens iron, so one person sharpens another.” (Proverbs 27:17) — `TAGLINE` in views.js; shown on sign-in and the workout summary (not Home).
- `index.html` markup only. `styles.css` all styles (light/dark by system; adult = forge orange, teen = blue via `body.teen-on`).
- `config.js` — Apps Script `/exec` URL (blank = phone-only mode).
- `js/data.js` — exercise library `EXERCISES` / `EX` (form cues split by " | ").
- `js/howto.js` — `HOW[id]`: plain-English what/setup/steps + YouTube demo search for every exercise; `howBlock()` shows it on Plan and in the runner (open the first time a lifter does it). Every new exercise needs a HOW entry — the engine check fails without one.
- `js/engine.js` — pure logic: `generatePlan`, `nextDay`, `suggest` (double progression), `scoreWorkout` (PRs, XP, streak + monthly freeze, badges).
- `js/core.js` — local DB mirror of the Sheet, outbox (`af:out`) + `sync()`/`flush()`, `api()`, toast/modal/confetti/chime, `show(view)`, `ACTIONS` click delegation (`data-act`).
- Tabs: Home · Plan · History · Progress · Me. Coach is a screen opened from Home's Coach card and the workout ⋯ menu.
- `js/views.js` — Home (level, today, week strip, monthly challenges, ⚔️ head-to-head, coach, family), Plan (days collapsed,
  next one open), Progress (`lineChart`/`barChart` SVG: e1RM trend — teen shows top set weight, no max language — drills,
  weekly work), History (month calendar + list; tap a workout to see/fix numbers and notes — XP/badges don't re-score),
  Monthly challenges (`challengesFor`: built from the lifter's own numbers before the month; teen = 💯 Max Effort and needs a
  parent's 👍 via `ch-ok`; +100 XP each, all three = 🏅 badge; approvals live in Progress.`approved`), Profile/specs form (new lifter = 3 steps; first run does Sam, then
  "Now add Max", and Max's plan opens in coaching mode), lifter switcher. Tapping someone in Home's Family card
  = coaching them (`AS`/`coachAs()` in core.js): `profile()` follows them, a banner shows "Coaching Max · Back to Sam", lasts 6 h.
- `js/workout.js` — in-gym runner; state saved per workout in `af:w:*`; finish → Sets/Metrics/Sessions/Progress rows.
  Start → 3-tap check-in (sleep/soreness/energy, score 0–6; ≤2 offers a lighter day: −10% main lift, −1 set accessories/sprints,
  saved as Sessions.`readiness`). Hold timer (3-2-1 then countdown, auto-logs; also warm-up/cool-down). Warm-up sets with
  plates on core lifts (`rampSets`, `platesFor`, 45 bar). Supersets: back-to-back accessories pair as A1/A2 (`pairsOf`), toggled
  in ⋯. ⋯ menu: add / swap / remove / supersets / Ask Coach. `canUse()` enforces one core lift per session and teen-safe lists
  (beginner teens stay on technique versions). Rest timer beeps at 3-2-1 and flashes GO.
  "Workout day" picker on finish (today or up to 7 days back) for typing in numbers after the fact.
- `js/coach.js` — Coach. `coachOn()` = Sheet says an API key is set → in-app answers, `vetChanges()` checks every
  workout change in code (teen: never heavier, never more sets, never a second core lift). Otherwise free mode:
  `openInClaude()` opens claude.ai/new?q= with rules + context.
- `js/boot.js` — PIN once per phone, who's training, first sync, service worker. Never a blank screen: render errors show a card
  (`showCrash`) with Reload / "Reset this phone" (clears `af:*`, caches, service worker); sign-in has a "Stuck?" link + 8 s watchdog.
- `server/Code.gs` — Apps Script backend (tabs auto-created, PIN check, `sync`/`save`, `coach`/`recap` via the Anthropic API;
  key in Script Properties `ANTHROPIC_API_KEY`; model in Config tab "Coach model"). `server/Loader.gs` is pasted once and
  pulls `Code.gs` from GitHub, so server changes go live in ~10 min with no deploy.
- Sheet tabs: Profiles, Plans (days/schedule/rules as JSON), Sessions, Sets, Metrics, Progress, Recaps, Coach, Config.

## To-do
- Sheet connected (Nov 2026): "The Forge — Data" in Sam's Drive, Apps Script project "The Forge Server", web app deployed
  (Execute as Me, Anyone), URL in `config.js`. PIN lives in the Config tab. Coach is in free mode until an API key is added (README step 5).
- Ideas: coach-written weekly plan tweaks; let Sam set which plates he owns (PLATES in workout.js).

## Skills (check these first)
This repo ships skills in `.claude/skills/` (brainstorming executing-plans impeccable ponytail ponytail-audit ponytail-review security-audit systematic-debugging verification-before-completion writing-plans ). Before starting a task, check which apply, read that SKILL.md, and follow it.
- **ponytail** — every coding task: smallest change that fully works; reuse what's already here. `ponytail-review` / `ponytail-audit` to trim bloat.
- **brainstorming → writing-plans → executing-plans** — new features or anything bigger than a quick fix.
- **systematic-debugging** — any bug: find the root cause before changing code.
- **verification-before-completion** — test it before calling it done.
- **impeccable** — any UI work: new screens, polish, `/impeccable audit`. Prefer it over frontend-design.
- **security-audit** — before handing the app to anyone, before launches, and after adding logins, firestore.rules, Apps Script endpoints or anything storing people's data. This repo only.

## Model routing
The main session runs on Sonnet (`.claude/settings.json`). Hand work to the subagents in `.claude/agents/`:
- Searching, reading, lookups → **scout** (Haiku)
- Building and fixing → **builder** (Sonnet)
- Design, mystery bugs, auth/payments/security → **architect** (Opus) first, then **builder**
