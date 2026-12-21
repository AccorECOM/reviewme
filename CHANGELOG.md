# Changelog

## 1.7.1

- Fix: remarks posted before 1.6.1 count again. Their `comment_id` was never written, so
  the dashboard showed 0 posted, an empty Quality page, no reactions and no replies.
  `reviewme enrich` now finds each one's comment by its marker (same reviewer, same
  file, same hash as the finding's `fingerprint`) and tracks it like any other; the
  dashboard, `reviewme export`, `reviewme triage` and `reviewme history` read the id
  back from `enrich.jsonl`. Nothing is rewritten in `findings.jsonl`. To recover a past
  period, run `reviewme enrich --since` over it once.
- `enrich.jsonl` lines carry the `repo`.
- Dashboard, Cost page: a run that ended in a CLI error before any model answered is
  named as such instead of the model `?` at 0 $, and stays out of the model comparison.

## 1.7.0

- `REVIEWME_ALERT_WEBHOOK`: one message to a Slack incoming webhook (or any endpoint that
  takes a `POST` of `{"text": "…"}`) when a review fails, fully or for some reviewers. It
  holds the repo, the PR link, the commit, the reviewers that failed and a scrubbed excerpt
  of each error; no PR title, no diff, no finding. A job setting, never read from an
  instance's `.env`. `reviewme doctor --test-alert` sends a test message. The message
  uses Slack's `mrkdwn` and stays within a few lines: reviewers that failed the same way
  share one line, and link previews are off.
- Fix: a review whose every reviewer answered with an error (`API Error: 529 …`, `is_error`
  in the CLI envelope) no longer ends as a success. `reviewme review` exits with code 1
  and the commit is not marked as reviewed, so running the build again reviews it. Before,
  the run exited 0 with nothing posted and the commit was skipped on the next build.
- A reviewer that fails while others succeed is named in the log and in the alert; the
  exit code stays 0 and the others' remarks are posted, as before.

## 1.6.1

- Fix: the ledger now gets the `comment_id` of every posted inline finding. The ids were
  read from `GET /pulls/{n}/reviews/{id}/comments`, which returns `line` and
  `original_line` as null, so no finding matched its comment (the match key is
  `(path, line, marker)`). Without `comment_id` a posted finding is not counted as judged
  and `reviewme enrich` cannot attach reactions or replies: the dashboard showed 0 posted,
  0 followed, 0 with a human answer. The comments are now read from `GET /pulls/{n}/comments`
  (which carries the line) and filtered on `pull_request_review_id`.
- A failure to link comment ids is now logged as a warning, with the number of findings
  concerned, instead of an info line.
- Findings posted before this fix keep an empty `comment_id`.

## 1.6.0

- `[review] clean_note` (default `false`): one short "review complete, no remarks"
  comment when every reviewer ran and none had anything to post.
- Refused tool calls are logged with their command (`Bash: git diff … | head`), and the
  review and verification prompts state the Bash limits and name the base branch, so the
  agent stops trying commands the allowlist refuses.

## 1.5.0

- `[review] show_model` (default `false`): each comment names the model the config asked
  for (possibly a gateway alias) and the one the API answered with.
- `[review] show_score` (default `false`): each finding shows its score (the reviewer's
  confidence, plus the verifier's when it confirmed it); the README explains it.
- Ledger: `model_configured` and `model_reported`.

## 1.4.0

- Statistics dashboard built from the ledger (`reviewme/dashboard/`): one self-contained
  HTML page, English or French, with the sections `summary` (opens with a generated
  debrief), `quality`, `usage`, `cost`, `reliability`, `tuning`, `history`, `roi` and
  `hall_of_fame`, and a one-line reading under every chart. Written by `reviewme stats
  --html`, `reviewme export` and served by `reviewme-web` on `/dashboard`. It never shows
  a PR title, a finding or a reply.
- `[stats]` in `project.toml`: sections, names (`login` or `masked`), window, period
  (week or sprint), reaction meanings (`[stats.judgment]`), ROI assumptions
  (`[stats.roi]`), named periods (`[[stats.eras]]`, with an optional earlier bot's
  `label` and `bot_login`), `control_group`, `debrief`, `bot_since`.
- `reviewme enrich` keeps every reaction and the first human signal per finding, PR
  cycle fields in `prs.jsonl`, and unreviewed PRs as a control group.
- `reviewme history --since DATE [--jira]`: read-only scan of merged PRs into
  `history.jsonl` (cycle times, human reviews, hotfix and fix branches, Jira bug
  tickets), to compare before and after the bot.
- `reviewme triage --since 14d`: optional tool-less LLM pass classifying contested
  findings and recurring misses into `triage.jsonl` (needs `[ledger] include_text`).
- `trigger` recorded on every ledger row (`REVIEWME_TRIGGER`).
- `reviewme demo-data`: a realistic synthetic ledger to judge the dashboard.
- Fixes: `stats.json` `duree_s` was always 0; replies to open findings were the maximum
  over runs instead of the sum over PRs.

## 1.3.0

- Factual review output. The output contract asks for the defect and its trigger in
  `message` (one sentence) and the fix in `suggestion`, rendered on its own line. The
  `summary` no longer lists or rephrases findings, describes the PR, or says what was
  checked or not reported: it is empty when the findings say it all, otherwise one
  sentence on what no finding carries. `advice.why` is two sentences at most. The core
  `tech` and `i18n` personas and `common/style.md` follow (no per-language recap).
- An inline reviewer with an empty summary no longer adds a bare title to the review
  body, and the review body is signed once instead of once per reviewer.
- Instance personas that ask for a recap in `summary` keep it: align them with the
  contract (e.g. "summary" rules in `common/`).

## 1.2.2

- A reviewer's `[mcp] config` and `[plugins]` now take effect. Their tools were missing
  from `--allowedTools`, so `claude -p` refused them: the MCP servers loaded but every call
  was denied, and the plugins were installed but the `Skill` tool was denied. The reviewer
  that declares them is now allowed `mcp__<server>` for each server under `mcpServers` in
  its own MCP file, and `Skill` when `[plugins] install` is set. The verification pass keeps
  the base list. A skill is still bound by the allowlist: no `Write`, no `Task`, no extra
  Bash. An unreadable MCP file, or one without `mcpServers`, adds nothing.

## 1.2.1

- A reviewer with nothing to report no longer posts its summary when another reviewer
  speaks (e.g. a `global` `advisor` tip): only the reviewers with inline comments,
  out-of-diff, in-summary or advice items contribute to the summary comment.

## 1.2.0

- Core review method rewritten in three steps (understand the change, broad hunt, verify):
  explicit questions on intent, edges, silent failures, access and dead code; every finding
  carries its fix; severity from the consequence in the project; an edge case counts only
  if a caller can reach it; a flawed approach is said once in the summary.
- Core `tech` reviewer rewritten from a field-tested Tech Lead review agent: priorities
  (correctness, security, reliability, data and performance, design, tests, conventions),
  severity and confidence scales, where to find the project's rules. `AGENTS.md` is no
  longer listed in its `context.read` (read automatically).
- `silent_when_clean` now follows the reviewer's own signal, an empty `summary`: `us`
  (which writes everything in `summary`) could never post before. `us` and `advisor` leave
  `summary` empty when there is nothing to report.

## 1.1.0

- `reviewme watch`: local loop that polls a repository's open PRs and reviews each PR
  (again after every new push), wherever the Claude Code CLI runs (as configured on that machine). Each PR is
  reviewed in its own `git worktree`, so the clone is never touched; config is still read
  from the base branch. Every open PR by default, minus drafts, forks and the `no-ai-review`
  label; `--label` to opt in instead.
- A usage limit (plan quota, 429, overloaded) no longer marks the commit as failed:
  it is retried, and watch waits for the reset.
- Local state keyed by `owner/repo#N` (legacy `N` keys still read).
- `reviewme-poll` is now the same loop as `reviewme watch`, configured from `.env`.
- `reviewme doctor`: diagnoses an authentication failure of the CLI (which variables are set,
  credential fingerprints, one probe per credential), without printing any secret. No
  comment is posted when the CLI fails.

## 1.0.0

First public release.

- Line-by-line review of GitHub pull requests by one or several specialised reviewers
  (`tech`, `us`, `i18n`, `advisor`), configured per project in `project.toml`.
- Deterministic prechecks before the model runs; verification pass on the findings.
- Ledger of findings and runs, `enrich`, `export`, `stats` and `feedback` commands.
- Entry points: one-shot CLI, poll loop, HMAC webhook, read-only dashboard.
- Output scrub, read-only tool allowlist, config read from the base branch.
