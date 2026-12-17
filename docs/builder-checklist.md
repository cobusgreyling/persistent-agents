# Builder checklist

The invariants, in the order they start to hurt if you skip them. Each line is expanded in the linked page.

## Inbox

- [ ] Every source writes a row. Nothing calls the model directly.
- [ ] The handler returns as soon as the row is durable.
- [ ] The worker reads the inbox on wake. The wake signal is not the event.
- [ ] One active worker per inbox.
- [ ] Duplicate deliveries collapse on the source’s id.
- [ ] Pending rows that belong together become one run.
- [ ] A reply or an approval resumes the session. A new subject starts one.

Page: [Event inbox](primitives/event-inbox.md).

## Timers

- [ ] Follow-ups and schedules live in their own table.
- [ ] A timer never starts a run. The scheduler inserts an inbox event.
- [ ] A follow-up is marked done as it fires. A schedule’s next due time advances as it fires.
- [ ] The agent can set a follow-up before the run ends.

Page: [Timers](primitives/timers.md).

## Memory

- [ ] Instructions, an index, and a record of what was already said load every run, and the prefix stays small.
- [ ] Notes and per-task progress are files the agent opens when it needs them.
- [ ] The store holds what the next run cannot look up. Other systems are pointers.
- [ ] The run writes memory before compaction or before the session is dropped.
- [ ] Instruction files the agent must not rewrite are separate from notes it may rewrite. Untrusted content does not become next run’s instructions.
- [ ] Dreaming, if you add it, is itself a scheduled run that usually sends nothing.

Pages: [Memory](primitives/memory.md), [Memory layers and dreaming](memory-and-dreaming.md).

## Permissions

- [ ] Three outcomes exist for every tool: proceed, block, wait.
- [ ] Credentials are injected by a proxy outside the sandbox.
- [ ] A deferred call ends the run, saves the session mid-call, and returns later as an inbox event.
- [ ] The worker can serve other events while a deferred call waits.
- [ ] Tools that act as a specific person are unavailable in a thread other people can see.

Page: [Permissions](primitives/permissions.md).

## Outbox

- [ ] A run may send, stay silent, or ask.
- [ ] Silence is implemented on purpose.
- [ ] A failed delivery can retry without re-running the model, once volume or reliability requires a real outbox.
- [ ] You have an eval for message volume. The agent starts quiet.

Page: [Outbox](primitives/outbox.md).

## Inside a long job

- [ ] The first session writes `init.sh`, a progress file, a git commit, and a feature list that starts entirely failing.
- [ ] Later sessions change a feature’s status field and do not rewrite the tests.
- [ ] A session starts by reading progress, git log, and the feature list, then smoke-tests, then does one feature.
- [ ] “Done” means an end-to-end check, not a unit test and not the model’s say-so.

Page: [The long-running harness](long-running-harness.md).

## Model

- [ ] You have seen this model write a note a fresh session can use.
- [ ] Steering matches the model: a goal for a frontier model, “read and test” for an older one.
- [ ] A week of runs, including silent ones and one dreaming pass, has a price you accept.

Page: [Models](models.md).
