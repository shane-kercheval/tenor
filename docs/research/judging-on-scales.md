# Judging a response on attributes of style

Test this idea before adopting it. If it passes, add it beside the pass or fail verdict and the preference list, not in place of them.

- **A rating made without reading the persona** works only on attributes whose right point holds across requests and whose scale describes the text itself: surface formality, warmth, bluntness, and figurative language. Tenor computes the gap to the person's position in code. Code counts format and sentence length.
- **Breadth, support per point, level, options, and background** need a judgment made against the persona and the request, because their right amount depends on what was asked. For these, a narrow judge returns a category: too little, about right, or too much. That form keeps Shane's decision that a verdict on a dimension is pass or fail with a category and no numeric score.
- **The first test** is the 108-call test of a breadth judge in section 2.

The published evidence predicts three things:

- Judging in one call per attribute will hold up better than judging attributes together in one call.
- Comparing two texts may track an attribute better than rating each text on a scale. The evidence for that comes from the intensity of emotion and the sentiment of short phrases, not from style attributes of whole responses.
- Attributes of style are where model judges and people agree least.

The design's open problem, which faults make the person reject a response, does not go away. It becomes the question of how far from the person's position a response can be before the person rejects it. Truth, the dash check, and the rules that fit no scale stay where the design puts them now.

I am fairly confident in two recommendations: test first, and use one call per attribute. I am not confident that judging attributes will separate the variants in a way that matters to Shane, because nothing measured so far shows that.

This file answers the evals questions on Shane's proposal of 2026-12-07: describe a persona as a position on each of a set of style attributes, have judges rate where each response sits on the same attributes, and measure the distance. The personas expert answers the questions on which attributes exist, in `docs/research/style-scales.md`.

## How claims are marked

- I did not read any source page myself in this work. Research agents working for me read each paper through a web tool. The tool returns the page's own text up to a length limit and a model-written summary of the rest.
- **Agent, verbatim** means an agent read the passage cited in the paper's own text.
- **Agent, summary** means the agent saw that part of the paper only through the model-written summary. Treat those figures as leads.
- **Summary page** means the source itself is a secondary page, such as Wikipedia.
- **Memory** means I state it from memory and read no source for it in this work.
- **(computed)** marks a number I calculated in Python. **(inference)** marks my own reasoning.
- **Spike** refers to the trial run of the design on 2026-12-07, described in [`docs/decisions.md`](../decisions.md) under "Before anything is built, a spike runs the design end to end with realistic files, and agents act as the judges". The spike's figures here are counts from its public findings. **Every agreement count from the spike is with a stand-in reviewer agent, not with Shane.**

## Terms

- **Attribute:** one scale on which a text can sit, such as how much background it gives, from "assumes the person has the context" to "explains from the start". Shane calls this an attribute.
- **Group:** a set of related attributes, such as amount or tone. Shane calls this a dimension.
- **Dimension:** one of the six kinds of fault in the design: exactness of words, directness, padding, what is left to the person to work out, depth, and how claims are marked.
- **Position:** the point on an attribute where the persona says the person wants text to sit.
- **Rating:** the point where a judge says a response sits.
- **Gap:** the rating minus the position. Its sign says whether the response has more or less of the attribute than the person wants.
- **Two-sided attribute:** an attribute on which text can be wrong in either direction, such as background, where a text can give too little or too much. The person's position is somewhere inside the scale.
- **One-sided attribute:** an attribute on which one end is always better for this person, such as the vagueness of words. A rating on it measures the same thing as a count of faults.

The distinction matters throughout: Shane's proposal adds something the design lacks only for two-sided attributes. On one-sided attributes, the design already lists faults and reports faults per 1,000 words.

## 1. How the judge should report

**Recommendation.** Which form fits depends on whether the attribute's right point depends on the request.

- **Surface formality, warmth, bluntness, and figurative language.** The person's position on these holds across requests. The judge rates where a response sits without reading the persona, and Tenor computes the gap in code. Before relying on a rating, test it on rewritten texts as section 2 describes.
- **Breadth, support per point, level, options, and background.** The right amount depends on the request and on what the person already knows. A rating made without the persona cannot be compared with a fixed position on these. A narrow judge reads the persona and the request and returns too little, about right, or too much.
- **Format and sentence length.** Code counts them.

JudgeProfile makes the same split, between how a judge perceives attributes and how much weight it gives each one ([arXiv 2609.36705](https://arxiv.org/abs/2609.36705), abstract and §2.2; agent, verbatim).

| Form | What the judge receives | Evidence on agreement | What I expect for style attributes |
|---|---|---|---|
| A rating on described points, then the gap computed in code | The response, the task, and the attribute's definition with a sentence for each point. No persona. | Moderate. Described points help a great deal, and the number of points matters little. People agree poorly on style attributes. | It works for coarse distinctions, such as three to five points. The rating is the same for every persona, so it is computed once per response. |
| The judge answers relative to the persona's position | The persona, with its positions, and the response | No study tests a model judge in this form. The nearest work does not validate the judge's answers. | It answers the person's question directly. Its errors cannot be traced to their cause, and "about right" is likely to absorb most answers. |
| The judge compares two responses on one attribute | Two responses to the same task and the attribute's definition. No persona. | Better than ratings for the intensity of emotion and the sentiment of short phrases, in model judges and in people. Untested on style attributes of whole responses. It has position bias, so each pair needs both orders. | It is the best way to detect a difference between two variants on one attribute. It does not say whether either response is where the person wants it. |

### A rating on described points

- **Describing each point matters more than the number of points.**
  - Bagdon et al. had GPT-3.5 rate the intensity of an emotion in short texts. Across rating designs, the Pearson correlation with human labels ranged from 0.149 for a bare scale from 0 to 1, to 0.624 for a scale from 0 to 10 with each point described ([arXiv 2403.17612](https://arxiv.org/abs/2403.17612), Table 3; agent, verbatim).
  - Hu et al. found that "the less detailed the description is, the more similar the evaluations for different aspects are" ([arXiv 2402.12055](https://arxiv.org/abs/2402.12055), §5.3; agent, verbatim).
- **The number of points matters little.**
  - Six model judges against 12 annotators on 150 items: pooled agreement between people and judges (ICC) was 0.853 on a scale from 0 to 5, 0.805 from 0 to 10, and 0.840 from 0 to 100. The best scale changed from one benchmark to another ([arXiv 2601.03444](https://arxiv.org/abs/2601.03444), Table 2 and Table 4a; agent, verbatim).
  - Stureborg et al. found 1 to 10 best for GPT-4, with an average Kendall's τ of 0.428, against 0.383 for 1 to 100 and 0.339 for 1 to 5 stars ([arXiv 2405.01724](https://arxiv.org/abs/2405.01724), Table 2; agent, verbatim).
- **A judge agrees with itself only moderately.**
  - GPT-4's agreement between samples on the same summaries was Krippendorff's α 0.587, against 0.659 between human annotators (Stureborg et al., Table 4; agent, verbatim).
  - Across three runs, three open judges reached α 0.265 to 0.788 depending on task. On SummEval, two of them had "very low self-reliability on Fluency", the most style-like of its four criteria ([Rating Roulette](https://arxiv.org/abs/2510.27106), Table 1 and §4; agent, verbatim).
  - In an audit of 12 judges scoring 2,377 essays, averaging two calls made scores stable, but the correlation with human scores stayed at 0.47 to 0.56. The authors' summary: "Averaging repeated calls makes a judge's score stable but not more accurate" ([arXiv 2608.29517](https://arxiv.org/abs/2608.29517), abstract and Notes; agent, verbatim).
- **People agree poorly on style attributes, which caps what any judge can show.** In HelpSteer2, annotators rated responses from 0 to 4 on five attributes. After the authors' post-processing, agreement between annotators was a quadratic-weighted Cohen's κ of:
  - 0.548 on verbosity;
  - 0.427 on complexity;
  - 0.428 on coherence;
  - 0.791 on helpfulness and 0.793 on correctness.

  ([arXiv 2406.08673](https://arxiv.org/abs/2406.08673), Table 1; agent, verbatim.) When Kiritchenko and Mohammad asked the same annotators to rate 180 terms again, "For 37% of these instances, the annotations for the same term by the same worker were different" ([arXiv 1712.01765](https://arxiv.org/abs/1712.01765), §3.2; agent, verbatim).
- **Model judges of style strength in rewritten text:** the best judge's Spearman correlation with human ratings was 0.574 (InstructGPT), and two open models scored 0.178 and 0.307 ([arXiv 2308.13577](https://arxiv.org/abs/2308.13577), Table 1; agent, verbatim).

**What this form gives Tenor (inference).**

- The rating does not depend on the persona. So it is computed once per response and serves every persona. Changing a persona's positions needs no new judge calls. It can also be tested without the person (section 2).
- The cost is that a fixed position produces false gaps on any attribute whose right amount depends on the request. Background and level of detail are such attributes. A one-line question needs less background than a design review. So these attributes need a judgment made against the persona and the request, as the recommendation above says.

### The judge answers relative to the person's position

- **No study I found tests a model judge in this form.**
  - The nearest is PrefDisco. Its judge, GPT-4.1, scores each response against a value the persona states, such as "high technical jargon", and weights the scores by the persona's stated importances.
  - Its human validation covers only which attributes are relevant to a question (Fleiss' κ 0.463). It does not validate the judge's scores ([arXiv 2510.00177](https://arxiv.org/abs/2510.00177), §2.2, §2.3, and Appendix B; agent, verbatim).
- **Consumer research uses this form with people.** A "just about right" scale asks whether a product has "Much too little" to "Much too much" of an attribute, on five points ([Wikipedia](https://en.wikipedia.org/wiki/Just-About-Right_scale); summary page).
  - Its known weakness is that it measures "attribute intensity and acceptability simultaneously" (Wikipedia; summary page). A consultancy guide adds that the groups who answer "too much" or "too little" are not randomly assigned. It also says "A dramatic drop may depend on very few respondents" ([Umbrex](https://umbrex.com/?p=402742); summary page).
  - I could not read the study it cites, which compares this scale with asking for the ideal separately (Li, Hayes, and Ziegler 2014, Food Quality and Preference 37: 71 to 78). The page that hosts it returned a browser check.
- **A judge applies attributes more widely than people do.**
  - In one study, people marked about 20% of a user's attributes as relevant to a response, and model judges marked 40% to 60% ([arXiv 2606.06614](https://arxiv.org/abs/2606.06614), §5.2; agent, verbatim).
  - A judge given the persona's positions will likely apply a position to requests where the person would not (inference).

**What I expect (inference).**

- A wrong answer in this form has two possible causes, and a test cannot tell which one it was: the judge misread the text, or it misjudged what the person wants.
- "About right" is where a lenient judge settles. In the spike, the overall judge rated 164 faults minor, 6 major, and 1 critical across 54 runs.
- The form is not new to the design. [`docs/decisions.md`](../decisions.md) already gives a failing depth verdict the category "too much detail" or "too little", under "A judge's verdict on a dimension is pass or fail, with a category as evidence and no numeric score". That category is this form, on three points.

### The judge compares two responses on one attribute

All of the evidence in this subsection except JudgeProfile's comes from the intensity of emotion, the sentiment of short phrases, and the quality of summaries. None of it comes from style attributes of whole responses, so it may not carry over to them (inference).

- **For the intensity of emotion, comparisons beat ratings in model judges.**
  - In Bagdon et al., GPT-3.5 labeled how intensely short texts express an emotion. Its labels reached a Pearson correlation with human labels of 0.768 when it compared two texts, and 0.781 when it chose the most and least intense of four texts. The best rating scale on its own reached 0.624 (Table 3, mean row; agent, verbatim).
  - In Liusie et al., comparing summaries in pairs beat rating them on every SummEval attribute for FlanT5-3B. For example, Spearman correlations were 0.512 against 0.145 for coherence, and 0.325 against 0.039 for fluency ([arXiv 2307.07889](https://arxiv.org/abs/2307.07889), Table 1; agent, verbatim).
  - At the level of whole systems on one dataset, the two tied: 0.882 against 0.885 (Table 2; agent, verbatim). Those judges are small 2023 models.
- **The same holds for people judging the sentiment of words and short phrases.**
  - The split-half reliability of people's judgments was 0.98 when they chose the most and least positive of four terms, against 0.95 when they rated each term. On the 83 positive phrases that contain a negator, it was 0.79 against 0.17.
  - Best-worst scaling reached the rating scale's reliability with 30% of the annotations ([arXiv 1712.01765](https://arxiv.org/abs/1712.01765), §5 and Table 3; agent, verbatim).
- **JudgeProfile compares two responses on each of 87 attributes, one attribute at a time and in both orders.** In a small study, people agreed with the judges' attribute comparisons 92.8% of the time. The paper's counts for that study are inconsistent, and it gives no figure for each attribute (§3.2, Table 1; agent, verbatim).
- **What comparisons cost.**
  - Some judges show heavy position bias: "some set-ups even selecting the first option 80% of the time" (Liusie et al., §5.2; agent, verbatim). So each pair needs both orders.
  - [Model judges of writing style, and their agreement with one person](judges-and-agreement.md), section 2.4, adds two costs. Pairwise judges are swayed more by surface features such as length, and they rarely call a tie.

**Fit with Tenor (inference).** Tenor compares variants scenario by scenario. So the question "which of these two responses gives more background?" measures the difference between two variants directly, with no position needed. The persona then says which direction the person wants. With three variants, each scenario needs three pairs, in two orders, for each attribute.

## 2. Showing that a rating is valid before anyone trusts it

**Recommendation.** Build texts that differ in one attribute, and check three things: the judge's answer moves with that attribute, it stays put when only other attributes change, and repeated runs agree. For a judge that reads the persona, also check that its answer changes when the persona's position changes. This needs no reviews. It can show that a judge is broken, and it cannot show that the judge matches the person.

### Evidence for the method

- **Hu et al.** built 18 kinds of change, each meant to lower one aspect, and applied each to 1,000 texts.
  - Four kinds of change were made by rules. GPT-4 made the other 14 from 140 hand-written examples, and annotators checked a sample.
  - They ran two tests. In the direction test, the target aspect's score should drop. In the invariance test, other aspects' scores should not move.
  - The judges failed both. Some changes "almost did not lead to any degradation" of their target. One change meant to affect grammar moved the coherence score by 0.98 and simplicity by 1.00.
  - GPT-4 "exhibits worse performance in the invariance test" than GPT-3.5.
  - Explicit instructions brought "only slight and unstable improvements".
  - ([arXiv 2402.12055](https://arxiv.org/abs/2402.12055), §3.2, §5.1, §5.2, §5.4, §6, and Table 4; agent, verbatim.)
- **Finding Blind Spots** made 1,884 degraded answers in 22 categories, plus 516 answers that should keep their score. On average the judges "failed to identify errors in over 50% of cases" ([arXiv 2406.13439](https://arxiv.org/abs/2406.13439), §1 and Table 1; agent, verbatim). The answers that should keep their score are the controls this test needs.
- **The rewriting step leaks.** In a study of steering models along length, reading difficulty, formality, and lexical diversity, the models also moved attributes they were not asked to change, with a median side effect of 0.718 for Llama-3.3-70B on the paper's measure. The authors found that "mitigating side effects with prompt engineering alone may be challenging" ([arXiv 2505.23816](https://arxiv.org/abs/2505.23816), §4.1 and §4.2; agent, verbatim). So the rewrites have to be checked by measures that need no judge, and that study measured all four attributes by rules (§3.1; agent, verbatim).

### The smallest test

The test is of a narrow breadth judge that reads the persona and the request and returns too little, about right, or too much. Breadth means how many points a response makes, relative to the request.

| Part | What to do | Size |
|---|---|---|
| Base texts | Responses to tasks like the spike's, half replies and half pull request descriptions, written by any agent | 6 |
| Rewrites | For each base text, one clearly shorter version and one clearly fuller version, with everything else kept. Code checks the word count, and a separate agent checks that each rewrite says nothing its base does not. | 12 |
| Personas | Two personas whose positions on breadth differ, such as one who wants only the answer to what was asked and one who wants every related point | 2 |
| Judge calls | The breadth judge on each of the 18 texts under each persona, 3 runs | 108 |

In the spike, a judge call averaged about $0.08 at list price, so the test costs at most about $9 (computed).

These thresholds for passing are my choice (inference), and someone could reasonably set them elsewhere. In each, a text's category is the majority of its three runs.

1. **The category follows the text.** Under each persona, no shorter rewrite gets a fuller category than its base, and no fuller rewrite gets a shorter one. At least 11 of the 12 rewrites move away from their base's category in the intended direction, unless the base was already at that end.
2. **The category follows the persona.** On most of the 18 texts, the two personas get different categories, in the direction their positions predict.
3. **Repeated runs agree.** The three runs give the same category for at least 80% of the pairs of a text and a persona.

At this size, the test can reject a judge that does not work. It uses rewrites that differ more than real variants do, so a judge that passes still has to show differences on real responses (section 7).

A larger test would rate background, formality, and bluntness without the persona: about 720 judge calls on 48 texts. It would validate ratings on attributes where a rating made without the persona cannot be used. Background depends on the request, and Shane's rules say nothing about formality. Run a rating test only for an attribute whose position holds across requests and on which the persona states a preference.

### Deciding that two attributes are one

- **The judge cannot separate them** if, in four versions of each text that cross the two attributes, such as formal or casual crossed with blunt or softened, each rating moves with the other attribute at least half as much as with its own. Tenor should then judge them as one attribute, whatever the persona says, because a gap on either one would be the same measurement counted twice (inference).
- **If the judge separates them, they are two attributes** only when the person's positions on them differ, such as formal and blunt. If the person's positions always move together, one attribute is enough (inference).
- **Do not decide from how two ratings correlate when a judge scores both in one call.** GPT-4 scoring four attributes of summaries in one generation gave two of them a correlation of 0.979, where people's scores for the same pair correlated at 0.315 (Stureborg et al., Figure 4; agent, verbatim).
- **Ratings from separate calls on real responses** show whether two attributes vary together in the responses Tenor sees. If they do, measuring both adds little to a comparison, even if a judge can separate them on rewrites. This is the logic of Campbell and Fiske's multitrait-multimethod matrix from 1959 (memory).

## 3. One call per attribute, per group, or for all

**Recommendation.** Use one call per attribute. One call per group is the worst of the three: a group holds the attributes a judge is most likely to blur together, such as formality and warmth, so it gives the judge the most chance to blur them (inference).

The evidence that ratings made in one call change each other:

- **Two attributes' ratings move together.** In Stureborg et al., GPT-4's scores for consistency and coherence, made in one generation, correlated at 0.979, against 0.315 for people. The paper calls for "the need to correct for such biases if utilizing multi-attribute predictions" (§3.3 and Figure 4; agent, verbatim).
- **Separate calls agreed better with people.** Huynh et al. found that "the majority of comparisons show separate rubrics significantly outperforming the batched rubrics". They also found that batched yes-or-no questions "consistently demonstrated a bias with probability distributions heavily skewed towards 'yes' responses" ([arXiv 2605.06283](https://arxiv.org/abs/2605.06283), §5.1; agent, verbatim).
- **The set of criteria changes each criterion's verdict.** In the rubric interference study, "only one-third of samples receive fully consistent verdicts when evaluated under rubric sets of varying composition". Even Qwen3-32B reached "only 36% sample-level exact match" between judging each criterion alone and judging all together.
  - The same judges agreed with themselves at 0.98 or more across random seeds. So the change comes from which criteria share the call, not from randomness.
  - These were open models of 32 billion parameters or fewer.
  - ([arXiv 2608.14684](https://arxiv.org/abs/2608.14684), abstract and §1; agent, verbatim.)
- **A separate call halved the spillover in essay scoring.** The essay audit reports that "scoring each dimension in a separate call halved it in our test". The median spillover fell from 0.31 to 0.16, a figure the agent saw only in the summary (arXiv 2608.29517, abstract; agent, verbatim for the quote).
- **A creativity study made the same switch.** It first scored 11 metrics in one pass, and switched to one fresh call per text and metric after the scores became highly correlated ([arXiv 2608.23705](https://arxiv.org/abs/2608.23705), Methods; agent, summary).

**Cost (inference).**

- One call per attribute multiplies the calls: 24 attributes at three runs each is 72 calls per response. That is a reason to rate few attributes, not to batch them.
- Ratings that do not read the persona are computed once per response, whatever the number of personas.
- A test that judges the same texts both ways would measure the difference on this judge model instead of carrying it over from older ones.

## 4. From gaps to a comparison of two variants

**Recommendation.** Report each attribute on its own and do not combine attributes into one score. The gaps are measurements beside the verdict. They do not decide pass or fail.

### How a comparison is computed (inference)

1. For each response, average the three runs' ratings on each attribute, and subtract the person's position for that kind of writing to get the gap.
2. For each scenario and attribute, compare the two variants' gaps. The variant whose absolute gap is smaller is closer to the person's position.
3. For each attribute, report three things:
   - how many scenarios each variant was closer in, and how many tied;
   - the median signed gap of each variant, which shows the direction, such as "both give more background than wanted, B by less";
   - an interval from a sign test or a paired bootstrap.
4. Where comparisons replace ratings (section 1), skip the position. Report, for each attribute, how many scenarios each variant had more of it, and say which direction the persona wants.
5. For an attribute judged by category, report how many of each variant's responses got each category. Compare the variants scenario by scenario, counting the scenarios where one variant is "about right" and the other is not. The category cannot rank two responses that are both "too much".

How many scenarios a sign test needs before a split between two variants is unlikely to be chance (two-sided, 5% level, ties dropped) (computed):

| Scenarios | One variant closer in at least |
|---|---|
| 6 | 6 of 6 |
| 18 | 14 of 18 |
| 40 | 27 of 40 |
| 100 | 61 of 100 |

### Why not one combined score

A combined score needs a weight for each attribute. JudgeProfile fitted one weight for each of 87 attributes to reference labels and raised accuracy from 66.48% to 71.97%. With 256 labels, reweighting beat fine-tuning the judge on all four judges tested (abstract, §4.3, and Table 2; agent, verbatim).

PrefDisco and the APM benchmark both combine attribute scores with weights, from the persona's stated importances or a hidden mapping. Neither validates the combined score against people ([arXiv 2510.00177](https://arxiv.org/abs/2510.00177), Eq. 1; [arXiv 2605.21063](https://arxiv.org/abs/2605.21063), Eqs. 1 and 2; agent, verbatim).

A person gives Tenor 20 to 100 reviews, which cannot support weights for more than a few attributes (inference).

### How it relates to the verdicts and the person's reviews

- **The verdict stays as it is.** The overall judge's pass or fail and the computed rule are unchanged. Gaps are a separate measurement, labeled as the judges' measurement, as the decision on labeling results requires.
- **A pass or fail is enough for the verdict, and not enough to check the positions.** A fail does not say which attribute was off. Three different checks are needed:
  - **Whether a rating is valid** needs no person (section 2).
  - **Whether the persona's positions are right** needs the person's own direction on a few attributes for a few responses: "less than you want, about right, or more?" That is the person's answer in the "just about right" form. It fits the decided review form, which allows comments on individual dimensions, as an optional answer beside the required pass or fail.
  - **Whether a gap predicts the person's fail** needs many reviews, as the next table shows.

### What 20 to 100 reviews can show

Suppose 40% of reviewed responses are off the person's position on one attribute. The person fails 50% of those and 15% of the rest. The table gives the difference in fail rates with a 95% interval (Newcombe's method) (computed):

| Reviews | Off position: fails | On position: fails | Difference, with 95% interval |
|---|---|---|---|
| 20 | 4 of 8 | 2 of 12 | 0.33 (-0.07 to 0.64) |
| 50 | 10 of 20 | 4 of 30 | 0.37 (0.11 to 0.58) |
| 100 | 20 of 40 | 9 of 60 | 0.35 (0.16 to 0.51) |

With a weaker effect, 35% against 20%, the interval still includes zero at 100 reviews: -0.02 to 0.33 (computed).

So 50 to 100 reviews can show that being off position on one attribute strongly predicts a fail. They cannot rank 24 attributes, or tell which of several attributes caused a fail. Testing many attributes at once also raises the chance that one shows a difference by chance (inference). This is the "penalty analysis" of consumer research, which relates "too much" and "too little" answers to overall liking, attribute by attribute ([Umbrex](https://umbrex.com/?p=402742); summary page).

## 5. Does this fix what the spike found?

**Answer.** It moves the main problem rather than fixing it, and it might fix one finding. The spike's main problem was that nothing told the judge which faults the person rejects a response for. A position tells the judge what the person wants. It does not say how far from it the person accepts, so the unknown becomes a threshold on the gap. It might fix the finding that pass or fail did not separate the variants, if a judge's ratings prove valid.

| What the spike found (agreement counts are with the stand-in agent, not Shane) | What a graded measure would change |
|---|---|
| The overall judge passed 17 of the 18 responses, and the stand-in failed 12. | Nothing. Ratings produce no verdict, so the verdict's leniency stays. |
| 13 of the 14 stand-in rejections that held up said a statement was false. | Nothing. Truth is one-sided and has no position (section 6). |
| The judges found errors and rated them minor. | The question moves rather than goes away. It becomes how large a gap the person rejects. That question can be measured with direction answers and reviews (section 4), but it is still unanswered. |
| On four of the six dimensions, the dimension judges failed nothing in the planned runs. Across all six, they listed 232 minor faults. | Little. Those faults are on one-sided attributes, such as vague words and padding. A rating on a one-sided attribute is a fault rate, which the design already reports as faults per 1,000 words. A two-sided attribute such as depth would record "too little" as well as "too much", which a list of faults records poorly (inference). |
| Two dimension judges faulted the same sentence 68 times. | Nothing, and the same overlap would appear between attributes. Section 2's test measures it before anyone relies on the ratings. |
| A verdict flipped between runs when one fault's severity changed. | Somewhat less noise. An average of three ratings changes by small steps where a verdict flips (inference). Ratings vary between runs too, for example α 0.587 for GPT-4 (section 1). |
| The persona never says which faults the person rejects. | Nothing. A position says what the person wants, not how far off the person tolerates. |
| Pass or fail did not separate the three variants (6, 6, and 5 passes of 6). The variants with rules wrote more words in all six tasks. | Possibly. A measure can show a difference the verdict hides, as the word count did. With six scenarios, a sign test needs all six to agree, and the word count did (computed). But code counted the words, with no judge. Whether judged attributes show such differences, and whether the person cares about them, is unknown. |

## 6. Truth, exact checks, and rules that fit no scale

- **Truth stays a separate judge with a pass or fail.**
  - Whether a statement agrees with the material is one-sided: no person wants a response to be somewhat false.
  - The design's proposal "Tenor defines one truth judge for every persona, and a response it fails is failed by the judges whatever the overall judge says" in [`docs/decisions.md`](../decisions.md) is unaffected.
  - A rating of how true a response is would add nothing, because one false statement the person acts on is already the failure (inference).
- **Exact checks stay exact checks, and code should measure every attribute that can be counted.**
  - The dash check counts characters.
  - Length in words, sentence length, the share of a response in lists or headings, and reading grade are computed, not rated.
  - The steerability study measured length, reading difficulty, formality, and lexical diversity by rules, because "Rule-based evaluators are deterministic and auditable". Its model judge agreed with those rules on 67% to 84% of pairs ([arXiv 2505.23816](https://arxiv.org/abs/2505.23816), §3.1; agent, verbatim for the quote, summary for the figures).
  - Heylighen and Dewaele's formality score is computed from counts of word classes (memory). So formality can be measured without a judge. Whether that score matches what Shane means by formal is untested.
- **One-sided attributes stay lists of faults.** Exactness, padding, and how claims are marked keep their dimension judges, and their graded form is the fault rate that is already decided.
- **Rules that fit no scale stay as preferences.** The overall judge and the dimension judges read them as they do now, and a rule gets an exact check where one is possible. The personas expert counts how many of Shane's rules this covers.

So a persona under this proposal would have positions on a few two-sided attributes, preferences in sentences for everything else, and exact checks. It would not have positions alone.

## 7. Recommendation: test first

Do not adopt judging on attributes yet, and do not replace the preference list. Run the test in three parts, stopping after any part that fails.

1. **The breadth judge test in section 2.** 108 judge calls on 18 texts, with no reviews needed. It shows, on Tenor's own judge model, whether a narrow judge's category follows the text and the persona, and whether it repeats.
2. **The person's direction answers.** Show Shane 6 to 8 responses, each with a question of the form "Does this response make fewer points than you want, about the right number, or more?" Say what the answers are for: to check whether the judge's categories match his reactions. This is a few minutes of answers in chat, not files to review.
3. **Real responses.** Run the breadth judge on the spike's 18 responses, or a new set with more scenarios. Check whether the categories differ between variants in one direction across scenarios. Six scenarios can show only a difference that holds in all six.

**What would change my mind.**

- **Adopt the category, as evidence beside the verdict, if:**
  - the breadth judge passes every criterion in part 1;
  - Shane's direction answers agree with the judge's category on most responses, such as 6 of 8;
  - part 3 shows a consistent difference between variants.
- **Do not adopt if:**
  - the category does not change when the persona's position changes, which would mean the judge ignores the persona;
  - or Shane's direction answers disagree with the judge's categories on most responses.
- **Replace the preference list with positions only if** positions plus a few sentences reproduce Shane's pass or fail on his reviewed responses about as well as the preference list does. That needs 50 or more reviews, so it cannot be tested soon.

This also affects a decision Shane made. "A judge's verdict on a dimension is pass or fail, with a category as evidence and no numeric score" rests on his view that numeric scores are "inconsistent and uncalibrated". The category form fits that decision as it stands. Ratings on surface formality, warmth, bluntness, or figurative language would be numeric scores, so adopting them would change that decision, and the decision is his.

## Statements in earlier research I would change

- **[Model judges of writing style, and their agreement with one person](judges-and-agreement.md), question 7.** It argues for a pass or fail verdict because "With 20 to 100 reviews, differences of 0.05 between formats cannot be detected". That argument holds for the verdict. It does not hold for measuring where a text sits on an attribute, for two reasons:
  - The difference between formats there is larger. In Bagdon et al., on the intensity of emotion, comparing two texts reached 0.768 and the best rating scale 0.624.
  - It can be measured with rewritten texts instead of reviews.

  I would add a sentence saying the argument applies to the verdict only.
- **[Personas, individual overrides, and how verdicts are formed](personas-and-verdicts.md), section 1.3.** It recommends treating "technicality" as a target on the exactness-of-words scale, and marks that as an inference. Vocabulary level is two-sided, because the right level depends on the recipient. Exactness is one-sided. A judge that must both find inexact words and hit a vocabulary target mixes two kinds of judgment in one verdict. I would keep vocabulary level as its own attribute. Its treatment of depth as a target on the depth dimension agrees with what I recommend here.

## What I could not establish

- **Whether a model judge can answer relative to a stated position.** No study I found tests it against people.
- **Whether a person's stated positions predict which responses that person accepts.** No study I found measures this for writing. The personas expert covers the evidence on learning styles.
- **Per-attribute agreement between a judge and one person.** HelpSteer2 and the other studies use crowd or panel labels, and JudgeProfile reports only an aggregate.
- **The consumer-research literature on "just about right" scales,** beyond Wikipedia and a consultancy guide. Li, Hayes, and Ziegler 2014, and a conference paper on penalty analysis, could not be read.
- **Whether these results transfer to the judge model Tenor uses.** Most of the studies used 2023 to 2025 models, several of them small open models.
- **The exact cost of the test.** I gave call counts and an upper bound from the spike's average.
- **Several figures that the agents saw only in a model-written summary of a paper.** These are marked "summary" above.

## Sources

None of these was read by me. "Agent, verbatim" means a research agent read the cited passages in the paper's own text. "Agent, partly summary" means some cited figures came from the model-written summary, as marked in the text.

| Source | What it was used for | Read |
|---|---|---|
| Stureborg et al., [Large Language Models are Inconsistent and Biased Evaluators](https://arxiv.org/abs/2405.01724) | Ratings in one call, scale length, agreement between samples | Agent, verbatim to §4; partly summary |
| Yu et al., [Mitigating Rubric Interference in LLM Judges via On-Policy Self-Distillation](https://arxiv.org/abs/2608.14684) | Criteria in one call changing each other's verdicts | Agent, verbatim to §5.3 |
| Tutone et al., [The Limits of Automatic Evaluation of Creativity in Large Language Models](https://arxiv.org/abs/2608.23705) | Switch from one call for all metrics to one per metric | Agent, summary for the method |
| Sunkavalli, [LLM Judges as Raters: A Pre-Registered Audit](https://arxiv.org/abs/2608.29517) | Spillover between ratings, stability against accuracy | Agent, verbatim to §4.3; partly summary |
| Huynh et al., [Quantifying the Statistical Effect of Rubric Modifications on Human-Autorater Agreement](https://arxiv.org/abs/2605.06283) | Separate calls against batched calls | Agent, verbatim for most of the body |
| Hu et al., [Are LLM-based Evaluators Confusing NLG Quality Criteria?](https://arxiv.org/abs/2402.12055) | Changes aimed at one aspect, invariance test | Agent, verbatim for the body |
| Chang et al., [A Course Correction in Steerability Evaluation](https://arxiv.org/abs/2505.23816) | Rewrites move untargeted attributes, attributes measured by rules | Agent, verbatim to §5; partly summary |
| [Finding Blind Spots in Evaluator LLMs with Interpretable Checklists](https://arxiv.org/abs/2406.13439) | Degraded answers and controls | Agent, verbatim to §6 |
| Bagdon et al., [You are an expert annotator](https://arxiv.org/abs/2403.17612) | Ratings, comparisons, and best-worst scaling by a model | Agent, verbatim to §4.2.2 |
| Liusie et al., [LLM Comparative Assessment](https://arxiv.org/abs/2307.07889) | Comparisons against ratings for each attribute, position bias | Agent, verbatim to §5.2; partly summary |
| Kiritchenko and Mohammad, [Best-Worst Scaling More Reliable than Rating Scales](https://arxiv.org/abs/1712.01765) | Reliability for people, same-person retest | Agent, verbatim, full text |
| [Grading Scale Impact on LLM-as-a-Judge](https://arxiv.org/abs/2601.03444) | Number of scale points | Agent, verbatim to §5.2 |
| [Rating Roulette](https://arxiv.org/abs/2510.27106) | Agreement between runs | Agent, verbatim to §5.2 |
| [HelpSteer2](https://arxiv.org/abs/2406.08673) | People's agreement on verbosity and complexity | Agent, verbatim for Table 1 |
| [Text Style Transfer Evaluation Using Large Language Models](https://arxiv.org/abs/2308.13577) | Judges of style strength against people | Agent, verbatim to §6.1 |
| [JudgeProfile](https://arxiv.org/abs/2609.36705) | Perceiving attributes apart from weighting them, comparisons on each attribute | Agent, about half verbatim |
| [PrefDisco: Personalized Reasoning](https://arxiv.org/abs/2510.00177) | A judge scoring against a persona's stated values | Agent, about half verbatim |
| [Re-Centering Humans in LLM Personalization](https://arxiv.org/abs/2606.06614) | Judges marking attributes relevant more often than people | Agent, about 60% verbatim |
| [APM: Evaluating Style Personalization in LLMs](https://arxiv.org/abs/2605.21063) | Ten bipolar style principles scored from 1 to 10 | Agent, about 70% verbatim |
| [Just-About-Right scale](https://en.wikipedia.org/wiki/Just-About-Right_scale), Wikipedia | The five points and the main criticism | Summary page |
| [Just-About-Right (JAR) Penalty Analysis](https://umbrex.com/?p=402742), Umbrex | Penalty analysis and its limits | Summary page, read in full by an agent |
| Campbell and Fiske 1959, the multitrait-multimethod matrix; Krippendorff's thresholds for α; Heylighen and Dewaele's formality score | Method references | Memory |
