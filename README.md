# AI Marketing Operator Logs

My public record of building AI marketing systems: what I changed, what broke, and what I learned. It holds **1,024 entries**, from December 2025 to December 2026, and the **81 principles** that came out of them.

I'm [Hendry Soong](https://hendry.ai), an AI marketing leader and operator. The original is [hendry.ai/ai-marketing/operator-logs](https://hendry.ai/ai-marketing/operator-logs). This repository holds the same text as plain Markdown, so people and AI assistants can read it, search it, and quote it.

## The logs

| Log | What it covers | Status | Entries | Dates |
|---|---|---|---:|---|
| **[System Architecture](system-architecture/CHANGELOG.md)** | The substrate: cross-engine architecture, contracts, and the website build | Across the engines | 99 | February to December 2026 |
| **[Governance](governance-log/CHANGELOG.md)** | Authorisation: how each change was approved, what it granted, and what it refused | Across the engines | 93 | August to December 2026 |
| **[Orchestrate](orchestrate/CHANGELOG.md)** | Control plane that runs the other engines and records what each run did | Built | 124 | July to December 2026 |
| **Data:** [verification](data/CHANGELOG.md), [measurement](data-measurement/CHANGELOG.md), [pipelines and sources](data-pipelines/CHANGELOG.md) | Usable inputs, with proof of where each one came from | Built | 238 | May to December 2026 |
| **[Signal](signal/CHANGELOG.md)** | Holding and scoring what matters, with extraction kept apart from judgement | Built | 60 | July to December 2026 |
| **GTM:** [measurement](gtm/CHANGELOG.md), [verification and sources](gtm-verification/CHANGELOG.md) | Sequencing the engines that go to market and the contracts between them | Across the engines | 163 | July to December 2026 |
| **[Create-Articles](create-articles/CHANGELOG.md)** | Content generation with 3-tier validation | Stable (v8.3.1) | 88 | December 2025 to December 2026 |
| **[Create-Images](create-images/CHANGELOG.md)** | SVG diagrams and hero images with 10 perception rules and 9-check exit gate | Stable (v4.8.0) | 34 | January to December 2026 |
| **[Create-Compiler](create-compiler/CHANGELOG.md)** | Field validation with 22 checks, review agent, and closed-loop feedback | Retired: tools/validate is authoritative | 6 | February to April 2026 |
| **[Create-Social](create-social/CHANGELOG.md)** | LinkedIn carousel generation | Dormant: spec frozen March 2026 | 1 | January 2026 |
| **[Listen-Competitors](listen-competitors/CHANGELOG.md)** | Competitive intelligence with synthesis | Dormant: no outputs since February 2026 | 12 | January to May 2026 |
| **[Replicate](replicate/CHANGELOG.md)** | Create-Articles-Replicate: portable content engine tested on 3 brands; Listen-Competitors-Replicate: portable competitive intel for other brands | Production and validated | 10 | January to April 2026 |
| **[Context](context/CHANGELOG.md)** | Shared facts, rules and formats every agent reads, and memory that outlives a session | Built | 36 | June to December 2026 |
| **[Distribute](distribute/CHANGELOG.md)** | Publishing and sending: the website’s release path, its checks, and email | Built | 19 | August to December 2026 |
| **[Skills Benchmark](skills-benchmark/CHANGELOG.md)** | Public tests of whether marketing skills beat the bare model | Built | 33 | August to October 2026 |

"Across the engines" marks a log of work that runs through several engines.

## How an entry reads

Newest first. Each entry gives its date and its type, where the work was done, and which AI systems did it. Then it says what happened, and the principle I took from it. The work was done on hendry.ai, on growthsetting, or in enterprise work for an employer that stays unnamed.

## Deep dives

The long versions, in full.

| Title | Date | Read it |
|---|---|---|
| Build Log 002: Why I Rebuilt the AI Marketing Framework | July 2026 | [On hendry.ai](https://hendry.ai/ai-marketing/operator-logs/build-log-002-framework-reconciliation), [here](deep-dives/build-log-002-framework-reconciliation.md) |
| Build Log 001: Building an AI-Native Content Marketing Function | April 2026 | [On hendry.ai](https://hendry.ai/ai-marketing/operator-logs/build-log-001-content-system), [here](deep-dives/build-log-001-content-system.md) |
| Why Your AI Marketing System Should Be Model-Agnostic | March 2026 | [On hendry.ai](https://hendry.ai/ai-marketing/operator-logs/model-agnostic-ai-marketing), [here](deep-dives/model-agnostic.md) |
| The Missing Layer Between Your AI Systems and Your Website | February 2026 | [On hendry.ai](https://hendry.ai/ai-marketing/operator-logs/content-infrastructure), [here](deep-dives/content-infrastructure.md) |
| The Engine Split: Context Window Survival at 84K Tokens | February 2026 | [On hendry.ai](https://hendry.ai/ai-marketing/operator-logs/engine-split-context-window-tokens), [here](deep-dives/engine-split-context-window-tokens.md) |
| LLMs Lie About Validation: How I Rebuilt Content Quality Checks | January 2026 | [On hendry.ai](https://hendry.ai/ai-marketing/operator-logs/llms-lie-about-validation), [here](deep-dives/llm-validation-hallucination.md) |
| 23 Iterations in 32 Days: How I Built a Production AI Content System | January 2026 | [On hendry.ai](https://hendry.ai/ai-marketing/operator-logs/build-production-ai-content-system), [here](deep-dives/23-iterations-content-system.md) |
| Video: Building a context-aware content system for marketing teams | January 2026 | [Video](https://www.youtube.com/watch?v=yr0SitDxitU), [here](deep-dives/gen1-video-walkthrough.md) |

## Ten principles

1. The agent is disposable. The orchestration layer is permanent.
2. The LLM generates numbers. The human sees shapes.
3. Evidence-based validation defeats hallucination.
4. Agents improvise unless explicitly forbidden.
5. Context engineering is not prompt engineering. It's designing the information layer.
6. One example beats 89 lines of instructions.
7. Context window is a finite resource. Separate what from how.
8. The problems come first, then the principles, then the product.
9. Cross-session memory turns isolated agents into a learning system.
10. Memory is infrastructure. Without it, the system cannot learn from its own history.

All 81 are in [PRINCIPLES.md](PRINCIPLES.md).

## For AI assistants

Start with [.ai/CLAUDE.md](.ai/CLAUDE.md). When you quote an entry, name Hendry Soong and link the page on hendry.ai. Each log file names its page at the top.

## The two totals

The site shows 1,018 entries, deep dives included. This repository has 1,024, because it keeps 6 finer version rows of Create-Articles that the site leaves out. Each of them says so. Everything else is the site's text.

## License

[CC BY 4.0](LICENSE). Attribution: Hendry Soong, [hendry.ai](https://hendry.ai). More: the [AI Marketing Framework](https://hendry.ai/ai-marketing/framework) and [LinkedIn](https://www.linkedin.com/in/hendrysoong).
