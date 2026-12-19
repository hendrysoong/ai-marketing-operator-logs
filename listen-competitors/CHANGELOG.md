# Listen-Competitors

> One of the [AI Marketing Operator Logs](../README.md) by [Hendry Soong](https://hendry.ai). The original is [hendry.ai/ai-marketing/operator-logs#listen-competitors](https://hendry.ai/ai-marketing/operator-logs#listen-competitors).

Competitive intelligence with synthesis. 12 entries, January to May 2026, newest first.

---

## Two-Stage Review: The 17-Point Error I Almost Shipped

- **Date:** 1 to 2 May 2026
- **Type:** Learning
- **Engine:** Listen-Competitors (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Validation

A subagent produced a confident metric for a prospect dashboard. A second agent, fresh, checked it against the spec and then the data. The regex behind the number had matched substrings inside unrelated words. It overcounted by 17 points. A second pass caught a recognition stat stated three times when the source said four. Both would have been live in front of a reader. Single-pass self-review missed both.

**Principle:** Single-pass self-review ships confident errors. A fresh second agent, checking against the spec and then the data, is where defects surface. Collection is not synthesis.

---

## Zero Setup, Any Target, One ZIP

- **Date:** 25 January 2026
- **Type:** Architecture
- **Engine:** Listen-Competitors (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

Version 3.0 of the competitor-listening engine dropped setup entirely. Point it at any target and run. Deployment is a ZIP, so there is no install step and no config file to fill in first. The path there was LP-04: build the specific version, learn what the workflow needs, then generalise. The pre-defined-target build from v2.0 was the specific version.

**Principle:** Build the specific version first, then generalise once you know what it needs.

---

## A Config of Pre-Defined Targets, Abandoned the Same Day

- **Date:** 25 January 2026
- **Type:** Decision
- **Engine:** Listen-Competitors (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

v2.0 shipped a config-driven build with pre-defined research targets, and it was deprioritised the same day v3.0 landed. The generic zero-setup workflow covered every target the config file listed, so maintaining the list bought nothing. The v2.0 work still paid. Writing out the specific targets showed which parts of the workflow were general. It stays in the changelog as an abandoned branch.

**Principle:** Record the abandoned version. It explains why the surviving one has that shape.

---

## Two-Layer Output

- **Date:** January 2026
- **Type:** Feature
- **Version:** v3.3
- **Engine:** Listen-Competitors (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Output Design

Generated 5 files and 3,000 words of competitive intelligence. The actionable insight was one sentence buried on page 4. Comprehensive collection but unusable output. Added synthesis phase with two-layer output: Brief (200 words, covering verdict, threat level, top 3 insights, one action) and Full Report (2,000+ words with all evidence).

**Principle:** Comprehensive collection serves different purpose than decisive output. Separate them.

---

## Every Claim Must Have Source URL

- **Date:** January 2026
- **Type:** Feature
- **Version:** v3.3
- **Engine:** Listen-Competitors (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Citations

Found myself writing intelligence briefs with claims I couldn’t trace back to source. Signal said “competitor claims 40% improvement” but couldn’t find where that came from. Added citation requirement: every claim must have a source URL. If you can’t cite it, don’t include it.

**Principle:** Uncited claims are hallucination risks. Forced citation eliminates fabricated intelligence.

---

## Authoritative Source Queries

- **Date:** January 2026
- **Type:** Feature
- **Version:** v3.3
- **Engine:** Listen-Competitors (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Sources

LLMs are trained on and heavily cite certain sources. Missing these meant missing how the market talks about a competitor. Added required queries for every target: Reddit (practitioner discussion), Wikipedia (notability signal), YouTube (long-form content), LinkedIn articles, Medium posts. Search where LLMs train.

**Principle:** Search where LLMs train. These sources shape how AI represents the market.

---

## Counter-Position Scoring

- **Date:** January 2026
- **Type:** Feature
- **Version:** v3.2
- **Engine:** Listen-Competitors (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Strategy

Had 15 signals with no actionability indicator. Some were well-defended positions I shouldn’t challenge. Others were weak claims I could counter. Added counter-position score (1 to 5): 5 = they’re wrong (create counter-content), 3 = complementary (create complement), 1 = well-defended (learn from them).

**Principle:** Score before prioritizing. Not all signals deserve response.

---

## Weakness Probe

- **Date:** January 2026
- **Type:** Feature
- **Version:** v3.2
- **Engine:** Listen-Competitors (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Analysis

Intelligence reports read like competitor marketing pages. All positioning, no criticism. No failures. No gaps. Not useful for counter-positioning. Added dedicated weakness probe phase with explicit queries for problems, limitations, and debates. Found criticisms of a well-known framework that would never appear in the author’s own content.

**Principle:** Weaknesses are strategic gold. Actively search for problems, not just positions.

---

## LinkedIn Manual Paste

- **Date:** January 2026
- **Type:** Decision
- **Version:** v3.1
- **Engine:** Listen-Competitors (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** LinkedIn

LinkedIn posts can’t be automatically scraped. Attempted workarounds failed or were fragile. Accepted the constraint. System prompts user to paste relevant posts manually. The manual step became a feature: human selection of “most relevant posts” is better than automated scraping of “all posts.”

**Principle:** Design around constraints. Sometimes manual steps improve outcomes.

---

## Early Synthesis Creates Confirmation Bias

- **Date:** January 2026
- **Type:** Failure
- **Version:** v3.1
- **Engine:** Listen-Competitors (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Bias

Formed verdicts while still collecting signals. Subsequent searches confirmed initial impressions. Counter-evidence got downweighted. The “intelligence” was just my initial hunch dressed up with selective evidence. Fixed with strict phase separation: collection (Phases 1 to 4) must complete before synthesis (Phase 5).

**Principle:** Early synthesis creates confirmation bias. Collect comprehensively, then conclude. Not the reverse.

---

## Two-Phase Search

- **Date:** January 2026
- **Type:** Learning
- **Version:** v3.1
- **Engine:** Listen-Competitors (Gen 2)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Search

Searched “[competitor name] AI marketing” and got results for other people with the same name. Searched “AI marketing framework” and got generic content. Problem: searching in MY vocabulary, not THEIRS. Thought leaders brand their ideas with unique terms. Added Phase 1 (learn their vocabulary) before Phase 2 (search in their language).

**Principle:** Search in their language, not yours. Generic queries return generic results.

---

## HUNT/MONITOR Dual-Mode Architecture

- **Date:** January 2026
- **Type:** Architecture
- **Version:** v1.0.1
- **Engine:** Listen-Competitors (Gen 1)
- **Where:** hendry.ai
- **AI:** Claude

Built Listen-Competitors as dual-mode signal detection: HUNT (outbound intelligence covering ICP watering holes, pain point mining, competitor content) and MONITOR (inbound signals covering brand mentions, AIO citations, intent data). Weight ratio shifts as brand matures: Cold Start 80/20, Growth 50/50, Scale 20/80.

**Principle:** Detection and Generation are fundamentally different systems. Listen-Competitors uses monitors and scoring thresholds, not templates and validation rules.

---
