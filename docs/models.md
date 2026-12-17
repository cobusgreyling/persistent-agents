# Models

The five primitives are infrastructure. They do not supply judgment. Judgment is the model: when to wake someone, what is worth writing down, when a feature is actually done, when to stay quiet.

Anthropic’s always-on essay gives two reasons the pattern became practical. Newer models are more reliable at reading intent and at knowing when to check in. And long-horizon work got cheaper faster than short work. On one long-horizon coding benchmark, Opus 5.5 cost 78% less per solved task than Opus 5, against 40% less on typical workloads. The citation in the essay is Anthropic’s own note on [optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence).

This page stays with measurements Anthropic published. Third-party leaderboards move every week and are not reproduced here. When you pick a model, re-read the primary pages in [Sources](sources.md) and price a real run, not a slogan.

Reviewed 17 December 2026.

## What a persistent agent asks of a model

| Ask | Why it matters | What “good” looked like in Anthropic’s tests |
| --- | --- | --- |
| Judge salience | Memory that stores everything becomes a second job. | Fable 5 kept 10 Pokémon files and earned four badges. Sonnet 3.7 kept 413 files and earned one, then spent steps reorganizing files instead of playing. |
| Close a learning loop | A note that is an untested guess poisons the next session. | Opus 5, Opus 5.5, and Sonnet 5.5 wrote a rule, why it was trusted, and the traps. Sonnet 4.6 mostly wrote guesses, until it was told to read and test them. |
| Read memory without being told | Injected context is useless if the model does not use it. | Sonnet 5 read memory before answering on 9 of 10 CL-Bench questions. Sonnet 4.6 did so less than half the time. |
| Accept a block and find another way | Permissions only work if a refusal is information. | Auto mode’s classifiers block a dangerous action so the model can try a safer one. |
| Know when to say nothing | The outbox is a product. | The always-on essay treats “nothing to send” as a normal end of a run. |
| Leave a clean handoff | The next session has an empty context. | The long-running harness: one feature, a commit, a progress note, a passing end-to-end check. |
| Work cheaply for a long time | The agent is unattended. Cost is per solved outcome, over many runs. | Opus 5.5 versus Opus 5 on the long-horizon coding comparison above. |

## The same memory, very different gains

CL-Bench 1.0 database task, mean reward. Fresh session per question, one persistent memory directory. Source: [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory).

| Model | No memory | Memory | What changed |
| --- | --- | --- | --- |
| Opus 5.5 | 0.655 | 0.838 | Closed the loop, as Opus 5 did. |
| Sonnet 5.5 | 0.644 | 0.833 | Closed the loop. |
| Opus 5 | 0.564 | 0.828 | First of this set to write rules, evidence, and traps. |
| Opus 4.7 | 0.383 | 0.700 | One reference document, facts marked checked or not. |
| Sonnet 5 | 0.306 | 0.610 | Marked answers confirmed, wrote corrections. Read memory unprompted. |
| Sonnet 4.6 | 0.330 | 0.364 | Untested theories, often without reading the files. |
| Sonnet 4.6, plus “read and test” | 0.330 | 0.641 | Steering nearly doubled the memory score. |

A harness rule that helps a weaker model can tax a stronger one. “Record only failures” cut Opus 5’s memory gain by 0.234 and Opus 4.7’s by 0.150. Anthropic’s current practice, stated in that essay: simple guidance to write a note when a person asks or when something is clearly worth remembering, and leave the judgment to a frontier Claude model.

That is the same direction as their later note on harnesses that now get in the way. [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses) (8 December 2026) argues that structure added to patch older models can add tokens and time once the model no longer has the gap. Read it before you copy a 2025 prompt verbatim onto a 2026 model. The long-running harness’s artifacts (feature list, progress file, `init.sh`, end-to-end check) are still doing a job compaction does not do. The essays do not say to delete them. They say to notice when a rule is compensating for a model you no longer run.

## Cost is part of the model choice

An always-on agent spends its money in short runs, many times, plus whatever you spend on dreaming. Two numbers worth keeping in view:

- The prefix (system prompt, tool definitions, injected memory) is paid on every run. Keep it small and cache it. Anthropic recommends both in the always-on essay.
- Long-horizon tasks benefited more from the cheaper Opus 5.5 generation than typical workloads did, on the benchmark they cite (78% less per solved task versus Opus 5, against 40% less typically).

Price the dreaming pass separately. The Stainless wiki ran 128 sessions over a corpus of about 420 million tokens. That is a research setup, not a default. Dream on a cadence tied to what the memory is for, not on every wake.

## A way to choose

1. Name the job’s time scale. One long coding effort points at the [long-running harness](long-running-harness.md). A standing responsibility that wakes on events points at the [five primitives](five-primitives.md). Many products need both.
2. Check whether the model writes memory a later session can act on, on a task that resembles yours. The CL-Bench shape (fresh session, persistent files, a revealed right answer) is a useful private eval even if you never touch the public bench.
3. Check the failure where it stores what it could have looked up. If the memory directory grows with screen state, the model is spending the next session searching its own notes.
4. Match steering to the model. Frontier models in Anthropic’s tests did better with a goal for memory than with a procedure. Older models needed “read this before you answer” and “test the theory.”
5. Price a week of unattended runs, including the quiet ones that send nothing, and one dreaming pass. The cheaper long-horizon model is the one that still does the job at that weekly cost.
6. Keep permissions outside the model. A stronger model is not a credential store. The proxy, the block list, and the deferred call stay in the harness no matter which model you slot in.

## Models named in the primary sources

So a search for the model finds the context it was measured in. Availability and prices change. Confirm them with the lab.

| Model | Where Anthropic uses it in these essays |
| --- | --- |
| Claude Opus 5.5 | Long-horizon cost versus Opus 5. CL-Bench with memory at 0.838. Pokémon: small goal notes, beat the game. |
| Claude Opus 5 | First in the CL-Bench set to close the memory loop (0.828). Wiki-building agent on the Stainless corpus. |
| Claude Sonnet 5.5 | CL-Bench with memory at 0.833. Closed the loop. |
| Claude Sonnet 5 | CL-Bench 0.610. Read memory unprompted on 9 of 10. |
| Claude Opus 4.7 | CL-Bench 0.700. Consolidated notes, marked facts checked or not. |
| Claude Sonnet 4.6 | CL-Bench 0.364 with memory, 0.641 when told to read and test. |
| Claude Fable 5 | Pokémon: 10 files, four badges, plans and tested rules in memory. |
| Claude Sonnet 3.7 | Pokémon: 413 files, one badge. The cautionary memory directory. |
| Claude Opus 4.5 | The model named in the November 2025 long-running harness essay as still failing a high-level “build the app” prompt without the initializer and the feature list. |

Other labs ship models that can sit in the same harness. This guide does not rank them. The questions in the table at the top of this page are the ones to ask whichever model you bring. The primitives do not change when the model does. The amount of steering in the harness does.
