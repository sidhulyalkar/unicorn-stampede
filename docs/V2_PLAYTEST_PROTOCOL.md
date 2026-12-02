# Expanded edition: v2 playtest protocol
Proposed 2026-12-02. This supersedes the old two-captain playtest instructions for showcase only; docs/PLAYTEST.md remains historical. Use v1.25 qualified baseline when available, then compare single experimental variants.

## Setup
Recruit 5-8 new players for exploratory usability, including at least one landscape touch user; record familiarity with action/strategy games and control modality, not names or account identifiers. Separate returning-player crossover tests from novice tests. Get permission before recording screen or audio; local event export opt-in, no remote analytics. Use fixed Prismborough/Medium seed if available for comparisons; otherwise record actual seed/config and avoid assuming equivalent layouts. Let players choose training or campaign naturally on the first run. Record build commit, exact artifact hash, browser, viewport and input. Do not use a ranked leaderboard for experimental builds.

## Facilitator script
"Play this game for up to ten minutes. Use whatever instructions the game gives you. You can stop at any point." Do not teach controls or answer how-to questions unless the player is blocked and asks; record timestamp and exact intervention. Avoid requiring think-aloud during time-sensitive play; ask afterward. Time limit is for the study only, not a game loss condition.

## Observation sheet
Participant code: ____  build: ____  seed: ____  world/difficulty: ____  browser/viewport/input: ____
Training chosen: ____  Started campaign: ____  Assistance given: ____

| Event | Active seconds | Independent / assisted / not reached | Note |
|---|---|---|---|
| Deliberate movement and paint | | | |
| Two successful Whips | | | |
| First dash | | | |
| First deliberate smash | | | |
| First intended handoff | | | |
| First unattended useful outcome | | | |
| First distraction response | | | |
| First Team gate understood | | | |
| First capture/rescue opportunity | | | |
| First landmark | | | |
| End/quit/restart | | | |

Use active simulation seconds from log where available, otherwise note manual wall-time and pauses. A deliberate smash is a player-attributed destruction after purposeful steering/Whip/Dash, not autonomous incidental damage. A handoff is intentional if player deliberately presses F/Q/touch Switch and can identify its purpose afterward. Mark not-reached separately; report denominator for every conditional metric. If player never reaches a Team gate, don't count them as a success or silently exclude from reachability statistics.

## Interview (after session)
1. What were you trying to accomplish?
2. What happens to the unicorn you leave behind when you switch?
3. What does TEAM 2/3 mean, if you saw it?
4. What was the most satisfying action? What felt out of your control?
5. What would you do differently on a second run? Would you choose to play again?
Ask for 1-5 ratings (control clarity, impact satisfaction, perceived agency, desire to replay) with brief explanation. Record actual voluntary replay separately from stated intent.

## Analysis and experiment selection
Report individual times and median/range among reached events, count not reached and assisted, observed capture/quit causes, screenshots only with permission. Do not claim significance from 5-8 participants. A repeated blocker across two or more independent players merits targeted investigation. Proposed targets: median first deliberate smash <=45 active seconds; 80% independent intended handoff; 80% Team comprehension among exposed with exposure count; zero unrecoverable errors. Note that missing events and early quits are failures of reachability even when conditional times look good.
For returning player A/B, counterbalance order where feasible, keep config fixed, compare a single hypothesis, record learning and fatigue. Observe 5-10 minutes per variant, allow break, avoid compulsory completion. Example roster experiment: compare wasted switch ratio (switch then leave within 1s without observed useful action, label as proxy, not necessarily wrong), productive route fraction, crisis-resolution time, progress/min and agency. Keep or revise variant based on combined qualitative and quantitative evidence, not one score.
Publish an anonymized aggregate report and next decision in the experiment PR. Keep raw records local. No Bounty submission or messaging Grant as part of study.
