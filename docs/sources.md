# Sources

Primary pages this guide is built from. Quotes and figures in the other pages come from these, and from nowhere else. Reviewed 17 December 2026.

## Anthropic, the architecture

| Page | Date | What this guide takes from it |
| --- | --- | --- |
| [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents), William Hu | 13 November 2026 | The five primitives, the run/session cycle, the definition of agentic AI architecture, Managed Agents’ split of what is hosted, the Opus 5.5 long-horizon cost comparison. |
| [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), Lance Martin | 6 November 2026 | The four memory layers, dreaming, CL-Bench numbers, the Pokémon memory directories, the wiki experiments. |
| [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Justin Young | 26 November 2025 | Initializer and coding agent, feature list, progress file, `init.sh`, one feature at a time, end-to-end testing. |
| [Scaling Managed Agents with stable interfaces](https://www.anthropic.com/research/managed-agents) | 8 April 2026 | Session, harness, and sandbox as separable interfaces. |
| [Building effective agents](https://www.anthropic.com/research/building-effective-agents) | 19 December 2024 | The core loop the always-on essay says is unchanged. |
| [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses) | 8 December 2026 | Harness rules that patched older models can cost tokens once the model has moved on. |
| [Building effective agent automations](https://claude.dev/blog/building-effective-agent-automations/) | Linked from the always-on essay | Anthropic’s getting-started path for a scheduled Managed Agent. |
| [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) | Cited by the always-on essay | The long-horizon cost comparison the essay quotes. |
| [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) | Product docs | The harness the 2025 essay builds on. Quickstart: [autonomous-coding](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding). |
| [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) and [Claude Code memory](https://code.claude.com/docs/en/memory) | Product docs | Memory as a directory of files. The 200-line / 25 KB injected header. |
| [Managed Agents memory](https://platform.claude.com/docs/en/managed-agents/memory), [dreams](https://platform.claude.com/docs/en/managed-agents/dreams), [vaults](https://platform.claude.com/docs/en/managed-agents/vaults), [permission policies](https://platform.claude.com/docs/en/managed-agents/permission-policies), [scheduled deployments](https://platform.claude.com/docs/en/managed-agents/scheduled-deployments) | Product docs | What the hosted path covers. |
| [Sleep-time compute](https://arxiv.org/abs/2504.13171), Letta and UC Berkeley | 2025 | The idea Anthropic cites for dreaming. |

## A neighboring definition

| Page | Date | What this guide takes from it |
| --- | --- | --- |
| [Building Persistent Agents](https://www.langchain.com/blog/building-persistent-agents), Runkle, Moreira, Chase, Drezner | 8 December 2026 | The name “persistent agents,” the four pillars, and the map onto Anthropic’s five. LangChain’s product claims about LangSmith are theirs. |

## How to keep this guide honest

When a number in this repo disagrees with the linked page, the linked page wins. Models get replaced. If you cite a figure from here, cite the primary page and the date on that page, not this repo’s review date alone.

This guide paraphrases. It does not reproduce the essays. The essays remain their authors’ and their publishers’.
