# Distribute — Changelog

> Part of the [AI Marketing Operator Logs](../README.md) by [Hendry Soong](https://www.hendry.ai)
> Canonical source: [hendry.ai/ai-marketing/operator-logs/distribute](https://www.hendry.ai/ai-marketing/operator-logs/distribute/)

Mirrored from the canonical page above, newest first.

---

## Six Translations Locked Names and Numbers, Then Waited for Native Readers

**Date:** November to December 2026
**Type:** Feature
**Generation:** SYSTEM

Agents translated one page into six languages, 200 pieces of text each, with numbers, names and product terms locked and a checker run for every language. Longer words broke a one-line menu in three languages, so it got shorter labels. A checker that was too strict had forced an unnatural heading in two languages, so it was relaxed. Six Word files carry English beside the draft for native reviewers. The work is parked.

**Principle:** Lock names and numbers, then let native readers judge the rest.

**Tags:** System, System, Feature

---

## Measuring on the Deployed Page Overturned Three Blamed Causes

**Date:** August to December 2026
**Type:** Learning
**Generation:** SYSTEM

Headings and paragraphs looked misaligned by up to 399 pixels. The cause was a width unit that depends on each text's own size, so widening the text would have missed it. A width fix was then 50 pixels off on the live site, because the local copy loaded a substitute font. A pre-publish check now opens the page and tests 19 things. Six of seven faults blamed on another team sat in our own pages.

**Principle:** Measure anything that depends on a font on the deployed page, never on a local copy.

**Tags:** System, System, Learning

---

## Protect Names, Then Give DeepL the Whole Page

**Date:** August to October 2026
**Type:** Fix
**Generation:** SYSTEM

DeepL translated a product name as an ordinary word in one place and not in two others. Locking the names then made it add German quotation marks that broke two sentences. Both faults showed only once the page was rendered and read. Giving DeepL the whole page as context, which it reads but does not translate, changed 28 of 44 flyer lines and repaired every serious error. Two lines got worse.

**Principle:** Protect the names, give the translator the whole page, then read the finished result.

**Tags:** System, System, Fix

---

## Editors' 113 Corrections Could Not Be Read Back

**Date:** September to October 2026
**Type:** Failure
**Generation:** SYSTEM

Editors changed 113 of 214 machine-translated lines, 53 percent, and the tool could write Word files but not read them. A reader now matches corrections by line number and refuses the whole file if one English line changed since it went out. Claude rated every German line first and kept the rating from the editors. They changed 15 of the 19 lines it flagged and 8 of the 25 it passed.

**Principle:** Build the read-back path before sending files out for correction.

**Tags:** System, System, Failure

---

## German Ran 37% Longer, So Fixed Page Layouts Broke

**Date:** August to October 2026
**Type:** Learning
**Generation:** SYSTEM

German came out at 137% of the English length, so three of four flyers ran onto a second page. The fixed page was what broke, because the gaps between sections had never been set. A4 is now the minimum and not the limit, and every gap has a fixed size. A check that passed because the browser had quietly shrunk a page to 88% now measures the margins too.

**Principle:** Set every gap or none, and test fit with the longest language.

**Tags:** System, System, Learning

---

## A Newsletter Builder Tested Plans, Fingerprints and Attachments

**Date:** October 2026
**Type:** Learning
**Generation:** SYSTEM

A newsletter builder was packed as a Microsoft Copilot Cowork skill of 11,505 bytes, built from a written plan in ten commits with 84 tests. Three plan reviews missed faults that reviews of the built code found. A copy with 59 extra bytes was refused twice, the second time in a fresh chat. Pasting a content sheet added backslashes to eight field names, so sheets now go in as attached files.

**Principle:** Review the built code, fingerprint what ships, and attach files instead of pasting them.

**Tags:** System, System, Learning

---

## A Green Build Hid 25 Days of Not Found

**Date:** September to October 2026
**Type:** Failure
**Generation:** SYSTEM

A landing page on an enterprise site was published and the web editor showed a green build. Visitors still got "not found" for 25 days, because a second build on the enterprise's side had failed the same day and nobody opened the live address. The page's text was also invisible wherever scripts don't run. Every publish now ends by opening the live page, and after ten minutes without change the web owners are asked first.

**Principle:** End every publish by opening the live address, because a green build only describes the build.

**Tags:** System, System, Failure

---

## Files Passed Our Render Checks and Broke in the Reader's Viewer

**Date:** September 2026
**Type:** Fix
**Generation:** SYSTEM

Above 16,384 pixels Chrome repeats the top of a page without warning, and a zip viewer dropped the picture folders beside a review page. Apple's Preview printed shadows as grey boxes that our own viewer hid, and one page printed 9% smaller than it measured. A design export also lost its fonts. We now check in the reader's viewer and against the design tool's own preview.

**Principle:** Judge a file in the viewer its reader will use.

**Tags:** System, System, Fix

---

## The Archive Said 4 Sends, Our Audit 18, HubSpot 28

**Date:** 24 August to 16 September 2026
**Type:** Fix
**Generation:** SYSTEM

The workflow's archive showed 4 sends, our audit 18 and HubSpot 28. The archive recorded prepared copy, and sending is a separate step. The audit's 18 had merged repeat sends and dropped those without a subject. I confirmed all 28 were deliberate tests. Sends are now recorded, and version 3.1.0 compares its own record with HubSpot after every run and reports unknown, never zero, when HubSpot can't be read.

**Principle:** When two numbers disagree, go to the source of both.

**Tags:** System, System, Fix

---

## Rates Over Three People Looked Like Measurements

**Date:** 20 August to 16 September 2026
**Type:** Learning
**Generation:** SYSTEM

With a few test emails sorted by kind of personalisation, each group held four or five people. That is far too small to show a difference. Reports on cold emails now show counts, never percentages, until about 100 are delivered. How the emails will be judged was written down before the series went out. A design written after the data arrives is only a justification.

**Principle:** Show counts until the base is large, and write the judging rule before sending.

**Tags:** System, System, Learning

---

## Every Reply Through the Form Would Have Been Lost

**Date:** 10 to 16 September 2026
**Type:** Fix
**Generation:** SYSTEM

The form could not update a contact that already existed, and every recipient exists because it was created to be emailed. Four vanished test submissions exposed it. The team's own script had also thrown away all but two tracking fields. A check now follows a click from email through form to CRM and says unknown until a real submission arrives. The whole path was proven on a brand-new test contact.

**Principle:** Prove the whole path on a new test contact before trusting any single step.

**Tags:** System, System, Fix

---

## HubSpot Keeps the Template and Loses the Email Received

**Date:** 18 August to 11 September 2026
**Type:** Failure
**Generation:** SYSTEM

HubSpot keeps the template and the latest values, so the next email erases the last. Delivered emails have no surviving text, and the archive now stores what actually landed. Human previews then found blank-line and preview-text faults that no check had seen. A check on the sent template failed all five points. No outgoing mail may carry a link that changes a record when opened, because mail scanners open links first.

**Principle:** Store what the recipient received, and never let an opened link change a record.

**Tags:** System, System, Failure

---

## An Email's Well-Known Figure Traced Back to One 2013 Post

**Date:** 9 to 11 September 2026
**Type:** Learning
**Generation:** SYSTEM

An email quoted a well-known business figure. It traces to a 2013 post that cites only "many studies", and a rival figure rests on an assumption. I replaced the paragraph with one sentence from a named study. A later wording claimed that figure for a group the study puts far lower, and I ruled on it. My own rewording was also turned down when it contradicted the approved product facts.

**Principle:** Trace a famous number to its origin before an email quotes it.

**Tags:** System, System, Learning

---

## A Sending Rule Lived Only in a Decision Record

**Date:** 22 August to 10 September 2026
**Type:** Learning
**Generation:** SYSTEM

A decision required a check of one attribute of each recipient before a send, but no code ever read it, and the contact data had no such field. Thirteen checks tested the email and none tested the permission. Run on real data, the rule showed that a required step returned the value and the code threw it away. Sending by agents was suspended, drafts only, until a check enforced it.

**Principle:** A rule that stands only in a decision is a rule nobody runs.

**Tags:** System, System, Learning

---

## A Local Model Matched Cloud Agents 19 of 21 Times

**Date:** 7 September 2026
**Type:** Learning
**Generation:** SYSTEM

A free check on the Mac mini lets a local 35B model compare our claims with the source page. On 21 tasks it agreed with the cloud agents 19 times and never confirmed anything they hadn't. It took 102 seconds, against 25 minutes and 27.4 million tokens. Asked one yes-or-no question it was wrong 3 of 15 times, so the model only copies text and a script compares. A no from either side counts as a no.

**Principle:** Let a local model copy the evidence and let a script judge it.

**Tags:** System, System, Learning

---

## 17 of 19 Test Emails Leaned on the Same Trick

**Date:** 21 August to 3 September 2026
**Type:** Learning
**Generation:** SYSTEM

Nearly every test email used "only", "never" or "rather than". A recount found it in 17 of 19, and the style checker had reported nothing, because it knew just the hard contrast form. Habits like this show across a batch, so a counter now warns when more than one in three emails shares one. Two length rules had never been compared, and every email that met the skills' rule broke the workflow's.

**Principle:** Count style habits across a batch, because no single email shows them.

**Tags:** System, System, Learning

---

## A Writing Agent Followed Only the Scriptable Half of Rules

**Date:** 1 to 3 September 2026
**Type:** Learning
**Generation:** SYSTEM

The writing agent kept the half of each rule a script can check, like subject length. It dropped the half that needs judgement, like being about the reader, three times in one day. Reviewers had turned down openings with "you", and when new skills allowed them as an exception, the writer used it every time. A new check later passed all 12 drafts from three skills, though one model wrote and checked them.

**Principle:** Expect a writer to use whatever a skill permits as an exception.

**Tags:** System, System, Learning

---

## A Skill Won 6 Votes to 2 and the Result Was Unusable

**Date:** 1 to 2 September 2026
**Type:** Learning
**Generation:** SYSTEM

An outside skill beat my own by 6 votes to 2 in a blind comparison. Its email was the shorter one in all four pairs, so "the skill won" and "the shorter email won" were the same six votes. My skill had really written only one of its four emails. The sheet also never asked the question that could have changed the plan. Versions must match in everything but the thing tested.

**Principle:** Match versions in everything but the variable, and name the question that can change the plan.

**Tags:** System, System, Learning

---

## A Ban on Agent Email Rested on the Wrong Article

**Date:** 18 to 23 August 2026
**Type:** Learning
**Generation:** SYSTEM

A ban on agents sending email rested for 20 days on one article of a law. That article is about telling people they deal with an AI and says nothing about who may press send. Three beliefs that we could not send all ended the same way: somebody read the original source, and none needed a purchase. Our record calls this a risk decision, and the legal questions stay with counsel.

**Principle:** Write down why a thing is blocked, and read the source behind the reason.

**Tags:** System, System, Learning

---
