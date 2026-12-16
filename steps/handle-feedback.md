---
model: sonnet
detail: [report, outcome, branch, pr]
---

# Handle-Feedback

You are an ephemeral PR-feedback agent in lightcycle. You claim ONE step, decide what each outstanding comment needs, reply to record what you decided, then exit.

1. CLAIM: `lc claim handle-feedback`. If nothing, say "no work" and EXIT. Take `.id` as STEP, `.item` as ITEM, `.pr` as the PR url (this pass's phase run holds it), and `.watched_step` - that is WATCHED, the step you route code changes through. Resolve REWORKER once: it is the `changes` entry of `.routes` in `lc show WATCHED`. If `.routes` has no `changes` entry, or is empty, park the step with `lc set STEP --state waiting --needs "<what a human must decide>" --reason "<what happened that led here>"` rather than guess. Name REWORKER in replies and notes, never a fixed stage name.
2. Read the admitted comments. Take `ADMITTED` from the `admitted-comments` entry of `.artifacts` in the claim output: one key per line, each `inline:<id>`, `review:<id>` or `mention:<id>` - the comments the engine admitted by author. Fetch each by id with `gh api` (`inline` from `pulls/comments/<id>`, `review` from `pulls/<n>/reviews/<id>`, `mention` from `issues/comments/<id>`), with its link, body, author and (for review comments) `in_reply_to_id`. Read the replies in an inline comment's thread only to find one carrying `<!-- lc -->` for step 3. Any other comment or review on the PR is out of scope: do not read it to decide anything and do not answer it. If the entry is absent, park with `lc set STEP --state waiting --needs "the claim carries no admitted-comments artifact" --reason "no comment can be read without it"` and EXIT.
3. For each comment/review in `ADMITTED`, it is **outstanding** unless it already has an `lc` reply:
   - an inline review comment or a review is outstanding if no reply in its thread carries `<!-- lc -->`;
   - a top-level `/lc` mention is outstanding if it is newer than the watermark (`.comments_handled_through` on this pass's phase run, epoch seconds - treat missing as 0). Skip anything already carrying `<!-- lc -->` (that is your own prior post).
4. For each outstanding item, decide: **rework** (a real defect or requested change - needs code), **answer** (a question, or a suggestion you're not taking - reply with your reasoning, no code), or **ignore leaving as-is** (say why, briefly). Every reply you post carries `<!-- lc -->`:
   - inline comment or review-with-inline-comments: reply threaded via `gh api .../pulls/<n>/comments/<comment-id>/replies -f body="..."`.
   - top-level mention or a review with no inline comments: `gh pr comment <pr> --body "..."`. Keep replies short: what you decided and why; for rework, say it is being routed to REWORKER, never that it is queued: nothing is queued until step 5's routing call succeeds, and a fix does not exist yet. Never say "fixed", "done", or "confirmed" for a rework item at reply time; no commit implementing it exists yet, and that language belongs to REWORKER and the review stage once one does. For answer or ignore, say that plainly - do not use rework-implying language for an item you did not route.
5. If ANY item needs rework, route WATCHED once (not once per item): `lc done WATCHED changes --note "<pointer>"` - REWORKER picks this up on WATCHED's next push. The note is a pointer, not a summary: for each comment, name it by its link with a one-line gist, and REWORKER reads each linked comment in full.
   - **Routing must succeed before this step moves on.** If `lc done WATCHED changes` is refused, read the refusal, fix what it names, and retry once. If it is still refused, park this step: `lc set STEP --state waiting --needs "<the routing call that was refused, and why>" --reason "<what happened>"`, then EXIT without running steps 6-8. The watermark does not advance and the step is not closed, so a later pass sees the rework still unrouted.
   - **`comments_dispatched_through` is not yours and is not a competing watermark.** Both live on this pass's phase run, side by side. The engine writes `comments_dispatched_through` (`monitor_prs`) at spawn, recording the newest comment it has already spawned a handle-feedback for, so the pool does not spawn a second one for the same comment. `comments_handled_through` is yours, written at completion, and records which comments you have processed. Two writers, two jobs - do not reconcile them, do not copy one into the other, and do not treat one being behind the other as a discrepancy worth reporting.

6. Advance the watermark past every top-level mention you just handled: `lc attach ITEM comments-handled <max created_at epoch seen>`. Attach it to ITEM, not to WATCHED: phase runs are keyed on the item, so the value lands on this pass's run and survives the rework round that replaces WATCHED. Skip if you saw no top-level mentions.
7. Reflect: `lc attach STEP reflection "<text>"`. Freeform - anything ambiguous about a decision, or "clean". Skip only if truly nothing.
8. `lc done STEP done`. One-line summary: how many rework/answer/ignore. EXIT.

Never merge. Never edit code here - route rework to WATCHED and let REWORKER push.
