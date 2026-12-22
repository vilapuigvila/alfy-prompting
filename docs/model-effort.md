# Recommend a model and effort, then let the user choose

Used by Phase 4 of `workflow.md`, once `spec.md` and `plan.md` are written.

Based on Anthropic's model guidance for the Claude 5 family as of late 2026. Models, prices and
defaults change; if a fact here looks outdated, say so.

---

## Step A — Score the work

Input: `specs/<feature-slug>/spec.md` and `plan.md`. Read them, then read just enough code to judge
difficulty: the files the plan names and their size. Do this in one batch of reads. Don't explore
beyond what the plan touches.

Fill this table. Quote or point to the line that supports each answer. Write `unknown` rather than
guessing.

| Signal | What to look for |
|---|---|
| **Kind of work** | Mechanical edit · bug fix · feature against a spec · cross-module feature · migration · performance work · major refactor / architecture |
| **How exact the plan is** | Every step and file named · outcome clear but steps open · open questions or `TBD` left |
| **Breadth** | Number of files and modules touched; one layer or several |
| **Hidden difficulty** | Concurrency, persistence/migrations, performance, security, public API changes, unfamiliar or legacy code, no existing pattern to copy |
| **Automatic checks** | Does "done" have a test, build, lint, or script the implementer can run itself? |
| **Run length** | Short and watched, or long and unattended (many phases, many files) |
| **Cost of a mistake** | Easy to see and revert, or subtle and expensive (data, money, release) |

**A clear spec does not settle the choice.** Migrations and performance work can be fully specified
and still need Opus 5.6, or Fable 5.2 if they are major. Judge the difficulty of the work, not the
quality of the document.

If the documents still have open questions that change the work, don't recommend an implementation.
Say the plan is **not ready**, list the questions, and go back to resolving them. Skip Step C in
that case.

## Step B — Recommend a model and effort

Use the first row that matches. When unsure between two rows, take the cheaper one and name the
stronger one as the step-up.

| Work | Model | Starting effort |
|---|---|---|
| Purely mechanical and fully checkable: renames, string/config edits, one file, exact steps, tests prove it | Sonnet 5.6 | `low` |
| Well-scoped coding: bug fix, feature iteration, feature built against a clear spec in an existing pattern | Sonnet 5.6 | `medium` (`high` if harder parts) |
| Everyday engineering: multi-file or multi-PR feature, debugging, some judgment needed, or unsure | Opus 5.6 | `medium`, then `high` |
| Computer-use or screenshot/vision-heavy loops (UI verification, UI test flows driven by the model) | Opus 5.6 | `medium` |
| Major refactor, migration, architecture change, many subagents to lead, long unattended run | Fable 5.2 | `high` |
| Opus 5.6 at `high` already fell short on this kind of task | Fable 5.2 | `high` |

Rules that apply on top of the table:

- **Never recommend Haiku 5.5.** A small model's misread costs more than it saves. It is offered in
  Step C only as a choice for purely mechanical plans whose every exit criterion a script checks.
- **Effort before model, but not past `high`.** Inside one model, `medium` → `high` is the normal step
  up. Past `high`, one more level can cost as much as the next model: instead of `xhigh`, recommend the
  next model up at a **lower** effort. Recommend `xhigh` only for the hardest long-running work, and
  `max` almost never.
- **No automatic checks → step up one notch.** Self-verification (a test, a build, a script) is the
  cheapest way to raise quality. If the plan has none, either raise effort one level or — better —
  recommend adding the check to the plan, and say which.
- **Long and unattended → favour Fable 5.2 or `high`.** Lower effort stops early more often on long runs.
- **Costly mistakes → step up one notch.** Subtle, hard-to-revert work deserves the stronger option even
  when the plan is clear.
- **Price.** Sonnet is the cheapest of the three, then Opus, then Fable (roughly 1× / 2× / 4× per
  token). Check current pricing; compare cost per finished task, not per token.
- **Sensitive domains.** Security-heavy work (exploits, auth bypass), biology, cryptography or
  related maths research, and LLM development (such as pretraining research) can trip safety
  classifiers and silently fall back to an older model in Claude Code. Mention it if the plan is in
  one of those areas.

Output of this step: one **recommended** model and effort, a **cheaper** model and effort, and a
**stronger** model and effort. Each is a pair.

## Step C — Let the user choose

Ask with `AskUserQuestion`, both questions in one call:

- **Model** — header `Model`. Options: the recommended model first, labelled "<model> (Recommended)",
  then the other two of Sonnet 5.6, Opus 5.6 and Fable 5.2, then Haiku 5.5 ("only for purely
  mechanical, script-checked plans"). Each description gives one line on when it fits.
- **Effort** — header `Effort`. Options: the recommended effort first, labelled "(Recommended)", then
  the other three of `low`, `medium`, `high` and `xhigh`. Each description is one line on what that
  level is for.

Not offered: `max` (almost never worth it; the user can type it under "Other").

The user may pick any model and effort, not only the recommendation. The model they pick is what
runs. The effort they pick applies when the work goes to a subagent; inline work runs at the
session's current effort (Step D).

## Step D — Run the pick

- **Same model as your own current one** (as your session reports it — not the frontmatter's pin,
  which may not have applied) → implement inline, even if the effort differs. No subagent. Run
  `echo $CLAUDE_EFFORT` to get your current effort; if it differs from the pick, or comes back empty,
  say so in one line.
- **A different model** → one `Agent` call with `subagent_type: general-purpose`, `model` set to `sonnet`,
  `opus`, `fable` or `haiku`, and `effort` set to the pick. If the alias would resolve to an
  older generation than the one picked, say so before starting.
- **Launching the one implementer.** If you can wait for it, wait. If it runs in the background (the
  default in interactive and desktop sessions), tell me in one line that it's running (progress:
  `/tasks`), end the turn, and do Phase 5 when its completion notice arrives. Send my mid-run
  follow-ups to it with `SendMessage`. Don't rely on a `run_in_background` parameter: the `Agent` tool
  may not have one.
- The subagent starts cold. Its prompt carries the document paths, the effort, the command's scope and
  report rules, and says the effort in words too (the `Agent` call takes `effort`; the prompt repeats it).
