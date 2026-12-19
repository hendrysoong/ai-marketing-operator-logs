# Build Log 002: Why I Rebuilt the AI Marketing Framework

A field report on the production failures that changed the 2025 model, followed by 180 guarded CMS edits and five acceptance layers that brought its public surfaces back into agreement.

> The full text of [hendry.ai/ai-marketing/operator-logs/build-log-002-framework-reconciliation](https://hendry.ai/ai-marketing/operator-logs/build-log-002-framework-reconciliation), by [Hendry Soong](https://hendry.ai). Published 15 July 2026, updated 7 August 2026. Part of the [AI Marketing Operator Logs](../README.md).

**Key takeaway:** The article update became a system-wide consistency repair. The model, readiness ledger, public surfaces, permissions, and evidence now move as one release while private receipts stay inside their disclosure boundary.

**In short:** I started by updating one article and ended up reconciling an operating model across code, content, metadata, schema, and machine-readable pages. Production separated governed Context, eight marketing engines, Orchestrate, Replicate, and two system-wide spines. The work now spans personal, multi-brand, and enterprise environments; this release covered 180 guarded edits, 25 live checks, and a 121-route build, but it did not capture enough cost data for a monetary ROI claim.

## I thought I was updating an article

Publishing the new Framework article turned into a full system release. The body already described governed Context, eight marketing engines, Orchestrate, Replicate, and two spines. Summaries, metadata, schema, and machine-readable pages still described the 2025 model. That contradiction meant a page edit could not fix it. I mapped every surface repeating the Framework, including localised fields, llms.txt, structured data, and feeds read by agents. The release then changed 180 exact CMS fields and records under snapshot, transaction, readback, and rollback controls. I checked 25 live routes and endpoints afterwards, then ran a 121-route production build. Those numbers describe the size of the release. They do not describe its business value.

A correct hero diagram could still sit above contradictory metadata. I therefore treated the copy, code, stored content, live readback, and rendered page as one release with several ways to fail.

*Figure: The three counts use different units. Together they establish release scope; they do not measure business value.*

## One state-sharing problem produced four implementations

Sharing state between engines was one problem that took four implementations. Each version fixed the failure directly in front of me. Each then exposed a different one, in access, durability, awareness, or governance. None of it was planned as a sequence. The work expanded, the previous arrangement stopped holding, and the next version answered whatever had just broken. That is why the count is four and not one. The constraint moved every time I removed it. The final arrangement is not stronger because it was better conceived at the start. It is stronger because three earlier versions found the failure modes first, and each one cost real work to discover.

### Attempt one: context inside isolated sessions

The early engines lived in separate AI project windows, and each session understood only its own work. A decision from Create reached Listen when I copied it across, while useful files sat beside chat history that other engines could neither inspect nor inherit.

That arrangement worked while I could remember every handoff. As the number of engines grew, reconstructing decisions in each window created quiet differences between systems that were meant to share the same brand state.

### Attempt two: centralised Context files

On 8 March 2026, I moved ICP, messaging, offerings, and company files into one directory; voice rules followed on 17 March. Multiple engines could finally read the same artefacts, which removed the most obvious copy drift.

The directory did not know who depended on it. No manifest or automated check linked `voice.md` to its consumers, so I still had to find every downstream reader and schedule each change by hand. The problem had shifted from access to dependency control.

### Attempt three: the substrate

The April substrate moved the work onto disk and into Git. Six repositories replaced three chat windows, and changelogs, backlogs, integration contracts, and session wrapups made the decisions durable.

Git solved persistence without solving awareness. The Listen build repository saw little use while its wrapup carried the useful state, and I still had to compare repositories, reconcile conflicts, and choose the next change myself. I could recover a decision, but no engine knew whether that decision mattered to its next run.

### Attempt four: a governed system of systems

The current design gives an agent one readable workspace while a canonical Context repository owns the brand files. Engine workspaces receive a byte-identical copy stamped with the canonical commit, and an exact-copy check blocks a run when that copy drifts.

The `mktr` connector provides a second route by exposing approved Context over Model Context Protocol. The [MCP architecture specification](https://modelcontextprotocol.io/specification/2025-06-18/architecture) separates focused providers from the host that coordinates permissions, context, and lifecycle; here, the repository mirror supports engineering checks while MCP serves published material.

Each task assembles only the runtime subset it needs. Adding another engine no longer requires a private Context fork, which turns governed Context from a useful folder into a system dependency.

All four attempts left one thing unowned, and August made me pay for it. Every repository still sat wherever it happened to have been created, so the workspace layout was load-bearing without anyone having decided that it should be.

Moving six repositories under one dedicated parent surfaced each place that had quietly depended on a location. The registry that resolves them now holds no absolute path at all. Access, durability, awareness, and governance each got an attempt of their own, while location stayed underneath all four until it moved.

*Figure: The sequence records four distinct state-sharing controls. Each version retained evidence from the previous one.*

## The Operator Logs hold the earliest receipt

The Operator Logs, not Git, hold the earliest evidence for the Context layer. Git in this system starts on 8 February 2026, because adopting Git was itself a system decision made then. Anything built before that date left no commit behind. The public logs did, and three dated entries from December 2025 record the first durable artefacts. Reconstructing this period from Git alone produces a confident and wrong timeline. That is the practical argument for publishing a dated log while the work is still happening. You cannot retrofit a receipt. Version control history starts wherever you happened to start it, and the system almost always predates the repository.

The table below identifies the three dated entries that changed the reconstruction:

| Date | Version | Engine output | Durable artefact |
| --- | --- | --- | --- |
| 2025-12-18 | v0.1 | Define | voice.md |
| 2025-12-20 | v0.2 | Understand | icp.md |
| 2025-12-22 | v0.3 | Position | messaging.md |

Those artefacts became inputs for later workflows. The 2025 Framework called them engines because their creation felt sequential, but production showed several engines reading the same files before and during a run.

My first reconstruction was wrong because I searched Git alone. The three dated entries in the [public Operator Logs](https://hendry.ai/ai-marketing/operator-logs) corrected the sequence and changed my account of the architecture. The polished article shows the current model; the timestamped record shows how I reached it.

The later period has its own record, and this account is reconstructed from it. Every working session closes by appending a dated entry to a session log, and every engine change lands as a version row in a changelog.

That record carries 80 dated session entries between 8 February and 7 August 2026, plus 125 engine versions across five changelogs. The 8 March move of the ICP, messaging, offerings, and company files, and the voice rules that followed on 17 March, each carry their own entry naming the files it touched.

A claim about how a system evolved should be checkable against a record written while it was evolving. Anyone auditing the sequence can count the same rows I did.

## The old model failed the verb test

The 2025 Framework put eleven engines into Foundation, Execution, and Optimisation layers. Production removed most of that structure. A stricter test replaced layer membership as the criterion for existing: an engine had to name its action, its artefact, and the contract separating it from its neighbours. Boxes that described an outcome failed. So did boxes whose work was already happening elsewhere in the loop. Eight operating verbs came through, with Orchestrate coordinating them and Replicate carrying the architecture into another approved Context. The same test settled a second question quietly. A new tool or a new repository does not earn its own engine, however useful the tool is.

The verb test asks three questions of each proposed engine:

1. What distinct action does the agent perform?
2. Which concrete artefact or state change does that action leave for the next engine or reviewer?
3. Does that contract remain distinct from the engines beside it?

| 2025 element | Production evidence | 2026 decision |
| --- | --- | --- |
| Define, Understand, Position | Produced shared Context files used by multiple workflows | Moved beneath the loop as Context −1 |
| Nurture | Combined channel delivery, follow-up timing, response capture, qualification, and conversion work | Split across Distribute and Convert |
| Optimise | Named a broad outcome without a distinct input, action, output, or owner | Became Iterate |
| Grow | Duplicated outcomes produced elsewhere in the loop | Removed |
| Data and Signal | Required separate input contracts, persistent scoring state, decay rules, and owned outputs | Added as operating engines |
| Orchestration | Routed work across engines | Became Orchestrate, the system engine for contracts and cross-engine coordination |
| Replication | Reproduced the architecture in another Context | Became Replicate, outside the numbered sequence |

Eight operating verbs survived: Data, Listen, Signal, Create, Distribute, Convert, Measure, and Iterate. Orchestrate coordinates those verbs. Replicate carries the architecture into another approved Context.

The same test stopped implementation tools from inflating the public taxonomy. Create-Articles, Create-Images, and the executable validator remain capabilities inside Create; a different tool or repository does not automatically earn another engine box.

*Figure: The verb and output contracts set the 2026 boundaries.*

## The loop needed Context and two spines

The 2026 operating loop runs Data, Listen, Signal, Create, Distribute, Convert, Measure, then Iterate. Context sits at −1, one step before the sequence, supplying every engine with approved inputs. That position matters more than the ordering does. Evidence comes from Measure, Iterate proposes a change, and an authorised owner decides whether canonical Context may change at all. Orchestrate and Replicate sit outside the loop, because neither performs a further marketing action. Orchestrate coordinates contracts between engines. Replicate carries the governed architecture into a different approved Context. Two spines then run across the whole model, and keeping them separate is deliberate rather than tidy. A loop of eight verbs is the visible part. The parts that decide what may cross a boundary are not in the sequence.

Two spines cross the full model:

- **Governance + Verify** controls evidence, provenance, approval, and release boundaries.
- **Protocol + Interop** controls how engines, models, tools, and external systems exchange Context and actions.

Protocol can make a capability reachable. Governance determines whether an engine may trust its response, change canonical Context, or advance an output, which is why connection and authority cannot share one label.

The Linux Foundation placed MCP and AGENTS.md within the [Agentic AI Foundation in December 2025](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation). Open protocol work can reduce bespoke connectors. It does not remove permission boundaries, stable Context, or evidence requirements.

I use the content system to research, draft, plan figures, map sources, and run deterministic checks. It can complete much of that bounded work without me, but it still stops before this draft enters a CMS or changes a public claim.

*Figure: Measure supplies evidence, and Iterate proposes a change. An authorised owner must approve it before canonical Context changes.*

## The quality layer moved from prompts into code

Quality control in this system is now a program, not an instruction. The move started in Build Log 001, where an 89-line checklist made an article worse rather than better. Past a certain volume of rules, the model stopped applying them consistently. A completed reference example restored the expected output. Splitting image work and validation into their own engines cut the material competing for attention inside one context window. The decisive change came later: validation left the prompt entirely and became an executable running in its own process, outside the model that produced the text. Instructions are advice a model may weigh. An exit code is not. That is the whole difference between the two quality layers.

### The failed self-grading pass

I then asked the generating model to inspect its own prose. It reported a pass while the article still contained patterns prohibited by the rulebook, which made the self-grading loop another claim rather than independent evidence.

That failure moved validation into `tools/validate/validate.mjs`. The executable reads the voice and validation documents at runtime, extracts the visible text, and returns rule identifiers, paths, excerpts, counts, and an exit code from a separate process.

Create-Compiler remains in the repository as history. Its useful cross-boundary checks now live in the executable validator, where the generator cannot award itself a pass.

### Five controls from production failures

The system produced several reusable rules:

| Failure | System rule | Enforcement |
| --- | --- | --- |
| A model reports that its work passed | Evidence defeats self-report | Show links, counts, matches, and command output |
| Prompt rules drift from the validator | Compile each validator rule directly from the governing voice and validation documents | Validator reads the canonical rulebook at runtime |
| The generator grades its own prose | Run article generation and deterministic validation in separate processes with separate exit states | Executable process returns an exit code |
| A fix lives in one artefact | Promote each recurring failure into a shared rule, test, or maintained component | Rule, test, or shared component absorbs the fix |
| A consequential production action lacks a reversible staging state, recorded diff, or owner review | Require owner approval after a draft, diff, or dry run | A recorded diff or dry run precedes the named owner's approval and any production change |

Anthropic's November 2025 account of [long-running agent workflows](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) describes the same need. Progress files, Git history, clean handoffs, and end-to-end tests help a fresh context continue the work.

*Figure: The validator loads the rulebook at runtime and returns independent evidence. Drafts, diffs, and dry runs preserve owner approval.*

## The release used five acceptance layers

Five acceptance layers ran on this release, because no single check covers every class of failure. A typed source of truth keeps labels, readiness values, and summaries consistent wherever code renders them. It proves nothing about the live database, and nothing about whether a page fits a phone. Each layer below it exists to answer a question the ones above it structurally cannot. Passing four of five is not a pass. The release counted as complete only when every layer produced its own evidence in its own environment, from typed source through to a rendered page on a real viewport. Most of the cost of this method sits in that last requirement. Evidence has to come from where the failure would actually appear.

| Layer | Evidence required | Failure class covered |
| --- | --- | --- |
| Typed model | One code source for symbols, labels, readiness, and summaries | Components, summaries, and machine-readable surfaces inventing vocabulary outside the current typed release model |
| Guarded CMS migration | Exact signals, dry run, snapshot, transaction, readback, rollback, and no-op replay | Broad rewrites and partial content drift |
| Deployment ordering | New code live before CMS content depends on it | Content references a renderer that the current production release cannot interpret, test, or safely display |
| Live acceptance | Public routes, metadata, schema, and machine-readable endpoints agree | Residual language, label, metadata, schema, and machine-readable endpoint drift after the content migration |
| Visual acceptance | Desktop, both themes, and true mobile device metrics | Overflow, unreadable labels, and stale presentation state |

I shipped code before applying content that depended on its renderer. The migration first proved that it could restore the exact prior database state; after the production apply, it read every target back and replayed the migration as a no-op.

A changing second run would have shown that the database had not settled. Keeping the 2025 article at [its own URL](https://hendry.ai/ai-marketing/framework/2025) also preserved the earlier model for readers and citations when the canonical Framework URL changed editions.

This method takes more work than editing one article in an admin panel. It leaves a reusable path through typed source, scoped migration, rollback proof, readback, and visual acceptance instead of a collection of manual corrections that cannot be replayed.

*Figure: Code precedes dependent content. Rollback proof, readback, and a no-op replay verify the migration state.*

## Acceptance found the failures that mattered

Every acceptance pass found something, after I had already decided the release was finished. Deterministic checks caught the machine-visible drift first. Three labels still carried shortened spine language after the broader migration. Live readback found one section heading and two subheadings the migration had missed. The public frame still displayed v0.11.0 while the application had reached v1.9.0. None of that was visible in an admin panel, which is why the checks run against live surfaces rather than against intent. The rest of the defects needed environments those checks could not reach. Confidence that a release is finished is not evidence. Every pass I expected to be a formality returned something instead.

A desktop screenshot passed, but true device emulation at 390px found 23px of horizontal overflow. The top-tick SVG kept an intrinsic width while using absolute positioning; constraining it to the available inset removed all 23px in the next production build.

Human review caught the consequential error. A new homepage H1 claimed that I governed a complete AI-native marketing system, even though Measure and Iterate remained unfinished in the public implementation.

The homepage returned to the approved line:

> I build marketing functions that work, and design where AI fits in the system.

The typed readiness model exposed the mismatch, but no deterministic check could decide whether I had earned the positioning claim. I restored the approved line because the workflow kept that judgement with me.

## The implementation record spans several environments

The Framework was not built on this website. Hendry.ai is where the receipts are published and maintained, which makes it the visible surface rather than the boundary of the work. The implementations behind it come from personal, multi-brand, and enterprise projects, and parts of those cannot be shown here at all. What can be stated is the range: GTM workflows, Data and Signal pipelines, governed Context, Create plus Verify, an enterprise website, evaluation work that exercises Measure, and mktr, an MCP serving path now used by a marketing team. A second stream runs alongside it, packaging marketing practice as reusable skills. A framework demonstrated on one site proves less than one that has survived several environments.

### Hendry.ai is the publication surface, not the boundary

The previous draft made Hendry.ai look like the boundary of my work. It is the public surface where I can show maintained receipts, while the Framework itself comes from personal, multi-brand, and enterprise projects.

Across those environments, I have built GTM workflows, Data and Signal pipelines, governed Context, Create + Verify, an enterprise website, and evaluation work that exercises Measure. I also built `mktr`, the MCP serving path now used by a marketing team through Teams, Copilot, and Claude; the organisation, private Context, and usage data remain outside this article.

### Reusable skills are the next build stream

A separate workstream packages marketing practice as reusable skills for Claude, Codex, and Gemini. Its internal evaluation system tests whether a skill follows its own claims, adds value beyond a plain instruction, and behaves reliably across jobs. It keeps null and negative results instead of turning them into success stories.

The planned Hendry.ai section will organise finished skills by the job a reader needs to complete. The longer-term target is autonomous execution inside that section: you choose a job, and the system runs and verifies a finished skill.

Explicit permissions, an evaluator, and a safe stop still define what the system may change or publish. The section's final name is open.

### Nothing signs a skill file

Getting a skill from one machine to another is the part I have no good answer for. An audit of one public skills registry [found 341 malicious entries among the 2,857 skills it examined](https://www.koi.ai/blog/clawhavoc-341-malicious-clawedbot-skills-found-by-the-bot-they-were-targeting), most of them one coordinated campaign wearing the names of popular tools. Nothing signs a skill file, so a registry listing tells you what a package claims and not what it does.

So the skills I share move one way, carried by me, read before adoption, with a digest binding the version I reviewed. It does not scale past one person. I would rather say that plainly than describe a distribution story I have not built.

| Work | Build | Evidence |
| --- | --- | --- |
| Hendry.ai content system | Governed Context, Listen, Create, and partial Convert and Orchestrate | Public receipts and maintained artefacts |
| Enterprise GTM and data | GTM workflows, Data and Signal pipelines, and orchestration | Private delivery records; employer names, payloads, and internal results are omitted |
| Enterprise website programme | Website, design-system, and governed delivery work | Private delivery records; the project name and implementation details are omitted |
| Grounded content and evaluation | Governed truth, Create + Verify, deterministic checks, and Measure evaluation | Documented privately and de-identified |
| Marketing skills workstream | Portable skills plus claim, constraint, baseline, and reliability evaluation | Private work in progress; project naming, corpus identities, and named grades are omitted |
| MCP team deployment | mktr through Teams, Copilot, and Claude | mktr is public; the organisation, private Context, and usage data are omitted |

The table does not claim one completed end-to-end loop in a single environment. It shows the same contracts surviving different constraints while each receipt stays within its permitted evidence boundary.

### What Hendry.ai can prove directly

The Hendry.ai ledger is narrower. It shows what the site can support with public receipts rather than inventorying my work or setting a ceiling on my operating maturity.

| **Engine** | **Evidence on Hendry.ai** | **Public boundary** |
| --- | --- | --- |
| **Create** | [OPEN](https://hendry.ai/ai-marketing/operator-logs/create-articles) | No run through an outside validator is on record, and no system measures whether an AI cites it. |
| **Data** | [SAMPLE OPEN](https://hendry.ai/ai-marketing/operator-logs#data) | The deployment runs inside enterprise work, so what a reader can open is its dated record: what changed, what broke, and what we do now. |
| **Listen** | [SAMPLE OPEN](https://hendry.ai/ai-marketing/operator-logs#listen-competitors) | Eight of twelve tested is coverage, and a test is still short of proof. The sweep runs inside enterprise work, so what a reader can open is its record. Every finding carries its source, the reason it was picked, and a confidence label, and the first spot checks still found weak sourcing. The listening engine in this site’s own log is dormant. |
| **Signal** | [SAMPLE OPEN](https://hendry.ai/ai-marketing/operator-logs/signal) | One zero stays visible: the rules that would decide which figures may leave are written, tested, and left unwired, and a test fails if anything uses them. The system runs inside enterprise work, so what a reader can open is its record. |
| **Distribute** | [SAMPLE OPEN](https://hendry.ai/ai-marketing/operator-logs/distribute) | No record yet ties what goes out to what it brings in. The catalogue and the enterprise release path run inside enterprise work, so what a reader can open is their record. |
| **Convert** | [SAMPLE OPEN](https://hendry.ai/ai-marketing/operator-logs/distribute) | Proven on a test contact, inside enterprise work, so what a reader can open is its record. How many real replies it brings is not published. Routing stays a zero until something ships. |
| **Orchestrate** | [SAMPLE OPEN](https://hendry.ai/ai-marketing/operator-logs/orchestrate) | The crew and its gates run inside enterprise work, so what a reader can open is their record. Some repositories have no automatic checks on a server, so their gates run only where an agent runs them. No engine is wired to the conformance registry, although one checker reads it. |
| **Replicate** | [SAMPLE OPEN](https://hendry.ai/ai-marketing/operator-logs#replicate) | Be strict about the second half: no second brand, no multi-tenant routing and no second deployment exists. A hand fork of a route tree is not replication. The one completed port sits behind a login and is noindexed by design, so what is published is its log rather than the deployment. |
| **Measure** | NOT SHOWN | Outcome measurement is partial and the row says so. The click-attribution work diagnosed why roughly half of click events arrive with an empty destination, designed a destination-independent taxonomy, then shipped under two percent of it. The write-up records the mechanism as untested rather than claiming it failed. |
| **Iterate** | NOT SHOWN | One loop. The ceiling is real and this row does not claim more. |

This table is projected from the framework’s typed source rather than authored here, so it states the current evidence position rather than the position on this log’s own date.

Private and enterprise work can shape the model even when its receipts cannot be disclosed on Hendry.ai. I therefore keep the de-identified capability record separate from the public ledger, because each supports a different kind of claim.

### Autonomy by task

Autonomy also changes when I classify tasks instead of the whole system. My work spans L2 to L4: fixed workflows sit at L2, and consequential actions stop at L3. Bounded local engineering reaches L4 when agents act inside repository, permission, retry, and validation guardrails under my monitoring.

The Build Log pilot demonstrates that distinction. LangGraph routed and resumed bounded work, then stopped before live links or CMS when image evidence failed; access to sensitive data remained a separate permission decision.

Public claims, canonical Context changes, CMS writes, publication, deployment, and permission changes remain explicit human gates. Those gates describe retained authority, not the ceiling of the engineering work around them.

OpenAI describes this production pattern in [Running Codex safely at OpenAI](https://openai.com/index/running-codex-safely/): low-risk work moves inside defined technical boundaries, higher-risk actions stop for review, and telemetry preserves an audit trail. I use the same division between agent preparation and human promotion.

The content-approval gate also has to survive a change of model, session, operator, or release process. Permissions, draft states, migration modes, and protected files carry that boundary more reliably than a sentence in a prompt.

*Figure: Bounded local work reaches L4. Canonical Context changes and external effects remain human-gated.*

## What the reconciliation cost and returned

This release has a quality record and no ROI figure. I can report 180 guarded edits and four classes of defect caught before the release settled. I cannot report a monetary return, because operator hours, model and API spend, and avoided rework were never isolated while the work was happening. That is a measurement failure rather than a modelling one. Estimating the inputs afterwards would not repair it. The inputs either exist or they do not, and reconstructing them produces a number with unearned precision. What this release does leave is the shape of the ledger it should have kept from the first edit. That is the cheapest correction available, and it has to start before the first edit rather than after the last one.

### What the release can prove

[Build Log 001](https://hendry.ai/ai-marketing/operator-logs/build-log-001-content-system) used a different method. It modelled the cost of a traditional content function against an AI-native operating model, then priced human QA and governance into the result. Reusing its headline here without the same input ledger would turn an estimate into a result.

The available cost and return record looks like this:

| Ledger | What is recorded | What remains unmeasured |
| --- | --- | --- |
| Implementation cost | Typed model, migration tooling, deployment passes, live checks, visual QA, and owner review | Operator hours and blended labour cost |
| Tool cost | Tools, services, and infrastructure used during the named release are recorded | Release-specific token and API consumption |
| Quality return | Label drift, stale versioning, mobile overflow, and a maturity overclaim were caught before the release settled | Expected cost of a public correction or credibility loss |
| Reuse return | Typed source and guarded migration pattern can support later updates | Measured hours saved when the next approved model change crosses every public and machine-readable surface |
| Governance cost | Human approval remains required for Context and publication | Ongoing human review time per release remains unmeasured in the current ledger |

The calculation becomes possible once those inputs exist. These two formulae keep implementation and ongoing governance costs visible:

`Return = avoided repeat-audit cost + avoided corrective-release cost + future update time saved`

`Net ROI = (return − implementation cost − ongoing governance cost) ÷ implementation cost`

### What the next release must measure

Next time I will capture hours by phase, model and API costs, and the stage where each defect appears. The ledger will also separate discovery, correction, and propagation time while retaining the baseline that existed before migration.

This release therefore records conformance and defects rather than economic return. A later ROI claim will need the cost and outcome telemetry captured while the work happens, not reconstructed afterwards. That evidence will make returns comparable across later releases.

*Figure: The ledger records implementation scope and four defect classes. Monetary return remains uncalculated because hours and costs were absent.*

## A framework-reconciliation playbook

Five steps, in this order, would carry another framework reconciliation. Run the verb test on the model first, so the components that survive are the ones with an action, an artefact, and a contract. Name the single writable owner of canonical Context next, before any workflow depends on it. Map every public and machine-readable surface that repeats the model. Release reversibly, with the rollback proven before the apply rather than after. Start the cost ledger at the first edit, because it cannot be reconstructed later. Order matters more than any individual step here. Choosing a runtime before settling the model, or naming an owner after the workflows already exist, produces work that has to be redone rather than extended.

### Start with the model and its evidence

Ask what each component does, what it produces, and which contract makes it distinct. Put shared prerequisites in Context, keep tools inside the function they serve, and track built, partial, and designed work separately. Do that before selecting a runtime.

### Name the authority before the workflow

Choose one writable source for voice, ICP, messaging, constraints, and approved facts. Stamp every derived copy with that source's commit, then list the tasks an agent may complete without stopping and the changes that still require a named owner.

In the Build Log pilot, generation and validation could continue without me, but failed image evidence blocked live-link and CMS steps. State and permissions enforced that boundary across a pause and resume. The stop survived both transitions.

Naming the authority is not enough if the name is a filesystem path. Moving the six repositories under one dedicated parent in August exposed how much had quietly depended on absolute locations, so every root now resolves relatively from a single registry.

The proof I trust for that class of change is narrow: rebuild the derived copies at a different root and compare the bytes. They matched.

### Map and migrate the whole surface

Inventory pages, components, metadata, schema, feeds, summaries, localised variants, archives, and AI-readable endpoints before changing content. Use exact targets, a dry run, snapshot, transaction, rollback proof, complete readback, and a final no-op replay. Then test the rendered result at the declared themes and viewport widths.

Visual acceptance belongs in that same sequence. This release passed on desktop and still failed by 23px at a true 390px viewport. The acceptance set must therefore name both themes and exact device dimensions instead of recording only that somebody "checked mobile".

One longer conclusion followed, and I record it here as a decision rather than a result. A release this careful cost what it cost mainly because the content lived in a database while its history lived in Git.

The direction now is to publish from the files themselves: content tracked in the repository, a build carrying no secrets, checks that must pass, and an approved merge as the act of publishing. Nothing has moved. I am recording the decision here because the reasoning belongs with the release that produced it.

### Separate Context, loops, and graphs

A 23 July 2026 research pass gave me clearer names for distinctions the build had already exposed. [Anthropic's context-engineering guidance](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) describes the model-facing information assembled for a turn; Hendry Context adds canonical ownership, provenance, drift checks, and controlled promotion around that runtime subset.

A bounded loop acts, observes, verifies, and stops at a declared limit. IBM published its [loop-engineering explanation](https://www.ibm.com/think/topics/loop-engineering) on 17 July 2026; I adopted the vocabulary afterwards rather than rewriting it into the original Framework history.

Graph engineering connects work with state, evidence, budgets, gates, and owners across a larger workflow or system. [LangChain's July 2026 account](https://www.langchain.com/blog/3-years-of-graph-engineering-with-langgraph) uses a new label for a method that teams have applied to graph-based agent workflows for years. The official [LangGraph Graph API documentation](https://docs.langchain.com/oss/javascript/langgraph/graph-api) describes one implementation through nodes, edges, checkpoints, loops, and resume behaviour.

A learning plane sits beside those three, and it earns its own rule. The index I compile from research records, session entries, wrap-ups, and authority entries is derived: a clean checkout rebuilds it byte for byte, a stale index blocks a session from closing, and nothing at run time reads it.

That shape came from an earlier attempt that failed. I made shared learning a live dependency of the runs that used it, and the shared store then could not be moved or retired until I had found every reader. A layer no run depends on is a layer you can delete and rebuild, which is what makes its contents worth trusting.

### Keep the runtime replaceable

For the Build Log pilot, the maintained builder still produced every article artefact. LangGraph routed and checkpointed the surrounding workflow, then stopped on failed image evidence before a live-link check or CMS step could run.

Hendry Context, the research record, validators, permissions, and people retained authority. The pilot proved one work-and-control slice, not the four graph views, the complete eight-engine loop, or a closed Measure-to-Context learning path.

A replaceable runtime still leaves two gaps on my side of the line. The first is persisted state: when the shape of a checkpoint changes, an older one either loads into the new code or it does not, and versioning that state and migrating it on load is the application's job. Cancellation is the second.

Stopping a run reaches its checkpoints, not the effects that already left the process, so anything reversible has to be registered as a compensating action before the forward action runs. Neither gap has bitten this pipeline, and the reason matters: the slice that runs today writes nothing outside the lab. Both become load-bearing on the first release that does.

The next useful test is Replicate. I will instrument that transfer from its first change and record hours, model and API costs, defects, rework, and propagation time while the evidence still exists.

*Figure: Use this as an audit sequence. Instrument cost before the first change if monetary ROI will become a release claim.*

## Questions and answers

### Why did the AI Marketing Framework change?

I built against the 2025 model and found shared inputs, marketing actions, and system controls at one level. The 2026 Framework separates governed Context, eight marketing engines, Orchestrate, Replicate, and two spines.

### What is the verb test?

The verb test asks what an engine does, which artefact or state change it produces, and whether its contract is distinct. A top-level engine must pass all three checks.

### Why is Context numbered −1?

Approved voice, ICP, messaging, facts, constraints, and state must exist before Data runs. Those inputs remain readable throughout the operating loop.

### What is currently evidenced on Hendry.ai?

Hendry.ai publishes its deepest implementation evidence for Listen and Create. It records one of five Convert components and partial Orchestrate work. This public ledger does not inventory private or enterprise implementations.

### What has been built outside Hendry.ai?

The de-identified record includes enterprise GTM workflows, Data and Signal pipelines, website delivery, governed Context, grounded Create + Verify, Measure evaluation, reusable marketing skills and their evaluation system, and MCP serving. A marketing team also uses the MCP agent through Teams, Copilot, and Claude; the organisation, private Context, and usage data remain outside this article.

### Where does the system currently reach L4?

Bounded local research, engineering, drafting, and validation reach L4 because agents propose and act within explicit guardrails while I spot-check the result. Consequential actions remain at L3: public claims, canonical Context changes, CMS writes, publication, deployment, and permission changes require explicit approval.

### How was the release verified?

I used typed source, guarded migration, deployment order, live readback, and visual acceptance. Evidence included 25 checks, a 121-route build, rollback proof, and a no-op replay.

### What was the ROI of the reconciliation?

The release recorded 180 guarded CMS edits and four failure classes. It lacked hours, model and API costs, and avoided-rework data, so monetary ROI remains unclaimed.

### Where can I read the earlier framework?

The 2025 edition remains at /ai-marketing/framework/2025. The canonical /ai-marketing/framework URL serves the current model. Keeping the archive at its stable path preserves earlier citations and leaves the old architecture inspectable.

### Is graph engineering the same as LangGraph?

Graph engineering is the broader, framework-independent design of work, state, loops, evidence, budgets, gates, and authority. LangGraph routed and checkpointed one work-and-control slice. The builder, Context, validators, permissions, and people retained authority.
