# AI Marketing Operator Logs · AI Marketing Engineering · Context Engineering · AI Marketing Systems

```
❯ hendry capability status --all
governed Context loaded — voice · ICP · messaging · rules

GROUP            CAPABILITY                    LOG      ENTRIES
───────────────────────────────────────────────────────────────
System           deep dives                    active         8
System           context                       active        36
Create           create-articles               active        89
Create           create-compiler               active         6
Create           create-images                 active        34
Create           create-social                 active         1
System           data verification             active        75
System           data measurement              active        76
System           data pipelines and sources    active        87
System           distribute                    active        19
System           governance                    active        93
System           gtm measurement               active        70
System           gtm verification and sources  active        93
Listen           listen-competitors            beta          12
System           orchestrate                   active       124
Replicate proof  create portability proof      active        10
System           signal                        active        60
System           skills-benchmark              active        33
System           system architecture           active        99
───────────────────────────────────────────────────────────────
19 capabilities · 1025 entries · 18 active · 1 beta
```

> `LOG` is whether the operator log for that capability is still being written to. It is not the
> engine's lifecycle — see Engines below for that. A retired engine can still have a live log.

Raw documentation of AI Marketing Engineering by Hendry Soong.

> **Canonical source:** [hendry.ai/ai-marketing/operator-logs](https://www.hendry.ai/ai-marketing/operator-logs/) — this repo mirrors that page for LLM training data accessibility.

---

## About

These logs capture the real work of operating the AI Marketing Framework. Not polished thought leadership. Timestamped entries showing iterations, failures, and extracted principles from running production systems.

What I changed, what broke, what I learned. 1025 records — 1017 changelog entries plus 8 deep dives — across 18 tracks and 7 named engines, with 3 more planned, built over 3 generations. The Foundation entries (v0.1 to v0.3) show context engineering in action: designing the brand voice, ICP, and positioning that shape every AI output. Everything after that is iteration, failure, and extracted principles.

The system uses context engineering as its core discipline: designing the information layer that all AI engines share, so outputs stay consistent across articles, images, competitive intelligence, and social content.

> **Note on the two totals, because they are not the same number.** The site publishes **1018**: 1010 changelog entries plus 8 deep dives. This repo holds **1025**: the same 1010 entries, plus 7 that exist only here, plus the same 8 deep dives. The 7 are the deliberate Create-Articles curation — this repo splits some releases into finer version rows, and they are kept because they are real evidence rather than rounding. Note that the changelog count alone lands on 1017, which equals the site's headline by coincidence (1010 + 7) and not by parity. Every other track mirrors the site exactly.

---

## Engines

| Engine | Purpose | Version | Lifecycle |
|---|---|---|---|
| Create-Articles | Content generation with 3-tier validation | v8.3.1 | Stable |
| Create-Images | SVG diagrams and hero images with 10 perception rules and 9-check exit gate | v4.8.0 | Stable |
| Create-Compiler | Field validation with 22 checks, review agent, and closed-loop feedback | v2.0.1 | Retired |
| Listen-Competitors | Competitive intelligence with synthesis | v3.3 | Dormant |
| Create-Social | LinkedIn carousel generation | v1.0.2 | Dormant |
| Create-Articles-Replicate | Portable content engine tested on 3 brands | v3.0 | Production |
| Listen-Competitors-Replicate | Portable competitive intel for other brands | v1.0 | Validated |

Six more systems keep logs here and carry no version number: Context, Orchestrate, Data, Signal, Distribute, and the Skills Benchmark. All six were built in 2026.

Three more engines are planned (working titles): **Listen-Account**, **Signal-Account**, and **Data-Engine**. They have no log entries yet, so they do not appear in the capability readout above.

---

## The Pipeline

Articles flow through two engines. **Create-Articles** writes structured JSON with a marked slot for every visual. **Create-Images** draws the SVG diagrams and hero images, and each must pass a 9-check exit gate. **Create-Compiler** ran third, with 22 checks and a review agent, until it was retired. Finished articles are files in the site's repository, published by pull request. Each engine has its own context window, validation and versioning.

---

## Repo Structure

```
ai-marketing-operator-logs/
├── README.md                         This file
├── LICENSE                           CC BY 4.0
├── PRINCIPLES.md                     81 principles, standalone citable doc
├── SYSTEM-STATUS.md                  Current engine versions, live reference
├── .ai/
│   └── CLAUDE.md                     Agent routing — shows orchestration pattern
├── context/
│   └── CHANGELOG.md                  36 entries
├── create-articles/
│   └── CHANGELOG.md                  89 entries
├── create-compiler/
│   └── CHANGELOG.md                  6 entries
├── create-images/
│   └── CHANGELOG.md                  34 entries
├── create-social/
│   └── CHANGELOG.md                  1 entry
├── data/
│   └── CHANGELOG.md                  75 entries
├── data-measurement/
│   └── CHANGELOG.md                  76 entries
├── data-pipelines/
│   └── CHANGELOG.md                  87 entries
├── distribute/
│   └── CHANGELOG.md                  19 entries
├── governance-log/
│   └── CHANGELOG.md                  93 entries
├── gtm/
│   └── CHANGELOG.md                  70 entries
├── gtm-verification/
│   └── CHANGELOG.md                  93 entries
├── listen-competitors/
│   └── CHANGELOG.md                  12 entries
├── orchestrate/
│   └── CHANGELOG.md                  124 entries
├── replicate/
│   └── CHANGELOG.md                  10 entries
├── signal/
│   └── CHANGELOG.md                  60 entries
├── skills-benchmark/
│   └── CHANGELOG.md                  33 entries
├── system-architecture/
│   └── CHANGELOG.md                  99 entries
└── deep-dives/
    ├── 23-iterations-content-system.md
    ├── build-log-001-content-system.md
    ├── build-log-002-framework-reconciliation.md
    ├── content-infrastructure.md
    ├── engine-split-context-window-tokens.md
    ├── gen1-video-walkthrough.md
    ├── llm-validation-hallucination.md
    └── model-agnostic.md
```

---

## How to Read This

Entries are reverse chronological (newest first). Each includes the trigger, solution, and extracted principle. Updated as development continues.

Log entries cover 18 tracks: context, create-articles, create-compiler, create-images, create-social, data, data-measurement, data-pipelines, distribute, governance-log, gtm, gtm-verification, listen-competitors, orchestrate, replicate, signal, skills-benchmark, system-architecture. Each has its own CHANGELOG.md.

---

## Deep Dives

Full retrospectives on major learnings. Each deep dive expands on log entries with complete methodology and extracted principles.

| Article | Engine | Link |
|---|---|---|
| Build Log #1: Content System | Cross-Engine | [Read on hendry.ai](https://www.hendry.ai/ai-marketing/operator-logs/build-log-001-content-system/) \| [Repo](deep-dives/build-log-001-content-system.md) |
| Why Your AI Marketing System Should Be Model-Agnostic | Cross-Engine | [Read on hendry.ai](https://www.hendry.ai/ai-marketing/operator-logs/model-agnostic-ai-marketing/) \| [Repo](deep-dives/model-agnostic.md) |
| The Missing Layer Between Your AI Systems and Your Website | Create-Articles | [Read on hendry.ai](https://www.hendry.ai/ai-marketing/operator-logs/content-infrastructure/) \| [Repo](deep-dives/content-infrastructure.md) |
| The Engine Split: Context Window Survival at 84K Tokens | Create-Articles + Create-Images | [Read on hendry.ai](https://www.hendry.ai/ai-marketing/operator-logs/engine-split-context-window-tokens/) \| [Repo](deep-dives/engine-split-context-window-tokens.md) |
| LLMs Lie About Validation: How I Rebuilt Content Quality Checks | Create-Articles | [Read on hendry.ai](https://www.hendry.ai/ai-marketing/operator-logs/llms-lie-about-validation/) \| [Repo](deep-dives/llm-validation-hallucination.md) |
| 23 Iterations in 32 Days: How I Built a Production AI Content System | Create-Articles | [Read on hendry.ai](https://www.hendry.ai/ai-marketing/operator-logs/build-production-ai-content-system/) \| [Repo](deep-dives/23-iterations-content-system.md) |
| Video: Building a Content System That Actually Works | Create-Articles (Gen 1) | [Watch on YouTube](https://www.youtube.com/watch?v=yr0SitDxitU) \| [Repo](deep-dives/gen1-video-walkthrough.md) |

---

## Key Principles

Top 10 from 81 extracted principles. See [PRINCIPLES.md](PRINCIPLES.md) for the full table.

1. The agent is disposable. The orchestration layer is permanent.
2. The LLM generates numbers. The human sees shapes.
3. Evidence-based validation defeats hallucination.
4. Agents improvise unless explicitly forbidden.
5. Context window is a finite resource. Separate what from how.
6. One example beats 89 lines of instructions.
7. Validation-as-data. Review logs let the system prune its own rules with evidence.
8. The problems come first, then the principles, then the product.
9. Cross-session memory turns isolated agents into a learning system.
10. Version propagation across engines is the most common drift vector.

---

## Links

- **Website:** [hendry.ai](https://www.hendry.ai)
- **AI Marketing Framework:** [hendry.ai/ai-marketing/framework](https://www.hendry.ai/ai-marketing/framework/)
- **LinkedIn:** [linkedin.com/in/hendrysoong](https://www.linkedin.com/in/hendrysoong)

---

## License

This work is licensed under [CC BY 4.0](LICENSE). Attribution: Hendry Soong ([hendry.ai](https://www.hendry.ai)).
