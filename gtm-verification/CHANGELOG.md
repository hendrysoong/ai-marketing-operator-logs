# GTM — Verification and Sources — Changelog

> Part of the [AI Marketing Operator Logs](../README.md) by [Hendry Soong](https://www.hendry.ai)
> Canonical source: [hendry.ai/ai-marketing/operator-logs/gtm-verification](https://www.hendry.ai/ai-marketing/operator-logs/gtm-verification/)

Mirrored from the canonical page above, newest first.

---

## A Failed Command Was Read as Nothing Found Three Times

**Date:** August to December 2026
**Type:** Learning
**Generation:** SYSTEM

In one session a failed command was read as nothing found three times, and one tool reported missing stood in 50 files. Earlier, a file pattern had skipped subfolders, so a count came out one short. In December Claude told me no address for my lead agent was on record, because it had searched its own files and skipped the mail connector. A zero now counts only if the call succeeded.

**Principle:** Trust a zero only when the call succeeded and searched the right place.

**Tags:** System, System, Learning

---

## Reply Rules and Scripts Misread Automatic and Human Mail

**Date:** October to December 2026
**Type:** Learning
**Generation:** SYSTEM

Automatic replies had counted as replies, so a reply had to come at least five minutes after the email. Later our two-minute rule called a person's 41-word answer automatic. A script cut each email at a line starting with "On", taking it for a quoted reply. Subject lines did not show which emails were calendar notices. So every inbound email was read one by one, and the check refuses to run while one is unread.

**Principle:** Judge a reply by its body, since timing rules and subject lines misread both ways.

**Tags:** System, System, Learning

---

## A Status Field Said Not Started After the Work Was Done

**Date:** December 2026
**Type:** Learning
**Generation:** SYSTEM

A status field nobody updated said the work had not begun, although the activity record showed it was done. Two other items counted as done only because their date had passed. A script now compares two live reads record by record. Changes made by the clock get their own label, and counts come from the activity record.

**Principle:** Count progress from the activity record, because a status field only says what someone typed.

**Tags:** System, System, Learning

---

## An Independent Checker Was Right Four Times and Wrong Twice

**Date:** October to December 2026
**Type:** Learning
**Generation:** SYSTEM

A separate checking program refused a workbook four times, each for a real fault, such as a group counted twice. Twice the checker itself was wrong. The hosted page's own check never gave a verdict in four tries, so the data behind it was checked by a separate program instead. Another checker broke on its second run, because its search for input files also matched its own output.

**Principle:** Run a generator twice before you report its figures.

**Tags:** System, System, Learning

---

## Rules Need Must-Block Tests and a List of Their Gaps

**Date:** August to December 2026
**Type:** Learning
**Generation:** SYSTEM

A typing error switched a new check off while every should-only-warn test passed. Only sentences that must still be blocked showed it was dead. Approved wording now has to pass a rule before the rule may block. The draft checker also lists what it does not check. Until then a green result had looked complete.

**Principle:** Test a loosened rule with sentences that must still block, and list what the checker skips.

**Tags:** System, System, Learning

---

## Renaming Would Have Switched Two Checks Off Silently

**Date:** 17 December 2026
**Type:** Learning
**Generation:** SYSTEM

A planned rename in the approved facts would have silently switched two checks off, because both looked for the old names and would have passed every draft. Two failing tests in a trial copy gave it away. The checks now read the names from the approved facts. In the rebuild, approved wording also got lost between two modules while every unit test passed, so a test from end to end now guards it.

**Principle:** A rename can disable a check silently, so test the whole path from facts to verdict.

**Tags:** System, System, Learning

---

## Checking Another AI's CRM Answers Claim by Claim

**Date:** 11 to 15 December 2026
**Type:** Learning
**Generation:** SYSTEM

In a blind test two Microsoft Copilot assistants got the same question, with our counts hidden as the answer key. One put a right number under a wrong label. Microsoft Copilot Cowork's report on a follow-up became 182 claims, each checked by two routes into the CRM. Of those, 76 were confirmed, 30 contradicted, 29 partly right, 42 not checkable and 5 open. A claim not word for word in its text stops the run.

**Principle:** Split another AI's answer into single claims and judge each against your own reads.

**Tags:** System, System, Learning

---

## Checks Reported Success Without Seeing What They Claimed to Test

**Date:** August to October 2026
**Type:** Learning
**Generation:** SYSTEM

Checks went green for the wrong reason. One crashed before its first finding, one read the exit code of the wrong program, and one swallowed an error and counted it as a pass. A phrase checker said clean on a page that was not on its list. Each check must now fail on a known bad case, and absence is proved on the rendered page.

**Principle:** Ask what a check would say if the thing it tests were missing.

**Tags:** System, System, Learning

---

## The First Sign-Up Check Flagged Present People as Missing

**Date:** 21 to 23 October 2026
**Type:** Fix
**Generation:** SYSTEM

One command, given the date, matches every sign-up to Salesforce. The first version flagged 32 sign-ups as missing, but 28 were there. A second program, written separately and searching wider, caught it before the file went anywhere. When two records were created on the same day, different runs picked different ones for the same person. The order of choice is now fixed, and two runs give identical files.

**Principle:** Let a separately written second program check the first, and fix the tie-break order.

**Tags:** System, System, Fix

---

## Generation Never Blocks and Consent Has Limits

**Date:** August to September 2026
**Type:** Decision
**Generation:** SYSTEM

I ruled that the document always ships. A claim the approved facts cannot support becomes a marked gap, a line labelled as the user's own, or goes to someone who can clear it. A receipt labels every factual line by its source, and eleven points were tested live before and after. Three kinds of claim stay refused whatever the user accepts, because the person accepting the risk is not the one exposed.

**Principle:** Consent fails when the person accepting the risk is not the person exposed to it.

**Tags:** System, System, Decision

---

## Our Summariser Kept Dropping the Limits That Mattered

**Date:** August to September 2026
**Type:** Failure
**Generation:** SYSTEM

The summariser of the approved facts kept 50 of 1,486 characters of one note and dropped a refresh rule standing since July. It took three repairs. On the third, all 29 dropped sentences were read, and 15 of them should have stayed. Words that say a person disputes a claim now count as limits. The draft checker also warns when a rewording drops a word such as average.

**Principle:** A short version may drop an example, never a limit, so read the dropped sentences.

**Tags:** System, System, Failure

---

## A New Rule Reached Two of Seven Texts

**Date:** August to September 2026
**Type:** Failure
**Generation:** SYSTEM

A rule change landed in two of the seven texts that state it, and the text every assistant reads first still said the opposite. Four generated writing packs kept the old rule, so the fix went into the generator. Two files were exempt from the punctuation scan, and behind one of them a banned mark had just slipped in. Searching everywhere for the old wording must now return zero hits.

**Principle:** After a ruling, search every text for the old wording and accept only zero hits.

**Tags:** System, System, Failure

---

## A Script Returned Old Data Under a New Date and Called It Valid

**Date:** 19 to 28 August 2026
**Type:** Fix
**Generation:** SYSTEM

For a new date, a report script returned August's export under the new date and called it valid, because it checked the label and not the event. Asked what breaks next time, 20 agents found it. It now compares the real start date and stops. The date also stood in four files while the instructions named three. A made-up export had found four bugs five days early.

**Principle:** Check the thing itself, and test on a made-up export first.

**Tags:** System, System, Fix

---

## A Wrong Certification Claim Passed as a Warning

**Date:** August 2026
**Type:** Failure
**Generation:** SYSTEM

The first draft checker blocked only false figures, so for about half an hour a wrong certification claim came back as a warning. I had said what a user may override, and it was coded as severity, an answer to a different question. A second check blocked 5 of 8 ordinary user sentences, since earlier tests had used only our own. Both are now measured on user sentences.

**Principle:** Name the question a ruling answered before coding it, then measure on real user sentences.

**Tags:** System, System, Failure

---

## Every Check Passed While the Page Was Wrong

**Date:** 13 to 27 August 2026
**Type:** Failure
**Generation:** SYSTEM

A company page said 12 days to go when it was 8, because the date it counted from was typed into the program. Every check had passed, since they looked at form: length, punctuation, emoji. An edit that cut a master page to a quarter of its length also passed. Every number in a sentence is now filled in by the program or compared with it.

**Principle:** A check of form cannot tell whether a number is right.

**Tags:** System, System, Failure

---

## An Audit Found a Paragraph Saying 280 That Added to 34

**Date:** 11 to 27 August 2026
**Type:** Learning
**Generation:** SYSTEM

An audit by 177 agents assumed nothing in a report was right. The worst error was live. A paragraph said its groups add up to 280, but they added up to 34. It had passed 18 build checks, 110 independent checks and a first round of agents. A reader adding up its numbers found it. Builds now refuse a document whose parts don't add up to its total.

**Principle:** Plan time to read the finished page the way its audience will.

**Tags:** System, System, Learning

---

## One Master Page, Cut by Program for Three Readers

**Date:** 11 to 27 August 2026
**Type:** Decision
**Generation:** SYSTEM

A report on a send feeds three readers from one master page. The shorter versions are cut by program, so they cannot drift, and a number that needs a paragraph of warnings stays off the wider page. Names stay off pages that get forwarded. The page shows reference numbers, a separate file holds the names, and the build fails if a name reaches the page. Status and warnings are printed on the page itself.

**Principle:** Cut every shared version from one master by program, and fail the build on a leak.

**Tags:** System, System, Decision

---

## A Page May Claim Only What Its Inputs Can Test

**Date:** 12 to 26 August 2026
**Type:** Fix
**Generation:** SYSTEM

An attendance section stayed empty, as if the platform had no data. The script looked for nine field names typed from memory and matched none of the rows. Another page gave records a label that its script could not test, because it never read the source the label described. Most of those labels were wrong when checked.

**Principle:** A page may claim only what its inputs can test.

**Tags:** System, System, Fix

---

## The Booking Tool's Raw List Overcounted Meetings Wildly

**Date:** 25 to 26 August 2026
**Type:** Learning
**Generation:** SYSTEM

A report ended at attendance because the booking tool was not connected, and it was not even listed as missing. A script then followed each person from invitation through registration, attendance and question to booking. Calendly's raw list overcounted wildly, so only a booking made on the link shown after the session counts. A report that stops at a stand-in has to say so and name who can close the gap.

**Principle:** A report that stops at a stand-in must say so and name who can close the gap.

**Tags:** System, System, Learning

---

## Every Limit Now Says Whether Someone Chose It or Measured It

**Date:** 24 August 2026
**Type:** Learning
**Generation:** SYSTEM

A length limit of 294 characters was labelled measured, but the median of 16 sent emails was 346. The limit stayed, because the long emails were the error it should catch. Only the label changed, and the rule is locked across the repository. Every limit now says whether someone chose it or measured it.

**Principle:** Label every limit as chosen or measured, so nobody mistakes a rule for a finding.

**Tags:** System, System, Learning

---

## Reviewers Missed What a One-Line Attack Found in the Workbook

**Date:** 18 to 19 August 2026
**Type:** Failure
**Generation:** SYSTEM

A program-built workbook passed 37 checks. A reviewing agent beat them in one line: open the right file, throw its rows away, and a wrong workbook still passed all 37. The checks proved only that a file was opened. About a third could never fail. Five focused reviewers also missed that the workbook answered one of two questions. One reviewer who asked what nobody had checked saw it at once.

**Principle:** Ask what nobody has checked yet, and try to break your own check in one line.

**Tags:** System, System, Failure

---

## The Sending Tool's Own Exports Contradicted Our Workbook

**Date:** 18 August 2026
**Type:** Failure
**Generation:** SYSTEM

A hand-built workbook listed people as sent. The email tool's own exports showed 31 of them had never been emailed, and 12 of those were marked sent and delivered. The CRM had never held that fact, so no care with CRM data could have got it right. Two exports of one send also had similar names and counted different things. A bounce test told them apart.

**Principle:** A file name is a claim, so test what a file counts before you use it.

**Tags:** System, System, Failure

---

## Seventeen Agents Tried to Disprove 16 Claims and 4 Fell

**Date:** 13 to 18 August 2026
**Type:** Learning
**Generation:** SYSTEM

No figure leaves the repository until two agents with different briefs have tried to refute it. In one round 4 of 16 main claims fell, none through a calculation error. A hostile second pass corrected 14 of 36 verdicts. Five of our own claims were withdrawn in one day, and every one was found by an agent told to refute. None came from an automatic check.

**Principle:** Ask agents to refute a figure before it leaves, and compare named findings, never counts.

**Tags:** System, System, Learning

---

## Four Times in One Day the Agent Named an Unmeasured Cause

**Date:** 13 August 2026
**Type:** Learning
**Generation:** SYSTEM

On 13 August the agent four times named a cause it had not measured, three of them about what a reader sees. The next day my agents and I built an argument on a decision whose name did not exist, although the quote itself was right. Now the agent opens the page or the code before it says what they show, and checks a decision's name in the owning repository before citing it.

**Principle:** Name a cause only after you have opened the page or code.

**Tags:** System, System, Learning

---

## Perfect In Place, Broken In The Inbox

**Date:** 10 August 2026
**Type:** Fix
**Generation:** SYSTEM

A shareable HTML report pulled stylesheet and logo by relative path. Opened from its own folder it looked finished. Sent alone it arrived unstyled, with a missing image and three dead links. Nothing about viewing it in place showed that. Copy the file into an empty directory and open it with the network off. Where a neighbouring team owns a self-contained builder, run theirs.

**Principle:** Test a shareable file by copying it to an empty directory and rendering with the network off.

**Tags:** System, System, Fix

---

## Mark The Quotation, Exempt Only What Is Inside

**Date:** 10 August 2026
**Type:** Decision
**Generation:** SYSTEM

A generated page had to show buying criteria in language a reader could act on. It reproduced canonical sentences authored and owned elsewhere. Some broke a house formatting rule covering generated surfaces. Rewriting them would make the page a second author of a definition that already had one. Dropping the rule would lose it everywhere. Mark the quotations in the markup and exempt only their contents.

**Principle:** Encode a marked, narrow exemption in the markup instead of weakening a rule silently.

**Tags:** System, System, Decision

---

## Read The Sibling's Column, Do Not Re-Derive It

**Date:** 9 August 2026
**Type:** Learning
**Generation:** SYSTEM

An allocation run needed to know whether a technical buying group was reachable at each account. A sibling repository already publishes a column for exactly that. A fresh title pattern was written instead, and it ran a third as wide. Nothing failed. No gate could see it, because both numbers were plausible. The derived figure would have understated the allocated count by a factor of three.

**Principle:** Where another team publishes a decode, read their column, and label anything you derive on the run.

**Tags:** System, System, Learning

---

## The Frontier Answer Was Narrower, Not More Sophisticated

**Date:** 9 August 2026
**Type:** Learning
**Generation:** SYSTEM

Asked whether searching titles and contacting people was amateur, the answer was half. A title search is the highest-certainty deterministic signal, the only resolver reaching accounts where you hold nobody. The amateur half was no recorded rule, no stopping condition. You cannot separate bad list from bad copy. One documented team cut nineteen signal types to six and traded coverage for a higher meeting rate. Narrowing was the win.

**Principle:** When a plan has more instruments than plays, cut to one goal and three plays.

**Tags:** System, System, Learning

---

## Put The Unworked Problem Beside The Worked One

**Date:** 9 August 2026
**Type:** Architecture
**Generation:** SYSTEM

A disposition table only became useful when reordered. The unreachable bucket and the no-trigger bucket sat directly above the contested one. That contested bucket had absorbed most of the effort. Every number had been reported before, in different documents and different sessions. The ratio between them had never been visible. It was more than an order of magnitude, and the work had gone into the small side.

**Principle:** Order a status table by size of problem rather than by order of work.

**Tags:** System, System, Architecture

---

## A Refusal Has Two Halves And A Machine Needs One

**Date:** 9 August 2026
**Type:** Architecture
**Generation:** SYSTEM

The join refused to fuzzy match a company name. That is correct: a fuzzy match is a qualification judgment. Point it at a list a person works by hand and it is only half right. The operator never learns a near-identical record sits in the frame. Do not decide and do not tell are separate rules, and only the first binds. A lookalike withdraws a verdict, never asserts one.

**Principle:** When a mechanism refuses, tell the human downstream what it saw, and let warnings only withdraw verdicts.

**Tags:** System, System, Architecture

---

## A Count In Prose Beside A Pattern Nobody Persisted

**Date:** 9 August 2026
**Type:** Failure
**Generation:** SYSTEM

Three documents recorded how many search strings a role pattern carried. None stored the list. The figure could not be reproduced by anyone, including its author. The shipped pattern carries a different number of branches. The citation checker was green on all three files, because a citation proves provenance and never relevance. The arity rule had been learned already and never generalised past one artifact class.

**Principle:** Emit the list from the mechanism or assert its count in a test, and generalise once.

**Tags:** System, System, Failure

---

## A Rule Written One Level Coarser Than Its Constraint

**Date:** 9 August 2026
**Type:** Learning
**Generation:** SYSTEM

A blocking rule was written as a property of one attribute alone, so it blocked everything carrying that attribute. Its justification depended on that attribute and a second one together. Splitting it released a material share of the held set. No new data was gathered. The person who saw it remembered what had already been sent, which no export records.

**Principle:** Ask what a blocking rule's justification is a property of, then check the category is not coarser.

**Tags:** System, System, Learning

---

## A Completeness Ruling Is Not A Feasibility Blocker

**Date:** 9 August 2026
**Type:** Learning
**Generation:** SYSTEM

A precedence ruling was carried as a blocker on shortlist delivery for several turns. It governs only the contested slice. The large majority allocate on evidence alone and need no ruling at all. The shortlists could have been cut at any point, with the contested rows parked in a named pending bucket. Treating one as a feasibility blocker delays work for nothing.

**Principle:** State what a blocking ruling governs and what it does not before letting it stop a build.

**Tags:** System, System, Learning

---

## A Report Cannot Announce Its Own Retirement

**Date:** 9 August 2026
**Type:** Learning
**Generation:** SYSTEM

Work was pointed at a neighbouring repository's planning report. Live path, no superseded banner. A decision record dated eight days later had already replaced that design with a matched control and a pre-registered verdict rule. Building on the report would have been correctly cited, gate green, and wrong. Read the append-only decision log first, then the forward plan, then the report. Only the append-only surface knows what replaced what.

**Principle:** Read a sibling's dated decision log before any report it produced, and stamp superseded artifacts.

**Tags:** System, System, Learning

---

## Split The Rung Rather Than Rank Two Kinds Of Fact

**Date:** 9 August 2026
**Type:** Decision
**Generation:** SYSTEM

Ordering a ladder forces a weighting, and none was ruled where two rungs describe different objects. More of the same evidence ranks honestly: a reachable buying group outranks a single contact. A renewal window against a senior contact does not. Ranking them would assert a weighting nobody ruled, while looking exactly like the honest case. Unranked rungs sit at equal height and print together. Ties get reported as ties.

**Principle:** State the ordering rule before the rungs, and leave incomparable rungs at equal height.

**Tags:** System, System, Decision

---

## A Refusal Function And A Test That Pins The Shortfall

**Date:** 9 August 2026
**Type:** Architecture
**Generation:** SYSTEM

A request for a fixed-length shortlist met a smaller evidenced set. Padding would have filled the page with entries carrying no evidence, and nothing downstream can tell a padded list from an evidenced one. The fix was code, not a caveat. One function raises instead of padding. A test pins the current shortfall, so a later edit that quietly fills the gap fails red.

**Principle:** Make padding raise in code, and pin the live shortfall in a test.

**Tags:** System, System, Architecture

---

## A Comment Justified By An Absence That Ended That Day

**Date:** 9 August 2026
**Type:** Failure
**Generation:** SYSTEM

A local derivation carried a comment naming the condition that justified it: no published column existed. They published it the same day. The comment stayed true in the file, false in the world. Nothing watched the condition rather than the code, and reading the real column moved four headline figures. Direction is not the tell. The tell is a local decode beside a published column at all.

**Principle:** When an absence justifies a workaround, write the absence as an assertion, never as a comment.

**Tags:** System, System, Failure

---

## A Hundred Passing Tests, a TypeError on Record One

**Date:** 8 August 2026
**Type:** Failure
**Generation:** SYSTEM

Every routing test set an open-deal flag and a deal-owner field together. The first real record carried one without the other. No export in the pipeline carries the owner field at all, so the combination the fixtures ruled out is the normal case. The router raised a TypeError on record number one. The same run also needed a fourth value in an enum that had three.

**Principle:** Schedule the first run against real data. It is a test of your fixtures.

**Tags:** System, System, Failure

---

## Build the Qualifying Step Before the Composing Step

**Date:** 7 August 2026
**Type:** Decision
**Generation:** SYSTEM

The instinct after finding a motion is to build the composing step first. The claim ledger held 6 approved statistics and 12 forbidden strings, none about the product. Nothing was approved for a composer to say. The qualifying join was permitted today: resolve a user to an organisation, check fit, read the relationship, emit a brief. It sends nothing. It turns a profile into a decision.

**Principle:** When a motion has a qualifying step and a composing step, build the qualifying step first.

**Tags:** System, System, Decision

---

## A Summary Document Goes Stale One Layer Above Its Sources

**Date:** 6 August 2026
**Type:** Learning
**Generation:** SYSTEM

A funnel view was assembled from a document that calls itself the current canonical home. The artifacts underneath it went unread. Two figures were wrong: one quoted the wrong denominator, and one restated a value the same document had flagged as stale. The citation checker stayed green throughout, because every reference resolved. A citation proves where a number came from, never whether it still holds.

**Principle:** Read the artifact that produced a load-bearing figure, not the one that cites it.

**Tags:** System, System, Learning

---

## An Introduction Asks for Nothing, So No Claim Gate Applies

**Date:** 6 August 2026
**Type:** Decision
**Generation:** SYSTEM

Two prerequisites for outbound were outstanding, one of them a sign-off on what may be claimed. A warm introduction request did not need it. It asserts nothing about the product, and only asks to be pointed at a colleague. That is not an exception carved out of a gate. It is a message shape that never reaches one, and the distinction is what makes it defensible.

**Principle:** Check whether a blocking gate sits on your motion's critical path before asking for an exception.

**Tags:** System, System, Decision

---

## A Machine-Written Call Summary Contradicted the Record Beside It

**Date:** 3 August 2026
**Type:** Learning
**Generation:** SYSTEM

The system of record and two model-generated call summaries described the same counterparty in incompatible terms. Only one could be true. The summary was an interpretation rather than a stored field, and it was about to travel as fact. Reconcile disagreeing sources into a single view before emitting anything downstream. Attach the record link that proves each claim.

**Principle:** Treat a model-written summary as a lead, and carry a record link behind every claim.

**Tags:** System, System, Learning

---

## One Schema, Two Renderings: Human Brief and Agent Input

**Date:** 3 August 2026
**Type:** Architecture
**Generation:** SYSTEM

The document a person reads and the payload an agent consumes were treated as separate deliverables. They are one structured object with two renderings. Defining the schema first, then filling it from every internal source for one real entity, gave all three in a single pass. The human view, the machine contract, and the downstream output spec. Everything after that reduces to populating the object correctly.

**Principle:** Define the shared context schema before building either the human rendering or the machine one.

**Tags:** System, System, Architecture

---

## A Signal Counts Only When You Can Open It

**Date:** 3 August 2026
**Type:** Decision
**Generation:** SYSTEM

An API returning a row is no proof the signal is real. The stronger evidence was a date cross-check. Each extracted posting date matched the age the live page displayed, which puts the date on the publisher rather than the crawl. Verify one by rendering the page: script-driven sites return nothing to a plain fetch. Treat a zero as untested until a control run separates filter bug from coverage gap.

**Principle:** Give every signal a source link you can open, and check its date against the live page.

**Tags:** System, System, Decision

---

## Fast Work Leaves Stale Status Claims at Every Altitude

**Date:** 3 August 2026
**Type:** Fix
**Generation:** SYSTEM

A method recorded across three altitudes stayed correct in substance and went stale in status. Top-level documents still called a capability unbuilt and a ruling unratified after both had changed. The same fact lived in several places. The fix was one owner per fact, with every other document pointing at it rather than restating it. Read the current artifact before repeating a status, especially when handing off.

**Principle:** Give every fact one owning document, and run a de-stale sweep before any handoff.

**Tags:** System, System, Fix

---

## A Green Provenance Gate on a Withdrawn Source

**Date:** 2 August 2026
**Type:** Failure
**Generation:** SYSTEM

The build plan passed the provenance gate green. Its source artifact had been formally withdrawn. The plan targeted the wrong cohort and rested an ordering decision on an unmeasured cost. Every citation resolved, and none was checked for being the right one. Three separate audits were needed, and the record notes the same lesson had arrived twice before. Version one stayed beside version two so the audit delta remains legible.

**Principle:** A resolving citation proves the file exists. Check whether it was withdrawn.

**Tags:** System, System, Failure

---

## A Plan Built Its Fit Layer on a Withdrawn Document

**Date:** 2 August 2026
**Type:** Learning
**Generation:** SYSTEM

A build plan sourced its whole fit layer from an artifact the register marks withdrawn. Twenty-two artifacts in this lane carry that status. The plan gave it tie-breaking authority over the documents that own the subject. It then reproduced two of the defects the withdrawal was for, and cited the live successor zero times. The artifact looked authoritative: final, versioned, and coherent. Nothing inside a document announces its own withdrawal.

**Principle:** Look a source up in the register before citing it, and always before giving it tie-breaking authority.

**Tags:** System, System, Learning

---

## Four Arguments That Rediscovered Decisions Already on the Log

**Date:** 2 August 2026
**Type:** Learning
**Generation:** SYSTEM

Four times in one session, an argued correction was a decision already on the log. Each came honestly from evidence and each was right, so nothing felt wrong. The cost was not the duplicated words. Re-deriving substitutes for reading. The skipped reading is where the foundation errors sat: a withdrawn profile, a retired gate, and an uncited cohort. Arriving at an existing decision is evidence the log went unread.

**Principle:** Grep the decision log before arguing a structural claim, then read what your derivation missed.

**Tags:** System, System, Learning

---

## Three Audits Found Foundation Defects the Gate Called Green

**Date:** 2 August 2026
**Type:** Learning
**Generation:** SYSTEM

Three independently briefed audits, on citation grain, substance, and governance seams, each returned foundation-level defects. The citation gate had passed the same document with zero findings. A gate is a floor. It checks that a path resolves and a figure carries a citation. It cannot check whether the cited artifact is current, or whether the source says what the citing sentence claims. Three narrow passes beat one broad one.

**Principle:** Treat a green gate as a floor, then read the owning artifacts adversarially before trusting a plan.

**Tags:** System, System, Learning

---

## Two Rulings From One Session That Contradicted Each Other

**Date:** 2 August 2026
**Type:** Decision
**Generation:** SYSTEM

In one blocker-clearing session the approval gate ratified a review requirement. Three items later it reached for a blanket claim that would have overridden the first. Minuting both would have left the record holding two contradictory rulings for the next builder. One of them asserted a position the gate could not assert. Name the contradiction before recording anything. Separate what the person needs from the claim they reached for.

**Principle:** When a new ruling contradicts one made minutes earlier, surface the contradiction instead of minuting both.

**Tags:** System, System, Decision

---

## The Gate Blamed for Blocking Was Not on the Path

**Date:** 2 August 2026
**Type:** Learning
**Generation:** SYSTEM

A committee ratification step was pushed forward as blocking distribution. That made relaxing a notice and personal-data discipline look like the way to unblock it. Tracing the path showed that step sits downstream of the first build, already clear to run. The relaxation would have bought nothing and cost discipline. The counter is cheap. Name the true next move and show the contested item is downstream of it.

**Principle:** Before relaxing a gate, trace whether it sits on the path to the next deliverable.

**Tags:** System, System, Learning

---

## A Citation Gate With Nine Banked Fixtures and a Self-Test Mode

**Date:** July to August 2026
**Type:** Architecture
**Generation:** SYSTEM

A dependency-free checker holds four assertions over a repository's tracked prose. No identifier-shaped strings, emails, phone numbers or personal booking links. No data-shaped files at all, on the rule that the repository describes and drives but never holds records. Every path citation must name a file that exists, so a dangling reference fails rather than warns. Nine banked fixtures re-prove each regression under self-test.

**Principle:** A repository can describe records without holding one, and a checker can prove it.

**Tags:** System, System, Architecture

---

## Sixty Contract Lines and a Checker With Five Result States

**Date:** July to August 2026
**Type:** Architecture
**Generation:** SYSTEM

Prose research was compiled into a registry of sixty checkable contract lines. The chain has eleven layers. Each line carries an owner and an explicit falsifier. Each layer states what it owns and what it must refuse. A read-only checker returns PASS, DEFECT, NOT_BUILT, BLOCKED or NOT_VERIFIABLE for each line. A missing artifact fails the run, because green on an unopened file is worse than nothing.

**Principle:** A check that never opened the file has to fail, never pass quietly.

**Tags:** System, System, Architecture

---

## A Warning That Can Only Take an Assertion Away

**Date:** July to August 2026
**Type:** Feature
**Generation:** SYSTEM

The join matches on domain, then narrows by a second attribute. It never merges on the source system's duplicate-cluster code, which only means two records share a domain. On no match it reports no_match and leaves new-versus-existing undetermined. A later addition ranks near-name lookalikes for a human, capped, and never picks one. A warning may withdraw an assertion. It may never add one.

**Principle:** A warning may only remove a verdict, never establish one.

**Tags:** System, System, Feature

---

## Three Codebases and One Seam the Orchestrator May Not Cross

**Date:** July to August 2026
**Type:** Architecture
**Generation:** SYSTEM

Three roles are split across three codebases with a hard boundary between them. The extraction layer produces verbatim facts and stops before any verdict. The qualification layer owns eligibility, scoring and intent. The orchestration layer sequences steps, holds no records, and makes no judgment. Its gate forbids data-shaped files, and its renderer raises rather than writing named rows. Exactly one repository in the chain is shareable by construction.

**Principle:** A layer that sequences work must not also decide what the work concluded.

**Tags:** System, System, Architecture

---

## Zero False Positives From a Detector With Unmeasured Recall

**Date:** July to August 2026
**Type:** Learning
**Generation:** SYSTEM

The obvious move was to aim a never-validated detector at a purchased cohort. Running it locally first cost nothing and changed the plan twice. It produced zero false positives. Recall was unmeasured, and the set held no known positive. A zero from an unvalidated detector is indistinguishable from a detector that cannot fire at all. A separate capability had been confirmed by reading a tool's accepted flags. The live call returns 403.

**Principle:** Prove a detector can fire on a known positive before you believe its zero.

**Tags:** System, System, Learning

---

## A Net-New Verdict the Live Data Can Never Return

**Date:** July to August 2026
**Type:** Fix
**Generation:** SYSTEM

The join defines a clean net-new verdict that the live data can never return. A meaningful fraction of records carry no domain at all. A domain-keyed miss can never establish that an entity is genuinely new to the system. The verdict was marked unreachable and the reason was recorded. The output was renamed from new to unmatched. A statement about what a mechanism cannot claim carries no data about whose records it read.

**Principle:** Mark a verdict unreachable and rename the output. Do not quietly soften it.

**Tags:** System, System, Fix

---

## Compile the Constraint Into an Artifact Instead of Restating It

**Date:** 31 July 2026
**Type:** Decision
**Generation:** SYSTEM

A status framed as five open gates was rejected by the owner, who intended to honour all five. The framing was the failure: a constraint list reads as friction. Each gate had a zero-cost compiled form. One line in a template, one check in the harness, one native tool setting, one config entry, and one safer default. The rules did not soften. They moved from conversation into templates and checks.

**Principle:** For every operating constraint, build the one-time artifact that makes it invisible in operation.

**Tags:** System, System, Decision

---

## A Helpful Comment Broke the Record's Own Hash

**Date:** 31 July 2026
**Type:** Fix
**Generation:** SYSTEM

The first resolver wrote an explanatory comment between the frontmatter and the payload. The record's sha256 and its identifier covered only the payload. Anyone re-hashing the body on disk would get a different digest, and the verbatim body now carried commentary. A reviewer caught it, and nothing automated did. The provenance gate does not re-hash bodies. Human-facing notes belong on the ledger line, and the re-hash belongs in tests.

**Principle:** In a content-addressed store, interpose nothing between the frontmatter and the bytes the digest covers.

**Tags:** System, System, Fix

---

## Correcting a Number Felt Like Sourcing It

**Date:** 30 July 2026
**Type:** Learning
**Generation:** SYSTEM

Three figures went out as confident corrections to an earlier claim, cited to a landed file that cannot produce them. They came from an in-session join to an untracked file, which the landing rule forbids from travelling. Only the number they corrected had been landed. Provenance and confidence are orthogonal. Ask which landed artifact reports this exact number, not whether you are sure.

**Principle:** Before a figure travels, name the landed artifact that reports that exact number.

**Tags:** System, System, Learning

---

## The Index Was the Stalest Surface in Its Own Repository

**Date:** 30 July 2026
**Type:** Learning
**Generation:** SYSTEM

The register's only job is carrying current status, and it was the stalest surface in the repository. The methodology version, the decision log, and the handoffs had all moved without it. One surface updated and its index did not. Nothing neighbouring had to change, so reconciliation is not only an outward exercise. Run it inward too. A summary surface updates last and gets read first by an auditor.

**Principle:** When a decision lands, sweep the surfaces that summarise it, not only the one that changed.

**Tags:** System, System, Learning

---

## Uniform Reassurance Across Reviewers Meant Nobody Refuted

**Date:** 30 July 2026
**Type:** Learning
**Generation:** SYSTEM

Two of three audit findings surfaced only in the adversarial stage, never in the investigation stage. An investigate-only sweep would have declared the surface clean and carried two stale premises into the audit. The investigators all leaned mostly fine. Each refuter found something. For any question of the form "is everything current", default the checker to refute, and read agreement across reviewers as a warning.

**Principle:** Read unanimity across reviewers as evidence that the refutation pass did not run.

**Tags:** System, System, Learning

---

## Hand-Proofed Red Once, Then Never Again

**Date:** 29 July 2026
**Type:** Failure
**Generation:** SYSTEM

The pattern was written, hand-proofed red once, and the proof was thrown away. For as long as it existed it silently passed documents whose references never resolved. Nothing after the first day showed it could still fail. The red proofs are now banked as permanent fixtures with a self-test mode, run after any change to the checker. A check must distinguish "I looked and found nothing" from "I did not look."

**Principle:** Bank the red proof as a fixture. A green you cannot re-fail proves nothing.

**Tags:** System, System, Failure

---

## Negative Findings Need Their Own Provenance Tier

**Date:** 29 July 2026
**Type:** Decision
**Generation:** SYSTEM

The highest-value outputs of an extraction are all negative. What the product does not require, who it is not for, what does not signal intent. An agent volunteers none of them. Asking harder makes it worse, because confident non-requirements come back as unknowns. So every negative claim carries a tier: quoted, derived by a written rule, or unknown. A wrongly wide profile costs more than a wrongly narrow one.

**Principle:** Require a source tier on every negative claim, exactly as on a positive fact.

**Tags:** System, System, Decision

---

## The Seam Was Not Unowned, One Side Was Empty

**Date:** 29 July 2026
**Type:** Learning
**Generation:** SYSTEM

Asked who owns a qualification policy when no measuring system exists, both answers were wrong. Let the orchestrator decide, which crosses a locked boundary. Or appoint a new owner with no record to decide from. Neither. The policy layer already has an authority, and the measurement layer was empty. Eligibility is a verdict per entity, and only a prerequisite whose recipe can return a negative verdict may exclude anyone.

**Principle:** When a seam looks unowned, ask what the absent side would have produced.

**Tags:** System, System, Learning

---

## A Validator That Passed First Run Was Untested

**Date:** 29 July 2026
**Type:** Learning
**Generation:** SYSTEM

The worked example passed the new validator on its first run. That is the shape of a check that is not checking anything at all. Twelve deliberate mutations then proved each rule trips. Drifted statements, an inference allowed to gate, a blank expiry, an orphan identifier. The citation gate later caught an email-shaped literal in the validator's own PII test. The fix was to assemble it at runtime.

**Principle:** Prove every check can go red the day you write it, and bank those proofs.

**Tags:** System, System, Learning

---

## Complete, Validated, and Still Not Sendable

**Date:** 29 July 2026
**Type:** Learning
**Generation:** SYSTEM

The specification was schema-backed, validator-clean and proven on a worked example. It still could not be sent. No cover note, no prompt for the agent. Handing over the folder meant hoping the recipient inferred the workflow, and no check could see that gap. Ask what a recipient does in their first five minutes. Then verify the shipped bundle: the first archive carried a stray directory nothing would have scanned.

**Principle:** Ship the instructions with the artifact, and run the checks on the unpacked bundle.

**Tags:** System, System, Learning

---

## A Gate Printed Green After Scanning Zero Files

**Date:** 29 July 2026
**Type:** Fix
**Generation:** SYSTEM

The checker built its file list from a version-control query. It returned an empty list both for a repository with no files and for an environment where the query could not run. Outside a checkout it examined nothing and printed green. Two lines fix it. Return a distinguishable value when the gather itself fails, and refuse to emit a pass on a zero count.

**Principle:** Treat an empty gather as an environment failure, and never let zero produce green.

**Tags:** System, System, Fix

---

## A Missing Checkout Reported as Broken References

**Date:** 29 July 2026
**Type:** Fix
**Generation:** SYSTEM

Every citation in the orchestration repository resolves through neighbouring repositories, because its charter is to cite, never copy. Open it alone and all of them fail. The output was correct and useless: a wall of not-found lines describing a missing checkout as broken references. An agent would start repairing citations that were fine. The gate now returns one environment failure naming what is missing.

**Principle:** Detect the single environmental cause and report it instead of the failures it produces.

**Tags:** System, System, Fix

---

## A Handed File List Was a Hypothesis

**Date:** 29 July 2026
**Type:** Learning
**Generation:** SYSTEM

A handoff warned that a rule retired twice was still present verbatim across nine artifacts, one of them executable. Then it supplied a five-file list. There were eighteen carriers, and the thirteen missed included two executable playbooks. Editing only the five would have reproduced the exact failure the handoff described. The receiving repository caught it by re-deriving. A keyword sweep also misses sentences that presuppose the claim.

**Principle:** Hand over the rule and the search, not the file list, and re-derive any list you get.

**Tags:** System, System, Learning

---

## Three Outbound Asks, Two Different Layers

**Date:** 29 July 2026
**Type:** Learning
**Generation:** SYSTEM

Three outbound requests arrived as one workstream, ordered by how visible each was. Against the layer model they are not one motion. A public comment addresses nobody. A direct message and an email are attempts against a contact point. Different owners, different gates, different refusals. The friction ran opposite to the order requested, and following it would have started on the motion blocked by a ruling nobody had made.

**Principle:** Type each request against the layer model before you sequence the work.

**Tags:** System, System, Learning

---

## Six Adversarial Passes Refuted All Six Conclusions

**Date:** 29 July 2026
**Type:** Learning
**Generation:** SYSTEM

Six investigations each stated their riskiest conclusion, and six adversarial passes overturned every one. None of the corrections was arithmetic. A payload shape called unverified was settled by a committed file that the first pass never opened. A governance failure framed as a rebuild was a fast-forward merge. A methodology sentence had been read backwards, so the cheap option looked free. Give the verifier the claim, not the conclusion.

**Principle:** Make the second pass refute rather than review, and open the primary artifact yourself.

**Tags:** System, System, Learning

---

## Framed as a Decision, It Was a Defect

**Date:** 28 July 2026
**Type:** Learning
**Generation:** SYSTEM

A gap ledger listed four items said to cost a decision rather than engineering time. Two were not decisions. One rule had already been chosen twice, in a probe and in a locked decision record, and exactly one consumer script disagreed with it. That is a bug report. Both items sat open across sessions because a judgment call belongs to nobody.

**Principle:** Open the artifact that would implement an item before carrying it forward as a decision.

**Tags:** System, System, Learning

---

## The Handover Check Outlived Its Wrong Diagnosis

**Date:** 28 July 2026
**Type:** Learning
**Generation:** SYSTEM

A run spec identified a ceiling correctly, did the arithmetic correctly, and named the wrong mechanism for half of it. Following the prescribed fix literally would have shipped and still failed. It was caught by one thing. The acceptance check was written against an observable outcome, at least one net-new entity reaching the top band. A mechanism check would have inherited the error.

**Principle:** Ship every handed-over fix with a check that would fail if the diagnosis were wrong.

**Tags:** System, System, Learning

---

## Both Answers Were Inside Sources We Already Had

**Date:** 28 July 2026
**Type:** Learning
**Generation:** SYSTEM

Two of the largest open questions in the estate closed in one afternoon, and in neither case by the instrument named for the job. One had been scoped to a paid tool nobody had bought. A free console on a credential already held answered it. The other was answered end to end from exports already sitting inside an open source. Nobody had looked.

**Principle:** Enumerate what your open sources already contain before scoping access to a new one.

**Tags:** System, System, Learning

---

## The Ceiling Shipped in the Same Document

**Date:** 28 July 2026
**Type:** Decision
**Generation:** SYSTEM

A targeting request against a fixed audience got back the segments and the ceiling in one document. Better segmentation raises the response rate. It cannot manufacture people who are not there. A perfect segment of a fixed universe still yields roughly zero net-new. Stated afterwards, that reads as an excuse. Stated beforehand, it is a prediction that makes either outcome readable.

**Principle:** Write down what a change can and cannot move before it ships.

**Tags:** System, System, Decision

---

## Amend One Leg of a Locked Decision

**Date:** 28 July 2026
**Type:** Decision
**Generation:** SYSTEM

A locked decision bundled four findings into one condition. Later measurement changed what one leg meant. Both instincts were wrong: retract everything, or stay quiet because the condition still held. The fix was an amendment naming which leg was re-described and stating that the other three were untouched. It made the finding harder rather than milder. A decision that survives a one-leg amendment was scoped correctly.

**Principle:** Amend the specific leg that moved and state plainly what is unchanged.

**Tags:** System, System, Decision

---

## Two Accurate Citations From an Unread Document

**Date:** 28 July 2026
**Type:** Learning
**Generation:** SYSTEM

A methodology document cited one stored source twice, for one fork and one rule, and never cited the others. Both quotations were accurate. The cited document modelled the same chain at eleven layers where the method used six. A later full read changed four layer contracts and caught a sign error. Nothing about the citations was wrong. The sampling was.

**Principle:** Read a load-bearing source against your own structure and ask which layers it never mentions.

**Tags:** System, System, Learning

---

## A Gate Red for Accepted Reasons Stopped Being Read

**Date:** 28 July 2026
**Type:** Fix
**Generation:** SYSTEM

A verification gate had been exiting non-zero for months on known, unrelated gaps. Logging them was defensible and still wrong. A red gate nobody acts on gets skipped. The replacement is a registry: an owner and a due date per gap, red on anything unregistered or overdue. It turned up six more gaps and one live defect, invisible for two months.

**Principle:** Register every accepted failure with an owner and an expiry, so a red gate means act.

**Tags:** System, System, Fix

---

## A Citation Gate Blind to Its Own Documented Format

**Date:** 27 July 2026
**Type:** Fix
**Generation:** SYSTEM

The gate's pattern expected a citation to close immediately after the reference. The project charter specified the date inside the delimiters. A document holding 53 references therefore scanned green with none of them checked. The reported count never moved. Fixing the pattern took checked citations from 32 to 82, and caught a bare filename that resolved to nothing. The gate was blind, and blind reads the same as clean.

**Principle:** Test a gate against the format its own documentation specifies, and treat a flat checked-count as blindness.

**Tags:** System, System, Fix

---

## The Analysis Held and the Citations Did Not

**Date:** 27 July 2026
**Type:** Learning
**Generation:** SYSTEM

Two adversarial passes over already banked research corrected 33 of 101 claims. The correction pass overturned claims of its own. The queries were sound and the conclusions held. What failed was transport. A number restated instead of cited, a grain dropped in a sentence, and a head hash borrowed for a file with no history. A reference that looks resolvable and is not is worse than none.

**Principle:** Have someone who did not write it re-derive every citation: the path, the ref, and the figure.

**Tags:** System, System, Learning

---

## The Summary Was Banked and the Set Was Lost

**Date:** 27 July 2026
**Type:** Failure
**Generation:** SYSTEM

A sweep produced a canonical list of 56 capture surfaces. The research document banked the method and the top four. The rest existed only inside a workflow output in session-scoped temporary storage, which is deleted when the session ends. The summary was accurate. The evidence behind it became unverifiable, which defeats the point of banking anything. A finding nobody can re-derive is indistinguishable from an assertion.

**Principle:** Bank the set rather than the count, and append the full artifact with its caveats stated.

**Tags:** System, System, Failure

---

## Mirrored Values Held, Mirrored Prose Went Stale

**Date:** 27 July 2026
**Type:** Learning
**Generation:** SYSTEM

A repository charter restated a brand rule inverted. The live design system, fetched from its own source, listed that exact inversion as a thing never to do. Pinned colour tokens showed zero drift, so the copy was sound where it was mechanical and wrong where it was prose. The shipped artifacts were correct anyway, because someone ignored the instruction. That is how this class of error survives.

**Principle:** Pin mirrored values and treat mirrored prose as stale until re-checked against the live source.

**Tags:** System, System, Learning

---

## The Sweep Covered Markdown and People Open the HTML

**Date:** 27 July 2026
**Type:** Learning
**Generation:** SYSTEM

Chasing a retired premise across a sibling repository, the sweep was scoped to markdown files. It missed two HTML artifacts carrying the identical error, plus a stray token in a third. The HTML files are the ones people open. That was the second scoping choice in one session that ran too narrow. Both failures look like thoroughness from inside. The method ran correctly over the set it was handed.

**Principle:** State the inclusion rule before a sweep: every rendered surface, plus the scripts that emit them.

**Tags:** System, System, Learning

---

## Six of Eight Line References Rotted Within a Day

**Date:** 27 July 2026
**Type:** Failure
**Generation:** SYSTEM

A correction sent across a repository boundary carried eight line references. Six had already rotted. The receiving side's session close prepended to one journal and appended to others, which shifted everything below. A message about precision shipped with stale pointers on the day it was written. Append-only and prepend-only files guarantee this: any line number into one is wrong the moment that repository closes a session.

**Principle:** Address anything crossing a repository boundary by content, not by line number.

**Tags:** System, System, Failure

---

## I Recommended Asking a Question Already Ruled On

**Date:** 27 July 2026
**Type:** Learning
**Generation:** SYSTEM

A claim was escalated as unowned risk, and a message drafted asking a colleague to confirm. The person who would have sent it had ruled on the matter five weeks earlier. The owning repository recorded the ruling, its owner, and a remedy. The framing came from a downstream overlay that said a decision existed and never said what it decided. Every stated fact was true. The conclusion was wrong.

**Principle:** Search the repository that owns a decision before recommending anyone go and ask the question.

**Tags:** System, System, Learning

---

## Our Status Field Said Overdue, Theirs Said Done

**Date:** 27 July 2026
**Type:** Learning
**Generation:** SYSTEM

Two cross-repository items recorded locally as overdue had already been resolved by the receiving side, one the same day. Finished work was nearly escalated for the second session running. A related trap sat beside it. Newer file timestamps in a consuming repository looked like a newer version. They were ingestion dates on byte-faithful copies. Neither a local status column nor a file's modification time is the state.

**Principle:** Read the owning repository before escalating or citing any cross-repository item.

**Tags:** System, System, Learning

---

## Withdrawn and Adopted at Once, About Different Lines

**Date:** 27 July 2026
**Type:** Learning
**Generation:** SYSTEM

A register marked a portable document withdrawn because one line about a deployment option had gone stale. The repository consuming it had adopted that same document as its authoritative baseline. Both records were correct about different halves. The buyer definition was adopted truth, and the prerequisite restatement was one version behind. A bare withdrawal on a document another team has adopted is not enough to act on.

**Principle:** Scope a withdrawal to the line and say what the rest is still good for.

**Tags:** System, System, Learning

---

## The Skipped Layer Held the Answer

**Date:** 27 July 2026
**Type:** Learning
**Generation:** SYSTEM

A product's hypothesis layer was marked implicit and sound, then skipped, because the requirement looked obvious. That layer held the answer to the question actually being asked. It held two live claim defects besides. The product page named more audiences than the profile covered. One was weighted heavily. Another was tagged a sales hypothesis on identical evidence from the same page, and one carried no criterion at all.

**Principle:** Read the product source before characterising any layer downstream of it.

**Tags:** System, System, Learning

---

## Two Criteria, One Source, Two Different Evidence Tiers

**Date:** 27 July 2026
**Type:** Failure
**Generation:** SYSTEM

Two audiences named on the same product page with the same billing were tagged at different evidence tiers. One was a product requirement, the other a sales hypothesis. Nothing errors. Each criterion reads reasonably on its own, and the addressable definition quietly narrows below what the product itself claims. This is the mis-tagged prerequisite failure in a subtler form: a wrong tier, not a wrong gate.

**Principle:** Check that a cited source supports the tier a criterion claims, not only the claim.

**Tags:** System, System, Failure

---

## Adversarial Verifiers Found PII Inside the Research Output

**Date:** 27 July 2026
**Type:** Failure
**Generation:** SYSTEM

Two personal-data leaks turned up inside agent-produced research: an individual quoted by name, and a file path carrying a person's name. That material was headed for a repository permitted to have a remote. An append-only rule wants the whole set banked. That pulls against this directly. Bank the distilled findings at full fidelity instead, and record that the raw was withheld.

**Principle:** Run a personal-data gate over agent output before banking it, not as a formality afterwards.

**Tags:** System, System, Failure

---

## The Obvious Token File Was Not the Canonical One

**Date:** 26 July 2026
**Type:** Learning
**Generation:** SYSTEM

Three artifacts were built on a chart library's default palette. Nobody had asked whether the organisation ran a governed design system. It did. It carried two token sources with conflicting values. The file that looked authoritative was not the canonical one, and the system's own documentation named a different source of truth. Reading the obvious file would have shipped something off brand in a way that looked deliberate.

**Principle:** Find a design system's canonical-source rule before you read any token file.

**Tags:** System, System, Learning

---

## Every Figure Came From the One Snapshot Source

**Date:** 26 July 2026
**Type:** Learning
**Generation:** SYSTEM

Challenged on where the numbers came from, the honest answer was that all traced to one registered source. Its own record reads static snapshot, not for live data. Everything else was repository prose. That check changed the plan. The performance history was not a research task at all, because the measurements live in tools nobody had opened. An exploration agent reading repositories finds documentation about a channel and no numbers.

**Principle:** Keep a used, unused, and unreachable inventory of every source, and re-read it before scoping research.

**Tags:** System, System, Learning

---
