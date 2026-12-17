# Two ways to build

Anthropic offers two paths in the always-on essay. The primitives are the same on both. What changes is which of them you operate.

## Custom build

You implement the loop with the Messages API or the [Claude Agent SDK](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk), and you own every store:

| Piece | You run |
| --- | --- |
| Inbox | Table, HTTP handler, one worker |
| Timers | Table, scheduler |
| Memory | Files on a database or object store, plus dreaming if you want it |
| Permissions | Credential proxy, policy, deferred-call hook |
| Outbox | Send tool, or a table plus a dispatcher |
| Session | Transcript store, compaction, resume |
| Harness | The process that calls the model |
| Sandbox | Where code and files actually change |

This is the flexible path, and the one with the most ownership. The essay’s walkthrough assumes it.

## Claude Managed Agents

Managed Agents is the hosted path. Anthropic’s research write-up [Scaling Managed Agents with stable interfaces](https://www.anthropic.com/research/managed-agents) splits the running system into three interfaces that can fail independently:

| Piece | Role | Failure |
| --- | --- | --- |
| Session | Append-only log of what happened. It is not the context window. | Outlives the process. A new harness resumes from the last event. |
| Harness | The brain. Calls the model, chooses what enters the context window, routes tool calls. Holds no durable state. | Replace it. `wake` the session. |
| Sandbox | The hands. Code and files. | Provision another. The harness calls it like any other tool. |

On top of that split, the always-on essay says Managed Agents covers:

| Concern | What is hosted |
| --- | --- |
| Memory | You create a store, seed the instruction files, attach it to sessions. Sync and versioning are hosted. A store can be read-only, which matters when the agent reads untrusted content. Dreaming is in research preview. |
| Reliability | Brain, hands, and session log are separate, as above. |
| Security | Vault for credentials. Permission policies that can block a dangerous action or defer a tool call. |
| Schedules | A scheduled deployment starts a session directly. It does not pass through your inbox. |

You still build, on this path:

- follow-up timers the agent sets for itself
- the event inbox
- the outbox, if you need pacing or retries

A schedule and a follow-up are different timers. Hosting the first does not host the second.

Anthropic’s getting-started pointer: [how to build a scheduled agent with Claude Managed Agents](https://claude.dev/blog/building-effective-agent-automations/).

## One agent first

The always-on essay points at a separate note on subagents: most agents should start as a single agent, and split only when the task is broad enough to justify the extra tokens. A persistent agent with five stores is already a distributed system. A swarm on top of an untested inbox is two untested systems.

Availability while background work runs is a reason people do split: an orchestrator that can still talk, and workers that carry the long task. That split is a product choice about being reachable. It is not a requirement of the five primitives. See [Related framings](related-framings.md).

## A small order of construction

1. One inbox, one worker, one user. A handler that writes a row and returns.
2. Memory files: instructions, an index, a progress file. Load them. Write them before the run ends.
3. Three permission columns, and a proxy so secrets stay out of the sandbox.
4. A send tool. Add the outbox table when you have evidence you need pacing or retries.
5. Timers, once the agent has a reason to wake itself. Follow-ups first, schedules second.
6. Dreaming, once notes exist that have been wrong.
7. A second worker, or a second agent, only when one inbox is the bottleneck you have measured.
