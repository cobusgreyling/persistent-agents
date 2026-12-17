# Outbox

The outbox is where finished work waits to be delivered. The person gets the outcome, not a live stream of every step.

A chat agent streams tokens because someone is watching the turn. An always-on agent does most of its work in the background. The person was not in the room. They need the result, and a few details, at a volume they will still read next week.

## Three ways a run can end

1. The agent sends a message.
2. The agent decides nothing needs to be said.
3. The agent defers a tool call to ask for permission or more input.

Silence is a successful ending. An agent that reports every wake becomes noise, and noise is how people mute it.

## When a send tool is enough

Most always-on agents can start with a send tool that delivers straight to the person. Add a formal outbox when you need to pace messages, or when a failed delivery has to be retried without re-running the agent.

The formal shape mirrors the inbox:

- a table of outgoing messages
- a dispatcher, a background service, that reads what is pending, decides what to deliver, and sends it

A deferred approval can go through that table, or it can render in your own UI. The person’s answer still returns as an inbox event.

## Volume is a product decision, measured

Anthropic’s advice: build evals for how many messages the agent sends. An agent that sends too many is noisy. An agent that sends too few misses what the person needed. Start quiet, and earn attention.

The eval is part of the primitive. Without it, the outbox is just a queue, and the queue will fill.

## What you are designing out

| Failure | What prevents it |
| --- | --- |
| Person has to watch the run to learn the result | The run ends by writing an outcome, or by choosing silence on purpose. |
| Delivery fails and the work is lost | The outbox row survives. The dispatcher retries. |
| Three wakes, three pings | The dispatcher paces. The agent is allowed to send nothing. |
| The person mutes the agent | Evals on volume. Start quiet. |
