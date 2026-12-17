![Persistent agents. Five primitives around the model: event inbox, timers, memory, permissions, and outbox.](https://cdn.jsdelivr.net/gh/cobusgreyling/persistent-agents@main/assets/header.png)

# Persistent agents

A field guide to agents that keep working after the chat ends.

An always-on agent is a user experience, not a process that stays awake. It sleeps for long stretches, wakes for a short **run**, does the work, writes down what changed, and sleeps again. What makes that feel continuous is the system around the model.

Anthropic names five primitives for that system. This repo is a map of those five, the memory work underneath them, the earlier long-running harness, and what the model itself has to be good at.

**Unofficial.** Not affiliated with Anthropic or any model lab. Figures are quoted from the linked primary sources and dated. This repo does not host model weights.

Last reviewed against the primary sources on **17 December 2026**.

## The five primitives

Anthropic, in [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents) (William Hu, 13 November 2026):

> The surrounding architecture of an always-on agent has five core primitives: an event inbox, timers, memory, permissions, and an outbox.

| Primitive | Job | Lives as | Driven by |
| --- | --- | --- | --- |
| [Event inbox](docs/primitives/event-inbox.md) | Holds events that are ready to start a run | A durable list, usually one row per event | A single worker |
| [Timers](docs/primitives/timers.md) | Holds follow-ups and schedules until they are due | A store separate from the inbox | A scheduler that writes into the inbox |
| [Memory](docs/primitives/memory.md) | Carries what the agent cannot look up again | Files on durable storage | The agent, during the run, and sometimes an offline dreaming pass |
| [Permissions](docs/primitives/permissions.md) | Decides whether a tool call proceeds, is blocked, or waits | A credential proxy, classifiers, deferred calls | Applied inside the run |
| [Outbox](docs/primitives/outbox.md) | Holds outgoing messages until they are delivered | A table of messages | A dispatcher |

The count is five. A nearby industry paper from LangChain (8 December 2026) uses four pillars instead. Those are a product framing of the same idea, mapped in [Related framings](docs/related-framings.md).

## How a run moves

```mermaid
flowchart LR
  sources["Messages, webhooks"] --> inbox["Event inbox"]
  timers["Timers"] --> scheduler["Scheduler"]
  scheduler --> inbox
  inbox --> worker["One worker"]
  worker --> run["Run, inside a session"]
  memory["Memory"] <--> run
  permissions["Permissions"] --> run
  run --> outbox["Outbox"]
  outbox --> user["Person"]
  user --> inbox
  run --> timers
```

Every run starts from the inbox. The worker opens a new session or resumes one. The agent reads memory, acts inside its permissions, writes memory back, and either sends a message, stays quiet, or asks for approval. A follow-up it sets, or a reply from a person, comes back later as another inbox event.

## Read this repo

1. [What a persistent agent is](docs/what-is-a-persistent-agent.md) — runs, sessions, and the loop underneath.
2. [The five primitives](docs/five-primitives.md) — the architecture on one page.
3. One page each: [inbox](docs/primitives/event-inbox.md), [timers](docs/primitives/timers.md), [memory](docs/primitives/memory.md), [permissions](docs/primitives/permissions.md), [outbox](docs/primitives/outbox.md).
4. [Memory layers and dreaming](docs/memory-and-dreaming.md) — Anthropic’s four-layer memory hierarchy, and the offline pass that keeps it honest.
5. [The long-running harness](docs/long-running-harness.md) — initializer, feature list, progress file, one feature at a time. The 2025 pattern for work that spans many context windows.
6. [Models](docs/models.md) — what the architecture asks of a model, and what Anthropic measured.
7. [Two ways to build](docs/build-paths.md) — custom build versus Claude Managed Agents, and which primitives you still own.
8. [Builder checklist](docs/builder-checklist.md) — the invariants, in order.
9. [Sources](docs/sources.md) — primary pages, with dates.

## A working definition

Anthropic’s definition of the surrounding system, from the same essay:

> Agentic AI architecture is the system design around a model’s agent loop: the components that decide when the agent runs, what it can use and remember, what it’s allowed to do, and how its work reaches people.

LangChain’s December 2026 paper uses “persistent agents” for agents that work toward a goal past any single run, wake when something happens, get better from past runs, and show up across people and surfaces. Anthropic’s essay uses “always-on agents” for the same operational shape: stateful, proactive, unattended between runs. This repo treats those as one subject. The five primitives are the architecture. The goal, and the habit of improving, live inside memory and timers.

## What this repo is for

Use it when you are deciding whether an agent should sleep and wake, which state has to outlive the process, and which model is doing the judging. It is a reading map and a design checklist. It is not an SDK, a harness, or a hosted runtime.
