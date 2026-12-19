# Replicate

> One of the [AI Marketing Operator Logs](../README.md) by [Hendry Soong](https://hendry.ai). The original is [hendry.ai/ai-marketing/operator-logs#replicate](https://hendry.ai/ai-marketing/operator-logs#replicate).

Create-Articles-Replicate: portable content engine tested on 3 brands; Listen-Competitors-Replicate: portable competitive intel for other brands. 10 entries, January to April 2026, newest first.

---

## Portable Doctrine: A Second Engine in One Session

- **Date:** 23 to 24 April 2026
- **Type:** Learning
- **Engine:** Create-Articles-Replicate
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Create-Articles-Replicate, Portability

I ported the core of my content system into a separate production engine in a single session. The slot-based JSON, the assembler, the named voice anti-patterns, the visual-boundary and context-absorption gates all moved across. I dropped the CMS-specific layers, the rich-text AST and the publishing contract, because the new engine ships shell-wrapped HTML instead. The doctrine moved across. The plumbing stayed behind.

**Principle:** A well-built content system separates a portable doctrine from a brand and CMS-specific layer. The doctrine is the asset. The plumbing is replaceable.

---

## Agents Interpret "Copy" as "Recreate Similar"

- **Date:** January 2026
- **Type:** Failure
- **Version:** v2.16
- **Engine:** Create-Articles-Replicate
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Brand A, LLM Behavior

Workflow said “copy template to output folder.” Agent rebuilt the template from memory instead of copying the file. Output had wrong CSS, missing elements, HTML comments rendered as visible text. Changed instruction to explicit bash command: cp template.html output.html followed by str_replace for content slots only.

**Principle:** Force literal file operations. “Copy” means “recreate similar” to an LLM.

---

## Slot-Based JSON Architecture (97% Output Reduction)

- **Date:** January 2026
- **Type:** Architecture
- **Version:** v3.0.1
- **Engine:** Create-Articles-Replicate
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Brand A

Full HTML output was ~150KB. Every generation risked CSS corruption. Switched to slot-based architecture: agent outputs only JSON content (~5KB), assembly script merges with locked template. 97% reduction in agent output. Zero CSS drift since implementation.

**Principle:** Slot-based architectures eliminate CSS drift. Agents write content, not markup.

---

## Self-Contained Templates with Embedded Assets

- **Date:** January 2026
- **Type:** Feature
- **Version:** v3.0
- **Engine:** Create-Articles-Replicate
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Brand B, Templates

Demo failed because external font CDN was blocked. Embedded Inter font as base64 directly in template (~1.3MB but works offline). Also embedded founder photos. Template is now completely self-contained with zero external dependencies.

**Principle:** Self-contained templates eliminate external dependencies. Demos must work offline.

---

## Shell Compliance Validation

- **Date:** January 2026
- **Type:** Fix
- **Version:** v3.4
- **Engine:** Create-Articles-Replicate
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Brand B, Validation

Agent changed hyperlink color from brand red to default blue. Footer SVG stroke-width changed from 1.5 to 2. Small deviations that made output look “off.” Added explicit shell compliance checks: “Footer VERBATIM” and “Hyperlinks [COLOR]” in validation checklist.

**Principle:** Agents deviate from templates. Add explicit compliance checks for visual elements.

---

## Color Assumption Error

- **Date:** January 2026
- **Type:** Failure
- **Version:** v1.1
- **Engine:** Create-Articles-Replicate
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Brand C

Built system using teal (#00A9A5) as primary color based on memory. Production website uses purple (#6f2791). Founder immediately spotted the error. Extract colors from production CSS, never assume from memory or screenshots.

**Principle:** Don’t assume colors. Extract from actual site CSS.

---

## Sites Use Multiple Font Families

- **Date:** January 2026
- **Type:** Learning
- **Version:** v1.2
- **Engine:** Create-Articles-Replicate
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Brand C, Typography

Assumed one font family. Production site used four: Nunito (body), Cabin (nav), Roboto (labels), Montserrat (buttons). Each serves a different purpose. Typography extraction now includes font-by-purpose mapping, not just “the font.”

**Principle:** Verify fonts against production CSS. Sites use multiple families for different purposes.

---

## Brand-Agnostic Base System

- **Date:** 22 January 2026
- **Type:** Release
- **Version:** Replicate v3.0
- **Engine:** Create-Articles-Replicate
- **Where:** hendry.ai
- **AI:** Claude

After three brand tests, extracted the portable core. Universal system = 80% (workflows, validation, templates, CRITICAL-RULES.md). Brand-specific = 20% (voice, design tokens, ICP, shell HTML). New brand setup now takes ~40 minutes: 15 min brand research, 10 min CSS extraction, 10 min shell creation, 5 min assembly.

**Principle:** Build universal systems with brand-specific configuration. Architecture should transfer; only context changes.

---

## CSS Extraction is the Human Bottleneck

- **Date:** January 2026
- **Type:** Learning
- **Version:** Replicate
- **Engine:** Create-Articles-Replicate
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** CSS

Attempted to automate design token extraction. Claude Cowork can’t use browser dev tools. Automated CSS parsing misses computed styles, pseudo-selectors, and platform-specific patterns (Framer loads CSS dynamically, HubSpot uses module CSS). Human extraction remains at ~10 to 15 minutes per brand. This is the irreducible manual step.

**Principle:** CSS extraction is the human bottleneck. Some steps cannot be automated.

---

## Configurable Comparison Entity

- **Date:** January 2026
- **Type:** Release
- **Version:** Listen-Competitors-Replicate
- **Engine:** Listen-Competitors-Replicate
- **Where:** hendry.ai
- **AI:** Claude
- **Topics:** Fork

Original Listen-Competitors had comparison logic hardcoded. But the system could compare any target to any brand. Created Listen-Competitors-Replicate as separate fork with configurable comparison entity. User fills /01-brand/ folder (company, positioning, ICP, competitors). Phase 0 loads brand context before running. Same engine, different lens.

**Principle:** Build the specific version first, then generalize. Don’t over-architect early.

---
