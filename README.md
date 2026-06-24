# TakeMeter — r/india Post Classifier

**AI201 · Project 3** | Community: r/india | Model: DistilBERT fine-tuned vs. Llama-3.3-70b zero-shot baseline

---

## What I Built

A six-class text classifier that labels posts from the r/india subreddit by their intent and content type. The classifier distinguishes between posts that report individual crimes, posts that critique government institutions, political controversy coverage, routine news links, personal opinions, and help-seeking posts.

**Labels:**

| Label | Definition |
|---|---|
| `political_controversy` | Post driven by political actors, parties, or ideological conflict in India |
| `institutional_failure` | Breakdown of a government institution (exam boards, police, infrastructure) |
| `crime` | Report of a specific criminal act with an identifiable individual perpetrator |
| `minor_report` | Routine news link with no political, institutional, or crime angle |
| `hot_take` | Self-post sharing a personal opinion or anecdote without asking for help |
| `help_request` | Self-post explicitly seeking practical advice or information |

**Dataset:** 193 labeled examples (193 of 200 parsed cleanly) from 369 r/india posts scraped on 2026-06-23. Split 70/15/15 into train (135), validation (29), and test (29).

---

## Results Summary

| Model | Accuracy | Macro F1 |
|---|---|---|
| Zero-shot baseline (Llama-3.3-70b) | **0.621** | **0.66** |
| Fine-tuned DistilBERT | 0.517 | 0.47 |

The fine-tuned model performed **worse** than the zero-shot baseline by 10.3 percentage points. This is a meaningful regression, not noise — on a 29-example test set the difference is 3 examples, but the per-class breakdown shows it is a systematic failure rather than random variance.

---

## Per-Class Metrics

### Zero-Shot Baseline (Llama-3.3-70b)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| political_controversy | 0.20 | 0.17 | 0.18 | 6 |
| institutional_failure | 0.71 | 0.83 | 0.77 | 6 |
| minor_report | 0.50 | 0.67 | 0.57 | 6 |
| help_request | 1.00 | 0.75 | 0.86 | 4 |
| hot_take | 0.67 | 0.50 | 0.57 | 4 |
| crime | 1.00 | 1.00 | 1.00 | 3 |
| **macro avg** | **0.68** | **0.65** | **0.66** | 29 |

### Fine-Tuned DistilBERT

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| political_controversy | 0.00 | 0.00 | 0.00 | 6 |
| institutional_failure | 0.36 | 0.83 | 0.50 | 6 |
| minor_report | 0.60 | 0.50 | 0.55 | 6 |
| help_request | 0.80 | 1.00 | 0.89 | 4 |
| hot_take | 1.00 | 0.75 | 0.86 | 4 |
| crime | 0.00 | 0.00 | 0.00 | 3 |
| **macro avg** | **0.46** | **0.51** | **0.47** | 29 |

---

## Confusion Matrix (Fine-Tuned Model)

Rows = true label · Columns = predicted label

| True \ Predicted | political_controversy | institutional_failure | minor_report | help_request | hot_take | crime |
|---|---|---|---|---|---|---|
| **political_controversy** | 0 | 4 | 2 | 0 | 0 | 0 |
| **institutional_failure** | 1 | 5 | 0 | 0 | 0 | 0 |
| **minor_report** | 1 | 2 | 3 | 0 | 0 | 0 |
| **help_request** | 0 | 0 | 0 | 4 | 0 | 0 |
| **hot_take** | 0 | 0 | 0 | 1 | 3 | 0 |
| **crime** | 0 | 3 | 0 | 0 | 0 | 0 |

The diagonal shows correct predictions. The most striking pattern: `institutional_failure` absorbs nearly every error — it received incorrect predictions from political_controversy (4), minor_report (2), and crime (3). The model learned `institutional_failure` as a catch-all for serious news content rather than a distinct category.

![Confusion Matrix](confusion_matrix.png)

---

## Error Analysis

The fine-tuned model made 14 errors on 29 test examples. Three examples illustrate the core failure modes.

**Error 1 — political_controversy → institutional_failure**

> *"Modi govt allocated Rs 98 cr for cowpathy research in 2020. IIT papers are now out"*
> True: `political_controversy` | Predicted: `institutional_failure` (confidence: 0.19)

This post is political in nature — it links a BJP-era budget allocation to IIT research output as a form of criticism of government priorities. The model predicted `institutional_failure`, likely because the text mentions IIT (a government institution) and "papers." The word "Modi govt" should be a strong signal for `political_controversy`, but it wasn't enough. The core issue is a labeling ambiguity that I didn't resolve cleanly: when a policy originates from a political actor but is executed by an institution, the boundary between these two labels collapses. I labeled such posts as `political_controversy` when the political actor was named, but the model didn't learn that rule. This is a **labeling consistency problem** — similar posts may have been split across both labels during annotation.

**Error 2 — crime → institutional_failure (all 3 crime examples wrong)**

> *"CISF jawan held for rape | Kolkata News"*
> True: `crime` | Predicted: `institutional_failure` (confidence: 0.18)

> *"UP man allegedly rapes daughter-in-law at gunpoint; husband later gives 'triple talaq' on phone"*
> True: `crime` | Predicted: `institutional_failure` (confidence: 0.19)

All three `crime` test examples were predicted as `institutional_failure`. The first involves a government security force member (CISF jawan), which may have activated an "institutional" signal. But the second involves a purely civilian perpetrator — there is no institutional actor at all. The model appears to have associated crime reporting vocabulary (news-style brevity, passive constructions, location references) with `institutional_failure` rather than learning the "named individual perpetrator" distinction. With only 15 `crime` training examples, the model likely never saw enough variation to separate these surface features from the label. This is a **data volume problem** for a minority class.

**Error 3 — minor_report → institutional_failure**

> *"The Shocking Legal Logic Keeping Umar Khalid in Jail"*
> True: `minor_report` | Predicted: `institutional_failure` (confidence: 0.18)

This post was labeled `minor_report` because it was a low-upvote link post with no strong classification signal at annotation time. In retrospect, this label was wrong — a post about the legal detention of a prominent political prisoner is clearly either `political_controversy` or `institutional_failure`. The model's prediction of `institutional_failure` is arguably more defensible than my original label. This is a **labeling error** on my part, and the model's "mistake" reveals it. If 10–15% of `minor_report` examples contain ambiguous content like this, the label is serving as a junk-drawer category rather than a distinct class — and that will make it impossible for the model to learn.

---

## Sample Classifications (Fine-Tuned Model)

| Post (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| *"My landlady refuses to return my 52k..."* | help_request | **help_request** | 0.84 |
| *"How do you actually remember to take your diabetes medication every single day..."* | minor_report | **minor_report** | 0.71 |
| *"I realized how lucky I am that I could book my railway tickets in advance..."* | hot_take | **hot_take** | 0.79 |
| *"Modi govt allocated Rs 98 cr for cowpathy research in 2020. IIT papers are now out"* | political_controversy | institutional_failure | 0.19 |
| *"CISF jawan held for rape \| Kolkata News"* | crime | institutional_failure | 0.18 |

The correctly predicted `help_request` example above is reasonable: the post is a long, personal narrative structured entirely around a problem the user needs resolved (a deposit dispute). Nothing in the text invites argument or expresses political opinion — it is clearly a request. The model's 0.84 confidence is the highest in this sample and reflects a clean, unambiguous case.

Notice the confidence gap: correct predictions cluster around 0.71–0.89; wrong predictions all fall at 0.18–0.20. The model is essentially reporting maximum uncertainty on every misclassified example. This pattern confirms the model has not internalized the decision boundary — it is guessing when it fails.

---

## Reflection: What the Model Captured vs. What I Intended

The model learned two things well and failed at everything else.

What it learned: the structural difference between self-posts with long personal narratives (`help_request`, `hot_take`) and short news headlines. The model correctly classified all `help_request` examples (perfect recall) and most `hot_take` examples. These labels were easy because the *form* of the post — multi-paragraph personal narrative vs. two-sentence headline — is a reliable surface signal that does not require semantic understanding of Indian politics.

What it failed to learn: every distinction that requires understanding content rather than form. The three news-style labels — `political_controversy`, `institutional_failure`, and `minor_report` — are all short headlines. The model could not distinguish between them because they look structurally identical. `crime` also failed for the same reason. All four of these labels rely on semantic judgment: who is the actor? What is the framing? Is the critique aimed at a party, a system, or an individual? DistilBERT fine-tuned on 135 examples does not have enough signal to answer these questions reliably.

The deeper issue is that `political_controversy` and `institutional_failure` are not cleanly separable even by humans. When the BJP-led government funds pseudoscientific research through IITs, is that a political decision or an institutional failure? Both. My annotation rule ("classify by the named actor") drew a line that the text does not always make visible. A model trained on those annotations will inherit the ambiguity without the rule.

---

## Spec Reflection

**Where the spec helped:** The spec's emphasis on writing label definitions precise enough that "two people reading them would agree on most examples" directly shaped the Hard Edge Cases section of `planning.md`. Writing out the three boundary pairs before annotation forced me to articulate resolution rules (e.g., "classify by the headline's primary actor") that I applied during labeling.

**Where implementation diverged from the spec:** The spec assumed 2–4 labels and a dataset size of 200 examples with roughly equal proportions. I ended up with 6 labels, and the `crime` class only has 21 examples — well below the implicit per-label floor the spec's success criteria assumed. This happened because I built the label taxonomy to reflect the actual distribution of r/india content rather than engineering an artificially balanced set. I should have either collected more data specifically targeting underrepresented labels, or reduced the taxonomy to 4 labels where each had at least 30 training examples.

---

## AI Usage

**1. Dataset labeling (annotation assistance)**

An AI tool was used to classify the 312 link posts (headline-only) via keyword-based regex patterns that I designed and reviewed. The AI identified patterns in the headlines and I provided the classification rules. I manually reviewed and overrode roughly 12–15 cases where the keyword classifier was wrong (e.g., posts about police killing a government critic, which the keyword "kill" routed to `crime` but should be `institutional_failure`; a Rahul Gandhi quote about "killing" that was political not criminal). All manual overrides are documented in the `notes` column of the CSV.

**2. Error pattern analysis (failure analysis)**

After extracting the 14 wrong predictions from the notebook, I prompted an AI tool with the full list and asked it to identify common themes. It flagged that all three `crime` errors were predicted as `institutional_failure` and that all six `political_controversy` errors went to either `institutional_failure` or `minor_report` — confirming the "institutional catch-all" collapse visible in the confusion matrix. It also identified that every misclassified example had a confidence score in the 0.18–0.20 range, suggesting uniform model uncertainty rather than high-confidence mistakes. I verified both observations by counting the confusion matrix cells directly.

**3. Planning document (label stress-testing)**

An AI tool was used to generate boundary-case examples for the three hard edge pairs defined in `planning.md`. Several generated examples (e.g., a story about a BJP minister directing the NTA to cancel NEET) could not be cleanly classified under the original definitions, which prompted me to add the "classify by the headline's primary actor" rule before starting annotation.
