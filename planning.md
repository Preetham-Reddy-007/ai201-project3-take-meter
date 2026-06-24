# Project 3 Planning: r/india Post Classifier

## Community

**Chosen community:** r/india (reddit.com/r/india)

r/india is a general-purpose subreddit for India-related news, discussion, and community support with approximately 3.2 million members. Posts are primarily in English, covering politics, crime, institutional issues, cultural opinion, and everyday help requests.

This community is a strong fit for a text classification task because the discourse is varied in both topic and intent. A single day's front page can include a breaking crime headline, a student asking about exam preparation, an opinion post about cultural norms, a government policy story, and a routine news link — all written by different people with different voices and purposes. That variety means labels cannot be trivially separated by topic keywords alone; the model must learn intent and framing, not just vocabulary. The mix of self-posts (with full body text) and link posts (headline only) also adds surface-level diversity that tests whether the classifier generalizes across post types.

---

## Labels

The classifier uses six labels. Each is defined below with two real examples drawn from the dataset.

**`political_controversy`** — A post driven by political actors, parties, or ideological conflict in India, where the primary framing assigns blame or stakes to a political group or identity.

- *"In a Country Where Even a Street Vendor Must Register, How Can RSS Be Exempted?"* — directly challenges a BJP-aligned organization's legal status.
- *"Why Islamophobia is so normalised"* — a self-post arguing that anti-Muslim bias is structurally embedded in Indian public discourse.

**`institutional_failure`** — A post reporting or discussing a breakdown in a government institution (exam boards, police, infrastructure, public services), where the system itself — not a named individual — is the focal actor.

- *"Curbs Announced On Telegram App Ahead Of Re-NEET, Exam Body NTA Welcomes Move"* — frames the NEET disruption as an institutional response problem.
- *"Leaving this world: Another NEET aspirant dies by suicide in Rajasthan"* — deaths attributed to systemic exam pressure, not a named perpetrator.

**`crime`** — A post reporting a specific criminal act committed by an identifiable individual or group, where the event is the story rather than the systemic context.

- *"Same men returned after bail: Husband's claim deepens Bihar gang rape probe"* — specific incident with named victim context and accused.
- *"Bengaluru triple murder: Three of family murdered, police suspect daughter and boyfriend"* — a discrete criminal event with identified suspects.

**`minor_report`** — A news link with no major political or institutional angle, low community engagement, and no crime or systemic failure framing. Routine, factual coverage.

- *"India in talks to sell supersonic BrahMos missile to UAE, sources say"* — diplomatic/trade news, no controversy or urgency.
- *"Railways Runs Special Trains For NEET Retest, But Return Journey Is Before Exam"* — logistical oddity story; the headline is the full story, no blame assigned.

**`hot_take`** — A self-post sharing a personal opinion, anecdote, or observation without requesting help from the community. The poster is contributing a perspective, not seeking one.

- *"I realized how lucky I am that I could book my railway tickets in advance"* — a personal class-privilege observation with no question asked.
- *"Am I the only one who feels increasingly pessimistic about India's future?"* — rhetorical framing; the poster is venting and soliciting agreement, not requesting information.

**`help_request`** — A self-post explicitly seeking practical advice, factual information, or resolution to a personal situation. The primary intent is to get something from the community.

- *"Has Hindi Successfully Become a Unifying Language in India?"* — a foreign student asking a factual question about Indian linguistics.
- *"My landlady refuses to return my 52k"* — a tenant seeking legal and practical advice on a deposit dispute.

---

## Hard Edge Cases

Three boundary pairs produce genuinely ambiguous examples during annotation.

**`institutional_failure` vs `crime`**

The clearest ambiguity is police or state-actor violence. A named officer killing a civilian could be classified as a crime or institutional failure (systemic impunity). Resolution rule: if the story's central frame is accountability of a named individual, classify as `crime`; if the frame is the institution's policy, pattern, or culture (e.g., custodial deaths, encounter killings), classify as `institutional_failure`.

**`political_controversy` vs `institutional_failure`**

NEET paper leak stories are the main example. The same event can be framed as a government corruption scandal (political) or an exam board systemic failure (institutional). Resolution rule: classify by the headline's primary actor — if the story mentions a political party or minister as responsible, use `political_controversy`; if it focuses on the NTA or exam process, use `institutional_failure`.

**`hot_take` vs `help_request`**

Some self-posts start as rants and end with "does anyone else feel this way?" or "what do I do?" Resolution rule: classify by dominant intent. If the majority of the post is opinion/narrative with a soft closing question seeking validation, use `hot_take`. If the post is structured around a specific problem the poster needs resolved (visa, legal, money, logistics), use `help_request`.

When encountering ambiguous examples during annotation, the decision is documented in the `notes` column of the CSV along with the boundary pair it sits on, so patterns can be reviewed before training.

---

## Data Collection Plan

**Source:** r/india posts scraped from Reddit on 2026-06-23 using a Reddit scraper. The raw dataset contains 369 posts.

**Post types:** 57 self-posts (with body text) and 312 link posts (headline only). For self-posts, `text` = title + full body. For link posts, `text` = headline only.

**Labeling approach:** All 369 posts were labeled — self-posts by manual review, link posts by keyword-based regex classifier with manual override for edge cases. The final training set was downsampled to 200 balanced examples.

**Per-label counts in the final 200-row dataset:**

| Label | Count | % |
|---|---|---|
| political_controversy | 40 | 20.0% |
| institutional_failure | 39 | 19.5% |
| minor_report | 37 | 18.5% |
| help_request | 30 | 15.0% |
| hot_take | 26 | 13.0% |
| crime | 21 | 10.5% |

**Handling underrepresentation:** The `crime` label has the fewest examples (21) because genuine individual crime reports were less frequent in this dataset than political or institutional news. If the classifier's per-class F1 for `crime` is substantially below the others after training, the mitigation options are: (1) collect additional crime-labeled examples from a wider date range, (2) apply class weights during fine-tuning to penalize misses on minority classes, or (3) merge `crime` into `institutional_failure` if the boundary proves too noisy at this data size.

---

## Evaluation Metrics

**Primary metric: Macro F1**

Macro F1 averages the F1 score across all six classes with equal weight, regardless of class size. This is the right primary metric here because the classes are unequal in size (21–40 examples) and all six distinctions matter equally for the intended use case. Accuracy alone would be misleading — a model that always predicts `political_controversy` would score 20% accuracy but contribute nothing useful.

**Per-class precision and recall**

Precision for a label measures "of all examples the model predicted as this label, what fraction actually were?" Recall measures "of all examples that truly are this label, what fraction did the model catch?" These are evaluated per class because different failure modes matter differently:

- For `crime`: low recall (missed crime posts) is worse than low precision (false alarms). A classifier deployed to surface important posts should not miss crime reports.
- For `minor_report`: low precision (flagging political/institutional posts as minor) is the more costly failure, since it would cause real issues to be underprioritized.

**Confusion matrix**

The confusion matrix shows which label pairs bleed into each other. A large off-diagonal value at (true=`institutional_failure`, predicted=`political_controversy`) would confirm that the NEET boundary is leaking and that label definitions or examples need tightening. This is the most actionable diagnostic output.

**Baseline reference**

A random classifier on a 6-class balanced dataset would score ~16.7% accuracy and ~16.7% macro F1. A majority-class classifier (always predicts `political_controversy`) would score 20% accuracy and near-zero macro F1. Any fine-tuned model should substantially exceed both baselines. If macro F1 is only marginally above random, the labels are too noisy or the examples are too few.

---

## Definition of Success

**Acceptable (project passes):**
- Macro F1 ≥ 0.65 across all six classes
- No individual class F1 below 0.50 (the model must not completely fail on any label)
- `crime` recall ≥ 0.60 specifically

**Deployable (genuinely useful in a real community tool):**
- Macro F1 ≥ 0.70
- No individual class F1 below 0.55
- `crime` recall ≥ 0.65
- Confusion matrix shows no single off-diagonal cell dominating (i.e., the model is not collapsing two labels into one)

These thresholds are set above what the reading materials define as "meaningful" (per-class F1 ≥ 0.70 means the model is learning all distinctions well). Getting every class above 0.70 F1 would be a strong result for 200 training examples; reaching that on `crime` (21 examples, ~10.5% of data) would indicate the model generalizes well to minority classes.

If all per-class F1 scores are similar and uniformly low, that signals the task is too hard for 200 examples or that the label boundaries are inconsistent — in that case, the correct fix is tightening definitions before collecting more data, not just adding rows.

---

## AI Tool Plan

### Label stress-testing

Before annotating any additional examples, provide an AI tool with all six label definitions and the three hard edge case descriptions above, then ask it to generate 8–10 posts that sit at the boundary between two labels — specifically: `institutional_failure` vs `crime`, `political_controversy` vs `institutional_failure`, and `hot_take` vs `help_request`. If the generated posts cannot be cleanly classified under the current definitions, the definitions need tightening before training begins. This catches ambiguity early, when fixing it is cheap.

### Annotation assistance

An AI tool was used to pre-label link posts (the 312 headline-only posts) using a keyword-based classification approach, with manual review of edge cases. Self-posts (57 posts) were labeled manually. Pre-labeled examples that were not manually reviewed or overridden have an empty `notes` field in the CSV. Examples that were manually reviewed or corrected are documented with a note explaining the decision. This distinction allows post-hoc auditing of AI-assisted labels during error analysis.

### Failure analysis

After running evaluation, export the list of misclassified examples and provide them to an AI tool with the prompt: "Identify patterns in these misclassifications — do errors cluster around a specific label pair, a specific post length, link posts vs. self-posts, or a specific topic (e.g., NEET, religion)?" Use the AI's output as a hypothesis list, then verify each pattern manually by counting the confusion matrix cells and checking whether the claimed cluster is statistically meaningful or cherry-picked. This prevents over-interpreting a small eval set while still surfacing actionable insights efficiently.
