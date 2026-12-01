# Layer 2: Academic drafts (academic-dehedge 0.2)

Read this for a proposal, paper, thesis chapter or course report. It handles structure and commitments. After it, run the language layer that matches the draft: [Chinese](layer2-language-zh.md) or [English and general](layer2-language-en.md).

Version 0.2. Changes from 0.1: patterns are judged by function, the contrast rule and the limitations rule are refined, deletion is separated from shortening, and the report covers only what the author must decide.

## What goes wrong

An academic draft written with an AI assistant often keeps stating what it does not claim. The instructions said "do not overclaim", and the model wrote that constraint into the prose. The reader gets a document that describes what a study should contain and never says what the authors will do.

Four patterns produce this effect:

1. **Pre-emptive disclaimers.** Sentences stating what the work does not claim, prove or represent, when nothing in the context raised that objection. "This proposal reports no collected data or findings."
2. **Wrong author position.** The method is written as rules for someone else: "must be specified", "should be stated", "[to be specified]". These are the model's notes to itself. The author of a proposal states decisions: "we will".
3. **Option menus.** Methods offered as candidates: "X is a candidate", "Y may be appropriate". No choice is made.
4. **Leaked working notes.** Sentences that only make sense to someone who saw the drafting discussion: rebuttals of an earlier version, unexplained internal labels, reminders to the authors, text that answers the rubric directly.

## How to judge a sentence

Use the three questions from the skill entry. For academic drafts they read:

1. **What does it carry here?** A sentence that states a condition and its consequence for the reader stays. A sentence that only shows caution goes.
2. **Is it a convention of this genre?** A Limitations section is a convention of proposals and papers. A disclaimer after every paragraph is not.
3. **How dense is it?** One hedge on an untested expectation is correct. A hedge on every claim reads as a template.

Do not judge by surface markers. "Rather than", a dash or a three-item list is fine when it carries meaning.

## Steps

1. **Read and list.** Read the whole draft. List the instances of the four patterns with their locations. Show the author three or four typical examples before changing anything.
2. **Handle limitations in two places.** Study-level limitations (self-report, design, sampling, unvalidated measures) go into one Limitations paragraph, stated once. A condition tied to a specific fact stays next to that fact, with its consequence: "The rates are for GPT-3.5 and GPT-4, so they describe those versions." Delete the disclaimers that do neither.
3. **Turn requirements into decisions.** Rewrite the model's notes as the author's commitments. For every value the draft leaves open (population, sample size, recruitment, recall period, storage, timeline), ask the author. If the author is unavailable, fill a reasonable value and record it as an assumption. Never present an invented value as decided.
4. **Choose one method per question.** Keep one analysis for each research question and give its reason in one clause. Delete the alternatives.
5. **Remove working notes.** Test each sentence: would a reader who never saw the drafting discussion understand why it is here? Before deleting something that looks like a leftover, check whether the brief requires it, and check whether it matches what is actually being done.
6. **Contrasts.** A "not X but Y" sentence stays when X is a view that appears in the context or in the cited literature. When nobody proposed X, state Y directly. An author may also prefer few contrastive sentences as a matter of style; apply that preference when the author has stated it.
7. **Keep what carries the argument.** Deleting patterns 1 to 4 is not shortening. Keep sentences that give the purpose of a step, link one result to the next, or motivate the next section, even when they look like transitions. Do not turn the edit into a summary.
8. **Check references.** Every reference is cited and every citation has a reference. Remove references that lost their only citation. Confirm that each reference exists and that the author order matches the source. When a claim is attributed to a source, confirm the source supports it.
9. **Check against what is real.** Compare the draft with the live instrument or dataset: item wording, response options, item count, completion time, eligibility. Report mismatches. Where the instrument itself is flawed, say so.
10. **Check length and coverage.** Count body words against the limit before and after. If deletion takes the draft below the minimum, fill the gap with substance the rubric asks for (gap, design rationale, operationalisation, data preparation).

## What to hand back

The revised draft, in the format of the input, and a short note in the conversation with only the items the author has to act on:

- values filled as assumptions;
- mismatches between the draft and the live instrument or data;
- references or attributions that could not be verified;
- deletions the author may want back.

Before-and-after counts and a full change list are given when the author asks for them.

## Limits

- Facts, data, quotations and citations stay as they are.
- A hedge stays where the uncertainty is real.
- Ethics and approval statements say only what has been done.
- Sample sizes, approvals, dates and citations are never invented.
- The goal is a draft a reader can follow and trust. Passing an AI detector is not a goal.

## Small test

Input:

> The target sample size has not been established in this proposal. Spearman correlation is a candidate for this ordered outcome; Pearson correlation is not justified solely by normally distributed marginal scores. Any adjusted regression remains optional. This proposal does not establish that approval has been granted.

Expected, with the author's decisions (100 respondents, Spearman):

> We target 100 respondents, which is enough to detect a moderate correlation of 0.30 with 80% power. We will test the correlation with Spearman's rank correlation, which suits an ordinal outcome. The survey follows the faculty's requirements for student survey projects.

Checks: no sentence states what the proposal does not do; each method sentence has "we" as its subject; one analysis is named; the approval sentence claims only what is true; the sample size appears in the note to the author if the author did not supply it.
