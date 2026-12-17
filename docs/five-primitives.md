# The five primitives

Source: William Hu, [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents), Claude, 13 November 2026. The page was still the canonical write-up when this guide was reviewed on 17 December 2026.

Anthropic’s sentence:

> The surrounding architecture of an always-on agent has five core primitives: an event inbox, timers, memory, permissions, and an outbox.

Each primitive has its own store and its own invariant. Mixing them is how runs get lost, duplicated, or unsafe.

| Primitive | Invariant |
| --- | --- |
| Event inbox | An event is accepted once, worked by one worker, and retryable if that worker dies. |
| Timers | A timer never starts a run. A scheduler turns a due timer into an inbox event. |
| Memory | Only what the next run cannot look up again. A pointer for everything else. |
| Permissions | Every tool call proceeds, is blocked, or waits. Credentials stay outside the agent. |
| Outbox | The person gets the outcome. Delivery can retry. Volume is tuned, and it starts quiet. |

## The cycle

1. A message, a webhook, or a timer lands in the inbox.
2. The single active worker claims what is pending. It batches events that belong together, so three quick messages become one run and one reply.
3. The worker starts a run in a new session, or resumes the session the event continues.
4. The agent loads a small, cached prefix: system prompt, tool definitions, and the memory files that belong at the start of every run.
5. It acts. Permissions sit on each tool call.
6. It writes back anything the next run will need.
7. It ends in one of three ways: a message in the outbox, silence, or a deferred tool call that asks a person.
8. The dispatcher delivers. A reply, an approval, or a later timer re-enters at step 1.

## Where each one sits

```text
 sources ──► inbox ──► worker ──► run ──► outbox ──► person
                ▲                  │  │
                │                  │  └── permissions (on each tool call)
                │                  └── memory (read at start, write before end)
                │
 timers ──► scheduler ─────────────┘
                ▲
                └── the run may set the next timer
```

Inbox, timers, memory, and outbox are separate stores. The session transcript is a fifth store in practice, but Anthropic does not list it as one of the five primitives. The transcript is the working memory of one session. Memory, in the primitive sense, is what you refuse to trust the transcript to keep.

## What you can buy, and what you still build

Claude Managed Agents hosts the session log, the harness, the sandbox, a memory store, credential vaults, permission policies, and scheduled deployments. A scheduled deployment starts a session directly and does not pass through your inbox.

On that path you still build follow-up timers, the inbox, and the outbox if you need pacing or retries. Details in [Two ways to build](build-paths.md).

## Pages

- [Event inbox](primitives/event-inbox.md)
- [Timers](primitives/timers.md)
- [Memory](primitives/memory.md)
- [Permissions](primitives/permissions.md)
- [Outbox](primitives/outbox.md)
