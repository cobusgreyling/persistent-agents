# What a persistent agent is

Two names are in circulation for the same shape of system.

Anthropic’s November 2026 essay calls them **always-on agents**: stateful and proactive, managing context across sessions and taking actions without someone watching. LangChain’s December 2026 paper calls them **persistent agents**: they work toward a goal that outlasts any single run, wake when something happens, get better from past runs, and work across people and surfaces.

Under either name, the model runs the same core loop as any other agent. The essay is explicit that nothing about the loop itself is new. What changes is the architecture around it.

## The loop, and the architecture around it

The core loop is the one in Anthropic’s [Building effective agents](https://www.anthropic.com/research/building-effective-agents): the model looks at context, decides, calls a tool or answers, and repeats until the turn is done.

Around that loop, five primitives decide:

- when a run starts (inbox, fed by messages, webhooks, and timers)
- what survives the run (memory)
- what the run is allowed to do while nobody is watching (permissions)
- how the outcome reaches a person (outbox)

Anthropic’s term for that surrounding design is **agentic AI architecture**.

## A run is short. A session can be long. The agent is asleep in between.

| Word | Meaning |
| --- | --- |
| Run | One stretch of work. An event arrives, the agent finishes the task, and it saves what happened. |
| Session | The transcript of messages and tool calls. A later run can resume it. |
| Asleep | The normal state. No tokens are being spent. |

A run that continues earlier work resumes the existing session. Other events start a new session. If a session grows too long, compact the older turns or start a fresh session. Both drop detail, so anything that must survive is written to memory during the run, before the transcript is summarized or discarded.

## What “always on” does not mean

The process is off almost all of the time. “Always on” describes what a person experiences: the agent notices a webhook, a deadline it set for itself, or a message, and it is there again with the last state intact.

That is why the inbox is a table and the worker is replaceable. A dead worker is not a dead agent. The next worker reads the same inbox and the same memory.

## Two time scales that get conflated

**Across context windows, one job.** A coding agent building an app over many sessions. Anthropic’s November 2025 harness (initializer, feature list, progress file, one feature at a time) is about this scale. See [The long-running harness](long-running-harness.md).

**Across days, many wakes, a standing responsibility.** An agent that watches a mailbox, follows up on Thursday, and remembers how a person likes to be written to. The five primitives are about this scale. See [The five primitives](five-primitives.md).

A persistent agent that does real work usually needs both. The five primitives are the operating system. The long-running harness is a discipline you apply inside a run when the job itself will not fit in one context window.

## What has to be true for the experience to hold

1. Something durable accepts events when the worker is down.
2. The agent can wake itself later, without a person typing.
3. The next run can reconstruct what matters without replaying every old token.
4. Unattended tool calls have a policy: proceed, block, or wait.
5. A person hears the outcome, at a volume they will keep reading.

Those five sentences are the five primitives.
