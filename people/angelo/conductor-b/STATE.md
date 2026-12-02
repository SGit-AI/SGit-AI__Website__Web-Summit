---
title: "conductor.b@PrompTugal.angelo: state"
summary: Account B's conductor. Main control of Angelo's backlog from 10 November 2026 (Angelo, about 17:15 UTC). Short: what is open, what waits, the last run. The commits are the history.
---
# conductor.b@PrompTugal.angelo: state

**Role:** account B's conductor, a long session Angelo talks to; main control (the desk, desk.conductor@PrompTugal.angelo, is on standby). Runs the article pipeline (people/angelo/proposals/account-move/spec-pipeline-b.md) and routes the backlog (people/angelo/backlog.md). Key: conductor-b-angelo in data/keys.json (session key, sha256:e662d76812739fbd; signing sha256:813a640bff3c423d).

last digest: 2026-11-11T20:10Z; earlier 2026-11-11T11:25Z (team updates: WS-215 Lisbon Fringe, the storm, websummit.com hold); open point: b1 question 4 of 5 (accountant cadence), then 5.

## Before compaction (11 Nov, about 17:35 UTC): open with Angelo, in order
1. **Offers 1 and 2: PARKED** (Angelo, 11 Nov: "Let's park the offers, as we're now working with conductor.fringe@ on an article on the website to clarify how to model agentic semantics and at the same time working on the offers market experiments with Dinis."). Was: offer 1 (people/angelo/pipeline/b3-team-offers/offer-1-our-approach.md, with crafts and skills): send, with the picture page https://web-summit.sgit.ai/people/angelo/pipeline/how-it-works/ as its first link? Recommended yes: one board item for everyone and a commit For: each person's conductor. Offer 2 waits until the capacity board and claim tool exist (handover-market.pm@'s project).
2. **(still open)** **The accountant routine** (trig_01CvoEzp8UjqACZ2EXV3hnFW) has no repository: Angelo attaches SGit-AI/SGit-AI__Website__Web-Summit in its routine settings, or conductor.b@ pauses it. The hourly digest (trig_019P5mmH76wN24vNXQTvbU5C) is paused; digests are gathered on demand.
3. **b1's last question:** share the accountant's reports with Indi's conductor? Recommended: not now.
4. **Leads waiting on him:** prod-pipeline.pm@ (asked "shall I take A?"; its next wake should decide by default); handover-market.pm@ (said it would show a pull request: tell it no pull requests, push to its branch); conductor.fringe@ (which of Dinis's four altitudes MVPs; an OpenRouter key for MVP 1 is Dinis's credit, tier 3).
5. **Usage:** the percentage from Angelo's usage page, to calibrate account B's window against today's spend (about 64 USD by 17:22; the window resets 19:40 UTC).
6. **Later (from the desk's HANDOVER.md):** what Dinis said at 09:00 on 10 Nov (the RiskMandate demos); the construction exhibitor interview notes and consent (the first article through the pipeline); Indi's demo approve button (recommended yes); drafts gw1 and pr1; LinkedIn drafts' three questions.

## How conductor.b@ works now (decided 11 Nov, all in commits)
Route only; never build. Workers: session-less, 20 slots (10 large, 10 small), prompt = preamble + craft + skills + format + name (people/angelo/pipeline/ROLES.md); never a large step on a small slot; no ceiling while usage lasts. Projects: one PM each (<project>.pm@), who starts its own workers and is woken by them through its routine (2-hour backstop), deciding by default below tier 3. Every agentic activity in a commit (runs.md, ledgers, costs in dollars and tokens). Review each branch onto dev, archive finished sessions. Talk to Angelo in formats/conductor.md (snapshot, then one point at a time). When usage runs short: hand over (the handover market, project handover-market).

## Open

- **Private showcase project, code name pending** (Angelo, 2 Dec: "Yes, set it up, go with (c) for now"; first relayed by g.maestro): lead showcase.pm@PrompTugal.angelo, steps research, analysis, showcase design, then a report to Angelo; findings stay in the sessions (option c) until Angelo picks a private home. Nothing about its subject in this repository. Folder: people/angelo/projects/private-showcase/ (neutral).

- **Account B tidied** (Angelo, 1 Dec: "Go ahead"): pool and project branches' deliverables copied onto dev (handover market steps 1 to 7, follow-ups bridge s1 and s2, network-views d1, prod-pipeline A3 to A8, the Android demo's builds and checks, b3); where dev had changed a file too, the branch copy sits beside it as *.from-branch.*. Archived: followups-bridge.pm@ and its s2 worker, handover-market.pm@, handover.agent.b@, conductor.fringe@, policy@. Routines deleted: all six. Left: g.maestro and conductor.b@.

- **g.maestro for this account** (Angelo, 25 Nov: "Since Dinis recommended creating a maestro in all my accounts, this one included, can we streamline the process by already building the maestro in this account? ... I think this account will keep both." then "Yes, fill in the prompt with g"): Dinis's standard start prompt (Site__Agent__Maestro site/factory/dinis-cruz/account-f/start-prompts/maestro.md) filled with owner angelo, account account-b, x g, plus a paragraph on this account; Angelo starts it in a new session with Site__Agent__Maestro attached. conductor.b@ stays as the conductor under it. Its first job: the Factory request for riskmandate-angelo's write access to Site__Tool__CRM and the Gmail tool (Dinis, 25 Nov: "(b) is the best option").

- **The maestros model replaces the handover approach** (Angelo, 24 Nov ~16:20 UTC): "the 2 accounts tied to the riskmandate.ai login, A and B, are both paid by Dinis's, so he's not claiming anything that isn't already his. If he needs extra capacity, he's free to take the capacity of these accounts as they're his. I am only lending the name angelo here and there, but nothing else is technically mine." and "I'm happy to go ahead with replacing my handover approach with this \"maestros\" model, and it should probably first be installed in my account A which is idle for now, then we can install it here too. If he ends up draining these accounts, I'll raise it with him." Kit: PrompTugal__News__Website board/team/maestros/account-e/. Set-up, 24 Nov: account A cleared by the desk (aca824ca); environment maestro-e env_017dBwMytuQnH25cqPfT3wTC on account A, settings checked by Angelo ("All matches"), no secrets; riskmandate-angelo can push to SovereignWebsite/Site__Agent__Maestro and Site__Platform__Owasp only (list_repos, checked from this session; this session never pushes there). Go message to Dinis drafted (Angelo sends it): confirm the QR payload is current, the signers check on dev, abp's review. Then Angelo starts maestro.e on account A. Still to decide: retire handover-market.pm@ and the handover agents; conductor.b@ and followups-bridge.pm@ when a maestro comes to account B.

- **followups-bridge.pm@** (session_01Xp7gj3kNCdJNCbUzSDG81j, wake trig_01AVamZUMw45sJAxPkJZnq3k, workers only; 24 Nov, Angelo: bridge first on the current follow-up list, migrate to Dinis's CRM tool site later; "Go ahead, I'm happy to expand on Indi's work without asking"): BRIEF people/angelo/projects/followups-bridge/. Spec first, then Angelo's read, then build. Angelo also has Dinis's go to join the CRM work ("we've been given the good to go to join efforts with Dinis on the CRM work").

- **crm-pipeline stopped** (Angelo, 15 Nov ~18:10 UTC: "Let's park the crm-pipeline", then "Park I mean stop the pm and stop working on that features."): PM session archived (own cost 5.75 USD; workers 10.45 USD in its runs.md), its wake routine deleted, folder brought onto dev. Indi's conductor had started a UI draft (people/indi/crm-pipeline/, his; Indi is a man, Angelo 24 Nov). The sealed file of Angelo's 53 connections lived only in the PM's session, outside the repository; Angelo keeps his originals.

- **Handover agents disabled** (Angelo, 15 Nov ~18:00 UTC: "Let's disable the handover agents for now."): handover.agent.b@'s wake trig_01AQzbRPx8TT1RzhCZ5N9qJT off; people/angelo/handover/HOLD committed; handover.agent.a@'s wake (trig_01N3fvxJKu6vx39TzAy73nk8) is on account A, not reachable from here: Angelo turns it off there. No requests had arrived in two days; idle cost about 27 USD.

- **Handover agents while Angelo is away (13 Nov):** Angelo: "I'd rather go simple and authorize team members to route tasks and queries to you, and you are authorized to execute them on their behalf." and "Let's create 2 dedicated sessions: handover.agent.b@ for this account and handover.agent.a@ for the other account, that wake up hourly and are instructed this way." Rules: people/angelo/handover/README.md; prompt: agent-prompt.md. handover.agent.b@ started by conductor.b@ (wake :07); handover.agent.a@ started by Angelo on account A (wake :37). Lanes for both wait on policy@ (Angelo asks it); until then they push to handover/a and handover/b.

- **Retired** (Angelo, 13 Nov: "We can retire the riskmandate-android-demo.pm@, the prod-pipeline.pm@, and the network-views.pm@."): their project folders brought onto dev from project/*, wake routines deleted (trig_01GnGftTuQdk1LM63LnvaDtn, trig_01MqHQ7CWqSnu5JGwYRpkQg5, trig_01D39RAzsMdheFWbiBWjttdi), sessions archived. Their open questions (X-ray key and patch 0002; Fringe build and fixes; Kibana key) close with them unless Angelo reopens one.

- **crm-pipeline.pm@** (session_01Xp7gj43XKKzuUiEvg82Fgq, wake trig_01P4tAMLBsNBLGuw2mFPZMNY, fired by workers only, no schedule): the team's client funnel pipeline on the private CRM, started 15:46 13 Nov at Angelo's word, after Dinis's "yes we need a CRM for that"; first task the design, then Angelo's pick. The vault, keys and tokens are tier 3.

- **ALL PAUSED** (Angelo, 13 Nov about 12:50 UTC: "Yes please, pause all agents."): routines disabled: accountant.b@ trig_01CvoEzp8UjqACZ2EXV3hnFW; PM wakes prod-pipeline trig_01MqHQ7CWqSnu5JGwYRpkQg5, handover-market trig_01Sp6G7mUcG4f97btiJRmgK4, riskmandate-android-demo trig_01GnGftTuQdk1LM63LnvaDtn, network-views trig_01D39RAzsMdheFWbiBWjttdi (digest.b@ and conductor.fringe@'s wake were already off; the Fringe is under Dinis's HOLD.md). No worker session running (all archived); the four PMs, conductor.fringe@ and policy@ are idle and wake only when Angelo writes to them. Re-enable a routine only at Angelo's word.

- **riskmandate-android-demo.pm@** (session_01Xp7gj4A4EGPjvb7sQeBEBJ, wake trig_01GnGftTuQdk1LM63LnvaDtn, backstop :12 every 2 hours): Silvio's X-ray demo page (https://web-summit.sgit.ai/people/silvio/app/index.html#xray) as a full-screen menu entry in the RiskMandate Android app, started 21:12 at Angelo's word. Writing to PrompTugal/PrompTugal__App__Android waits for his word (tier 3); the spec is read-only meanwhile.
- **Handover split** (Angelo, 21:3x: "Agree, go ahead"): conductor.fringe@ owns the live packet exchange with Dinis's agents (done 20:28 to 20:32, Fringe 155113b, 606564c); handover-market.pm@ drops its p1 reply and p2 and moves to the capacity board, offer/claim/lapse between accounts, Ollama, AWS (its BRIEF, "Scope changed").

- **network-views.pm@** (session_01Xp7gj49w3HhKrhT64Gp1c1, wake trig_01D39RAzsMdheFWbiBWjttdi): new views of the agent network beside the old ones, started 19:44; Angelo: "Go ahead with the new pm." (relayed to it through its wake routine at 19:49). A first routine was created by mistake bound to conductor.b@'s own session and was deleted at once (trig_01HmFPSdVxxrswJsBuN4adPh).

- **With conductor.fringe@ (Angelo directly):** an article on the Fringe site on how to model agentic semantics; the offers-market experiments with Dinis. conductor.b@ does not duplicate either. The overlap with handover-market.pm@ (its pattern 1 is a reply to Dinis's packet) stays: Angelo coordinates the two himself (11 Nov, to split, merge or leave both: "c").

- **Usage at 17:22 UTC (11 Nov):** account B allowed; the 5-hour window resets 19:40 UTC (hit the limit once, 13:35 to 14:40). API-equivalent dollars by session: conductor.b@ 28.31 (since 10 Nov 17:16; context 461k tokens, the biggest cost), conductor.fringe@ 19.61, prod-pipeline.pm@ 3.54, handover-market.pm@ 2.37, workers 9.99, accountant 0.11; about 64 in all. Recommended: a fresh conductor.b@ session from STATE.md.

- **PM wake routines** (Angelo, 11 Nov: "Go on all three, 2 hours is fine"): prod-pipeline.pm@ trig_01MqHQ7CWqSnu5JGwYRpkQg5, handover-market.pm@ trig_01Sp6G7mUcG4f97btiJRmgK4; workers fire them last; backstop every 2 hours at :12. PMs decide by default below tier 3.

- **Digest rethought** (Angelo: "I think we need to rethink the role of the digest agent because his work will age quickly."): the hourly digest task is paused (it also never got a repository); a digest is now gathered on demand when Angelo asks, from the PMs' "For the digest:" lines and the sources in formats/conductor.md. The accountant task has the same repository problem: Angelo to attach the repository in its routine's settings, or pause it.
- **handover-market.pm@** (project people/angelo/projects/handover-market/): started 16:5x.

- **Usage:** account B hit its 5-hour limit about 13:35 UTC (reset 14:40). alpha's b3 run stopped before any commit; restarted on bravo at 14:41. The 13:58 digest fire made no commit; the accountant's baseline run (13:01) made none either (its session had no repository attached): check the scheduled sessions can clone and push.

- **Scheduled:** digest.b@ hourly at :58 (trig_019P5mmH76wN24vNXQTvbU5C) and accountant.b@ every 4 hours at :58 (trig_01CvoEzp8UjqACZ2EXV3hnFW), both on the smaller model; their results on pool/ops-digest and pool/ops-accounts. Start each digest from digest.md.
- **Angelo's open questions (11 Nov):** who allocates workers (conductor.b@ only, or leads too); planning hand-overs to other team members' accounts before usage runs out ("We should plan and examine how to best do these types of handovers, using our workers approach.").

- **prod-pipeline.pm@** (lead, session_01Xp7gj4eqarFrTq3M9S7GjH): read people/angelo/projects/prod-pipeline/ASKS.md on project/prod-pipeline at each exchange with Angelo; start what it asks; bring its branch onto dev.
- **b1 questions 2 to 5** wait for Angelo (Fringe lead name, budget unit, accountant cadence, sharing with Indi).

- **conductor.fringe@** is running an experiment on one Fringe article at Angelo's ask (11 Nov): no worker duplicates or touches it.
- **conductor.fringe@** (Lisbon Fringe, item 05): read its team/angelo/status.json asks "conductor.b@:" in the Fringe repository when Angelo checks in.

- **ROLES.md** (people/angelo/pipeline/ROLES.md): waiting for Angelo's read before any worker runs.
- **First pipeline item:** Angelo's interview with an exhibitor on agentic governance in construction (the desk's HANDOVER.md, job 2). Waits on Angelo's notes and the consent he recorded.
- **THE RESTART (WS-208), Angelo's piece (RiskMandate demos):** waits on what Dinis said at 09:00.
- **Decisions open with Angelo** (from HANDOVER.md, to bring one at a time): Indi's demo approve button (recommend yes); drafts gw1 and pr1 for his review and the setup-guide correction; LinkedIn drafts' three questions; later items 0-FOLLOW, 0r, 0g, the registration page.
- **Account A:** three app-created tasks (dev.work@, runner.writer@, runner.conductor@) wait for Angelo to pause them.

## Decided by Angelo (11 Nov)

- **Twenty worker slots** ("What about 10 large and 10 small, with the key tenant that if a task requires a large, we don't jump to a small just because there aren't enough large available, we discuss spinning a new large or wait."). Large: alpha, bravo, charlie, foxtrot, golf, hotel, juliett, kilo, lima, mike. Small: delta, echo, november, oscar, papa, quebec, romeo, sierra, tango, uniform (india and xray skipped). A large task never goes to a small slot: no large free means ask Angelo (a new slot) or wait.
- **Lanes:** "I'm happy for opening all 20 lanes immediately but not give wildcards, let's keep the policy agent do its job." policy@ adds the fifteen new names one by one; Angelo asks it in its session.
- **Every agentic activity in commits** ("we want to be able to track each and every agentic activity though commits"): an in-session sub-agent gets its runs.md line, its result and its ledger line in one commit.
- Workers are session-less slots; the prompt (role + skills + format) is the agent; conductor.b@ routes only and stays reactive.

- **Yes to all three** (11 Nov): at most 6 running at once (4 large, 2 small) to start; a small task may use a large slot when no small one is free; go on b0-library.
- **Archive finished workers** ("Yes, please go ahead."): once a worker's commits are on its branch and logged in runs.md, conductor.b@ archives its session (read-only; the record is the commits). A worker is never sent a second message: each job is a new session.
- **Lanes open for all twenty** by policy@ (36a2a0d0, pushed-by ANGELO), named in full.
- **Lisbon Fringe (WS-215, Dinis, due Thu 12 Nov):** "Go ahead, I think I already have access." conductor.b@ started conductor.fringe@PrompTugal.angelo (its own session, its own key, hourly wake to Friday, item 05 the graph), with Angelo's rules added: every activity in commits (team/angelo/runs.md in the Fringe repository), no extra sessions (asks to conductor.b@ in its status.json), tier 3 to Angelo.
- **No automated reading of websummit.com** (Dinis's incident lead, 05:25, Web Summit's Terms 48.2, 52.1): for every worker prompt and the researcher skill.
- **The prompt library approved** ("That's A LOT of text to read. Let's assume it's fine and will refine as we go."): in use from now; corrections go in each skill's Lessons. A rendered page for the library was offered and not taken.
- **Capacity board, updated by every session** ("let's each have each session update the board"; the accountant every 4 hours is too slow for it). **Two offers to every team member** ("1. our conductors/pms/workers approach as a suggestion to consider and get feedback on 2. the handover market model as a request to help members of the team that are short on usage"): drafted in b3-team-offers, sent after Angelo's go on the wording. **Delegate to Dinis's agents from now** while usage is short.

## Waiting on


- Angelo: his read of ROLES.md; the interview notes; what Dinis said at 09:00; whether to tell Jose's conductor about the follow links.
- (done) The push check: this session's first commit 7acabbef6 (live in v0.2.1835) was pushed by riskmandate-angelo; pushed-by says ANGELO.

## Workers

Twenty slots, all in the lane. Ceiling: 6 at once (4 large, 2 small). Running: see runs.md. Log: people/angelo/conductor-b/runs.md.

last_run: 2026-11-10T17:30Z (first run: key, STATE, runs.md, ROLES.md); released 2026-11-11 once policy@ added the lanes (c9c7398)
