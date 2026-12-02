# Unicorn Stampede v1.25 revival
Date: 2026-12-02

## Baseline
- Main: 5090b4487861f44880ca30c0831af814ea082b36 (merged PR #65, v1.24).
- Preserve release/js13k-2026-submitted unchanged. README records 13,307 / 13,312 bytes for the competition submission.
- Latest main showcase and satisfaction jobs passed; Arcade job 40046245479 failed at v1.22 Firefox tutorial input (captain changed, step was 5 instead of 4). Subsequent mission, touch and attestation jobs did not execute.
- Earlier Arcade ZIP gates passed both browser engines for simulated host lifecycle, four-world conquest/defeat, and cloud identity/conflict handling. Those tests are not a substitute for real hosted play or novice testing.

## P0: restore a qualified baseline
The legacy whip.js capture keyup listener stops propagation for WASD during play; the later multi-input adapter therefore may retain a held key and restore it to K every update. Observe the release in the early showcase prelude, reconcile adapter state, and assert that a real D release clears both states. Capture the synchronous tutorial cycle transition to step 4 before a subsequent frame can move to step 5, and require genuine movement for that next step.
- Run the existing post-js13k and satisfaction gates and the full exact-ZIP Arcade workflow in Chromium and Firefox.
- Preserve all existing tests; do not replace browser input with direct cycle calls.
- If qualification fails, diagnose before merge. Record commit, ZIP SHA and evidence; no approval or publication claims.
- Next regression cases: all WASD keys, focus loss, pointer cancellation/lost capture, pause/restart and two simultaneous inputs.

## P1: first-session fun and clarity
Recruit 5–8 uncoached players; include a touch-first participant. Use the present mission compass and training, not a new tutorial architecture. Record first deliberate smash, first intentional handoff, Team gate understanding, rescue comprehension, first abandonment/blocked state, and favorite moment. Initial design targets (not measured): median first smash <= 45 s, at least 80% identify F/Switch, at least 80% interpret TEAM x/y, no unrecoverable input errors. Compare novice and returning player results. Prioritize repeat friction over more content.

## P2: deepen the defining mechanic
Prototype a local-only tactical herd overview (urgency, route remaining, nearby power-up and capture), explicit switch reason, and an optional deliberate target override. Keep the existing F smart-switch default and rapid-scan behavior. Evaluate route lifetime and useful unattended work, time in distraction, switch frequency, rescue success, victory, and perceived control. Use existing hook seam; no duplicate objective or scoring authority. Start in Prismborough and test all worlds before promotion.

## P3: make the city a reactive playground
Experiment with authored district-specific challenges, readable local defensive escalation, coordinated multi-unicorn demolition and improved collapse/paint aftermath. New effects must convey state or reinforce feedback. Keep world identity and procedural rendering, use measured frame budgets and seeded visual captures. Do not create another world until existing campaign loop and attention tools are proven.

## P4: replayability and publication
Add reproducible challenge seeds, personal bests and a small challenge ladder only after the core loop is stable. Preserve existing three-star mastery and distinguish campaign score from bounded ranked score. Client-side scores are not trusted anti-cheat. Keep personal-site/offline play independent of optional platform SDK. Bounty submission remains optional; actual studio preview and review remain external gates. Do not contact Grant or submit without a separate decision.

## Working agreements
Small branches and draft PRs; one hypothesis per gameplay change; no changes to competition release. Verify exact shipped artifact, keyboard/mouse, landscape touch, Chromium/Firefox, persistence and end-state latching. Keep a release build playable while experimenting; document performance and usability results separately from aspirations.
