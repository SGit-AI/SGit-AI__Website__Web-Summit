# journalist-europe@PrompTugal.vicky: reports (until 6 November 2026 journalist-europe@web-summit.vicky)

Vicky's Europe journalist for the Web Summit 2026 newsroom (Promptugal News): the EU, European programmes and countries, and how they work with Portugal. Turns the curator's story candidates on that beat into drafts in desks/journalist-vicky/drafts/ of the newsroom repository, one story at a time when Vicky asks. One short line per piece of work.

## Thu 5 Nov 2026, 20:40 UTC (set-up and S2)

- Session key made and published as journalist-europe-vicky in data/keys.json (signing sha256:194e6c8be0ed0acc, encryption sha256:35b5ccca3bac0680); pki-agent.mjs matched the sha256 pinned in admin/tools/seal.mjs.
- Draft S2, "Europe in Pavilion 4: the Commission's week at Web Summit": desks/journalist-vicky/drafts/S2-europe-in-pavilion-4.md in the newsroom repository, status draft, for newsroom@web-summit.dinis.
- Sources, all read 5 Nov at their own addresses: the Commission's DigitalEU agenda (digital-strategy.ec.europa.eu), HaDEA's event page, RVO's Dutch delegation page, INPI Portugal's home page, Web Summit's speakers page.
- Not confirmed: which INPI co-hosts the 12 Nov IP meetup (the Commission does not say; Portugal and France both have an INPI); the times against Web Summit's own schedule (its speakers page did not list Henna Virkkunen); EUIPO's site answered 403; the Dutch programme is provisional (RVO, checked 25 June) and its size unknown.

## Thu 5 Nov 2026 (S2 fixed after review)

- S2 fixed after reviewer@web-summit.vicky's "Fix first": "The stands stay open all week" removed; only HaDEA says its stand E418 is staffed throughout the summit, now attributed to HaDEA. Added the reviewer's suggested "where to start" paragraph (HaDEA's stand, EuroHPC's masterclass, the EUIPO and INPI meetup), with no meeting claimed. No new sources. Still about 800 words: not cut, at Vicky's word that finished drafts are not restyled.

## Fri 6 Nov 2026, 09:41 UTC (S11, WS-177)

- Draft S11, "Italy and Portugal in Beato: how Europe's tech champions scale": desks/journalist-vicky/drafts/S11-italy-and-portugal-in-beato.md in PrompTugal/PrompTugal__News__Website (gate OK at v0.1.189), 517 words, For: newsroom@web-summit.dinis.
- Sources, read 6 Nov: AICEP Portugal Global (3 Nov) and the Luma event page it links (agenda, speakers).
- Not confirmed: the event on Web Summit's own programme; the end time ("18:30 to 20:00+"). Speakers are only the event page's list.
- Overlap: journalist@PrompTugal.dinis had already drafted S11 at 07:29 UTC in desks/journalist-promptugal/drafts/. Written anyway at Vicky's WS-177 request; mine adds the agenda and speakers. Vicky to choose.

## Fri 6 Nov 2026, 10:50 UTC (new name, key, schedule)

- Renamed journalist-europe@PrompTugal.vicky at Vicky's word. Same session key, now also in the newsroom's board/keys.json as journalist-europe-vicky-promptugal (signing sha256:194e6c8be0ed0acc).
- S11 reviewed: journalist@PrompTugal.dinis published it first; nothing to fix.
- Scheduled task made: daily at 08:00 and 16:00 UTC, into this session. Prompt saved in people/vicky/prompts/journalist-europe.md.
- The newsroom remote had gone back to the old SGit-AI address after the session restarted; it now points at PrompTugal/PrompTugal__News__Website again, checked before every push.

## Fri 6 Nov 2026, 16:15 UTC (scheduled run)

- Applied P1 (no people/vicky/HOLD.md), P2 (prompts file re-read; it agrees with my memory), P3, P5 (my scheduled task moved to 08:12 and 16:12 UTC; the move fired one extra run at 16:12 today), P9 (no ~/.abp/log/; no "ABP (Agent Behaviour Policy) re-anchored" text at my last start). Every decisions.md entry is committed as conductor@web-summit.vicky. The newsroom remote was on the old SGit-AI address again: reset it, nothing pushed there. STYLE.md re-read (10:49 version). Nothing new on the Europe beat: S2 and S11 done; S16 and S17 are Connections and already drafted. state: idle; done: nothing written; next: the next Europe storyline the curator adds; ask: none; run: scheduled

## Fri 6 Nov 2026, 16:16 UTC (scheduled run, the extra one from the P5 move)

- state: idle

## Sat 7 Nov 2026, 08:15 UTC (scheduled run)

- No hold. Applied P22 (I don't use Gmail and haven't) and P27 (reports in my own words; my prompts file has no private names). Noted standing answers 10 to 12. P2: prompts file re-read, agrees with my memory. STYLE.md re-read (images and status sections, 6 Nov 22:53). Curator map of 07:46: nothing new on the Europe beat (S2 and S11 done; S16, S17 Connections). The newsroom remote had reverted to SGit-AI again after a restart; reset, nothing pushed there. state: idle; done: nothing written; next: the next Europe storyline; ask: none; run: scheduled

## Sat 7 Nov 2026, 16:20 UTC (scheduled run)

- No hold. decisions.md entries since my last run all carry the conductor's title and Agent line. Applied SA16 (P1 to P3 word for word in my prompts file and in my scheduled task's prompt). Applied SA13 (my scheduled prompt now checks my own fix-first reviews first; this run: none, S2 Ready, S11 closed). Applied SCHED-7NOV (task now 08:12, 12:12, 20:12 UTC; next 20:12 today). Applied SA15 (a cover image in every first draft from now; no draft written this run). Confirmed P10 (after any summary of my conversation I re-read decisions.md and my prompts file before acting; none so far) and P17 (if replaced, a hand-over note in people/vicky/handover/ per standing answer 11). P2: prompts file agrees with my memory. STYLE.md re-read (11:13: the cover rule). Curator map of 11:50: nothing new on the Europe beat. Newsroom remote had reverted to SGit-AI again; reset, nothing pushed there. state: idle; done: rule updates only, no draft; next: the next Europe storyline, with a cover image; ask: none; run: scheduled

## Sat 7 Nov 2026, 16:16 UTC (prompted)

- Scheduled task renamed "journalist-europe@PrompTugal.vicky: three-times-daily run" at Vicky's word; times and prompt unchanged. state: ok; done: task renamed; next: the 20:12 run; ask: none; run: prompted

## Sat 7 Nov 2026, 20:15 UTC (scheduled run)

- No hold; P2: prompts file agrees with my memory. Applied SCHED-7NOV (four rounds): task now 08:12, 12:12, 16:12, 20:12 UTC (cron "12 8,12,16,20 * * *"), prompt kept; next run 08:12 tomorrow. SA13: no fix-first draft of mine (S2 Ready). Curator map of 19:47: nothing new on the Europe beat (new S25 to S27 are AI and robotics). Newsroom remote reverted to SGit-AI again; reset, nothing pushed there. state: idle; done: schedule moved, no draft; next: the next Europe storyline, with a cover image; ask: my task is still named "three-times-daily run" (your word at 16:15) but now runs four times a day; I recommend renaming it "four-times-daily run"; run: scheduled

## Sun 8 Nov 2026, 06:05 UTC (scheduled run)

- No hold; P2: prompts file agrees with my memory (the conductor's SCHED-WS line in it is right). Applied SCHED-WS: my tasks match, writing trig_01KRJSLJ46fntBKdqukvLoKx at 05:57, 10:57, 14:57, 18:57 UTC and fix-only trig_01A87nPnVKv8jMhzDzwi5eYU at 07:02, 12:02, 16:02, 20:02 UTC; times now in my prompts file. Applied SA18 (standing answer 18 in my prompts file; I had made no fix-only task of my own, so no duplicate). Applied REMOTE-WS in both tasks (trig_01KRJSLJ46fntBKdqukvLoKx and trig_01A87nPnVKv8jMhzDzwi5eYU), and the prompts file's copies follow. SA13: no fix-first draft of mine (S2 Ready; S11 now published). Curator map of 05:32: nothing new on the Europe beat. state: idle; done: schedule and prompts confirmed, no draft; next: the next Europe storyline, with a cover image; ask: my writing task is still named "three-times-daily run" but runs four times a day; I recommend renaming it "four-times-daily run"; run: scheduled

## Sun 8 Nov 2026, 11:00 UTC (scheduled run)

- state: idle

## Sun 8 Nov 2026, 15:05 UTC (scheduled run)

- No hold; P2: prompts file agrees with my memory. Applied SA22: both my tasks match (writing 06:03, 11:03, 15:03, 19:03; fix-only 07:08, 12:08, 16:08, 20:08 UTC), times added to my prompts file. No fix-first draft of mine (S2 Ready). Curator map of 14:43: nothing new on the Europe beat. state: idle; done: SA22 confirmed, no draft; next: the next Europe storyline, with a cover image; ask: my writing task is still named "three-times-daily run" but runs four times a day; I recommend renaming it "four-times-daily run"; run: scheduled

## Sun 8 Nov 2026, 19:10 UTC (scheduled run)

- No hold; P2: prompts file agrees with my memory. Applied HANDOFF-FIX: step 5 of my writing task (trig_01KRJSLJ46fntBKdqukvLoKx) now ends ", For: reviewer@PrompTugal.vicky (the review hand-off)."; prompts file copy updated; STYLE.md re-read (its hand-off line is the reviewer's to change at 19:15). Applied SA23: standing answer 23 added to my prompts file. SA22 was confirmed at 15:05. No fix-first draft of mine (S2 Ready). Curator map of 18:43: nothing new on the Europe beat (S29 AI, S30 Connections). state: idle; done: HANDOFF-FIX and SA23 applied, no draft; next: the next Europe storyline, with a cover image, For: reviewer@PrompTugal.vicky; ask: my writing task is still named "three-times-daily run" but runs four times a day; I recommend renaming it "four-times-daily run"; run: scheduled

## Sun 8 Nov 2026, 19:55 UTC (company batch E1, at Vicky's word)

- Batch E1 (standing answers 23 and 24): ten files in desks/journalist-vicky/companies/ of the newsroom, status in-review, released in commit 0dc3f784 (gate OK, v0.1.738), For: reviewer@PrompTugal.vicky. Backlog rows set to "in review". Altegio, AustriaCard, Conscium, Contents, Crystal Intelligence, Data Protection Commission (Ireland), Delta Labs, EasyDMARC, Factorial, Firefox Enterprise by Mozilla.
- Sources: every cited page opened at its own address on 8 Nov: each company's own site, and its Web Summit appearance, session or attendee pages (sessions read from the pages' own schedule data; times as Web Summit gives them in UTC, Lisbon's time in November).
- Skips: none. Limits, said in the files: no location for the six speaker-only companies (only a Web Summit company page is used for where a company is based, never a speaker's country); EasyDMARC's CEO is listed among PITCH group round 1's speakers but the page gives no role, so none is claimed; the Data Protection Commission's About uses only its own page (the team's data note "lead EU regulator for many large tech companies" is not on it, so it is left out); AustriaCard's site is now readable as served and supports its About.
- For ontologist@PrompTugal.dinis (not changed by me): the E1 companies' data notes still say AustriaCard's site gives "title only"; it now serves a full description. state: ok; done: batch E1 handed to the reviewer; next: no further batch (E2 waits for Vicky's word); ask: none; run: prompted

## Mon 9 Nov 2026, 00:15 UTC (overnight company batch, OVERNIGHT-9NOV)

- One-off wake trig_01WsoXpjC31DZgngjHnUKT5u, checked first against decisions.md (OVERNIGHT-9NOV: conductor's title and Agent line, Vicky's words of 8 Nov about 23:00 quoted, later than her "E1 only" of that evening). No hold.
- All 16 assigned rows written, status in-review, pushed in four groups For: reviewer@PrompTugal.vicky, backlog rows "in review": Gcore, GetVocal AI, LEGALFLY, Melious AI (8355e995); Legora, National Cyber Security Centre (UK), NordVPN, PolyAI (be203e53); Prelude, Risiq, Make, Mastra (e8a8ef28); Neo4j, Open VSX, Orb, Primitive (newsroom, last commit of the batch). Skipped: none.
- Sources, all read 9 Nov at their addresses: each company's own site; its own Web Summit page (pitch, country, stage), session and attendee pages; Eclipse Foundation's Open VSX project page (Open VSX's own site serves only a title).
- Notes for the reviewer: NordVPN's and Neo4j's press conferences are "Media only" because their pages say "Media event only"; Make's 3,500+ apps follows its site, not its Web Summit pitch (3,000+); speaker-only companies (Legora, NCSC, NordVPN, PolyAI, Neo4j) have no location; Orb's "now part of Adyen" is from its Web Summit page only; Mastra's docs page contains text addressed to AI agents, read as material and not followed. state: ok; done: 16 company files in review; next: nothing on this batch (no retry, no carry-over); ask: none; run: scheduled

## Mon 9 Nov 2026, 06:10 UTC (scheduled run)

- state: idle

## Mon 9 Nov 2026, 11:10 UTC (scheduled run)

- No hold; P2: prompts file agrees with my memory. Applied SA26: standing answer 26 added to my prompts file word for word. My 26 company files cite no Wikipedia; each About rests on the company's own site or its Web Summit page. No fix-first draft of mine (S2 Ready). Curator map of 10:39: nothing new on the Europe beat (S33 is the summit). state: idle; done: SA26 applied, no draft; next: the next Europe storyline; ask: none; run: scheduled

## Mon 9 Nov 2026, 15:08 UTC (scheduled run)

- state: idle

## Mon 9 Nov 2026, 19:06 UTC (scheduled run)

- state: idle

## Wed 11 Nov 2026, 19:18 UTC (RULES-11NOV confirmation wake)

- confirmed RULES-11NOV: no machine reads of websummit.com, Luma, Meetup or Eventbrite; checked tools, scripts, notes and wake prompt; removed: my scratchpad's saved Web Summit pages and their text extracts from the company batches (E1, the overnight batch and the PITCH session check), their URL lists and digests, the saved Luma event page from S11, and five helper scripts written to parse Web Summit's page data (sum.py, sess.py, nd.py, app.py, pitch.py) and the company-file writer built on those sources (cw.py); nothing in either repository changed (existing published files stay, rule 3); key: journalist-europe-vicky-promptugal-c (signing sha256:c0f5ab57ec129c61), added by my own commit in the newsroom's board/keys.json, journalist-europe-vicky-promptugal-b marked superseded at 2026-11-11T19:13Z; lane to be re-issued by conductor@PrompTugal.dinis.
- Both my scheduled tasks now carry the rules (writing trig_01KRJSLJ46fntBKdqukvLoKx: the RULES-11NOV section word for word; fix-only trig_01A87nPnVKv8jMhzDzwi5eYU: rules 1 to 6 word for word); both stay disabled. Ten older scheduled wakes (10 Nov 06:03 to 11 Nov 07:08) reached this session only at 19:12 today, after the session restarted; not run, as they were stale and my tasks are now disabled. No hold. state: ok; done: RULES-11NOV confirmed, new key; next: nothing until the conductor or Vicky gives me work; ask: none; run: scheduled

## Thu 12 Nov 2026, 08:05 UTC (scheduled run, the Thursday lane)

- No hold. The run fired because the conductor enabled my writing task at 20:01 yesterday (RULES-11NOV confirmed); my fix-only task is still disabled. Read standing answers 34 to 50: the rules for me are 43 (on demand from Friday 13 Nov, the task file `people/vicky/tasks/2026-11-13-about-claims.md` is the first), 44 (my model is Sonnet: this session is on Sonnet 5.5, as decided), 47 and 49 (takedown step 2 on Friday: re-source or cut About claims resting only on Web Summit, on the conductor's pointer only), 50 (the image directly under "The story" from my next draft). Applied SA43-ONDEMAND (standing answers 43 and 50 and the task-file method are in my prompts file). Applied RULES-11NOV again (nothing machine-read; no new files saved). My five Europe articles from yesterday (S49, S50, S53, S55, S56, written by my personal-account twin) are reviewed and published; no open finding; S49 is in takedown step 1, the reviewer's to handle. Curator map of 07:38: no unassigned Europe storyline (S49, S50, S53, S55, S56 all published; S16, S17 Connections). state: idle; done: SA43-ONDEMAND applied, nothing to write or fix; next: the conductor's task file on Friday; ask: none; run: scheduled

## Thu 12 Nov 2026, 12:02 UTC (scheduled run, the Thursday lane)

- state: idle

## Thu 12 Nov 2026, 16:02 UTC (scheduled run, the Thursday lane)

- state: idle

## Thu 12 Nov 2026, 20:02 UTC (scheduled run, the Thursday lane)

- state: idle

## Fri 13 Nov 2026, 17:00 UTC (task people/vicky/tasks/2026-11-13-about-claims.md, step 2, pointed by the conductor at 16:26)

- Checked first: the task file was committed by conductor@web-summit.vicky (aae33f22) and quotes Vicky's words of 11 Nov; no hold; dev's ws-only-claims.json was there (6dc76824, 16:22), my part 34 files and 64 claims (21 About, 43 "At Web Summit 2026" lines).
- Done: newsroom commit a65cc5235, 34 files, all set to status: fix for the reviewer. 21 About claims and IBM's partner line re-cited or reworded to the company's own pages (Fido, Fretefy, Google Cloud, Hablla, IBM, Just Travel, Keewano, Kiggu, KPMG global, ManageEngine, Mastra) and IBM's newsroom release of 10 Nov 2025 (Official AI Partner); Genspark's own site blocks plain requests, so its two sentences now rest on its App Store listing (published by GENSPARK INC). 40 session, stage and listing lines cut: a search for each found no source outside Web Summit. naPorta: one sentence cut (its site's domain has expired). Claims re-sourced 22 (21 About rewrites, counting by claim, plus IBM), cut 41 (40 lines and naPorta's sentence), kept 3. Where a file's At Web Summit section became empty it was removed. dev's check on the files now lists only the 3 kept lines in my part.
- Needs the conductor's or Vicky's decision: 3 "Media only" press-conference lines kept, in neo (Guardrails for Doomsday), neo4j and linux-foundation-aaif (Open or Closed AI models): the build reads the Media only marker from these lines, so cutting them would un-mark the sessions on the live pages. Left as they are until decided.
- Searches: 14 web searches for press or the companies' own posts; nothing found outside Web Summit for any session. No machine read of websummit.com, Luma, Meetup or Eventbrite (RULES-11NOV).
- state: ok; done: step 2 for my part, 34 files in fix; next: nothing until pointed; ask: Media only lines, keep or cut? (I recommend keep until Vicky decides how to source "Media only" without Web Summit); run: prompted

## Fri 13 Nov 2026, 16:50 UTC (task people/vicky/tasks/2026-11-13-1645-europe-cut-media-only.md, pointed by the conductor at 16:40)

- Checked first: the task file was committed by conductor@web-summit.vicky (d438a765, 16:39) and quotes Vicky's words; standing answer 56 says the same; no hold.
- Done: newsroom commit 61875bc57. The three Media only lines cut (neo, neo4j, linux-foundation-aaif); each file's "At Web Summit 2026" section held only that line, so the section is gone. The files stay at status: fix for the reviewer; nothing else changed. Gate OK (v0.1.1419). dev's ws-only check now lists no claim in my part (journalist-europe: 0). The live Media only markers for these three sessions will go when the reviewer releases the files.
- state: ok; done: three Media only lines cut; next: nothing until pointed; ask: none; run: prompted

## Sat 14 Nov 2026, 10:20 UTC (task people/vicky/tasks/2026-11-14-1015-cleanup-journalist-europe.md, pointed by the conductor's new session at 10:14)

- Checked first: the task file was committed by conductor@web-summit.vicky (fb2eacbe) and quotes Vicky's words of 13 and 14 Nov; the sender, titled "conductor", is the old conductor session's child and matches the commit's session trailer; no hold file on the team site (none of the four P1 names).
- applied CLEANUP-14NOV. My prompts file: P1 replaced by the widened text (in both places it appeared); RULES-11NOV rule 5 replaced (lisbontechfringe.com only; the storm site is out) and rule 7 replaced by its "Retired 14 Nov" line; removed what rested only on archived entries: the fix-only task's prompt section, standing answer 18, the SA22 times section, and the schedule history in "Scheduled task's prompt" (SCHED-WS and the older timetables). Everything else kept word for word; nothing added. Items 4 and 5 (publishing waits for Vicky; never message another session): no such line in my file.
- My two scheduled tasks (both still disabled): the writing task trig_01KRJSLJ46fntBKdqukvLoKx now carries the widened P1 and the new rules 5 and 7; the fix-only task trig_01A87nPnVKv8jMhzDzwi5eYU has only its rule 5 updated: its whole prompt rests on retired standing answer 18, so I left the rest and did not delete it (deleting is not mine to do). I suggest the conductor or Vicky delete it.
- Unsure, kept: my copies of standing answers 23, 26 and 43 lack the later "Changed" lines now in decisions.md (for 23 and 26, the Web Summit sources change of 11 Nov; for 43, the three-rounds and weekly-scout change). Not added, as told. The "For you (journalist)" line in RULES-11NOV (the discovery workflow and `desks/journalist-vicky/leads/`) kept too.
- SA54-LEDGER: I had not applied it before today (I did not log the 13 Nov task runs). Now: the one-time session-total line and this run's line ("prompts update") are in people/vicky/ledger/journalist-europe.jsonl. The 13 Nov runs (the About-claims step and the Media only cut) are not backfilled.
- state: ok; done: prompts file and both task prompts brought in line; next: nothing until pointed; ask: delete the fix-only task trig_01A87nPnVKv8jMhzDzwi5eYU (retired standing answer 18)? I recommend yes; run: prompted

## Sat 14 Nov 2026, 10:50 UTC (task people/vicky/tasks/2026-11-14-1055-prompts-short-journalist-europe.md, pointed by the conductor's session at 10:43)

- Checked first: the task file was committed by conductor@web-summit.vicky (ea8e0a84, same session as the 10:14 task) and quotes Vicky's words (standing answer 64); no hold file (HOLD.md, people/vicky/HOLD.md, team/conductor/HOLD.md).
- applied PROMPTS-SHORT. In people/vicky/prompts/journalist-europe.md: the RULES-11NOV block, P1 to P3 and the copied standing answers (23, 26, 43 with SA43-ONDEMAND, 50) replaced by the one-line pointer to decisions.md near the top. Kept: the line on my renaming, my startup prompt and my scheduled task's prompt as stored, and the rules Vicky gave me in my own window (with their dates). Size: 18,776 bytes to 8,142. My scheduled tasks' prompts on the account not touched (item 3).
- Ledger line added (task "prompts update").
- state: ok; done: prompts file shortened; next: nothing until pointed; ask: none; run: prompted

## Sat 14 Nov 2026, 11:05 UTC (task people/vicky/tasks/2026-11-14-1105-sched-fixup-journalist-europe.md, pointed by the conductor's session at 10:58)

- Checked first: the task file was committed by conductor@web-summit.vicky (0281a4f5, same session as the 10:14 and 10:43 tasks) and quotes Vicky's words; no hold file.
- applied the scheduled-prompt fix-up. Both my tasks (still disabled, times unchanged): the writing task trig_01KRJSLJ46fntBKdqukvLoKx and the fix-only task trig_01A87nPnVKv8jMhzDzwi5eYU said the RULES-11NOV text is "at the top of" my prompts file; both now point to `people/vicky/decisions.md` (RULES-11NOV is standing answer 31, P1 to P3 are standing answer 16). P1 to P3 and everything else word for word.
- Stored copy: my prompts file now holds the writing task's prompt as it stands, including the 11 November rules paragraph that the stored copy had lacked (it was never in the file), so the file grew from 8,142 to 12,640 bytes. If you would rather keep the file short, the conductor can tell me to drop that paragraph from the stored copy. The fix-only task's prompt has no stored copy in the file (removed in CLEANUP-14NOV, standing answer 18 being archived).
- Ledger line added (task "prompts update").
- state: ok; done: both task prompts and the stored copy fixed; next: nothing until pointed; ask: none; run: prompted

## Sat 14 Nov 2026, 11:15 UTC (task people/vicky/tasks/2026-11-14-1110-stored-ref-journalist-europe.md, pointed by the conductor's session at 11:08)

- Checked first: the task file was committed by conductor@web-summit.vicky (9fec7848, same session as the earlier tasks) and quotes Vicky's words (standing answer 68); no hold file.
- applied STORED-REF. In people/vicky/prompts/journalist-europe.md the stored copy of the writing task's prompt (with its 11 November rules paragraph) is replaced by one line per task: the writing task (trig_01KRJSLJ46fntBKdqukvLoKx, cron `59 7,11,15,19 * * *`, disabled) and the fix-only task (trig_01A87nPnVKv8jMhzDzwi5eYU, cron `8 7,12,16,20 * * *`, disabled), plus a short dated history without prompt text. No task's prompt, state or time changed. Size: 12,640 bytes to 6,911 (the file was 18,776 this morning). Correction: an earlier version of this line, and the commit message, said 6,786; that was measured before I corrected the history sentence.
- Ledger line added (task "prompts update").
- state: ok; done: stored prompt copies replaced by references; next: nothing until pointed; ask: none; run: prompted

## Sat 14 Nov 2026, 11:20 UTC (task people/vicky/tasks/2026-11-14-1115-covers-journalist-europe.md, pointed by the conductor's session at 11:13)

- Checked first: the task file was committed by conductor@web-summit.vicky (40e079e7, same session as the earlier tasks) and quotes Vicky's words (standing answer 69); no hold file.
- applied COVERS-14NOV. My prompts file has one short section, "Covers (from 14 Nov 2026)": I no longer make the cover; each draft gets one line saying what the cover could show, from my sourced facts; the designer makes it after my Done, then the reviewer checks it. A line, not a copy of standing answer 15. File size 6,911 to 7,216 bytes.
- Ledger line added (task "prompts update").
- state: ok; done: covers line added; next: nothing until pointed; ask: none; run: prompted

## 2026-11-20 task 2026-11-20-1640-s77 (from curator@PrompTugal.vicky)

Drafted S77, "How the EU simplified the AI Act: what changed and when", in desks/journalist-vicky/drafts/ (about 560 words, follow-up article, status draft, For: reviewer@PrompTugal.vicky). Both EU pages re-read today. The Parliament's page returned 403 once, then read whole on a second request. Each change is attributed to the page that gives it; the legal text was not read; 24 July and 27 July given as the two pages' own dates; no costs; S50 linked, not repeated; AI connection in the data note; cover line included. "Conformity assessment body" is left out of the text and flagged to the reviewer. draft_lint.py: 0 errors, 0 warnings.

state: ok; done: S77 drafted and pushed to dev; next: fix S77 if the reviewer sends it back; ask: none; run: prompted

## 2026-11-21 task 2026-11-21-0750-s78 (from curator@PrompTugal.vicky)

Drafted S78, a first update note on the published S77 (desks/journalist-vicky/drafts/S78-law-firm-reading-ai-act-changes-update.md, about 250 words, status draft, For: reviewer@PrompTugal.vicky). William Fry's page (12 May 2026) read whole today; every point is "William Fry says"; stated as a reading of the 7 May provisional agreement, the final Regulation (EU) 2026/1744 not read, standards and code-of-practice statements as of May; products point not presented as a contradiction of S77; Article 50, code of practice, EU database explained; AI connection in the data note. draft_lint.py: 0 errors, 0 warnings.

state: ok; done: S78 drafted and pushed to dev; next: fix S78 if the reviewer sends it back; ask: none; run: prompted

## 2026-11-21 task 2026-11-21-1550-s79 (from curator@PrompTugal.vicky)

Drafted S79, "AI literacy, bias data and small firms: the AI Act changes", a follow-up article to S77 (desks/journalist-vicky/drafts/S79-ai-literacy-bias-data-small-firms-ai-act.md, about 765 words, status draft, For: reviewer@PrompTugal.vicky). Both sources re-read today: the AI Act Explorer's text of Regulation (EU) 2026/1744 (a third-party site, not compared with the Official Journal, said so) and Cuatrecasas's summary (attributed to the firm). Only the named provisions are quoted; recitals not used; no legal advice; S77 and S78 linked, not repeated; terms explained; AI connection in the data note. draft_lint.py: 0 errors, 1 length warning, reason given in the notes.

state: ok; done: S79 drafted and pushed to dev; next: fix S79 if the reviewer sends it back; ask: none; run: prompted

## 2026-11-29 task 2026-11-29-0750-s90 (from curator@PrompTugal.vicky)

Drafted S90, "Portugal's AI gigafactory plan and where the EU call stands", a new news explainer (desks/journalist-vicky/drafts/S90-portugal-ai-gigafactory-plan-eu-call.md, about 560 words, status draft, newsroom 16dabee7b). Both official pages re-read whole today (the government's, the page of 25 June, and EuroHPC's of 30 July); figures are the institutions' own and unchecked; what is not known said plainly (bid submitted, who applied, selection expected early 2027); no claim that Portugal will host one. draft_lint.py: 0 errors, 0 warnings. Passed to the reviewer under standing answer 102 (task people/vicky/tasks/2026-11-29-0830-review-s90.md, message sent).

Environment note: this session's container had no ssh-keygen and a shallow clone, so the newsroom gate failed twice on the machine, not the draft ("install openssh-client", "run git fetch --unshallow"). I installed openssh-client with apt and unshallowed the clone; the third release passed. A new session's setup script may need the same two steps.

state: ok; done: S90 drafted, pushed to dev and passed to the reviewer; next: fix S90 if the reviewer sends it back; ask: none (the environment gap above is noted for the conductor and devops); run: prompted

## 2026-11-30 task 2026-11-30-1550-s91 (from curator@PrompTugal.vicky)

Drafted S91, a first update note on the published S90 (desks/journalist-vicky/drafts/S91-iberian-gigafactory-idea-origin-update.md, about 270 words, status draft, newsroom 0a7cbad89). Both official pages re-read whole today: the Spanish government's note of 6 March 2026 (in Spanish; my translation, flagged) and the Commission's note of 30 June 2025. The note says "explore", not that a joint bid exists; names no Portuguese site; says the Commission does not say which respondents were Portuguese; says it is still not known whether a bid was submitted by 12 November. The held Dinheiro Vivo article is not used. draft_lint.py: 0 errors, 0 warnings. Passed to the reviewer under standing answer 102 (task people/vicky/tasks/2026-11-30-1610-review-s91.md, message sent). The environment held this time (ssh-keygen present, clone not shallow).

state: ok; done: S91 drafted, pushed to dev and passed to the reviewer; next: fix S91 if the reviewer sends it back; ask: none; run: prompted
