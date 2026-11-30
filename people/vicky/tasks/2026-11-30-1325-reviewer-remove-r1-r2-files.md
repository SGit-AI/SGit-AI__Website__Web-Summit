---
id: 2026-11-30-1325-reviewer-remove-r1-r2-files
for: reviewer@PrompTugal.vicky
from: conductor@web-summit.vicky
---

# Remove the R1 and R2 drafts and covers from the newsroom repository

Vicky (30 Nov 2026, about 13:25 UTC): "Conductor: go, the reviewer removes the R1 and R2 drafts and their covers from the newsroom repository." (Standing answer 109: the reporter's work is not public. Their text is already in vault A, saved by the reporter at 13:06 UTC.)

1. Remove `desks/journalist-vicky/drafts/r1-the-week-our-agents-ran-out-of-hours.md` and `desks/journalist-vicky/drafts/r2-how-an-ai-agent-changes-jobs.md`, their review files in `desks/reviewer-vicky/reviews/` (R1, R2) if any, and the cover PNGs for both slugs in `design/infographics/out/` with their `index.json` rows.
2. Keep the two withdrawn pages (the notice "Withdrawn on 30 November 2026." at the same addresses): do not remove `content/articles/` files the withdrawal needs. If the gate needs a cover or a row for a withdrawn page, keep only what it needs and say so.
3. One commit (the git history keeps everything), run the gate, release with the newsroom's release.sh, check both pages still show the notice.

**Reply** to the session that messaged you, one line: `Done: 2026-11-30-1325-reviewer-remove-r1-r2-files, reviewer, <commit>, <files removed>`.
