# TakeMeter — Planning

**Task:** A fine-tuned 3-way text classifier that scores the _quality of a take_ in an online entrepreneurship community. Given a single comment, it predicts whether the comment is **grounded**, **platitude**, or **noise**.

---

## 1. Community

**Chosen community: r/Entrepreneur** (supplemented with a few r/Entrepreneurs threads of the same character).

I picked it because discourse quality there varies enormously and the community is openly aware of it — a recurring meta-complaint in the sub is that it's flooded with motivational fluff and "guru" platitudes, with occasional real operator insight buried in the noise. That complaint _is_ a community norm, which means the distinction I'm trying to measure is one participants already argue about, not one I'm imposing from outside.

It's a good fit for a classification task for three reasons:

- **The discourse is text-heavy and self-contained.** Comments are short-to-medium prose that stand on their own, which fits DistilBERT's context window and makes single-comment labeling tractable.
- **Quality genuinely spans a wide range.** A single advice-seeking thread ("how do I find my first customers?", "should I quit my agency?") pulls in detailed operator playbooks, generic encouragement, self-promotion, and one-word reactions — all in the same place. That spread is what makes the labels non-trivial.
- **The distinction is hard but not arbitrary.** "Good take" is famously subjective, but in this community it maps onto something concrete: _does the comment carry specific, usable information, or just vibes?_ That's a boundary two readers can mostly agree on, which is the bar a usable label needs to clear.

The unit of classification is the **top-level comment on an advice/discussion thread**, drawn from many different posts and topics so the model learns the _style_ of a take rather than the topic of any one thread.

---

## 2. Labels

Three mutually exclusive labels, resolved by the decision rule in §3.

### grounded

_A comment that engages with the discussion as advice and contains at least one specific, actionable detail — a number, a named tactic, a concrete step, or a personal anecdote with real specifics._

- _"Early in our build I tried to save money by hiring a freelance EE. He took $3,500 and 6 months and delivered nothing usable. The team that finally took us to production had real hardware experience…"_ — concrete experience with numbers and a transferable lesson.
- _"What finally fixed it was recording a Loom of me doing the thing once, then writing a one-page checklist from that video. Took 30 minutes."_ — a named tactic with concrete steps anyone could copy.

### platitude

_A comment that is on-topic advice or opinion but offers only generic, abstract guidance with no specific or actionable detail._

- _"Show up with something useful, not just a request. That builds real connections."_ — true, on-topic, zero specifics.
- _"Test ur shit early and be willing to kill the bastard if need be. Don't be married to your ideas."_ — generic startup wisdom with no concrete method.

### noise

_A comment that doesn't substantively engage as advice at all — pure encouragement, self-promotion, jokes, one-liners, off-topic remarks, or reactions._

- _"karma"_ — a one-word non-contribution.
- _"May i shoot you a dm regarding this?"_ — a DM/self-promotion request with no advice content.

**Target balance:** at least 20% of examples per label.

---

## 3. Decision Rule

Every comment is run through the same two-step tree, in order. Writing it down before annotating is what keeps 200 labels consistent rather than drifting halfway through.

1. **Is the comment substantively engaging with the discussion as advice/insight?** If no → **noise**.
2. **If yes, does it contain a specific, actionable detail** (a number, a named tactic, a concrete step, or an anecdote with real specifics)? If yes → **grounded**; if no → **platitude**.

The ordering matters: it forces the noise filter first, then splits the remaining "real" comments on specificity.

---

## 4. Hard Edge Cases

The genuinely ambiguous boundary is **grounded vs. platitude** — both are on-topic advice, and the only thing separating them is whether the specificity is real or decorative. The four recurring trap shapes and how I resolve each:

- **Token number, generic mechanism.** _"Talk to 10 customers this week."_ There's a number, but the _how_ is still generic. → **platitude**. A number alone isn't specificity; the mechanism has to be specific.
- **Promo + real advice.** _"I built a tool for this, but the real trick is to segment your cold list by company size and write a different first line per tier."_ → **grounded** if deleting the plug leaves genuine actionable advice. The advice content wins over the promotion.
- **Specific but no extractable lesson.** _"Bootstrapped to $2M ARR. If I can, anyone can. Never give up."_ A real number, but nothing a reader can act on. → **noise** (motivational), not grounded.
- **Long and detailed but off-topic or lesson-free.** A multi-paragraph comment that's mostly the commenter's own story (`t6-33`) or a detailed checklist answering a _different_ question (`t6-38`). → **noise**. This is the most important one to label consistently, because if I let "long and detailed" map to grounded, the model will learn _length_ as a proxy for quality instead of _substance_.

Two structural cases I also pre-decided: a **bare resource drop** (_"Read The E-Myth Revisited,"_ `t5-12`) with no explanation → **platitude** (on-topic but no actionable specifics); an **on-topic question that adds no advice** → **noise** if it's a bare one-liner, **platitude** if it's a substantive, discussion-advancing question.

**Three specific examples from my dataset that I found genuinely hard, and what I decided:**

- **`t6-38`** — a detailed, well-structured business-acquisition due-diligence checklist. Tempting to call **grounded** because it's specific and long, but it answers a _different_ question than the thread asked, so it fails step 1 of the rule. **Decided: noise.** This is the case that most threatens to teach the model "long = grounded."
- **`t6-33`** — a long, articulate comment that is almost entirely the commenter's own story with no advice for the original poster. Specific about _their_ situation, but nothing transferable. **Decided: noise** (relatability, not advice).
- **`t5-12`** — _"Read The E-Myth Revisited."_ On-topic and names a real, relevant resource, so it isn't quite noise, but there's zero explanation of how or why it applies. **Decided: platitude** (a bare pointer with no actionable specifics).

When I hit a case that doesn't fit any of these cleanly, I note it in the `notes` column of the dataset and revisit it after a full pass, rather than guessing inconsistently in the moment.

---

## 5. Data Collection Plan

**Source.** Top-level comments from many different r/Entrepreneur advice and discussion threads, spanning varied topics (customer acquisition, pricing, hiring, mentorship, burnout, delegation, idea validation). Keeping the _context_ fixed (advice threads) but the _topics and source posts_ varied decorrelates topic from label, so the model can't cheat by learning "this thread is about mentors → grounded."

**Method.** A mix of (a) a PRAW script that pulls and cleans top-level comments from chosen threads, and (b) manual collection where I copy a thread, strip the Reddit UI chrome, and load the comment bodies into a labeling tool. All labeling is done by hand against the decision rule in §3.

**Counts / balance.** Target ≥20% per label. Realized distribution at 200 examples: **grounded 84 (42%), platitude 64 (32%), noise 52 (26%)** — all clear of the floor, with grounded running hot (noted as a risk for §6).

**If a label is underrepresented after 200:** deliberately hunt for the scarce class rather than relabeling existing examples.

- _Grounded_ short → mine high-operator threads (profit breakdowns, hiring, mentorship) and sort comments by Top, where substantive answers surface.
- _Noise_ short → raid networking and milestone threads ("Let's connect," "I landed $16k!") and sort by New, where one-liners and "DM me" comments cluster.
- I keep topical variety _within_ each class while doing this, so I'm not accidentally making a label mean "about marketing" or "short."

---

## 6. Evaluation Metrics

**Accuracy alone is misleading here** because the classes are imbalanced: with grounded at 42%, a model that predicts "grounded" for everything scores 42% accuracy while being useless. So accuracy is reported, but it is not the headline.

What I actually need:

- **Macro-averaged F1 (headline metric).** Averages F1 across the three classes equally regardless of frequency, so the model cannot win by ignoring the smaller noise class. This is the number I use to compare the fine-tuned model against the Groq `llama-3.3-70b` zero-shot baseline on the same test set.
- **Per-class precision, recall, and F1.** The classes are not equally costly to confuse. A "good-takes" filter that lets platitudes through as grounded is worthless, so **grounded precision** and **platitude recall** matter specifically — per-class numbers expose that; accuracy hides it.
- **Confusion matrix.** The diagnostically interesting question isn't _how often_ the model is wrong but _where_: I expect most error in the **grounded↔platitude** cell (the genuinely fuzzy boundary) and expect **noise** to be the cleanest class. The matrix tells me whether the model learned the real distinction or just a frequency prior.

These are the right metrics because the task is a _quality-tier_ judgment where the boundary errors are the whole story, and a single accuracy number averages exactly that story away.

---

## 7. Definition of Success

**What would make it genuinely useful:** the fine-tuned model should beat the zero-shot baseline by a meaningful margin on macro-F1 _and_ separate grounded from the rest well enough to act as a real filter — not just match the majority-class prior.

Concrete bars I'd accept:

- **Headline:** macro-F1 ≥ ~0.65 on the held-out test set, beating the Groq zero-shot baseline by ≥ ~10 points. (If fine-tuning doesn't beat zero-shot, the honest finding is that it didn't help — and I report that.)
- **Per-class:** noise cleanly separated (it's the most separable class); grounded↔platitude is the hard boundary, so I'd tolerate lower performance there as long as it's better than the baseline's.
- **Deployment bar for a real tool:** if this surfaced "high-quality takes" in a community feed, **grounded precision matters more than recall** — a highlight filter that surfaces platitudes erodes trust fast, so I'd want grounded precision ≥ ~0.75 even at the cost of missing some good comments.

**Sanity ceiling:** because even human annotators disagree on grounded vs. platitude, there's an inter-annotator ceiling on this task. A macro-F1 above ~0.90 would make me _suspicious_ of leakage or labels that are too easy, not proud — so "good enough" here is solidly-better-than-baseline-and-better-than-the-frequency-prior, not near-perfect.

---

## AI Tool Plan

There's no implementation code to generate in this project, so AI assistance is used in three specific places. Anything an AI touches is disclosed in the AI Usage section of the README.

### A. Label stress-testing (before annotating)

I give an AI my label definitions and edge-case rules and ask it to _attack_ the boundary. If it produces examples I can't classify cleanly, my definitions are too loose and I tighten them **before** committing to 200 labels.

> **Prompt:**
> Here is a 3-label taxonomy for classifying r/Entrepreneur comments by the quality of the "take":
>
> - **grounded** — engages as advice AND has a specific, actionable detail (number, named tactic, concrete step, or anecdote with real specifics).
> - **platitude** — on-topic advice/opinion but only generic, abstract guidance with no specifics.
> - **noise** — doesn't engage as advice: encouragement, self-promo, jokes, one-liners, off-topic, reactions.
>
> Decision rule: (1) not engaging as advice → noise; (2) else, specific actionable detail → grounded, otherwise platitude.
>
> Write 8 realistic r/Entrepreneur comments that sit **right on the boundary between two of these labels** and would be genuinely hard to classify. For each, name the two labels it's torn between and explain in one line why it's ambiguous. Do not write clean, easy examples — I want the hardest borderline cases you can construct.

What I look for: any example I can't resolve with my decision rule. Each one becomes either a new edge-case rule in §4 or a reason to reword a definition.

### B. Annotation assistance (disclosed)

**Decision: yes, partially.** I hand-labeled the core of the dataset myself, then used an LLM (Claude) to **pre-label one batch** of collected comments by applying _my_ decision rule, and reviewed every pre-labeled example against the rule before accepting it. The hand-labeled examples remain the gold standard; the LLM-assisted ones are augmentation.

**Tracking for disclosure:** pre-labeled rows are identifiable by their `id` prefix (`t4-`, `t5-`, `t6-`), while hand-labeled rows have random base-36 ids. This makes the AI-touched subset auditable and lets me, if needed, keep the LLM-labeled rows out of the test split so the baseline comparison is judged against purely human labels.

> **Pre-labeling prompt (then human-reviewed):**
> Apply this exact decision rule to each comment below and return only a label (grounded / platitude / noise) per comment, with a 5–10 word reason. Do not soften or reinterpret the rule.
> [paste decision rule from §3 and edge cases from §4]
> Comments:
> [paste batch]

What I verify: I re-read every pre-labeled comment and override any label that doesn't match my rule, paying closest attention to the grounded↔platitude boundary and the "long but lesson-free → noise" trap.

### C. Failure analysis (after evaluation)

Once I have the model's wrong predictions on the test set, I give the list to an AI and ask it to find _systematic_ patterns before I write up the evaluation — but I treat its output as hypotheses to confirm, not conclusions.

> **Prompt:**
> Below is a list of test-set comments my classifier got wrong, each with: comment text, true label, predicted label. Identify the 3–4 strongest **systematic** error patterns (e.g. "confuses grounded with platitude when the comment is short," "calls long emotional comments grounded," "misreads sarcasm"). For each pattern, cite the specific example ids that support it and estimate how many of the errors it explains. Do not list errors one by one — only patterns with evidence.
> [paste wrong predictions as text,true_label,predicted_label]

What I look for: patterns tied to a _feature_ of the text (length, sentiment, presence of a number, sarcasm), not just "it got these wrong." **How I verify:** for every claimed pattern I pull the cited examples and check them myself, and I look at the confusion matrix to confirm the pattern matches where the errors actually concentrate (I expect grounded↔platitude to dominate). Any pattern I can't independently confirm from the examples doesn't go in the report.

Those last two are the same story from two sides. Since noise has perfect precision (nothing leaked into noise predictions), the ~6 missed platitudes almost all went to grounded. So the dominant failure is:

The baseline systematically mislabels platitudes as grounded. It treats confident, on-topic advice as "specific" even when there's no concrete detail — it can't reliably draw your grounded↔platitude line, which is the boundary you predicted would be hardest.

A hypothesis you can write down and test after fine-tuning:

Fine-tuning on the 200 labeled examples should improve grounded/platitude separation most — raising platitude recall and grounded precision — while noise stays high (it's already near-ceiling). If fine-tuning doesn't move the grounded/platitude numbers, that's evidence the boundary is genuinely subjective/underspecified rather than a zero-shot prompting artifact, and the honest conclusion is that the task has a low ceiling, not that the model failed.

Two caveats to keep you honest when you write this up:

Small test set. Platitude's F1 rests on 9 examples, noise on 8. A two- or three-comment swing moves those numbers a lot, so trust the direction (platitude hardest, grounded↔platitude confusion, noise easy) far more than the exact decimals. Don't claim "F1 improved from 0.38 to 0.51" as if that's precise — it's directional evidence.
You're beating a real baseline. 0.67 macro-F1 zero-shot is not a strawman, so for fine-tuning to count as a win it needs to clear ~0.67 macro-F1 and specifically fix platitude — which lines up with the ~0.65+ target you set in planning.md.
