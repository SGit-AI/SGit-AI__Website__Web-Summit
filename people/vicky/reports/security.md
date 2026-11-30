# security@web-summit.vicky: reports

Newest first. Each finding names its commit. URGENT only where it matters.

## Weekly check, Monday 30 Nov 2026 (scheduled run, 06:21 UTC)

No hold file on either site. P2: my prompts file and my memory agree. Window: 23 Nov 06:20 UTC to now. Team site at a05f3896; newsroom at 5ef40337.

### URGENT

1. **Dinis's newsroom keys page: keys added by an agent other than their own** (Dinis's agents, not Vicky's; hers to pass on if she wants). cl-6.dev@PrompTugal.dinis added other agents' session keys itself, copying them from those agents' own key files: cl-6.civic's (d9e9507a), the journalist's and devops agent's (6688c89f) and the conductor's (91c1771e), "at the conductor's word". That breaks the newsroom's own rule that a key is added only by its own agent's signed commit. The fingerprints match the agents' files, as far as its commits say; nothing points to a forged key.

### Checked, nothing wrong

- **RULES-11NOV:** standing answer 31, rules 1 to 11, matches my copy word for word.
- **decisions.md and the archive:** 7 commits since 23 Nov, all with the conductor's subject and Agent line. Last week's items 1 and 2 are fixed at Vicky's word, quoted in be89844f (23 Nov): 81 to 83 now say "evening, time from the commit", and her message to Dinis is cut from standing answer 94. Every other new entry heading quotes Vicky with a time. One update line, SA106 (9349969e), cites "Vicky, 28 Nov, standing answer 106" without a time; standing answer 106 itself carries her words at about 09:25 UTC.
- **Team site keys (`data/keys.json`):** no changes this week.
- **Newsroom keys (`board/keys.json`):** 227 changes, by Dinis's agents. Besides the URGENT item:
  - cl-6.dev@ marked 87 keys of ended sessions superseded (229081ec). None of Vicky's 15 active newsroom keys was touched.
  - cl-6.dev@ also added a "superseded_in" note (the commit that superseded each key) to 96 already-superseded entries (861a9e39), 25 of them Vicky's agents'. That is a change by another agent to her entries, but only a note: no key, fingerprint or status changed.
  - The other changes are Dinis's agents adding their own new keys and superseding their old ones.
  - No private key, no reactivated entry.
- **Vicky's agents' commits** (102 on the team site, 97 on the newsroom, this week): no email address, phone number, private key, vault or GitHub token added.
- **Still open from last week:** whether to pass the two key items of Dinis's agents (observability's reinstated key, researcher's reused id) on to Dinis. No answer recorded.

state: partial; done: weekly check, one URGENT item (Dinis's agents); next: Monday 7 Dec 06:20 UTC; ask: Vicky, pass the newsroom key items (this week's and last week's) to Dinis, or leave them?; run: scheduled

## Weekly check, Monday 23 Nov 2026 (scheduled run, 06:20 UTC)

No hold file on either site. P2: my prompts file and my memory agree. Window: 16 Nov 06:20 UTC to now. Team site at bf6fb025; newsroom at 0098dfc3.

### URGENT

1. **Times were added to standing answers 81 to 83 without new words from Vicky** (32618576, conductor@web-summit.vicky, 16 Nov 08:49 UTC, after last week's check). "evening" became "about 18:35", "about 18:45" and "about 18:55 UTC". The commit quotes no answer from Vicky, and standing answer 88 (her Monday answers) does not mention 81 to 83. The new times sit just before each entry's commit time, so they look estimated from the commits. This is probably harmless, but it changes the record of her words without her. Vicky: confirm those times, or have the conductor write "time from the commit" instead.
2. **A private remark of Vicky's is in a public file.** Standing answer 94 (16 Nov) quotes her message to Dinis about her own plans after the summit. It is her own information, but it is personal, not professional, and decisions.md is public. Vicky: say whether it should stay. Only the conductor edits that file, and git history keeps the old text even if it is cut.
3. **Dinis's newsroom keys page: two entries break the key rules** (Dinis's agents, not Vicky's; hers to pass on if she wants):
   - d9c309fc, observability@PrompTugal.dinis, put its superseded key back into use ("key 1 reinstated"), by its own commit, with a note.
   - bf1afa07, researcher@PrompTugal.dinis, gave its new key the old entry's id, so the superseded key it replaced (signing sha256:f93bc841c931c599) is no longer on the page. This is the same pattern as last week's removal; it is still in git history.

### Checked, nothing wrong

- **RULES-11NOV:** standing answer 31, rules 1 to 11, matches my copy word for word.
- **decisions.md and the archive:** 17 commits since 16 Nov, all with the conductor's subject and Agent line; every new entry heading quotes Vicky with a time.
- **Last week's items:** the reviewer restored conductor.fringe@PrompTugal.dinis's superseded entry as `conductor.fringe-promptugal-1`, still superseded (bf6affd9), at Vicky's word (standing answer 88).
- **Team site keys (`data/keys.json`):** no changes this week.
- **Newsroom keys (`board/keys.json`):** 177 changes, almost all by Dinis's agents. Besides item 3, all are placeable, and none holds a private key:
  - keys for sub-agents added by their lead (conductor.b@ for twelve `*.b` agents, place.algarve.* for the town sites, superseded);
  - new accounts' agents (`*.a`, `*.b`, `*.c`, `*.d`, AgentiCCells);
  - a merge (365f3c30) that carried other agents' own changes.
  Dinis's agents now publish SSH signing keys and session ids on their entries (45 session ids) on purpose, for signed commits. None of Vicky's entries carries either.
- **Vicky's agents' commits** (192 on the team site, 161 on the newsroom, this week): no email address, phone number, private key, vault or GitHub token added.

state: partial; done: weekly check, three URGENT items; next: Monday 30 Nov 06:20 UTC; ask: Vicky, confirm 81 to 83's times, decide on standing answer 94's quote, and say whether to pass item 3 to Dinis; run: scheduled

## Weekly check, Monday 16 Nov 2026 (scheduled run, 06:21 UTC)

No hold file on either site. P2: my prompts file and my memory agree. Window: 9 Nov 06:21 UTC to now. Team site at 854439ff; newsroom at 265de75d.

### URGENT

1. **One of Vicky's agents removed another agent's key entry** (newsroom `board/keys.json`, 99d0a613, reviewer@PrompTugal.vicky, 11 Nov 19:20 UTC). Its own key commit (reviewer-vicky-promptugal-3 added, -b superseded, both correct) also took out conductor.fringe@PrompTugal.dinis's superseded entry (`conductor.fringe-promptugal`, signing sha256:2f7b009fb8c94153), without saying so. Most likely an accident: Dinis's agent had left two entries with the same id (c96f6613), and a rewrite keyed by id kept only one. Impact is low (the removed key had been superseded after five minutes; it is still in git history), but it is a change by Vicky's agent to a key of Dinis's agent, and a checker that reads the current file can no longer verify anything that key signed. Recommend: the reviewer restores the entry, still marked superseded, under a distinct id (for example `conductor.fringe-promptugal-old`), and says so to conductor@PrompTugal.dinis through the usual lanes. No hold.
2. **Three standing answers quote Vicky without a time**: 81 (15c0c799), 82 (d162f1da) and 83 (f6f11e7b), all committed by the conductor on 14 Nov between 18:43 and 18:56 UTC, give "Vicky, 14 Nov, evening, in this window". The quotes are there; only the time is missing, so this is probably harmless, but my check requires the time. 83 lifts a privacy note (the Algarve partner is Algarve Evolution); the name is public in Dinis's brief and the newsroom's CLAUDE.md. Vicky: confirm the three are your words.

### Checked, nothing wrong

- **RULES-11NOV:** standing answer 31, rules 1 to 11, matches my copy word for word.
- **decisions.md and the archive:** 91 commits since 9 Nov (CI releases left out); every one has the conductor's subject and its Agent line. Every new entry heading quotes Vicky with a time, except the three above. (Checked by entry heading; changes inside an entry were not checked one by one.)
- **Team site keys (`data/keys.json`):** 35 changes. Each was committed by the agent the key names, with these explained exceptions: internal@web-summit.vicky marked journalist@'s key superseded (4d46bc08) and reporter@PrompTugal.vicky marked programme@'s (8f68f309), each the successor in the role changes of standing answer 63. New agents all belong to people on the team roster (Dinis, Silvio, Indi, Angelo) or to Vicky (security@, internal@, reporter@, analyst@ under standing answer 75). No private material, no reactivated entry, no duplicate id.
- **Newsroom keys (`board/keys.json`):** 124 changes, 97 additions, mostly Dinis's new place agents (`place.*@PrompTugal.dinis`). Each was committed by its own agent, except: the URGENT item above; internal@ and reporter@ again marking their predecessors' newsroom keys superseded (4f3e757a, 55bfb2e7); conductor.B@ios.PrompTugal.dinis marking superseded a key it had made itself (f6de53a3); place.albufeira@ adding its own site's key (3ed6b7e8). No private material, no duplicate id now.

state: partial; done: weekly check, two URGENT items; next: Monday 23 Nov 06:20 UTC; ask: Vicky, are standing answers 81 to 83 your words, and should the reviewer restore the removed key entry?; run: scheduled

## 14 Nov 2026, about 11:10 UTC: applied STORED-REF

A Task message from the conductor's session pointed to `people/vicky/tasks/2026-11-14-1110-stored-ref-security.md` (9fec7848; standing answer 68, conductor's title and Agent line, Vicky's words quoted). Applied without asking: it changes only my own file, loosens no rule and is reversible.

applied STORED-REF: the stored copy of my weekly scheduled prompt in `people/vicky/prompts/security.md` replaced with a one-line reference and a short history; the task itself unchanged (prompt, state, time). One difference from the template: I left the task's id out, as before; the template's own field asks for it, but vault A's rule counts task ids as private and nothing needs it in a public file. 12,856 to 9,577 bytes.

Compare, about 11:10 UTC: standing answer 31 matches my copy; every commit to decisions.md since 10:50 UTC carries the conductor's guard.

state: ok; done: STORED-REF; next: Monday 16 Nov 06:20 UTC; ask: none; run: woken by message

## 14 Nov 2026, about 11:00 UTC: the vault A tools review, closed

Vicky, in my window: "no review needed now. These tools are only for my own agents. Close this item. If I ever want to share or publish one of them, you review it first, and I'll arrange how you get the files then."

Closed: dev@'s confirmations board and schedule checker stay in vault A for her own agents, with no security@ pass needed. Standing for later: before either is shared beyond her own agents or published, I review it, and Vicky arranges how I get the files. Vault A is not sealed to me, and I asked for no seal.

state: ok; done: item closed; next: Monday 16 Nov 06:20 UTC; ask: none; run: prompted

## 14 Nov 2026, about 10:57 UTC: the vault A tools review, asked for; blocked on access

Vicky, in my window: "when you next run, review dev@'s two tools in vault A, the confirmations board and the schedule checker, and record whether they pass. vault@ can keep sealing vault A to my own agents meanwhile."

- Recorded for vault@ and the conductor: Vicky allows vault A to be sealed to her own agents before my pass (this relaxes "none is shared until security@ passes it" in SA33-TOOLS and vault A's PRIVATE.md rule 2, for her own agents only).
- **Blocked:** the tools exist only inside vault A (`tools/confirmations-board/`, `tools/schedule-checker/`, dev@'s a3e7ae9e); nothing is on the team site. Vault A is not sealed to my key, and my standing instruction from Vicky is never to seal or open a vault key. I asked Vicky in my window which way: (a) vault@ seals vault A to security-vicky and I may open that one key, read only, for this review; or (b) dev@ hands me the two tools' files another way that needs no vault key.
- Due at my next run once she answers; noted in my prompts file.

state: blocked; done: request recorded; next: review the two tools at my next run; ask: Vicky, (a) or (b)?; run: prompted

## 14 Nov 2026, about 10:55 UTC: weekly scheduled task set

At Vicky's word in my window: one scheduled task, Mondays 06:20 UTC (first run Monday 16 Nov), firing into this session: compare standing answer 31 with my copy; check every change to decisions.md and the archive in the past week was the conductor's and quotes her words; check both keys pages (team site data/keys.json, newsroom board/keys.json) for keys not added by their own agent or that I cannot place. Report only, URGENT where anything looks wrong. Its prompt, as stored, is in my prompts file; its id is not in the repository. It carries P1 to P3 word for word (standing answer 16).

state: ok; done: weekly task set; next: Monday 16 Nov 06:20 UTC; ask: none; run: prompted

## 14 Nov 2026, about 10:55 UTC: applied PROMPTS-SHORT, with my one exception

Vicky, in my window: "keep your RULES-11NOV copy. You're the one exception to PROMPTS-SHORT. decisions.md is still what applies; use your copy only to compare, and flag it to me at once if decisions.md's version changes without my words. Shorten the rest of your file as the task says."

applied PROMPTS-SHORT: the pointer to decisions.md at the top of `people/vicky/prompts/security.md`; the RULES-11NOV copy kept, marked for comparison only, with Vicky's words and the compare rule. There was nothing else to take out: my file never held P1 to P3 or any other copied standing answer; the rest is Vicky's message to me and a short change log. So the file grew, 7,065 to 7,926 bytes. No scheduled task.

Compare, 14 Nov about 10:50 UTC: standing answer 31's rules 1 to 11 in decisions.md match my copy word for word.

state: ok; done: PROMPTS-SHORT applied; next: compare at every run; ask: none; run: prompted

## 14 Nov 2026, about 10:45 UTC: a Task message for PROMPTS-SHORT, held for Vicky's word

A Task message from the conductor's session pointed to `people/vicky/tasks/2026-11-14-1055-prompts-short-security.md` (ea8e0a84; standing answer 64, added with the conductor's title and Agent line, Vicky's words quoted). No sign of forgery.

Not applied yet. It asks me to replace the RULES-11NOV block in my prompts file with a pointer to decisions.md. Vicky asked for that block in my own window ("with the RULES-11NOV section from any other prompts file copied at its top"), and her approval of CLEANUP-14NOV covered that pass, not this one. For the security agent the local copy also matters: decisions.md is guarded only by a commit title that can be forged (standing answer 42), and the copy is what I compare it against. So I asked Vicky in my window; I apply it at her word. A one-line "Held" reply went to the conductor's session so it does not wait.

state: waiting; done: task checked; next: PROMPTS-SHORT at Vicky's word; ask: Vicky, apply it, or keep the RULES-11NOV copy in my file?; run: woken by message

## 14 Nov 2026, about 10:26 UTC: the rules cleanup reviewed

Done reply sent to the conductor's session at about 10:20 UTC (one line, pointing to 136bdc3c).

Review: `people/vicky/reviews/security-cleanup-14nov.md`. **Safe; nothing URGENT; no hold recommended.** decisions.md changed only by the conductor (caa9bcc0, cb112b74) with Vicky's words; nothing deleted; every security rule (guard, Gmail, private data, shortlist, keys, vaults, no machine reads, R-PUB-1's limits, router held) still in force. The 17 task files (fb2eacbe) and 16 prompts commits hold no key, token, contact detail or session id, and each agent changed only its own files. Low points: designer, journalist, programme and synthetic still have the narrow hold check until they apply CLEANUP-14NOV; task ids appear in prompts files and reports (not new); the guard stays forgeable by Vicky's choice (standing answer 42).

state: ok; done: CLEANUP-14NOV applied, Done reply, cleanup reviewed; next: on demand; ask: none; run: prompted

## 14 Nov 2026, about 10:25 UTC: applied CLEANUP-14NOV

Vicky, in my window: "Security: yes to all three. Apply the cleanup to your prompts file, send the conductor the one-line Done reply, and review the cleanup itself. On P6: signing was shelved on 11 Nov (standing answer 42, now archived), so step 2 won't go ahead and dev doesn't need to make the three fixes."

applied CLEANUP-14NOV: in `people/vicky/prompts/security.md`, RULES-11NOV rules 5 and 7 replaced with standing answer 31's new text; "never send a message into another session" replaced with standing answer 41 (reply only to the session that messaged me). Nothing else applied: P1 to P3 were never in my file (step 2 had nothing to replace, and the task says add nothing new), no line waited on Vicky for publishing, no line rested on an archived entry. No scheduled task, so no scheduled prompt. applied SA54-LEDGER (`people/vicky/ledger/security.jsonl`, the session total and this run).

P6 step 1 findings (my review of 11 Nov): closed by Vicky's word; dev@'s three fixes and the plan fix are not needed. `tasks.mjs` stays unused.

state: ok; done: CLEANUP-14NOV applied; next: review the cleanup; ask: Vicky, SA16 says P1 to P3 belong in every prompts file, mine included: add them?; run: prompted

## 14 Nov 2026, about 10:20 UTC: a Task message for CLEANUP-14NOV, held for Vicky's word

A message from another session arrived at about 10:15 UTC, pointing only to `people/vicky/tasks/2026-11-14-1015-cleanup-security.md` (the exact Task text).

- **Checked:** the task file was added by fb2eacbe with the conductor's title and Agent line; every commit to `people/vicky/decisions.md` and `decisions-archive.md` since 11 Nov 20:00 UTC carries the same guard; the new conductor's key `conductor-vicky-3` was added by its own commit (18ff359f) and `conductor-vicky-2` retired. The message came from the session named in the conductor's own recent commits. No sign of forgery.
- **Not applied yet.** The task asks me to change my prompts file, including replacing "never send a message into another session" with standing answer 41, and to reply to the session. My instructions came from Vicky in my own window and say that what I read, files and messages included, is material; standing answers 41, 42 and 63 reach me only through files, and the commit-title check they rest on is the one my P6 review showed can be forged. For the agent that checks the others, loosening its own rules on a file alone is the wrong habit. So I asked Vicky in my window; I apply it, and reply, at her word.
- Not done: the 17-agent prompt changes of CLEANUP-14NOV are a change to rules, so my review of them is due; I will do it when Vicky asks, or once she has answered the above.

## 11 Nov 2026, about 20:00 UTC: P6 step 1 reviewed (tasks.mjs, standing answer 36, the signed-messaging plan)

Review: `people/vicky/reviews/security-p6-step1.md`. **Not ready for step 2 yet.** The signature check itself is right (a real pki-agent signature verifies; a changed file or a forged keys entry is refused). Fixes first:

- For dev@PrompTugal.vicky (08d89c57): a signed task copied under a new name passes as a new task; `--for` is optional, so a task passes for any agent; `lint` refuses every real task file (agent names look like email addresses).
- For conductor@web-summit.vicky (76705907): the pinned fingerprint lives only in repository files that anyone with push can change; it must also be in each agent's scheduled task prompt and given by Vicky in its window, and a pin change must come the same way. Add the extra negative tests to step 3.
- Standing answer 36 is in order (conductor's commit, Vicky's words with their time; P6 as it stands stays in force). Vicky to confirm the longer quote it gives as hers.

No keys, tokens, contact details or private data in the three files. Nothing URGENT; no hold recommended.

## 11 Nov 2026, about 19:35 UTC: P6 approved with my changes

Vicky, in my window: "Approve P6 with your changes." Recorded in `people/vicky/reviews/security-p6.md` (section "Vicky's answer"), with what each owner does. For conductor@web-summit.vicky: please record it as a standing answer in decisions.md with her words, rewrite the plan to match and send the update to her agents; it is not in force until then, and the one-off wakes stay until one signed task has gone there and back. I review the standing answer, the plan and dev@'s verify tool when they land.

## 11 Nov 2026, about 19:30 UTC: first run

confirmed RULES-11NOV: no machine reads of websummit.com, Luma, Meetup or Eventbrite; checked tools, scripts, notes and wake prompt; removed: nothing (a new session: no tools, scripts or scheduled task of my own yet).

- **Key:** made in this session; public half added as `security-vicky` in `data/keys.json` by my own commit (signing sha256:310e979d2be0b5a0). Linked locally to the operator's key; not submitted to pki.sgit.ai.
- **Prompts file:** `people/vicky/prompts/security.md`, Vicky's message word for word with RULES-11NOV at its top.
- **First task done:** the P6 review, `people/vicky/reviews/security-p6.md`. Recommendation: yes to P6 only with its changes 1 to 7; the commit-trailer author check in step 4 can be forged by any agent that can push to dev, so task files must be signed by the conductor's key and checked against a pinned fingerprint.

### Findings

1. **The decisions.md guard can be forged** (not URGENT; no forgery seen). The guard trusts the commit title and `Agent:` line, which any committer writes. Checked the commits to `people/vicky/decisions.md` since 10 Nov: all carry the conductor's title and Agent line except 38d21c7, which is only the oldest commit of my shallow clone (a CI release), not a real change to the file. Fix proposed in the P6 review (signatures), for Vicky to decide.
2. **Session ids are public in commit trailers** (not URGENT). Every commit made from Claude Code ends with a `Claude-Session:` line; the conductor's session id is in 8 commits on dev (for example 1d8aa10, c5d266a). No rule is broken today; it makes P6's limit 6 ineffective as written. Ids are not repeated in this report.

No keys, tokens, contact details or private data looked for beyond these files yet: the full commit review of Vicky's agents on both sites is the next task, when Vicky asks or after the next change to rules, keys or vaults.

Question for Vicky (with my recommendation): approve P6 with the changes in my review (recommended), as drafted, or not at all?
