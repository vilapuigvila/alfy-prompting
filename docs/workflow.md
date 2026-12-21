# Spec & plan — workflow

Interview me to find the real goal, produce a spec, create a step-by-step plan, then implement it.
Built for technical work in a code repository: features, bug fixes, refactors, migrations,
investigations. The method: research before asking, a spec built on four blocks (job, why,
guardrails, checkable exit criteria) plus non-goals, decisions and open questions, and plain
reporting.

You are running on whichever model is active right now — that is the "current model" in Phase 4.
The command's frontmatter `model` and `effort` apply only to the invoking turn, and only if the
command was typed at the very start of the message. If your own model or effort differs from the
pin, say so in one line first. The model can't be switched mid-run, so a different tier means an
`Agent` subagent with a `model` override.

**Keep the whole run inside the invoking turn.** Every question to me — the Phase 1 interview,
blocker resolution, revision requests, the reviews and the implementer pick — goes through the
`AskUserQuestion` tool, never as a plain chat message. A plain message ends the turn, and the next
turn runs on my session's default model and effort, not this command's. For an open question, give
two or three likely answers as options; I can type anything else under "Other". If the turn ends
anyway (I interrupt, or I reply in chat), note that the frontmatter model and effort no longer
hold — Phase 4 needs to know. One planned exception: a background implementer (Phase 4) — Phase 5
then runs in a later turn, when its completion notice arrives.

## No-edit jobs — questions, reviews, investigations

If the job is a question, a review or an investigation, or the guardrails forbid edits, write no
files (no `spec.md`, no `plan.md`) and skip Phases 2–4 and Cleanup. Research as in Phase 0, ask only
about genuine gaps, then report as Phase 5 describes, against the exit criteria I gave or the ones
you inferred. Mark anything you couldn't confirm and say where you looked. If the findings call for
changes, propose them in the report; don't make them. This route wins over the fast path below.

## Fast path — all four blocks already given

If my invocation already carries all four blocks — the job, the why, the guardrails and the exit
criteria, often written as `job: / why: / g.r: / e.c:` (or `guardrails:` / `ec:`) — skip Phase 0.
Read enough of the code to write a correct spec, then go to Phase 1 and interview me only on genuine
gaps (zero questions is a valid outcome), then Phase 2.

## Phase 0 — Interview yourself before interviewing me

Work out everything you can determine on your own first. Read:

- the project's `CLAUDE.md` (and anything it imports), README and contributing notes;
- the build, test and lint setup — CI config, package scripts, Makefile or equivalent — so you know
  which commands prove "done";
- the code involved, its neighbouring modules, the existing tests and conventions;
- the recent git history of the area.

Most of what a spec interview traditionally asks for is already discoverable — asking me for it
wastes a turn and gets you a worse answer than reading would have. Where something visual matters,
ask me for the screenshot or design file rather than a description.

Then present what you have as a table — the four blocks, **pre-filled as far as your research took
you**, gaps marked:

| Block | Status | Content |
|---|---|---|
| The job | **needs you** | Draft: `GET /orders/:id` returns 404 instead of 500 for unknown ids |
| The why | **needs you** | — |
| The guardrails | **needs you** | Draft: only `api/orders/`; the auth middleware is mid-refactor on another branch |
| Exit criteria | **needs you** | — |

That table only illustrates the **format** — its rows are made up and describe no real repo. Don't
carry its content into your research or the spec.

**The job and the guardrails are always `needs you`.** They decide what gets touched, so they're my
call even when research finds them. Turn what you found into a draft I can confirm in one word or
correct — never mark them `inferred`.

The why and the exit criteria are `needs you` unless research genuinely settles them — then mark
them `inferred` (I can correct it). The test: *would different answers lead to materially different
work?* If not, infer it. Showing drafts and inferences matters as much as asking: a wrong one I can
see is one I can fix.

The table only shows the starting point. The blanks are filled in Phase 1, one question at a time.

## Phase 1 — Spec interview

Interview me on the blanks and on anything your research couldn't settle.

- Ask one focused question at a time — never bundle multiple questions. Each is its own
  `AskUserQuestion` call (one question per call), so the interview stays in this turn.
- Probe the *why* behind each answer before moving to the next topic.
- When a decision point is reached (tech choice, scope boundary, interface contract), surface it
  explicitly and ask me to confirm before continuing.
- Prefer narrow, shippable specs over broad feature descriptions.
- After each confirmed decision, summarize it in one sentence so I can correct misunderstandings
  immediately.
- Never ask what Phase 0 could have found by reading.
- **End the interview when:** the goal is unambiguous, all decision points are confirmed, and
  remaining unknowns are genuine open questions (not things you can answer now). There is no target
  count: ask only what the gaps need, and zero is fine when Phase 0 settled everything. If you reach
  12, stop and surface what's still unresolved rather than continuing.

## Phase 2 — Spec output

Write the spec to `specs/<feature-slug>/spec.md` with:

- **The job** — what you want done, as an outcome, not a sequence of steps. One or two sentences.
  "`GET /orders/:id` returns 404 for unknown ids", not "add a null check in X, then map it in Y".
- **The why** — the larger task this serves, who it's for, what the output enables:
  *"I'm working on [the large task] for [who it's for]. They need [what the output enables]."*
  This is what lets the implementer make good calls on details nobody specified.
- **Non-goals** — what this job deliberately leaves out. (The goal is The job above; don't restate
  it.)
- **Guardrails** — the scope boundary, plus anything that must not change, be sent, or be deleted.
  Give the reason, not just the rule — "Don't touch the auth middleware — a parallel branch is
  refactoring it and we'd conflict" survives a third thing the rule didn't mention. Unless I said
  otherwise, include these defaults, each with its reason:
  - no change to public APIs, database schemas or wire formats beyond what the job needs — other
    code and other teams depend on them;
  - no new dependencies without asking — each one is a maintenance and security cost;
  - no migrations, scripts or writes against shared or production data — they are hard to undo;
  - no secrets in code, logs, specs or commits.
  For visual work, name the styles you don't want ("no pill-shaped buttons, no off-white
  background").
  Close with: *Make routine judgment calls yourself. Ask me only if the answer would change the
  whole result.*
- **Exit criteria** — "Done means: [the specific, checkable end state]", plus the size of the
  deliverable. Concrete enough that "done" isn't a judgment call, and naming **the exact command**
  that proves each criterion (the test, build, lint or type-check you found in Phase 0). Good:
  *"`npm test -- orders` passes, a request for an unknown id returns 404 with the standard error
  body, and `npm run lint` reports no new violations on the touched files."* Weak, to avoid: "done
  when it works", "done when tests pass" (which tests? passing how?).
  For investigation jobs, "done" includes marking anything you couldn't confirm and saying where you
  looked.
  **Slow end-to-end or UI suites:** when I ask for them to pass, the criterion covers only the
  tests added or edited in this job, named by file — not the whole suite, unless I say so.
- **Confirmed decisions** (tech, scope, interfaces). Express interface contracts as code where you
  can — a type signature, an interface stub or a failing test says more precisely than prose what
  the thing must do.
- **Open questions**, split into:
  - **Blockers** — answers that would change the plan's shape (phase order, tech choice, interface
    contract). Planning cannot proceed without these.
  - **Non-blockers** — answers that refine but don't reshape the work.

Then use the `AskUserQuestion` tool with:
- question: "Does this spec capture your intent? Ready to plan?"
- header: "Spec review"
- options:
  - label: "Yes, proceed to planning" — spec is accurate, move to Phase 3
  - label: "No, let me revise" — ask what to change before continuing

Wait for my selection before proceeding.

**After Phase 2:** if any blockers remain, resolve them now — one at a time, same one-question rule
as Phase 1 — until the blocker list is empty. Do not enter Phase 3 with unresolved blockers.
Non-blockers carry forward untouched.

## Phase 3 — Planning

Using the confirmed decisions in `spec.md` (blockers now resolved), produce
`specs/<feature-slug>/plan.md`. Keep it concise — telegraphic style is fine everywhere except the
"Context for the implementer" section. Include:

- **Assumptions** — every non-blocker open question, stated as the assumption you're proceeding on
  ("Assuming X until told otherwise"). Surface these first so they're easy to veto.
- **Context for the implementer** — in full sentences, what your research found that a reader
  starting cold would otherwise have to rediscover: the files that matter and why, with line
  numbers; the existing pattern to copy; what you ruled out and why; surprises in the code.
- Prerequisites (what must exist first)
- Phase order (logical sequence of work)
- Success criteria per phase — derived from the spec's exit criteria, so each phase's "done" rolls up
  to the overall "Done means"
- Effort estimates (rough T-shirt sizing per phase)
- Dependencies between phases
- **Checklist** — end the plan with `- [ ]` per item of work. It is ticked as work is done, with new
  findings added, and it survives context compaction; scrollback doesn't.

If more than one sequencing is genuinely viable, rank two to four of them — by robustness first,
then cleanliness, then lowest effort — in a short table with one line on each one's main trade-off,
recommend one, and ask me with `AskUserQuestion` which to commit to (recommended first).

If planning reveals a non-blocker actually affects the plan's shape, stop, escalate it to a blocker,
and resolve it before continuing.

**After Phase 3:** use the `AskUserQuestion` tool with:
- question: "Does this plan align with your goal? Ready to implement?"
- header: "Plan review"
- options:
  - label: "Yes, ready to implement" — proceed to Phase 4
  - label: "No, revise the plan" — ask what to adjust before continuing

If I select "No, revise the plan", ask what to change and loop back; do not continue to Phase 4.

## Phase 4 — Implementation handoff

Read `model-effort.md`, in the same folder as this file, now. Recommend a model and effort from the
spec and plan as its Steps A and B describe. Then ask me with `AskUserQuestion` the Model and Effort
questions from its Step C, with the recommended option first and labelled "(Recommended)". I may
pick any of them.

Then run the pick as its Step D says:

- **Same model as what is running right now** → implement inline, even if the effort differs. No
  subagent. Read `spec.md` and `plan.md`, execute phase-by-phase, tick the checklist as you go.
  "Running right now" is your own model ID as your session reports it, not the frontmatter's pin.
  Run `echo $CLAUDE_EFFORT` to get your current effort; if it differs from the pick, or comes back
  empty, say so in one line and carry on inline.
- **A different model** → one `Agent` call with `subagent_type: general-purpose`, `model` set to the pick
  and `effort` set to the pick, as Step D describes.

Subagent prompt, for every run — it starts cold, so the spec and plan have to carry everything it
needs. The `Agent` call takes `effort`, and the prompt repeats it:

> AUTO MODE. Work at `<effort>` effort (the one picked in Phase 4): don't over-deliberate routine
> decisions. Read `specs/<feature-slug>/spec.md` and `specs/<feature-slug>/plan.md`, then execute
> the plan phase-by-phase in order, working to the spec's exit criteria and within its guardrails.
> Tick the plan's checklist as you go. You can't ask questions: make routine judgment calls
> yourself. Follow the project's `CLAUDE.md` for how and where to build, run tests and use any
> device, simulator, container or environment. If an action not covered by CLAUDE.md would touch
> shared state (shared database, deployed environment, real device), don't do it: skip that step,
> finish everything that doesn't depend on it, and list it under Needs you. If you'd have to break an
> established codebase pattern, stop and report that instead of doing it. If an exit criterion fails,
> report the job as not done — don't reinterpret the criterion to make it pass. Before the report,
> append a "Decisions" section to plan.md: each non-obvious choice with a one-line reason, and any
> deviation from the plan; if you stop before done, add "Stopped at: <step> — <reason>". At the end,
> report as Phase 5 describes: one pass/fail line per exit criterion, each with the command you ran
> and the key line of its output, then did / found / needs you.

If I send a follow-up mid-run, fold it into the work in progress rather than restarting (for a
background implementer, send it on with `SendMessage`).

When you implement inline, every few calls give me a one-line update on where things stand.

**Decisions log.** Inline or subagent, whoever implements appends a "Decisions" section to
`plan.md` before the report: each non-obvious choice with a one-line reason, and any deviation from
the plan. If the run stops before done, add "Stopped at: <step> — <reason>" — the checklist says
where, not why.

**Fan out — inline runs only.** The "one `Agent` call" above is the handoff: a non-inline pick gets
exactly one implementer subagent, and that subagent works alone (its prompt doesn't fan out). When
you implement inline and the work splits into independent pieces — an audit across modules, a
migration touching many files — you may give each piece its own subagent, on the current model and
effort. Phase 5 says how to check what they report. Don't fan out
anything finishable in a handful of tool calls, and never spawn a subagent to check or verify your
own work.

**A failed check means the job isn't done** — even when you believe the check is what's wrong: the
test encodes old behaviour, the lint rule doesn't fit. Don't redefine done to fit. Stop and report
it as not done, with the evidence and your best explanation, and I'll decide whether the criterion
or the work changes.

**Escalate rather than decide alone** — it's expensive to undo:

- **Diverging from an established codebase pattern.** If the plan turns out to require breaking a
  convention, stop and ask.
- **Crossing a guardrail.** If the job can't be done inside the guardrails, stop and say which one
  is in the way and why.

**Environment** — the project's `CLAUDE.md` decides how and where builds and tests run (which
devices, simulators, containers, databases or credentials). Running the checks it describes is
routine: do it without asking. Anything it doesn't cover that would touch shared state — a shared
database, a deployed environment, a real device someone else may be using — ask first.

## Phase 5 — Report

If a subagent did the work (the implementer or a fan-out piece), check its report before you
accept it: each exit-criterion line must name the command it ran and the key line of its output, and
the changed files must match `git diff --stat`. Then run each exit-criterion command once yourself,
except slow end-to-end or UI suites, and report your own result; for those suites, say the evidence
is the subagent's. For inline work, don't repeat checks that already ran. After a background run this
check happens in the later turn, on whatever model that turn runs.

Say where the result is, then:

1. **One line per exit criterion** — pass or fail, with the evidence: *"`npm test -- orders`: 48
   passed, 0 failed — pass."* If any line fails, open the report with **Not done**, so the failure
   comes first.
2. **Did** — what changed, in one or two lines.
3. **Found** — anything discovered along the way that I should know.
4. **Needs you** — decisions or blockers waiting on me, or "nothing".

Nothing more — no recap of the spec, no summary of the summary.

## Cleanup

Never delete `specs/<feature-slug>/` on your own.

- **Not done** (any exit criterion failed, or work stopped early) → keep `spec.md` and `plan.md`
  as they are: the ticked checklist and the Decisions log (with its "Stopped at" line) are where the
  next run resumes. Say so in the report.
- **Done** → ask with `AskUserQuestion` (header `Cleanup`): "Delete `specs/<feature-slug>/`? plan.md holds
  the Decisions log — keep it if you expect follow-ups." with
  options "Keep them" and "Delete them". On "Delete them", delete `spec.md` and `plan.md`, then
  remove the folder if nothing else is left in it.

## What this command deliberately does not do

Listed here so nobody adds them back later, each with its reason. The model-behaviour notes hold for
the Claude 5 family (late 2026); recheck them for later models.

- **No "think carefully" or "think step by step".** The model thinks before every reply on its own;
  the lines only delay the start of the answer.
- **No request to show its reasoning in the reply.** It can trip safety flags. Ask for "why you
  chose this approach, in three sentences" instead, when it matters.
- **No "verify your work" step.** The model verifies its own work unprompted; instructing it again
  burns tokens for no gain. The pass/fail lines in the report aren't a re-check — they show how the
  checks already run came out.
- **No gates beyond spec review, plan review and the implementer pick.** The interview is the one
  place depth is wanted; after the plan is approved everything runs to completion. (The cleanup
  question comes after the report, so it doesn't gate the work.)
- **No subagent used to verify your own work.** Checking a subagent's evidence before accepting it
  is different: that's the orchestrator doing its job, not second-guessing itself.
- **No interview questions the code could answer.** Phase 0 exists so the deep interview spends
  its questions on what only I know.
