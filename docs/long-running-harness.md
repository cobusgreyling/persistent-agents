# The long-running harness

Source: Justin Young, [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Anthropic, 26 November 2025. Code examples live in the [autonomous-coding quickstart](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding).

This is the earlier Anthropic pattern, and it solves a different cut of the same problem. The five primitives answer how an agent sleeps and wakes for many reasons. This harness answers how one job survives a fresh context window. You want it inside any run whose work will not finish before the window fills.

The essay’s picture is a project staffed in shifts. Each new engineer arrives with no memory of the previous shift. Compaction is not enough. Anthropic’s report: even a frontier coding model of that moment (they name Opus 4.5) on the Claude Agent SDK, looped across windows with only a high-level prompt such as “build a clone of claude.ai,” missed a production-quality app.

## Two failure modes

1. The agent tries to one-shot the job, runs out of context mid-feature, and leaves the next session a half-built, undocumented mess.
2. Later, a fresh agent sees that some features exist and declares the project done.

## Two prompts, one harness

Anthropic’s fix is two initial prompts on the same system prompt, the same tools, and the same harness. They are “two agents” only in that sense.

**Initializer, first session only.** Set up the environment every later session will rely on:

- an `init.sh` that can start the app
- a `claude-progress.txt` log of what has been done
- an initial git commit
- a feature list that expands the request into end-to-end behaviors, all initially failing

For the claude.ai clone, that list was more than 200 features, in JSON, because the model was less likely to casually rewrite JSON than Markdown. A feature looks like a description, the steps a person would take, and `"passes": false`. Later sessions may change the `passes` field. The prompt tells them that removing or editing tests hides missing behavior.

**Coding agent, every session after.** Make incremental progress on one feature, then leave the environment clean: descriptive git commit, progress-file update, and no major bugs. Clean means the next session can start a feature without first repairing an unrelated mess.

## Getting up to speed, every session

The coding prompt walks a fixed arrival sequence:

1. `pwd`, and stay inside that directory.
2. Read the progress file and the git log.
3. Read the feature list and pick the highest-priority feature that is not done.
4. Read `init.sh`, start the app, and run a basic end-to-end check before writing new code.

If the app is already broken, fix that first. Starting a new feature on a broken base makes the next shift’s job worse.

## Testing is part of “done”

Left alone, the model marked features complete after unit tests or a `curl` against the dev server, including features that did not work end to end. Prompted to use browser automation and to test as a person would, it found bugs the code did not show. The essay’s tool was the Puppeteer MCP server. Some bugs remained invisible to it, including browser-native alert modals.

## The four failures, and the artifact that answers each

| Failure | Initializer leaves | Coding session does |
| --- | --- | --- |
| Declares the project done | A JSON feature list, every item failing | Reads it. Works on one feature. |
| Leaves bugs or undocumented work | A git repo and a progress file | Reads both, smoke-tests, commits, updates the log. |
| Marks a feature done early | The feature list, with steps | Verifies end to end, then flips `passes`. |
| Spends the session learning how to start the app | `init.sh` | Runs `init.sh` first. |

## How it maps onto the five primitives

| Harness artifact | Primitive it is doing |
| --- | --- |
| The next session starting at all | A timer or a queue. In the quickstart, a driver loop. In an always-on agent, an inbox event. |
| Feature list and progress file | Task-progress memory. The part a fresh context must load. |
| Git history | A log the next run can look up, so memory does not have to transcribe the diff. |
| “Do not delete tests” | A permission, or a hard instruction, on a file the agent would otherwise “helpfully” edit. |
| The commit message and the progress update | The write-back at the end of the run. The outbox, for this job, is often just the commit. |

The initializer is the first run’s special case: it writes the memory the later runs depend on, before any feature is attempted.

## What the essay left open

Whether one general coding agent is best, or whether a testing agent, a QA agent, and a cleanup agent would do better on their slices. And whether the same artifacts work outside full-stack web apps, in research or financial modeling. The artifacts are not web-specific. A feature list is a definition of done that a later session cannot quietly shrink. A progress file is a shift note. `init.sh` is “how to tell if the world still works.”
