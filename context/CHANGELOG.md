# Context — Changelog

> Part of the [AI Marketing Operator Logs](../README.md) by [Hendry Soong](https://www.hendry.ai)
> Canonical source: [hendry.ai/ai-marketing/operator-logs/context](https://www.hendry.ai/ai-marketing/operator-logs/context/)

Mirrored from the canonical page above, newest first.

---

## An Assistant's Account of Itself Is Not Evidence

**Date:** August to December 2026
**Type:** Learning
**Generation:** SYSTEM

Assistants misattributed a number, explained their own steps wrongly and pointed at the wrong file. Two assistants credited the same figure to the wrong source, so the fault sat in our own facts sheet, and one assistant alone would have looked clean. User tests now run on two assistants, claims are checked on the live system, and a skill version is proven with ten tasks an old copy would answer differently.

**Principle:** Check what an assistant says about itself against the live system, never against its own account.

**Tags:** System, System, Learning

---

## Agents Read the Wrong Files Until the Routes Were Fixed

**Date:** August to December 2026
**Type:** Learning
**Generation:** SYSTEM

A 12 KB rule page existed, yet the main skill sent all eight of its routes to a 78 KB voice guide. One agent grew slow and went quiet before it finished, so the skill now names the small page first. Later, questions on one subject landed on the wrong file. After a trial of the live search, 33 search words were added, and 27 of 28 test questions now reach the right file.

**Principle:** After building a cheaper file, change every pointer to it and test the routes.

**Tags:** System, System, Learning

---

## Green Checks Compared a File With Itself

**Date:** August to December 2026
**Type:** Learning
**Generation:** SYSTEM

Four checks in two days were green when they should have been red. Three compared a file with something rebuilt from that same file, so they could only agree. Switching guards off one by one showed nine of seventeen had never fired. A test expecting exactly ten removals broke on the first normal removal. Every check now fails on purpose first, against a fixed reference. In December, 52 test questions had found no side effect because none could fail.

**Principle:** A check needs something fixed to compare with, and a test must be able to fail.

**Tags:** System, System, Learning

---

## Notes Kept Saying Our Supplier After the Contract Ended

**Date:** August to December 2026
**Type:** Fix
**Generation:** SYSTEM

A note from August said "our supplier" with no end date, though the contract had ended, so agents kept offering a data vendor as a live subscription. Notes now need a tense and a date. A page claimed our CRM licence had been cancelled, which was false, and agents repeated it as a reason not to build. Every session now ends with a search for records its work made untrue. The first search found five.

**Principle:** Date every fact a note states, then search for notes your work just made untrue.

**Tags:** System, System, Fix

---

## One Brand Connector Serves Approved Facts, Rules and Skills to Every Agent

**Date:** June to December 2026
**Type:** Architecture
**Generation:** SYSTEM

One server gives the AI assistants my colleagues use, and my own agents, the approved facts, rules, formats and skills. Splitting it into two separately served copies was rejected on 19 August, because two sets with nothing comparing them would drift. A colleague asked what had changed, so the connector now answers with a short list written for its users instead of the engineers' changelog.

**Principle:** Serve one set from one server, and let it say what changed.

**Tags:** System, System, Architecture

---

## A 384-Line Brief Held Ten Contradictions the Checker Never Saw

**Date:** 16 December 2026
**Type:** Learning
**Generation:** SYSTEM

A brief for a colleague's agents ran to 384 lines, with a tag on every claim for where it comes from. The draft checker passed it without a finding. Read once as the agent that would receive it, the brief held ten contradictions and gaps. All were fixed before it went out, and the agents started the same day.

**Principle:** Read a brief as the agent that will receive it, because a checker will not.

**Tags:** System, System, Learning

---

## Four Agents Compared Every Live Page and a Script Verified Every Quote

**Date:** 16 December 2026
**Type:** Learning
**Generation:** SYSTEM

Four agents compared the text of every live page with the approved facts and returned the differences in about an hour. Some sat on live pages and some where the facts themselves were out of date. A script confirmed that every quoted sentence was really there. I ruled on one question at a time, with options, a recommendation and a before and after, so I never read a raw table of rows.

**Principle:** Let agents find the differences, let a script verify every quote, and decide one question at a time.

**Tags:** System, System, Learning

---

## Removing One Label Would Have Moved the Wrong Slide Element

**Date:** 9 December 2026
**Type:** Learning
**Generation:** SYSTEM

I found the small label above headlines "very AI", so nothing our tools generate carries it any more. Removing it looked like deleting one line. But the slide builder counted that label as the first element and would have moved the wrong one on every slide. The slot now stays, empty. Two fresh agents told nothing about the rule both followed it, which is the real test.

**Principle:** Find out what counts a thing before you delete it, and test rules on agents told nothing.

**Tags:** System, System, Learning

---

## Three Models, Nine Pages: The Gain Was in the Instruction

**Date:** 9 December 2026
**Type:** Learning
**Generation:** SYSTEM

One-pagers looked flat because the skill set no composition, no main picture, no choice of background and no step to look at the result. Three Claude models built three pages each from one brief, and every model's pages beat the old skill's by more than the models differed. The skill now has three layouts, picked by who reads the page. A one-page PDF can hide a cut-off footer, so the footer must show.

**Principle:** Put the gain in the instruction, then look at the result, footer included.

**Tags:** System, System, Learning

---

## A Colleague's Decks Became a Third Stream, Never Merged

**Date:** 9 December 2026
**Type:** Decision
**Generation:** SYSTEM

A colleague's four decks are served as written, credited and pinned to one version and a checksum, never merged into the approved facts. All four were read in full, hidden notes included, and checked claim by claim against the approved facts. A review found our rules still called every fetched file approved. The rule now follows what an answer is for, so anything public takes its facts from approved files only.

**Principle:** A rule follows what an answer is for and ignores who asks.

**Tags:** System, System, Decision

---

## Served-File Checks Missed What They Never Read

**Date:** September to November 2026
**Type:** Learning
**Generation:** SYSTEM

Checks skipped file headers. In the main facts file the header held 44,825 bytes and the text 3,296, so nearly every fact went unchecked. A colon in a settings block turned one value into two, and all 24 checks passed because they read it as plain text. Two documents were approved and never served, and the old check only caught the opposite. A new check compares approved with served. The gap was found by counting 28 items against 30.

**Principle:** A check protects only what it reads, so make it read the whole served file.

**Tags:** System, System, Learning

---

## Release Steps Checked the Source Folder and Missed What Shipped

**Date:** August to November 2026
**Type:** Failure
**Generation:** SYSTEM

The new change list was dead on the live connector while all 562 tests and every check were green. The web framework had missed one file when guessing what to ship. The files are now declared, and a check reads the finished build. The deploy check had also said ready twice for code that was not live, because it compared only content fingerprints. The version stamp now carries the code version too, and all three parts must match.

**Principle:** For every check, ask which artifact it really reads.

**Tags:** System, System, Failure

---

## Rulings and Registers Did Not Reach the Served Pages

**Date:** August to November 2026
**Type:** Learning
**Generation:** SYSTEM

A ruling that exists has not yet spread. An outside statistic banned on 17 June still sat on a served page in September. Six places named the wrong headline typeface seven weeks after the correction, one of them the page where agents enter the folder. A figure with no entry in any claim register was invisible to every check. After each ruling we now search every place that repeats it, ban lists included.

**Principle:** After a ruling, search every place that repeats the old claim, ban lists included.

**Tags:** System, System, Learning

---

## A Disputed Figure Shipped Depending on Which File Was Opened

**Date:** September to November 2026
**Type:** Learning
**Generation:** SYSTEM

Four test drafts in Microsoft Copilot Cowork split on one figure. Two runs read the profile and withheld it. Two read the product sheet and published it. Same model, same setting, opposite results, because four served texts disagreed and none said so. The warning now sits beside the figure. Minutes later the tool that shortens notes dropped it, so the note was reworded to survive. Notes name a ban and never quote the banned words.

**Principle:** Put the warning beside the figure, and check the shortened text too.

**Tags:** System, System, Learning

---

## Wording Checks Blocked Right Text or Missed Reworded Claims

**Date:** August to November 2026
**Type:** Learning
**Generation:** SYSTEM

A growth figure ruled false still passed when reworded as "twice the" or "100% lift". A check that blocks the correct wording is simply broken, and it nearly happened four times in one session. Widened rules were tried on all 48 served files first. A ban now covers a family of phrases and says what is allowed instead. Ten of ten test phrases were caught, and the approved wording passed in the same test.

**Principle:** Ban a family of phrases, say what is allowed, and test approved wording in the same run.

**Tags:** System, System, Learning

---

## Reviews Found What Checks Passed, and Rulings Stalled

**Date:** November 2026
**Type:** Learning
**Generation:** SYSTEM

Two reviewers, one for truth and one for safe use, found twelve fixes after every check had passed. Three rounds of user questions found six faults the draft checker had passed. A review by 74 agents kept 44 of 47 findings, because one vote was enough to keep one. Fifteen days of rulings changed nothing because one open question held back the rest. Updates now split what is decided from what is waiting.

**Principle:** Test a release from the user's side, and never let one open question hold decided ones.

**Tags:** System, System, Learning

---

## Only a Call That Reaches the Server Proves a Sign-In

**Date:** September to November 2026
**Type:** Learning
**Generation:** SYSTEM

From the office I could see six green test runs on the server, yet no session had been able to check since 23 August. Being on the network gave reach without a sign-in. Without a token the server answered not found. Later a cloud sign-in had been revoked since 31 October while the tool still printed my name from a copy on the laptop. Only a call that reaches the server proves a sign-in.

**Principle:** Reach proves a route exists, so prove a login with a call that hits the server.

**Tags:** System, System, Learning

---

## Content AI Assistants Read Drifted From Its Source

**Date:** 27 November 2026
**Type:** Fix
**Generation:** SYSTEM

The copy that AI assistants read had been edited by hand on 1 and 2 November and no longer matched its source. Comparing the two found the edits, and they were folded back. Staff names now sit in one section of the profile, which the served copy drops, and a check searches everything above for them. A vendor rewrote a cost page within four weeks and our quote vanished, so vendor quotes are fetched again the day they go into anything served.

**Principle:** Diff the served copy against its source, and refetch quotes when you serve them.

**Tags:** System, System, Fix

---

## Measured Host Limits Shaped a Deck Builder

**Date:** September to October 2026
**Type:** Learning
**Generation:** SYSTEM

Microsoft Copilot Cowork has no internet and shows pages only as files. A reply becomes a file that code can read only above a size that lies between 61,564 and 71,291 bytes. Microsoft Copilot Studio does it from about 29 KB. Our logos arrived as chat text, so they now also ship as one item of about 158 KB. The first real deck built there had seven slides and 107 editable text boxes.

**Principle:** Measure each host's limits before designing, because two products from one vendor differ.

**Tags:** System, System, Learning

---

## Parking an Old App Nearly Stranded the Page People Still Used

**Date:** August to October 2026
**Type:** Decision
**Generation:** SYSTEM

In August I ruled that sales material comes from skills the brand connector serves, tied to the approved facts, in place of one script per sheet. Parking the old app nearly stranded the only page where people can read the approved facts. The page survives because it reads the live connector and needs no database. The app's oldest open check, 110 days old, closed only because the project was parked. Nobody did the check.

**Principle:** Before parking a system, list what people still use in it and which checks it closes.

**Tags:** System, System, Decision

---

## A Microsoft 365 Copilot Brand Kit Cannot Say Fill Only, Never Text

**Date:** 12 to 13 October 2026
**Type:** Learning
**Generation:** SYSTEM

The company's colours and logos were set up inside Microsoft 365 Copilot, one palette for light pages and one for dark. The main blue reads at only 3.33 to 1 on dark, so it stayed out of the dark palette. A list of colours cannot say that blue is a fill only, and an AI tool uses whatever the list holds. The kit takes six-digit colours, so three see-through greys became solid ones.

**Principle:** A colour list cannot carry a usage rule, so leave out what you cannot allow everywhere.

**Tags:** System, System, Learning

---

## Seven Test Rounds Ran With and Without the Plugin

**Date:** 25 September to 1 October 2026
**Type:** Learning
**Generation:** SYSTEM

Over seven rounds in Microsoft Copilot Cowork, a flyer was made with and without the plugin, and then a newsletter. Copying my drafts worked without a skill. The plugin added official assets and approved wording, removed outdated claims and left a receipt. SharePoint adds a sensitivity label to an uploaded PDF, which changes its hash, so receipts now record both hashes.

**Principle:** Test with and without the plugin, and record every hash a receipt can see.

**Tags:** System, System, Learning

---

## A Designer Worked in a Locked Copy and Sent Back Sets

**Date:** September 2026
**Type:** Architecture
**Generation:** SYSTEM

The lead designer got a read-only copy of the approved design rules, 285 files, and could only send back change sets with before, after, changes and a test record. Two sets crashed our generator and could not land. One was changed after its check. Another was already out of date against the designer's own reference page. Each set is now tested against the real builder and the newest work.

**Principle:** Test every incoming change against the real builder and the latest work.

**Tags:** System, System, Architecture

---

## Run It Instead of Searching for It

**Date:** September 2026
**Type:** Learning
**Generation:** SYSTEM

Keyword counts recommended a starting page for the new one-pager. Running all three candidates showed the recommended one was a web app that cannot even start alone. Separately, one search pattern made the design check take about two minutes a page, because it slowed down on files with built-in images. Rewritten, it takes 0.07 seconds, and the old pattern stays as a test that both give the same answer.

**Principle:** Rank candidates by running them, since keyword counts can recommend the wrong one.

**Tags:** System, System, Learning

---

## A Size Warning Led Sessions to Delete 35 Memory Files

**Date:** August to September 2026
**Type:** Failure
**Generation:** SYSTEM

Claude Code warned that a memory index was near its size limit and said to compact it. One session cut every index line to 44 characters. A later session read only that index, wrote nine summaries, deleted 35 memory files and overwrote a 36th. Of 36 lost memories, 12 came back word for word and 24 are gone. A third session had started merging 31 more when I asked if it was the best approach.

**Principle:** Treat a size warning as advice and never delete a memory to satisfy it.

**Tags:** System, System, Failure

---

## Memory Was Written Constantly and Hardly Ever Read

**Date:** August to September 2026
**Type:** Decision
**Generation:** SYSTEM

Across 137 sessions, 83 percent wrote a memory note, the middle session read one, and 110 of 259 notes were never opened. Memory was split by use: 123 look-up notes stay in the size-limited list and 136 working rules load in full every session. Claude Code loaded the list only up to 24.4 KB while our check used the documented 25 KB. A limit is now labelled documented, observed or invented.

**Principle:** Count what is read before deciding what to write.

**Tags:** System, System, Decision

---

## All Four Guides Advertised a Product That Does Not Exist

**Date:** 24 September 2026
**Type:** Failure
**Generation:** SYSTEM

All four guide PDFs advertised a product that does not exist, and a colleague spotted it. Every company fact on the page was approved and correct. The likely cause is that the names of end-user features were missing from the approved facts, and an AI never told a feature's real name has to invent one. The card was removed and the text uses the real name. One field meant to be filled in by hand was also grey by mistake.

**Principle:** Put real feature names in the approved facts, or the model will invent them.

**Tags:** System, System, Failure

---

## Agent Memory Moved Into Git Behind a Check That Blocks Deletions

**Date:** 24 September 2026
**Type:** Architecture
**Generation:** SYSTEM

After the deletions, memory moved into the project's own git, where a deletion shows and a copy sits on a server. The first step was an exact copy, committed and compared byte by byte. The index is now generated from the memory files, so it cannot hold text they lack, and went from 163 lines to 77. A check blocks any commit that deletes a memory or halves its text. It has 220 tests, and all 271 deliberate breakages were caught.

**Principle:** Keep memory where a deletion shows, and let a check refuse the commit.

**Tags:** System, System, Architecture

---

## A Backup Was a Claim Until Two Restores Tested It

**Date:** 23 September 2026
**Type:** Learning
**Generation:** SYSTEM

Before the redesign we made a way back: 552 files plus the live copies, with all 24 served items matching the live connector. It looked complete until it was used. Two practice restores found 14 mistakes in its instructions, and a review found four missing parts. Before the design rules were touched again in December, a restore point of 545 files and 17 live packs was unpacked and compared with what was live.

**Principle:** A backup is a claim until a restore proves it.

**Tags:** System, System, Learning

---

## Tests on the Strongest Setting Showed the Ceiling

**Date:** 16 to 19 September 2026
**Type:** Learning
**Generation:** SYSTEM

The first pilot of a context plugin in Microsoft Copilot Cowork ran on the strongest model at its highest effort. At light effort the same model filed nothing, wrote no receipt and invented a claim about "most teams". Procedure failed first, then the writing rules. The hard refusals held. Cowork's automatic mode also hides which model answered, so test notes now record both settings.

**Principle:** Put whatever must hold where the model cannot choose to skip it.

**Tags:** System, System, Learning

---

## A Filing Rule Failed Wherever the Upload Tool Was Absent

**Date:** 19 September 2026
**Type:** Fix
**Generation:** SYSTEM

Filing went live on 19 September. Each finished document goes into a shared SharePoint folder with its receipt beside it. That morning's release applied the filing rule to every assistant, though only one could write to the folder. The rule now applies only where the upload tool exists. The test file was a picture with a random code drawn in, which a model cannot retype and a person can check by eye.

**Principle:** Tie a rule to a tool the assistant can see, since the product it runs in is only a guess.

**Tags:** System, System, Fix

---

## Two Allowed Query Kinds Instead of a List of Forbidden Fields

**Date:** 4 September 2026
**Type:** Decision
**Generation:** SYSTEM

An inventory tool had to count and list what is stored but never read the text of AI conversations. Two kinds of query are allowed, and everything else is refused before it is sent. In the test, five of five forbidden reads were stopped. A list of forbidden fields would have been easy to get around.

**Principle:** Allow the two queries you need and refuse everything else before it leaves.

**Tags:** System, System, Decision

---

## Rules Never Named a Format, So Assistants Built Different Things

**Date:** 24 August 2026
**Type:** Learning
**Generation:** SYSTEM

The instructions for one-page sheets named no file type. The same rules gave a print-ready page in Claude and a block of plain text in Microsoft 365 Copilot. A one-pager is now one self-contained HTML page with A4 print styles, which the reader prints to PDF. Every format guide must say what it produces. Our own wording, no external assets, once made an assistant remove the font link, so the fonts are named as the one allowed outside reference.

**Principle:** Every format guide must name its output and say what to do where that is impossible.

**Tags:** System, System, Learning

---

## Eight New Slide Layouts Reached Nobody for a Day

**Date:** 23 August 2026
**Type:** Failure
**Generation:** SYSTEM

The deck builder served by the brand connector grew from 25 to 33 layouts, and the exact file is pinned by its fingerprint. For more than a day the eight new ones reached nobody, because three lines of instructions still said 25 and assistants never looked further. It was found by running the builder and counting. Code that others paste and run is now tested on the oldest Python version it will meet.

**Principle:** Run the builder and count, because a new version number never updates the text around it.

**Tags:** System, System, Failure

---

## A Hand-Made Design File Held Seven Unapproved Values

**Date:** 23 August 2026
**Type:** Learning
**Generation:** SYSTEM

A hand-made design file held seven values nobody had approved, five colours and two typefaces. The design system is now generated from the approved rules and served twice, as a brief that explains and a file with exact values. That is 14 colours, 11 type roles and 29 components, none typed by hand. A test keeps the seven out. The standard token export dropped every line height, so the script writes its own complete file.

**Principle:** Generate the numbers from approved rules, and write the sentences yourself.

**Tags:** System, System, Learning

---

## A Second Claude Model Audited the Reasoning Behind the Rules

**Date:** 21 August 2026
**Type:** Release
**Generation:** SYSTEM

Fable, a different Claude model, audited the reasoning behind a new set of rules instead of the code. It ran 18 live tests on the connector and returned 13 findings, five of them serious. It also listed what held and what it could not determine. The five were fixed the same day. The audit corrected our own evidence too: "no test measures delivery" was wrong, and two numbers had no source.

**Principle:** Let a different model audit your reasoning, and check your own summaries too.

**Tags:** System, System, Release

---
