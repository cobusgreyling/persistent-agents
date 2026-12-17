# Event inbox

The inbox is a durable list that every event source writes to, so one worker can start runs without losing an event or starting two runs on it.

Most agents run only when a person sends a message. An always-on agent is also woken by webhooks, scheduled tasks, and background jobs. Letting each source call the agent directly fails in two ways Anthropic names: two events at once start competing runs, and a crash loses the event.

## Smallest shape

Three parts:

1. A durable list of events. A relational table is the usual start. One row appended per event, with a status.
2. A handler, usually an HTTP endpoint, that writes the row and wakes the worker.
3. A worker, a background service, that reads pending rows and starts a run.

Start with one inbox per user. Split further only when you need more parallelism.

## Rules from the essay

**Acknowledge quickly.** Webhook providers treat a slow response as failure. The handler may do a light check. Deeper checks, including prompt-injection screening, belong in the run.

**The inbox is the source of truth.** When the worker wakes, it reads the inbox. It does not trust the payload that woke it. If the worker dies mid-run, a new one claims the same event and retries.

**One active worker per inbox.** Two workers duplicate work or overwrite each other. An event that arrives mid-run is pushed to the next run, folded into the current one, or used to interrupt and restart. Pick one policy and keep it.

**Batch what is already pending.** Several messages in a row become one run, so the agent replies once.

**Dedupe on the source’s id.** The same webhook will be delivered twice. The unique id from the source is what makes the second write a no-op.

## Session choice

An event that continues earlier work, such as a person’s reply or an approval, resumes the existing session. Anything else starts a new session. The worker passes the events into the agent loop, waits until the run finishes, and marks the rows done.

## What the inbox is not

It is not the timer store. A timer that is not yet due does not belong in the list of work that is ready. It is not the outbox. It is not the session log. It is the queue of reasons to wake.

## Failure you are designing out

| Failure | What prevents it |
| --- | --- |
| Lost event | The handler writes the row before it returns, and the row outlives the worker. |
| Duplicate run | One active worker, plus dedupe on the source id. |
| Competing runs | One worker per inbox. |
| Slow webhook, retried forever | Ack first. Verify inside the run. |
| Three pings, three replies | Batch pending rows into one run. |
