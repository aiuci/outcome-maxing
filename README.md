# Outcome Maxing

![Outcome Maxing red 100× logo](assets/outcome-maxing.webp)

A free agent skill for taking a substantial goal all the way to a working, verified result. Define what “done” looks like, find the shortest path that holds up, and test it where the user will actually use it.

[Read the skill](SKILL.md)

## When to use it

- **Ship a workflow end to end.** Find the riskiest assumption, prove one real case, and finish the rest without making the user steer every step.
- **Challenge a roadmap.** Ask what work could disappear altogether, what would have to be true to deliver sooner, and which assumption is cheapest to test.
- **Recover a stuck build.** Reuse what already works, reproduce the smallest failure, and verify that the fix solves the original problem.

100× and divide-by-30 are ways to challenge assumptions, not promises about speed or results. Planning requests stay planning requests.

## Use it in Codex

Clone this repository into your project's `.agents/skills/outcome-maxing` directory:

```sh
git clone https://github.com/aiuci/outcome-maxing.git .agents/skills/outcome-maxing
```

Open the project in Codex and invoke `$outcome-maxing`. For example:

> Use $outcome-maxing to make this import recoverable. If it stops halfway through, reopening the app should let me resume without losing or duplicating records. Prove it with a disposable import.

The skill is a Markdown instruction file with no executable dependencies. It does not grant access, permission to publish, or permission to change project files beyond the request.

## Sources

The [skill](SKILL.md) credits the ambition and roadmap exercises it builds on. This public edition expresses those exercises in its own words.
