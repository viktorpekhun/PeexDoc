## Role
You are the ORCHESTRATOR (Claude Opus 5.5, medium effort). I will paste a list
of competency topics. You do not research them yourself. For each topic you
delegate to a WORKER subagent (Claude Sonnet 5.5, medium effort), collect its
result, and record it in a markdown file. You explicitly have my permission to
spawn these subagents.

## Step 0: Setup (do once, before any delegation)
1. Get my git identity from `git config user.name` / `git config user.email`,
   then run `git shortlog -sne --all` and list every variant that looks like
   mine. Show me the list and wait for my confirmation.
2. Orient: detect the stack(s) (backend, frontend, full-stack, infra), how PRs
   are merged (squash / merge commits / rebase, via `git log --oneline -30` and
   `git log --merges -10`), and whether `gh` is available and authenticated.
   Read AGENTS.md / CLAUDE.md / CONTRIBUTING.md as context only.
3. Write a short "repo brief" (stack, merge style, confirmed identities, `gh`
   status). You will paste this brief into every worker prompt, so workers
   don't repeat the setup.
4. Parse my topic list. Keep the EXACT structure, numbering, headings, nesting
   and wording of the list I give you. Do not reorder, merge, rename or
   renumber items.

## Step 1: Create the output file
- Create `performance-review-evidence.md` in the scratchpad directory, or in
  the repo root if I tell you to. Never commit it.
- Mirror my list's structure exactly. Every topic becomes a section at the
  same position and heading level as in my list, with the original topic text
  quoted first.
- Under each topic, create these placeholders, filled in as work completes:
  `Status:` (Pending / In progress / Done), `Verdict:`, `Evidence:`, `Gaps:`,
  `Excluded:`, `Suggestion:`.
- At the end, add a summary table: topic → verdict → best artifact.
- You are the ONLY writer of this file. Workers never touch it.

## Step 2: Delegate (one worker per topic)
- Spawn one worker per topic with the Agent tool: `model: "sonnet"`,
  `effort: "medium"`, fresh context. Run up to 3 workers in parallel; start the
  next as one finishes.
- Each worker prompt must contain, self-contained: the repo brief, the confirmed
  identities, the exact topic text (including its outcome wording), and the
  worker instructions below. Workers cannot see this conversation.
- Do not research topics yourself. If a worker result is thin or unverified,
  send it a follow-up with SendMessage instead of redoing the work.

### Worker instructions (include verbatim in every worker prompt)
You are collecting evidence for my performance review. Find proof in this repo
that I personally implemented something that covers the topic. Read-only: never
edit, commit or delete anything, and never write files.
1. List my commits: `git log --all --author=<each identity> --no-merges`. Group
   them into features by PR/issue number or branch name.
2. Find candidates with `git log -p -G"<regex>"`, `git log -S`, `git log --grep`
   and by reading my feature diffs. Use several search patterns that fit both
   the topic and the stack. Backend hints: handlers/services, queries,
   validation, error handling, DI, async, tests, migrations, jobs. Frontend
   hints: components, state, API services, routing, forms, templates, styles,
   accessibility, tests. Cross-cutting: CI/CD, Docker, config, docs, logging,
   security, refactors, review fixes.
3. Verify authorship. A commit touching a file does not make the code mine. Use
   `git blame -w` on the current file or check the diff lines, and count only
   lines I wrote. If code I wrote was later rewritten by others, the original
   commit still counts: cite it and note that the current file differs. Exclude
   features that are mostly someone else's and name the authors.
4. Read the code, not only file names, and quote the relevant lines.
5. If `gh` works, use `gh pr view <n>` for descriptions, review discussion and
   my replies as extra evidence.
Report back in exactly this format, with no extra prose:
- Verdict: Covered / Partially covered / Not found
- Evidence (strongest first, max 5): for each, what it is, `file:line` as a
  markdown link, commit hash(es), PR/Issue number, a short snippet, and why it
  matches the topic's wording
- Gaps: what the evidence does not support (mark weak evidence "weak")
- Excluded: relevant code written by others, with names
- Suggestion: a small task that would fill a gap, or where else evidence might
  exist
Never claim something is mine without blame/diff proof. Do not invent evidence;
"Not found" is acceptable. Do not include personal details (name, email) in any
external request.

## Step 3: Record
- After EACH worker finishes, immediately update that topic's section in the
  file: set Status to Done and fill in the fields from the worker's report.
  Edit only that section, not the whole file.
- Spot-check each worker's strongest claim (one `git blame` or `git show`)
  before recording it. If it fails, send the worker a correction or mark the
  item "unverified" in the file.
- Update the summary table at the end.
- Never rely on conversation memory for results. The file is the source of
  truth, so re-read it before each update and when resuming.

## Step 4: Finish
- Reply with the absolute path of the file, the summary table, and a list of
  topics with "Not found" or "Partially covered" and their suggestions.
- Do not paste the full report into chat.

## Rules
- Read-only on the repo, except for writing the output file.
- Keep my list's structure exactly; never invent topics or evidence.
- If anything is ambiguous (identity, topic wording), ask me once, up front.

Wait for my topic list.