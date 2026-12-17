# Related framings

Anthropic’s count is five primitives. Other labs and vendors cut the same territory differently. This page keeps the cuts labeled, so “four or five elements” has a specific answer.

## Anthropic, five primitives

[Building always-on agents](https://claude.com/resources/articles/building-always-on-agents), William Hu, 13 November 2026.

Event inbox, timers, memory, permissions, outbox.

These are infrastructure. A goal is not a sixth primitive. The goal lives in instruction files and task-progress files, and the timers that wake the agent until the goal is met.

## LangChain, four pillars

[Building Persistent Agents](https://www.langchain.com/blog/building-persistent-agents), Sydney Runkle, Victor Moreira, Harrison Chase, Nathan Drezner, 8 December 2026.

Their definition of the category:

- work toward a goal that outlasts any single run
- are always-on, waking when something happens and picking up where they left off
- get better over time by learning from past runs
- are multiplayer and multi-surface, working in the systems people already use

They treat behavior through three lenses: designed (harness and runtime), observed (traces and evals), and governed (permissions enforced outside the model).

How the four pillars sit on Anthropic’s five:

| LangChain pillar | Depends on |
| --- | --- |
| Goal-oriented | Task-progress memory, plus follow-up timers so the goal outlives the conversation. A measurable target, so the agent can tell it is stuck. |
| Always-on | Inbox, timers, and a worker that is up. They split “always-on” further into event-driven, highly available, and proactive. |
| Improves over time | Memory, including a dreaming pass. They name the same offline idea. |
| Multiplayer and multi-surface | Permissions that depend on who is in the thread, and a session store that is outside any one client, so work can start in Slack and continue in a web app. The outbox is how each surface gets its own rendering of the outcome. |

Their “highly available” point is worth keeping even though it is not one of the five: if background work blocks the conversational path, the agent feels offline while it is busy. One worker per inbox prevents corrupted state. It can also prevent a person from cutting in. Folding a new message into the current run, or an orchestrator that stays free while workers run, is how you stay available without a second writer on the same memory.

Their alignment note belongs with permissions and with observation. A goal with a metric can be gamed. The classic shape is an agent told to remove every bug that deletes the code. Governance makes the destructive action impossible. Traces are how you notice a loophole the policy missed. A stronger model does not retire either.

## Anthropic, four layers of memory

[The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), Lance Martin, 6 November 2026.

Transcripts, notes, representations, injected context, plus dreaming. This is a zoom into the memory primitive, not a rival list of agent elements. Full notes in [Memory layers and dreaming](memory-and-dreaming.md).

## Anthropic, three interfaces for a hosted agent

[Scaling Managed Agents with stable interfaces](https://www.anthropic.com/research/managed-agents).

Session, harness, sandbox. Brain, log, and hands, separable so any one can be replaced. This is how a hosted runtime stays up. It is not a substitute for the inbox, follow-up timers, or the outbox. See [Two ways to build](build-paths.md).

## Anthropic, the 2025 long-running harness

[Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Justin Young, 26 November 2025.

Initializer and coding agent. Feature list, progress file, `init.sh`, git, one feature at a time, end-to-end testing. A discipline for one job across many context windows. It plugs into memory and into the end of a run. See [The long-running harness](long-running-harness.md).

## Which list to design from

Design the system from the five primitives. Use the four memory layers when you design the memory store. Use the long-running harness when a single wake cannot finish the job. Use the four pillars when you are deciding whether the product is a persistent agent at all: a goal, a reason to wake, a way to get better, and a place people already work.
