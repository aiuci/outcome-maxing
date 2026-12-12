# Outcome Maxing

**Give Codex a finish line it can prove.**

A free skill for the jobs that usually take five follow-ups: shipping a workflow, fixing a failure that keeps coming back, or figuring out which part of an ambitious plan is actually worth building.

[Install in Codex](#install-in-codex) · [See an example](#try-it-on-a-real-task) · [Read the skill](SKILL.md)

![Outcome Maxing: the red 100× mark, double underline, and checkmark on the black-and-white brand reveal](assets/outcome-maxing-reveal.png)

## Try it on a real task

Your CSV importer works on a clean run. Then the app closes halfway through. Can someone reopen it and finish without losing a row or importing one twice?

> Use $outcome-maxing to make this CSV import resumable. Interrupt it halfway through with a disposable file, reopen the app, and resume through the normal UI. Compare the final row IDs and values to the original. Tell me what you proved and what you couldn't check.

A success toast wouldn't answer that question. Neither would a matching row count if one row were skipped and another imported twice.

## What it asks Codex to do

1. **Define done.** Name the result someone should be able to use and what must still work afterward.
2. **Find the shortest credible route.** Check what already works before building another version. When a plan is too big, ask which step can disappear entirely.
3. **Try to break the result.** Test the normal path and a failure that matters. Report what passed, what failed, and what wasn't tested.

For a planning request, it compares routes and proposes a test without changing files. For an authorized build, it makes the change, checks it through the real workflow, and fixes what the checks uncover. The 100× mark is a challenge to rethink the approach, not a performance claim.

## Matching an existing app

[Outcome Maxing Alignment](references/replay.md) is built into the core skill. For a port or replacement, it traces the original workflow, reuses compatible code and tests, then compares what users see and what gets saved after each step. The first mismatch becomes a regression test.

## Install in Codex

From the root of the project where you want the skill:

```sh
git clone https://github.com/aiuci/outcome-maxing.git .agents/skills/outcome-maxing
```

Open that project in Codex and invoke `$outcome-maxing` with your task. Keep the references folder alongside SKILL.md. The skill uses Markdown and has no executable dependencies.

[Read the complete instructions and source credits →](SKILL.md)
