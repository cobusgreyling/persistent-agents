# Memory layers and dreaming

Source: Lance Martin, [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), Anthropic, 6 November 2026.

The always-on essay says what an agent should store. This essay says how that store is organized, and how an offline pass keeps it from rotting. Read both. They are the same primitive at two depths.

## What counts as memory

Knowledge the model gained from experience, including from people and from tasks, kept between sessions as context it can read later.

Left outside the definition on purpose:

- weight updates
- in-context learning inside one conversation
- compaction

## Four layers

From the bottom:

| Layer | What it is | Who writes it |
| --- | --- | --- |
| Transcripts | A searchable log of the session. The ground truth dreaming checks notes against. | The runtime, automatically. |
| Memory notes | Observations the agent judged worth keeping. | The agent during the session. Dreaming corrects them. |
| Representations | Structured maps built from notes. The example Anthropic develops is a wiki of linked pages. | Dreaming, mostly. |
| Injected context | The small set loaded at the start of every session. | Dreaming promotes into it. The harness loads it. |

Only the top layer is injected. The rest is read or searched when needed. Claude Code’s auto memory follows the same economy: it loads the first 200 lines, or 25 KB, of `MEMORY.md`, and that header is an index to the rest.

A note in the injected layer costs tokens on every session, and a wrong note in that layer is trusted every session. Promoting is the careful operation. Much of dreaming’s job at the top is moving detail back down and leaving a link.

## Dreaming

Letta and UC Berkeley proposed [sleep-time compute](https://arxiv.org/abs/2504.13171): use the idle gap between interactions to reorganize context. Anthropic applies that idea to memory and calls the pass **dreaming**. The hippocampus analogy in the essay is the one they chose: capture quickly during the day, consolidate while offline.

Dreaming can:

- correct a note the transcript contradicts
- write a note the session never got around to
- build a representation, such as a wiki
- promote a few items into injected context, and demote detail
- fill gaps no single session could see: dangling links, duplicates, a missing index
- bias what gets remembered toward a goal, if you tell it what the goal cares about

Claude Managed Agents supports dreaming in research preview, as of the always-on essay’s managed-agents section.

## What Anthropic measured

Figures below are from the essay. They are about Claude, on Anthropic’s setups. They are evidence about which design choices mattered, not a leaderboard to copy into a procurement doc.

### Memory helps when the model can close a loop

On a Continual Learning Bench (CL-Bench) 1.0 database task, each question started in a fresh session. A memory directory persisted. After an answer, the model was told the correct solution and could write a note.

Mean reward, stateless baseline, then with the memory store:

| Model | Baseline | With memory |
| --- | --- | --- |
| Opus 5.5 | 0.655 | 0.838 |
| Sonnet 5.5 | 0.644 | 0.833 |
| Opus 5 | 0.564 | 0.828 |
| Opus 4.7 | 0.383 | 0.700 |
| Sonnet 5 | 0.306 | 0.610 |
| Sonnet 4.6 | 0.330 | 0.364 |

Opus 5 was the first of these to close the loop: a rule, how it knew the rule, earlier answers, and traps. Opus 5.5 and Sonnet 5.5 did the same. Sonnet 4.6 mostly stored untested guesses. Telling Sonnet 4.6 to read its memory before answering, and to test its theories, lifted it from 0.364 to 0.641. Sonnet 5 already read memory before answering on 9 of 10 questions, without that instruction. Sonnet 4.6 did so less than half the time.

Telling a stronger model “record only failures” removed much of the gain: −0.234 for Opus 5, −0.150 for Opus 4.7, −0.020 for Sonnet 4.6. For the models that already judge salience, a fixed rule about what to write was worse than leaving the judgment to the model. For the older model, explicit steering helped.

The essay’s practical guidance matches that split. Tell a frontier Claude model what memory is for. Leave the how to the model. Steer an older model harder, including “read the files before you answer.”

### Store what you cannot look up

Playing Pokémon Red, at about 10,000 steps:

- Sonnet 3.7 wrote 413 files across 225 folders, including a file per battle and per item, and earned one badge. Around step 10,000 it spent 17 steps creating and deleting “master” memory files and took no actions in the game.
- Fable 5 wrote nine files in two folders plus a `global.md`, and earned four badges. It stored plans, strategy, and tested rules. Money and map position stay on screen, so it did not file them.
- Opus 5.5 kept a small folder of the current goal and next steps, rewrote it as it played, and beat the game.

That is the always-on rule, measured: memory holds what the next session cannot read off the environment.

### Dreaming can overturn a wrong note

In Mt. Moon, a note put the PokéCenter on the wrong side. The model walked off a one-way ledge and treated the mountain as finished. Dreaming checked the note against the transcript and rewrote it. With the corrected note, the run reached Cerulean City at action 1,935. The raw-memory run and the no-memory run never did. The raw-memory run dropped off the ledge three times and ended back in Pewter City.

### A wiki is a map, and maps can get as large as the territory

On an internal corpus of about 350,000 files and about 420 million tokens (Stainless), Opus 5 agents built a wiki across dreaming sessions. From 2 sessions to 128:

- wiki-only score on 25 questions rose from 13% to 48% of graded criteria
- the example wiki grew from 103 pages and 766 links to 222 pages and 12,893 links
- wiki plus search rose from 54% to 61%, against 53% for search alone
- using both saved about 20,000 tokens per question

On a set of merger questions in the Harvey LAB benchmark, where more than half the criteria needed several documents, wiki plus judgment scored 87% against 73% for search alone. On a LAB task whose criteria lived in a single document, the wiki showed no clear gain. On another, the wiki grew to 1.77 times the source text and abstracted nothing.

How the wiki was instructed mattered as much as whether it existed. Several agents writing one shared table of contract terms kept 41 of 57 graded facts. One agent per contract, each quoting terms onto its own page, kept 57 of 57. A second dreaming pass closed dangling links and added an index.

## Open questions the essay leaves open

- Write the note during the session, or wait for dreaming? In-session notes are available immediately and they pull attention off the task. Dreaming is cheaper on the task and late.
- How do you keep memory current without rechecking all of it? Dreaming costs compute. The essay suggests focusing it on what is likely to change, or on what is actually read.
- Transcript search may be the foundation, with representations as an index on top. The wiki helped most when search was still there.

## How this sits on the five primitives

Dreaming is not a sixth primitive. It is a scheduled run whose job is memory. It wakes through a timer, reads transcripts and notes, writes memory, and usually sends nothing. The outbox stays quiet. That is the whole architecture, pointed at itself.
