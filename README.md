# TakeMeter

A fine-tuned text classifier that evaluates discourse quality in r/nba by categorizing posts as `analysis`, `hot_take`, or `reaction`.

## Demo

![TakeMeter Demo](walkthrough.gif)

---

## Community

**Community:** r/nba (Reddit)

r/nba is one of the most active sports communities on the internet, with hundreds of posts and thousands of comments generated daily. The discourse is naturally varied — the same game can produce a stat-backed tactical breakdown, a bold unsupported opinion, and a pure emotional outburst, sometimes in the same thread. This range makes it an ideal fit for a classification task: the labels are grounded in how people actually talk, not in an artificial distinction imposed on the data.

The distinction between analysis, hot takes, and reactions is one that r/nba regulars themselves recognize and debate — users frequently call each other out for "hot takes" vs. "actual analysis," which means the boundary is meaningful to the community.

---

## Label Taxonomy

**Number of labels:** 3

### `analysis`
A post that makes a structured argument backed by specific, verifiable evidence — statistics, historical comparisons, tactical observations, or game references. The claim is supported, not just stated.

- *"Wembanyama's defensive versatility is historically rare — he's top-5 in blocks and can guard 1-5. Last time we saw this kind of ceiling was prime KD defensively."*
- *"The Thunder's spacing system directly inflates SGA's numbers. When he drives, 73% of possessions draw 2+ defenders. That's why their team 3PT% jumps 6 points with him on floor."*

### `hot_take`
A bold, confident opinion stated without supporting evidence. The post asserts a strong claim — often contrarian or provocative — but makes no attempt to argue it with data or structured reasoning.

- *"LeBron is the most overrated player in NBA history and it's not even close. People only think he's the GOAT because of media hype."*
- *"Steph Curry would not survive in the 90s NBA. He'd get destroyed physically and his numbers would drop by 10 points."*

### `reaction`
An immediate emotional response to a specific event — a game result, a big play, a trade, or an injury. Little to no argument is being made. The post is expressing a feeling in the moment.

- *"LETS GOOOOO HE JUST DROPPED 50 I CANT BELIEVE THIS"*
- *"I cannot watch this team anymore. Same mistakes every single game. I'm done."*

---

## Data Collection

**Source:** r/nba (Reddit) — posts and top-level comments collected across game threads, discussion threads, and opinion threads.

**Total examples:** 210 (70 per label)

**Label distribution:**

| Label | Count | Percentage |
|---|---|---|
| analysis | 70 | 33.3% |
| hot_take | 70 | 33.3% |
| reaction | 70 | 33.3% |

**Labeling process:** Each example was read individually and assigned a label using the definitions in `planning.md`. Cases that gave genuine pause were documented separately.

**Train/validation/test split:** 70% / 15% / 15% (handled automatically by the notebook)

### Difficult-to-Label Examples

**Hard case 1:**
> *"Beal's max contract is the single largest mistake in NBA history on a per-win basis. His PER relative to salary ranks dead last among max contract players since 2010."*

Could be `hot_take` (sweeping superlative claim) or `analysis` (cites specific stats). Decided: `analysis` — the stats are specific and verifiable and substantively support the claim, even if the conclusion is overstated. Per the decision rule, verifiable evidence that supports the claim even without the opinion framing tips it to `analysis`.

**Hard case 2:**
> *"I cannot watch this team anymore. Same mistakes every single game. I'm done."*

Could be `hot_take` ("same mistakes every game" is a general claim) or `reaction` (emotional venting). Decided: `reaction` — the emotional register and lack of any structured claim place it firmly in in-the-moment frustration. The generalized language is a feature of frustrated reactions, not genuine pattern analysis.

**Hard case 3:**
> *"Wembanyama is already better than every center in the league right now and he's only 20."*

Could be `analysis` (mentions his age as a contextual data point) or `hot_take` (no supporting evidence). Decided: `hot_take` — a single age reference does not constitute a supported argument. Decorative facts that don't structurally support the claim do not qualify as evidence under the decision rule.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased`

**Training setup:**
- Epochs: 3
- Learning rate: 2e-5
- Batch size: 16 (train), 32 (eval)
- Weight decay: 0.01
- Warmup steps: 50
- Evaluation strategy: per epoch
- Best model selected by validation accuracy

**Hyperparameter decision:** Kept the default learning rate of 2e-5, which is the standard starting point for fine-tuning BERT-family models on small datasets. Increasing it risked overshooting the loss minimum on only 200 examples; decreasing it would have required more epochs to converge.

**Training results:**

| Epoch | Train Loss | Val Loss | Val Accuracy |
|---|---|---|---|
| 1 | 1.127 | 1.113 | 25.8% |
| 2 | 1.108 | 1.085 | 45.2% |
| 3 | 1.067 | 1.021 | 84.5% |

---

## Baseline Description

**Model:** `llama-3.3-70b-versatile` via Groq API (zero-shot, no task-specific training)

**Prompt used:**

```
You are classifying posts from r/nba, the NBA subreddit.
Assign each post to exactly one of the following categories.

analysis: The post makes a structured argument backed by specific, verifiable evidence — statistics, historical comparisons, or tactical observations. The claim is supported, not just stated.
Example: "Jokic's assist-to-turnover ratio this season is 4.1, best ever for a center with this usage rate."

hot_take: A bold, confident opinion stated without supporting evidence. The post asserts a strong claim but does not back it up with data or reasoning.
Example: "LeBron is the most overrated player in NBA history and it's not even close."

reaction: An immediate emotional response to a specific event — a game, a play, a trade. Little to no argument is being made. The post is expressing a feeling in the moment.
Example: "LETS GOOOOO HE JUST DROPPED 50 I CANT BELIEVE THIS"

Respond with ONLY the label name. Do not explain your reasoning. Do not add punctuation.

Valid labels:
analysis
hot_take
reaction
```

**How results were collected:** The prompt was run on the locked test set (32 examples) via the notebook's `classify_with_groq()` function with temperature=0 and a 0.1s delay between requests.

---

## Evaluation Report

### Overall Results

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq LLaMA-3.3-70b) | 100.0% |
| Fine-tuned DistilBERT | 59.4% |
| Fine-tuning regression | -40.6% |

### Per-Class Metrics

**Fine-tuned DistilBERT:**

| Label | Precision | Recall | F1 |
|---|---|---|---|
| analysis | — | — | — |
| hot_take | — | — | — |
| reaction | — | — | — |

*(Fill in from the classification_report output in Section 4)*

### Confusion Matrix (Fine-Tuned Model — Test Set)

|  | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 9 | 1 | 0 |
| **True: hot_take** | 1 | 10 | 0 |
| **True: reaction** | 1 | 10 | 0 |

### Analysis of Wrong Predictions

**Which labels are being confused?**
The confusion matrix reveals one dominant failure: `reaction` is being predicted as `hot_take` 10 out of 11 times. The model predicted `reaction` zero times across the entire test set. The `analysis` ↔ `hot_take` boundary was learned reasonably well (1 error each direction), but the `reaction` class was entirely collapsed into `hot_take`.

**Why is that boundary hard?**
Both `hot_take` and `reaction` posts tend to be short, punchy, and declarative. DistilBERT appears to have latched onto surface-level length and tone as the dominant signal, rather than the presence or absence of an event-specific emotional context. A post like "I cannot watch this team anymore" and "LeBron is the most overrated player ever" look structurally similar to a small model — both are short, opinionated, and lack evidence.

**Is this a labeling problem or a data problem?**
The labeling was consistent — `reaction` examples were genuinely emotional and event-specific, while `hot_take` examples were general claims. The issue is that 70 examples may not be enough for DistilBERT to learn the subtler contextual signal that distinguishes in-the-moment venting from a general opinion. The boundary requires understanding discourse context, not just surface text features.

**What would need to change to fix it?**
More diverse `reaction` examples that vary in structure (not all caps/exclamation points), and potentially a third signal column capturing whether the post references a specific event. Alternatively, increasing training examples to 150+ per class and running 5 epochs may give the model enough signal to learn the distinction.

**3 Specific Wrong Predictions:**

**Wrong prediction #1:**
> *"I cannot watch this team anymore. Same mistakes every single game. I'm done."*
> True: `reaction` | Predicted: `hot_take`
> This post reads as in-the-moment frustration after a bad game, but the phrase "same mistakes every single game" generalizes across time in a way that pattern-matches to `hot_take` language. The model missed the emotional register and venting tone.

**Wrong prediction #2:**
> *"Why do I keep watching this team? They do this to me every season."*
> True: `reaction` | Predicted: `hot_take`
> The rhetorical question structure and the seasonal reference pulled the model toward `hot_take`. A human reader understands this is a fan venting after a loss — the model saw a general claim about the team.

**Wrong prediction #3:**
> *"Team is cooked. See you all next season I guess."*
> True: `reaction` | Predicted: `hot_take`
> Short, declarative, and dismissive — the model predicted `hot_take` because the structure matches a bold general claim. But the "see you all next season" phrasing is clearly tied to a specific elimination moment, not a general opinion.

### Sample Classifications

| Post (truncated) | True Label | Predicted | Confidence |
|---|---|---|---|
| "Jokic's assist-to-turnover ratio this season is 4.1..." | analysis | analysis | — |
| "LeBron is the most overrated player in NBA history..." | hot_take | hot_take | — |
| "LETS GOOOOO HE JUST DROPPED 50..." | reaction | hot_take | — |
| "The Celtics switch everything on defense, which works because..." | analysis | analysis | — |
| "I cannot watch this team anymore..." | reaction | hot_take | — |

*(Fill in confidence scores from the ft_probs output in Section 4)*

**Correct prediction explained:** The model correctly predicted `analysis` for stat-backed posts like the Jokic assist-to-turnover example because these posts contain numeric evidence and comparative language ("best ever for a center") that DistilBERT learned to associate with the `analysis` class.

---

## Reflection: What the Model Learned vs. What I Intended

The model learned to distinguish `analysis` from `hot_take` reasonably well — it picked up on the presence of numbers, comparisons, and structured reasoning as signals for `analysis`, and short declarative sentences without evidence as signals for `hot_take`. That matches the intent.

What the model failed to capture was the distinction between `hot_take` and `reaction`. The intended signal for `reaction` was emotional register and event-specificity — the post only makes sense because something just happened. DistilBERT doesn't have access to temporal context or community norms, so it fell back on surface features. Both `hot_take` and `reaction` posts are short and opinionated, and with only 70 examples of each, the model didn't develop a reliable boundary.

The deeper issue is that `reaction` is a discourse-contextual label — it depends on knowing that a game just happened, which a text-only model without temporal metadata cannot infer. The label definition was sound, but the task may require additional features beyond raw post text to be learnable at this data scale.

---

## Spec Reflection

**One way the spec helped:** The requirement to write explicit decision rules for hard edge cases before annotating forced a sharper label definition early. The `hot_take` vs. `analysis` decision rule — "verifiable evidence that would support the claim even if you removed the opinion framing" — was the most useful single sentence in the whole project. It resolved most ambiguous cases instantly during annotation.

**One way implementation diverged:** The spec assumes the fine-tuned model will outperform the zero-shot baseline, framing the baseline as "what you're trying to beat." In this project the baseline scored 100% and the fine-tuned model scored 59.4% — a regression. This happened because the dataset, while well-labeled, contains archetypal examples that a large zero-shot LLM handles easily, while DistilBERT couldn't learn the subtler `reaction` boundary from 70 examples. The spec's guidance on investigating regressions was useful here — it confirmed this was a data scale and label-learnability issue rather than a pipeline bug.

---

## AI Usage

**Instance 1 — Label stress-testing:** Before finalizing the label taxonomy, Claude was asked to generate 8–10 posts that sit at the boundary between `hot_take` and `analysis`. Several generated examples were genuinely difficult to classify, which confirmed the decision rule needed to be explicit. The rule — "verifiable evidence that would support the claim even without the opinion framing" — was refined based on this exercise.

**Instance 2 — Annotation assistance:** Claude was used to pre-label a batch of examples by providing the full label definitions from `planning.md` and a set of unlabeled posts. Every pre-assigned label was reviewed and corrected before being included in the final CSV. Several `reaction` examples that were pre-labeled as `hot_take` were corrected during review, which reinforced that the `reaction` boundary was the hardest one to apply consistently.

---

## Repository Structure

```
ai201-project3-takemeter/
├── planning.md               # Design decisions, label definitions, edge cases
├── dataset.csv               # 210 labeled examples (70 per label)
├── evaluation_results.json   # Accuracy metrics for both models
├── confusion_matrix.png      # Confusion matrix for fine-tuned model
└── README.md                 # This file
```
