# TakeMeter — Planning Document
## AI201 · Project 3

---

## Community

**Community:** r/nba (Reddit)

**Why I chose it:** r/nba is one of the most active sports communities on Reddit, with hundreds of posts and thousands of comments daily. The discourse is naturally varied — the same game can produce a stat-backed tactical breakdown, a bold unsupported opinion, and a pure emotional outburst, sometimes in the same thread. This range makes it an ideal fit for a classification task: the labels are grounded in how people actually talk, not in an artificial distinction I imposed on the data.

**Why it works for classification:** The distinction between analysis, hot takes, and reactions is one that r/nba regulars themselves recognize and debate. Users frequently call each other out for "hot takes" vs. "actual analysis," which means the boundary is meaningful to the community, not just to me.

---

## Labels

**Number of labels:** 3

### `analysis` (label 0)
A post that makes a structured argument backed by specific, verifiable evidence — statistics, historical comparisons, tactical observations, or game film references. The claim is supported, not just stated. Even if the conclusion is wrong, the reasoning is grounded.

- **Example 1:** "Wembanyama is already a top-5 defender in the league. He's averaging 3.6 blocks per game, can guard 1 through 5, and his defensive rating is elite for a rookie. The last time we saw this kind of defensive versatility this early was KD in his prime."
- **Example 2:** "The Thunder's offensive system is built around catch-and-shoot spacing. When Gilgeous-Alexander drives, he's drawing 2+ defenders on 73% of his pick-and-roll possessions this season — that's why their three-point percentage as a team jumps 6 points when he's on the floor."

### `hot_take` (label 1)
A bold, confident opinion stated without supporting evidence. The post asserts a strong claim — often contrarian or provocative — but does not back it up with data or structured reasoning. The framing is declarative. The claim might even be correct, but the post makes no attempt to argue it.

- **Example 1:** "LeBron is the most overrated player in NBA history and it's not even close. People only think he's the GOAT because of media hype."
- **Example 2:** "Steph Curry would not survive in the 90s NBA. He'd get destroyed physically and his shooting numbers would drop by 10 points."

### `reaction` (label 2)
An immediate emotional response to a specific event — a game result, a big play, a trade, an injury. Little to no argument or claim is being made. The post is expressing a feeling in the moment: excitement, frustration, disbelief, or celebration. Context-dependent and time-stamped in nature.

- **Example 1:** "LETS GOOOOO HE JUST DROPPED 50 I CANT BELIEVE THIS 😭😭😭"
- **Example 2:** "I cannot watch this team anymore. Same mistakes every single game. I'm done."

---

## Hard Edge Cases

**Hardest anticipated boundary:** `hot_take` vs. `analysis`

Some posts cite one stat but frame it in a heavily opinionated, accusatory way. The evidence feels cherry-picked rather than genuinely reasoned.

**Decision rule:** If the post provides at least one specific, verifiable piece of evidence (a stat, a game reference, a historical comparison) that would support the claim even if you removed the opinion framing, label it `analysis`. If the evidence is vague, cherry-picked, or decorative — just enough to sound credible but not genuinely supporting the argument — label it `hot_take`.

**Example ambiguous post:** "LeBron is overrated — his playoff win rate against top-seeded opponents is below .500."
- The stat is specific and verifiable → `analysis` by the decision rule, even though the framing is accusatory.

**Second hard boundary:** `hot_take` vs. `reaction`

A frustrated post after a loss might include a sweeping claim ("this team is terrible") with no argument. That's a `reaction` if it's emotionally driven and event-specific. It becomes a `hot_take` if the claim is stated as a general truth about a player or team, detached from a single moment.

**Decision rule:** If the post only makes sense because something just happened (a game, a trade, a play), it's `reaction`. If the claim could have been posted any day of the week, it's `hot_take`.

---

## Documented Hard Cases

These are 3 specific examples encountered during annotation that genuinely sat at the boundary between two labels, and what was decided.

**Hard case 1:**
> *"Beal's max contract is the single largest mistake in NBA history on a per-win basis. His PER relative to salary ranks dead last among max contract players since 2010."*

**Why it's hard:** The post cites two specific stats (PER relative to salary, ranking among max contracts since 2010), which points toward `analysis`. But the framing — "single largest mistake in NBA history" — is a sweeping, unqualified superlative that goes well beyond what the stats actually prove. The numbers are real but cherry-picked to support a predetermined verdict rather than to build a genuine argument.

**Decision:** `analysis` — the stats are specific and verifiable and do substantively support the claim, even if the conclusion is overstated. Per the decision rule, verifiable evidence that would support the claim even without the opinion framing tips it to `analysis`.

---

**Hard case 2:**
> *"I cannot watch this team anymore. Same mistakes every single game. I'm done."*

**Why it's hard:** "Same mistakes every single game" reads like a general claim about the team's pattern of play, which could qualify as a `hot_take`. But the post has no specific argument — it's pure frustration venting. The phrase "I'm done" signals this is tied to a specific moment (a bad game just happened), not a reasoned position someone would write on a random Tuesday.

**Decision:** `reaction` — the emotional register and lack of any structured claim place it firmly in in-the-moment venting. The generalized language ("every single game") is a feature of frustrated reactions, not genuine analysis of a pattern.

---

**Hard case 3:**
> *"Wembanyama is already better than every center in the league right now and he's only 20."*

**Why it's hard:** The mention of his age ("only 20") could be read as evidence — a contextual data point supporting the claim. This is exactly the kind of surface-level stat that makes a post feel like `analysis` when it's actually not. There are no defensive ratings, comparison stats, or structured reasoning — just a bold assertion with one decorative fact attached.

**Decision:** `hot_take` — a single age reference does not constitute a supported argument. The claim is stated as a conclusion with no reasoning chain. Decorative facts that don't structurally support the claim do not qualify as evidence under the decision rule.

---

## Data Collection Plan

**Source:** Reddit — r/nba  
**Method:** Manual copy-paste from posts and top-level comments into a CSV spreadsheet  
**Target:** At least 200 examples total, aiming for ~70 per label (~33% each)

**Collection strategy:**
- Browse r/nba post titles and top comments across game threads, discussion threads, and trade/news threads
- Game threads tend to produce `reaction` examples
- Discussion and "unpopular opinion" threads produce `hot_take` examples
- Film review, stat posts, and "breakdown" threads produce `analysis` examples

**If a label is underrepresented after 150 examples:** Actively seek out thread types known to produce that label (e.g., search "r/nba unpopular opinion" for more hot takes, or "r/nba film breakdown" for more analysis).

**CSV format:**
```
text, label, notes
"post text here", analysis, ""
"post text here", hot_take, "borderline — almost reaction"
```

---

## Evaluation Metrics

**Primary metric:** Per-class F1 score (not just overall accuracy)

**Why F1 and not just accuracy:** If one label dominates the dataset, a model that always predicts the majority class can achieve high accuracy while being useless. F1 penalizes this by combining precision and recall per class. For a 3-class problem with real-world imbalance risk, macro-averaged F1 tells me whether the model is actually learning all three distinctions.

**Additional metrics:**
- Confusion matrix: to see which labels the model confuses most often
- Per-class precision and recall: to understand whether errors are false positives or false negatives per label

**Definition of success:** A fine-tuned DistilBERT model that achieves at least **70% macro F1** on the test set, and meaningfully outperforms the zero-shot Groq baseline (by at least 10 percentage points in accuracy). If the baseline already achieves 70%+, the bar for fine-tuning is to match or exceed it while also being faster and cheaper to run.

---

## AI Tool Plan

### Label stress-testing
Before annotating 200 examples, I will give my label definitions and decision rules to an AI tool and ask it to generate 8–10 posts that sit at the boundary between `hot_take` and `analysis`, and between `hot_take` and `reaction`. If I cannot cleanly classify the generated examples using my decision rules, I will tighten the definitions before proceeding.

### Annotation assistance
I will use an LLM to pre-label a batch of ~50 examples by providing it my full label definitions and asking it to assign one label per post. I will then review and correct every pre-labeled example before it goes into my CSV. I will track which examples were pre-labeled in a `notes` column in the CSV. This will be disclosed in my README AI usage section.

### Failure analysis
After training, I will paste my list of wrong predictions into an AI tool and ask it to identify patterns — e.g., "do the misclassified hot_takes share any linguistic features?" I will then verify those patterns myself by reading the examples, not just accepting the AI's characterization.
