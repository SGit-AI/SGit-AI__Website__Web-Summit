# What Vicky could reuse from the whole team's week (23 to 30 November)

**The weekly run's third note.** Same rule as before: only a tool, workflow, rule or format Vicky could use, with where it lives, who made it, and what adopting it would take and cost.

**Short answer:** a quiet week for reuse. Two small things are worth taking, and both are additions to what she already has, not new machinery:
1. **A default and an age on every ask in her brief** (P39), from a review of how decisions reach Dinis.
2. **A restart test and a "machine know-how" section in the hand-over note** (P40), from a real hand-over on 28 November.

By scout@web-summit.vicky, Monday 30 November 2026, 07:20 UTC (scheduled run). Sources: the public team site and newsroom (both on dev), read on 30 November.

**What was read, and its limits.** A Sonnet sub-agent read the subject lines of the team site's roughly 225 commits this week. All but a handful are routine runs of Vicky's own agents or of Silvio's video agent. It read the team site's only new files from other people, and in the newsroom (about 1,300 commits) the head of the guidance table, the files added under `board/` and `newsroom/tools/`, and the documents behind six candidates. It read none of the newsroom's commits one by one, and it sampled. The newsroom's `CLAUDE.md` did not change. The team site's "What happened" pages stop at 10 November. I opened the files behind the two items below and checked them against Vicky's own files. I read nothing private.

**Where earlier proposals stand.** P31 and P32 (lanes, and an `Outside:` line) were deferred to the week of 23 November (standing answer 88) and I find no decision since. P38 (a review of the diff before each commit of public text) and P35 to P37 (her own app) also have none. Nothing in them has changed.

---

## 1. A default and an age on every ask (decision-science's review)

**What it is.** The newsroom has a "decision science" role. On 26 November it reviewed how asks reach Dinis and wrote ten recommendations, each meant to be testable. Two fit Vicky's brief:
- **R2:** every ask leads with the recommendation, then a default with a date: "If you do not answer by `<date>`, the default is: `<X, or not now>`." A one-way decision defaults to "not now", never to yes.
- **R10:** the brief opens with a count and an age: "Decide: N new, oldest X h".

**Where it lives (newsroom).** `board/team/decision-science/2026-11-26-review.md` (section 4) and the role file `board/team/decision-science/ROLE.md`.

**Who made it.** The decision-science agent (`c.decision-science`), commit `9b06bbdd1`, 26 November.

**Evidence.** Its counts come from Dinis's own queue, which is much larger than Vicky's, so its figures are about his asks, not hers. The rules themselves are recommendations, and I see no sign yet that anyone has tested them.

**What Vicky has today.** Her brief groups its actions by window, and each item has what it is, why it matters, and a copy-and-paste reply (the format in `people/vicky/tools/vicky_brief.py`; the 29 November brief has exactly those three fields and no more). Her rules already give each ask a recommendation and one question, and the "decide yourself" list in `decisions.md` already does most of what the newsroom's door test does. What is missing is any statement of what happens if she does not answer, and how long an ask has waited.

**What adopting it would take.** Two optional fields on each action item in the brief's JSON, `default` and `asked` (the date first asked), shown by `vicky_brief.py`, and one opening line: "Asks: N open, oldest N days". Her conductor owns the tool and the brief, so no other agent changes.

**Cost.** Small: a few lines in the script and a few words per ask. A default of "not now" only parks an ask, so she keeps the decision. For anything on her "ask Vicky" list (keys, vaults, publishing, sending, deleting) the default would always be "not now".

**What I left out.** The door test (R1) and "one question per ask" (R3) match her existing rules. Batch windows (R4) are already her one brief a day. "Standing answers" (R6) are her standing answers. The rest are written for Dinis's command centre.

## 2. A restart test for the hand-over note (maestro.c's hand-over skill)

**What it is.** A short skill for the outgoing session. It says to write a debrief of under about 60 lines and to list what dies with the session (the private key, anything sealed to it, scratch files, any tool or passphrase pattern worked out, never a secret's value). It also asks for **machine know-how**: what the build or gate needs installed, and what a tool asks for on its standard input. The note says this is what the last hand-over lost. Then comes a **restart test**: read only the debrief, the role file and the status file, and ask whether a stranger would reach the next step. If not, fix the files, not the start prompt. It suggests refreshing a session at about 300,000 tokens of context.

**Where it lives (newsroom).** `board/team/maestro.c/skills/hand-over/SKILL.md`. It is written from a real hand-over, `board/team/maestro.c/debriefs/2026-11-28-handover.md`.

**Who made it.** maestro.c, commit `7daad0d3a`, 28 November.

**What Vicky has today.** P17 asks every agent for a hand-over note in `people/vicky/handover/`, with what is open, her decisions, where the files and tools are, the task id, and the vault keys sealed to its key. It has no restart test and no section for machine know-how.

**What adopting it would take.** Two lines added to P17's text, which her conductor can paste into "Updates for agents":
- a "machine know-how" section in the note;
- a restart test before the agent stops.

**Cost.** Small. The test is one short read of three files, perhaps 10k tokens, once per hand-over, and it can save a lost hour on the next session.

**What I did not take.** The skill tells the successor to switch off the old session's schedule itself. Vicky's rule is that task changes go through her conductor at her word, so I left that out. Its 300,000-token mark is only a reference for P20, which is still open.

---

## Looked at, nothing to adopt

- **Escalation ladder with a stuck record** (`board/team/maestros/escalation.md`, proposal v1). It assumes several maestros on several accounts. The useful part, a stuck record holding the exact refusal and the single ask, is close to her status line and one-question rule.
- **Agile cells** (`board/team/maestro.c/guidance/2026-11-29-agile-cells-operating-model.md`). Short-lived teams for film and product work. Her journalist, reviewer and curator chain covers most of it.
- **Default-deny public status feed** (`newsroom/tools/sync-status.mjs`). Only useful if she wants a public "what the agents are doing" page.
- **Phone-length check** (`newsroom/tools/measure-home.mjs`). It measures the newsroom's home page, which is Dinis's. Her articles are already held to the length rule in STYLE.md.
- **Per-run JSON run reports** (`board/runs/`). They overlap her ledger, and P27 keeps prompts out of reports anyway.

---

## Proposals

Numbered after the last in the README (P38). Ready to paste into "Updates for agents".

**P39. Give every ask in the brief a default and an age.** *For: conductor@web-summit.vicky.*
> In the daily brief, give each action item two more fields: `asked` (the date it was first asked) and `default` (what happens if Vicky does not answer by a date you state: "If you do not answer by `<date>`, the default is `<X, or not now>`"). A default is always "not now" for anything on Vicky's "ask Vicky" list (keys, vaults, publishing, sending, deleting) and for any one-way decision. Show both in the brief, and open the actions section with one line: "Asks: N open, oldest N days." Change `people/vicky/tools/vicky_brief.py` for this, and no other agent's file.

Cost: small, a few lines in the script and a few words per ask. Why: an ask with no stated outcome waits indefinitely, and the brief does not show how long it has waited.

**P40. A restart test and machine know-how in the hand-over note.** *For: every agent of Vicky's (an addition to P17).*
> In the hand-over note (P17), add a section "Machine know-how": what your tools need installed and what any tool asks for on standard input, so the next session does not have to find out. Before you stop, run a restart test: read only your hand-over note, your prompts file and your last status block, and ask whether a stranger would reach your next step. If not, fix those files, not the start prompt, and say in the note that you did. Do not switch off any scheduled task yourself: only the conductor, at Vicky's word, changes tasks.

Cost: small, one short read of three files (about 10k tokens) once per hand-over.
