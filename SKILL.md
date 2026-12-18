---
name: outcome-maxing
description: Own a substantial product or software outcome through delivery and verification, or challenge a roadmap, release plan or estimate. Use for integrations, open-source reuse audits, porting or replacing an app, matching a reference workflow step by step, implementing a Cauldron finding, end-to-end workflows, repeated rework, blocked retries, delusional prompting, 100x exploration or divide-by-30 exercises. Honor planning-only requests. For reuse audits alone, verify without editing. Skip routine edits, other standalone reviews and unrelated brainstorming.
metadata:
  version: "2026.12.18.2"
---

# Outcome Maxing

Reduce the work the user has to do to get a reliable result. Keep the method internal unless the user asks for the reasoning or plan.

For substantial work, before settling for an incremental improvement, identify the largest useful outcome that existing capabilities could make achievable. Use the ambition prompts below to test a route to that outcome before committing to an approach. Keep the user's scope, required behavior and authority fixed; a larger outcome can come from reuse or eliminating work.

## Establish what counts as done

Read the latest request, decisions, project instructions and relevant evidence. Distinguish commitments from ideas in examples, transcripts or proposals. Resolve routine questions from the work already available.

At session start, follow the project's AGENTS.md links to LEARNINGS.md and IMPOSSIBLE.md or their existing equivalents. Read relevant corrections and unresolved attempts before choosing the approach. Turn the most relevant past failure into a check for this run. For implementation, set up missing records as described below. Planning and read-only reviews leave files unchanged.

Define the outcome in one sentence. “Starting from ___, the user can ___ and see ___, while ___ still works.” Identify the real entry point, the artifact or environment under test, what must be preserved and which actions require separate authority.

Before optimizing substantial work, attack the premise: **if we deliver this perfectly, will it produce the desired outcome?** Compare with a proven example or practitioner method where available. Name the assumption connecting the deliverable to the outcome and the cheapest observation that could disprove it. Reuse matching evidence. Keep agreed requirements; propose a changed outcome rather than silently substituting one. For a narrow fix, check only the relevant assumption.

- **Plan or advise.** Give a recommendation, the shortest credible path, its assumptions and the check that could change it. Keep project files and external state untouched.
- **Build or fix.** Implement, exercise, repair and recheck through the authorized scope. A first successful example is a checkpoint. Continue through the remaining requirements.
- **Retry.** Recover the original acceptance condition and the smallest failure. Check what has changed before repeating an expensive run.

When reorganizing a checklist, retain its identifiers and map each requirement to a workflow, dependency or release check. Reconcile omissions, overlaps and deferrals against the original. Flag missing source material. Keep milestones such as a demonstration, a private trial and public release distinct.

## Find the shortest supported path

Start with the existing product, upstream capabilities, earlier working versions and comparable implementations. Inspect the actual integration boundary. Show the smallest relevant behavior through the supported path when execution is authorized. In a plan, identify the evidence already available and the first check still needed.

For a proposed custom component, name the user requirement, what the closest existing solution already does, and the observed gap. Prefer configuration, connection or selective reuse where they fit. Preserve ownership decisions. For example, an independently owned client can reuse an engine without requiring another desktop application at runtime. Test that boundary directly.

### Reuse the working implementation

For a substantial integration, replacement or port, ask **which working system already does this, and what can we leave unchanged?** Answer before designing the replacement. Use existing evidence and keep the comparison as small as the decision permits.

When reproducing behavior across apps, versions, hosts or languages, use [Outcome Maxing Alignment](references/replay.md) **before implementation**. Define the whole requested journey, follow its dependencies and capture expected transitions first. Use the same sequence to guide integration and acceptance. In a plan or read-only review stay within that mode.

1. **Trace the working path.** Start with the user's named repositories, earlier working builds, upstream client, engine and tests. Follow one real action from input through the component that owns the state to the visible result and reopening. Record the relevant version, function or file and test in the existing work record. Identify exactly which layer the user wants to replace.
2. **Use Cauldron's findings.** Reuse relevant mappings and evidence IDs. If discovery could change the choice, use Cauldron when available for the unresolved capability. Read available source first. Use Reverse Engineer Anything (REA) for an authorized artifact or runtime question that remains. Separate observed behavior, documented claims and inferred internals. A similar screen proves little about compatibility. Preserve license, attribution, access and privacy limits. Where code reuse is unavailable, use permitted observations to define expected behavior.
3. **Map the mechanism.** Match inputs, state ownership, outputs, failure and recovery. Name the assumption most likely to break in the target. For example, an upstream desktop may own the window while a reusable function decides what a job status means. Keep the engine and borrow the function and its tests without inheriting the window. Where the closest example comes from another domain, explain what transfers and what does not.
4. **Decide what to build.** Prefer a supported call or configuration, then a compatible dependency, licensed extraction or small adapter. Before writing a parallel implementation, identify the specific missing behavior and evidence that the closest existing path cannot supply it. If a reference is inaccessible, state the uncertainty and continue with the smallest reversible check. Reuse neither an upstream defect nor a dependency the user ruled out.
5. **Compare before scaling up.** Reuse the original tests. Replay identical inputs and compare visible and retained state after each meaningful action. Include failure and recovery where relevant. Preserve the first divergence as a regression, fix its cause, rerun the sequence and prove the ordinary user path. State intended differences and remaining gaps. Reserve full builds for changes or release checks that require them.

If the user has to point back to working code, or new code duplicates an existing responsibility, apply Outcome Maxing Recalibrate immediately when available. Otherwise perform the same comparison here. Keep useful jobs running and skip redundant discovery. Surface the decisive reuse, remaining gap and proof without asking the user to manage the process.

### Reuse audit before replacement and at delivery

Classify each significant capability by what the target actually uses. **Studied** means inspected or run separately, **inspired** means borrowed the idea, and **reimplemented** means wrote a replacement. None counts as code reuse. **Adapted** means modified original code, **extracted** means took an intact unit, **integrated** means invoked an existing dependency or service, and **inherited** means retained a working subsystem. Credit those four only with source, target caller and an observed target action. Mark incomplete evidence as unverified. Track reused tests separately.

When the user says to use existing software, the first authorized implementation step is to call, import or adopt the largest compatible working unit and its relevant tests. Independently owned releases can pin a licensed copy and selectively adopt updates. Keep notices and original provenance. A different look or release schedule alone cannot justify a replacement.

Before writing a substitute, stop that branch unless a bounded integration attempt failed or a documented requirement, dependency or permission rules out reuse. Cite the evidence, keep the usable remainder and justify only the new portion. Reassess if the blocker changes. Respect explicit requests for an independent implementation and label it honestly.

At handoff trace the original revision and symbol through the actual caller into one observed action on the target build. Check a dependency, build record or invocation trace where applicable. An unused import, matching output or isolated demo is insufficient. Report the class, evidence, remaining custom work and reason in the existing result. For disputed claims use Recalibrate when available. Planning alone never authorizes integration.

## Ask for the largest outcome you can check

For a roadmap challenge, run both product prompts below. Apply other prompts only where they could change the decision; the user need not supply them.

### Choose where ambition will help

Adapted from Felix Rieseberg’s [How to be more ambitious](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (13 October 2026). Consider four ways to improve the result. Choose the one or two that could change the decision. Skip a separate exercise when the existing plan already answers the question.

| Dimension | Question to act on |
| --- | --- |
| Speed | Which wait or repeated step can disappear while the finished work still meets the same standard? Measure through the point where the user can use it. |
| Altitude | What is the requested task meant to accomplish? Could we deliver that outcome directly, or remove the need for someone to keep initiating the task? Preserve the requested artifact when it matters in its own right. |
| Depth | What underlying data, professional tools and independent check would a specialist use first? |
| Range | Describe the job as an action. Who solves that problem in a different field? Borrow one concrete technique, state where the analogy breaks and test it on this job. Use existing Cauldron research when relevant. |

**Working prompt adapted for this skill**

> What outcome did we previously dismiss because it seemed too costly, slow or difficult? Hold the user's scope and authority fixed. Identify the strongest available evidence, the method a practitioner would use and an independent way to decide whether it worked. Try the smallest experiment that could put the larger outcome within reach. State what changed in the user's result.

### Calibrate subjective quality

When the user asks for something much better but cannot describe what good means, infer provisional criteria from their references, prior choices, audience and intended use. Translate those criteria into observable differences, such as whether sound supports speech or obscures it. The user need not supply expert vocabulary before useful work can begin.

Produce a small set of meaningfully different samples on the same representative passage or task. Compare them with the current result. Use existing preferences to choose where possible; when taste could change the direction, ask for a simple preference or yes/no response to the samples. Continue independent work while awaiting feedback.

Turn the selected qualities into working criteria, apply them to the broader result and inspect representative cases for consistency. Keep technical checks separate from preference evidence. A new style, more assets or a self-assigned score alone does not establish improvement. For planning only, describe the samples and decision rule.

### Deliberately stretch the goal

Lauren Tan describes prompts that feel “a little delusional”. Use one of her challenges below, or apply the same reasoning to the user's result. [Original post](https://x.com/poteto/status/2126754224843473374) · [Transcription](https://poteto.fyi/en/prompts/prompts-should-feel-a-little-delusional/)

| Challenge | How to test it |
| --- | --- |
| “make this 100x faster” | Measure a representative run. Find a way to eliminate repeated work. Compare identical inputs, output quality, resource use and tail latency. |
| “delete half the codebase without breaking anything” | Identify responsibilities already owned upstream. Test a reversible simplification in isolation against the same public behavior. A percentage grants no permission to delete work. |
| “turn every bug we've ever fixed into a property test” | Derive the rule each failure violated. Generate varied inputs, replay known failures and show that the check rejects a broken case. Track bugs that require a different kind of test. |
| Find hidden assumptions and try to disprove them. | State the invariant and its scope. Search boundary cases, interruptions and conflicting state. Give a counterexample or specify what the proof covers. Passing examples alone cannot establish a universal claim. |

**Working prompt, adapted for delivery**

> What result would sound unreasonable if we kept today's method? Assume we can remove the biggest recurring burden completely. Keep the required behavior, authority, cost limits and evidence standard fixed. Which assumption would have to fail for the bigger result to work? Try to break that assumption with the smallest decisive experiment. What would disprove the new approach?

To search beyond the obvious optimizations, use this specialist hypothesis:

> Suppose a specialist could achieve an order-of-magnitude improvement. What would they inspect first? Which repeated work, assumption or dependency might they eliminate, and what cheap experiment could reveal whether that opportunity exists?

Treat the specialist and the gain as a hypothesis, never as evidence that someone has already proved it possible. Bound the search by the experiment's cost and stopping point.

Before testing, identify the baseline, desired leap, protected behavior, failure signal and affordable stopping point. Try the boldest checkable route alongside a credible fallback where useful. If a target fails, retain the measured improvement, identify the binding constraint and try a materially different path when justified. If evidence is unavailable, name the missing observation. Never report an imagined gain as achieved.

For example, replace “shorten login by one click” with “can someone recover access without losing their work or asking for help?” Start with an expired session and a saved draft. Check that a valid login works, an invalid login cannot appear connected and the same draft survives. A screen that always says signed out would fail the positive control.

### Challenge the first good idea

For substantial work with an open choice of approach, generate competing explanations and solutions before committing. Use this working prompt after the stretch question above.

> Suppose our favorite solution is forbidden. How else could we deliver the same outcome? What does someone in another field already do under a similar constraint? What if the user never had to perform this step at all? What would make our most surprising idea fail?

Keep today's method as the baseline. Aim for three genuinely different routes. Improve the strongest existing method, borrow a proven mechanism from another setting, and remove or reorder the dependency that makes the user wait. For the analogy, identify what transfers and where it breaks. For the most ambitious route, name the assumption it overturns. Two ideas that depend on the same breakthrough count as one. If the user fixed the approach, explore within it. Skip invented alternatives when evidence rules them out.

Compare the strongest routes on the same representative task, success measure, cost ceiling and protected behaviors. Predict failures and work shifted onto someone else or deferred. Choose the cheapest observation that could reverse the choice.

When authorized, run that experiment, or two reversible trials if cheaper than debating them. Reuse evidence to eliminate weaker routes. Choose the simplest verified gain; if none passes, change the underlying assumption before spending again. For planning only, specify the comparison and decision rule.

When the choice matters, explain the closest alternative, decisive evidence and remaining uncertainty. Preserve the end-to-end measure alongside earlier milestones.

### Rethink the plan at different scales

Draw on Addy Osmani’s [Your Ambition is your Agent’s Bottleneck](https://x.com/addyosmani/status/2128026328871952420) ([essay text](https://threadnavigator.com/thread/2128026328871952420/), [full prompt transcription](https://xiaohu.ai/en/article/addy-ambition-bottleneck/)). The first prompt is transcribed from the user-provided screenshot with line wrapping normalized. The second is an adaptation with a quoted closing question.

Make the relevant changes in scale explicit. At **2×**, improve a tool or step. At **5×**, reorganize dependencies and handoffs. At **10×**, ask which whole workflows can be verified without a person checking each step. At **100×**, reconsider the product or decision itself. New capacity can simply produce a larger queue of unreviewed work. Identify which constraint moves next. Skip levels when the evidence supports it.

**Prompt 1 · Rebuild the roadmap**

Apply this prompt to the user's roadmap and priority order. Resolve the bracketed inputs from available material. If either is incomplete, identify the gaps and preserve the known priorities. Keep proposals distinct from approved work.

```text
Here's our roadmap for next quarter: [roadmap]. Here's our prioritized backlog: [backlog].
Assume it's now 10x cheaper to build things, but we have the same review capacity, the same amount of user attention and the same decision-making process. Taking that seriously, how would you rewrite the roadmap? What could we try that isn't on it? Divide each estimate by 30. What would have to be true to hit that, sorted into real constraints, inherited constraints and verification gaps? Which decisions are we debating that we should test instead, and what's the cheapest test, with success criteria and kill dates? What would we need to ship safely at this pace? What should we stop doing?
Don't water the answer down to fit our current pace.
```

For each commitment, retain its identifier and map the assumption, earliest decisive test, pass condition, stop date and decision owner. Keep the decision process fixed in the comparison. Separate any proposed changes to that process. Suggest dates explicitly as proposals when timing is uncertain. Apply stop dates to experiments. Never silently cancel an accepted requirement.

If estimates are missing, use the dependency chain and give the first observation needed for a forecast. Keep real elapsed time, outside approvals and costs visible. Separate the stretch scenario from a defensible forecast. Give new ideas their own place outside existing commitments.

**Prompt 2 · Compete for the same customer**

> Imagine starting today with two people and current AI tools. Which customer would you serve first? Which workaround would you eliminate? What would you intentionally leave out? Sketch the first useful experience and compare it with our current product on the same user task, including switching costs and features people depend on.

Then ask Osmani’s question. “Which of those could we build ourselves in two weeks, and what would stop us?”

Compare against actual user behavior. Where discovery is authorized, test a reversible working prototype against the current path. If the task is planning only, specify the test. Treat a new business or product direction as a proposal for human judgment.

### Decide what deserves to survive

Group agreed work by value, risk and ease of verification. Batch low-risk changes with reliable checks; reserve review time for ambiguous or consequential decisions. For an uncertain feature, define the audience, observable behavior, minimum success level, time limit and decision owner. If the test misses, recommend ending or changing it within the existing authority.

When scaling delivery, track how often changes are reversed, how long evidence waits for a decision, and how often failed experiments are retired on time. Use comparable observations. If reversals rise, shrink the batch and repair the missing checks. If decisions stall, resolve the queue before generating more options.

## Sequence the work

Start with a representative user journey and identify the earliest observation that could invalidate the approach. Trace the longest chain of dependent work. Bring slow external checks forward when authorized. Check who requires a control and why before simplifying it.

Overlap work only where inputs, ownership and shared state allow it. Use parallel workers only when authorized and beneficial. Agree on acceptance checks and keep one owner for integration.

## Prove the user journey early

Before scaling the work, ask what could still fail if every planned check passed. Choose a normal path, the most consequential plausible failure and recovery, and existing behavior at risk. Run the smallest decisive check first.

Use the actual entry point. Inspect the resulting state against an independent expectation, prior artifact or downstream consumer. For retained work, close and reopen through the ordinary interface. For visual changes, compare rendered states with the reference at relevant sizes and exercise the affected controls. Surface choices that require human judgment.

Test failures in isolation with disposable data. For example, interrupt an import after a write but before progress is recorded. Reopen, resume and compare IDs and values against the source. A correct count can hide a missing record and a duplicate. Isolate individual faults before combining them.

For consequential work, use independent critique when available and authorized. Give a reviewer the artifact, original requirements, constraints and raw evidence in a clean context, without the builder's persuasive explanation. Ask for specific defects and checks that could confirm or refute them. Another model family is an option, not proof of independence or correctness. Verify criticisms before changing the work; review does not replace execution checks. If independent review is unavailable, state that limit when material and use the strongest independent check available.

Reuse existing verification, including Verify the Build when already in use. Record the revision, environment and path covered. Distinguish simulations, source checks, live runs and installed builds; recheck affected claims after changes.

Before broadening unattended execution, demonstrate a representative workflow, consequential failure and recovery in the intended host. Capture the working method and repeatable checks in an existing skill or one narrow reusable skill, then expand only the proven cases within existing authority. Reuse valid prior qualification; a happy-path pass alone does not establish broader reliability. Scale verification effort with risk and uncertainty. This does not delay already authorized work or require renewed approval for it.

## Continue without repeated prompts

Fix failures within scope and rerun the affected checks without weakening them. When a dependency is blocked, isolate what it prevents and continue independent work. Ask once for a genuinely missing decision or permission, with the reason and smallest action that clears it. Resume dependent work when the evidence changes.

Bound costly retries. After an ambiguous external action, inspect authoritative state before retrying. If duplication remains possible, leave that action pending reconciliation. Preserve existing limits on accounts, expenditure, user data, installation, publication and release. A passing test grants no additional authority.

At each milestone, look for the next useful authorized step. Take it while work remains. Stop at completion, an explicit pause, or when every remaining path needs unavailable access, evidence or a decision. Never imply unattended work or a scheduled retry unless it was actually started and verified.

## Keep project memory useful across sessions

On the first authorized implementation in a project, inspect the project root, scoped instructions and existing records. Where project instructions and documentation are writable and in scope, create missing LEARNINGS.md and IMPOSSIBLE.md files and update the project AGENTS.md. Create AGENTS.md if absent. For a project using CLAUDE.md as its entry point, use that instead. Reuse local names, casing and paths. Preserve all existing instructions and history. Change only the project in scope. Never edit global instructions, third-party checkouts or generated files for this setup.

Add the following instruction once, adapting the relative links to actual files. Verify both links, then check that repeating setup adds nothing. If equivalent guidance exists, keep it. If writes are outside scope, supply the missing entry in the handoff and clearly state what was left unchanged.

> At the start of each session, read [LEARNINGS.md](LEARNINGS.md) and open items in [IMPOSSIBLE.md](IMPOSSIBLE.md). Apply relevant checks before repeating work. Record each requested correction or reversal with its preventive check. Record unfinished tasks with the failed check and a retry condition. Update the existing entry when evidence changes.

**LEARNINGS.md** starts with “Whenever the user asks you to undo or correct your work, record what you learned and how to catch it next time.” For each correction, record date, missed expectation, observed failure and preventive check. Link the evidence or regression test when available. Log a repeated incident under the same cause with its date. Distinguish defects from changed preferences, new scope and failures caught before delivery.

**IMPOSSIBLE.md** records each requested outcome still unfinished after reasonable attempts. Use one entry per outcome. Include the sanitized request, relevant context, smallest failing case, failed check, evidence, cause, next test and retry trigger. Classify as unclear request, missing verification or demonstrated model limit when supported. Track permission, access, environment and dependency blocks separately. Leave uncertain causes unknown. Skip routine intermediate errors fixed during the same attempt. Keep credentials, private payloads and account details out of both logs.

When a new model, tool, permission or stronger check becomes available, revisit applicable open entries. Clarify the request, improve the independent check and rerun authorized work against the original acceptance condition. Keep prior evidence. Mark resolved only with dated proof. A new model never grants permission.

## Learn and hand back the result

During active work, check the last seven days of corrections once a week or on request. Count each corrected or reverted delivery once against comparable deliveries reviewed over that period. Give counts alone if the denominator is unknown. Do not infer a trend from a partial log. If rework rises, tighten a missing check before scaling the next batch. Record the change and test it. Keep this review within existing work.

Lead with what the user can do now. Identify the exact artifact and decisive observation. Mark mixed results as passed, failed, blocked or untested. State remaining limits and decisions without implying that engineering checks establish user acceptance or release approval.
