# Create-Articles

> One of the [AI Marketing Operator Logs](../README.md) by [Hendry Soong](https://hendry.ai). The original is [hendry.ai/ai-marketing/operator-logs/create-articles](https://hendry.ai/ai-marketing/operator-logs/create-articles).

Content generation with 3-tier validation. 88 entries, December 2025 to December 2026, newest first.

---

## Instructions Said Code Is Format 8; the Checker Knew It Is 16

- **Date:** August to December 2026
- **Type:** Fix
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Three rule files told the writing engine that code is text format 8, which is underline, while the checker had the right 16. The error dated from 6 April and left 21 code words underlined on two guides. Nothing compared the two. Eight agents reviewing the engines in August had found the checks sound and the written instructions stale in four places that matter.

**Principle:** Compare written instructions with the checker, because nothing else will notice they drifted.

---

## The Create Compiler Is Retired and the CMS Is Gone

- **Date:** 17 December 2026
- **Type:** Architecture
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The published entry described the compiler as a validator with 22 field-based checks, fed by a headless CMS through its API. That is no longer true. The Create Compiler is retired and the CMS removed. The move from the CMS to files is final. The switch that could bring the CMS back is gone, and a check fails if page code ever imports it again. The last version that still has it is commit ded2043.

**Principle:** Retire the switch with the system, and let a check fail if it returns.

---

## The Owner Saw Dark and Still, Visitors Saw Light and Moving

- **Date:** November 2026
- **Type:** Learning
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The notes said dark was the default, but the live site opens light for every first visitor, and I had judged the new designs in dark only. My Mac also reduces motion, so I never saw the homepage loop moving without end. It broke the design system's own rule and the five-second limit in the web accessibility standard. Every step is now checked in both themes, and motion stops after 4.5 seconds.

**Principle:** Check what visitors get, because your own machine shows something else.

---

## Design Calls: Fix the Idea First and Keep the Rust Faint

- **Date:** August to November 2026
- **Type:** Learning
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Four rounds of polish went into an animated 3D picture of the framework, and each still looked flat. I asked how it was a closed loop, and it had been drawn as a grid. Three times I asked for more impact and got a careful version, so the ambitious version now comes first. I also chose a much fainter rust, 4 percent against Claude's 8, so small rust text reads on it.

**Principle:** Check the idea before the polish, and show the ambitious version first.

---

## 3,742 Lines Counted on 57 Pages Became 11

- **Date:** November 2026
- **Type:** Decision
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

I said lines in boxes, borders and dividers look AI generated. A script opened all 57 English pages at desktop and phone size and counted every line in the reading area: 3,742. They were taken out, leaving 11. Space, type and a faint tint now separate things, and a check fails if a line comes back. An audit's claim of nine figure title styles was really three, because it had counted labels inside the figures.

**Principle:** Count the thing the claim names, and let a check fail if it returns.

---

## All 57 Pages Moved to One Design, Each Step Behind a Switch

- **Date:** November 2026
- **Type:** Feature
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The site's pages moved to one design in five steps: rules, homepage, frame, directories and articles. They went out one at a time on my word, and each page step was tried behind a switch, so the old design stays a setting away. Filling in the mock-ups once erased the other versions, so alternatives now get their own file. The new homepage counts its numbers from the content, and a check fails if they drift.

**Principle:** Move a site in steps behind switches, so the old design stays one setting away.

---

## Nine Days After the New Voice, Claude's Apps Wrote the Old One

- **Date:** 25 November 2026
- **Type:** Learning
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Nine days after the new voice became the rule, Claude's apps still wrote in the old one. The voice skill in my Claude settings was at version 7.0.8 while the master copy was 8.0.0, and nothing warned anyone. An older skill had also written sentences of 28 words, against 11 in the published log. A rule change now counts as done only when every copy agents load has changed, and sentences cap at 30 words.

**Principle:** A rule change is finished only when every copy agents load has changed.

---

## A Speech-Based Voice Guide Beat the Old Rules in Blind Rounds

- **Date:** 10 to 16 November 2026
- **Type:** Decision
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude, Grok

A guide written from my unscripted videos beat the old written rules. In round 1, two writers rewrote four sections from one brief, and I preferred the new guide twice and the old one once, with a tie. A rough count had said the new guide had the fewest opposite lines. It was backwards: 3 in the live text, 1 in the old rules, 6 in the new guide. A local checker now fails drafts on opposite lines and stock phrases.

**Principle:** Trust the reader's ear over a rough count, and write the checker after.

---

## Working Files Mistaken for Originals Would Have Deleted 231 Live Items

- **Date:** 29 to 30 August 2026
- **Type:** Failure
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The engines keep a working file for each article, and agents treated it as the original. Publishing 10 of 12 again would have deleted live text, 231 items on the framework page alone, and the tool would have reported success. Two tools now protect live pages. One refuses any publication that would remove something live. The other rebuilds the working file from the live page and proves it by turning it back into the same page.

**Principle:** Rebuild working files from the live page, and refuse any write that removes live content.

---

## A Rule With Every Article Exempt Checked Nothing

- **Date:** 11 to 29 August 2026
- **Type:** Fix
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The rule that each section opens with a direct answer had been checked since 8 August, yet it held no article, because every existing one was exempt. All 48 published articles now open each section with an answer of 100 to 150 words, 266 sections in all. The first attempt repeated 45% of the paragraph below it. In the second, 27 of 233 openings were rejected. Every number must now be quoted from the source.

**Principle:** A check that exempts everything protects nothing, so count what it actually holds.

---

## One Script Made 28 of the Site's 72 Banned Dashes

- **Date:** August 2026
- **Type:** Fix
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The voice guide bans long dashes, and the site had 72 in 11 of 48 articles. 28 came from the one script that builds the framework page's status table, and fixing its template took the site to 43. A fresh count then found 60 in 17 articles, because nobody had defined what counts. A search pattern for one banned sentence shape hit 42 honest uses, so no voice check was built.

**Principle:** Count what ships, and define what counts before trusting a clean-up list.

---

## Five Lost Checks Came Back as Code, With a Read-Back Publisher

- **Date:** August 2026
- **Type:** Fix
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Five article checks were lost when the old AI-run checking step was retired on 2 July, so an article with placeholder images would have passed. They returned as code in validator 1.4.0. The link checker, which can block a publication, now has 22 tests that run offline. A publishing tool writes an article, reads it back, compares every field, and twice refused to publish half an article.

**Principle:** When you retire a step, list what it checked and move each check somewhere.

---

## Article Engine 8.3.1 Publishes by Writing Files and Reading Them Back

- **Date:** 27 August 2026
- **Type:** Architecture
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The published entry said the article engine publishes headless CMS JSON payloads through an SDK. Version 8.3.1 of 27 August describes publishing as writing files, reading them back and proposing the change. The old route through the database stayed only as a fallback. On 17 December the CMS was removed altogether.

**Principle:** Describe publishing as it is now, and read it back to prove it.

---

## Seven Older Pages Had Never Worked on Phones

- **Date:** 11 August 2026
- **Type:** Learning
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Seven older diagram pages had phone layouts that never worked, because each lacked the one line that tells a phone to use its own width. Their phone rules looked right in the code and never fired. In a new diagram, a status label stretched to 840 pixels and squeezed a column to nothing, and a look at the screenshot passed it. Layouts are now measured inside the page on a small screen, by a script.

**Principle:** Measure a layout on a small screen by script, because code and images mislead.

---

## 17 Executable, 58 Declared, One Rule Retired

- **Date:** 7 August 2026
- **Type:** Decision
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Nothing the engine produces needs a gate before publishing. The live site already names its engines in a footer colophon. So STR-031 came out whole: the rule, the loader, the CLI flag, the validator exception, the checklist row. The ID was retired as DECLARED N/A rather than deleted, so the coverage gate stays truthful. Validator v1.3.0 reports 17 executable and 58 declared rules. Suite back to 28 of 28.

**Principle:** Retire a removed rule ID as declared N/A so the coverage count stays honest.

---

## 13 Regressions for a Gate That Defines No Fields

- **Date:** 7 August 2026
- **Type:** Feature
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

STR-031 blocks any article dated 7 August 2026 or later that lacks a top-level aiDisclosure block. The engine defines none of those fields. It reads spec_version, surface_class, mode and label from the control-plane disclosure spec at check time. Malformed dates and unresolvable specs fail closed. Artifacts dated earlier validate unchanged, since the back catalogue is a later decision. Validator v1.2.0 shipped with 13 new regressions.

**Principle:** Consume the shared spec at check time rather than restating its fields in the checker.

---

## 75 to 300 Words per Citation Leaf

- **Date:** 25 July 2026
- **Type:** Fix
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

CQ-007 needed a clear boundary for articles that nest H3 headings under an H2. The corrected rule measures the leaf. Each leaf carries 75 to 300 visible editorial words, and H2 bridge prose attaches to the first H3 below it. Headings and code do not count. Unsupported nodes now fail closed in the flagship builders. Regressions cover boundaries, nesting, tables, empty leaves and required fields.

**Principle:** Define the unit a rule measures before setting its threshold.

---

## One Inline URL, One Registered Source

- **Date:** 25 July 2026
- **Type:** Feature
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

STR-030 is opt-in and blocking. Every inline URL maps to exactly one registered source, with no spares on either side. Each source binds to a unique section. Records must be canonical HTTPS, and provenance is judged relative to the claim, independent of the legacy credibility tier. Regressions fail closed on both Lexical URL shapes, known aggregators and empty inventories. The 2026 framework article migrated to direct-only-v1.

**Principle:** Bind each source to the claim it supports, one URL to one record.

---

## 20 Stacked Contrasts That Passed Every Word Check

- **Date:** 14 June 2026
- **Type:** Fix
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

A framework draft cleared every banned-word check and still read like a machine. It stacked over 20 contrast constructions on one metronomic rhythm. PAT-021 through PAT-026 went into voice.md v7.0.12: cadence stacking, sentence-length variance, copula avoidance, trailing -ing, puffery, specificity anchors. The reusable gate is 01-RULES/anti-slop.md, wired into validation.md. A do-not-over-strip rule keeps it from flattening honest prose.

**Principle:** Word-level checks miss rhythm. Read the draft aloud before calling it clean.

---

## Headless Native: Legacy CMS to Headless CMS JSON

- **Date:** 5 to 6 April 2026
- **Type:** Release
- **Version:** v8.0.1
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Headless

Major version upgrade. Output changed from legacy CMS HTML fragments to headless CMS JSON payloads with rich text AST. Engine now publishes via SDK. Deleted 4 legacy output files. Created 3 new reference files for the headless contract. Validation rewritten from HTML grep to JSON/AST traversal. Templates updated for rich text output. Reference files replaced with .json golden examples. All v7.9.x content quality rules (voice, structure, semantic, AI-SEO) preserved — only the output format changed. Workflow split into slim orchestrator (~1,200 tokens) + 8 phase files to fix the AI agent's 10K token read limit that truncated everything past Phase 2 during agentic runs.

**Principle:** Changing the output format tests whether your validation rules are coupled to structure or to quality. Ours survived because they check content, not markup.

**Source:** engine:fe3ecba,f04f818

---

## PAT-019: Experience-Counting Pattern

- **Date:** 8 to 10 March 2026
- **Type:** Fix
- **Version:** v7.9.36
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Voice, Validation

New Tier 3 flag-for-review check. Detects LLMs counting personal experiences to manufacture authority ('five times,' 'after the third collapse'). Q18 added to QUICK-CHECK. voice.md bumped to v7.0.9. Triggered by model-agnostic article generated under v7.9.35 containing 'five times' / 'five collapses' in 6+ locations. The examples established the pattern without counting. Exception: counting artifacts/data ('80+ versions') is legitimate.

**Principle:** LLMs quantify experience to signal authority. The count itself is the tell — real operators describe what happened, not how many times.

**Source:** engine:ceb6091

---

## Domain Frequency + Voice Sync + Rule Health Check

- **Date:** 23 February to 2 March 2026
- **Type:** Architecture
- **Version:** v7.9.33 to v7.9.35
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Validation, Voice

Three versions closing gaps found during production compiles. STR-023 Domain Frequency (v7.9.33): BLOCKING structural check — no external domain appears more than twice per article. Triggered by a single domain appearing 4x. v7.9.34 Voice-Validation Sync: PAT-014 Check 7 (inversion variant) added, Q17 PAT-018 anchor bug fix (was silent no-op on HTML), voice shape list expanded. Triggered by edit pass catching 4 voice failures that passed structural validation. v7.9.35 Rule Health Check: cross-engine documentation sync. STR-012 marked superseded by STR-023. Q3 grep aligned to max-2-per-domain. Image-handoff inline SVG section removed (contradicted STR-022). Cheatsheet synced.

**Principle:** Production compiles are the real test suite for upstream engines. Every compile run reveals gaps the generator missed.

**Source:** engine:a48ffc6,7d49300

---

## A 9-Step Table That Overstated the Pain

- **Date:** 28 February 2026
- **Type:** Learning
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Section 1 of the agent-addressable-content article opened with a 9-step table. The table overstated what a single article actually costs to produce. It came out. In went a library-evolution table with five cross-article scenarios, plus the argument for the automation path. Two earlier passes on the same piece fixed a PAT-014 violation and cut filler. The schema wordCount was wrong too.

**Principle:** Do not exaggerate the pain your tool solves. The honest number is more persuasive.

---

## PAT-018: The Ghost Rule

- **Date:** 22 February 2026
- **Type:** Fix
- **Version:** v7.9.32
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Voice, Validation

Article audit found 9 instances of dramatic thesis sentences (“The gap is architectural,” “The differentiator is system design”) in FAQ schema. The pattern existed in voice.md examples but had no validation rule, no grep pattern, no quick-check question. A ghost rule: the system taught the pattern through examples but never enforced it. PAT-018 defined with grep pattern and added to QUICK-CHECK as Q17 (Tier 3 advisory, flag not gate). Absorption Gate (Phase 1.3) now extracts PAT-014 + PAT-018 examples from voice.md to prove comprehension.

**Principle:** If your system files demonstrate a pattern, your validation must check for it. Undocumented patterns become invisible violations.

---

## Absorption Gate + SVG Boundary Check

- **Date:** 22 February 2026
- **Type:** Architecture
- **Version:** v7.9.30 to v7.9.31
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Validation

Two gates added to prevent silent failures. The Absorption Gate (Phase 1.3, v7.9.30): preflight listed messaging.md as “loaded” but the agent never read its contents. Key context (pillars, persona hooks, proof points) was absent from the generated article. New gate requires extracting and outputting specific elements from both rules files and context files after loading. Proves comprehension, not just file existence. The SVG Boundary Check (STR-022, v7.9.31): 7 inline SVGs bypassed Create-Images entirely during Phase 3 generation. Off-brand colours, emoji icons, sub-minimum fonts reached output. STR-022 is now a BLOCKING gate: article output must contain 0 \<svg> elements. All visuals as VIP blocks for downstream processing.

**Principle:** “Loaded” is not “read.” Gates must prove comprehension, not just access.

---

## Compiler Feedback + Profile-Aware Density

- **Date:** 22 February 2026
- **Type:** Architecture
- **Version:** v7.9.28 to v7.9.29
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Feedback

Create-Articles can now receive structured feedback from Create-Compiler. Phase 5 (Compiler Feedback) processes reverse manifests: Tier 0 entries add new STR/PAT validation rules, Tier 2 entries trigger Section-Patch Mode (regenerates a single H2 section without full pipeline re-run). Overflow guard: more than 3 entries triggers a STOP. Separately, Phase 2.7 density formulas are now profile-aware (v7.9.29): visual weight divisors match content profile (thought-leadership: 400, operator-log: 600). Previously all profiles used the same formula.

**Principle:** Downstream quality gates are only useful if they can talk back. Close the loop.

---

## Spec Verification: 7 Hallucinated Claims Caught After Publication

- **Date:** 20 February 2026
- **Type:** Failure
- **Version:** AI-SEO v7.2
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** AI-SEO

The WebMCP article shipped with 7 hallucinated claims about a “Declarative API” with HTML attributes (toolname, tooldescription) that do not exist in the actual spec. The spec is purely JavaScript-based. Also had 3 unverifiable “postMessage” claims. No rule existed to prevent this class of error. Added Part 9 (Emerging Standards and Spec Verification) to AI-SEO rules: when writing about browser APIs or web standards, the official spec must be cited as Strong-tier. Blocks at Phase 2.3 if missing. Retroactive fix: Section 2 rewritten, 2 SVGs rebuilt, FAQ/schema/table/AI-summary all corrected.

**Principle:** When writing about specs, the spec is the source of truth. Not secondary coverage, not demos, not blog posts.

---

## Messaging Framework + Brand Alignment

- **Date:** 20 February 2026
- **Type:** Architecture
- **Version:** v7.9.25 to v7.9.27
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Messaging

Three coordinated changes. Messaging Framework (v7.9.26): messaging.md added as first-class context file. Centralises value proposition, 3 messaging pillars, persona-by-buyer-stage tables, proof points, and hooks by content type. SEM-007 Messaging Pillar Alignment added to validation. ISO 8601 Dates (v7.9.25): date format upgraded from YYYY-MM-DD to full ISO 8601 with time and timezone. Google requires time and timezone for Article and ProfilePage schema. Brand Entity Sync (v7.9.27): Pillar 1 renamed “System Design Over Tools” (was “Architecture Over Tools”). 32 targeted terminology changes across 15 files in 2 engines.

**Principle:** Centralise messaging. When pillars live in 4 files, they drift in 4 directions.

---

## Date Architecture: From Em Dashes to Semantic HTML

- **Date:** 12 to 13 February 2026
- **Type:** Feature
- **Version:** v7.9.22 to v7.9.24
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Schema, Voice

Three versions refining how dates work in articles. Em Dash Generation Gate (v7.9.22): article retrofit produced 5 em dashes despite PAT-001 existing. Root cause: no generation-time prevention rule. Added a generation-time warning matching the opposite-line pattern approach. Also purged em dashes from system file prose (system files are training data). Date Placement Flip (v7.9.23): aligned engine output with live site pattern. “Last updated” before H1, “Published” in footer. Semantic Dates (v7.9.24): moved “Last updated” to after H1 (Google’s recommended byline position). Added \<time datetime> tags on both dates. Triple-layer date consistency: JSON-LD + \<time> attribute + visible text.

**Principle:** System files are training data. They must follow the same rules they enforce.

---

## Both Dates Moved Under the Title

- **Date:** 12 February 2026
- **Type:** Feature
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Version 7.9.21 put both dates where the reader looks first. Published and updated now sit in.post-meta, directly under the title. The footer carries neither. The schema contract was updated to match, so JSON-LD and the visible meta read the same values. Template timestamps were normalised to YYYY-MM-DD.

**Principle:** The structured data and the visible page should read from one source.

---

## Source Registry: Cross-Article Memory

- **Date:** 11 February 2026
- **Type:** Architecture
- **Version:** v7.9.20
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Memory

Each article session started fresh with no memory of previous research. Same sources re-discovered, same failed searches repeated. Built shared/source-registry/registry.md (tracks every external link across articles) and queries.md (tracks search queries with success/failure). Phase 2.1 reads the registry before researching. Phase 4.0.1 appends new data after output. Append-only: future sessions inherit what worked and what didn’t.

**Principle:** Cross-session memory turns isolated agents into a learning system.

---

## Tier-First Sources: Classify During Collection

- **Date:** 11 February 2026
- **Type:** Decision
- **Version:** v7.9.19
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Sources

SEO evolution article shipped with 25% Strong sources. The tier classification happened after collection (Phase 2.6), so the shortfall was discovered after prose was already written. Required 4 source swaps post-generation. Moved tier classification into collection (Phase 2.3). Strong <50% is now a STOP condition before any writing begins.

**Principle:** Classify quality during collection, not after. Left-shift the gate.

---

## Sitemap Auto-Sync

- **Date:** 11 February 2026
- **Type:** Feature
- **Version:** v7.9.18
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Automation

approved-urls.md was manually synced (last: 5 Feb). New articles published after that date triggered false validation flags. Phase 1.0 now auto-syncs from live sitemaps before preflight. Sitemap is source of truth. The whitelist file is a cache, not a maintained document.

**Principle:** Automate from the source of truth. Manual sync processes decay.

---

## Opposite-Line Hard Stop: Generation-Time Prevention

- **Date:** 10 February 2026
- **Type:** Architecture
- **Version:** v7.9.17
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Voice, Validation

Test article contained a long-form opposite-line pattern that slipped validation. Root cause: voice.md examples covered only short-form patterns, Q5 quick-check was out of sync with full PAT-014, and no generation-time self-check existed. Fix: expanded voice.md with long-form examples, added a self-check warning at Phase 3.2 so the agent checks during writing (not just validation), and promoted Q5 to a hard stop. Validation should confirm, not discover.

**Principle:** Generation-time self-checks prevent problems before validation catches them.

---

## Stale Knowledge After Knowledge Cutoff

- **Date:** 10 February 2026
- **Type:** Failure
- **Version:** v7.9.16
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **Topics:** Verification
- **Note:** only in this repository, as a finer version row

Article cited an API feature that was deprecated after the LLM's training cutoff. The LLM confidently wrote about it as current. Fix: mandatory live verification for any technical claim about APIs, libraries, or tools.

**Principle:** LLMs are confidently wrong about anything that changed after training cutoff. Force live verification.

---

## Source Diversity Enforcement

- **Date:** 10 February 2026
- **Type:** Fix
- **Version:** v7.9.15
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **Topics:** Sources
- **Note:** only in this repository, as a finer version row

Three articles in a row used the same 4 sources. Root cause: the agent found sources that satisfied tier requirements and stopped looking. Added diversity rule: no source domain appears more than twice per article.

**Principle:** Diversity requirements must be structural, not advisory.

---

## Published Date + Dual-Date Schema

- **Date:** 10 February 2026
- **Type:** Feature
- **Version:** v7.9.16
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Readers and LLMs need to distinguish “when was this first published” from “when was it last updated.” Added two-line footer with immutable published date. Schema contract: datePublished matches footer, dateModified matches .post-meta. First publication date never changes.

---

## Contrast Pattern Gap

- **Date:** 9 February 2026
- **Type:** Failure
- **Version:** v7.9.15
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

During production article build, two issues passed validation that should have been caught: an opposite-line pattern slipped through PAT-014, and a broken URL wasn’t caught because link liveness checks weren’t enforced as blocking. Expanded PAT-014 with two new checks, promoted STR-020 from advisory to blocking gate, and added curl-based link liveness to quick-check.

**Principle:** Production articles are the real test suite.

---

## Workflow Enforcement: Agent Skipped Everything

- **Date:** 8 February 2026
- **Type:** Failure
- **Version:** v7.9.14
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** LLM Behavior

Asked to write an article, the agent loaded voice.md and a template but bypassed the entire 7-phase workflow: no preflight checklist, no source verification, no validation, no image handoff. Root cause: CLAUDE.md routed to a directory (“Load create-articles/system-files/”) which the agent treated as a buffet, cherry-picking files instead of following the prescribed sequence. Fix: CLAUDE.md now names exact workflow files. Mandatory first output is the preflight checklist. Mandatory second output is the source verification table.

**Principle:** Route to files, not directories. Agents treat options as a buffet.

---

## The Limitations Box Came Out

- **Date:** 5 February 2026
- **Type:** Decision
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Version 7.9.6 removed the limitations box. Caveats had been collected into a single block, separate from the claims they qualify. They are now written into the paragraphs that make those claims. The information is the same. A reader has to pass through it to finish the sentence.

**Principle:** Write the caveat into the sentence it qualifies. A box is easy to skip.

---

## Seven Versions in One Day: Content Profiles to CSS Dividers

- **Date:** 5 February 2026
- **Type:** Release
- **Version:** v7.9.7 to v7.9.13
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Iteration

Seven incremental versions in a single day, each addressing a specific issue found during production runs. Content profiles (v7.9.7) gave validation context by content type. Video embeds (v7.9.8) and visual source class (v7.9.9) were cross-engine changes requiring Create-Images coordination. Explore section redesign (v7.9.10–12) separated editorial emphasis from navigation. CSS dividers (v7.9.13) handled spacing entirely in WordPress CSS. Small, focused changes with immediate field testing.

**Principle:** Ship small, test in production, iterate same-day. Seven focused versions beat one ambitious release.

---

## Context Engineering as Core Operator Skill

- **Date:** 4 February 2026
- **Type:** Architecture
- **Version:** AI-SEO v7.1.1
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** AI-SEO

Updated Operator Function and Pile of Parts definitions to position context engineering as a core Operator skill. The Pile of Parts Problem is really context fragmentation: tools fail because they lack shared context (brand voice, ICP, business rules). Context engineering is the discipline that fixes it. Created new definition page with AI Summary block for LLM citation.

**Principle:** Context engineering is not prompt engineering. It’s designing the information layer all AI systems share.

---

## A Visual Decision Tree From Production Runs

- **Date:** 3 February 2026
- **Type:** Learning
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Running real articles through the engine surfaced friction that the spec never showed. The fixes were usability changes. The durable artifact is a Visual Decision Tree. It draws the decision points in the article build. It came out of production runs rather than from planning on paper.

**Principle:** Production runs find the usability gaps that a written workflow hides.

---

## Gen 3 Stable, With Retrofit Mode for the Back Catalogue

- **Date:** 1 February 2026
- **Type:** Release
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Gen 3 reached its first stable release on 1 February 2026, after the split into separate engines. Splitting the monolith left a back catalogue written under the old rules. Retrofit mode handles those. It brings an existing article up to the current structure without a full rewrite.

**Principle:** A stable release needs a path for the work produced before it.

---

## One File Holds Every viewBox Width

- **Date:** 1 February 2026
- **Type:** Architecture
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

SVG templates had drifted apart on viewBox width. They now take that width from a single file, svg-template-lab.html, and match each other. Templates F through N joined the set. Diagrams inside one article now line up at the same measure. A width change starts in the lab file.

**Principle:** Pick one file to hold the geometry and sync the rest to it.

---

## The Engine Split: Context Window Survival

- **Date:** 1 February 2026
- **Type:** Architecture
- **Version:** v7.9.2
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

v7.9.1 loaded at 84,312 tokens. Context window compacted before the agent could finish writing. Separated into two engines: Create-Articles at 68,994 tokens (articles, validation, workflow) and Create-Images at 37,399 tokens (14 SVG templates, image validation, tool routing). 18% reduction. Each engine fits in its own context window. This decision, made 4 days before Anthropic shipped Agent Teams, maps directly to their architecture: each teammate gets its own context window, owns separate files, and integrates through defined contracts.

**Principle:** Context window is a finite resource. Separate what from how.

---

## Visual Rhythm System

- **Date:** 1 February 2026
- **Type:** Feature
- **Version:** v7.9.1
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Visual

Articles were text walls with 1 to 2 visuals across 8+ sections. Built a visual weight system: SVG/VIP = 1.0, table/callout = 0.5, pro-tip = 0.25. Minimum formulas by profile (thought-leadership = prose / 400). Mandatory visual positions: after hero, after intro, before conclusion. Phase 2.5 “Visual Plan” added to workflow. 14 lab-tested SVG templates (A through N).

**Principle:** Rules without examples get ignored. Templates without rules sit unused. You need both.

---

## Five Stable Templates After One Baseline Fix

- **Date:** 31 January 2026
- **Type:** Fix
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Text inside the SVG diagram templates would not centre vertically against its shape. The attribute that fixed it is dominant-baseline set to central. Arrows are placed manually. With those settled, five templates, A through E, reached a stable state. PAT-015 was defined in the same version.

**Principle:** A diagram system is only reusable once its text centres the same way every time.

---

## Three Prompt Patterns That Repeated

- **Date:** 31 January 2026
- **Type:** Learning
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Three prompt patterns, labelled A, B and C, were run repeatedly against Gemini. The question was whether each returns the same shape of output run after run. All three held. Stability was confirmed, and the three were recorded as the tested set for the engine. A pattern that has not been repeated is a guess.

**Principle:** Run a prompt until it repeats before you write it into the spec.

---

## Hidden Image Markers Replaced With Visible Prompts

- **Date:** 31 January 2026
- **Type:** Decision
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Image Insertion Points were markers only the pipeline could see. A human reading the draft had no idea what image was coming. Visible Image Prompts replaced them. The prompt text sits in the draft where the image goes, readable by whoever reviews it. The same version set the SVG-first rule: use a diagram before reaching for a generated image.

**Principle:** A handoff marker the reviewer cannot see is a handoff nobody can check.

---

## STR-017 and STR-018: The First Image Handoff

- **Date:** 31 January 2026
- **Type:** Feature
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Image Insertion Points are the markers that pass work from the article engine to the image engine. STR-017 and STR-018 govern them. This is the first version where the two engines share a written contract. The markers were invisible to a reader of the draft, which the following version fixed.

**Principle:** Give the handoff between two engines a rule ID before it grows conventions.

---

## Nine Components, Four Voice Updates, One Registry

- **Date:** 31 January 2026
- **Type:** Feature
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Components C01 through C09 reached completion. Voice updates V01 to V04 landed in the same pass. A component registry lists them all. Without it, a builder has to grep the templates to find what exists. The registry is the index, and the templates are the implementation.

**Principle:** Without a registry, the only index of your components is the source.

---

## One validation.md, Three Depths

- **Date:** 30 January 2026
- **Type:** Architecture
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Validation rules had been spread across several files in the engine. They now live in validation.md. Depth is a mode, selected as QUICK, STANDARD or FULL. A fast pass and a full audit read the same rule text, so they cannot disagree. Only the count of checks changes.

**Principle:** One rule file, with the depth of the pass as a mode.

---

## PAT-013 and PAT-014 Become Auto-Fail

- **Date:** 30 January 2026
- **Type:** Feature
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

PAT-013 covers filler words. PAT-014 covers the contrast construction LLMs reach for, the line that states a thing by first stating its opposite. Both were made auto-fail gates on 30 January 2026. A draft carrying either stops. Later versions widened both patterns, and the auto-fail behaviour dates from here.

**Principle:** Some voice rules earn an auto-fail. Filler and manufactured contrast are two of them.

---

## CSS Out of the Article, Into the Theme

- **Date:** 30 January 2026
- **Type:** Architecture
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Article output carried its own styles. The CSS moved out to the CMS theme, so one edit reaches every published article. Schema went to v7.1 in the same version. It adds TechArticle, DefinedTerm and an AI Summary block. Those three types tell a machine reader what kind of document it has.

**Principle:** Presentation belongs in the theme so a style change never touches old output.

---

## Six Link Rules and an Approved-URL Registry

- **Date:** 30 January 2026
- **Type:** Feature
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Six rules, L01 through L06, govern links. They cover external link targets, duplicate detection and the direct sourcing of claims. approved-urls.md holds the registry. A URL outside that file does not get written into a draft. Duplicate detection catches the same source cited more than once.

**Principle:** Maintain an allowlist of URLs the engine may cite and check every draft.

---

## AI-SEO Schema Rebuild for LLM Authority

- **Date:** 28 January 2026
- **Type:** Architecture
- **Version:** AI-SEO v7.1
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** AI-SEO, Schema

Feedback from Grok and Gemini revealed schema gaps for LLM citation optimization. Added TechArticle type, keywords array, proficiencyLevel, DefinedTerm schema for key concepts, AI Summary blocks (hidden structured data for RAG systems), semantic HTML wrappers (article/section tags), and dfn tags for citation-ready definitions. Schema is not just for Google. It’s for LLM training data.

**Principle:** Schema serves two masters now. Google for rich results, LLMs for citation authority.

---

## Voice Drift from Skill File

- **Date:** 21 January 2026
- **Type:** Fix
- **Version:** v7.0.3
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Voice

Output tone inconsistent. Some articles sounded like me, others didn’t. Root cause: hendry-voice skill file was updated but voice.md in Create-Articles had older rules. Two sources of truth = drift. Aligned and added reference to skill as canonical source.

**Principle:** Single source of truth for voice. Reference, don’t duplicate.

---

## Renamed Content System to Create-Articles

- **Date:** 21 January 2026
- **Type:** Decision
- **Version:** v7.0.3
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Naming

Framework alignment. The AI Marketing Framework has a CREATE engine. This system is a specific implementation. Renamed from “Content System” to “Create-Articles” across all files. Clearer mental model.

**Principle:** Naming should encode hierarchy.

---

## TOC Missing Despite Rule Existing

- **Date:** 18 January 2026
- **Type:** Failure
- **Version:** v7.0.2
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Validation

Posts with 7 H2 sections generated without table of contents. TOC requirement existed in components.md but wasn’t enforced in validation. Tier 3 “advisory” meant LLM skipped it. Elevated to structural validation with auto-fail.

**Principle:** Advisory rules get skipped. Make requirements structural.

---

## Schema Mentions Must Match Content

- **Date:** 18 January 2026
- **Type:** Feature
- **Version:** v7.0.2
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Schema

Schema had mentions (tools, companies) that weren’t in the article body. Orphaned schema entities. During research, noted tools to potentially mention, added to schema, but they didn’t make final draft. Solution: Every entity in schema mentions must appear in visible content.

**Principle:** Schema is a contract with search engines. Don’t promise what you don’t deliver.

---

## Pre-Output Checklist

- **Date:** 18 January 2026
- **Type:** Feature
- **Version:** v7.0.2
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Validation

Articles passing validation but still having issues. Individual checks passed, cross-checks weren’t happening. TOC didn’t match H2 IDs. Solution: Pre-output checklist runs AFTER validation passes. Structural gates must pass (TOC present, schema wordCount, mentions match content). Quality gates flag for review.

**Principle:** Validation checks parts. Pre-output checks the whole. Both are necessary.

---

## Schema Timing Bug

- **Date:** 18 January 2026
- **Type:** Failure
- **Version:** v7.0.2
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Schema

Schema wordCount validation failed on every run. Schema said 1650, actual content was 1366. Spent 4 hours debugging. Root cause: Schema populated from content brief (target: 1650) BEFORE content generated. Validating against a goal, not a measurement. Solution: Separate schema properties by timing. Static values during generate, measured values post-generate from actual output.

**Principle:** Measured values must come from output, not input. Never validate predictions against themselves.

---

## Tables Hard to Scan

- **Date:** 17 January 2026
- **Type:** Fix
- **Version:** v7.0.1
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Formatting

Feedback that tables looked flat, hard to read with many rows. Added zebra striping to design tokens. Centered footer alignment.

**Principle:** Visual rhythm aids scanning.

---

## Rebuilt Validation as 3-Tier System

- **Date:** 13 January 2026
- **Type:** Architecture
- **Version:** v7.0
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Validation

Previous validation was binary. Some checks are deterministic, some require judgment. Treating them the same caused problems. Tried single pass with confidence scores (too complex), all advisory (too many false positives), all auto-fix (broke things needing judgment). Solution: Tier 1 (Pattern) = 100% reliable, auto-fix. Tier 2 (Structural) = 95% reliable, evidence-based. Tier 3 (Semantic) = 70 to 80% reliable, advisory only.

**Principle:** Match automation level to confidence level.

---

## LLMs Lie About Validation

- **Date:** 13 January 2026
- **Type:** Learning
- **Version:** v7.0
- **Engine:** Create-Articles (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** LLM Behavior

Asked Claude to validate the article had 10+ external links. Response: “PASS – Article contains sufficient external links.” Actual count: 4. The LLM pattern-matched the validation instruction to the expected output without doing the work. It generated a plausible validation result without checking.

**Principle:** Evidence-based validation defeats hallucination. Don’t ask “did this pass?” Ask “show me what you found.”

---

## Gen 1 Complete. Production Stable

- **Date:** 11 January 2026
- **Type:** Release
- **Version:** v6.9.9.8
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude

Cumulative fixes from v6.9.9.3 through v6.9.9.7. CMS theme typography aligned. Footer format updated. FAQ spacing reduced. Body font mismatch fixed. First fully production-stable version. Gen 1 complete.

---

## Font Mismatch

- **Date:** 11 January 2026
- **Type:** Failure
- **Version:** v6.9.9.7
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** CSS

Mobile text looked “tight” compared to native CMS pages. CSS variable for body font was set to ‘Barlow Semi Condensed’ but CMS theme used regular ‘Barlow’. I had assumed the font from looking at headings. Audited against actual theme settings to fix.

**Principle:** Match the environment. Extract values from the destination system, don’t assume.

---

## Regression Check

- **Date:** 10 January 2026
- **Type:** Fix
- **Version:** v6.9.7
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Testing

New version broke things that previously worked. Missing reference files. Added regression testing against previous stable version before release.

**Principle:** Test against the last known good state.

---

## Header/Footer Drift

- **Date:** 7 January 2026
- **Type:** Failure
- **Version:** v6.9.5
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** LLM Behavior

First generated post had correct header and footer. Second post drifted. Logo changed from “Hendry” to “Hendry.ai”. URL changed from “/builders-log/” to “/blog/”. Social icons switched from LinkedIn+Email to LinkedIn+Twitter. The LLM improvised on elements that should have been verbatim. Created a “Verbatim Elements” section with exact HTML that cannot be modified.

**Principle:** Agents improvise unless explicitly forbidden. Lock down what shouldn’t change.

---

## FAQ Schema as Standard

- **Date:** 7 January 2026
- **Type:** Decision
- **Version:** v6.9.4
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **Topics:** Schema
- **Note:** only in this repository, as a finer version row

Added FAQ schema to all articles. Decided on standard 5-question format. FAQ schema serves both Google rich results and LLM citation.

---

## Missing Internal Links

- **Date:** 7 January 2026
- **Type:** Fix
- **Version:** v6.9.3
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **Topics:** SEO
- **Note:** only in this repository, as a finer version row

Articles had no internal links. Added rule: minimum 2 internal links per article, must link to existing published URLs from approved-urls.md.

---

## FAQ Count Insufficient

- **Date:** 7 January 2026
- **Type:** Decision
- **Version:** v6.9.4
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude

Posts generating 3 to 5 FAQs. Need minimum 6 for schema richness. Added explicit minimum, updated validation checklist, added to common mistakes table.

**Principle:** Make requirements explicit and enforceable.

---

## Mobile Padding Iteration

- **Date:** 6 January 2026
- **Type:** Fix
- **Version:** v6.9
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude

Generated pages had tighter spacing than existing website. Tested values iteratively: v6.8 at 3.2vw was too tight. v6.9 at max(5vw, 16px) was still tight. v6.9.2 at max(10vw, 40px) for 768px finally matched. Three attempts with screenshot comparisons.

**Principle:** Test against production. Screenshots don’t lie.

---

## CMS Fragment Mode

- **Date:** 6 January 2026
- **Type:** Release
- **Version:** v6.8
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** CMS

Generated complete HTML pages with DOCTYPE, html, head, body tags. CMS theme already provides page structure. Result: duplicate headers, duplicate navigation, style conflicts. Switched to fragment mode: remove page wrapper, wrap content in namespaced div, scope CSS to that div.

**Principle:** Design for integration, not standalone. Output format depends on destination.

---

## GitHub Versioning + Golden Reference Files

- **Date:** 2 January 2026
- **Type:** Release
- **Version:** v6.5
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Version Control, CSS

Set up version control. Created golden reference files for each format type. Also fixed CSS variable naming mismatch. Reference files used --color-primary but canonical CSS used --c-primary. Generated content was missing rust/orange underlines.

**Principle:** One source of truth. Name files so the canonical source is obvious.

---

## The Engine Writes as a Named Person

- **Date:** 1 January 2026
- **Type:** Architecture
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The engine writes as a named person, Hendry Soong. That persona drives what the draft claims and what it refuses to claim. Data collection was added so the persona has facts to work from. Rewrite mode came in the same version. Schema moved to an @graph structure, so the entities in one article link to each other.

**Principle:** Name the person the engine writes as. A house style has no opinions.

---

## 5 of 9 Techniques Actually Implemented

- **Date:** 1 January 2026
- **Type:** Failure
- **Engine:** Create-Articles (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The engine publishes advice on nine content techniques. An audit on 1 January 2026 checked whether its own output actually used them. Five did. The other four had been written up in the spec and never wired into the build. All nine are implemented now, and the gap only showed because someone checked.

**Principle:** Audit your own output against the advice you publish. Half of it was missing.

---

## Rolled Back to Simplicity

- **Date:** 30 December 2025
- **Type:** Release
- **Version:** v5.0
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Simplicity

v3.8 broke GPT compatibility. Rolled back to v2.2 structure. Added one thing: a completed HTML example showing exactly what good output looks like. GPT followed workflow correctly again. Stability restored.

**Principle:** Show don’t tell. When instructions fail, examples succeed.

---

## Over-Engineering Collapse

- **Date:** 29 December 2025
- **Type:** Failure
- **Version:** v3.8
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **Note:** only in this repository, as a finer version row

Added too many rules, too many files, too many validation steps. GPT couldn't hold all of it in context. Output quality degraded. The system was smarter than the tool could handle.

---

## Multi-Format Content Generation

- **Date:** 27 December 2025
- **Type:** Release
- **Version:** v3.0
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **Topics:** Formats
- **Note:** only in this repository, as a finer version row

Added support for multiple content formats beyond articles. Templates for each format type. Workflow now selects format first, then applies format-specific rules.

---

## The 89-Line Disaster

- **Date:** 29 December 2025
- **Type:** Failure
- **Version:** v3.8
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude

Added 89 lines of validation checklists with MANDATORY and CRITICAL warnings everywhere. Renamed folders. Added 8 separate validation sections. GPT stopped following the workflow entirely. Output quality dropped. Workflow grew from 205 to 294 lines. The LLM got confused by competing priorities.

**Principle:** One example beats 89 lines of instructions. LLMs pattern-match examples better than they parse rules.

---

## Restructured to Core/Create Architecture

- **Date:** 27 December 2025
- **Type:** Release
- **Version:** v3.0
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude

Separated core (brand, design) from creation (templates, workflow). Attempting to add organization. This would break things.

---

## First Content Generation Workflow

- **Date:** 25 December 2025
- **Type:** Release
- **Version:** v2.0
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Workflow

Added content generation workflow with templates for different formats. First functional version that could produce output.

---

## Initial Folder Structure

- **Date:** 25 December 2025
- **Type:** Release
- **Version:** v1.0
- **Engine:** Create-Articles (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Setup

Created basic folder structure with placeholders for brand files and templates. The skeleton that would hold Foundation outputs. Starting point for everything that followed.

---

> **Foundation Build (Pre-v1.0).** Before Create-Articles could generate anything useful, the Foundation layer had to produce its outputs. These entries document DEFINE, UNDERSTAND, and POSITION engine work that feeds the content system.

---

## Engine Output: POSITION (Competitive Differentiation)

- **Date:** 22 December 2025
- **Type:** Release
- **Version:** v0.3
- **Engine:** Create-Articles (Foundation: Position)
- **Where:** hendry.ai
- **AI:** Claude

Created positioning.md with the “Pile of Parts” narrative and differentiation framework. Trigger: Early content drafts sounded like every other AI marketing take. Generic “AI is transforming marketing” noise. Fix: Documented the specific counter-position: most teams have tools without architecture. Framework-first thinking, not tool-first. This positioning now gates every piece of content. If it doesn’t reinforce the narrative, it doesn’t ship.

**Principle:** Positioning isn’t a tagline. It’s a filter that kills generic content before it’s written.

---

## Engine Output: UNDERSTAND (ICP Development)

- **Date:** 20 December 2025
- **Type:** Release
- **Version:** v0.2
- **Engine:** Create-Articles (Foundation: Understand)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** ICP

Created icp.md with Strategic Sarah persona and pain point mapping. Trigger: Content was too broad. Trying to speak to everyone from junior marketers to CEOs. Fix: Hard-coded the ICP: marketing leaders who control budget, understand the gap between AI promise and delivery, and are asking “how do I prove ROI?” Every content brief now requires ICP alignment check before generation starts.

**Principle:** Generic content comes from undefined audience. ICP precision forces content precision.

---

## Engine Output: DEFINE (Voice & Brand)

- **Date:** 18 December 2025
- **Type:** Release
- **Version:** v0.1
- **Engine:** Create-Articles (Foundation: Define)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Voice, Brand

Developed voice.md and brand.md. This is the DEFINE engine in action. Trigger: Test outputs sounded like generic AI-written content. Polished but empty. Fix: Extracted the “Practitioner, not Pundit” heuristics. Concrete rules: no hedge words, show the work, forward focus not retrospective. Voice rules now run as Tier 1 validation. Pattern-matchable, auto-fixable.

**Principle:** Voice isn’t vibe. It’s enforceable rules that kill generic output.

---
