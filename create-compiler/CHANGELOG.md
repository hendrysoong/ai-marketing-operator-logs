# Create-Compiler

> One of the [AI Marketing Operator Logs](../README.md) by [Hendry Soong](https://hendry.ai). The original is [hendry.ai/ai-marketing/operator-logs#create-compiler](https://hendry.ai/ai-marketing/operator-logs#create-compiler).

Field validation with 22 checks, review agent, and closed-loop feedback. 6 entries, February to April 2026, newest first.

---

## Validator, Not Assembler: 22 Field-Based Checks

- **Date:** 5 April 2026
- **Type:** Release
- **Version:** v2.0.1
- **Engine:** Create-Compiler (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Headless

Major version upgrade. Role changed from HTML page assembler to field validator and enricher. Input via headless CMS API instead of HTML file reads. Old CV-xxx (CSS checks) and RA-xxx (render checks) replaced with FC-xxx (8 field completeness), CE-xxx (6 cross-engine consistency), CQ-xxx (8 content quality) = 22 total checks. Auto-fix via API for correctable issues. New enrichment step: wordCount and proficiencyLevel computed and written back to article. VIP matching deleted (handled by CMS field relationships). Post-compile-checks deleted (all checks now in compile validator). Reverse manifest system preserved for upstream feedback.

**Principle:** Moving from assembler to validator simplified the engine by removing an entire responsibility. The CMS handles assembly now — the compiler just checks the result.

**Source:** engine:fe3ecba

---

## Rule Health Check + Boundary Alignment

- **Date:** 2 March 2026
- **Type:** Architecture
- **Version:** v1.3.3 to v1.3.4
- **Engine:** Create-Compiler (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Validation

v1.3.3 Rule Health Check: cross-engine pipeline version sync. README corrected (CV count to 14, was reporting 11). Folder structure updated to v1.3.3. Paired engine versions updated. 06-MEMORY/README.md CV count corrected (was 9). Intentional redundancy documented: CV-012/STR-023 (domain frequency at compile vs generation), CV-013/SEM-002 (citation quality), CV-014/PAT checks (voice at compile vs generation) — same concern checked at different pipeline stages, by design. v1.3.4 Boundary Alignment: 25 discrepancies found and fixed across Images-to-Compiler boundary. 10 cross-boundary example fixes (viewBox 600→700, data-vip-id added, dead inline SVG refs removed). Post-compile-checks.md deprecated (zero unique checks remaining). Verification manifest synced.

**Principle:** Intentional redundancy is a feature: checking the same rule at generation and compile is a safety net, not duplication.

**Source:** engine:7bc4e54,4c2d7bf,ebdfaa5,809ab67

---

## Episodic Memory + Voice Pattern Gate

- **Date:** 23 Feb to 1 Mar 2026
- **Type:** Architecture
- **Version:** v1.3.1 to v1.3.2
- **Engine:** Create-Compiler (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Validation, Memory

Two versions expanding the Compiler from structural validation into voice awareness. Validator Expansion (v1.3.1): CV-012 (domain frequency, no domain more than twice) and CV-013 (citation specificity, link text must contain year, report name, or named document). Triggered by martinfowler.com appearing 4 times in the first production compile. Compile Validator at 13 checks. Voice Pattern Gate (v1.3.2, CV-014): deterministic PAT checks against all visible prose in compiled HTML. Runs PAT-001 (em dashes), PAT-002 (en dash ranges), PAT-004 (banned words), PAT-013 (filler words), and PAT-014 (opposite-line patterns, 7 sub-checks). The Compiler is the only gate where all visible text from all engines exists in one file. Compile Validator at 14 checks.

**Principle:** Memory is infrastructure. Without structured review logs and retrieval conventions, the system cannot learn from its own history.

---

## The Feedback Loop: From Issue Detection to Closed-Loop Remediation

- **Date:** 20 to 22 February 2026
- **Type:** Architecture
- **Version:** v1.2.0 to v1.3.0
- **Engine:** Create-Compiler (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Feedback

Two versions transforming the Compiler from a passive assembler into an active quality system. Issue Router (v1.2.0): 4-tier classification for all Compiler-discovered issues. Tier 0 (preventable: add rule to prevent recurrence), Tier 1 (auto-patch: deterministic fix to source and compiled), Tier 2 (scoped re-gen: fix request routed upstream), Tier 3 (structural: escalate to operator). Fix-forward-only officially banned as an anti-pattern. Reverse Manifest (v1.3.0): closed-loop feedback to upstream engines. 5-step Commit-Back Cycle generates structured manifests. Entry lifecycle: OPEN to RESOLVED to VERIFIED to CLOSED.

**Principle:** Fix-forward-only creates drift between source and compiled. Every fix must flow back to the source.

---

## Quality Gate: Compile Validator + Review Agent + Episodic Memory

- **Date:** 11 February 2026
- **Type:** Architecture
- **Version:** v1.1.0
- **Engine:** Create-Compiler (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Validation

When three engines assemble one article, cross-boundary errors emerge that no single engine can catch. Built a two-layer quality gate. The Compile Validator runs 9 deterministic checks (schema wordCount post-assembly, TOC anchor resolution, FAQ schema-to-content match, CSS class integrity, date consistency). All blocking. The Review Agent asks 7 fresh-eyes questions (opening quality, citation specificity, voice compliance, content citability) with context isolation: it receives only the compiled HTML, brief, and voice rules. No generation history. Advisory only. Every compile generates a review report saved as episodic memory.

**Principle:** Validation-as-data. Review logs let the system prune its own rules with evidence, not guesswork.

---

## Article Assembly Pipeline

- **Date:** 5 February 2026
- **Type:** Release
- **Version:** v1.0.0
- **Engine:** Create-Compiler (Gen 3)
- **Where:** hendry.ai
- **AI:** Claude

The engine split created a handoff problem: Create-Articles outputs HTML with VIP markers, Create-Images outputs SVG figures. Something needs to merge them. Create-Compiler matches VIP blocks to generated figures by data-vip-id attribute (deterministic), runs post-compile validation (PAT-015 SVG quality, PAT-016 viewBox, structural integrity), and outputs a compile report documenting what was merged and validated.

**Principle:** Multi-engine pipelines need an explicit assembly step. Don’t leave integration to chance.

---
