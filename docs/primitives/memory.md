# Memory

Memory is the only continuity an agent has across disjointed runs. Anthropic’s rule of thumb:

> Memory should only hold what the agent can’t look up again. If something already lives in another system, such as an issue tracker, you should save a pointer instead.

The session transcript is not this primitive. A transcript dies when you compact it or start a new session. Memory is the store you keep on purpose, on durable storage, so it outlives the worker.

## Four kinds, for an always-on agent

From the same essay. This is the practical cut: what to put in files.

| Kind | What it holds | When it is loaded |
| --- | --- | --- |
| User instructions | How the agent should behave. The person will not be there to repeat it. | Its own file, at the start of every run. |
| User notes | Role, preferences, corrections. | One file at first. Later, small files behind an index. Load the index every run. Open a file when the run needs it. |
| Past messages | What the agent already told the person, so it does not repeat itself. | A file at the start of the run, or the worker loads the last few messages. |
| Task progress | For each ongoing task: what is done, what is left. | An index at the start. The file for the task in front of the agent, when it needs the detail. |

An example layout Anthropic draws:

```text
instructions.md    loaded every run
index.md           loaded every run
reported.md        loaded every run
notes/             opened when needed
progress/          one file per task, opened when needed
```

Keep that prefix small. It is paid on every run. Prompt caching is how you stop paying full price for a prefix that rarely changes.

## A second cut: four layers

A separate Anthropic essay, [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (Lance Martin, 6 November 2026), organizes the same material as a hierarchy:

1. Transcripts, a searchable event log.
2. Memory notes the agent writes.
3. Representations built from notes, such as a wiki.
4. Injected context, the small layer loaded into every session.

Dreaming, an offline pass, moves material between those layers. That essay is the deep treatment. Read [Memory layers and dreaming](../memory-and-dreaming.md) before you design the store.

## What memory excludes

Anthropic’s definition is narrow, and the narrowness matters. Agent memory is knowledge the model gained from experience and kept between sessions as context it can read later. It excludes:

- changes to weights
- in-context learning inside a single conversation
- compaction, the summary that replaces older turns so work can continue in a fresh window

Compaction is how a long session stays inside a context window. It is not how the agent remembers next week.

## Write it before the run ends

A new session starts with the overhead (system prompt, tools, memory files) plus the events that triggered the run. An existing session also brings its earlier transcript back. When you compact or discard that transcript, detail is gone. The progress file and the notes have to already be on disk.

The long-running coding harness is this rule in a stricter form: a progress file, a feature list, and a git commit, written before the session ends. See [The long-running harness](../long-running-harness.md).

## Read-only memory

When the agent handles untrusted external content, a memory store it can write is a path for that content to become instructions on the next run. Claude Managed Agents lets a store be attached read-only for that reason. If you build it yourself, split instruction files the agent must not rewrite from notes it may rewrite, and treat external content as data.

## Dreaming, in one paragraph

Notes written in the moment are predictions about what a future run will need. Some of those predictions are wrong, and some go stale. Dreaming is a later pass that checks notes against transcripts, writes what the session skipped, builds representations such as wikis, and promotes a few items into the injected layer. It is optional. The four files above are not.
