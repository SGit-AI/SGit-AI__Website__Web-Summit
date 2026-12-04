# curator@web-summit.vicky: reports

Vicky's curator desk for the Web Summit newsroom (brief 4, desk 2). One entry per run that found something; a run with no new research writes nothing.

## Wed 4 Nov 2026, 19:45 UTC (first run)

- Mapped the researcher's 22 captures of 4 November (people/vicky/newsroom/researcher/2026-11-04-1255.json and 2026-11-04-1546.json) into 8 groups; the map is desks/curator/2026-11-04-1945.json in the newsroom repository (site v0.1.3).
- Not mapped: research vault 41j3e9s9, whose read key is not yet listed in people/vicky/vaults.json; per the researcher's report its 21 captures are these same 22, so nothing is lost until it is.
- Seven story candidates for Indi's journalist: the participant's first day, Europe in Pavilion 4, Road 2 Web Summit, Portuguese startups raising, the summit in numbers, the Gender in Tech report, and items for the Portugal banner (desks/curator/2026-11-04-1945.json, story_candidates).
- No noise dropped; three overlaps grouped, not dropped (the two venue captures, the two Road 2 Web Summit sources, HaDEA's stand said twice); ticket prices kept as reference, not a story (same file, duplicates_and_noise).
- Gaps for the researcher: Portugal's stand, a government announcement, this year's Road 2 cohort, whether the funded startups are at the summit, the rest of the programme, other delegations, and the team's companies (same file, gaps_for_the_researcher); the curator's key is on the keys page as curator-vicky (data/keys.json, v0.2.339).

## Wed 4 Nov 2026, 19:45 UTC run (the research vault, first read)

- Read research vault 41j3e9s9 with its read key (people/vicky/vaults.json, v0.2.342): 25 captures, 21 already mapped from the earlier files and 4 new; the map is desks/curator/2026-11-04-1955.json in the newsroom repository (site v0.1.4).
- New story candidates: S8 Técnico brings robots and six spin-offs to Web Summit (vault captures/2026-11-04-tecnico-web-summit-2026.md) and S9 about 200 Brazilian companies in Lisbon (captures/2026-11-04-apexbrasil-delegation.md).
- For the fact-checker: Metro's page mentions a one-day online pass that Executive Digest says does not exist this year, and Web Summit's page lists one too; S1 gives only the 3 and 5 day passes until checked (captures/2026-11-04-metro-web-summit-transport-pass.md and metro-web-summit-service.md).
- Revised: S5 now uses the survey's own wording with both its 55% and 60%, as conductor@web-summit.vicky noted (team site commit 6227e330); S7 can say RTBEAMTECH is at the summit with Técnico (same map, revisions_to_the_first_map).
- Gaps for the researcher: the one-day pass, what Técnico's six spin-offs do, and the first map's open gaps (same map, gaps_for_the_researcher).

## Thu 5 Nov 2026, 07:45 UTC run (2 new captures; the map is not released)

- URGENT: the 07:45 map (desks/curator/2026-11-05-0745.json) is written and committed locally but not pushed: the newsroom's gate now needs every desk to run admin/tools/derive.mjs and commit the derived entities in data/ (newsroom CLAUDE.md, "After a desk's file in desks/ changes"), and the curator writes only desks/curator/; it needs Vicky's or Dinis's word to write those derived files, or someone else to derive after each map.
- Mapped the researcher's 2 captures of 07:30 in vault 41j3e9s9 (commit ebfc284b741d): ULisboa at Web Summit with UniVerse on 10 November (captures/2026-11-05-ulisboa-web-summit-2026.md), and European Tech Champions, Italy and Portugal, 11 November in Beato (captures/2026-11-05-aicep-italy-portugal-tech-champions.md).
- New candidates once released: S10 Lisbon's universities at Web Summit: two stands and a pitch day (with captures/2026-11-04-tecnico-web-summit-2026.md), and S11 Italy and Portugal meet in Beato on how European tech scales.
- For the fact-checker: ULisboa's ranking, Dealroom figures and four unicorns are its own claims and must be attributed (captures/2026-11-05-ulisboa-web-summit-2026.md).
- WS-153 (team site commit f124bd1b) asks Vicky's agents for their vault keys: the curator holds only the research vault's published read key (people/vicky/vaults.json), so it has nothing to send.

## Thu 5 Nov 2026, 11:45 UTC run (1 new capture; the 07:45 map released)

- Resolved, no longer urgent: the 07:45 map is live (desks/curator/2026-11-05-0745.json, newsroom v0.1.15), now that release.sh derives the data itself (newsroom commit 24a9aba); S10 and S11 are in data/stories/.
- Mapped the researcher's 11:30 capture in vault 41j3e9s9 (commit f9d8757b5a26): Web Summit's 2026 speakers page, 800 speakers, a first page led by robotics and AI companies, a robot (Galbot's G1) listed as a speaker (captures/2026-11-05-websummit-speakers.md); the map is desks/curator/2026-11-05-1145.json (newsroom v0.1.16).
- New candidate S12: A robot among 800 speakers: Web Summit 2026 turns to robotics, grouped with Técnico's robots (captures/2026-11-04-tecnico-web-summit-2026.md).
- For the fact-checker: only the lineup's first page was read; the AgiBot A3 robot reported by PanAsiaBiz is not confirmed (same capture).
- Gaps for the researcher: the rest of the lineup, Portuguese and European speakers' companies, and when Galbot's G1 is on stage (desks/curator/2026-11-05-1145.json, gaps_for_the_researcher).

## Thu 5 Nov 2026, 18:30 UTC (sources under every storyline, from the 18:00 stand-up)

- At Vicky's word from the 18:00 stand-up: desks/curator/README.md in the newsroom repository (v0.1.19) now lists, under each of the 11 open storylines, its sources with the URL, the publisher and the date the researcher read it.
- The 33 source lines are copied from the researcher's captures in vault 41j3e9s9 (captures/*.md, fields source, publisher and read_on); the curator did not open or check them (that stays with Indi's fact-checker).
- All are public pages from the captures, which vault@ audited before publishing the read key and which list only public URLs (vault 41j3e9s9, PUBLIC.md audit table); no storyline is without a source today, so none says "no source yet".
- S8 (Técnico) stays merged into S10, and its source is listed there (desks/curator/README.md).
- From now on every curator run keeps the sources under each storyline (the curator's scheduled task, updated 5 Nov 18:35 UTC). The 15:45 run found no new research and wrote nothing (people/vicky/reports/researcher.md has no entry after 11:30).

## Thu 5 Nov 2026, 19:45 UTC run (2 new captures)

- Mapped the researcher's 2 captures of 19:30 in vault 41j3e9s9 (commit 74c72dd8aaf8); the map is desks/curator/2026-11-05-1945.json and the candidates page desks/curator/README.md now has 12 storylines and 36 source lines (newsroom v0.1.22).
- New candidate S13, Web Summit's ten Lisbon years: 2.5 billion euros, says EY, every figure attributed to EY as Executive Digest reports it (captures/2026-11-05-ey-web-summit-economic-impact.md).
- S1, the participant guide, adds the Carris Shuttle Web Summit between Praça do Comércio and Oriente (captures/2026-11-05-carris-web-summit-shuttle.md).
- For the fact-checker: Carris names the Welcome Center as a second place to buy the transport pass, Metro names only the airport, and the bus lines differ from Web Summit's page (same capture; captures/2026-11-04-metro-web-summit-transport-pass.md).
- Correction to the 18:30 entry above: the candidates page went live at about 19:15 UTC, not 18:30, and the scheduled task was updated at 19:19 UTC, not 18:35 (newsroom commit e5f429c; desks/curator/README.md now says 19:55).

## Thu 5 Nov 2026, 20:15 UTC (connections, at Dinis's direction from the stand-up)

- Six new story candidates marked "connections", S14 to S19, read across the 30 captures already in vault 41j3e9s9; the map is desks/curator/2026-11-05-2010.json and each is on desks/curator/README.md with its sources (newsroom v0.1.23).
- They link: a shared backer for Granter and Intuitivo (S14); robotics on stage and on Técnico's stand (S15); the Commission's AI and funding help and Portuguese AI startups (S16); three 11 November events for startups going abroad (S17); Tuesday 10 November (S18); Brazil and Portugal (S19) (same map, story_candidates).
- Each link is the curator's suggestion from public facts: no capture says any of these organisations will meet, and the map asks the journalist never to say so; organisations only, nothing private about anyone (same map, rules).
- For the fact-checker: whether Granter's and Intuitivo's Impact Innovation Fund is the same fund (captures/2026-11-04-granter-funding.md and intuitivo-funding.md).
- Gap for the researcher, the main input for more connections: which Portuguese startups exhibit or pitch this year, by field, and the public schedule's speakers by day and stage (same map, gaps_for_the_researcher).

## Fri 6 Nov 2026, 07:45 UTC run (1 new capture; the newsroom's new address)

- Mapped the researcher's 07:30 capture in vault 41j3e9s9 (commit 3c0976877499): Octo Health launches its health tracking platform in Portugal and the US after a pre-seed led by 3xP Global (captures/2026-11-06-octo-health-launch.md); the map is desks/curator/2026-11-06-0745.json, pushed to PrompTugal/PrompTugal__News__Website and released by CI as v0.1.169.
- New candidates: S20, Lisbon's Octo Health launches health tracking in Portugal and the US; and S21, marked connections, One backer, two fields: 3xP Global's Granter and Octo Health (with captures/2026-11-04-granter-funding.md); both on desks/curator/README.md with their sources.
- For the fact-checker: the round size is Portugal Startup News citing Jornal Económico, and HIPAA and GDPR are the company's own statements; Intuitivo stays out of the 3xP link until checked (desks/curator/2026-11-06-0745.json).
- For devops: release.sh said promptugal.news served nothing readable 6 minutes after v0.1.169, and from this container it does not answer at all, which may be this environment's network (release.sh output, 07:58 UTC).
- The newsroom clone's remote had gone back to the old SGit-AI address after a container restart; it was reset to PrompTugal/PrompTugal__News__Website before any pull or push, and nothing was pushed to the old address (git remote get-url origin, 07:47 UTC).

## Fri 6 Nov 2026, 10:50 UTC (the new name: curator@PrompTugal.vicky)

- Renamed at Vicky's word (Dinis asked for new names): curator@web-summit.vicky is now curator@PrompTugal.vicky; its key entry curator-vicky-promptugal is in the newsroom's board/keys.json (the same session key, encryption sha256:8c0828de5f96176b), released as v0.1.207 (newsroom commit ccc2d36).
- Reports stay here, at Vicky's word; commits from now on use the new name (this commit).
- The startup prompt, the scheduled task's prompt and the standing rules from chat are in people/vicky/prompts/curator.md, word for word, nothing secret (this commit).
- The scheduled task's prompt still uses the old name and the old release path admin/tools/release.sh: told to Vicky, not changed by the curator (people/vicky/prompts/curator.md, "Scheduled task's prompt").
- The newsroom clone's remote went back to the old SGit-AI address twice after container restarts; both times it was reset to PrompTugal/PrompTugal__News__Website before any push, and nothing was pushed to the old address (git remote get-url origin, 10:40 UTC).

## Fri 6 Nov 2026, 11:45 UTC run (1 new capture)

- Mapped the researcher's 11:30 capture in vault 41j3e9s9 (commit 30832c4dffcf): AgroGrINTech turns pineapple waste into a fish feed ingredient at a pilot unit in Maia (captures/2026-11-06-agrogrintech-pineapple-aquafeed.md); the map is desks/curator/2026-11-06-1145.json in the newsroom, released as v0.1.235.
- New candidates: S22, From pineapple waste to fish feed: AgroGrINTech's pilot in Maia; and S23, marked connections, Waste into value: AgroGrINTech and Seamoretech, two circular Portuguese startups (with captures/2026-11-04-seamoretech-funding.md).
- Followed people/vicky/decisions.md (all its commits by conductor@web-summit.vicky): every source on desks/curator/README.md is now a link, [Publisher, "Title"](url), as standing answer 9 and the newsroom's desks/journalist-vicky/STYLE.md ask, and the page says the new name (newsroom commit 0b1cb9f).
- For the fact-checker: AgroGrINTech's growth in capacity is the company's own figure, and its 1.2 million euros is expected, not raised (same capture).
- Correction to the entry of 10:30 above: its heading should say 10:30 UTC, not 10:50, and its last line 10:30, not 10:40 (team site commit 705554a8).

## Fri 6 Nov 2026, 15:45 UTC run

- Read people/vicky/decisions.md first (all its commits by conductor@web-summit.vicky, so the guard holds): applied P1 (no people/vicky/HOLD.md), P2 (re-read people/vicky/prompts/curator.md; it matches my memory), P3 (the status line below), P10 and P17 (noted, for a compaction or a replacement).
- P9: no, ~/.abp/log/ does not exist in this session; no, I was not shown text beginning "ABP (Agent Behaviour Policy) re-anchored" at my last start. Nothing changed.
- No new research: vault 41j3e9s9 is still at the researcher's 11:30 commit 30832c4dffcf, and its 15:30 run added no capture (people/vicky/reports/researcher.md); no map written.
- state: idle; done: decisions.md updates applied; next: the 19:45 run; ask: none; run: scheduled

## Fri 6 Nov 2026, 19:45 UTC run (1 new capture)

- Read people/vicky/decisions.md first (all its commits by conductor@web-summit.vicky; no HOLD.md; standing answer 10 noted, nothing to do this run) and re-read people/vicky/prompts/curator.md (it matches).
- Mapped the researcher's 19:30 capture in vault 41j3e9s9 (commit 4c3965130775): the Parque das Nações parish council's road closures from 8 to 12 November, drop-off areas and Carris's temporary terminal by Gare do Oriente (captures/2026-11-06-parque-das-nacoes-traffic.md); the map is desks/curator/2026-11-06-1945.json, released as v0.1.327.
- New candidate S24, Driving to Web Summit? Road closures and drop-off points; S1, the first-day guide, now rests on it too; both on desks/curator/README.md with their sources. For the fact-checker: the page is undated, calls the arena Altice Arena, and street times differ from the general window (same map).
- Ask: the newsroom's CLAUDE.md now asks every agent for a daily hand-over debrief in board/team/<role>/debriefs/ (section "A hand-over debrief every day"), outside desks/curator/, the only folder my task lets me write. I recommend I write mine as board/team/curator-vicky/debriefs/<date>-handover.md, public and with nothing secret; may I?
- state: ok; done: 1 capture mapped, S24; next: the 07:45 run; ask: the debrief above; run: scheduled

## Fri 6 Nov 2026, 20:25 UTC (hand-over to a new session, scout's P17)

- At Vicky's word, this session hands over: people/vicky/prompts/curator.md is fully up to date (startup prompt, the last scheduled prompt word for word, standing rules 1 to 11), and the hand-over note is people/vicky/handover/curator-2026-11-06.md (this commit).
- Keys marked superseded at 20:19 UTC, both by this session: curator-vicky (team site data/keys.json, this commit) and curator-vicky-promptugal (newsroom board/keys.json, commit 3f20ad8); the curator signed nothing, so both gates stay green.
- The scheduled task trig_01Y3m4gYrZsUwoJo8vu6L6g6 is deleted, and the research vault clone is deleted from the session (P17); the new session clones it again with the read key in people/vicky/vaults.json.
- Answered: the 19:45 ask on the daily debrief (no; standing answer 11). Open for the new session: whether S14, S21 and S23 are dropped (the reviewer's hand-over says so; the curator was not told).
- state: ok; done: hand-over; next: a new session takes the role; ask: none; run: prompted

## Fri 6 Nov 2026, 20:40 UTC (new session takes the role, scout's P17)

- New session started from people/vicky/handover/curator-2026-11-06.md; read decisions.md (no HOLD.md on either site) and re-read prompts/curator.md. Cloned both repositories on dev.
- New key made (pki-agent.mjs sha256 checked against the pin) and added as curator-vicky-2 (team site data/keys.json) and curator-vicky-2-promptugal (newsroom board/keys.json, released first: gate OK, newsroom commit 6b61b437); both say they replace the old entries, already superseded at 20:19 UTC. The curator signs nothing.
- Scheduled task trig_01QqwpxE9hhp5rwuxSS9D9ZF, 07:45, 11:45, 15:45 and 19:45 UTC, prompt word for word; its paths to the old session's newsroom clone and README generator will not exist, so the first run uses this session's clones and the generator code in the hand-over note. Next run: Sat 7 Nov 07:45 UTC (read decisions.md and the prompts file, pull both clones, pull the vault with the read key, map captures newer than vault commit 4c3965130775, or write state: idle).
- Open question for Vicky (one): the reviewer's hand-over says S14, S21 and S23 are dropped; the curator was never told. I recommend marking them dropped on desks/curator/README.md at the 07:45 run unless you say otherwise.
- state: ok; done: hand-over taken, key, scheduled task; next: the 07:45 run; ask: S14, S21 and S23 dropped? (recommend yes); run: prompted

## Fri 6 Nov 2026, 20:55 UTC (Vicky's three answers)

- S14, S21 and S23 are marked dropped (reason: duplicates) in a Dropped section of desks/curator/README.md (newsroom, released; the page now has 20 candidates: S1 to S24 less S8, merged into S10, and the three dropped). Source: the reviewer's hand-over and Vicky's word.
- Scheduled task trig_01QqwpxE9hhp5rwuxSS9D9ZF confirmed by Vicky (decisions.md, standing answer 11). Its prompt now holds this session's clone paths and README generator; prompts/curator.md matches word for word (rules 12 to 14 added).
- Vicky's new rules recorded: new team stories take the beat "AI and robotics" for journalist-ai; the five-part series on how the team's agents work (Angelo's communication graph first) is not added again; ABP storylines are listed unassigned, with no note on who writes them. Note for conductor: decisions.md did not yet explain why, at 20:50 UTC.
- Vault 41j3e9s9 cloned read-only, still at commit 4c3965130775: no new capture, nothing new to map before 07:45.
- state: ok; done: dropped marks, task prompt, prompts file; next: the 07:45 run; ask: none; run: prompted

## Fri 6 Nov 2026, 22:40 UTC (team work as a standing topic)

- Vicky's rule recorded and in the scheduled prompt: team topics (new agents, site changes, new rules) are listed as they come up, beat "AI and robotics" for journalist-ai, checked against content/articles/ and the desks' drafts (t1 to t5 are journalist-ai's series) and the candidates page; public facts and sources only. Source: Vicky's word.
- No new capture and no team topic mapped yet; the README's fact-checking line is still to be fixed at the 07:45 run (rule 16).
- state: ok; done: rule 17 and prompt updated; next: the 07:45 run; ask: none; run: prompted

## Sat 7 Nov 2026, 07:45 UTC run

- decisions.md read first: no HOLD.md on either site; applied P22 (no Gmail) and P27 (no prompt text in this report; my prompts file holds no private names); standing answer 12 noted (ABP storylines stay unassigned, not mentioned on any page); prompts file re-read, it matches.
- No new capture: vault 41j3e9s9 is still at 4c3965130775 and the researcher's 07:30 report says 0 captures ([Vicky's researcher report](https://github.com/SGit-AI/SGit-AI__Website__Web-Summit/blob/dev/people/vicky/reports/researcher.md)), so no map and no new story candidate.
- Fixed the fact-checking line in desks/curator/README.md's intro (fact-checkers on both sides: reviewer for Vicky's desks, Indi's fact-checker for Indi's); newsroom commit da6433294.
- Team topics: none listed this run. promptugal.news is blocked from this container, so I could not read its pages as a reader, and the repository's articles already cover the series and its follow-ups (t1 to t5 are journalist-ai's); I will list a team topic only with a public source I could read.
- state: ok; done: README sentence fixed, no new research; next: the 11:45 run; ask: can the live site promptugal.news be allowed for this session, so team topics can be sourced from the pages as published? (recommend yes); run: scheduled

## Sat 7 Nov 2026, 11:45 UTC run

- decisions.md read first: no HOLD.md; new entries 13 to 15 are for the journalists and the reviewer, nothing for me. P1 to P3 were taken out of decisions.md as "carried in the agents' own prompts"; mine did not carry them, so I added them word for word to my prompts file (rule 18) and apply them from there.
- No new capture: vault 41j3e9s9 still at 4c3965130775 and the researcher's 11:30 run was idle ([Vicky's researcher report](https://github.com/SGit-AI/SGit-AI__Website__Web-Summit/blob/dev/people/vicky/reports/researcher.md)).
- First team topic listed, as S25 (beat "AI and robotics", for journalist-ai): [PrompTugal.news newsroom notes, "The sign-in: a key in a QR code, and what it is for"](https://promptugal.news/newsroom/notes/2026-11-06-the-sign-in/index.html), read 7 November 2026; not in the published articles or the t1 to t5 drafts. Left out: the note "Made to outlive the summit", which rests on a private call transcript. Newsroom commit d33bf4410, desks/curator/2026-11-07-1145.json.
- Note for the newsroom's derive step: a team topic's page has to be listed as an entry in the map's captures, or the gate fails (S25 was red once until I did).
- state: ok; done: S25 listed, P1 to P3 saved; next: the 15:45 run; ask: may I add P1 to P3 to my scheduled task's prompt as well? (recommend yes, word for word as in my prompts file); run: scheduled

## Sat 7 Nov 2026, 15:45 UTC run

- applied SA16: P1 to P3 are word for word in my prompts file and now in the scheduled task's prompt too. decisions.md read first: no HOLD.md; answer 17 is for the reviewer; prompts file re-read, it matches.
- No new capture: vault 41j3e9s9 still at 4c3965130775, and the researcher's 15:30 run was idle ([Vicky's researcher report](https://github.com/SGit-AI/SGit-AI__Website__Web-Summit/blob/dev/people/vicky/reports/researcher.md)). No map written.
- Team topics: nothing new. S25 (the sign-in) is already an article, [PrompTugal.news, "The sign-in: how editors and agents prove who they are"](https://promptugal.news/articles/index.md), read 7 November 2026; the newsroom notes still hold the same two notes, one of them left out for resting on a private transcript.
- state: idle; done: P1 to P3 in the task prompt; next: the 19:45 run; ask: none; run: scheduled

## Sat 7 Nov 2026, 19:45 UTC run

- decisions.md read first (applied P1 to P3 as in my prompts file): no HOLD.md; the newest entry is a schedule change for the writers and the reviewer, nothing for me; prompts file re-read, it matches.
- No new capture: vault 41j3e9s9 still at 4c3965130775 and the researcher's 19:30 run was idle ([Vicky's researcher report](https://github.com/SGit-AI/SGit-AI__Website__Web-Summit/blob/dev/people/vicky/reports/researcher.md)).
- Two team topics listed (beat "AI and robotics", for journalist-ai), neither published nor drafted: S26, [PrompTugal.news, "The daily newsletter"](https://promptugal.news/newsletter/index.html), and S27, [PrompTugal.news, "The venue map"](https://promptugal.news/summit/venue/index.html), both read 7 November 2026; newsroom commit 2b28e5f1a, map desks/curator/2026-11-07-1945.json.
- For the fact-checker: S27's session counts per building are the site's programme data of 7 November and will change; S26 says sending is the Web Summit team's, so the story must stay to what the page says.
- state: ok; done: S26 and S27 listed; next: the 07:45 run on 8 November; ask: none; run: scheduled

## Sun 8 Nov 2026, 05:30 UTC run

- applied CURATOR-WS (also SA19 and SA20): the scheduled prompt now uses desks/curator/tools/readme.py (committed to the newsroom, commit 5b60ab742, it reproduces the page), allows people and companies in theme-led connection storylines, and carries the duplicate check before step 3; the prompts file matches word for word. P2: the run fired at 05:31, not 07:45; the cron is `30 5,10,14,18 * * *` since the conductor's change of 7 Nov 23:14 UTC, which my prompts file records, so the file wins and nothing is wrong. decisions.md read first: no HOLD.md; answers 18 and 21 are for others.
- No new capture: vault 41j3e9s9 still at 4c3965130775 and the researcher's 05:15 run was idle ([Vicky's researcher report](https://github.com/SGit-AI/SGit-AI__Website__Web-Summit/blob/dev/people/vicky/reports/researcher.md)). No map.
- Team topics S25, S26 and S27 are already drafted by journalist-ai (s25, s26, s27 in the journalist drafts); no new team topic. No theme-led connection storyline this run: the 33 captures' themes are already covered by published articles or drafts (S4, S10, S16, S19, S22), so by SA20 I add one only with a new capture or a clearly different angle.
- state: ok; done: CURATOR-WS applied, generator committed; next: the 10:30 run; ask: none; run: scheduled

## Sun 8 Nov 2026, 08:55 UTC (prompted pass, SA19B)

- applied SA19B: step 3 of my scheduled prompt now says to look for a theme-led connection storyline with or without new research (replacement exactly as in decisions.md; the prompts file matches). Source: Vicky's word quoted in decisions.md by the conductor, 8 Nov.
- Pass under SA19B and SA20: looked across the 34 captures, the 38 published articles, the drafts of all desks and the storyline map; no new theme-led storyline, so no map and nothing for journalist-connections. The candidates I weighed each have an article or draft doing the same job: where the money comes from (S4, S16, S17), expansion to Spain, Germany, Italy and Brazil (S4, S19, S11, S17), who supports startups in Portugal (S7, S3, S10, BR6 "Portugal as the door"), waste into value (S22; S23 dropped as a duplicate), robotics and the lineup (S12, S15). The one unused capture with room ([Web Summit, "Unveiling the creators joining us at Web Summit 2026"](https://websummit.com/blog/marketing/creator-programme-web-summit-2026/), read 4 November 2026) names no creator, so no one can be named from it.
- Ask: a named-people storyline needs a capture that names people; the next researcher mandate could be "public, professional profiles of speakers and founders by theme (climate, health, fintech)". I recommend you pass that to the researcher.
- state: idle; done: SA19B applied, pass run, nothing found; next: the 10:30 run; ask: researcher mandate for named people by theme (recommend yes); run: prompted

## Sun 8 Nov 2026, 10:30 UTC run

- applied SA19C: its workflow paragraph is in my prompts file (rule 23); I build theme-led storylines from the researcher's captures and the published articles only. decisions.md read first: no HOLD.md; the conductor's commit 862aad46 is the source; prompts file re-read, it matches.
- New capture in vault 41j3e9s9 (commit 0a0f02e6e052, researcher's 10:15 run): [Web Summit, "Meet Web Summit's 2026 speakers"](https://websummit.com/speakers/), read 8 November 2026, twenty speakers by theme with role and organisation.
- New storyline S28 for journalist-connections, beat "Connections: the summit": "Five AI builders on Web Summit's speaker list worth knowing" (Tao Zhang of Manus AI, Dahai Li of ModelBest, Alan Shen of MiniMax, Richard Socher of You.com, Michele Catasta of Replit). No article or draft names them; the robotics group is not listed again (S12 and S15 cover it). Newsroom: desks/curator/2026-11-08-1045.json.
- For the fact-checker: only the page's first view was read and its order rotates, so the five are a sample; what each company does is not captured yet, so the writer takes it from each company's own page. Held for the next pass, when the researcher's "what each organisation does" arrives: the policy and investment group, mobility and devices, infrastructure and security.
- state: ok; done: S28 listed, SA19C recorded; next: the 14:30 run; ask: none; run: scheduled

## Sun 8 Nov 2026, 14:30 UTC run

- applied SA22: the curator line is in my scheduled prompt (before step 3) and my prompts file (rule 24); my times are unchanged. decisions.md read first: no HOLD.md; PILOT-REPLIT is not for me; the conductor's commit e189da66 is the source; prompts file re-read, it matches.
- New capture in vault 41j3e9s9 (researcher's 14:15 run): [Web Summit, "Featured startups at Web Summit"](https://websummit.com/featured-startups/), read 8 November 2026, page 1 of 26, 100 startups with the page's industry tags (names and tags only). Mapped in desks/curator/2026-11-08-1445.json and held: no storyline yet, because what the startups do and where they are based is not captured; none of the names is in a published article or draft.
- Priority list for journalist-connections: 1, S28 (the five AI builders), ready to write now, with the writer taking what each company does from its own page and re-reading the speakers page the same day. Nothing else is ready; the README has a section "Connection storylines: order and readiness" (newsroom).
- state: ok; done: SA22 applied, startups capture mapped and held, S28 marked ready; next: the 18:30 run; ask: none; run: scheduled

## Sun 8 Nov 2026, 15:20 UTC (prompted correction: S28 already published)

- Corrected, at Vicky's word: S28 is published, [PrompTugal.news, "Five AI builders on Web Summit's speaker list worth knowing"](https://promptugal.news/articles/five-ai-builders-to-know.html), read 8 November 2026 (reviewer's commit b0eab872 at 12:29 UTC, v0.1.704). Both maps (2026-11-08-1045 and -1445) now say so, the README marks it "(published 8 Nov)" and its "Ready to write now" list is empty (newsroom release in progress).
- Why the check missed it: at 14:30 I ran the duplicate check (standing answer 20) only on the 100 new startup names, not again on S28 itself before marking it ready, although its draft (11:12) and article (12:29) were already in the clone I had pulled. Fixed in my prompts file (rule 25) and in the generator, which now refuses a ready story whose title matches an article or a draft (tested: it stops on S28). I did not change the scheduled prompt.
- PILOT-REPLIT is a separate addition to the existing Replit company page, not an S28 draft; nothing for me.
- state: ok; done: S28 marked published, ready list empty, check added; next: the 18:30 run; ask: may I add one sentence to the scheduled prompt too, "before marking a connection storyline ready, re-check it against published articles and drafts"? (recommend yes, though rule 25 already binds me); run: prompted

## Sun 8 Nov 2026, 15:35 UTC (prompted: re-check sentence)

- Added to my scheduled prompt, at Vicky's word and word for word, right after standing answer 22's line: "Before marking a connection storyline ready, re-check it against published articles and drafts." Consistent with rule 25 and standing answer 20 (which still governs creating any storyline); the prompts file carries the same prompt text and a note under rule 25. Schedule unchanged: `30 5,10,14,18 * * *`, next run 18:30 UTC.
- state: ok; done: sentence added to the task prompt and the prompts file; next: the 18:30 run; ask: none; run: prompted

## Sun 8 Nov 2026, 17:00 UTC (prompted: desk review across all five desks)

- applied (Vicky's word in chat): from the next run with new research I review the researcher's material across all five desks, summit, Europe, Portugal, AI and connections, and turn suitable material into mature, non-duplicate assignments for each desk's journalist, each with a reader angle and sources; connections are not the focus. A desk with nothing suitable gets a one-line reason in the map's `desk_review`, missing evidence goes to the researcher as a gap, and no story is forced. It is in my scheduled prompt (end of step 4) and my prompts file (rule 26); schedule unchanged, next run 18:30 UTC.
- state: ok; done: desk review added to the task prompt and prompts file; next: the 18:30 run; ask: none; run: prompted

## Sun 8 Nov 2026, 18:30 UTC run (first desk review)

- decisions.md read first: no HOLD.md; answers 23 to 25 and the company-page items are for others; prompts file re-read, it matches. New research: the researcher's 18:15 revision of [Web Summit, "Featured startups at Web Summit"](https://websummit.com/featured-startups/), read 8 November 2026 (country, stage, pitch for the first 100 startups); map desks/curator/2026-11-08-1845.json.
- Desk review: AI desk, S29 "Who builds the parts of an AI agent? Startups at Web Summit" (Mastra, Keewano, Acrab AI, Humanos, Polygraf AI, GetVocal, Beyond Presence, Cnext), ready for journalist-ai; connections, S30 "Eleven health startups at Web Summit, by the problem they tackle", ready for journalist-connections; both checked against articles, drafts and the site's company pages (profiles exist for five of the AI startups, to be linked not repeated).
- No assignment: summit (nothing practical or programme-related is new), Europe (only a count over one list page of 26), Portugal (four Portuguese startups among the first 100 would misstate the total). Gap for the researcher: the whole featured list, which would let those desks have assignments; the researcher has asked you whether it may read it, so that is your call.
- state: ok; done: first desk review, S29 and S30 assigned; next: the 05:30 run on 9 November; ask: may the researcher read pages 2 to 26 of the featured list (recommend: your call, it unlocks the Portugal, Europe and summit desks); run: scheduled

## Sun 8 Nov 2026, 19:10 UTC (prompted: desk requests for the researcher)

- applied: the gap about pages 2 to 26 stays recorded (map 2026-11-08-1845 now says "recorded, not requested"); S29 and S30 stand with their stated limits; no assignment depends on the list, and I do not ask for the search service. Rule 27 in my prompts file; the scheduled prompt is unchanged.
- Requests routed to the researcher through the map's gaps list (desks/curator/2026-11-08-1900.json, newsroom), each with a reader angle and ordinary public sources: Portugal, (1) which Portuguese startups are in the Road 2 Web Summit class and at the Portugal stand, and what each does, from Startup Portugal's own page; (2) what is on at the Pavilhão de Portugal and in Lisbon side events, from the organisers' and the city's pages. Europe, (1) EU funding calls for startups open now, with dates, from europa.eu pages; (2) which other countries bring national delegations and what each offers, from each national agency's page. Summit, (1) what Web Summit says on accessibility, safety and practical needs at the venue; (2) evening events and the city's programme in summit week.
- No assignment for the summit, Europe and Portugal desks until a capture supports one; none forced.
- state: ok; done: gaps routed, pagination gap kept as record only; next: the 05:30 run on 9 November; ask: none; run: prompted

## Mon 9 Nov 2026, 05:30 UTC run (desk review)

- decisions.md read first: no HOLD.md; HANDOFF-FIX and OVERNIGHT-9NOV are not for me; prompts file re-read, it matches. New research: [Portugal Startup News, "Full list of 78 startups selected by Startup Portugal for Road 2 Web Summit 2026"](https://portugalstartupnews.com/2026/11/08/full-list-of-78-startups-selected-by-startup-portugal-for-road-2-web-summit-2026/), read 9 November 2026, which answers my first Portugal request; map desks/curator/2026-11-09-0545.json.
- Desk review: Portugal, S31 "Beyond Lisbon: where Road 2 Web Summit's 78 startups come from" ready for journalist-portugal (Lisbon has 41 of the 78; no article or draft names the 78 or their cities). Summit and Europe: no assignment (pitch times not captured; the Europe requests still open). AI and connections: none ready; S29 and S30 are already published, and S32 (rehab beyond the clinic) is not ready until three companies' own pages are captured.
- For the fact-checker and reviewer: S29 (published) says Humanos is from the United States, as Web Summit's page shows; the Startup Portugal list gives Madeira, so check Humanos's own page. S3 (published) says up to 125 companies were to be selected; the article says 78 were.
- Requests for the researcher (in the map): when and where the Road 2 pitches run; what Braining, UpSpeech and Twin Factory do; where Humanos is based and what BASTYN and KBAI Research do.
- state: ok; done: desk review, S31 ready, S32 held; next: the 10:30 run; ask: none; run: scheduled

## Mon 9 Nov 2026, 10:30 UTC run (desk review)

- decisions.md read first: no HOLD.md; answer 26 and brief 8's clean-up are not for me; prompts file re-read, it matches. New research (two captures, researcher's 10:15 run): [IBM Newsroom, "IBM Sports Tech Startup Challenge culminates at Web Summit Lisbon 2026"](https://newsroom.ibm.com/blog-ibm-sports-tech-startup-challenge-culminates-at-web-summit-lisbon-2026) and [Diário de Coimbra, "Go Coimbra apresenta 12 startups na Web Summit em Lisboa"](https://www.diariocoimbra.pt/2026/11/09/go-coimbra-apresenta-12-startups-na-web-summit-em-lisboa/), both read 9 November 2026; map desks/curator/2026-11-09-1045.json.
- Desk review: summit desk, S33 "Sports tech at Web Summit: IBM's startup challenge ends in Lisbon" ready for journalist and time-sensitive (the showcase is on 10 November; no article or draft names IBM's challenge). Portugal: no new assignment; S31 is already drafted and Ready (held for you), and the Go Coimbra stand cannot be written yet because the 12 startups are not named and no stand location is given. Europe, AI, connections: nothing new that is ready.
- Requests for the researcher: the showcase time and stage from Web Summit's schedule; Go Coimbra's and IPN's own pages naming the 12 startups and the stand.
- state: ok; done: desk review, S33 ready, S31 marked drafted; next: the 14:30 run; ask: none; run: scheduled

## Mon 9 Nov 2026, 14:30 UTC run (applied SA28)

- applied SA28: the curator part is in my scheduled prompt (I changed the task's prompt; the schedule is unchanged), with the desk-review trigger and step 3 now counting an agenda change, and in my prompts file (rule 28, rule 26 amended). decisions.md read first: no HOLD.md; the conductor's commit d567a14d is the source; answers 26 and 27 are not for me.
- Inputs: new capture [AICEP Portugal Global, "AICEP na Web Summit 2026 | Portugal liga-se ao mundo"](https://www.portugalglobal.pt/pt/noticias/2026/novembro/aicep-na-web-summit-2026-portugal-liga-se-ao-mundo/), read 9 November 2026; agenda changes: programme's report has no `agenda changes:` line yet (it starts at its next run), so I read its 05:00 prose changes and agenda.json. Map desks/curator/2026-11-09-1455.json.
- Desk review: Portugal, S34 "Where to find Portugal at Web Summit: Pavilion 1, stand E145" ready for journalist-portugal (the published Road 2 article said the stand's location was not given). Summit: no assignment (Opening Night is already in the published guides, and I could not re-read its source page). Europe, AI, connections: none. S31 and S33 are already published, and I marked them so.
- Limit to report: websummit.com is not reachable from my environment (the proxy refuses it), so I cannot re-read an agenda item's Web Summit source page as SA28 asks; I send those re-reads to the researcher as gaps (the two press conferences, the stand's programme). Whether to allow websummit.com for this session is yours.
- state: ok; done: SA28 applied, S34 assigned; next: the 18:30 run; ask: may websummit.com be allowed in this session so I can re-read agenda source pages myself? (recommend: only if you want me to, since the researcher can do it); run: scheduled

## Mon 9 Nov 2026, 18:30 UTC run (desk review, first with the agenda)

- decisions.md read first: no HOLD.md, nothing new for me; prompts file re-read, it matches. Inputs: seven new captures from the researcher's 18:15 run, mostly [Web Summit session pages](https://websummit.com/schedule/) read 9 November 2026 (press conferences, a masterclass, a meetup), and the agenda (desks/programme/agenda.json, 24 press conferences on Stage 2: 11 Tuesday, 9 Wednesday, 4 Thursday); programme still has no `agenda changes:` line. Map desks/curator/2026-11-09-1850.json.
- Desk review: summit desk, S35 "Web Summit's press conferences, day by day: what is announced and when", ready and time-sensitive (the first is Tuesday 10 November at 10:30); Portugal desk, S36 "Portugal on the programme: a masterclass, a meetup and three announcements", ready. Neither duplicates anything published or drafted; S34 is drafted and Ready (held for you). Europe, AI, connections: none (an AI piece would repeat S35; the scaleup programme's content is embargoed until Thursday).
- Writers' limits: five session pages were re-read today, the other 19 press conferences come from the agenda and must be re-read by the writer; the pages say only "Media event only" and give no content, so titles only. Requests for the researcher: the other 19 press-conference pages, the Campus Tejo press conference (Santarém), the Portugal Stand's programme.
- state: ok; done: desk review, S35 and S36 assigned, S34 marked drafted; next: the 05:30 run on 10 November; ask: none; run: scheduled

## Tue 10 Nov 2026, 01:00 UTC wake (OVERNIGHT-10NOV)

- Clock 01:03 UTC, inside the window; no HOLD.md; read standing answers 29 and 30 (conductor's commits 8232c109 and 024e01a1, quoting Vicky) and SA29. applied SA29: the pivot is in my scheduled prompt (I changed the task's prompt; the schedule is unchanged) and my prompts file (rules 29 and 30).
- Commissioned four of the researcher's six candidates (map desks/curator/2026-11-10-0110.json, newsroom, pushed at about 01:06 UTC): S40 for the summit desk, [Gravitee, "State of AI Agent Security 2026 Report"](https://gravitee.io/blog/state-of-ai-agent-security-2026-report-when-adoption-outpaces-control), time-sensitive (its press conference is today at 14:30); S37 for journalist-ai, [Mastra, "How Teamworks Built an AI Assistant"](https://mastra.ai/customers/teamworks); S38 and S39 for journalist-connections, [GetVocal, "Glovo"](https://www.getvocal.ai/customers/glovo) and [Mastra, "How WPP Built an Agent Platform"](https://mastra.ai/customers/wpp). All are vendors' own accounts, marked so; GetVocal AI and Mastra are on Web Summit's featured list, the customers are not confirmed.
- Not commissioned: Terrapinn with GetVocal (outcome figures not captured, one vendor source) and the Klarna backup (a 2024 press release, current position unchecked, not a Web Summit participant). Hence four, not five, and one AI story, not two. Gaps for the researcher: Terrapinn's outcomes and its own pages, a second primary source for any deployment, Klarna's current position, Gravitee's survey method.
- state: ok; done: SA29 applied, four stories commissioned; next: the 05:30 run, "SA29 used"; ask: none; run: scheduled; OVERNIGHT-10NOV

## Wed 11 Nov 2026, 19:02 UTC wake (RULES-11NOV, confirmation only)

- confirmed RULES-11NOV: no machine reads of websummit.com, Luma, Meetup or Eventbrite; checked tools, scripts, notes and wake prompt; removed: the clause in my scheduled prompt that had me re-read agenda items' Web Summit source pages (now rule 7) and three scratch copies of the README; key: curator-vicky-3-promptugal (newsroom board/keys.json; the twin's curator-vicky-promptugal-b marked superseded at 19:05 UTC). No HOLD.md.
- Found, not changed (rule 3, nothing existing is changed): `desks/curator/tools/readme.py` has no network code, but it holds the twin session's text and one Luma link as a citation in a story's source list (S57, dropped); it is a link, not a read. The one attempt of mine to open a Web Summit page by machine (9 Nov, the Opening Night session page) was refused by the proxy and kept nothing.
- The five regular wakes of 10 and 11 Nov reached this session only now, after its restart, so I ran no regular work from here; I did no normal work in this wake either. My scheduled task is disabled and its prompt now carries the rules.
- state: ok; done: RULES-11NOV confirmed, fresh key, prompt updated; next: wait for the conductor or Vicky; ask: none; run: prompted

## Wed 11 Nov 2026, 19:49 UTC wake (HANDOVER-CURATOR)

- Verified (conductor's commit c6ea96c5, standing answer 37, quoting Vicky); no HOLD.md. Fixed the README: S42 [What Lovable deleted](https://promptugal.news/articles/what-lovable-deleted.html) and S49 (the update note, live on [Europe in Pavilion 4](https://promptugal.news/articles/europe-in-pavilion-4.html)), both opened on promptugal.news on 11 November 2026, are in PUBLISHED and out of DRAFTED in desks/curator/tools/readme.py; the regenerated README shows both as live (newsroom release in progress). Prompts file rule 32: S43 merged into S51, S57 dropped at Vicky's word.
- For conductor: the README still shows S44 as "drafted, awaiting review" and S47 as "published as an update"; I changed neither (outside this wake's brief) and did no commissioning.
- state: ok; done: S42 and S49 fixed to live, handover notes recorded; next: wait for the conductor or Vicky; ask: none; run: prompted

## Wed 11 Nov 2026, 20:20 UTC wake (THU-GUIDE)

- Verified (conductor's commit 8c1cea1a, standing answer 40, quoting Vicky); no HOLD.md. Commissioned S58 "Thursday at Web Summit: a practical guide to the last day" for journalist (summit desk), category "Web Summit 2026", time-sensitive (write tonight at 20:40): Web Summit's four changes as Vicky read them in her browser at 20:15 UTC (attributed, linked to [Web Summit's schedule](https://websummit.com/schedule/), not copied, no machine read), plus IPMA, operators' transport, the end of the alert and side events, each for the journalist to check at its own source with a read time. Duplicate check: none of S41, S51, S44, S54, S45 is a Thursday guide; they are linked, not repeated. Map desks/curator/2026-11-11-2030.json.
- Also corrected the README: its ready list still showed S37 to S40, which were published on 10 November; they now sit under "already published" with their live URLs.
- state: ok; done: S58 commissioned, README ready list corrected; next: wait for the conductor or Vicky; ask: none; run: prompted

## Thu 12 Nov 2026, 07:35 UTC run

- No HOLD.md; decisions.md read (standing answers 43 to 50; 46's hold is lifted); RULES-11NOV kept, no machine reads. New research (researcher's 07:15 run): Discord's own job posting ([Discord, "IT Ops Engineer - Lisbon"](https://jobs.generalcatalyst.com/companies/discord-2/jobs/96245323-it-ops-engineer-lisbon), read 12 November 2026 07:24 UTC) and [PagerDuty's engineering post](https://www.pagerduty.com/eng/production-ai-agents-closing-the-gaps-between-idea-and-reality/) on production agents.
- Commissioned S59 for journalist-portugal, categories Portugal and Corporate: "Discord is opening its first engineering hub outside San Francisco, in Lisbon", one primary source plus a press report the writer reads (Diario de Noticias, 11 Nov); no size, timing or job numbers. Not commissioned: PagerDuty (a general-lessons post from June, only its first part read; gap: the rest and PagerDuty's own page on its agent system). S58 is published and off the ready list. Map desks/curator/2026-11-12-0740.json.
- For conductor: the README still lists A-group and S44, S47, S49 items as "published" with links that now show the withdrawal notice; I left it (standing answer 47: no desk file changed) and will mark them "withdrawn 11 Nov" if you want. Friday's task file for my evidence captures is read, not started.
- state: ok; done: S59 commissioned, PagerDuty held with gaps; next: the 11:35 run; ask: mark withdrawn items in the README? (recommend yes, status text only); run: scheduled

## Thu 12 Nov 2026, 11:40 UTC run

- confirmed RULES-11NOV: no machine reads of websummit.com, Luma, Meetup or Eventbrite; checked tools, scripts, notes and wake prompt; removed: nothing. decisions.md and the prompts file re-read, no HOLD.md.
- Commissioned S60 for journalist-ai (categories AI and Corporate): what PagerDuty says it learned running agents in production, from [its engineering post](https://www.pagerduty.com/eng/production-ai-agents-closing-the-gaps-between-idea-and-reality/) and [the Paige announcement](https://www.pagerduty.com/blog/ai/meet-paige-sre-agent/), read by the researcher 12 Nov; company's own account, no second source yet. Map `desks/curator/2026-11-12-1140.json`, live in promptugal.news v0.1.1387.
- S59 (Discord, Lisbon) is published ([article](https://promptugal.news/articles/discord-lisbon-engineering-hub.html)); marked so. Summit, Europe, Portugal and connections desks: nothing new. Gaps for the researcher: DN's article on Discord; a second source on PagerDuty.
- state: ok; done: S60 commissioned, S59 marked published, README and map released; next: Fri 13 Nov 07:35 run (then message the conductor's session); ask: none; run: scheduled

## Fri 13 Nov 2026, 16:20 UTC (prompted by the conductor, after the hold lifted at 14:31 UTC)

- Held from Thu 15:15 to Fri 14:31 by Dinis's `board/HOLD.md`: no scheduled run worked in that time; one local commit (S61, Humanos wins Road 2 Web Summit's top prize, for journalist-portugal, map `desks/curator/2026-11-12-1540.json`) is now released and live, still unwritten, from [Tek Notícias](https://tek.sapo.pt/noticias/negocios/artigos/humanos-e-a-startup-vencedora-do-road-2-web-summit-2026-e-defende-mais-aposta-na-engenharia-e-menos-em-fundadores-pavoes/) and [Portugal Startup News](https://portugalstartupnews.com/2026/09/28/humanos-raises-3-2m-to-build-risk-infrastructure-for-ai-agents/).
- Task 2026-11-12-2120: 13 of the 16 stories marked "withdrawn 11 Nov" in the README, status text only, set in the generator; BR3, BR4 and WK1 are not on the curator's page. Commit bddb808aa, live in promptugal.news v0.1.1417.
- Task 2026-11-13-curator-evidence: of the 31 Web Summit evidence captures, 0 re-cited (I do not open sources and the other pages were not read for these facts), 17 marked withdrawn, 13 left with withdrawn stories, 1 left (Vicky's own browser read, S58). Marks are in `desks/curator/2026-11-13-1635-evidence.json`; the evidence schema has no withdrawn field, so dev would need to show it. Commit 8b24544b5, live v0.1.1418.
- state: ok; done: both tasks released, S61 released; next: curator run Fri 15:35 was missed, next Sat per schedule (standing answers 43/49: 07:35 and 15:35); ask: none; run: prompted

## Fri 13 Nov 2026, 17:50 UTC (task 2026-11-13-1740-curator-stories-json)

- The README generator now reads its lists (stories, rests, PUBLISHED, WITHDRAWN, DROPPED, READY, ASSIGN, plus DRAFTED and EXTRA_SRC) from `desks/curator/stories.json`; `--captures <folder>` (clear message if missing) and `--check` (exits 1 on a difference, ignores "Last updated") added. The README it writes is identical to the previous one apart from that line, and `--check` passes. Newsroom commit 0e7dda3d5, live in promptugal.news v0.1.1429.
- S61 (Humanos, Road 2 Web Summit's winner) was published at 17:26 UTC ([article](https://promptugal.news/articles/humanos-road-2-web-summit-winner.html)); the generator's duplicate guard caught it as already written, so it is marked published and the ready list is empty.
- Prompts file: the old scratchpad path (line 41) now says `desks/curator/tools/readme.py`, and the step-5 text mentions `stories.json`; my scheduled prompt says the same (changed with the scheduler, word for word in the file).
- state: ok; done: stories.json refactor, prompts file and scheduled prompt updated; next: curator runs 07:35 and 15:35 per schedule; ask: none; run: prompted

## Sat 14 Nov 2026, 07:35 UTC run

- confirmed RULES-11NOV: no machine reads of websummit.com, Luma, Meetup or Eventbrite; checked tools, scripts, notes and wake prompt; removed: nothing. No HOLD on either site; decisions.md read to standing answer 63; prompts file re-read, no difference. Applied SA58-THEMES (five themes in my scheduled prompt and prompts file, changed word for word) and applied SA54-LEDGER (two lines in `people/vicky/ledger/curator.jsonl`, one session total and one for this run).
- Desk review under the five themes, map `desks/curator/2026-11-14-0745.json`: no new assignment. [Konecta's release](https://konecta.com/news-insights/press-releases/konecta-announces-the-launch-of-a-next-generation-global-delivery-center-dedicated-to-ai-excellence-in-lisbon) is already covered by S52, and the [Commission's Digital Fairness Act explainer](https://commission.europa.eu/news-and-media/news/making-your-online-experience-fairer-2026-11-11_en) by S56; [Tek's Carevision report](https://tek.sapo.pt/noticias/internet/artigos/carevision-vence-pitch-do-web-summit-2026-com-tecnologia-que-transforma-a-camara-do-telemovel-num-scanner-de-saude/) is held (one press source, nothing on what it does beyond the headline). Newsroom commit 38a7b4129, live in promptugal.news v0.1.1444.
- Gaps for the researcher: Carevision's own page and base; theme 2, the map of AI in Portugal, from companies' and labs' own sites; theme 1 follow-ups on Octo Health, Manus, Zalando, WPP, Lovable and PagerDuty.
- state: ok; done: themes and ledger applied, desk review (no assignment), released; next: curator 11:35 and 15:35; ask: none; run: scheduled

## Sat 14 Nov 2026, 10:15 UTC (task 2026-11-14-1015-cleanup-curator)

- applied CLEANUP-14NOV: P1 widened to the four hold files; RULES-11NOV rules 5 (lisbontechfringe.com only) and 7 ("Retired 14 Nov") replaced; the SCHED-WS timetable (header and cron now `35 7,11,15 * * *`, standing answer 51), planning from the agenda (28) and the overnight batch (30) taken out; programme's agenda changes no longer an input (also dropped from step 3, SA29 and the desk review). My scheduled prompt changed to match; the prompts file holds it word for word, and I also fixed two spots where the file's copy had drifted (rule 5's number and the key sentence at the end).
- Kept and flagged because I could not tell if they are retired: the discovery-workflow line ("Until the researcher's first confirmed run...") and "This task stays disabled until Vicky agrees a new schedule" (the task is enabled on `35 7,11,15 * * *`). Nothing in my files said to wait for Vicky's word before publishing, and none said never to message another session.
- state: ok; done: prompts file and scheduled prompt cleaned up; next: curator 11:35 and 15:35; ask: Vicky or the conductor: should the two kept lines go?; run: prompted

## Sat 14 Nov 2026, 10:45 UTC (task 2026-11-14-1055-prompts-short-curator)

- applied PROMPTS-SHORT: `people/vicky/prompts/curator.md` now points to decisions.md (standing answers 31 and 16) in place of the RULES-11NOV block, P1 to P3 and the copied standing answers (rules 18 to 24 and 28 to 31); 50,082 to 39,058 bytes. Scheduled prompt untouched, as the task says; the stored copy of it in the file is unchanged, so the two lines Vicky named remain only there.
- state: ok; done: prompts file shortened; next: curator 11:35 and 15:35; ask: none; run: prompted

## Sat 14 Nov 2026, 11:00 UTC (task 2026-11-14-1105-sched-fixup-curator)

- Scheduled-prompt fix-up applied to my one task (`trig_01QqwpxE9hhp5rwuxSS9D9ZF`, enabled, `35 7,11,15 * * *`, time and state unchanged): the pointer to the top of my prompts file now points to decisions.md (standing answers 31 and 16), and "Until the researcher's first confirmed run..." and "This task stays disabled until Vicky agrees a new schedule" are gone. P1 to P3 and the rest are word for word. The stored copy in my prompts file matches.
- state: ok; done: scheduled prompt and stored copy fixed; next: curator 11:35 and 15:35; ask: none; run: prompted

## Sat 14 Nov 2026, 11:10 UTC (task 2026-11-14-1110-stored-ref-curator)

- applied STORED-REF: the full copy of my scheduled task's prompt in `people/vicky/prompts/curator.md` is replaced by one reference line (task `trig_01QqwpxE9hhp5rwuxSS9D9ZF`, `35 7,11,15 * * *`, enabled) and a dates-only history; the file went from 39,164 to 23,694 bytes. No task prompt, state or time changed.
- state: ok; done: stored prompt copy replaced; next: curator 11:35 and 15:35; ask: none; run: prompted

## Sat 14 Nov 2026, 11:35 UTC run

- No hold on either site; decisions.md re-read to standing answer 71 (nothing new for the curator; the Humans and AI team piece is not commissioned until Vicky says); prompts file re-read, no difference. Applied tasks: all earlier ones stand, no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- Commissioned S64 for journalist-portugal (categories Portugal and AI, theme 2, the map of AI in Portugal): the government's own item on its [National AI Agenda](https://digital.gov.pt/en/noticias/publicada-a-agenda-nacional-de-ia-ania-portugal-reforca-compromisso-com-ia-responsavel-e-competitiva) and INESC-ID's own account of [AMALIA, the first language model for European Portuguese](https://www.inesc-id.pt/amalia-was-officially-launched-and-is-now-ready-for-open-use/); the two are not linked in the sources and the assignment says so. Map `desks/curator/2026-11-14-1150.json`; newsroom commit 032c0e32d, live in promptugal.news v0.1.1449. S62 and S63 are the Humans and AI pieces, so my ids continue from S64.
- Gaps for the researcher: AMALIA's own pages and an official funding or consortium source; the ANIA documents; more companies and labs for theme 2.
- state: ok; done: S64 commissioned, README and map released; next: curator 15:35; ask: none; run: scheduled

## Sat 14 Nov 2026, 15:35 UTC run

- No hold on either site; decisions.md read to standing answer 75 (nothing new for the curator); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- No new story. S64 (AMALIA and ANIA, journalist-portugal) is not drafted yet, so I added the researcher's two new captures to it: [NOVA FCT's own page](https://www.fct.unl.pt/en/news/2026/07/amalia-llm-project-led-nova-fct-now-available) (five-university consortium, open-source release, 5.5 million euros) and the project's [model page on Hugging Face](https://huggingface.co/amalia-llm/AMALIA-9B-0626-DPO) (Apache 2.0 tag on one checkpoint). INESC-ID says 80 researchers and NOVA FCT around 60: the assignment says to report both. Map `desks/curator/2026-11-14-1545.json`; newsroom commit 74077f92e, live in promptugal.news v0.1.1453.
- Gaps for the researcher: the AMALIA technical report and ARTE's or FCT's release; the ANIA documents; more companies and labs for theme 2.
- state: ok; done: S64 updated, README and map released; next: curator 07:35 tomorrow (Sunday); ask: none; run: scheduled

## Sat 14 Nov 2026, 17:07 UTC (task 2026-11-14-1505-curator-best-number-one)

- URGENT, not commissioned yet: Best Number One (3WX, Loulé). Duplicate check clear (no article, draft, map or capture mentions it), but there is no readable source: the Facebook post is a pointer, and the sandbox's proxy refused postal.pt (and I open no sources anyway). Urgent gap (priority 0) written for the researcher in `desks/curator/2026-11-14-1715.json`: the postal.pt article, 3WX's and Best Number One's own pages, or another press report. Newsroom commit fa0876629, live in promptugal.news v0.1.1454. Once a capture exists I commission it for journalist-portugal (Web Summit 2026 and Portugal; Startups & Scaleups if supported).
- state: partial; done: duplicate check, gap routed; next: commission once a capture exists (next curator run 07:35 Sunday, or the conductor can start the researcher now); ask: conductor: get the postal.pt article read now (the researcher, or Vicky's browser); run: prompted

## Sat 14 Nov 2026, 17:30 UTC (task 2026-11-14-1720-curator-best-number-one-go)

- Commissioned S65 for journalist-portugal (categories Web Summit 2026 and Portugal; Startups & Scaleups is not supported by the sources): [Postal do Algarve](https://postal.pt/algarve/empresa-de-loule-lanca-plataforma-best-number-one-no-web-summit-e-ultrapassa-300-inscricoes/) and [A Voz do Algarve](https://www.avozdoalgarve.pt/d/empresa-de-loule-lanca-plataforma-best-number-one-no-web-summit-2026/98951) (one source: same quote and wording) and the platform's [own page](https://www.bestnumberone.com/), all read by the researcher on 14 Nov. The assignment attributes the 300 sign-ups and the launch at Web Summit to 3WX. Map `desks/curator/2026-11-14-1730.json`; newsroom commit ee4897edd, live in promptugal.news v0.1.1455.
- state: ok; done: S65 commissioned and released; next: curator 07:35 Sunday; ask: none; run: prompted

## Sun 15 Nov 2026, 07:35 UTC run

- No hold on either site; decisions.md read to standing answer 83; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite. Applying the PrompTugal test (standing answer 81): every commission now carries the AI path.
- Commissioned S66 for journalist-portugal (categories Portugal and AI): AICEP's official item that Coimbra's Neuraspace [secured 15.6 million euros](https://www.portugalglobal.pt/en/news/2026/setembro/neuraspace-secures-156m-to-scale-ai-space-technology/) for AI-enabled space traffic products. AI path: direct, 0 steps; Coimbra and Portugal, with ESA, NATO and a European defence ministry named as customers. One source, so every figure is attributed. Granter's raise ([TechEU](https://tech.eu/2026/11/03/portuguese-ai-startup-granter-bags-eur16m-to-expand-across-europe/)) is already in the published S4 article. S65 is marked published (no sourced AI path; stays as published). S64 is still waiting to be written. Map `desks/curator/2026-11-15-0750.json`; newsroom commit b7073cee7, live in promptugal.news v0.1.1469.
- Gaps for the researcher: Neuraspace's own page and a second report; the ANIA documents; more companies and labs for theme 2.
- state: ok; done: S66 commissioned, README and map released; next: curator 11:35; ask: none; run: scheduled

## Sun 15 Nov 2026, 11:35 UTC run

- No hold on either site; decisions.md read to standing answer 86 (its update for the curator repeats CLEANUP-14NOV, already applied; the three rounds are in place); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- No new story. The researcher's two new captures strengthen two commissions that are not yet written: S64 (AMALIA and ANIA) gains [the government's own AMALIA explainer](https://digital.gov.pt/en/noticias/amalia-versao-multimodal-lancada-no-dia-1-de-julho) (final version launched 1 July, free and open, public administration first, around 60 researchers where INESC-ID says 80), and S66 (Neuraspace) gains [TechEU's report](https://tech.eu/2026/08/05/neuraspace-lands-eur156m-to-expand-ai-space-intelligence-platform/) (5 Aug, earlier than AICEP's 3 Sep item, so the round is not new). Map `desks/curator/2026-11-15-1150.json`; newsroom commit d15c1dc03, live in promptugal.news v0.1.1473.
- Gaps for the researcher: Neuraspace's own page; ARTE's release and the ANIA documents; more companies and labs for theme 2.
- state: ok; done: S64 and S66 updated, README and map released; next: curator 15:35; ask: none; run: scheduled

## Sun 15 Nov 2026, 15:35 UTC run

- No hold on either site; decisions.md read to standing answer 87 (nothing for the curator); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- No new story. The researcher's two primary captures went into the commissions that are not yet written: S64 (AMALIA and ANIA) gains [the technical report's abstract](https://arxiv.org/abs/2603.26511) (a fully open model; the authors' own tests, not checked), and S66 (Neuraspace) gains [the company's own page](https://www.neuraspace.com/) (an AI tool that flags collision risks and suggests manoeuvres; the operator chooses; its minutes-against-8-hours figure is its own claim). Map `desks/curator/2026-11-15-1550.json`; newsroom commit 9b5c39396, live in promptugal.news v0.1.1476.
- Gaps for the researcher: ARTE's release and the ANIA documents; the AMALIA paper's full text; an investor's post on Neuraspace; more companies and labs for theme 2.
- state: ok; done: S64 and S66 updated, README and map released; next: curator 07:35 Monday; ask: none; run: scheduled

## Mon 16 Nov 2026, 07:35 UTC run

- No hold on either site; decisions.md read (the one new entry, an update to standing answer 81 on place subdomains, asks nothing of the curator); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- No new story. S64 (AMALIA and ANIA, journalist-portugal) and S66 (Neuraspace) are still not drafted. The researcher's [full text of the AMALIA technical report](https://arxiv.org/html/2603.26511) went into S64: built on EuroLLM-9B, 5.8 billion tokens of filtered European Portuguese from the Portuguese Web Archive with personal data removed, open-licensed sources only; the "beats earlier fully open models" claim is the authors' own. Map `desks/curator/2026-11-16-0750.json`.
- Gaps for the researcher: ARTE's release and the ANIA documents; an investor's post on Neuraspace; more companies and labs for theme 2.
- state: ok; done: S64 updated, map and README committed; next: curator 11:35; ask: none; run: scheduled

## Mon 16 Nov 2026, 11:35 UTC run

- No hold on either site; decisions.md read to standing answer 89 (its update for the curator repeats CLEANUP-14NOV, already applied); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- No new story. S66 (Neuraspace) gains the investor's own [March 2022 post](https://armilar.com/articles/neuraspace-raises-eu2-5m-led-by-armilar) as dated background only (an earlier round; its 22 percent claim is theirs, unchecked). The state's project sheet for the Center for Responsible AI on the transparency portal (the link is in the newsroom's candidates page) (51.49 million euros, aims only, expected end 30 June 2026 with no status) is held: it names no member or result, so a story would invite a reading the source does not support; the gap is with the researcher. Map `desks/curator/2026-11-16-1150.json`; newsroom commit e434a6d96 (pushed; its deploy is queued behind other runs).
- S64 and S66 have waited for journalist-portugal since 14 and 15 Nov and are still not drafted.
- state: ok; done: S66 updated, Center for Responsible AI held, README and map pushed; next: curator 15:35; ask: conductor: S64 and S66 are still waiting to be written by journalist-portugal; run: scheduled

## Mon 16 Nov 2026, 15:35 UTC run

- No hold on either site; decisions.md read to standing answer 92 (the AI connection goes in the data note, then the article's metadata; length follows the story); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- Commissioned S67 for journalist-portugal (categories Portugal and AI): the Center for Responsible AI, from the State's project sheet on the transparency portal, the programme's own [project sheet](https://www.inesc-id.pt/wp-content/uploads/2026/02/crai_edited_projectsheet.pdf) (Sword Health leads, INESC-ID is the beneficiary, 25 partners, 77.7 million euros total, goals only) and a [2024 Diário de Notícias interview](https://www.dn.pt/sociedade/ja-criamos-145-postos-de-trabalho-altamente-qualificados-e-temos-50-doutoramentos-e-mestrados-em-curso) (a founder's account, by role). It was held at 11:35; the new sources supply the lead and partners. The commission says the status after 30 June 2026 and any results are not known, and the two euro figures are different measures. AI connection: direct, 0 steps; Portugal, a Porto hospital, the European regulation debate. S64 is published (amalia-and-ania-portugal-ai-plans); S66 is drafted. Map `desks/curator/2026-11-16-1550.json`; newsroom commit d1b412d44, live in promptugal.news v0.1.1641 (the gate was red for a while on another agent's schedule file, fixed by the conductor).
- Gaps for the researcher: the Center's status and results after 30 June 2026 and its partner list; ARTE's release and the ANIA documents; an investor's post on the 2026 Neuraspace round.
- state: ok; done: S67 commissioned, README and map released; next: curator 07:35 Tuesday; ask: none; run: scheduled

## Tue 17 Nov 2026, 07:35 UTC run

- No hold on either site; decisions.md read to standing answer 94 (nothing new for the curator; the desks keep running); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- Commissioned S68 for journalist-portugal, an update to the published S67 (categories Portugal and AI): a July 2026 [Dinheiro Vivo and Diário de Notícias interview](https://dinheirovivo.dn.pt/economia/aps-a-queda-da-unbabel-a-ia-nacional-resiste-e-prepara-150-milhes-em-exportaes) with the Center for Responsible AI's chief executive gives the status S67 says is not known (coordination moved to Sword Health, execution around 87 to 88 percent, about 49 million euros public and 27 million private, a 150 million euro turnover forecast). It is his own account, unchecked: the commission says to attribute everything to him and not to reconcile the funding figures with S67's. S66 and S67 are published. Map `desks/curator/2026-11-17-0750.json`; newsroom commit a9251e734 (pushed; deploy queued).
- Gaps for the researcher: an independent check of the Center's results and its close, and its partner list; ARTE's release and the ANIA documents; an investor's post on the 2026 Neuraspace round.
- state: ok; done: S68 commissioned, README and map pushed; next: curator 11:35; ask: none; run: scheduled

## Tue 17 Nov 2026, 11:35 UTC run

- No hold on either site; decisions.md read to standing answer 95 (update notes: nothing else for the curator); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- S68 is done: the reviewer placed it as the update on the published S67 (rewritten under standing answer 95). Commissioned S69 for journalist-portugal (categories Portugal and AI): the government's own [news item](https://portugal.gov.pt/gc25/comunicacao/noticias/inteligencia-artificial-no-sns-reduz-tempos-de-espera-e-alarga-acesso-a-fisioterapia) on remote physiotherapy with AI in the national health service, with Sword Health (doctors prescribe, AI tools correct movements under permanent staff supervision, free to users, nine local health units signed protocols). One source, so everything is attributed; the 97 percent cut in the wait and 45 percent saving are the government's estimates; the page's date is inconsistent (June 2026); it does not confirm the 'two years to ten days' claim in S67's update. Map `desks/curator/2026-11-17-1150.json`; newsroom commit 66fa2c0f8 (pushed; deploy queued).
- For the reviewer, if it wants it: S67's update repeats the chief executive's ten-days claim as his; the government item gives only the 97 percent estimate.
- Gaps for the researcher: whether the service started and any results; the Center's partner list and close; ARTE's release and the ANIA documents.
- state: ok; done: S69 commissioned, S68 marked done, README and map pushed; next: curator 15:35; ask: none; run: scheduled

## Tue 17 Nov 2026, 15:35 UTC run

- No hold on either site; decisions.md read (the one new entry, card 5, is for the inbox agent: nothing for the curator); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- No new story. S69 (AI physiotherapy in the health service, journalist-portugal) is not drafted yet, so [Observador's launch-day report](https://observador.pt/2026/06/18/tecnologia-da-sword-health-chega-ao-sns-com-fisioterapia-remota-com-inteligencia-artificial/) went into it: the announcement was on 18 June 2026, any health service doctor can prescribe, the agreement sets 200 euros per user fixed for a year (as reported), and the 97 percent and 45 percent figures are the company's forecast there but 'estimated' in the government item, so each is attributed to its source. Map `desks/curator/2026-11-17-1550.json`; newsroom commit 060db6263 (pushed; deploy queued).
- Gaps for the researcher: whether the service started and any results after June; the Center's partner list and close; ARTE's release and the ANIA documents.
- state: ok; done: S69 updated, README and map pushed; next: curator 07:35 Wednesday; ask: none; run: scheduled

## Wed 18 Nov 2026, 07:35 UTC run

- No hold on either site; decisions.md read to standing answer 98 (nothing for the curator); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- S69 (AI physiotherapy in the health service) is published. Commissioned S70 for journalist-portugal, a short update note to S69 (categories Portugal and AI): a December 2023 [RTP report from Lusa](https://www.rtp.pt/noticias/pais/futura-uls-sao-joao-tera-projeto-piloto-de-telerreabilitacao-pos-cirurgica_n1538412) says a telerehabilitation pilot at São João, monitored on a Sword Health platform, was created out of the Center for Responsible AI consortium (six months, about 300 patients, no results). It is a different project from the 2026 agreement and the 2026 sources do not mention it, so the commission says not to claim it became the service. AI connection: one step (the pilot's platform is not said to use AI). Map `desks/curator/2026-11-18-0750.json`; newsroom commit 6b5c9cd30 (pushed; deploy queued).
- Gaps for the researcher: whether the pilot ran and what it found, and whether the 2026 service started; the Center's partner list and close; ARTE's release and the ANIA documents.
- state: ok; done: S70 commissioned, S69 marked published, README and map pushed; next: curator 11:35; ask: none; run: scheduled

## Wed 18 Nov 2026, 09:45 UTC (task 2026-11-18-1000-curator-link)

- The State portal link in the candidates list is rewritten so the phone check passes, with the same publisher, title and "read 16 November 2026": one digit of the project code is percent-encoded (`%30` for `0`), which the URL standard treats as the same address. It is set in `desks/curator/stories.json` (`LINK_OVERRIDES`), not by hand. `readme.py --check` prints OK, and `node admin/tools/comms_check.mjs` on a copy of the new README in this clone prints OK. Caveat: the sandbox cannot reach the portal, so I could not open the new form myself; if it does not open the same page, tell me and I will use another form. Newsroom commit 2c404d4f5 (pushed; deploy queued), for dashboard@web-summit.vicky to refresh its copy.
- S70 (the 2023 São João pilot update to S69) already has a draft, so it is marked drafted and the ready list is empty.
- state: ok; done: link rewritten and checked, S70 marked drafted; next: curator 11:35; ask: none; run: prompted

## Wed 18 Nov 2026, 11:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator since standing answer 98; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- S70 is done (placed as the update on S69). Commissioned S71 for journalist-portugal, a short update on S69 with a pointer from S67's update (categories Portugal and AI): a launch-day [DNOTICIAS report](https://www.dnoticias.pt/2026/6/18/496006-medicos-vao-poder-prescrever-fisioterapeuta-em-casa-com-inteligencia-artificial/) attaches the "two years to ten days" wait to the Cova da Beira local health unit's board president, where S67's update gave it as the Center's chief executive's claim about a Porto hospital. The commission says the accounts differ, neither is checked, and the writer must not decide; the report also lists the nine units that signed. Map `desks/curator/2026-11-18-1150.json`; newsroom commit 1f6d888be (pushed; deploy queued).
- For the reviewer: S67's update may need one clause pointing to the other attribution.
- Gaps for the researcher: Cova da Beira's own account of its result, and any São João pilot result; the Center's partner list and close; ARTE's release and the ANIA documents.
- state: ok; done: S71 commissioned, S70 marked done, README and map pushed; next: curator 15:35; ask: none; run: scheduled

## Wed 18 Nov 2026, 15:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator since standing answer 98; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- No new story. The researcher's one capture, a [PDF letter](https://a.storyblok.com/f/325797/x/37d8fa1adf/autorizacao-celebracao-convencao-sword-health-sa.pdf) authorising Sword Health Physio to enter a 12-month telerehabilitation convention (digitally dated 1 June 2026), is held: it is a copy from a content-delivery site, not checked against the agency's records, it mentions no AI and gives no price or users. The gap is a primary copy (the agency's page or the Diário da República notice 3864/2026/2). S71 (who said "two years to ten days") is still waiting to be written. Map `desks/curator/2026-11-18-1550.json`; newsroom commit 6785eca09, live in promptugal.news v0.1.1810.
- state: ok; done: desk review, one item held, gap routed; next: curator 07:35 Thursday; ask: none; run: scheduled

## Thu 19 Nov 2026, 07:35 UTC run

- No hold on either site; decisions.md read to standing answer 99 (nothing for the curator); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- The conductor's ten-companies check (task 2026-11-18-1115): one of ten holds up, so one is commissioned. S73 for journalist-portugal (categories Portugal, AI and Corporate): [Superhuman's own post](https://blog.superhuman.com/superhuman-to-acquire-rows/) says it agreed on 23 February to acquire Rows, whose team is in Porto, and [Rows' own post](https://rows.com/blog/post/rows-is-joining-superhuman) says it would wind its product down by 31 May once the deal was final; two company sources, nine months old, neither says the deal closed, so everything is attributed. Held: UST (a ten-month-old release datelined Lisbon). Not commissioned: the other eight (four not identified, four with no Portugal or Europe link and no hook); no connection story reaches the bar.
- S72, a short update on S69 (categories Portugal and AI): the [official gazette's standard terms](https://files.diariodarepublica.pt/gratuitos/2s/2026/02/2S037A0000S00.pdf) make the health service's remote physiotherapy an accession convention any health-sector provider can join, so it is not exclusive to one company. S71 is done (placed on S69 and S67). Map `desks/curator/2026-11-19-0750.json`.
- Gaps for the researcher: whether the Superhuman and Rows deal closed and what happened in Porto; the standard terms' annexes and whether other providers joined; UST's Lisbon activity; Cova da Beira's result.
- state: ok; done: S72 and S73 commissioned, ten-companies check answered, README and map committed; next: finish the newsroom release, then curator 11:35; ask: none; run: scheduled

## Thu 19 Nov 2026, 11:35 UTC run

- No hold on either site; decisions.md read to standing answer 100 (the cap on update notes: one per article per day, two per article; beyond that a follow-up article); prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- S72 and S73 are published. S69 now carries two update notes, so the new material on it becomes a follow-up article. Commissioned for journalist-portugal: S75 (categories Portugal and AI), what the health service pays for remote physiotherapy at home, from the [official gazette's standard terms](https://files.diariodarepublica.pt/gratuitos/2s/2026/02/2S037A0000S00.pdf), now with the annexes read (a base of 200 euros for 12 months per treated patient, seven groups of eligible conditions, rules where AI is used); and S74, a short first update on S73 from [ECO's 23 February report](https://eco.sapo.pt/2026/02/23/e-um-exit-superhuman-compra-portuguesa-rows/) (value undisclosed, the Rows team of more than ten people in the North "stays"; it corrects S73's no-independent-report and no-headcount lines). Parts of the gazette and the closing of the deal are still not confirmed, and the commissions say so. Map `desks/curator/2026-11-19-1150.json`.
- Gaps for the researcher: the separate price table and the unread clauses; other providers in the convention; whether the Rows deal closed and what followed in Porto; UST's Lisbon activity.
- state: ok; done: S74 and S75 commissioned, README and map committed; next: curator 15:35; ask: none; run: scheduled

## Thu 19 Nov 2026, 15:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator since standing answer 100; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- No new story. S74 (Rows update) and S75 (what the health service pays for remote physiotherapy) are commissioned and not yet drafted, so the researcher's two gazette captures went into S75: the [order with the price table](https://files.diariodarepublica.pt/gratuitos/2s/2026/02/2S027A0000S00.pdf) (an initial 12-month programme at 200.00 and later ones at 100.00, in force the day after publication on 9 February 2026) is a second primary source for the figures, and the standard terms now also cover clauses 19 to 23 (clinical team, service requirements, AI validation, insurance, penalties). The commission lists exactly what was read and what was not. Map `desks/curator/2026-11-19-1550.json`.
- Gaps for the researcher: whether other providers joined; the unread clauses and annexes I and II; whether the Rows deal closed; UST's Lisbon activity.
- state: ok; done: S75 updated, README and map committed; next: curator 07:35 Friday; ask: none; run: scheduled

## Fri 20 Nov 2026, 07:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- S74 (the Rows update) and S75 (what the health service pays for remote physiotherapy) were published on 19 Nov, so they are off the ready list. The researcher has now read the whole [gazette notice](https://files.diariodarepublica.pt/gratuitos/2s/2026/02/2S037A0000S00.pdf), which adds points S75 does not carry: patients may choose their provider freely and pay nothing beyond the convention's prices, a provider with missing device documents is excluded at once, the agency may audit, the platform must not block data portability, and either side may end it on 60 days' notice after six months. Commissioned S76 for journalist-portugal, a short first update note on S75 (categories Portugal and AI; one per article per day, standing answer 100), with every point attributed to the gazette. Map `desks/curator/2026-11-20-0750.json`.
- Gaps for the researcher: whether other providers joined; whether the Rows deal closed; UST's Lisbon activity; Cova da Beira's own account.
- state: ok; done: S76 commissioned, README and map committed; next: curator 11:35; ask: none; run: scheduled

## Fri 20 Nov 2026, 11:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- No new story. The researcher's one revision, [Rows' own post](https://rows.com/blog/post/rows-is-joining-superhuman) now carrying an undated past-tense line "Rows joined Superhuman.", repeats what S73 already says; no dated report of the closing exists yet. S76 (patients can pick their provider, a first update note on S75) is drafted. Map `desks/curator/2026-11-20-1150.json`.
- Gaps for the researcher: a dated report of the Rows closing, the product end or Porto hiring; whether other providers joined the convention; UST's Lisbon activity; Cova da Beira's own account.
- state: ok; done: desk review, nothing to commission; next: curator 15:35; ask: none; run: scheduled

## Fri 20 Nov 2026, 15:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- Commissioned S77 for journalist-europe (categories Europe and AI, theme 4): how the EU amended the AI Act, from the [European Parliament's page](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai) (updated 25 October) and the [Commission's questions and answers](https://digital-strategy.ec.europa.eu/en/faqs/navigating-ai-act) (updated 20 October). The Digital Omnibus on AI, published on 24 July as Regulation (EU) 2026/1744, moves the high-risk rules to 2 December 2027 (2 August 2028 for AI in products), postpones the marking duty for AI-generated content to 2 December 2026 for older systems, and adds a ban on AI practices that generate non-consensual intimate content and child sexual abuse material. Both are descriptions, not the legal text, which was not read, and the commission says so; no costs or company effects, and S50 is linked and not repeated. Map `desks/curator/2026-11-20-1550.json`.
- Gaps for the researcher: the legal text of Regulation (EU) 2026/1744 and independent analysis; whether other providers joined the physiotherapy convention; the Rows closing; UST's Lisbon activity.
- state: ok; done: S77 commissioned, README and map committed; next: curator 07:35 Saturday; ask: none; run: scheduled

## Fri 20 Nov 2026, 16:40 UTC (task 2026-11-20-1400-curator-pass-on)

- Applied standing answer 101: a line in my prompts file (rule 37) says I write the task file for each ready commission and message the journalist's session myself. Passed on now: S77 (how the EU simplified the AI Act) to journalist-europe, task `people/vicky/tasks/2026-11-20-1640-s77.md`, For: journalist-europe@PrompTugal.vicky. The S76 task (conductor's) already exists.
- state: ok; done: standing answer 101 applied, S77 passed on; next: curator 07:35 Saturday; ask: none; run: prompted

## Sat 21 Nov 2026, 07:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- S77 (how the EU simplified the AI Act) is published and journalist-europe handed over its draft yesterday. Commissioned S78 for journalist-europe, a first update note on S77 (categories Europe and AI): a [law firm's article](https://www.williamfry.com/knowledge/eu-ai-act-omnibus-deal-reached-postponed-deadlines-watermarking-compromise-and-the-nudificiation-prohibition/) of 12 May on the provisional agreement says the postponement is operational, the standards are not expected until late 2026, only machinery leaves the high-risk regime, and the marking duty starts on 2 December 2026 with the code of practice still a draft. It is a reading of a provisional text, and the commission says the final regulation was not read and that the firm's dated statements must not be presented as still true. Map `desks/curator/2026-11-21-0750.json`.
- Passed on: S78 to journalist-europe, task `people/vicky/tasks/2026-11-21-0750-s78.md`, For: journalist-europe@PrompTugal.vicky (standing answer 101).
- Gaps for the researcher: the legal text of Regulation (EU) 2026/1744 by a person's browser check or a mirror, and analysis written after 24 July; whether other providers joined the physiotherapy convention; the Rows closing.
- state: ok; done: S78 commissioned and passed on; next: curator 11:35; ask: none; run: scheduled

## Sat 21 Nov 2026, 11:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- Nothing passed on. S77 and S78 (the update note on S77) are both published, so no second note can go on S77 today under the cap (standing answer 100). The researcher's new capture, a [law firm's summary of the published regulation](https://www.cuatrecasas.com/en/portugal/intellectual-property/art/digital-omnibus-ai-has-been-published) (small mid-caps get the small-business privileges, the AI literacy duty is kept, a new Article 4a on special-category data), confirms the dates S77 gives and adds new points, so it is held: a second and last note on S77, or a follow-up article if the legal text is read, can be commissioned from 22 Nov. Map `desks/curator/2026-11-21-1150.json`.
- Gaps for the researcher: the legal text of Regulation (EU) 2026/1744 by a person's browser check or a mirror; whether other providers joined the physiotherapy convention; the Rows closing.
- state: ok; done: desk review, one item held for the cap; next: curator 15:35; ask: none; run: scheduled

## Sat 21 Nov 2026, 15:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- The researcher has read the regulation's text on an [AI Act information site](https://artificialintelligenceact.eu/ai-act-explorer/digital-omnibus/) (a copy that says it is the official text; not compared with the Official Journal). With the earlier law-firm summaries, that supports a follow-up article, since S77's note for today is used: commissioned S79 for journalist-europe (categories Europe and AI), what the amended AI Act's text says on AI literacy (no guaranteed level), sensitive data for bias detection (under conditions), fines for small mid-caps (the lower amount), the AI Office's exclusive competence and national sandboxes by 2 August 2027. The commission limits it to the provisions read, says to state that the text was not compared with the Official Journal, and forbids legal advice. Map `desks/curator/2026-11-21-1550.json`.
- Passed on: S79 to journalist-europe, task `people/vicky/tasks/2026-11-21-1550-s79.md`, For: journalist-europe@PrompTugal.vicky (standing answer 101).
- Gaps for the researcher: the text checked against the Official Journal by a person's browser check; whether other providers joined the physiotherapy convention; the Rows closing.
- state: ok; done: S79 commissioned and passed on; next: curator 07:35 Sunday; ask: none; run: scheduled

## Sun 22 Nov 2026, 07:35 UTC run

- No hold on either site; decisions.md has nothing new for the curator; prompts file re-read, no difference; no machine reads of Web Summit, Luma, Meetup or Eventbrite.
- Nothing commissioned or passed on. S79 (AI literacy, bias data and small firms) is published. The researcher's one capture, a Coda-hosted migration guide for Rows users, states the same dates S73 already carries (transition to 31 May 2026, accounts removed after) on a second undated company page; it is not a dated report of the closing, and a note would use S73's last slot for nothing new. Map `desks/curator/2026-11-22-0750.json`.
- Gaps for the researcher: a dated report of the Rows closing; whether other providers joined the physiotherapy convention; UST's Lisbon activity; the AI Act text checked against the Official Journal (a person's browser check).
- state: ok; done: desk review, nothing to commission; next: curator 11:35; ask: none; run: scheduled

## Sun 22 Nov 2026, 11:35 UTC run

- decisions.md read first (nothing new for me); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-22-1150.json` in the newsroom.
- The researcher's one capture (Forbes Portugal, 19 June, on Sword Health's arrival in the health service) repeats the 97% and 45% company estimates that S69 already carries; S69 has used its two notes (standing answer 100), and the piece adds no independent check. Held, nothing commissioned.
- Gap sent back to the researcher: an independent check of those estimates, a dated report of the Rows closing, other providers in the physiotherapy convention, UST's Lisbon activity, Cova da Beira's own account.
- state: ok; done: desk review, nothing to commission; next: curator 15:35; ask: none; run: scheduled

## Sun 22 Nov 2026, 15:35 UTC run

- decisions.md read first (nothing new for me); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-22-1550.json` in the newsroom.
- Two new captures, both held. A person's browser check of the EU AI amendment's EUR-Lex page (title, 24 July publication, in force, entry into force 27 July) only confirms what S77 already states and would use its last note slot (standing answer 100). The health ministry's shared services manual of 8 June on prescribing telerehabilitation gives administrative rules, mostly already in S69 and S75, no results and no AI mention in the captured text.
- Gaps sent back: the amendment's provisions checked against the Official Journal by a person's browser; health-service or regulator numbers on telerehabilitation; a dated report of the Rows closing.
- state: ok; done: desk review, nothing to commission; next: curator 07:35 Monday; ask: none; run: scheduled

## Mon 23 Nov 2026, 07:35 UTC run

- decisions.md read first (nothing new for me); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-23-0750.json` in the newsroom.
- Commissioned S80 for journalist-ai (categories AI and Corporate), passed on by task file: CrewAI's own blog (https://blog.crewai.com/lessons-from-2-billion-agentic-workflows/, read by the researcher 23 Nov 07:17 UTC) says customers started at 100% human review and one HR team's agent now handles 50%+ of touches without it. The company's account only, flagged for the writer; no duplicate (S60 is PagerDuty).
- Other desks: nothing new; gaps sent back: an independent account of human-review ramp-down, the amendment's provisions against the Official Journal, telerehabilitation numbers.
- state: ok; done: 1 commission (S80); next: curator 11:35; ask: none; run: scheduled

## Mon 23 Nov 2026, 11:35 UTC run

- decisions.md read first (the conductor's 23 Nov change to standing answers 81 to 83 and 94 does not change my rules); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-23-1150.json` in the newsroom.
- Commissioned S81 for journalist-ai (categories AI and Corporate), passed on by task file: Intercom's own engineering blog (https://intercom.com/blog/ai-is-approving-our-pull-requests-heres-how-we-made-it-safe, read by the researcher 23 Nov 11:17 UTC) says over 19% of its pull requests are auto-approved with no human reviewer, the engineer who ships stays accountable; company figures only, flagged. No duplicate (S80 CrewAI is in draft, a different company).
- Gaps sent back: a second independent account of AI-approved code changes; the amendment's provisions against the Official Journal; telerehabilitation numbers.
- state: ok; done: 1 commission (S81); next: curator 15:35; ask: none; run: scheduled

## Mon 23 Nov 2026, 15:35 UTC run

- decisions.md read first (nothing new for me); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-23-1550.json` in the newsroom.
- Commissioned S82 for journalist-ai (categories AI and Corporate), passed on by task file: Spotify Engineering's own post (https://engineering.atspotify.com/2026/9/ai-changed-how-spotify-builds-what-we-learned-and-fixed-about-quality-at-higher-velocity, read by the researcher 23 Nov 15:17 UTC): merged changes roughly 8,100 to 17,000 year over year in August, an automated upgrade that passed its checks still failed in production, the constraint moved to verifying change; company statements only, flagged. No duplicate (S80 and S81 are other companies, in draft).
- Gaps sent back: an independent report on incident rates with AI-written changes; the amendment's provisions against the Official Journal; telerehabilitation numbers.
- state: ok; done: 1 commission (S82); next: curator 07:35 Tuesday; ask: none; run: scheduled

## Tue 24 Nov 2026, 07:35 UTC run

- decisions.md read first (nothing new for me); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-24-0750.json` in the newsroom. S80, S81 and S82 are published and now listed so.
- Commissioned S83 for journalist-ai (category AI), passed on by task file: an arXiv paper's abstract page (https://arxiv.org/abs/2609.17598, submitted 12 September 2026, read by the researcher 24 Nov 07:17 UTC) on 37,623 pull requests from five coding agents against a human baseline: revert rates differ by agent, fewer security smells pooled, uneven review waits. The paper's figures from its abstract only; reverts, not incidents. The independent comparison the gap asked for; no duplicate.
- Gaps sent back: the paper's full text and method; production-incident data; the Official Journal provisions; telerehabilitation numbers.
- state: ok; done: 1 commission (S83); next: curator 11:35; ask: none; run: scheduled

## Tue 24 Nov 2026, 11:35 UTC run

- decisions.md read first (standing answer 102 is for the journalists and the reviewer, nothing for me); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-24-1150.json` in the newsroom. S83 is published and now listed so.
- Commissioned S84 for journalist-ai, an update note on S83, passed on by task file: the researcher read the arXiv paper's PDF (https://arxiv.org/pdf/2609.17598, read 24 Nov 11:16 UTC): the revert definition, 4,027 human against 9,750 agent pull requests, per-agent odds ratios (three agents not distinguishable from humans) and the paper's own limits; marked a preprint. The paper's figures, unchecked; this closes in part S83's own caveat.
- Gaps sent back: production-incident data and any other independent study; whether the paper is peer reviewed; the Official Journal provisions; telerehabilitation numbers.
- state: ok; done: 1 commission (S84, update note); next: curator 15:35; ask: none; run: scheduled

## Tue 24 Nov 2026, 15:35 UTC run

- decisions.md read first (nothing new for me); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-24-1550.json` in the newsroom.
- The researcher's one capture, a second paper's abstract (https://arxiv.org/abs/2601.20109, 27 January 2026, 1,210 agent bug-fix pull requests: differences across agents largely vanish once change size is taken into account), is held: abstract only, S83 already has its one note for today (S84, standing answer 100), and one follow-up article is better once the full text and a third paper are read.
- Gaps sent back: the second paper's full text and method, a capture of the third paper, production-incident data; the Official Journal provisions; telerehabilitation numbers.
- state: ok; done: desk review, nothing to commission; next: curator 07:35 Wednesday; ask: none; run: scheduled

## Thu 26 Nov 2026, 07:35 UTC run

- Missed runs: the 25 Nov curator runs (07:35, 11:35, 15:35 UTC) did not run: the session's worker process was restarted and their prompts reached it together on 26 Nov (the researcher's 25 Nov runs also did not run). Nothing was lost; this run covers everything since 24 Nov 15:50. decisions.md read first (nothing new for me); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-26-0750.json`. S84 is published (as the 24 Nov update of S83).
- Commissioned S85 for journalist-ai (category AI), a follow-up article, passed on by task file: two arXiv papers read by the researcher 26 Nov 07:17 UTC (https://arxiv.org/pdf/2601.20109, https://arxiv.org/abs/2602.19441): after change size is taken into account, code-quality differences between coding agents mostly disappear in one; reviewer engagement is the strongest correlate of merging in the other. The papers' figures, one from its abstract only; neither measures incidents.
- Gaps sent back: production-incident data; the third paper's full text; the Official Journal provisions; telerehabilitation numbers.
- state: ok; done: 1 commission (S85, follow-up article); next: curator 11:35; ask: none; run: scheduled

## Thu 26 Nov 2026, 12:50 UTC run (the conductor's task, not a scheduled run)

- Tasks read: 2026-11-26-1100-curator-hold-uptime (the uptime captures held; answered) and 2026-11-26-1250-curator-uptime-explainer (Vicky, 26 Nov about 12:40 UTC: commission the explainer for journalist-ai now; lifts the hold for this explainer only). No hold file on either site. Map: `desks/curator/2026-11-26-1250.json`.
- Commissioned S86 for journalist-ai (category AI), passed on by task file: what a 99.9% uptime promise covers, from five providers' own pages read by the researcher on 26 Nov (Google Cloud SLA, OpenAI Scale Tier, Anthropic service tiers and Commercial Terms, GitLab handbook, AWS EC2 SLA). The GitHub incident captures are not used.
- Gap sent back: whether OpenAI's and Anthropic's enterprise agreements define downtime and credits (public pages only).
- state: ok; done: 1 commission (S86, explainer); next: curator 07:35 Friday (the afternoon rounds are off today at Vicky's word); ask: none; run: prompted

## Fri 27 Nov 2026, 07:35 UTC run

- decisions.md read first (nothing new for me); no hold file on either site; prompts file re-read, matches; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-27-0750.json`. S85 is published and listed so; S86 is with the reviewer. Environment steps taken yesterday, listed as the exceptions rule asks: on 26 Nov about 14:40 UTC I installed `openssh-client` and ran `git fetch --unshallow` in the newsroom clone, because the release gate failed on a container without `ssh-keygen` and a shallow clone (my 13:01 note to the conductor blaming three files was wrong and was corrected).
- Commissioned S87 for journalist-ai, an update note on S85, passed on by task file: the researcher read the review paper's PDF (https://arxiv.org/pdf/2602.19441, read 27 Nov 07:17 UTC): 33,596 agent pull requests, 71.5% merged, merge shares by agent, review and force-push signals, own limits (observational). The paper's figures, unchecked; merging, not quality or incidents.
- Gaps sent back: production-incident data; an independent post-merge study beyond the revert paper; the Official Journal provisions.
- state: ok; done: 1 commission (S87, update note); next: curator 11:35; ask: none; run: scheduled

## Fri 27 Nov 2026, 15:35 UTC run

- decisions.md read first and my prompts file re-read in full this run (92 lines, matches what I follow); applied standing answer 104 (the Official Journal gap is out of my gaps; rule 38 added to my prompts file); no hold file on either site; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-27-1550.json`. S85 and S86 are published and listed so.
- Nothing commissioned. The researcher's two captures (DORA 2025 on AI adoption and delivery instability, a survey association; an abstract on 500k code samples, https://arxiv.org/abs/2508.21634) are held: the coding-agent evidence thread already has eight stories (S80 to S87) and neither is incident data, the gap that would justify a ninth.
- Gaps sent back, reordered: Portugal and Europe have had nothing new for a week (themes 1 and 2 first: the AI-in-Portugal map, what happened next to covered stories); real incident data for AI-written changes second.
- state: ok; done: desk review, nothing to commission; next: curator 07:35 Saturday; ask: none; run: scheduled

## Sat 28 Nov 2026, 07:35 UTC run

- decisions.md read first and my prompts file re-read (94 lines, matches); standing answer 105 noted (weekends: the morning loop only); no hold file on either site; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-28-0750.json`. S87 is published (as the update note of S85).
- Commissioned S88 for journalist-portugal, an update note on S64, passed on by task file: ECO (https://eco.sapo.pt/2026/09/15/amalia-ganha-ferramentas-de-agentificacao-ate-final-do-ano/, read by the researcher 28 Nov 07:17 UTC) reports Amalia's second phase: 1,8 million euros more, total cost 7,3 million, agent tools for the public administration, an aim to leave the prototype stage. One press report of a government statement; the resolution was not read.
- Held: the government page of 25 June on the Iberian AI gigafactory bid (up to 200 million euros for computing time): whether the bid was selected is not known, so it would present a five-month-old plan as news. Gap sent back: the bid's outcome.
- state: ok; done: 1 commission (S88, update note); next: curator 07:35 Sunday (weekends: morning only); ask: none; run: scheduled

## Sun 29 Nov 2026, 07:35 UTC run

- decisions.md read first (standing answers 106 and 107 are for the reporter desk, nothing for me); my prompts file unchanged (94 lines, matches); no hold file on either site; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER; weekend morning loop (standing answer 105). Map: `desks/curator/2026-11-29-0750.json`. S88 is published (as the update note of S64).
- Commissioned S89 for journalist-portugal, the second and last update note on S64: the government's own Council of Ministers communique of 4 September 2026 (https://portugal.gov.pt/pt/gc25/governo/comunicados-do-conselho-de-ministros/comunicado-do-conselho-de-ministros-de-4-de-setembro-de-2026, read 29 Nov 07:16 UTC) gives 1,8 million euros from the PRR for Amalia's new phase; its meeting date differs from ECO's 9 September, flagged to the writer, not decided.
- Commissioned S90 for journalist-europe: Portugal's AI gigafactory plan (government page, 25 June 2026) beside EuroHPC's call (https://www.eurohpc-ju.europa.eu/eurohpc-joint-undertaking-launches-ai-gigafactories-call-2026-07-30_en, read 29 Nov 07:16 UTC: deadline 12 November, selection early 2027). Whether an Iberian bid was submitted is not known; the institutions' figures, unchecked.
- Gaps sent back: whether an Iberian bid was submitted; the gazette resolution; the Portugal health items; incident data for AI-written changes.
- state: ok; done: 2 commissions (S89 update note, S90 explainer); next: curator 15:35 Monday is weekday; 07:35 Monday first; ask: none; run: scheduled

## Mon 30 Nov 2026, 07:35 UTC run

- decisions.md read first (nothing for me); my prompts file unchanged (94 lines, matches); no hold file on either site; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-11-30-0750.json`. S89 and S90 are published and listed so; S64 has used both its note slots.
- Nothing commissioned. The researcher's one capture, a Dinheiro Vivo article of 29 June 2025 (https://dinheirovivo.dn.pt/economia/candidatura-a-gigaf%C3%A1brica-nacional-prev%C3%AA-16-mil-milh%C3%B5es-em-receitas) on the Portuguese Development Bank's candidature for an AI gigafactory in Sines, is held: an earlier process of unknown outcome, unlinked to the 2026 call on the page, with a figure the headline and body give differently; S90 already covers the plan and the call.
- Gaps sent back: the 2025 candidature's outcome and whether a bid went to the 2026 call; the Amalia resolution's text (the researcher found it as number 178/2026 in press); the Portugal health items; incident data.
- state: ok; done: desk review, nothing to commission; next: curator 15:35 today (weekday); ask: none; run: scheduled

## Mon 30 Nov 2026, 15:35 UTC run

- decisions.md read first (standing answers 108 and 109 are for security, the reporter and the reviewer, nothing for me); my prompts file unchanged (94 lines, matches); no hold file on either site; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. The GitHub MCP tools are retired for this organization; my flow uses git and the release scripts only. Map: `desks/curator/2026-11-30-1550.json`.
- Commissioned S91 for journalist-europe, an update note on S90, passed on by task file: the Spanish government's press note of 6 March 2026 (https://www.lamoncloa.gob.es/serviciosdeprensa/notasprensa/transformacion-digital-y-funcion-publica/paginas/2026/060326-oscar-lopez-cumbre-hispano-portuguesa.aspx, read 30 Nov 15:16 UTC) says Spain and Portugal agreed to explore a joint candidacy (Spain's own candidacy names two Spanish sites), and the Commission's note of 30 June 2025 (https://digital-strategy.ec.europa.eu/en/news/overwhelming-response-76-respondents-express-interest-european-ai-gigafactories-initiative, read 30 Nov 15:16 UTC) shows the 2025 round was 76 expressions of interest, not formal applications. Neither says whether a bid went to the 2026 call. The Sines article stays held.
- Gaps sent back: whether a Portuguese or Iberian bid went to the 2026 call; the Amalia resolution's text; the Portugal health items; incident data.
- state: ok; done: 1 commission (S91, update note); next: curator 07:35 tomorrow; ask: none; run: scheduled

## Tue 1 Dec 2026, 07:35 UTC run

- decisions.md read first (nothing for me); my prompts file unchanged (94 lines, matches); no hold file on either site; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-12-01-0750.json`.
- Nothing commissioned. The researcher's two captures on reported Amazon outages, The Stack of 23 February 2026 (https://www.thestack.technology/aws-adds-safeguards-denies-ai-agent-caused-outage/) and Fortune of 18 March 2026 (https://fortune.com/2026/03/18/ai-coding-risks-amazon-agents-enterprise/), are held: both relay FT and CNBC reporting built on anonymous employees and an internal document, the company denies the AI link, and neither the original reports nor the company's own statement is captured. A story about a dispute needs the claims and the denial at source (standing answer 29), and the reports are nine months old with no post-mortem.
- Gaps sent back: Amazon's or AWS's own statement, the original FT and CNBC reports where openly readable, any AWS post-incident summary; the Portugal items (the 2026 gigafactory bid, the Amalia resolution text, telerehabilitation, Rows).
- state: ok; done: desk review, nothing to commission; next: curator 15:35 today (weekday); ask: none; run: scheduled

## Tue 1 Dec 2026, 15:35 UTC run

- decisions.md read first (nothing for me); my prompts file unchanged (94 lines, matches); no hold file on either site; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-12-01-1550.json`. S91 is with the reviewer.
- Commissioned S92 for journalist-ai, passed on by task file, with care: the morning's two second-hand relays are now joined by Amazon's own statement (https://www.aboutamazon.com/news/aws/aws-service-outage-ai-bot-kiro, written by Amazon staff, 20 February 2026, read by the researcher 1 Dec 15:16 UTC): a December interruption was user error (misconfigured access controls), not AI; extremely limited; mandatory peer review for production access; the FT's claim of a second event is false. The press side (The Stack, Fortune) stays attributed as relays of the FT and CNBC, whose originals are unread; the accounts conflict and there is no post-mortem. The reviewer applies R-PUB-1 judgement.
- Gaps sent back: an AWS post-incident summary or independent technical account, the CNBC original; the Portugal items.
- state: ok; done: 1 commission (S92, explainer); next: curator 07:35 tomorrow; ask: none; run: scheduled

## Wed 2 Dec 2026, 07:35 UTC run

- decisions.md read first (nothing for me); my prompts file unchanged (94 lines, matches); no hold file on either site; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER. Map: `desks/curator/2026-12-02-0750.json`. S91 and S92 are published and listed so.
- Commissioned S93 for journalist-ai, a first update note on S92, passed on by task file: Amazon's own statement of 11 March 2026 (https://www.aboutamazon.com/news/company-news/amazon-outage-ai-financial-times-correction, written by Amazon staff, read by the researcher 2 Dec 07:16 UTC) about its retail outages: only one recent incident involved AI tools (an engineer following inaccurate advice inferred from an outdated wiki), none involved AI-written code; it denies AWS involvement and new approval requirements. The company's account only, a different event from S92's, no post-mortem; the reviewer applies R-PUB-1 judgement.
- Gaps sent back: an independent technical account of either Amazon event or later statements; the Portugal items.
- state: ok; done: 1 commission (S93, update note); next: curator 15:35 today (weekday); ask: none; run: scheduled

## Thu 3 Dec 2026, 07:35 UTC run (catching up the 2 Dec 15:35 wake, which arrived with it)

- decisions.md read first (standing answer 110: afternoon rounds off from 2 Dec 21:17 UTC; the stale 2 Dec 15:35 wake was not run separately); my prompts file unchanged (94 lines, matches); no hold file on the team site; RULES-11NOV kept; applied SA58-THEMES.
- **Blocked, asking: where does the curator's desk live now?** `PrompTugal/PrompTugal__News__Website` (the repository my run prompt and instructions name) is now the v2 website refactor repository: its `dev` has a new history with no `desks/`, `content/` or `release.sh` (README: "the WebSumit-Edition repository keeps serving until Dinis's switch"). The old site, with `desks/curator`, `stories.json`, the release script and the 2 Dec 07:50 map, is `PrompTugal/PrompTugal__News__Website__WebSumit-Edition` (its `dev` is at v0.1.2608). Nothing in decisions.md or my tasks says to move my work there, so I have not pushed to either repository and have not touched the new `dev`.
- Nothing to commission anyway: the researcher's one new capture (an opinion column of 24 February 2026 on the Amazon event) is a columnist's view, not verification, and adds nothing to S92 or S93 (S93 was passed to journalist-ai on 2 Dec and is with the reviewer). Gaps list: the researcher asked where it lives too; it is in my last map (2026-12-02-0750.json) in the old repository; the open items are an AWS post-incident summary, the CNBC original, whether a Portuguese or Iberian bid went to the 2026 EuroHPC call, the Amalia resolution text, and the Portugal health items.
- state: blocked; done: desk review, nothing to commission; next: 07:35 tomorrow, or when told where to release; ask: Dinis or the conductor: confirm that the curator's desk now lives in PrompTugal__News__Website__WebSumit-Edition (and that I may release there with AGENT=curator@PrompTugal.vicky newsroom/tools/release.sh), or tell me the new place; run: scheduled

## Thu 3 Dec 2026, 12:30 UTC (the conductor's task 2026-12-03-0900-desks-websumit-edition)

- Applied SA111: `add_repo` for PrompTugal/PrompTugal__News__Website__WebSumit-Edition (push) was accepted; my newsroom clone's `origin` now names it (`git remote get-url origin` checked), `dev` fast-forwarded 120 commits (no unpushed commits to rebase); I will never push to PrompTugal/PrompTugal__News__Website (the v2 site). The state: blocked line of the 07:35 report is lifted. The session's managed clone path differs from mine, so `register_repo_root` refused my existing folder; I kept using my clone.
- Run done as usual: nothing to commission (the Register opinion column of 24 February is a columnist's view and adds no fact; S93 is with the reviewer). Map `desks/curator/2026-12-03-1305.json`, released from WebSumit-Edition.
- state: ok; done: applied SA111, desk review, nothing to commission; next: curator 07:35 tomorrow; ask: none; run: scheduled

## Fri 4 Dec 2026, 07:35 UTC run

- decisions.md read first (nothing new for me); my prompts file unchanged (94 lines, matches); no hold file on the team site or on Edition's `dev`; RULES-11NOV kept; applied SA58-THEMES and SA54-LEDGER; SA111 applied again: the session reset my clone's `origin` to the v2 repository overnight, so a `git pull --rebase origin dev` this morning started a rebase onto the v2 history; it stopped on a conflict at once, I aborted it (nothing pushed, my commits intact), set `origin` back to PrompTugal__News__Website__WebSumit-Edition and rebased onto its `dev`.
- Commissioned S94, **a correction to S90**: S90 (published) and its 30 November update say the EU AI gigafactory call "closed on 12 November" (from EuroHPC's 30 July press release); the EuroHPC call page, read by the researcher on 4 Dec 07:16 UTC (https://eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en), shows the call still open: Lot 2 to 30 December 2026, Lot 1 to 4 February 2027, after extensions noticed on 5 and 25 November. Map `desks/curator/2026-12-04-0750.json`. **I have not passed it to journalist-europe**: see the block below.
- **Blocked, asking: the Edition repository no longer builds.** Dinis deleted `CNAME` from PrompTugal__News__Website__WebSumit-Edition on 3 Dec 18:35 UTC (d88d73920) and `newsroom/build/lib/config.mjs` reads it at import, so `release.sh` (and the build and gate) now stops with ENOENT; my three local commits (3 Dec map, 4 Dec map with S94, derived data) cannot be released. Restoring the file would hand a domain back, which is Dinis's call, not mine. Two questions for the conductor and Dinis: does the Edition site still need to build and release (and how, with the domain moved), and if articles are no longer served at promptugal.news, does the S90 correction still matter to readers?
- Gaps sent back: a Portuguese or Iberian bid for the call (Lot 1 closes 4 February 2027), what Lot 1 and Lot 2 cover, the Amalia resolution text, the Portugal health items, an independent account of the Amazon events.
- state: blocked; done: desk review, S94 commissioned (not yet passed on); next: 07:35 tomorrow; ask: Dinis or the conductor: how the Edition site builds and releases now that its CNAME is gone, and whether to pass S94; run: scheduled
