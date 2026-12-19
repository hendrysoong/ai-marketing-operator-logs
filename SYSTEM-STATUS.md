# System status

> Where each engine stands, from the Engines table on [hendry.ai](https://hendry.ai/ai-marketing/operator-logs). Part of the [AI Marketing Operator Logs](README.md).

| Engine | What it does | Status |
|---|---|---|
| Orchestrate | Control plane that runs the other engines and records what each run did | Built |
| Context | Shared facts, rules and formats every agent reads, and memory that outlives a session | Built |
| Data | Usable inputs, with proof of where each one came from | Built |
| Signal | Holding and scoring what matters, with extraction kept apart from judgement | Built |
| Distribute | Publishing and sending: the website’s release path, its checks, and email | Built |
| Create-Articles | Content generation with 3-tier validation | Stable (v8.3.1) |
| Create-Images | SVG diagrams and hero images with 10 perception rules and 9-check exit gate | Stable (v4.8.0) |
| Create-Compiler | Field validation with 22 checks, review agent, and closed-loop feedback | Retired: tools/validate is authoritative |
| Create-Social | LinkedIn carousel generation | Dormant: spec frozen March 2026 |
| Listen-Competitors | Competitive intelligence with synthesis | Dormant: no outputs since February 2026 |
| Create-Articles-Replicate | Portable content engine tested on 3 brands | Production |
| Listen-Competitors-Replicate | Portable competitive intel for other brands | Validated |
| Skills Benchmark | Public tests of whether marketing skills beat the bare model | Built |

**Retired** means another tool took over its job, and its log stays as history. **Dormant** means it has produced nothing new since the date given.

## In numbers

- Entries: 1,024, of which 1,016 are in the log files and 8 are deep dives.
- The site shows 1,018. The other 6 are finer version rows of Create-Articles, kept only here.
- Principles: 81.
