---
summary: one approved source becomes a reviewed knowledgebase PR - an agent reviews the ingest plan, then it is written, mechanically checked, cold-read and reviewed, and a human merges the PR
when-to-use: capturing a URL (or a few related URLs) into the knowledgebase; file the item with `--repo kenmclennan/engineering-practice`
lifecycle:
  install: scripts/kb-install.py
  maintain: scripts/kb-maintain.py
  cron: 0 * * * *
config:
  checkout-path: required
  qmd-command: required
config-example:
  checkout-path: /path/to/knowledgebase
  qmd-command: scripts/tests/fake-qmd.py
---

# Kb-ingest

One item takes one approved source into the knowledgebase (`kenmclennan/engineering-practice`, an OKF bundle). Items are filed by hand for an on-demand ingest, or by the driver from a `kb-scout` or `kb-audit` gate; the workflow itself has no schedule. Every convention the steps must respect lives in the knowledgebase's own `CLAUDE.md`, and the steps point at it rather than restating it.

One human gate on the normal path (the merge), one PR, one pass that closes with the item. `plan` reads the source or sources and the knowledgebase and writes the ingest plan as an item artifact; `review-plan` is an agent that reads the plan against the knowledgebase's `CLAUDE.md`. The plan stays an item artifact, so no plan document ever lands in the knowledgebase - a merged plan would be workflow state sitting next to knowledge - and `write` quotes it in the PR body, so Ken judges the plan beside the diff. `changes`, `escalate replan` and `confirm-skip changes` return to `plan` as rework rounds in the same pass, so there is no `pass-end:`. `escalate rework` returns to `write` the same way. A source already mirrored, or one that adds nothing, ends `plan` with `nothing-to-add` and reaches a second human gate, `confirm-skip`, where a human closes it with `rejected`.

After `review-plan` approves, `write` builds exactly the approved plan on the phase branch. `check` is a script stage that spends no tokens: prettier, markdownlint, relative links, required frontmatter, reachability from an `index.md`, and every cited reference linked in the body, every `addresses:` path resolving, and each Problem doc's response list matching the docs that address it. `cold-read` stands in for a reader who has not read the source: it reads only the changed concept docs, explains each back, and blocks only on what a reader cannot follow; a rework round first marks the last round's issues fixed or not and reads only what `write` changed since, and folded-into docs get a read of the added text alone. `unclear` returns to `write`; everything else is a note, passed to the PR body as `cold-read-notes`. `review` then reads the diff against the plan and the conventions. Then the generic PR machinery runs - `open-pr`, `poll-ci`, `watch-ci`, `await-merge` - and Ken's merge is the gate. `open-pr` appends the notes under a `## Cold-read notes` heading, so Ken judges them at the merge. Three `broken` results in a row from `check`, or the review rounds cap (which `review-plan`, `cold-read` and `review` share), route to `escalate`, which decides between `replan`, `rework` and `abandoned`.

`plan`, `review-plan` and `confirm-skip` are not PR-gated, but the phase block is all or nothing, so they share the `ingest` phase with everything after them and are handed a worktree they do not commit to. `cleanup`, `review-ci` and `await-merge` are this bundle's own step files (`kb-cleanup`, `kb-review-ci`, `kb-await-merge`): `cleanup` is an engine-run script stage that closes the item once the PR merges, and `review-ci` reworks a failing PR through `write`; `await-merge` also shows the source row so the merge gate is one row from the article.

The `maintain` hook refreshes Ken's local checkout hourly (`checkout-path`), fast-forwarding `main` and rebuilding the `qmd` index. It touches only that path, and only when it is on `main` and clean. This workflow keeps no state of its own: a source is already in when `references/` holds a file whose `resource:` is its URL.

entry: plan

requires: repo

workspace: project

phase:
  plan              ingest
  review-plan       ingest
  confirm-skip      ingest
  write             ingest
  check             ingest
  cold-read         ingest
  review            ingest
  open-pr           ingest
  poll-ci           ingest
  watch-ci          ingest
  await-merge       ingest
  handle-feedback   ingest
  resolve-conflict  ingest
  review-conflict   ingest
  review-ci         ingest
  cleanup           ingest
  escalate          ingest

display:
  plan              Planning the ingest
  review-plan       Reviewing the ingest plan
  confirm-skip      Nothing to ingest
  write             Writing the ingest
  check             Checking the bundle
  cold-read         Cold-reading the docs
  review            Reviewing the ingest
  open-pr           Opening the PR
  poll-ci           Watching CI
  watch-ci          Reviewing CI result
  await-merge       Review PR
  handle-feedback   Reading feedback
  resolve-conflict  Resolving conflict
  review-conflict   Resolve conflict
  review-ci         Not converging: needs a call
  cleanup           Tidying up
  escalate          Ingest needs a call

nodes:
  review-ci  kb-review-ci
  cleanup    kb-cleanup
  await-merge  kb-await-merge

edges:
  plan              planned        review-plan       primary
  plan              nothing-to-add confirm-skip
  review-plan       approved       write             primary
  review-plan       changes        plan
  review-plan       escalate       escalate
  confirm-skip      changes        plan
  confirm-skip      rejected
  write             done           check             primary
  check             clean          cold-read         primary
  check             broken         write
  cold-read         clear          review            primary
  cold-read         unclear        write
  review            approved       open-pr           primary
  review            rejected       write
  escalate          replan         plan
  escalate          rework         write
  escalate          abandoned
  open-pr           done           poll-ci           primary
  open-pr           conflicted     resolve-conflict
  poll-ci           succeeded      watch-ci
  poll-ci           failed         watch-ci
  watch-ci          done           await-merge       primary
  watch-ci          deferred       await-merge
  watch-ci          retried        poll-ci
  watch-ci          ci-failed      write
  watch-ci          review-rework  write
  await-merge       merged         cleanup
  cleanup           done
  await-merge       changes        write
  await-merge       conflicted     resolve-conflict
  await-merge       gave-up        review-conflict
  await-merge       head-moved     poll-ci
  handle-feedback   done
  resolve-conflict  resolved       open-pr           primary
  resolve-conflict  escalate       review-conflict
  review-conflict   resolved       open-pr           primary
  review-ci         reviewed

disposition:
  merged     completed
  rejected   abandoned
  abandoned  abandoned
  done       completed
  reviewed   completed

hooks:
  pr_merge              await-merge  merged
  pr_close              await-merge  abandoned
  pr_feedback           await-merge  handle-feedback
  pr_head_moved         await-merge  head-moved
  pr_conflict           await-merge  conflicted
  pr_conflict_cap       await-merge  3
  pr_conflict_escalate  await-merge  gave-up
  ci_success            poll-ci      succeeded
  ci_failure            poll-ci      failed
  ci_failed_cap         check        broken         3  escalate
  ci_failed_cap         watch-ci     ci-failed      3  review-ci
  review_rounds_cap     review-plan  changes           escalate
  review_rounds_cap     cold-read    unclear           escalate
  review_rounds_cap     review       rejected          escalate
  review_rounds_cap     watch-ci     review-rework     review-ci
  mention_token         await-merge  /lc

signals:
  review-plan       review_rounds     changes
  review-plan       resets            changes
  cold-read         review_rounds     unclear
  cold-read         resets            unclear
  review            review_rounds     rejected
  review            resets            rejected
  watch-ci          review_rounds     review-rework
  watch-ci          resets            ci-failed
  watch-ci          resets            review-rework
  await-merge       resets            changes
  open-pr           conflicts         ~conflict
  resolve-conflict  resolve_attempts  escalate
