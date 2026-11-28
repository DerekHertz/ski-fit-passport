# HANDOFF — DerekHertz/ski-fit-passport

- Repo: https://github.com/DerekHertz/ski-fit-passport (public, MIT, default branch `main`)
- Last run: 2026-11-28 18:31 UTC
- Orchestrator: `fallback` (Claude Code Chief of Staff). Derek assigned this project to Claude Code. Grok Chief of Staff manages bots only and does not own this repo.
- Last verified against GitHub: 2026-11-28 18:31 UTC
- HANDOFF.md read at start: none (first run; repo held only LICENSE + initial commit)
- Disagreements with GitHub: none
- Truncated queries: none (every label query returned fewer than 1000 rows)
- Autopilot: not set. **Every merge is held for Derek.**

## Current state

The kickoff design session with Derek is complete, and all architecture decisions are recorded in `docs/decisions/0001-v1-architecture.md`. v1 is broken into 4 weekly milestones (M1-M4) with 16 issues (#1-#16). Each has an acceptance checklist and a runnable check. Issue #17 batches the asks for Derek. No code exists yet and nothing has been dispatched: this pass was design and ticketing only, by Derek's instruction. Next run: once Derek approves (#17), dispatch #1 (skeleton + CI). It is verification-first, so no feature ticket starts until #1 and #3 are merged and green.

## In flight

None. No branches, PRs or owner threads besides this handoff PR.

### Dispatch order for the next run
1. **#1** Skeleton + CI. Sole first ticket. The PR gets `needs-derek` (CI workflow change).
2. **#2** Hard-rule guards and **#3** verify-ski-fit-passport driver run in parallel once #1 is merged.
3. M2: #4, then #5 and #6 in parallel, then #7 (needs #5 and #6). #8 can run in parallel with #5-#7 once #4 is merged.
4. M3: #9, then #10. #11 and #12 run in parallel. #10, #11 and #12 need Derek's fixture data (#17 item 4); synthetic fixtures unblock the math parts first.
5. M4: #13 and #14, then #15. #16 (polish) runs last and collects nitpicks throughout M3 and M4.

### Dispatch prompt template (every implementer)
> Implement issue #N in DerekHertz/ski-fit-passport. Work in your own worktree off `main` on branch `feat/<N>-<slug>`, with one PR. Read `docs/decisions/0001-v1-architecture.md` and the issue first. Use these pstack skills (read `~/.claude/plugins/cache/cursor-plugins/pstack/<newest>/skills/<name>/SKILL.md`): `architect` before code, `tdd`, `principle-prove-it-works`, `principle-type-system-discipline`, `blast-radius` if the PR touches CI, project config or the hard-rule guards, `principle-attack-the-premise` after two failed fix rounds, `correct` for a repeated mistake. For #3 also use `create-verification-skill`, and for #7 `create-formal-verification-skill`. You write on Windows: macOS CI is the source of truth. Push and read the run with `gh run view`. Only use Derek's MacBook through the T3 device host, and only after #17 item 2 is confirmed. Never edit the issue checklist. Paste the runnable check output and the CI run link at the head SHA on the PR. Never merge. Never touch secrets, signing, or branch protection.
> Model: opus, high effort. Review: one Codex `gpt-6.2-sol` (high) review per PR in a read-only sandbox (fall back to a fresh opus reviewer and say so), then one `swarm` at the code-ready commit.

## Merge-ready

None.

## Needs Derek

Everything is in **#17**:
1. Approve the plan: milestones M1-M4, issues #1-#16, and ADR 0001 (in this PR).
2. Set up the MacBook as a T3 SSH device host (Remote Login, Xcode, `brew install xcodegen`, SSH key from the PC, add the host in T3). Confirm before agents use it. Never register it as a GitHub self-hosted runner.
3. OK the CI workflow in #1's PR when it arrives, then OK branch protection (required checks `lint`, `core (ubuntu-latest)`, `core (macos)`, `vision`, `app`, plus his review).
4. Fixture data: foot photos next to letter paper and next to an ID-1 card with tape-measured ground truth, side photos, and lunge traces from a sensor-logger app. Plus a decision on whether real foot photos may be committed to the public repo.
5. Apple developer account status: a free personal team for on-device runs, or the paid program for TestFlight.
6. Confirm the `codex` CLI is available for PR reviews.

### Manual on-device checks only Derek can do (tracked in #15 as `docs/manual-device-checks.md`)
- Live camera capture on a real iPhone: reference detection under home lighting and on carpet vs hardwood.
- Real-foot accuracy against a tape measure (both feet, paper and card references).
- Dorsiflexion lunge with the phone on the shin: guidance timing, haptics and spoken cues feel right.
- The share sheet sends the card to Messages and AirDrop, and the QR scans legibly with a stock camera on another phone.
- Overall feel: Derek's UI review against the `ui-screenshots` gallery.

## Always-ask items

Never merge without Derek's explicit OK: auth, payments, data deletion, secrets, **CI workflows or branch protection**, **Apple signing or developer-account items**, and any change to Derek's PC or MacBook outside the repo. An agent's say-so (including the orchestrator's) is never approval. Never merge with a failing or missing check. This project is not autopilot: every merge is held for Derek with `needs-derek`.

## Later

- A rental-shop scanning profile and app (shops read the QR straight into their system).
- A fragment-URL QR plus a static web viewer (GitHub Pages) so a shop's browser renders the card. Needs a Pages deploy (a CI change).
- LiDAR scanning on Pro iPhones (the CU Boulder SCARPA prototype struggled with noisy ARKit meshes).
- A TrueDepth (front camera) depth-based foot scan.
- A custom CoreML foot-segmentation model.
- A shell-fit and hot-spot coach.
- A trip log linking fit to pain.
- HealthKit prefill for height and weight.
- Pixel snapshot regression tests (light/dark, largest Dynamic Type), recorded on the MacBook.
- iCloud sync of the profile (opt-in).

## Decision trail

- `docs/decisions/0001-v1-architecture.md`: every kickoff decision, the rejected alternatives, the type sketch, and where formal verification pays off.
- Issue #17: Derek's asks and approvals.
- Kickoff session (2026-11-28, Claude Code thread with Derek): Q1 pipeline (auto + confirm); Q1b-d reference (Derek pushed back on paper-only and card friction, so the decision is any known rectangle: letter, A4, or an ID-1 card); Q1e instep (both); Q2 dorsiflexion (inclinometer default, camera alternative); Q3 raw measurements + derived on demand; Q4 versioned plain-text QR; Q5 FitCore + FitVision + XcodeGen; Q6 hybrid CI (Derek proposed his MacBook, so it is a device host, not a self-hosted runner).

## Queue

| # | Title | Milestone | Labels |
|---|---|---|---|
| 1 | Repo skeleton + macOS CI | M1 | — (next to dispatch; its PR will get `needs-derek`) |
| 2 | Hard rules by construction | M1 | — |
| 3 | verify-ski-fit-passport driver | M1 | — |
| 4 | FitCore measurement model and units | M2 | — |
| 5 | Ruleset 2026.1: Mondo range, last band, volume | M2 | — |
| 6 | Ruleset 2026.1: pole, ski length, flex | M2 | — |
| 7 | Bounded-exhaustive verification of mapping math | M2 | — |
| 8 | SFP/1 fit-card text codec | M2 | — |
| 9 | Reference detection + homography | M3 | — |
| 10 | Foot outline: length and width | M3 | — |
| 11 | Instep side photo | M3 | — |
| 12 | Dorsiflexion: inclinometer + camera | M3 | — |
| 13 | Guided capture UI | M4 | — |
| 14 | Form, results, fit card + QR, persistence | M4 | — |
| 15 | README, demo, manual checklist | M4 | — |
| 16 | UI polish batch | M4 | — |
| 17 | Derek asks: kickoff decisions needed | — | `needs-derek` |

No item carries `orchestrator:fallback` or `orchestrator:grok`. This single pass holds nothing at exit.
