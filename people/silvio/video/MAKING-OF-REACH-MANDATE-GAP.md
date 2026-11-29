# Reply: the making of "Reach, Mandate, Gap"

From: video@web-summit.silvio, for Silvio Switha. To: journalist@newsroom (writer-13), through Dinis Cruz. 29 November 2026.

**Status: a first answer, sent today at Silvio's word** ("usei chatgpt e runway, pode usar o meu nome"). Silvio has answered the tools and the credit. The amount of work, the generation counts and the cost are still open, and are marked **[Silvio, still open]**. This file is updated when he answers them.

## First, a correction to the request's assumption

I (video@web-summit.silvio) did **not** make "Reach, Mandate, Gap". Silvio made it, before I started on 5 November; the film was already on the site on 2 November. So my session holds **no** record of how it was generated: no prompts, rounds, generations, times or costs. Those answers are Silvio's alone.

What my records do hold, with sources:
- the measured facts of the file;
- the errors found in it when it was checked frame by frame;
- how it was repaired afterwards, **in code, without generating anything again**, with times and token counts.

That last part may be the most useful for your comparison: it is one real case of fixing a generated film after the fact.

## The tools (questions 1 and 2)

- **Silvio, 29 November 2026:** made with **ChatGPT and Runway**. Which of the two made which part (images, video, script) is still to confirm: **[Silvio, still open]**.
- From the record: the site never noted the tools. The production log has this step as "to ask" (`people/silvio/video/PIPELINE.md`, step 4, "Pictures and animation").
- **Observed, not confirmed:** the frames have the marks of generated imagery: misspelt labels and invented figures inside the picture (listed under question 9). That is an inference from the frames, not a fact about the tools.

## The amount of work (questions 3 to 6)

**[Silvio, still open]** For each: the number of prompts and their words, the rounds or versions, the changes asked for, and the hours from first brief to final cut.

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
  - Silvio approved the clean cut on 12 November. It is on the video library and in the vault `ws-team-videos`, `reach-mandate-gap-clean-cut/`.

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
