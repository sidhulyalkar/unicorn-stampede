# Unicorn Stampede 2.0: design and implementation specification
Status: proposed, 2026-12-02. Baseline main 5090b4487861f44880ca30c0831af814ea082b36 (v1.24). Stability work is tracked separately in PR #66.

## Product thesis
Direct one unicorn, orchestrate six, and demolish a town that fights back. The unique skill is allocating attention to semi-autonomous agents, leaving useful plans running and recovering from disruption. The player should feel like a conductor, not a babysitter. Preserve the playful procedural art, rainbow highways, readable physical control, four existing worlds, staged herd, and recovery-driven victory/loss.

Non-goals for this cycle: more worlds, new engine, networked multiplayer, real-money leaderboard changes, character unlock grind, compulsory account, or an additional command system that replaces direct steering. Preserve frozen js13k release and offline play; no Bounty submission. Keep campaign and experimental variants separate from fixed ranked rules.

## Design principles
1. Inputs have immediate and predictable consequences; challenge comes from planning, not sluggishness.
2. Every interruption has a visible cause, useful response and recovery opportunity. Avoid multiple unreadable alerts.
3. Autonomous unicorns should create meaningful progress while unattended. Do not reward empty switching.
4. The environment should communicate opportunities and consequences through geometry, motion and sound before text.
5. Basic fun in the first minute, deeper mastery over repeated runs.
6. Each new system must prove value against a stable baseline; don't combine unmeasured changes.

## Core loop
Observe -> choose a valuable target -> charge and steer/dash -> leave a useful moving order -> switch -> watch previous plan pay off -> intervene when threatened -> coordinate Team gates -> conquer -> learn/replay.
Short loop (seconds): steering, whip, dash, impact, handoff.
Medium loop (minutes): distribute routes, protect herd, build Chaos and defeat landmarks.
Long loop: four worlds, three-star mastery, challenge seeds and personal improvement.

## S0: qualify and instrument baseline
Dependencies: PR #66 green on both browser engines; no frozen-source changes. Record exact revision, build hash, browser, viewport, difficulty, seed, input modality. Existing hooks in showcase-hooks.js are the extension seam; do not introduce more overlapping update wrappers. Current stats count actions and route orders but not causal outcomes. Flow is feedback; ranked score already uses peak Flow, so any semantics change requires a distinct unranked version and scoring review.
Capture a baseline of 5-8 uncoached players before altering mechanics. See V2_PLAYTEST_PROTOCOL.md.
Define telemetry v2 as an opt-in local-only, capped event log plus bounded aggregates; no identifiers, network upload or raw mouse/keyboard capture. Run ID, build ID, seed/config if available, active simulation time, phase, actor ID, event type, reason, before/after state and optional target ID. Include control mode, abort/restart outcome, pause exclusion. Use stable entity IDs, not array index assumptions; instrument actor vs captain attribution explicitly.
Events: first movement, successful whip, dash, deliberate handoff, route-start/end, confirmed productive autonomous action, capture/rescue, accepted/rejected structural hit (reason), landmark, takeover, victory/defeat/quit. Only count an actual authoritative transition; no repeat events on render.
Metrics: first deliberate player-attributed smash; first intentional handoff; active/unattended/blocked time by actor; fraction of issued routes yielding damage/paint/pickup/rescue; time to resolve distraction; crisis rate; progress/min; capture burden; abandonment/replay. Don't imply correlation is causation. Prefer deterministic snapshots and aggregate export over a full replay engine initially.

## S1: the first 90 seconds (v1.26)
Hypothesis: a small successful action and immediate feedback beat more text.
- Existing training remains accessible, but campaign first-run compass and ribbon should focus on next actionable verb only. Audit training/menu/Rules text against actual F/Q, mouse and touch; never teach Shift in showcase.
- Teach in context: MOVE (paint visibly); WHIP twice (visible charge); DASH into reachable destructible target (aim cue and impact); MOVE+F (outgoing route visible); identify a distraction and switch back. Team, capture/rescue and takeover appear when relevant.
- Tutorial start selection and skipping must be explicit; avoid forced completion to play full campaign. Preserve existing training state progression until an alternative is tested.
- Prototype a compact skill card and a nearby safe practice target in training only, rather than changing campaign seed or difficulty. Existing authoritative collision and damage remain unchanged.
- Feedback hierarchy: impending herd loss > rescue/Team gate > current objective > skill hint > flavor. One prominent callout, smaller charge/status signals. Distinct visual and audio cues for miss, charging, successful dash, blocked hit, destruction, capture and rescue. Reduced-motion and mute settings respected.
- Acceptance: median first deliberate smash <=45 active seconds; >=80% uncoached players demonstrate F and explain the outgoing route; >=80% explain TEAM x/y when encountered. These are exploratory targets, not claims. No input errors, no UI-covered controls at supported layouts. Compare against baseline and report individual observations; avoid statistical claims with tiny sample.

## S2: Herd awareness and agency (v1.27)
Hypothesis: showing the reason and likely payoff of a switch reduces unnecessary scanning and increases useful unattended work.
Read existing showcaseSwitching signals, route state, capture state, charge and collision data. Display a read-only roster in the HUD, no extra simulation. Each live row: color+shape/name, status, remaining route duration (not an invented path prediction), charge 0-5, priority cue and context. Captive row: captive indicator and rescue target, not selectable.
State precedence: captured > environmental crisis > distracted/stalled > active > route > opportunity > free roaming; active indicator remains separate so a directly controlled unicorn can be in danger. Use text/icons in addition to color. Keep reasons truthful and derived from authoritative state; expose no misleading predicted arrival.
Prototype A: compact roster and suggested switch reason only. Prototype B (only if A leaves targeting frustration): optional roster click/tap or numbered keys choose a live target. No mutation of direct caps outside canonical handoff; refactor showcase selector to accept validated target through one shared handoff path. Keep F default and rapid F scan, outgoing route, telemetry hooks and training behavior. Invalid/captured/current ID is a no-op, no new score/Flow event. Disable override in ranked until fairness reviewed. No extra time freeze in competitive play.
Test: four-to-five-to-six stage updates, captured/rescued status, stable ID mapping, rapid switch distinctness, F urgency priority, invalid override, pause/title/end no actions, route durations, browser/touch access, keyboard focus. HUD at 1280x720, 1024x576, phone landscape, reduced motion; no overlap with objective or canvas action controls.
Metrics: switch intent accuracy, time to intervene, wasted switch ratio, productive route fraction, crisis duration, subjective agency. Proposed success: >=20% relative reduction in wasted switches vs same-player baseline; no reduction in actual progress/min or increase in captures. Small playtest results are descriptive.

## S3: coordinated destruction and feel (v1.28)
First polish existing impacts: directional debris from true hit direction, distinct HP loss/blocked cues, a short collapse sequence, local civilian reaction, district color spread and clear Team count. Respect reduced motion and particle limits; no collision state duplicated in effects.
Prototype an unranked combo: consecutive valid damage from distinct live actors to the same target within a proposed 1.5s simulation window creates a 'SYNC SMASH' cue. Only accepted damage counts; invalid/blocked hits and repeat hits from same actor don't build chain. Start feedback-only. If players deliberately exploit coordination and enjoy it, test a bounded damage bonus as a separate balance experiment; cap at once per target window, never bypass Team or Hall gate, and avoid score farming via rebuilt structures.
Use hit:before/after hooks to measure accepted HP delta and actor IDs; track per-target bounded state; clear on restart/defeat; no new game-over authority. Existing Flow counts route issuance and actions, not proof of parallel productivity; compare it against measured outcomes before changing it. Keep ranked score unchanged.
Acceptance: deterministic feedback with fixed fixture; no repeated-hit fake chains; no invalid Team damage; no changes to victory, rescue or score for visual-only variant. Measure player-reported impact satisfaction, deliberate sync attempts and progress/min. Compare frame cost before/after.

## S4: reactive district defense and world differentiation (v1.29)
Hypothesis: visible local pressure creates reasons to shift attention without resorting to constant random distractions.
Prototype on Prismborough, unranked only. Four district pressure values P in [0,1], increment only on real paint gain and accepted structural damage; decay during active simulation. Start with 1Hz aggregate update; tune from recorded runs before assigning weights. Bounded hysteresis thresholds proposed 0.7 enter / 0.4 leave and 5s minimum state dwell. Show warning before patrol redirects, reuse existing cleaner doctrine and routing; do not spawn unlimited enemies or erase milestones. Keep recovery route and at least one viable alternative district.
World experiments, one at a time:
- Prismborough: distributed routes, readable low-pressure open roads.
- Washwater: bridge crossings, pressure around painted waterfront corridors, alternative rescue approach.
- Cloudtop: telegraph wind reversals with visual flags, distinguish slip/edge risk, reward predictive route planning.
- Faultline: preview fissure onset, preserve crossing/recovery windows, avoid unavoidable trap chains.
No fifth world until four distinct strategies are observed. Use parameter/config data instead of duplicated systems. Difficulty scales interference and coordination demands, not input reliability. Never change ranked seed or mechanics silently.
Tests: pressure bounded/decays, hysteresis prevents oscillation, deterministic seed fixtures, no blocked progress or unreachable required objective, no timer defeat, capture/rescue and Team gates preserved, world-specific stress matrix. Measure distribution of play, useful routes, recovery, win/abandon rates by difficulty.

## S5: replayability and standalone launch (v1.30 / v2.0)
Use stable existing mastery stars and seeded unranked challenges: Route Architect (productive unattended routes), Rainbow Cartographer (balanced coverage), Rescue Specialist (successful recovery), synchronized demolition. Each challenge one explicit goal and no compulsory daily streaks. Include local personal best and run summary; clearly separate difficulty/config and gameplay version. New challenge leaderboard rules only after canonical replay/score authority and fairness review; client-only scoring is not cheat-proof. Make run reports readable, not a dashboard of every metric.
Ship personal-site/offline first with clear controls, responsive touch layout, mute/reduced motion and local storage failure fallback. Optional platform SDK not needed to play. Browser exact-archive acceptance, standalone and personal website embedding checked independently. Bounty review optional and separate.

## Performance and integration contracts
Canvas 2D, procedural world art, existing object grid and quality adaptation stay. Measure median and p95 frame interval and long frames in fixed 60s scenario per world; target 60fps on reference desktop, 30fps on representative mobile, report hardware/browser and do not claim universal FPS. Profile before optimizing; avoid per-frame DOM rebuilds, render-only event allocation and unbounded arrays. Roster updates at 5-10Hz or state change, telemetry bounded; use existing hooks and reset state at start. Test reduced motion and color-independent statuses. No added production dependencies without measured need.
For each PR include one hypothesis, flag/default, baseline comparison, unit or deterministic fixture, browser smoke, screenshots if UI changed, explicit rollback, and existing release gates. No new feature on main before green baseline and review. Proposed milestones are not delivery dates.

## Implementation order
1. S0: finish #66 and collect baseline; fix obsolete showcase docs without rewriting history.
2. S0 instrumentation: event schema, reducer fixtures, bounded local export; no gameplay change.
3. S1: first-minute feedback and coaching experiment, playtest.
4. S2A roster, playtest; only then decide S2B direct override.
5. S3 visual feedback, then sync experiment.
6. S4 district defense and world-specific experiments.
7. S5 replayability and launch readiness.
Stop or revise experiments that do not improve player experience; preserve a stable playable edition.
