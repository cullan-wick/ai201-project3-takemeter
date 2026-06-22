# TakeMeter — Classifying Take Quality in r/Entrepreneur

A fine-tuned 3-way text classifier that scores the quality of a comment's "take" in an online entrepreneurship community. Given a single comment, it predicts one of **grounded**, **platitude**, or **noise**, and is compared against a zero-shot LLM baseline.

**Headline result:** on this dataset (200 examples, 30-example test split) the fine-tuned DistilBERT _underperformed_ the zero-shot baseline and collapsed to predicting the majority class. That outcome, and the analysis of why, is the substance of this report.

---

## 1. Community choice and reasoning

**Community: r/Entrepreneur** (with a few same-character r/Entrepreneurs threads).

I chose this community because it's one that I'm interested in and labelling 200 comments can also help me sort through some valuable advice. Discourse quality there varies enormously and the community is openly aware of it.A recurring complaint is that the sub is flooded with motivational fluff and platitudes, with occasional real insight buried in the noise. The distinction I'm measuring is one participants already argue about rather than one imposed from outside.

It's a good fit for a classification task because comments are short, self-contained prose that fit DistilBERT's window and are tractable to label one at a time. Also, a single advice thread naturally produces the full quality range — detailed playbooks, generic encouragement, self-promotion, and one-word reactions, all in one place. Finally, a "good take" is subjective in general but in this community maps onto something concrete: _does the comment carry specific, usable information, or just vibes?_

The unit of classification is the **top-level comment on an advice/discussion thread**, drawn from many different posts and topics so the model has to learn the _style_ of a take rather than the topic of one thread.

---

## 2. Label taxonomy

Three mutually exclusive labels, resolved by the decision rule in §3.

### grounded

The comment engages with the discussion as advice and contains at least one specific, actionable detail: A number, a named tactic, a concrete step, or a personal anecdote with real specifics.

- _"Early in our build I tried to save money by hiring a freelance EE. He took $3,500 and 6 months and delivered nothing usable…"_
- _"What finally fixed it was recording a Loom of me doing the thing once, then writing a one-page checklist from that video. Took 30 minutes."_

### platitude

The comment is on-topic advice or opinion but offers only generic, abstract guidance with no specific or actionable detail.

- _"Show up with something useful, not just a request. That builds real connections."_
- _"Test ur shit early and be willing to kill the bastard if need be. Don't be married to your ideas."_

### noise

The comment doesn't substantively engage as advice at all. Pure encouragement, self-promotion, jokes, one-liners, off-topic remarks, or reactions.

- _"karma"_
- _"May i shoot you a dm regarding this?"_

---

## 3. Data collection

**Source.** Top-level comments from many different r/Entrepreneur advice and discussion threads, spanning varied topics (customer acquisition, pricing, hiring, mentorship, burnout, delegation, idea validation). The context (advice threads) is held fixed while topics and source posts vary, so topic is decorrelated from label.

**Labeling process.** Collected via a mix of a PRAW script and manual copy-paste from threads (Reddit UI chrome stripped, comment bodies extracted into a labeling tool). Every comment was hand-labeled against this decision rule:

1. Is the comment substantively engaging as advice? If no → **noise**.
2. If yes, does it contain a specific, actionable detail? If yes → **grounded**; if no → **platitude**.

**Label distribution (200 examples):**

| Label     | Count | Share |
| --------- | ----- | ----- |
| grounded  | 84    | 42%   |
| platitude | 64    | 32%   |
| noise     | 52    | 26%   |

Every class clears the 20% floor; grounded runs hot at 42%, which matters for the result below.

**Three genuinely difficult examples and what I decided:**

- **Detailed but off-topic** — a well-structured business-acquisition due-diligence checklist posted in a landing-page-copy thread. Tempting to call grounded (specific, long), but it answers a _different_ question, so it fails step 1. **Decided: noise.**
- **Long but no transferable advice** — a multi-paragraph comment that's almost entirely the commenter's own story with nothing the original poster could act on. **Decided: noise** (relatability, not advice).
- **Bare resource drop** — _"Read The E-Myth Revisited."_ On-topic and names a real resource, so not quite noise, but zero explanation of how it applies. **Decided: platitude.**

---

## 4. Fine-tuning approach

- **Base model:** `distilbert-base-uncased` with a 3-class sequence-classification head.
- **Data:** stratified 70/15/15 split → **140 train / 30 validation / 30 test**. Text tokenized with `max_length=256` (longer than virtually every comment, so almost no truncation).
- **Training setup:** the starter-notebook defaults — **3 epochs, learning rate 2e-5, batch size 16**

**Key hyperparameter decision — training duration.** I used the default of 3 epochs. With 140 training examples at batch size 16, that is only ~9 optimization steps per epoch, **27 steps total**. This decision turned out to be the central cause of the result in section 6: 27 steps was not enough for the model to move off its initialization, and it collapsed to the majority class. The honest framing is that the default training budget, adequate in many settings, was too small for this dataset.

---

## 5. Baseline description

**Model:** Groq `llama-3.3-70b-versatile`, zero-shot (no task-specific training).

**Prompt.** A system prompt that (1) names the community and task, (2) gives the plain-language definition of each label from §2, (3) gives one example comment per label, (4) includes the same 2-step decision rule used for human labeling, and (5) instructs the model to respond with only the lowercase label name. Including the decision rule is a deliberate choice to make the baseline a fair comparison rather than a strawman (see §8).

**How results were collected.** Each test example is sent independently; the model's reply is matched against the exact label strings, and any reply that doesn't match is flagged as unparseable. On this run **0% were unparseable** (30/30 parsed), so no prompt revision was needed for output format.

> _Note on baseline stability:_ the baseline is zero-shot and the LLM samples, so accuracy varied across runs (0.667–0.70). The committed `evaluation_results.json` records **0.70**, which is the headline figure used in §6; the per-class breakdown is from a run that scored 0.667. For a final submission the baseline should be pinned with `temperature=0` so a single run supplies both the accuracy and the per-class numbers.

---

## 6. Evaluation report

### Overall accuracy

Numbers below match the committed `evaluation_results.json`.

| Model                                   | Accuracy                            |
| --------------------------------------- | ----------------------------------- |
| Zero-shot baseline (Groq llama-3.3-70b) | 0.70                                |
| Fine-tuned DistilBERT                   | 0.4333                              |
| **Difference**                          | **−0.2667 (fine-tuning regressed)** |

### Per-class metrics — baseline

| Label         | Precision | Recall   | F1       | Support |
| ------------- | --------- | -------- | -------- | ------- |
| grounded      | 0.62      | 0.77     | 0.69     | 13      |
| platitude     | 0.43      | 0.33     | 0.38     | 9       |
| noise         | 1.00      | 0.88     | 0.93     | 8       |
| **macro avg** | **0.68**  | **0.66** | **0.67** | 30      |

### Per-class metrics — fine-tuned

| Label         | Precision | Recall   | F1       | Support |
| ------------- | --------- | -------- | -------- | ------- |
| grounded      | 0.43      | 1.00     | 0.60     | 13      |
| platitude     | 0.00      | 0.00     | 0.00     | 9       |
| noise         | 0.00      | 0.00     | 0.00     | 8       |
| **macro avg** | **0.14**  | **0.33** | **0.20** | 30      |

### Confusion matrix — fine-tuned (test set)

Rows = true label, columns = predicted label.

| true ↓ / pred → | grounded | platitude | noise |
| --------------- | -------- | --------- | ----- |
| **grounded**    | 13       | 0         | 0     |
| **platitude**   | 9        | 0         | 0     |
| **noise**       | 8        | 0         | 0     |

Every test example was predicted **grounded**. The `platitude` and `noise` columns are empty, as the model never produced those labels at all.

### AI-assisted pattern surfacing (and what I corrected)

I pasted the list of wrong predictions into an LLM and asked it to find common themes (post length, sarcasm, a specific confused label pair, short/low-information posts). What it surfaced, and what I did with it:

- **Surfaced pattern:** _every_ error is `true ≠ grounded → predicted grounded`, and the predicted-label distribution contains only one class. The confidences on the wrong predictions cluster between **0.35 and 0.42**, just above the `1/3 = 0.333` three-class chance floor. The conclusion the tool drew — and which I verified by re-reading all 17 errors and checking the confusion matrix — is that this is **total majority-class collapse**, not a confusion between two specific labels.
- **What I corrected / discarded:** my first instinct (and an early framing the tool offered) was to describe this as a "grounded ↔ platitude boundary confusion." I discarded that, because it conflates the _baseline's_ error pattern (which really is grounded↔platitude) with the _fine-tuned model's_, which has no boundary at all — it applies one label to everything. I also discarded any attempt to read the confidence scores as meaningful; at ~0.35–0.42 on a 3-class problem they reflect near-uniform logits, i.e. an untrained model, not calibrated uncertainty.

### Three specific wrong predictions, analyzed

**1. _"karma"_ → predicted grounded (conf 0.36), true noise.**
A one-word reaction with no advice content — trivially noise to any reader. The model still predicted grounded, at a confidence barely above chance. This is not a hard case the model narrowly missed; it's a case the model _cannot_ miss if it has learned anything, and it missed it anyway.

**2. _"Dinosaurs had eggs"_ → predicted grounded (conf 0.35), true noise.**
An off-topic three-word joke. That an off-topic joke and a detailed operator playbook receive the _same_ label at the _same_ confidence is the clearest evidence the model extracted no features from the text — it is outputting its class prior, nothing else.

**3. _"I have mentored dozens of entrepreneurs… Anyone worth having as a mentor is going to value their time too much to invest in some random person… Network. Get to know people."_ → predicted grounded (conf 0.40), true platitude.**
This one genuinely sits on the grounded/platitude boundary: experience framing, but the actual advice ("network, get to know people") is generic, so I labeled it platitude. A _working_ model could plausibly confuse this. But this model didn't reason about it — it assigned grounded for the same reason it assigned grounded to "karma." The near-chance confidence confirms there was no discrimination happening.

**Answering the guiding questions:**

- _Which labels are confused?_ Directionally, **everything → grounded**. Not a pair-wise confusion — a single-class collapse.
- _Why is that boundary hard?_ It isn't a boundary problem. The failed examples span the trivially-easy ("karma," "Dinosaurs had eggs") to the genuinely-hard (the mentor comment), and the model fails all of them identically. That uniformity points at the _model_, not the labels.
- _Labeling problem or data/training problem?_ **Training/data-scale problem, not a labeling problem.** The exact same labels gave the zero-shot baseline 0.70 accuracy and 0.93 F1 on noise — so the labels are learnable. The fine-tuned model failed because 27 optimization steps on 140 examples weren't enough to learn anything, so it minimized loss by predicting the majority class.
- _What would fix it?_ More training (more epochs → more steps), class weighting to counter the 42% grounded prior, and/or more data — not relabeling.

### Sample classifications (fine-tuned model)

| Comment (truncated)                                                                                                                  | True      | Predicted | Confidence |
| ------------------------------------------------------------------------------------------------------------------------------------ | --------- | --------- | ---------- |
| "karma"                                                                                                                              | noise     | grounded  | 0.36       |
| "Dinosaurs had eggs"                                                                                                                 | noise     | grounded  | 0.35       |
| "I have found that frequently the journey starts by asking the right question…"                                                      | platitude | grounded  | 0.38       |
| "I have mentored dozens of entrepreneurs and small business owners…"                                                                 | platitude | grounded  | 0.40       |
| "This hits because it's true. I'm a solo founder building infrastructure software. Wrote the core system in 90 days for under $900…" | grounded  | grounded  | ≈0.40      |

> The last row is a real grounded comment from the held-out test set, and its prediction (grounded) is correct. Its confidence is recorded as ≈0.40 rather than an exact decimal: the model's per-input softmax max sits in the 0.35–0.42 band for _every_ example (visible in the four rows above), and the specific run's in-session predictions weren't persisted. That ~0.4 ceiling on a 3-class problem is itself the finding — the model is barely above the 0.333 chance floor on everything, correct predictions included.

**Explaining one correct prediction:** that solo-founder comment is genuinely grounded — it cites concrete specifics (90 days, under $900, shipped to real users) — so grounded is the right label and the model "gets it right." But it's right only _incidentally_: the model predicts grounded for every input, so it scores on grounded examples by default rather than by recognizing grounded features. The confidence sitting in the same ~0.4 band as its errors is the tell — a model that had actually learned "grounded" would be far more confident on a clear specifics-laden comment than on "karma," and here it isn't.

---

## 7. Reflection: what the model captured vs. what I intended

I intended a classifier that separates three quality tiers by reading the _content_ of a comment — specifics vs. generic advice vs. non-advice.

What the model actually captured was **the label prior, and nothing else.** Its decision boundary is a constant function: predict grounded (42% of the data) regardless of input. It "overfit" not to spurious text features but to the marginal label distribution — the cheapest possible way to reduce loss when training is too short to find real structure. It missed everything it was supposed to capture, including the _easy_ part: noise is lexically distinct (one-liners, DM requests, jokes) and the zero-shot baseline nailed it at F1 0.93, but the fine-tuned model never predicted noise once.

The instructive gap here isn't between a clever label definition and a subtle model failure — it's that the same labels that a 70B zero-shot model handles competently are unlearnable by DistilBERT _at this scale and training budget_. The binding constraint was data/compute, not taxonomy. The project's implicit premise — that fine-tuning on a small hand-labeled set beats zero-shot — did not hold here, and the most honest finding is exactly that: with 200 examples and default training, a well-prompted LLM is the stronger classifier, and fine-tuning only helps once it's given enough training to escape the majority-class prior.

---

## 8. Spec reflection

**One way the spec helped.** The spec forced label design _before_ annotation — write the definitions, the decision rule, and the edge cases first. Committing to the 2-step precedence tree up front is the main reason 200 labels stayed consistent instead of drifting at the grounded/platitude boundary, and that consistency is what let me conclude the failure was a training problem rather than annotation noise (the labels held up under the baseline).

**One way the implementation diverged.** The spec's baseline instructions ask only for label definitions plus one example each. I diverged by also putting the full 2-step decision rule into the baseline prompt. The reason: a definitions-only prompt would have produced a weaker baseline that fine-tuning could "beat" cosmetically; giving the baseline the same rule the humans used makes it a fair comparison. The cost of that choice is that it raised the bar the fine-tuned model had to clear — and it didn't clear it — but a fair, harder baseline is the more honest experiment.

---

## 9. AI usage

**1. Label stress-testing (taxonomy design).** I directed an LLM to generate borderline comments sitting between grounded and platitude, given my definitions and decision rule. It produced cases like generic advice carrying a token number ("talk to 10 customers this week"). I used these to _add_ edge-case rules I hadn't written — specifically "token number + generic mechanism → platitude" and "promotion + real advice → grounded if the advice survives removing the plug" — and I overrode a couple of the AI's own suggested labels where they didn't match my rule.

**2. Annotation assistance (disclosed).** I hand-labeled the core of the dataset, then used an LLM (Claude) to **pre-label one batch of ~84 collected comments** by applying my decision rule, and reviewed every pre-labeled example myself before accepting it. I overrode the borderline ones — e.g. long, detailed, but off-topic comments that the model leaned toward grounded, which I corrected to noise. These AI-assisted rows are identifiable by an `id` prefix (`t4-`, `t5-`, `t6-`); hand-labeled rows have random ids. The hand-labeled examples are the gold standard and the AI-assisted ones are augmentation.

**3. Failure-pattern surfacing (evaluation).** I directed an LLM to find systematic patterns in the wrong predictions before writing the analysis. It identified the majority-class collapse, which I verified against the confusion matrix, and I discarded an incorrect framing it initially suggested (describing the failure as a grounded↔platitude confusion, which is the baseline's pattern, not the fine-tuned model's) — see the evaluation report for details.
