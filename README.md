# alfy-prompting

A Claude Code plugin for technical work in any code repository: a spec interview, then a spec, then
a plan, then implementation — with you approving the spec and the plan, and picking the model and
effort that implement it.

## What it does

1. **Research first.** Reads the repo — `CLAUDE.md`, README, build/test/lint setup, the code
   involved, recent history — before asking you anything.
2. **Shows a four-block table** — the job, the why, the guardrails, the exit criteria — pre-filled
   as far as research got, with gaps marked.
3. **Interviews you on the gaps only**, one question at a time (zero questions is fine).
4. **Writes `specs/<feature-slug>/spec.md`** and asks you to approve it.
5. **Writes `specs/<feature-slug>/plan.md`** with a checklist and asks you to approve it.
6. **Recommends a model and effort** for implementation, then runs your pick — inline, or as one
   subagent.
7. **Reports** one pass/fail line per exit criterion, then did / found / needs you.

## Commands

| Command | Spec & plan run on | Use for |
|---|---|---|
| `/alfy-prompting:medium <task>` | Opus 5.6, `medium` effort | everyday tasks |
| `/alfy-prompting:high <task>` | Opus 5.6, `xhigh` effort | hard or high-stakes tasks |
| `/alfy-prompting:max <task>` | Opus 5.6, `max` effort | the hardest, highest-stakes tasks |

The effort above applies only to the spec and plan. Implementation runs on the
model you pick in the handoff: a different model gets a subagent at the effort you pick; the same
model continues inline at the session's current effort.

Questions, reviews and investigations skip the spec, plan and implementation: you get a report and
no files are written.

The commands are slash-only (`disable-model-invocation: true`): Claude won't start them on its own.
Type the command first in your message and attach files after it. Because the commands are
slash-only, one typed after an `@file` or other text is not run at all: Claude is never told it is
a skill.

**Fast path:** if you already know all four blocks, pass them and the interview shrinks to the real
gaps:

```
/alfy-prompting:medium job: unknown order ids return 404, not 500 / why: mobile client crashes on 500 / g.r: only api/orders/ / e.c: npm test -- orders passes, lint clean on touched files
```

## Install

From GitHub:

```
/plugin marketplace add vilapuigvila/alfy-prompting
/plugin install alfy-prompting@alfy-prompting
```

Or, to try it locally: `/plugin marketplace add /path/to/alfy-prompting`.

## Requirements and assumptions

- **Claude Code, interactive.** Every question goes through `AskUserQuestion`, so it does not work in
  non-interactive runs (`claude -p`, CI).
- **Implementation subagents run in the background by default** in interactive and desktop sessions;
  the report arrives when they finish (progress: `/tasks`). To make Claude wait instead, set
  `CLAUDE_CODE_FORK_SUBAGENT=0` in `settings.json` (it turns fork mode off everywhere) and ask it to
  wait.
- **Claude 5 models.** The commands pin `claude-opus-5-6` in their frontmatter, and the handoff
  offers Sonnet 5.6, Opus 5.6, Fable 5.2 and Haiku 5.5. If your plan or provider (Bedrock, Vertex, a
  team policy) uses other model IDs, edit `model:` in `commands/*.md`. Opus 5.6 also requires 30-day
  data retention unless your organization is eligible to use it with zero data retention; if you
  can't meet that, pin `claude-opus-5-5` instead.
- **Your project's `CLAUDE.md` is the source of environment rules** — how to build, which test
  command to run, which simulator/container/database to use. The plugin carries none of that; put
  it in the project.

## Files it creates

`specs/<feature-slug>/spec.md` and `plan.md` in your repo. They are kept when the job isn't done
(the plan's checklist is where the next run resumes) and deleted only if you say so at the end.
Whoever implements appends a "Decisions" section to `plan.md` — each non-obvious choice with a
one-line reason, plus "Stopped at: <step> — <reason>" if the run stops early — so follow-up
questions and later sessions can use it. Deleting the folder deletes that log.
Decide whether your team commits them or adds `specs/` to `.gitignore`.

## Customizing

- `docs/workflow.md` — every phase. The section *What this command deliberately does not do*
  explains omissions that are on purpose; read it before adding steps.
- `docs/model-effort.md` — the table that picks a model and effort. Update it when models or
  prices change.
- Default guardrails (no public API/schema changes, no new dependencies, no writes to shared data,
  no secrets) are in Phase 2 of `workflow.md`.

## License

MIT — see [LICENSE](LICENSE).
