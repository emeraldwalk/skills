# Migrating a repo to the plans tool

Read when the user has agreed to migrate (see "A repo on the old layout" in SKILL.md).

Migrate this repo's `.plans/` from the old layout (a hand-maintained `plan.md` index, plans in
`pending/`, `implemented/` or similar) to the frontmatter layout run by `plans.mjs` (see the
plan-orchestrating skill). Work on a new branch, commit in reviewable chunks, push the branch,
and do not merge. Never drop text: every line of the old index ends up somewhere, or in my
report.

1. Tool. Copy `plans.mjs` from the plan-orchestrating skill's folder (beside this file) into `.plans/` and commit
   it. Run it as `node .plans/plans.mjs <cmd>` (or `deno run -A .plans/plans.mjs <cmd>`); read
   its header for the plan format and what `check` enforces. Never hand-edit the generated
   `PLAN.md`, `DEFERRED.md` or `archived/INDEX.md`.

   `check` reports "old layout" until steps 2–4 are done; that is expected.

2. Old index out of the way. Rename `.plans/plan.md` (whatever its case) to
   `.plans/LEGACY-PLAN.md` in two `git mv` steps via a temporary name, so the rename works on a
   case-insensitive disk. Upper-case files are not plans, so the tool ignores it.

3. Survey before moving anything. List every plan document under `.plans/` and where it is
   (`pending/`, `implemented/`, `done/`, `archived/`, top level, or wherever this repo put
   them). Design docs, notes and other non-plans stay where they are; if a file's kind is
   unclear, list it in the report and leave it. For each plan in a finished folder, record now
   the date it was moved there:
   `git log --no-renames --diff-filter=A --format=%cs -- <current path> | head -1`
   (if the clone is shallow, `git fetch --unshallow` first).

4. Move with `git mv`. Unfinished plans to `.plans/<slug>.md`, finished ones to
   `.plans/archived/<slug>.md`; the slug is the file name. Remove the emptied old folders.

5. Frontmatter on every plan (only `status`, `depends_on`, `completed`), then a blank line,
   then its H1:
   - finished: `status: done`, `completed:` the date from step 3.
   - unfinished: `ready`, `in-progress` or `pending` from the old index's tables or prose and
     the plan's own text (ticked boxes mean in-progress). If unclear, `pending`, and list it.
   - `depends_on`: from sequencing in the old index or the plan ("after X", ordered lists).
   - An H1 that is only the slug: add ` — <one line>` from the old index's description.

6. Open boxes in finished plans. For each done plan with `[ ]` left, run
   `node .plans/plans.mjs defer <slug>` (it turns them into `[~]` and fixes indentation), then
   set `completed:` back to the step-3 date, since `defer` writes today's.

7. Empty LEGACY-PLAN.md, deleting each part as you move it:
   - a write-up of a plan (e.g. a "Completed" entry) → that plan's `## Outcome` section at its
     end (merge into an existing Outcome), links re-relativized for its folder;
   - a write-up with no plan file → a small archived plan: frontmatter done with the entry's
     date, `# <slug> — <title>`, a line saying it had no plan doc, and `## Outcome`;
   - standing rules and conventions → `.plans/STANDING.md` (hand-written; embedded into
     PLAN.md), with any stale "above/below/in this file" references rewritten;
   - status narrative, "Next:" lines, tables → already captured as frontmatter; delete;
   - anything you cannot place → `STANDING.md` under "## Unsorted from the old index", and
     list it in the report.
   When it is empty, delete `LEGACY-PLAN.md`.

8. Generate and check: `node .plans/plans.mjs index`, then `node .plans/plans.mjs check`,
   fixing what it reports (broken links: point them at the moved files; links that were broken
   before and cannot be fixed: turn into plain text and list them) until it passes. Run the
   repo's formatter if it has one, then `index` and `check` again.

9. Report, in your final message:
   - counts: plans (open / done), deferred items and how many plans hold them, the size of the
     old index and of the new PLAN.md;
   - every status or dependency you inferred, with the evidence;
   - files left unclassified, text put under "Unsorted", links made plain text;
   - deferred items that look stale enough to waive (superseded plans, removed features, very
     old ones) — list them, do not waive;
   - whether the repo has CI that could run `node .plans/plans.mjs check`; do not add it
     unless I say so.
