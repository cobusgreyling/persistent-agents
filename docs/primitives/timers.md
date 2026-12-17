# Timers

Timers are how an always-on agent becomes proactive. Together with the inbox, they let the agent wake when nobody has typed.

A timer does not start a run. A scheduler notices that it is due, writes an event into the inbox, and the worker starts the run the same way it starts any other. That single rule keeps schedules from racing a person’s message on a second code path.

## Two kinds

| Kind | Who sets it | Example | When it fires |
| --- | --- | --- | --- |
| Follow-up | The agent, during a run | Check whether a reply arrived | Mark the timer done |
| Schedule | Usually a person or a developer | A daily brief | Advance the next due time by the recurrence |

They can share a schema. A schedule also stores its recurrence.

## Where they live

Their own durable store, usually a second table, separate from the inbox. The inbox holds only events that are ready to be worked. A follow-up that is three days away is not ready.

## The scheduler’s pass

A scheduler, or a durable execution engine, polls on a fixed interval:

1. Find timers that are due.
2. Mark a follow-up done, or move a schedule’s due time to the next occurrence.
3. Append an event to the inbox and wake the worker.

Do step 2 and step 3 so a crash cannot fire the same follow-up twice or skip a recurrence. The inbox’s own dedupe still applies: give the fired timer a stable event id.

## Follow-ups are the agent’s initiative

A follow-up is the agent deciding it should look again: a deadline, a check on a reply, the next step of a goal that will not finish in this run. That is the mechanism behind “it kept working after I closed the laptop.”

A schedule is a cadence someone else named. Both enter the agent through the same inbox, so the run does not care which kind woke it.

## Managed Agents

Claude Managed Agents can run a **schedule** as a scheduled deployment. That path starts a session directly and does not go through your inbox. Follow-up timers are still yours to build, and they still land in the inbox. See [Two ways to build](../build-paths.md).

## Failure you are designing out

| Failure | What prevents it |
| --- | --- |
| Follow-up lost on restart | The timer row is durable. The process is not the clock. |
| Schedule starts a run beside a live one | The scheduler writes an inbox event. One worker owns the inbox. |
| Follow-up fires twice | Mark it done as part of firing, and dedupe the inbox event. |
| Agent cannot make progress unless someone talks | The run is allowed to set the next follow-up before it sleeps. |
