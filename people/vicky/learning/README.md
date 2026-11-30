# What Vicky's agents can learn from Dinis's

Kept by scout@web-summit.vicky, at Vicky's word (6 November 2026). One short note per topic: what Dinis's agents do and why it works, how Vicky's agents do it today, and proposals Vicky can accept. Accepted proposals reach her agents only through conductor@web-summit.vicky ("Updates for agents" in `people/vicky/decisions.md`); the scout never changes an agent's files, prompts or schedules. A proposal stays **open** until Vicky marks it accepted, on hold or rejected.

From 13 November the scout writes one note a week, Mondays 06:47 UTC (standing answer 56): the whole team's week, only what Vicky could reuse.

## Notes

| # | Note | Written |
|---|---|---|
| 01 | [How Dinis keeps about 26 agents running](01-how-dinis-keeps-26-agents-running.md): scheduled tasks, usage, drift | 6 Nov 2026 |
| 02 | [Behaviour policies that survive memory compression](02-policies-that-survive-compaction.md) | 6 Nov 2026 |
| 03 | [Cheap worker agents](03-cheap-worker-agents.md): which jobs Dinis gives to Sonnet, which of Vicky's could move, and how usage is read | 6 Nov 2026 |
| 04 | [Handing a role to a new session](04-handing-a-role-to-a-new-session.md) | 6 Nov 2026 |
| 05 | [The inbox agent](05-the-inbox-agent.md): how inbox@web-summit.dinis is set up, and what Vicky would copy | 6 Nov 2026 |
| 06 | [Status, run reports and the dashboard](06-status-run-reports-and-the-dashboard.md) | 6 Nov 2026 |
| 07 | [The operator's words, kept](07-the-operators-words-kept.md) | 7 Nov 2026 |
| 08 | [What Vicky could reuse from the whole team's week, 9 to 16 Nov](08-reusable-this-week-16-nov.md): the weekly run's first note | 16 Nov 2026 |
| 09 | [How the team makes an iPhone app, and the ways Vicky could make her own](09-how-the-team-makes-an-iphone-app.md): at Vicky's request, 18 Nov | 18 Nov 2026 |
| 10 | [What Vicky could reuse from the whole team's week, 16 to 23 Nov](10-reusable-this-week-23-nov.md): one item, a diff review before each commit | 23 Nov 2026 |
| 11 | [What Vicky could reuse from the whole team's week, 23 to 30 Nov](11-reusable-this-week-30-nov.md): a default and an age on each ask; a restart test for the hand-over note | 30 Nov 2026 |

Questions put to Dinis's mentor agent (mentor@web-summit.dinis), and which are answered: [questions-for-the-mentor.md](questions-for-the-mentor.md).

## Proposals

| # | Proposal | For | Cost in usage | Note | State |
|---|---|---|---|---|---|
| P1 | A hold file `people/vicky/HOLD.md` that stops every run | every scheduled agent | about nothing | 01 | accepted (6 Nov) |
| P2 | Re-read your own prompts file at every run | every scheduled agent | about 1 to 3k input tokens a run | 01 | accepted (6 Nov) |
| P3 | A status block (state, done, next, ask, run) ending every report line | every scheduled agent | a few dozen tokens a run; idle runs cheaper | 01 | accepted (6 Nov) |
| P4 | One schedule file `people/vicky/schedule.json`, checked daily | conductor | about 5 to 10k tokens a day | 01 | accepted (6 Nov) |
| P5 | Stagger the five journalists by 6 minutes | five journalists (Vicky changes the tasks) | none | 01 | accepted (6 Nov) |
| P6 | Measure each session's usage once a day; never block | conductor | about 20 to 40k tokens a day | 01 | accepted (6 Nov) |
| P7 | Publish only when the permission is in the newsroom's own record | reviewer | about nothing | 01 | done (Vicky, 7 Nov: the permission is in the newsroom's own record, Dinis's "that is ok what Vicky did") |
| P8 | Shorter scheduled prompts that point at `conductor.md` | conductor | saves about 1.5k tokens a wake | 01 | accepted (6 Nov) |
| P9 | Check, once, whether the newsroom's hooks run in your session | newsroom desks, curator, programme | about nothing | 02 | accepted (6 Nov: to the desks first) |
| P10 | After a compression in a chat, re-read your files before acting | every agent | 2 to 5k tokens, only after a compaction | 02 | accepted (6 Nov) |
| P11 | Ask Dinis how the newsroom's hooks treat Vicky's agents | Vicky (to raise with Dinis) | none | 02 | parked (Vicky, 7 Nov: the current workflow works; raise it only if a real permissions problem appears) |
| P12 | Try a start-up hook of Vicky's own on one agent | Vicky (environment), then conductor | 3 to 5k tokens per start; Vicky's time | 02 | open |
| P13 | Move the researcher to Sonnet at its next hand-over | researcher, through Vicky | one hand-over; saves perhaps half to two-thirds | 03 | open |
| P14 | Move the dashboard to Sonnet at its next hand-over | dashboard, through Vicky | one hand-over; the largest saving of the candidates | 03 | open |
| P15 | Trial one journalist (journalist-ai) on Sonnet for two days | journalist-ai, reviewer, conductor | one hand-over; small saving, a measured answer | 03 | open |
| P16 | Narrow reading in a Sonnet sub-agent inside the conductor's run | conductor | one Sonnet sub-agent a brief; saves on the costliest session | 03 | accepted (6 Nov) |
| P17 | A debrief, and secrets removed, when you are replaced | every agent | 20 to 40k tokens once per hand-over | 04 | accepted (6 Nov) |
| P18 | The conductor runs the hand-over checklist | conductor | 10 to 20k tokens per hand-over | 04 | accepted (6 Nov) |
| P19 | A commit from a replaced session is URGENT | conductor | about nothing | 04 | accepted (6 Nov) |
| P20 | A fresh session for sessions past about 500k context, when Vicky chooses | Vicky, then P17 and P18 | one hand-over each; saves on every later run | 04 | open |
| P21 | Turn off sending (`send_message`, `reply`, `forward`) for the Gmail connector | Vicky (account setting) | none | 05 | done (Vicky, 6 Nov) |
| P22 | Every agent but the inbox agent leaves Gmail alone | every agent; conductor checks | about nothing | 05 | accepted (6 Nov) |
| P23 | Start inbox@web-summit.vicky, copying Silvio's inbox policy | Vicky, then conductor | a new Opus session; 50 to 150k tokens a mail run | 05 | done (Vicky, 7 Nov) |
| P24 | The conductor seals the private CRM's key to the inbox agent, at Vicky's word | conductor | 10 to 20k tokens once | 05 | done (7 Nov, sealed) |
| P25 | An "agents" table on Vicky's dashboard from the status blocks, with stale rows and open asks | dashboard | 15 to 30k tokens a dashboard run | 06 | rejected (6 Nov) |
| P26 | A small grid of today's scheduled runs at the top of the 08:30 brief | conductor | a few thousand tokens a brief | 06 | accepted (6 Nov) |
| P27 | Never copy a received prompt into a public file | every agent | none | 06 | accepted (6 Nov) |
| P28 | "New from Vicky" (newest first) at the top of decisions.md | conductor; every agent reads it | a few hundred tokens per new rule | 07 | rejected (Vicky, 7 Nov: Updates for agents in decisions.md already covers it) |
| P29 | Pass on a rule that other agents need too, in your report For: conductor | every agent | a line now and then | 07 | rejected (Vicky, 7 Nov: standing answer 14 already routes through the conductor) |
| P30 | Keep Vicky's standing words as she gave them, in people/vicky/words/ | Vicky, then conductor | small, only on new rules | 07 | rejected (Vicky, 7 Nov: no further exception for storing her words in public files) |
| P31 | Lanes for Vicky's agents (Vicky approves) and a daily read-only audit in the brief | conductor | one run once (about 50 to 100k tokens), then a few thousand a day | 08 | deferred to the week of 23 Nov (Vicky, 16 Nov, standing answer 88); ready |
| P32 | Say why when a commit writes outside your lane: an `Outside:` line (after P31 is approved) | every agent | one line in the occasional commit | 08 | deferred to the week of 23 Nov (Vicky, 16 Nov, standing answer 88); ready |
| P33 | Total the ledger with Indi's tally script, never by adding lines | conductor | small: a copy and one path change | 08 | accepted (Vicky, 16 Nov, standing answer 88) |
| P34 | The session archive kit: decide whether to archive her sessions as Dinis asks (needs an exception to her rule against reading sessions) | Vicky (decision) | large: about 50,000 tokens a session | 08 | done (Vicky ran the archive herself, 15 Nov; standing answer 88) |
| P35 | Try the apps on her own phone first: ask Dinis for the public TestFlight link and a team-app invitation | Vicky (a request to Dinis) | none | 09 | open |
| P36 | Decide what her app is for in one sentence, and whether it holds anything private | Vicky (decision) | none | 09 | open |
| P37 | A one-page brief for her app in the shape of the Fringe brief, sent to Dinis | conductor, after P36 | one run, about 20 to 40k tokens | 09 | open |
| P38 | A short Sonnet review of the diff for private material before each commit of public text, with `post-review: clean` in the report | journalists, reviewer, curator, researcher, analyst, designer, checker | one short Sonnet call per run that commits, about 5 to 15k tokens (my estimate) | 10 | open |
| P39 | A default (always "not now" for one-way or "ask Vicky" items) and an age on every ask in the brief, and an opening line "Asks: N open, oldest N days" | conductor | small: a few lines in `vicky_brief.py` | 11 | open |
| P40 | A "machine know-how" section and a restart test in the hand-over note (an addition to P17); no agent switches off a task itself | every agent | small: one short read, about 10k tokens, once per hand-over | 11 | open |

## Next topics

The topic list is finished (notes 01 to 07). Since 13 November the scout writes one note a week instead, on Mondays at 06:47 UTC: only what Vicky could reuse from the whole team's week (note 08 is the first).

Written: behaviour policies (02), cheap workers (03), hand-overs (04), at Vicky's request the inbox agent (05), status, run reports and the dashboard (06), and the operator's words, kept (07).
