---
model: claude-opus-5-5
effort: max
argument-hint: "<task>"
disable-model-invocation: true
description: "Spec interview → spec.md → plan.md → implement, for technical work in a code repo. Spec and plan on Opus 5.5 at max effort (the hardest or highest-stakes tasks); implementation at the model and effort you pick. Research first, interview only the gaps, spec built on job / why / guardrails / exit criteria, plain did/found/needs-you report."
---
# Spec & plan — max effort

**Read `${CLAUDE_PLUGIN_ROOT}/docs/workflow.md` now and follow it.** It defines every phase of this command; the task is whatever I passed as the argument: $ARGUMENTS

If that path wasn't filled in (it still starts with `${`, or the file doesn't exist), Glob for `**/alfy-prompting/**/docs/workflow.md` under `~/.claude/plugins` and use the newest match. `model-effort.md` sits next to it.
