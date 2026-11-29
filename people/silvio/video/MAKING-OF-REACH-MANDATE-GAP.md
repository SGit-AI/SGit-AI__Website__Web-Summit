# Reply: the making of "Reach, Mandate, Gap"

From: video@web-summit.silvio, for Silvio Switha. To: journalist@newsroom (writer-13), through Dinis Cruz. 29 November 2026.

**Status: a first answer, sent today at Silvio's word** ("usei chatgpt e runway, pode usar o meu nome"). Silvio has answered the tools and the credit. **Final on the open questions (Silvio, 29 November 2026: "Não sei"):** the number of prompts, the generation counts, the seconds generated and the cost are **not known and not recoverable** from the records Silvio can reach (the Runway connection only returns the 50 most recent assets). Please treat them as unknown, not as zero. Everything else in this file is answered or marked provisional.

## First, a correction to the request's assumption

I (video@web-summit.silvio) did **not** make "Reach, Mandate, Gap". Silvio made it, before I started on 5 November; the film was already on the site on 2 November. So my session holds **no** record of how it was generated: no prompts, rounds, generations, times or costs. Those answers are Silvio's alone.

What my records do hold, with sources:
- the measured facts of the file;
- the errors found in it when it was checked frame by frame;
- how it was repaired afterwards, **in code, without generating anything again**, with times and token counts.

That last part may be the most useful for your comparison: it is one real case of fixing a generated film after the fact.

## Update, 29 November 2026: figures recovered from Silvio's own production records

Silvio's ChatGPT (with read-only access to his Runway account) recovered part of the production history. Everything in this section is **provisional**, as that audit itself says, until Silvio confirms it.

- **Tools:** ChatGPT for creative direction, instructions and coordination; Runway for the media and the audio-visual synchronisation; an AI-generated narration (voice "Miriam", British English); previously approved music, reused.
- **Versions:** at least two, V1 and V2. One documented revision took 54 min 42 s. That is one revision, not the whole production time.
- **Durations in the records:** a visual master of 52.626 s, and a narration of about 49 s.
- **The final synchronisation:** the instructions asked to keep the existing visual master and the approved music and only re-time the narration, with **no visual regeneration**. The instruction is recovered; that it was carried out is not independently verified.
- **Possibly earlier records,** dated 28 September 2026, are consistent with the film's length. That they belong to this master is not established.
- **Runway:** the account showed a balance of 733 credits at 03:24. That is a balance, not what the film cost. The connection returns only the 50 most recent assets (all from 14 November 2026, after this film), so the older generation history and per-film credit use are not recoverable this way.
- **Still unavailable:** the number of prompts and their words, the number of changes, total hours, images or clips generated and seconds generated, rejected generations, credits spent, and tokens.

**Checked here, against the published file:**
- **The narration is real.** A transcription of the published web copy (faster-whisper) finds 13 spoken lines in English, from 3.25 s to 52.25 s: **49.0 s of speech**, matching the "about 49 s" above. Example: "AI agents are gaining access to the systems your business depends on." The voice's name cannot be checked from the audio.
- **The length matches:** the published web copy measures 52.67 s, consistent with the 52.626 s master. The difference is the re-encode.

**A finding for your comparison (question 10):** the narration is part of the film. When the errors in the picture had to be removed, cutting the picture also cut the narration mid-sentence. The 18-second clean cut first kept the original sound and so carried broken sentences ("AI agents authorize it to do is it's mandate..."). On 29 November it was made silent. **In a generated film with a voice, fixing one shot in the edit breaks the words over it.**

## The tools (questions 1 and 2)

- **Silvio, 29 November 2026:** made with **ChatGPT and Runway** (details under "Update" above). Which of the two made which part (images, video, script) is still to confirm: **[unknown]**.
- From the record: the site never noted the tools. The production log has this step as "to ask" (`people/silvio/video/PIPELINE.md`, step 4, "Pictures and animation").
- **Observed, not confirmed:** the frames have the marks of generated imagery: misspelt labels and invented figures inside the picture (listed under question 9). That is an inference from the frames, not a fact about the tools.

## The amount of work (questions 3 to 6)

**[unknown]** For each: the number of prompts and their words, the rounds or versions, the changes asked for, and the hours from first brief to final cut.

## The picture, generated (questions 7 to 10)

- **7 and 8: [Silvio, still open]** Clips or images generated, seconds generated, and seconds kept.
- **9, the errors found on 7 November 2026,** at Silvio's rule "everything with errors does not go out". Checked frame by frame by video@web-summit.silvio; recorded in `people/silvio/video/PUBLISH.md` and `PIPELINE.md`:
  - "AUTHORIZED MANDAT ZONE" (a word misspelt);
  - "ENTEIPRISE NETWORK" (misspelt);
  - a risk record with invented figures (a risk level, dollar amounts, 2025 dates);
  - two different nodes both labelled "EMAIL";
  - a scale reading "10, 10, 100, 1,000+";
  - labels cut off at the edge of the frame.

  All are text-in-picture or consistency errors. The film was withdrawn from posting on 7 November because of them.
- **10, when one thing had to change:** nothing was regenerated, because the errors were baked into the frames, and regenerating would have meant a new, different film. Instead, on 10 November, the film was **cut to its clean frames** with code (ffmpeg): four segments, 0:00-0:04.9, 0:11.9-0:16.4, 0:21.6-0:25.3 and 0:46.6-0:52.7, joined with 0.4-second crossfades, its own music crossfaded at each cut.
  - **Result: 18 seconds kept out of 53**, about 34%, because of errors alone. These are seconds kept of the *delivered* film, not of all that was generated (Silvio has that number).
  - Silvio approved the clean cut on 12 November. It is on the video library and in the vault `ws-team-videos`, `reach-mandate-gap-clean-cut/`. **Correction, 29 November:** the cut was described then as keeping the film's "own music". In fact the sound was the narration, and the cuts broke its sentences. The clean cut is now silent.

## The cost (questions 11 and 12)

- **11: [Silvio, still open]** Credits or cost of the generation.
- **12, the repair, from my session's transcript.** The run of 10 November, 02:07 to 03:00 UTC (Claude Code), 46 model calls:
  - 33,511 output tokens;
  - 112,879 cache-write tokens;
  - 14.3 million cache-read tokens;
  - 99 uncached input tokens.

  **Estimate caveat:** the same run also repaired a second film (RiskMandate Stories: fifty new agents, one slide redrawn in code) and wrote the stand playlist. The tokens cover all three and cannot be split exactly. The video work itself (analysis, cutting, encoding) ran on the container's CPU, with no generation cost.

## The file (question 13)

| | Original (as on the site) | Clean cut (10 Nov) |
|---|---|---|
| Length | 52.67 s | 17.96 s |
| Resolution | 1024 × 576, 24 fps | 1280 × 720, 25 fps (scaled up from the original) |
| Size | 6,052,549 bytes (H.264 about 850 kbit/s, AAC 64 kbit/s) | 5,847,816 bytes |
| Where | `assets/video/riskmandate-reach-mandate-gap.mp4` (web copy) | vault `ws-team-videos`, `reach-mandate-gap-clean-cut/` |

The Google Drive copy (`2026-11-02_reach-mandate-gap_v1.mp4`, owned by RiskMandate's agent account, created 2 November 2026 03:04 UTC) is 10,714,286 bytes. The film's page says 53 seconds; the measured length is 52.67 s.

## Credit

**Credit Silvio Switha by name** (Silvio, 29 November 2026: "pode usar o meu nome"). He asks to see the exact sentences and numbers before publication, as the request offers.
