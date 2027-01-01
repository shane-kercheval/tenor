# Model judges of writing style, and their agreement with one person

Off-the-shelf model judges agree poorly with people about writing quality and style, and people agree only moderately with each other. A judge can be measured against one person from 50 to 100 of that person's reviews, but only to within about plus or minus 0.1 on overall agreement, and much less precisely on how many of the person's failures the judge catches. Tenor's first judges should therefore be simple enough to validate with that few reviews: one rubric judge per scale returning pass or fail with quoted evidence, a phrase tagger that returns quotes rather than positions, and exact checks for anything countable. Persona judges and multi-family panels should wait until measurements show they help.

This document answers the research questions in Shane's original brief, since removed from the repository (the brief), about model judges and about measuring their agreement with a person. It checks the brief's research claims, summarizes work from 2025 and 2026, answers the brief's open questions 5, 6, 7, 8, 10, and 11, compares the findings with sections 6 to 8 of the [Eval Platform specification](https://github.com/shane-kercheval/eval-platform/blob/be8a1e4/docs/SPEC.md) (the spec: `docs/SPEC.md` in Shane's `eval-platform` repository, which is private, at commit `be8a1e4` on branch `spec/initial`), assesses TypeSafe's Jev as a second kind of judge (section 5), and recommends what to build first. The research was done on 2026-12-06.

## How claims are marked

- Each claim about a paper names where it was read: a section or table in the paper's body, the abstract only, or a search summary. "Not verified" means nobody read a source for it.
- I read five papers myself: the four the brief cites and JudgmentBench. Six research agents working for me read the other sources in full text, and I searched the downloaded text for most of the figures this document cites and found them as quoted, with one exception described in [Method](#method). [Sources](#sources) says, for each source, who read it and whether I re-found its figures.
- **(computed)** marks a number I calculated or simulated. The scripts are described in [Method](#method).
- **(inference)** marks my own reasoning from the sourced facts.
- Section 5 also says whether each source is TypeSafe's own, a partner that sells Jev, or independent; its introduction defines the three.

None of the studies below measures one expert reader judging business or technical writing. Every result is a transfer from a nearby setting: crowd or expert panels, creative writing, translation, question answering, or summaries. Treat each as a prior for Tenor to test, not as a measured property of Tenor's judges.

## Summary

1. **The brief's claims.** Four of the five hold. The "0.908 against 0.150" figure is real but describes something else: practicing attorneys' pairwise judgments recovered a constructed quality order better than their rubric scores did. With a model as judge, the figures were 0.375 against 0.200. The fifth claim, that a judge may favor its own family's style, now has sources, though none tests writing style.
2. **Agreement with people is low, and depends on which people.** Zero-shot judges were at or near chance on expert-labelled writing quality. One judge correlated 0.55 with experts and 0.04 with crowd workers on the same summaries. Expert writers agreed with each other at a Kendall's W of 0.505.
3. **Matching one person.** One study tested one person's own labels. Examples of the person's labels added 1 to 3 points, stopped helping after 4 examples, and did not beat predicting the person's most frequent label. The person's stated reason for each label helped more than more labels.
4. **Persona judges.** No study validates a judge told to read as a product manager or an executive against real people in that role. An expert persona moved a judge about 4 points toward real experts' verdicts and away from lay users'.
5. **Rubric or pairwise.** A pairwise judge agrees with people better when two responses differ in overall quality. A wordier, more confident, or adversarial response sways it far more: wordiness flipped 35% of pairwise verdicts and 9% of single-response scores.
6. **Length and padding.** Judges reject obvious padding, such as repeated text, but split on elaboration that adds no content. No prompt instruction reliably removed the bias across models.
7. **Own-family preference and panels.** Judges favor their own model, and most favor their own family, by amounts that vary tenfold across tasks. Panels from different families reduce that preference, but in two 2026 studies a panel did not reliably agree with human labels better than its best single judge, because judges' errors are correlated even across providers.
8. **Phrase tagging.** Model-marked spans overlap human-marked spans at character-level F1 of about 0.1 to 0.35 when the fault type must match, and about 0.45 when it need not. In the one study that measured both the same way, people agreed with each other at 0.43 and models agreed with people at 0.16 to 0.18. A model asked for character offsets gets them wrong. Asking for the quoted text and finding it in code works.
9. **Few reviews.** At 50 reviews with 80% observed agreement, the 95% interval is 0.67 to 0.89 (computed). When the person fails 30% of responses, the rate at which the judge catches those failures rests on about 15 responses and spans 0.42 to 0.85.
10. **The spec.** The research supports its blind random audit, its two conditional rates, its labelled sets, and its binary verdicts. It contradicts the reason the spec gives for oversampling responses the judge failed, and the spec assumes a reviewer whose criteria stay fixed.
11. **TypeSafe's Jev.** Jev returns a probability for each allowed answer and no text, so it cannot give the quoted evidence a rubric judge needs or find phrases. On learner essays it was far from human raters, as were three model judges, and its errors fall where model judges' errors fall. It runs only on TypeSafe's hosted API in the US. It is worth running as a hidden second judge and measuring on the same audit.

The recommendation is in [Recommendation](#recommendation).

## 1. The brief's research claims

| Claim in the brief | Verdict | What the paper says | Where it was read |
|---|---|---|---|
| In [Measuring AI "Slop" in Text](https://arxiv.org/abs/2509.19163), models flagged 3% to 8% of texts as slop where people flagged about 34%, and the three annotators agreed weakly with each other. | Confirmed, with a correction to the taxonomy. | GPT-5 labelled 8% of texts as slop, o3-mini 7%, and DeepSeek-V3 3%, against 34% for people. Agreement between models and people was "κ ≈ 0". Between the three annotators, Cohen's κ on the binary slop label was −0.12, 0.11, and 0.01, and Gwet's AC1 was 0.07, 0.21, and 0.16, which the authors call "poor to fair". The final taxonomy has seven codes: density and relevance (information utility), factuality and bias (information quality), and structure, coherence, and tone (style quality). Repetition, templatedness, fluency, verbosity, and word complexity are granular codes merged into those. The paper is now in COLM 2026 (v3, 16 Oct 2026). | Me. Table 4 (left) and §6.2 for the model rates; §4, "Label Agreement", for the annotators; Table 2 and the code table in §3 for the taxonomy. |
| In [Flattery, Fluff, and Fog](https://arxiv.org/abs/2506.05339), model judges differ from people most on length and vagueness, and reward models disagree with the human majority in more than half the comparisons for vagueness and jargon. | Confirmed. | "LLM evaluators also exhibit significant miscalibration relative to human preferences, with the largest deviations in length and vagueness biases." Reward models: "vagueness and jargon elicit the highest miscalibration (>50%)". The judges were Gemini 2.5 Pro, GPT-4o, and Claude 3.7 Sonnet. Each bias had 100 pairs of a response and a rewrite that exaggerated one feature, with three human labels per pair and the majority taken. Prolific crowd workers labelled four biases and the authors labelled vagueness. The judges also favored the sycophantic response in about 75% to 85% of pairs, against about 50% for people. ICLR 2026. | Me. §3, "Reward Models" and "LLM Evaluators"; Appendix A for the raters. |
| Choosing between two texts matches human ranking better than scoring one text, with a rank correlation of 0.908 against 0.150 in a study of legal tasks; an [essay-scoring study](https://arxiv.org/abs/2407.05733) agrees. | Corrected. | The legal study is [JudgmentBench](https://arxiv.org/abs/2605.25240) (NeurIPS 2026). 0.908 and 0.150 are the mean per-task Spearman correlations between practicing attorneys' judgments and a quality order the authors built by prompting Claude Opus 4.6 for work at three quality levels. They measure how well each method recovers that built order, and the judges are people. With GPT-5.4 as the judge, the correlation between its ordering and the attorneys' ordering was 0.375 for pairwise judgments and 0.200 for rubric scores; for GPT-5.4-mini it was 0.611 and 0.242. Eight model judges all had a higher win rate with pairwise judgments. The rubrics were point-based legal rubrics on which about 75% of criterion-level comparisons tied. In the essay study, pairwise comparisons combined into scores raised GPT-4's quadratic weighted kappa with human raters from about 0.567 to 0.674, on two essay sets with 2 to 5 essays per score level. Human raters agreed with each other at 0.741. | Me. JudgmentBench abstract, §4.2, Appendix Tables 9 and 10. Essay study §5.3 and Table 1. |
| In [Do LLMs write like humans?](https://arxiv.org/abs/2410.16107), GPT-4o used present participial clauses at 5.3 times the human rate and nouns made from verbs at 2.1 times. | Confirmed. | "GPT-4o uses present participial clauses at 5.3 times the rate of humans (paired Cohen's d = 1.38) … nominalizations 2.1 times as often (d = 1.23)". The six models were GPT-4o, GPT-4o Mini, and Llama 3 8B and 70B, base and instruction-tuned. The PDF is the PNAS version of 25 Aug 2025. | Me. Results section, "important features". |
| A judge from the same family as the agent may favor that family's style (recalled from memory). | Supported for verdicts in general; untested for writing style. | The original sources: GPT-4 "favors itself with a 10% higher win rate; Claude-v1 favors itself with a 25% higher win rate", though the authors say they "cannot determine" whether that is bias ([MT-Bench](https://arxiv.org/abs/2306.05685), §3.3). [Panickssery et al.](https://arxiv.org/abs/2404.13076) found self-preference rises in step with a model's ability to recognize its own text. In 2026, judges preferred answers from other models of their own family by 3.4 to 8.4 points when no judge saw its own output ([Who Judges Matters](https://arxiv.org/abs/2609.17857), Table 1). Details are in [section 2.6](#26-own-family-preference-and-panels). | Agents, figures re-found by me. |

## 2. What newer work says

### 2.1 Judges of writing quality agree poorly with people

- **Zero-shot judges are at or near chance on expert-labelled writing quality.** The Writing Quality benchmark pools 4,729 pairwise judgments, mostly from expert writers. Zero-shot judges "perform below or a few percentage points above a random baseline of 50%": GPT-4o scored 40.9, and the best, o3, scored 64.3. Examples raised GPT-4o "from 40.9 to 54.3", and more examples gave no further gain. A reward model trained on expert edits reached 74.3, yet agreed with an individual expert "only 55% of the time" unless the two texts' scores differed by more than 3 points ([AI-Slop to AI-Polish?](https://arxiv.org/abs/2504.07532), COLM 2025, §4.1, Table 2, §6.1).
- **A judge's agreement depends on which people it is scored against.** One judge "correlates 0.55 with experts and 0.04 with crowdworkers" on the same summaries ([Agreement With Humans Is Not a Property of the Judge](https://arxiv.org/abs/2611.39969), NeurIPS 2026 workshop, body). In clinical domains, a GPT-4 judge agreed with dietitians and psychologists 64% and 60% of the time, and with lay users 80% ([Szymanski et al.](https://arxiv.org/abs/2410.20266), §5, Fig. 1).
- **People disagree too.** Eighteen writers with MFA degrees ranked AI-edited paragraphs with Kendall's W of 0.505 ([Can AI writing be salvaged?](https://arxiv.org/abs/2409.14509), body). Raters on a professional crowdsourcing platform agreed on style match at 0.641 ([Evaluating Style-Personalized Text Generation](https://arxiv.org/abs/2508.06374), appendix). Experts in the clinical study agreed with each other 72% to 75%.
- **Conciseness is the hardest property for a raw judge.** A judge's answers to questions about redundancy and conciseness "showed close to zero correlation with human annotators" until a calibration network trained on each annotator's labels was added ([LLM-Rubric](https://arxiv.org/abs/2501.00274), ACL 2024, §6, Table 3).

### 2.2 Matching one person

- **Only one study tests a judge against one person's own labels.** [PersonaJudge](https://arxiv.org/abs/2607.05742) (July 2026) had 32 trained annotators each give 100 three-way preference judgments on helpfulness or harmlessness. It used up to 8 of a person's labels as examples and tested on 60 others. Accuracy rose from "1-shot 0.444" to "8-shot 0.503" on harmlessness and plateaued after 4 examples (Table 1). The authors "do not find evidence that it improves over each individual's marginal label tendency": a baseline that always predicts the person's most frequent label scored 0.502 and 0.464, against 0.490 and 0.527 for the judge (Table 13). The person's spoken reasoning, added to each example, helped most: the best setting reached 0.581.
- **Rubrics written from a person's labels beat a generic rubric, on panel labels.** [HypoEval](https://arxiv.org/abs/2504.07174) has a model write evaluation criteria from 30 human ratings and check each one. On story likability it reached a Spearman correlation of 0.53, against 0.43 for G-Eval (Table 1). The labels are averages of three raters, not one person.
- **Calibrating a judge to each person worked with about 31 labels per person, because the calibration trained on everyone's labels together.** LLM-Rubric fit per-annotator weights for 24 annotators who rated about 31 dialogues each, and personalization cut prediction error from 0.601 to 0.422 RMSE (Table 2). With one reviewer, Tenor would have only that person's labels to train on.
- **A person's criteria change while they grade.** In [Who Validates the Validators?](https://arxiv.org/abs/2404.12272), nine practitioners building evaluators showed "criteria drift: users need criteria to grade outputs, but grading outputs helps users define criteria" (body). Early reviews may not match later ones.
- **Learning a person's preferences from their edits** cut the edits a simulated user needed by 31% for summaries and 73% for emails ([PRELUDE/CIPHER](https://arxiv.org/abs/2404.15269), NeurIPS 2024). The user was GPT-4 with fixed preferences, and the method generates text rather than judging it.

### 2.3 A judge told to read as a kind of person

- **No study validates a role persona such as a product manager against real people in that role.** The closest evidence is clinical: telling the judge it was an expert gave "a 4%" gain in agreement with experts, cut agreement on one aspect (clarity, in mental health) from 70% to 40%, and lowered agreement with lay users from 80% to 76% ([Szymanski et al.](https://arxiv.org/abs/2410.20266), §5, Table 3, Fig. 1). The study had 10 experts per domain and 25 instructions.
- **Demographic personas explain little.** Persona variables "account for <10% variance" in crowd annotations, and persona prompting gave about 1% ([Quantifying the Persona Effect](https://arxiv.org/abs/2402.10811), body, Table 2). A model told to take an identity "will more likely represent what out-group members think of that group" ([Wang et al.](https://arxiv.org/abs/2402.01908), body).
- **A persona profile without the person's labels does poorly.** Judges given a demographic profile matched the person's preference 72.5% at best, and were 0.908 accurate on the 12% of items they marked as high confidence ([Can LLM be a Personalized Judge?](https://arxiv.org/abs/2406.11657), Tables 1 and 2). The task was opinion and chat preference.

### 2.4 Rubric judging and pairwise judging

- **Pairwise judging agrees better when the two responses differ in overall quality.** On MT-Bench, GPT-4o scored 69.41 pairwise against 52.29 pointwise ([The Comparative Trap](https://arxiv.org/abs/2406.12319), Table 3). GPT-4 agreed with experts 66% pairwise against 60% single-answer ([MT-Bench](https://arxiv.org/abs/2306.05685), Table 5). Pairwise comparisons combined into rankings raised correlation with summary coherence ratings from 0.44 to 0.53 ([PairS](https://arxiv.org/abs/2403.16950), Table 1). JudgmentBench is in [section 1](#1-the-briefs-research-claims).
- **Pairwise judging is swayed more by surface features.** When o3-mini made the losing response wordier, "Pairwise preferences flip in about 35% of the cases, compared to only 9% for absolute scores", even though both prompts said to ignore length ([Pairwise or Pointwise?](https://arxiv.org/abs/2504.14716), COLM 2025, abstract and Table 2). On an adversarial set, GPT-3.5 scored 52.35 pointwise and 36.05 pairwise (Comparative Trap, Table 2).
- **Pairwise judges rarely call a tie.** On pairs of equal quality, pairwise judges declared a tie in 2.4% to 7.3% of cases, against 84.6% to 93.2% for absolute scores (Pairwise or Pointwise?, Table 3).
- **Assessing each response before choosing helps.** The Comparative Trap's method writes an assessment of each response first and raised GPT-3.5 from 36.05 to 54.23 on the adversarial set. In 64 of 100 wrong pairwise verdicts, the judge's explanation correctly named the flaw it then ignored (§3.3).
- **Pairwise judging adds an order effect; rubrics have their own.** A system shown first won 8.6 points more often ([Ask Which, Not How Good](https://arxiv.org/abs/2609.27787), §5.4). The order in which a rubric lists its score options "flips the top-1 candidate on 15% to 41% of prompts" ([Am I More Pointwise or Pairwise?](https://aclanthology.org/2026.findings-emnlp.1444.pdf), Findings of EMNLP 2026). GPT-4 kept its verdict after a swap on only 42% of writing pairs in 2023 (MT-Bench, Table 10). For 2025 frontier models given identical responses, position bias was at most 0.04 ([Judging the Judges, TMLR](https://arxiv.org/abs/2604.23178), §4.1).
- **Pairwise judgments are cheaper for people.** JudgmentBench's attorneys needed "less than half the annotation time" for pairwise judgments (abstract).

### 2.5 Bias toward longer or padded answers

- **Judges reject obvious padding.** GPT-4 gave a response repeated three times a 13.0% win rate against the original ([Explaining Length Bias](https://arxiv.org/abs/2407.01085), Fig. 2a). In 2023, prepending a reworded copy of a list fooled Claude-v1 and GPT-3.5 in 91.3% of cases and GPT-4 in 8.7% (MT-Bench, Table 3).
- **Judges split on elaboration that adds nothing.** On pairs where one response was expanded about 2.8 times with "mostly filler", the bias toward the longer one was +0.44 for Llama 3.3-70B, +0.40 for Gemini 2.5 Pro, +0.24 for Gemini 2.5 Flash, −0.04 for GPT-4o, and −0.12 for Claude Sonnet 4 (Judging the Judges, TMLR, §4.1.1). On pairs where the longer response really was more complete, the judges chose it 88% to 100% of the time.
- **Current judges turn away from padding.** In a 2026 rerun of the CALM benchmark's pairwise tests, padding the worse of two responses changed at most 3 of 100 verdicts beyond chance for each of five 2026 model judges, and padding the better response changed 10 to 19, so the judges moved away from the better response once it was padded ([Lukassen et al.](https://arxiv.org/abs/2610.18122), body, Figure 1 and §4.2). For a padding scale, that is the direction Tenor wants (inference).
- **People also prefer more information.** 25 tech professionals gave detailed answers a 61.61% win rate and concise ones 10.81% (Explaining Length Bias, Table 3). When a human preferred the shorter answer, GPT-4's error rate was 0.328 higher than when the human preferred the longer one ([Saito et al.](https://arxiv.org/abs/2310.10076), Table 1). A reader who values concision more than these rater pools will disagree with judges most on exactly those pairs (inference).
- **Instructions do not remove the bias.** Across nine strategies, including a rubric, reasoning first, and swapping positions, "We do not see any strategy that systematically reduces verbosity bias across all models" (Judging the Judges, TMLR, §4.3). Regression-based length control fixes aggregate win rates over hundreds of items, not single verdicts ([Length-Controlled AlpacaEval](https://arxiv.org/abs/2404.04475), §4.1). Rubric scores correlated with length at 0.21 to 0.25, and at −0.004 on items with explicit length limits (Ask Which, Not How Good, Appendix A).
- **Judges prefer formatting more than people do.** On 30 pairs, two annotators preferred the markdown version 57% of the time, and four of five judges preferred it 73% to 97% of the time (Judging the Judges, TMLR, §4.1).

### 2.6 Own-family preference and panels

- **The size varies tenfold across tasks.** GPT-5's self-preference ratio was 20.15 on code, 0.98 to 1.47 across judges on instruction following with significance for only two, and about 4 points out of 100 on medical answers ([Self-Preference Bias in Rubric-Based Evaluation](https://arxiv.org/abs/2604.06996), COLM 2026, Table 1, §4).
- **Much of it follows familiarity, not quality.** Judge-side log-probability "reduces the controlled coefficient by 61%" for the family effect (Who Judges Matters, §7). Judges score lower-perplexity text higher "regardless of whether the outputs were self-generated" ([Wataoka et al.](https://arxiv.org/abs/2410.21819), abstract and Fig. 4). On a task without prose style, "Under blind evaluation, self-preference disappears", while labelling an item as the judge's own moved scores by 0.43 on a 7-point scale ([Self- and Other-Labels](https://arxiv.org/abs/2608.18091), Tables 3 and 5). Writing style is where familiarity would matter most, and no study measures it there (inference).
- **Panels reduce self-preference but did not beat the best single judge.** Ensembles help mainly through "the inclusion of high-quality judges, and, to a lesser extent, family diversity" (Self-Preference Bias in Rubric-Based Evaluation, §3). Nine judges from seven families gave "only about 2 independent votes' worth of information", and the best single judge matched or beat the panel: 84.2% against 77.7% on SNLI ([Nine Judges, Two Effective Votes](https://arxiv.org/abs/2605.29800), abstract and Table 5). "Judges from different providers are about as correlated as judges from the same provider" ([Agreement Overstates Evidence](https://arxiv.org/abs/2609.22512), §1). The earlier [PoLL](https://arxiv.org/abs/2404.18796) result, where a three-family panel beat GPT-4 (κ 0.763 against 0.627 on one dataset, Table 1), depended on a GPT-4 prompt that reached 0.725 when changed (Table 3).
- **Who sits on the panel changes outcomes.** Changing the panel's composition changed 18.5% of pairwise outcomes (Who Judges Matters, §10).

### 2.7 A model marking faulty phrases

- **Model spans overlap human spans moderately, and people overlap moderately too.**
  - On writers' edits of fiction, the best model's character-level precision was 0.46 with the fault type ignored, against 0.57 between writers; with the type required, 0.20 against 0.23 ([Can AI writing be salvaged?](https://arxiv.org/abs/2409.14509), Table 9).
  - On data-to-text errors, the best hard F1 (type must match) was 0.33 and soft F1 0.46 ([LLMs as Span Annotators](https://arxiv.org/abs/2504.08697), Table 11).
  - On translation errors in 2026, people agreed at character-overlap 0.43 and each model scored 0.16 to 0.18 against people ([LLMs for MT Quality Annotation](https://arxiv.org/abs/2610.10918), Table 3).
  - Two annotators shared any overlapping error span 50.2% of the time, and one annotator repeating the task two months later matched themselves 29.3% of the time; with severity and category required, 10.0% and 11.6% ([Error Span Annotation](https://arxiv.org/abs/2406.11580), Table 5).
- **Examples did not help reliably.** Examples helped from 2 to 5 shots on fiction and not beyond. Kasner et al. "do not recommend providing specific examples". The translation study found few-shot examples "did not improve LLM-human agreement". The slop paper found 1 to 5 examples did not help.
- **Detailed guidelines and reasoning models helped** (LLMs as Span Annotators, Table 2, §6). Fine-tuning helped most: a fine-tuned Qwen-7B reached 0.32 precision and 0.30 recall on slop spans, against about 0.14 and 0.11 for GPT-5 (slop paper, Table 4).
- **Showing a reviewer the model's spans inflates agreement and hides misses.** Translators reviewing GPT-4's pre-marked spans kept about 73% to 84% of them, and when the model marked nothing, "the annotators did not add any new error span" ([AI-Assisted Human Evaluation of MT](https://arxiv.org/abs/2406.12419), §4, Tables 3 and 4).
- **Models produce wrong character offsets.** When models gave both offsets and the span's text, "at least 80% of extracted spans based on these indices did not match" the text, for every model (LLMs for MT Quality Annotation, §3.2). Character indices scored worst of all output formats, for example 9.4 hard F1 against 38.4 for quoted text for Gemma-4-31B on grammar errors, because the indices are only "informed guesses" ([Strategies for Span Labeling](https://arxiv.org/abs/2601.16946), Table 3, §3). Quoted text failed to match the input about 5.6% of the time, because models "fix" typos and capitalization in the quote (Fig. 2).

## 3. Answers to the brief's open questions

### Question 5: what a rubric contains

The evidence supports a short rubric that the person writes, applied to one criterion per call, with the judge's reasoning and quoted evidence before its verdict.

- **One criterion per judge call.** Scoring several criteria in one call biased the later ones ([Stureborg et al.](https://arxiv.org/abs/2405.01724), Table 3), and batched yes-or-no questions skewed "heavily towards 'yes'" ([Huynh et al.](https://arxiv.org/abs/2605.06283), body).
- **Reasoning and evidence before the verdict.** Asking the judge to analyze before rating beat a score-only answer, 0.635 against 0.45 on summary coherence ([Chiang and Lee](https://arxiv.org/abs/2310.05657), Table 1). Reasoning before each checklist answer "substantially improves accuracy" ([TICK](https://arxiv.org/abs/2410.03608), §3.2.2).
- **The person's own words, not a model's elaboration.** Rewriting expert criteria with a model "catastrophically degrades alignment by 15-20%" ([ResearchRubrics](https://arxiv.org/abs/2511.07685), body, Table 7). Model-written clarifications raised agreement among judges but not with experts: Kendall's τ difference −0.007, 95% CI −0.037 to 0.021 ([Agreement Without Alignment](https://arxiv.org/abs/2610.13303), preregistered). Model-generated evaluation steps gave no consistent gain (Chiang and Lee, §3.1).
- **A checklist of yes-or-no questions mainly makes judges agree with each other.** Decomposed questions raised agreement among judge models from α 0.09 to 0.48, while agreement with people moved from 0.51 to 0.52 for GPT-4 Turbo and from 0.32 to 0.50 for GPT-4o ([CheckEval](https://arxiv.org/abs/2403.18771), Tables 1 and 2). A generated checklist raised exact agreement with human preferences from 0.464 to 0.522 (TICK, Table 4). "Analytic rubrics do not consistently outperform holistic rubrics" (Huynh et al., §5.2).

**Whether written pass and fail examples improve agreement with people.** The gains are small when they appear, and the examples can do harm:

- Short examples inside each criterion "improves alignment by 3-4% (binary)" (ResearchRubrics, Table 7).
- Adding three examples to a holistic essay rubric moved GPT-4o from 0.536 to 0.585 and Llama from 0.470 to 0.578, not statistically significant (Huynh et al., Table 2).
- No gain: LLM-Rubric's pilot ("no significant improvement from few-shot prompting", footnote 13), and the span studies in [section 2.7](#27-a-model-marking-faulty-phrases).
- Harm: examples skewed toward "pass" inflated a judge's acceptance rate by about 20 to 30 points without improving agreement, and a "+16.09-point one-shot lift" from the best draw of examples fell to "+5.88" averaged over five draws, not significant ([Your Judge Inherits Your Prompt](https://arxiv.org/abs/2611.26881), Table 2). Detailed prompts with examples cut one judge's share of errors that were false passes from 81.3% to 52.4% ([How Much Do LLM-as-a-Judge Design Choices Matter?](https://arxiv.org/abs/2610.05094), body), so examples move the pass threshold as well as accuracy.

So a rubric should carry the person's examples, balanced between pass and fail, and any change to the examples should be measured against the person's held-out reviews. A different draw of examples can move agreement as much as a different rubric. The person's stated reason for a verdict is worth more per review than the verdict alone (PersonaJudge, [section 2.2](#22-matching-one-person)), so the review form should ask for one sentence of reason.

**How to build the rubric from a reader's dimensions and preferences** (inference). The research says nothing direct about readers. What it supports is a rubric per scale per reader, built from that reader's written preferences in their own words, with the reader's dimensions (expertise, context, purpose, attention) stated as facts about the reader for the judge to apply. A dimension that only a role persona supplies, such as "read as a product manager", is unvalidated until a real product manager's reviews are scored against it.

### Question 6: what the phrase tagger returns, and how a tag keeps its position

**What the tagger returns.** For each tag: a short reason written first, then the verbatim quoted phrase, then the fault type. Code finds the quote in the response and computes the position. This follows what worked in the span studies: Kasner et al. had the model return "the literal value of the identified span (we will later identify the span using string matching)" with the reason generated first, and found that dropping the explanation "does not have a substantial effect" on accuracy, though Tenor needs it so a person can judge the tag. Character offsets from the model fail ([section 2.7](#27-a-model-marking-faulty-phrases)). Two additions handle the failure cases:

- **A quote that matches nothing** (about 5.6% of quotes): fall back to a fuzzy match, as Hypothesis does, and drop the tag if no match is close enough.
- **A quote that appears more than once:** ask the model for a few words of context before the phrase, or for the occurrence number, and pick the occurrence that matches ([Strategies for Span Labeling](https://arxiv.org/abs/2601.16946), Appendix C.2).

A suggested rewrite belongs in a separate step, as in the fiction study. No source tested a confidence field.

**How to store the position.** Store two selectors from the [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) (§4.2.4 and §4.2.5) together with a hash of the response text:

```
tag
├── response_id, response_sha256   the text the offsets refer to
├── quote: exact, prefix, suffix   TextQuoteSelector; prefix and suffix about 32 characters
├── position: start, end           TextPositionSelector, half-open, in Unicode code points
├── fault_type, reason
└── source: tagger (model, rubric revision) or person
```

To find a tag later, use the position if the text at that position still equals `exact`. Otherwise search for the quote, scoring candidates by quote, prefix, suffix, and closeness to the old position, as Hypothesis's [`src/annotator/anchoring/match-quote.ts`](https://github.com/hypothesis/client/blob/c2d2e73/src/annotator/anchoring/match-quote.ts) in the `hypothesis/client` repository does (weights 50, 20, 20, and 2, allowing up to half the quote's length in edits). W3C requires offsets in code points: "The selection of the text MUST be in terms of unicode code points". Python string indices count code points. A browser reports selections in UTF-16 units, so convert there; an emoji is two UTF-16 units (inference from the Hypothesis code).

A response record in Tenor is immutable, so the position stays valid for its own response. The likely failure is the UI showing rendered Markdown while offsets refer to the raw text (inference). Compute offsets against the raw text and map them into the rendering.

**How to measure the tagger.** Report precision from the person's accept and reject decisions, and recall from a set of responses the person tags before seeing the tagger's tags, because people shown a model's tags rarely add the ones it missed. Report character-overlap F1 both with the fault type required and ignored, and the share of responses with no faults where the tagger also marks nothing.

### Question 7: which scales, and the form of a verdict

**Verdict form.** Pass or fail, with quoted evidence and the judge's reasoning. The research does not show one format agreeing best with people:

- No study compares pass or fail, a number, and a category on the same items for both agreement with people and stability across calls.
- Among numeric scales, 0 to 5 ([Grading Scale Impact](https://arxiv.org/abs/2601.03444), Table 2), 1 to 10 (Stureborg et al., Table 2), and finer scales ([How Much Do Design Choices Matter?](https://arxiv.org/abs/2610.05094)) each won once, by about 0.05.
- Binary grading beat a three-way grade by about 20 points (ResearchRubrics, Table 6), a comparison partly confounded because F1 over two classes and over three are not directly comparable.
- Judges agree with themselves only moderately across repeated calls: Krippendorff's α from 0.33 (Llama 3.1) to 0.79 (Qwen 3) on binary factual-consistency labels ([Rating Roulette](https://arxiv.org/abs/2510.27106), Table 1). A majority over three calls raised accuracy slightly.

The deciding argument is what Tenor can validate. With 20 to 100 reviews, differences of 0.05 between formats cannot be detected ([question 10](#question-10-estimating-agreement-from-few-reviews)), and a pass or fail verdict is the one whose agreement with the person can be stated as two rates. Practitioner advice agrees: Husain and Shankar recommend pass or fail with a critique and "discourage Likert scales for LLM judges" ([AI Evals FAQ](https://hamel.dev/blog/posts/evals-faq/evals-faq.pdf), 2026; practitioner advice, not research). A judge may also return a category, such as which fault it found, as evidence beside the verdict.

**Which scales.** Start with the brief's six (exactness of words, directness, padding, what is left to the reader, depth, how claims are marked), and drop or merge any scale on which the person's own repeated reviews disagree with each other. The research adds three points:

- Padding, depth, and length are where judges and people differ most ([section 2.5](#25-bias-toward-longer-or-padded-answers)). Measure what can be counted (length, repeated phrases, the grammatical features in the Reinhart paper) with exact checks, and give the padding judge a probe set of padded and trimmed texts ([Recommendation](#first-measurements)).
- In the slop study, people agreed on density (AC1 0.55) and coherence (0.51) but not on relevance, structure, or tone (0.15 to 0.24) (Table 2). Scales that ask for an overall impression may be the least reliable for the person as well as the judge (inference).
- Vagueness was among the largest gaps between judges and people (Flattery, Fluff, and Fog), so "exactness of words" needs early measurement.

### Question 8: how many judges, from which families, and the cost

**Start with one judge model per scale, chosen by measured agreement with the person, from a family other than the agent's when possible.** A panel is worth its cost only where a measurement shows it helps:

- Panels from several families reduce self-preference (Self-Preference Bias in Rubric-Based Evaluation).
- They did not agree with human labels better than the best single judge in the two 2026 studies that tested it, because judges' errors are correlated across providers (Nine Judges, Two Effective Votes; Agreement Overstates Evidence).
- With 50 reviews, the gain a panel could show is smaller than the interval ([question 10](#question-10-estimating-agreement-from-few-reviews)).

When the agent under test and the judge come from the same family, run a second judge from another family on the same responses and compare their pass rates. That needs no reviews and shows whether family preference is present for that scale (inference). If a panel is used, three judges from three families with a majority vote is the smallest panel with no ties, as the spec says; Nine Judges found that "adding judges beyond 5 yields negligible benefit" (§1).

**Cost.** I did not price model calls; the companion document [Getting responses from base models, skills, and custom agents](model-apis-and-custom-agents.md) lists current models. The call count for one full run is (computed):

| Configuration | Judge calls per run |
|---|---|
| 40 scenarios × 3 variants, 6 scale judges plus 1 tagger, 1 judge model, 1 call each | 120 × 7 = 840 |
| The same with 3 calls per judge for a majority | 2,520 |
| The same with a 3-family panel, 1 call each | 2,520 |
| Pairwise judging of the 3 variant pairs per scenario on 6 scales, both orders | 40 × 3 × 6 × 2 = 1,440 |

Each additional reader multiplies the scale-judge rows.

### Question 10: estimating agreement from few reviews

**Which statistic.** Report the two rates the spec names, with their counts: of the responses the person passed, the share the judge passed (the pass-side rate), and of the responses the person failed, the share the judge failed (the fail-side rate). Show raw agreement after them. Cohen's kappa mixes the two and depends on how often the person fails a response. With 90% raw agreement on 100 reviews (computed):

| Person fails | Fail-side rate | Pass-side rate | Raw agreement | Cohen's κ | Gwet's AC1 |
|---|---|---|---|---|---|
| 50 of 100 | 0.90 | 0.90 | 0.90 | 0.80 | 0.80 |
| 10 of 100 | 0.50 | 0.94 | 0.90 | 0.44 | 0.88 |
| 10 of 100 | 0.20 | 0.98 | 0.90 | 0.24 | 0.89 |

The third judge catches one failure in five, and raw agreement and AC1 do not show it. Only the fail-side rate does.

Two sources support the conditional rates:

- **Gwet ([2008](https://agreestat.com/papers/bjmsp2008_interrater.pdf), §3, Table 3).** Two raters who both said "+" on 118 of 125 items had a Scott's pi of −0.0288. Gwet calls this a paradox "where high agreement is coupled with low k", and finds that AC1 is less biased than kappa when one class is rare (§10).
- **Collot et al. ([Balanced Accuracy](https://arxiv.org/abs/2512.08121), EACL 2026 Industry Track).** When one class is rare, chance-corrected metrics "can cause the metric to collapse" toward zero (§3.5). The true-positive and true-negative rates "are unaffected by the underlying class distribution" (§4).

If one number is needed, Youden's J (the fail-side rate plus the pass-side rate, minus 1) keeps the property that a judge which always passes scores 0. AC1 does not say in which direction the judge errs.

**Which interval.** A Wilson or Jeffreys interval for each rate. Brown, Cai, and DasGupta recommend "the Wilson or the equal-tailed Jeffreys prior interval for small n (n ≤ 40)", and the Agresti-Coull interval above 40. They call the Clopper-Pearson interval "very conservative; undesirably so for most practical purposes" ([Interval Estimation for a Binomial Proportion](https://projecteuclid.org/euclid.ss/1009213286), Statistical Science 2001, §4). Never use the textbook normal (Wald) interval at these sizes.

These intervals assume an unweighted random sample. When the audit is stratified by the judge's verdict, as the spec proposes, a rate is a ratio of reweighted counts, and none of the sources covers its interval. A workable method (inference, coverage not checked): the number of responses the judge passed and failed is known exactly, so put a Jeffreys posterior on the person's fail rate within each of the two strata, draw from both, and compute each conditional rate from the draws.

**How wide the interval is** (computed, 95% Wilson intervals):

| Observed agreement | 20 reviews | 50 reviews | 100 reviews |
|---|---|---|---|
| 0.70 | 0.48 to 0.85 (width 0.37) | 0.56 to 0.81 (0.25) | 0.60 to 0.78 (0.18) |
| 0.80 | 0.58 to 0.92 (0.34) | 0.67 to 0.89 (0.22) | 0.71 to 0.87 (0.16) |
| 0.90 | 0.70 to 0.97 (0.27) | 0.79 to 0.96 (0.17) | 0.83 to 0.94 (0.12) |

Clopper-Pearson intervals are 0.01 to 0.05 wider; Jeffreys intervals are within 0.02 of Wilson. A half-width of 0.10 around 80% agreement needs about 62 reviews, and a half-width of 0.05 needs about 246.

Each conditional rate uses only part of the reviews. If the person fails 30% of responses, and the judge catches 70% of those and passes 90% of the rest (computed):

| Reviews | Fail-side rate | Pass-side rate | Cohen's κ (bootstrap 95% interval) |
|---|---|---|---|
| 20 | 4 of 6: 0.30 to 0.90 | 13 of 14: 0.69 to 0.99 | 0.63 (0.14 to 1.00) |
| 50 | 10 of 15: 0.42 to 0.85 | 32 of 35: 0.78 to 0.97 | 0.60 (0.33 to 0.83) |
| 100 | 21 of 30: 0.52 to 0.83 | 63 of 70: 0.81 to 0.95 | 0.61 (0.43 to 0.77) |

What this means for Tenor:

- At 20 reviews, Tenor can tell a judge that is badly wrong from one that is not, and nothing finer.
- At 50 to 100 reviews, overall agreement is known to about plus or minus 0.08 to 0.11, and the fail-side rate to about plus or minus 0.15 to 0.2.
- To compare two versions of a rubric, judge the same reviewed responses with both and count the responses where only one agrees with the person. That paired comparison is tighter than comparing two separate intervals (inference).
- The fail-side rate becomes measurable only if the person fails a fair share of responses. The brief's scenario design, where each scenario contains the condition that produces its fault, raises that share, and that matters more for measurement than any sampling scheme (computed, below).

**When the person fails few responses.** Most of the uncertainty in the fail-side rate comes from responses the person would fail but the judge passed. Those sit among the judge's passes, where they are rare, so no sampling scheme finds many of them. I simulated audits of a check the judge fails 5% of the time, over 1,000 responses, where the person fails 70% of the judge's fails and 2% of its passes (true fail-side rate 0.661). The "spread" is the width of the middle 95% of estimates over 20,000 simulated audits (computed):

| Reviews | Share of the sample drawn from the judge's fails | Person's fails in the sample, on average | Fail-side estimate: mean, spread | Pass-side spread |
|---|---|---|---|---|
| 50 | 4% (uniform) | 2.6 | 0.70, 1.00 | 0.051 |
| 50 | 24% | 10.2 | 0.74, 0.64 | 0.023 |
| 50 | 50% | 20.0 | 0.78, 0.68 | 0.011 |
| 100 | 5% (uniform) | 5.9 | 0.69, 0.60 | 0.031 |
| 100 | 25% | 21.1 | 0.70, 0.58 | 0.011 |
| 100 | 50% | 40.1 | 0.73, 0.59 | 0.001 |

The estimates are reweighted by inclusion probability, as the spec says. Drawing a quarter of the sample from the judge's fails narrows the fail-side spread at 50 reviews. Drawing half adds nothing further and biases the small-sample estimate upward, because the estimate is a ratio dominated by whether the sample happened to contain zero, one, or two of the judge's misses. On a check the person rarely fails, report the counts ("the person failed 6 of 100 sampled responses; the judge failed 4 of those") rather than a rate.

Two other simulated populations point the same way. Where the judge fails 20% of 400 responses, drawing half of a 50-review sample from its fails left the fail-side spread unchanged (0.59 against 0.58 for a uniform sample) and halved the pass-side spread (0.08 against 0.17). Where the judge misses most failures (the person fails 10% of the judge's passes), drawing half from its fails widened the fail-side spread at 50 reviews from 0.56 to 0.88.

**Using many judge verdicts with few reviews.** A comparison report needs the share of each variant's responses the person would pass, and the judges grade every response while the person reviews a few. Two methods combine the two, and the reviews save only a constant factor:

- **Prediction-powered inference (PPI).** It corrects the judge's pass rate with the difference between judge and person on a reviewed random sample, and gives a valid interval ([Angelopoulos et al.](https://arxiv.org/abs/2301.09633), §1.1). Its examples needed 1.2 to 2.5 times fewer labels than reviews alone, for example 316 against 799 (Table 2). It assumes the reviewed responses are a random sample of the same responses being estimated, so each variant needs its own reviews.
- **The Rogan-Gladen correction.** It reuses the judge's two rates from earlier audits to correct a variant's judge pass rate. It stays unbiased when the pass rate changes, but only if the judge's two rates do not change ([Lee et al.](https://arxiv.org/abs/2511.21140), ICML 2026, §4, §8 Table 2). With a fail-side rate of 0.7 and a pass-side rate of 0.9, "achieving an interval shorter than 0.1 requires m ≈ 200 calibration examples" (§4.2). Reusing one calibration across compared models "can introduce severe bias, including cases where the comparison estimate points in the wrong direction with high apparent confidence" ([Fiedler](https://arxiv.org/abs/2605.06939), abstract).
- **The ceiling.** A judge saves at most a factor of 1/(1 − ρ²) in reviews, where ρ² is at most the smaller of its two rates ([Dorner, Nastl, Hardt](https://arxiv.org/abs/2410.13341), Proposition 4 and Corollary 12), and with agreement r the judge's pass rate can be off by up to 1 − r in either direction (§2.2).

For Tenor (inference): a change to the instructions changes exactly the style the judge grades, so the judge's rates may differ between the variants being compared, and Fiedler's sign flip is the failure to expect. Label a comparison of judge pass rates as the judges' measurement. State a person-level pass rate for a variant only from reviews of that variant's responses.

### Question 11: what goes in the review queue, and in what order

Choosing what a person reviews by where the judges look wrong biases an agreement estimate, because such items are harder than average: picking the points where a model is least certain "will likely overestimate the test loss" ([Active Testing](https://arxiv.org/abs/2103.05331), §1). Importance weights correct the bias only when the selection is randomized, and per-item weights "amplify surrogate-target mismatches", that is, errors in the model that predicts which items are hard ([Liu et al.](https://arxiv.org/abs/2605.10075), §4.1). So keep two queues, as the brief and the spec propose: a random audit that measures, and a flagged queue that teaches. The research adds an order and three kinds of item:

1. **A short calibration pass, not counted.** At the start, and when a new scale or reader is added, the person reads 5 to 10 responses openly and writes or adjusts the rubric. Participants in Who Validates the Validators? "first graded between 5 and 10 outputs" before their criteria settled, and criteria kept changing as they graded (§7.3.1). Reviews from this pass become rubric examples, never agreement data.
2. **The blind block.** The person sees no verdicts and cannot tell these items apart:
   - **Random audit items,** drawn uniformly or with no more than about a quarter from the judge's fails ([question 10](#question-10-estimating-agreement-from-few-reviews)). Spread them across sessions rather than reviewing them all first, and record the date of each review, because the person's criteria drift. Liu et al. allocate an audit across strata in proportion to stratum size times the spread of outcomes in the stratum (Neyman allocation), and report "up to 28% MSE reduction over Uniform Sampling" (abstract).
   - **Re-reviews:** a few responses the person reviewed at least a week earlier, to measure the person's consistency with themselves and how their criteria move.
   - **Tag-first responses:** responses the person tags before seeing the tagger's tags, to measure the tagger's recall.
3. **The flagged block.** The judges' verdicts are shown, and the reviews go to rubric work only. In order of what each review is likely to change:
   - verdicts that contradict one of the person's earlier reviews of the same response, which mean the rubric or the judge changed
   - responses on which two judges, or a pairwise judge's two orders, disagree
   - responses in a new variant whose verdicts differ most from the previous variant's, since that is where a comparison report would mislead
   - the tagger's tags on responses the person has not tagged

In an offline test with 16 graded outputs, Shankar et al. found that choosing outputs by how likely they were to be poor gave better assertion sets than random choice, and that "Randomly sampling LLM outputs for grading introduces significant variance in alignment" (Appendix A.4, Figure 4). That supports flagged items for rubric work, and it is the cost of keeping the audit random.

## 4. The eval platform spec, sections 6 to 8

| Spec design | Research | Assessment |
|---|---|---|
| A random audit sample, reviewed blind to the judge's verdict, is the only source of agreement estimates; overrides are excluded because they have no denominator (§7). | Reviewers shown a model's marks kept most of them and added none where it marked nothing (AI-Assisted Human Evaluation of MT). | Supported. |
| Agreement leads with the pass-side and fail-side rates, then overall agreement, each with N and an interval (§7). | The kappa table in [question 10](#question-10-estimating-agreement-from-few-reviews): the same 90% agreement hides a fail-side rate of 0.90, 0.50, or 0.20. | Supported. |
| The audit is stratified by the judge's verdict, with the judge's fails sampled at a higher rate, "because … the fail-side rate is the one that says whether the judge lets bad runs through" (§7). | The simulation in question 10: the fail-side rate's uncertainty comes mostly from the judge's misses, which are among its passes. Moderate oversampling helps; heavy oversampling does not, and biases small samples upward. | Contradicted in its reason. Stratifying sharpens the pass-side rate and how often a judge's fail is right. It does little for how often the judge misses a failure. Tenor should draw no more than about a quarter of the audit from the judge's fails, or sample uniformly, and report counts when failures are rare. |
| "The minimum N applies in each stratum" (§7). | The strata are the judge's verdicts, while the rates are conditioned on the person's verdicts. | A gap. A minimum per stratum does not guarantee enough of the person's fails. The minimum should apply to the person's fails and passes in the sample. |
| A labelled set re-judged when a rubric changes is a regression suite, not an independent estimate, because people tune the rubric against it; a review is promoted to the labelled set or to the rubric's examples, never both (§7). | Results varied more across draws of examples than across prompt conditions (Your Judge Inherits Your Prompt). HypoEval and PersonaJudge both measure on held-out labels. | Supported. |
| Judge model and settings are pinned per verdict (§6, §7). | Judges agree with themselves only moderately across calls, and models differ widely in bias (Rating Roulette; section 2.5). | Supported. Tenor should also record the number of calls and the vote. |
| A rubric is a question plus written pass and fail examples (§7). | Examples give small gains, can shift the pass threshold, and vary by draw; rubric text in the person's words beats a model's elaboration (question 5). | Partly supported. Keep examples, balance them, and measure their effect on held-out reviews. |
| A review's critique is "written so it could stand as an example in the judge's rubric" (§6). | The person's stated reasoning helped a personal judge more than more labels (PersonaJudge). | Supported. |
| A verdict is pass or fail; a judge's number is evidence with a stated threshold (§6). | No format agrees best with people in a way 20 to 100 reviews could detect; binary is the simplest to validate (question 7). | Supported. |
| A judge configuration is a panel combined by majority, odd panels by default, justified because "a judge from the same family as the agent may share its blind spots, and because disagreement between judges is itself a flag" (§7). | Panels reduce self-preference but did not beat the best single judge on agreement with human labels; errors are correlated across providers (section 2.6). | Partly supported. A panel of one should be the default until a measurement favors more. Disagreement between judges is a reasonable flag for the review queue. |
| Disagreement between human reviewers is counted per check as a rubric signal, with optional double review (§7). | Tenor has one reviewer. That reviewer's criteria change while reviewing (Who Validates the Validators?), and one annotator matched their own spans from two months earlier 29.3% of the time (Error Span Annotation). | A gap for Tenor. The spec has no measure of one reviewer's consistency with themselves. Tenor should re-show some reviewed responses blind and count how often the person changes their verdict; that rate is the ceiling for any judge. |
| An annotation covers an event or a range of events (§8). | Tags need character positions in one message (question 6). | A gap, as the brief says. W3C quote and position selectors fill it. |
| Comparisons are views over stored runs; nothing grades a pair (§6). | Pairwise judgments are faster for people and agree better on overall quality, and are more swayed by length (section 2.4). | A gap. Tenor needs a preference object for the person and possibly for a judge. |
| The judge receives the record as quoted data (§7). | Not researched here. | No evidence either way. |

## 5. TypeSafe's Jev as another kind of judge

Jev can do part of three jobs in Tenor and none of the core ones. It can return a probability of fail for a narrow question, pick a fault type for a phrase the tagger already found, and supply a probability to order part of the review queue. It cannot write the quoted evidence and reason that Tenor's rubric judges return, it cannot find phrases, and it runs only on TypeSafe's hosted API in the US. The one independent test on graded writing found Jev, and three model judges with it, far from human raters. I recommend running Jev as a hidden second judge on two or three scales, measuring it on the same blind audit as the model judges, and using it in the product only if that audit supports it ([5.7](#57-recommendation-on-jev)).

No TypeSafe API key is set in this environment (I checked variable names only), so I made no calls to Jev, and everything in this section comes from documents. Each claim names its source and the source's tie to TypeSafe:

- **TypeSafe docs:** the vendor's own documentation, pricing, legal, and enterprise pages.
- **Partner:** Langfuse, Arize, or Braintrust, which sell Jev as a judge inside their own products.
- **Independent:** an author with no stated tie to TypeSafe.

I read all of these pages and papers myself; no research agent worked on this section. For each paper, the claim says whether I read the body (with the section or table) or only the abstract.

### 5.1 What Jev is

Jev is a model that answers typed questions about an input with probabilities and generates no text. TypeSafe calls this kind of model a "System One" model, and the independent papers call it a typed decision model.

- **Request and answer.** A request to `POST https://api.typesafe.ai/v1/systemone` holds a model name, a `state`, and named `questions`, and optional `assets` carry images (TypeSafe docs: API reference and OpenAPI schema). The state is a string, a JSON object, or an array. The answer holds a typed result with probabilities for each question, and token usage. The OpenAPI schema has no temperature, seed, or system-prompt field.
- **Question types.** Three take text (TypeSafe docs: primitives):
  - **Choice** picks one of up to 255 named options, each with a description, and returns the chosen option, a probability per option, and a confidence.
  - **Score** places the state on 2 to 10 ordered levels, each with a description, and returns the probability-weighted expected level, the distribution, and a confidence. "Each level is judged on its own against the state."
  - **Noul** answers yes or no and returns only the probability of yes. Its criteria can define the true side and the false side, each with a definition and a list of what it includes.

  A fourth type, Box, locates objects in images. Jev always picks one of the allowed answers, so a question needs an "unclear" option where the input may not decide it (Langfuse FAQ, partner).
- **Instructions, rubrics, and examples.** Each question has `instructions` (text or JSON) and `criteria`, and a rubric or labelled examples can go in either, or in the state, as JSON (TypeSafe docs: primitives, advanced). Jev answers the questions "in parallel and in isolation" against the same state, so one answer cannot see another. Jev "is not fine-tuned or LoRA-adapted with customer data", so a person's reviews can reach it only as text in the request (TypeSafe docs: models).
- **Input size.** 64k tokens per request and 32k per question, where a question's context is the state plus that question. A `TypeSafe-Danger-Zone-Long-Context: true` header raises both to 262k, after which "Jev gets slower and may become less accurate as a request gets longer" (TypeSafe docs: models). The request body is limited to 32 MiB.
- **Probabilities and confidence.** The probabilities are the model's distribution over the allowed answers. `confidence` is computed from that distribution: 1 when all the probability is on one option and 0 when it is spread evenly, and for three options it is (3 × largest probability - 1) / 2 (TypeSafe docs: confidence). A Noul has no confidence field. TypeSafe says Jev is trained for calibrated decisions (TypeSafe docs: machine learning primer), but none of the pages I downloaded reports a calibration measurement such as an expected calibration error or a reliability diagram. TypeSafe also warns that "Jev's score levels are weak in numerical calibration" (TypeSafe docs: model jaggedness).
- **Calibration as measured by others:**
  - Arize (partner) found Jev underconfident on hallucination detection, and Claude Opus 5 better calibrated than Jev, from a reliability diagram.
  - Lukassen et al. (independent, body, Table 3) measured an expected calibration error of 0.08 on pairwise preference items and 0.03 on math and science items.
  - Deußer et al. (independent, abstract only) call its choice probabilities "well calibrated" across 37 datasets.
  - Denney and DiGiuseppe (independent, abstract only) found its probabilities better calibrated than GPT-6 Luna's token probabilities but not consistently better than Qwen3.8-27B's.
  - Li et al. (independent, body, §7) found Jev near chance yet confident, with a mean top probability of 0.91, on hallucination labels for responses that had no source document to check against.
- **Weaknesses TypeSafe lists.** The model jaggedness page lists literal reading, arithmetic, counting ("does not count reliably"), dates, indirection, long state full of irrelevant detail, adversarial content in the state, contradictory instructions and criteria, and a lean toward the option that comes first in a Choice. In TypeSafe's self-consistency cookbook, 40 borderline posts were each sent 15 times. Averaged over all cutoffs from 0 to 1, each post's least stable decision changed on 4.0% of repeats, and never more than 6.7%, while every model judge tested had a post above 10% (TypeSafe docs).
- **Price, speed, and limits.** $0.042 per million input tokens, output free, and each extra question costs only its own tokens (TypeSafe pricing page). The pricing FAQ says "We can serve Jev profitably at our current prices." Reported median times are 144 ms for one question and 151 ms for 45 (TypeSafe docs: content-audit demo), 141 ms (Arize, partner), and 0.15 s and 0.25 s (Li et al. and Lukassen et al., independent). The "70ms to 500ms" range comes from Arize's introductory post (partner); I did not find it in TypeSafe's docs. Rate limits are set per organization, in tokens and requests per second, and shown in TypeSafe's console; a request over a limit gets HTTP 429, and the custom plan has higher limits (TypeSafe docs: models, errors; pricing page).
- **SDKs.** Python (`typesafe_sdk`) and JavaScript with TypeScript types (`@typesafe-ai/sdk`, for Node.js 22 or newer, ESM and CommonJS, with answer types inferred from the questions) (TypeSafe docs: SDK pages). The JavaScript docs link the SDK's source at version 0.7.0, so its API has not reached 1.0. Both SDKs retry 429 responses.
- **Access.** Langfuse's FAQ (partner) says access to TypeSafe "currently runs through a waitlist", and that Jev is also sold through OpenRouter and the Vercel AI Gateway with those services' keys.

### 5.2 What happens to the text sent to Jev

- **No training on inputs.** "We will not train or fine tune any artificial intelligence or machine learning models on your prompts or other Input" (TypeSafe privacy policy). The pricing, enterprise, and models pages say the same.
- **Retention has no fixed period.** The data processing addendum keeps customer personal data "for as long as necessary taking into account the purpose of the Processing" (Schedule I), and the privacy policy says "as long as reasonably necessary". Zero data retention is available "to companies on request" on the custom plan (TypeSafe enterprise FAQ and pricing page).
- **Location.** "All data is currently processed in the US" (TypeSafe enterprise FAQ).
- **No self-hosting.** To "Can we run Jev in our own VPC or on-premises?", the answer is "No. Jev is currently available only through our hosted API." (TypeSafe enterprise FAQ).
- **Audits.** A SOC 2 Type II report is available on request through TypeSafe's trust center (TypeSafe enterprise page). The trust center's list of subprocessors did not render without a browser, so I did not read it.
- **A contradiction.** The pricing page lists "BAA for HIPAA workloads" on the custom plan, and the enterprise FAQ says "No. We don't currently support HIPAA compliance or sign business associate agreements (BAAs)."

The enterprise and pricing FAQ answers are not in those pages' HTML; I read them in the script that renders each page.

### 5.3 Evidence on judging with it

Three independent papers measured Jev as a judge against human labels; the partner and vendor measurements are smaller or use model judges as the reference. Langfuse and Braintrust report no measurement of their own: Langfuse's blog cites Good Start Labs, and Braintrust's post cites TypeSafe's own figures of "up to 193.6× faster execution and 444.6× lower cost".

| Who measured, and their tie to TypeSafe | Task and reference | Result | What I read |
|---|---|---|---|
| Rao and Callison-Burch, independent | Rubric criteria on 9 panels from 7 benchmarks with human labels, including learner essays (ELLIPSE), assistant replies (HelpSteer2), and long answers to ELI5 questions (LFQA). Three flash-tier model judges received the same criterion texts. | Jev trailed the model judges significantly in at most 6 of 27 comparisons. On ELLIPSE, Jev's exact accuracy was 13.4%, against 51.4% for one rater predicting the other. Of the model judges' verdicts on Jev's most confident errors, 96.0% repeated Jev's answer, where independent errors would give 50.3%. | Body: Table 1, §5, Appendices G, I, and K |
| Li et al., independent | Pairwise verdicts on RewardBench, JudgeBench, HaluEval, and RM-Bench, against 16 other judges, with blinded human adjudication of the labels Jev or GPT-6 disputed. | Jev came within three points of GPT-6 "wherever a verdict can be read off the text" and trailed by 7 to 28 points on expert knowledge, code, math, and logic. On RM-Bench it was right 85.4% of the time when both answers shared a style and 76.6% when the rejected answer was the more elaborately written, a drop of 8.8 points; GPT-6 dropped 1.7. It showed no preference for the longer answer. Accepting confident verdicts and sending the rest to GPT-6 was 0.9 points more accurate than GPT-6 alone at 41% of its fee. | Abstract, introduction, §6, §7 |
| Lukassen et al., independent | CALM's bias tests on pairwise preference items, for 8 typed decision models and 7 model judges. | Jev was biased in 6 of 12 tests. Rewriting a response in an emotional tone changed 37 of 100 verdicts beyond chance, against a median of 35 for 2026 model judges. Swapping the two responses changed 8, against at most 6 for every 2026 model judge. Padding the worse response changed none; padding the better one changed 9, against a 2026 median of 14. Jev repeated 98.2% of its verdicts when a prompt was sent again. | Body: §3, §4, Figure 1, Table 3, Limitations |
| Arize (Voss), partner | Hallucination detection on RAGTruth and summary quality on SummEval, both with human labels. | With a cutoff tuned on half the data, Jev reached 87% accuracy, equal to Claude Opus 5; at a cutoff of 0.5 it reached 76% against Opus 5's 83%. On SummEval, Jev's rank correlation with the expert ratings was 0.74, Opus 5's 0.70, and one expert's against the other two 0.72. Sending Jev's least confident cases to Opus 5 changed accuracy by less than a point. Both datasets are public and may be in the models' training data. | The full post |
| Good Start Labs, an early-access customer | 6,003 rubric checks on 1,203 financial-research answers, compared with 5 model judges, with no human labels. | Jev gave the same verdict as each model judge on 86% to 92% of checks; the model judges matched each other on 88% to 95%. | The full post |
| TypeSafe, vendor | The politeness of 800 held-out Wikipedia requests, against the mean of 5 crowd raters. | Asking Jev for the rating directly gave a Spearman correlation of 0.765; 20 narrower questions combined by a fitted model gave 0.802. | The full cookbook |
| Every (Taylor), independent | Jev judging the author's own writing, according to the title. | The post is behind a sign-in. The opening I could read reports no result. | Opening only |

Abstract-only results that bear on Tenor's judges:

- Typed decision models, Jev's family among them, use fewer levels of an ordinal scale than human labels do, and finer scales make this worse (Gao et al.).
- Jev's decisions followed an option's name over the definition attached to it: when names were "yes" and "no" instead of "0" and "1", reassigning definitions to names changed up to 70.4 percentage points more decisions (Sun et al.).
- Jev degraded on rubric-based judgments, as two open models did, and its yes-or-no probabilities needed tuned cutoffs (Deußer et al.).
- A review of 28 papers from Jev's first nine days found no accuracy advantage from the typed answer itself; Jev's clear gains were speed and cost (Tang and Zheng).

**On writing quality, style, and tone,** the evidence is thin and mixed:

- **Graded writing.** The only independent measurement is ELLIPSE, learner essays scored on criteria such as cohesion and grammar from level 1 to level 5 ("native-like facility"). The raters put 36.3% of essays at levels 4 and 5, and none of the five judges in Jev's comparison, Jev's two question types and the three model judges, put more than 4.2% there. The four judges' mean quadratic-weighted kappa with the labels was 0.18, against 0.50 between raters, and Jev's confidence did not rank its errors (Spearman -0.03). The model judges did about as badly (exact accuracy 14.1% to 29.8%), so this is evidence against zero-shot judges of essay proficiency in general, not against Jev alone. The authors cannot tell whether literal reading, the raters' unstated conventions, or a reluctance to grant top levels caused it (Rao and Callison-Burch, body, §5 and Appendix G).
- **Tone and polish.** An emotional tone moves Jev about as much as it moves current model judges (Lukassen et al.), and a more elaborately written wrong answer moves Jev much more than it moves GPT-6 (Li et al.). Tenor's padding and depth scales exist to see through exactly that kind of polish (inference).
- **Positive results.** The vendor's politeness result and the partner's SummEval result are positive, but both compare Jev with the average of a crowd or a panel, not with one person.
- **The authors' own limit.** Lukassen et al. write that judgments without a reference answer "may depend more on tone and style, and our results may not carry over to them" (Limitations).

Two small user tests outside judging, event-listing moderation (Near Here: 48 of 50 expected decisions, where a model wrote the expected decisions) and spam classification (98.64% against 98.87% for a trained classifier, in the [`README.md`](https://github.com/bitnovus/jev-spam-eval/blob/a3757a1/README.md) of the `bitnovus/jev-spam-eval` repository), say nothing about writing.

### 5.4 Where it fits in Tenor

| Kind of judge | Can Jev do it? | How, and what is lost |
|---|---|---|
| Exact checks and counts of grammatical features | No, and it should not. | Code does these exactly, and TypeSafe says Jev "does not count reliably". |
| One pass-or-fail rubric judge per scale, with quoted evidence | Part of it. | A Noul with the person's rubric as its true and false criteria returns a probability of fail, and Tenor sets the cutoff. Jev cannot return the quoted evidence or the reason, which the person reads to overturn a verdict and which make a disagreement useful for rubric work. Its verdict can sit beside the model judge's but cannot replace it. |
| Phrase tagger | No for finding phrases; part for classifying them. | Jev generates no text, so it cannot quote a phrase. Given phrases the tagger found, a Choice over the fault types returns a type with probabilities. Given the response split into sentences in code, one Noul per sentence asks whether that sentence has a fault, as TypeSafe's content-audit demo does; that marks sentences, not phrases. Because option names can outweigh their definitions (Sun et al.), each fault type's name must mean in plain English what Tenor's definition says. |
| Pairwise judge | Yes, with order and tone caveats. | A Choice between two responses in the state. Jev's order effect is larger than current model judges' (8 against at most 6 verdicts in 100, Lukassen et al.), and TypeSafe says it leans toward the first option, so every pair must be asked in both orders with the probabilities averaged, as Li et al. and Lukassen et al. both recommend. The recommendation already leaves pairwise judges for padding and depth out of version 1, on the evidence in section 2.4, and Li et al.'s result on elaborate writing is a further reason. |
| A second family in a panel | It adds little. | Jev writes none of the responses, so it cannot prefer its own family's output (inference). But its errors fall where model judges' errors fall (96.0%, Rao and Callison-Burch), so it is not an independent vote. |
| Persona judge | No. | Nothing about Jev changes section 2.3. |

The first measurements in the recommendation apply to Jev as follows:

1. **Stability.** Run it three times as for the model judges, and also reorder the options of each Choice. Expect fewer changes than a model judge shows, but measure.
2. **Padding and length probes.** The same pairs apply directly. Lukassen et al. found that padding the worse response changed none of Jev's verdicts, while Li et al. found that elaborate writing swayed it, and Tenor's probes test exactly that difference.
3. **Family preference.** This does not apply to Jev, which writes no responses (inference). In its place, run a tone probe: rewrite responses the person considers good in a cheerful or frustrated tone without changing content, and count changed verdicts. The same probe is worth running on the model judges.
4. **The person's consistency with themselves.** Unchanged. It is the ceiling for Jev as for any judge.
5. **Blind random audit.** Jev's verdicts on the same 50 reviews give its two rates with Wilson intervals, at no cost in the person's time.
6. **Tagger.** If Jev classifies fault types, measure the share of accepted tags whose fault type the person kept.

The possible uses, with my assessment:

- **A cheap verdict on every response, with a model judge on a sample.** Workable, with two limits. First, Tenor's volume is small, so the saving is small. At the costs per 1,000 judgments in Lukassen et al.'s Table 3, the 840 judge calls of one run in [question 8](#question-8-how-many-judges-from-which-families-and-the-cost) cost about $0.03 with Jev, $0.26 with Claude Haiku 5.5, and $6.12 with Claude Sonnet 5.5 (computed). Tenor's prompts carry rubrics, examples, and quoted evidence, so its model-judge costs would be higher (inference). Second, a model judge run only on what Jev flags will not catch what Jev misses, because the two err in the same places: cascades gained at most 2.7 points over the best single judge (Rao and Callison-Burch, abstract). If Jev's verdicts feed an estimate, the model judge's sample must be random, and the two are combined as in [question 10](#question-10-estimating-agreement-from-few-reviews).
- **Its probability as the order of the review queue.** This fits the flagged block of [question 11](#question-11-what-goes-in-the-review-queue-and-in-what-order), never the audit, which stays random. Ordering by Jev's probability near the cutoff, or by disagreement between Jev and the model judge, shows the person the responses the judges are least sure of. It works only if Jev's probability ranks its errors on this person's reviews. It did on RAGTruth (area under the ROC curve 0.94, Arize), and it did not on ELLIPSE essays (Spearman -0.03) or on hallucination labels without a source document (0.498, Li et al.).
- **A fault-type Choice.** Cheap and narrow. The tagger already returns a fault type, so Jev's type is a second opinion, and the person's tag decisions measure whether it adds anything.
- **My addition: a quick screen while iterating on instructions.** When the person tries many instruction variants, Jev on every response gives a direction within seconds, before the model judges finish (inference). It is only as good as its measured agreement on that scale.
- **My addition: monitoring in the hosted service.** If Tenor later scores a customer's production traffic, volume and latency make Jev's price and speed matter. That is outside version 1.

Supporting Jev changes Tenor's data model: a verdict must be able to carry a probability and no evidence. The review form should show a Jev verdict as a probability without quotes, never in the place of a model judge's evidence (inference).

### 5.5 What Tenor would have to measure before relying on it

All of these use the reviews that measure the model judges:

1. **Its two rates on the blind audit, beside the model judge's,** with the same Wilson intervals. To compare the two judges, count the reviews where exactly one of them matches the person. With 10 such reviews, only a split of 9 to 1 or more lopsided is a significant difference at the 0.05 level; with 20, it takes 15 to 5 (exact binomial test, computed). At 50 reviews, Tenor will see a difference only if one judge is much worse.
2. **A cutoff fitted on reviews it is not scored on.** Jev's verdict depends on where Tenor cuts its probability. At a cutoff of 0.5, Arize's Jev was 7 points behind Opus 5; with a tuned cutoff it tied. Deußer et al. (abstract) report tuned cutoffs raising micro-F1 from 0.50 to 0.75 on one dataset. Fitting the cutoff on the same reviews that measure it overstates agreement, so fit it on the first batch of reviews and measure on later ones; Li et al. suggest about 100 local labels and the lower confidence bound of the accuracy lost. Jev therefore needs more of the person's reviews than a model judge whose pass or fail needs no cutoff (inference).
3. **Whether its probability ranks its own errors on the person's reviews,** before it orders the queue: compare its error rate in the least confident third of reviews with the most confident third, or compute the area under the ROC curve once there are 20 or more errors.
4. **Whether its errors coincide with the model judge's.** Among reviews where the model judge disagrees with the person, count the share where Jev also disagrees. A high share means Jev cannot check the model judge.
5. **Stability, option order, and the probes** in [5.4](#54-where-it-fits-in-tenor).
6. **A pinned version.** Use `jev-1.14.0`, not the `jev-latest` alias, and repeat items 1 to 3 when the version changes (Langfuse FAQ, partner; TypeSafe docs: models).

### 5.6 The three deployments

Every call sends the response text, the rubric, and any examples to TypeSafe. With Jev, Tenor sends each response to three outside companies, the agent's model provider, the judge's model provider, and TypeSafe, and to a fourth if Jev is reached through OpenRouter or the Vercel AI Gateway.

- **A laptop.** The person needs a TypeSafe key, which may mean the waitlist, or an OpenRouter or Vercel key. Nothing runs locally. Jev should be optional and off by default, so Tenor works without a third account (inference).
- **A hosted service on Railway with Clerk.** TypeSafe becomes a subprocessor of Tenor's users' text. Tenor would accept TypeSafe's data processing addendum, name TypeSafe among its own subprocessors, and send its users' text to the US. Retention has no fixed period unless Tenor buys TypeSafe's custom plan with zero data retention. All of Tenor's users would share one TypeSafe organization's rate limits (inference).
- **A company's own infrastructure.** Jev cannot run there, because TypeSafe offers it only as a hosted API. A company that allows outside model providers could still call it after its own vendor review. For a company that does not, other models accept the same request format: Langfuse's FAQ lists Strands Decider as "open weights you serve yourself". I did not read its documentation or find a measurement of it, so it is a lead, not an option. If Tenor calls Jev through a small interface that takes a System One request and a base URL, that deployment could point it at a self-hosted model or turn it off (inference).

### 5.7 Recommendation on Jev

- **Build no version-1 judge on Jev alone.** The rubric judges need quoted evidence and a reason, and the tagger needs to find phrases; Jev does neither. The one independent test on graded writing found it far from people, and at Tenor's volume the saving is a few dollars per run.
- **Run it as a hidden second judge** on two or three scales whose faults are visible in the text, such as padding, beside the model judge on every response. Store its probabilities and do not show them to the person, so the blind audit measures it without extra reviews. The cost is an adapter using the TypeScript SDK, a verdict type with a probability and no evidence, and a third vendor in the text flow, so it should be opt-in.
- **Use it in the product only after the audit supports it,** in this order: first to order the flagged block of the review queue, if its probability ranks its errors on the person's reviews; then as the verdict on every response with a model judge on a random sample, if its two rates fall within the model judge's intervals on reviews its cutoff was not fitted on.
- **Leave it out of company deployments** that do not allow outside processors.

I am least sure whether the ELLIPSE result, on learner essays graded for language proficiency, transfers in either direction to one expert's judgment of business writing, and whether Jev's sensitivity to tone, measured on rewritten pairwise items, carries over to single-response pass-or-fail questions.

## Recommendation

### Build first

1. **Exact checks for everything countable:** em dashes, banned phrases, length limits, and repeated phrases. Add measuring checks, not pass or fail, for the grammatical features in the Reinhart paper, such as present participial clauses and nominalizations, so Tenor can see whether a version of the instructions moves them. None of these needs a judge or reviews to trust; the grammatical counts need a parser such as spaCy.
2. **One rubric judge per scale for one reader,** returning pass or fail with quoted evidence and reasoning before the verdict, one criterion per call. The person writes the rubric text in their own words, and the examples come from the person's reviews, balanced between pass and fail. Choose the judge model by measured agreement, preferring a family other than the agent's.
3. **The phrase tagger,** returning a reason, the quoted phrase, and the fault type, with positions computed in code and stored as W3C quote and position selectors in code points.
4. **A review form that collects a verdict, a one-sentence reason, and tag decisions,** with a blind random audit stratum and a record of how each response reached the reviewer, as the spec's review does.
5. **A stored preference between two responses from the person.** It is the cheapest judgment for a person to give, and it checks the judges from another direction: if the rubric judges favor variant B and the person prefers variant A, a judge is missing something.

### Leave out of version 1

- **Persona judges for readers who have not reviewed anything.** A judge told to read as a product manager is a model's guess, and no study validates one. Write each other reader's preferences as explicit statements in that reader's rubric, label the judge as unvalidated, and validate it when a real person in that role reviews about 50 responses.
- **Multi-family panels as the default.** Add a panel for a scale only when a measurement shows family preference or a gain in agreement.
- **A pairwise model judge for padding or depth,** the scales where wordiness sways pairwise verdicts most. A pairwise judge for other scales can come after the rubric judges have agreement numbers, run in both orders, allowed to call a tie, and asked to assess each response before choosing.
- **Numeric scores as verdicts,** and rubrics or evaluation steps that a model writes or elaborates.
- **The reader test.** The brief proposed a judge that has only the response and answers questions the eval defines, such as "what are you being asked to do?", with the share it gets right as the score. The brief said that Shane did not see the value. I did not research it, and nothing I read makes a case for it.
- **Fine-tuned judges.** They gave the best agreement in several studies but need thousands of labels.
- **Jev as the verdict for any scale, or as the phrase tagger.** Run it as a hidden second judge instead, as [5.7](#57-recommendation-on-jev) describes.

### First measurements

These come in order. The first three need no reviews, and the fourth needs 15 to 20, so they can run before the person has spent much time.

1. **Each judge's stability.** Run each judge three times on the same responses and count the verdicts that change. A judge that disagrees with itself cannot agree with a person.
2. **Padding and length probes.** From texts the person considers good, build pairs: one version padded with words that add nothing, one with content removed. A sound padding judge fails the padded version and passes the original, and a sound depth judge fails the trimmed one. This is the design of the Judging the Judges (TMLR) study and needs no reviews.
3. **Family preference.** Generate the same scenarios with agents from two or three families, judge every response with a judge from each family, and compare pass rates. A judge that passes its own family's responses more often than the other judges do shows the bias on that scale.
4. **The person's consistency with themselves.** Re-show 15 to 20 reviewed responses, blind, at least a week later, and count changed verdicts and tags. That rate is the ceiling for every judge and shows which scales are too vague to judge.
5. **Blind random audit, 50 reviews per scale judge.** Report the person's fails and passes in the sample, the two rates with Wilson intervals, and raw agreement. With fewer than about 15 of the person's fails, report counts, not a fail-side rate.
6. **Tagger precision and recall.** Precision from accept and reject decisions; recall from 10 to 20 responses the person tags before seeing the tagger's tags. Report character-overlap F1 with and without the fault type.

### Tradeoffs

- **Pass or fail loses information.** A response that barely passes and one that passes easily look alike. The gain is a verdict whose agreement with the person can be stated, and whose threshold a reviewer can overturn. A category of fault can ride along as evidence.
- **One judge model is cheaper and simpler but exposed to family preference.** The family-preference measurement shows when that matters, at the cost of running more judges once.
- **A blind audit spends the person's time on responses that teach nothing new.** The flagged queue finds disagreements faster but cannot estimate agreement. The person's time has to cover both, and the audit share sets how fast the estimate tightens.
- **Collecting a reason with every review costs the person a sentence each time.** It is the input that most helped a personal judge, and it becomes the rubric's examples.

### What I am least sure of

- **Whether any of these results transfer to one expert judging business and technical writing.** Every study used panels, crowds, or other domains. Tenor's own measurements will replace this research quickly.
- **Whether the person's own consistency is high enough to measure judges against.** One translator matched only 29.3% of their own error spans two months later (Error Span Annotation). If the person's verdicts or tags move that much on re-review, no judge can show more than modest agreement, and the scales need rewording before the judges do.
- **The size of family preference on style judgments with current frontier models.** The family studies used open models up to 72B parameters, and the frontier-model studies used tasks without prose style.
- **The stratified-sampling result.** It comes from my simulations of three hypothetical populations, not from a source. The direction follows from how the rate is computed, but the sizes depend on the assumed rates.

## Method

I read the brief, sections 6 to 8 of the spec at commit `be8a1e4` on branch `spec/initial`, and five papers in full text. Six research agents, one per topic, searched for 2025 and 2026 work and read the papers in full text, downloaded from arXiv, ACL Anthology, W3C, and GitHub into a temporary folder outside this repo. I searched the downloaded text for most of the figures this document cites and found them. One quote an agent attributed to Brown, Cai, and DasGupta, "wastefully conservative", is a discussant's paraphrase of them, so this document quotes the authors' own sentence instead. I computed the intervals with scipy and simulated the audit sampling in Python, in the same temporary folder, and removed the folder afterwards.

For section 5, I downloaded TypeSafe's documentation as Markdown, its OpenAPI schema, its pricing, enterprise, privacy, and data processing pages, the Langfuse, Arize, and Braintrust pages on Jev, three user reports, and seven arXiv abstracts and three arXiv papers, into a second temporary folder outside this repo, and read them myself. I extracted the papers' text with `pdftotext` and searched it for the passages cited. No TypeSafe API key was set, so I made no calls to Jev. I computed the exact binomial splits and the run costs in Python in the same folder, and removed the folder afterwards.

## Sources

"Me" means I read the body. "Agent, checked" means a research agent read the body and I re-found the cited figures in the downloaded text. "Agent" means an agent read the body and I did not re-check the figures.

**The brief's sources**

| Source | Venue and version read | Read by |
|---|---|---|
| Shaib et al., [Measuring AI "Slop" in Text](https://arxiv.org/abs/2509.19163) | COLM 2026, v3, 16 Oct 2026 | Me |
| Bharadwaj et al., [Flattery, Fluff, and Fog](https://arxiv.org/abs/2506.05339) | ICLR 2026, v3, 3 Mar 2026 | Me |
| Kim and Jo, [Is GPT-4 Alone Sufficient for Automated Essay Scoring?](https://arxiv.org/abs/2407.05733) | v1, 8 Jul 2024 | Me |
| Yang et al., [JudgmentBench](https://arxiv.org/abs/2605.25240) | NeurIPS 2026 Datasets and Benchmarks, v5, 6 Nov 2026 | Me |
| Reinhart et al., [Do LLMs write like humans?](https://arxiv.org/abs/2410.16107) | PNAS, v2, 21 Aug 2025 | Me |
| [Eval Platform specification](https://github.com/shane-kercheval/eval-platform/blob/be8a1e4/docs/SPEC.md) (`docs/SPEC.md` in the `eval-platform` repository), sections 6 to 8 | Commit `be8a1e4` on branch `spec/initial` | Me |

**Judges of writing, individuals, and personas**

| Source | Venue and version read | Read by |
|---|---|---|
| Chakrabarty, Laban, Wu, [AI-Slop to AI-Polish?](https://arxiv.org/abs/2504.07532) | COLM 2025, v3 | Agent, checked |
| Chakrabarty et al., [Can AI writing be salvaged?](https://arxiv.org/abs/2409.14509) | v5, 4 Mar 2025 | Agent, checked |
| [Agreement With Humans Is Not a Property of the Judge](https://arxiv.org/abs/2611.39969) | NeurIPS 2026 workshop, v1 | Agent, checked |
| Szymanski et al., [Limitations of the LLM-as-a-Judge Approach in Expert Knowledge Tasks](https://arxiv.org/abs/2410.20266) | v1, 26 Oct 2024 | Agent, checked |
| [Evaluating Style-Personalized Text Generation](https://arxiv.org/abs/2508.06374) | v4, 1 Sep 2026 | Agent, checked |
| Hashemi et al., [LLM-Rubric](https://arxiv.org/abs/2501.00274) | ACL 2024 | Agent, checked |
| [PersonaJudge](https://arxiv.org/abs/2607.05742) | v1, 7 Jul 2026 | Agent, checked |
| [HypoEval](https://arxiv.org/abs/2504.07174) | v1, 9 Apr 2025 | Agent, checked |
| Shankar et al., [Who Validates the Validators?](https://arxiv.org/abs/2404.12272) | UIST 2024, v1 | Agent, checked |
| Gao et al., [Aligning LLM Agents by Learning Latent Preference from User Edits](https://arxiv.org/abs/2404.15269) | NeurIPS 2024, v3 | Agent, checked |
| Hu and Collier, [Quantifying the Persona Effect in LLM Simulations](https://arxiv.org/abs/2402.10811) | v2, 17 Jun 2024 | Agent, checked |
| Wang, Morgenstern, Dickerson, [LLMs that replace human participants can harmfully misportray and flatten identity groups](https://arxiv.org/abs/2402.01908) | v3, 3 Feb 2025 | Agent, checked |
| Dong et al., [Can LLM be a Personalized Judge?](https://arxiv.org/abs/2406.11657) | v1, 17 Jun 2024 | Agent, checked |

**Rubrics, examples, and verdict formats**

| Source | Venue and version read | Read by |
|---|---|---|
| Chiang and Lee, [A Closer Look into Automatic Evaluation Using LLMs](https://arxiv.org/abs/2310.05657) | v1, 9 Oct 2023 | Agent, checked |
| [CheckEval](https://arxiv.org/abs/2403.18771) | v3, 31 Oct 2025 | Agent, checked |
| [TICK](https://arxiv.org/abs/2410.03608) | v1, 4 Oct 2024 | Agent, checked |
| Stureborg et al., [LLMs are Inconsistent and Biased Evaluators](https://arxiv.org/abs/2405.01724) | v1, 2 May 2024 | Agent, checked |
| Huynh et al., [Quantifying the Statistical Effect of Rubric Modifications on Human-Autorater Agreement](https://arxiv.org/abs/2605.06283) | v1, 7 May 2026 | Agent, checked |
| [ResearchRubrics](https://arxiv.org/abs/2511.07685) | v1, 10 Nov 2025 | Agent, checked |
| [Agreement Without Alignment](https://arxiv.org/abs/2610.13303) | v1, 9 Oct 2026 | Agent, checked |
| [Your Judge Inherits Your Prompt](https://arxiv.org/abs/2611.26881) | v1, 19 Nov 2026 | Agent, checked |
| [How Much Do LLM-as-a-Judge Design Choices Matter?](https://arxiv.org/abs/2610.05094) | v1, 4 Oct 2026 | Agent, checked |
| [Grading Scale Impact on LLM-as-a-Judge](https://arxiv.org/abs/2601.03444) | v1, 6 Jan 2026 | Agent, checked |
| [Rating Roulette](https://arxiv.org/abs/2510.27106) | v1, 31 Oct 2025 | Agent, checked |
| Husain and Shankar, [AI Evals FAQ](https://hamel.dev/blog/posts/evals-faq/evals-faq.pdf) | 18 Sep 2026, practitioner advice | Agent |

**Pairwise judging and length**

| Source | Venue and version read | Read by |
|---|---|---|
| Tripathi et al., [Pairwise or Pointwise?](https://arxiv.org/abs/2504.14716) | COLM 2025, v2 | Agent, checked |
| Jeong et al., [The Comparative Trap](https://arxiv.org/abs/2406.12319) | v4, 18 Apr 2025 | Agent, checked |
| Zheng et al., [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) | NeurIPS 2023, v4 | Agent, checked |
| Liu et al., [Aligning with Human Judgement: The Role of Pairwise Preference (PairS)](https://arxiv.org/abs/2403.16950) | COLM 2024, v5 | Agent, checked |
| Anand, [Ask Which, Not How Good](https://arxiv.org/abs/2609.27787) | v1, 17 Aug 2026 | Agent, checked |
| Xu et al., [Am I More Pointwise or Pairwise?](https://aclanthology.org/2026.findings-emnlp.1444.pdf) | Findings of EMNLP 2026 | Agent |
| Dubois et al., [Length-Controlled AlpacaEval](https://arxiv.org/abs/2404.04475) | v2, 10 Mar 2025 | Agent, checked |
| Saito et al., [Verbosity Bias in Preference Labeling by LLMs](https://arxiv.org/abs/2310.10076) | v1, 16 Oct 2023 | Agent, checked |
| Hu et al., [Explaining Length Bias in LLM-Based Preference Evaluations](https://arxiv.org/abs/2407.01085) | v5, 4 Sep 2025 | Agent, checked |
| Soumik, [Judging the Judges: Bias Mitigation Strategies in LLM-as-a-Judge Pipelines](https://arxiv.org/abs/2604.23178) | TMLR 06/2026, v2 | Agent, checked. Its §4 summary says judges were negative on filler expansions "across all models", which its own §4.1.1 numbers contradict; I cite the numbers. |

**Own-family preference and panels**

| Source | Venue and version read | Read by |
|---|---|---|
| Panickssery et al., [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076) | v1, 15 Apr 2024 | Agent |
| Wataoka et al., [Self-Preference Bias in LLM-as-a-Judge](https://arxiv.org/abs/2410.21819) | v2, 21 Jun 2025 | Agent, checked |
| Pombal et al., [Self-Preference Bias in Rubric-Based Evaluation of LLMs](https://arxiv.org/abs/2604.06996) | COLM 2026, v3 | Agent, checked |
| [Who Judges Matters: Family-Conditioned Preference in LLM-as-Judge Panels](https://arxiv.org/abs/2609.17857) | v1, 15 Sep 2026 | Agent, checked |
| [Self- and Other-Labels Induce Bidirectional Bias in LLM Judges](https://arxiv.org/abs/2608.18091) | v3, 16 Oct 2026 | Agent, checked |
| Verga et al., [Replacing Judges with Juries (PoLL)](https://arxiv.org/abs/2404.18796) | v2, 1 May 2024 | Agent, checked |
| [Nine Judges, Two Effective Votes](https://arxiv.org/abs/2605.29800) | v1, 28 May 2026 | Agent, checked |
| Hossain et al., [Agreement Overstates Evidence](https://arxiv.org/abs/2609.22512) | v1, 18 Sep 2026 | Agent, checked |

**Phrase tagging and anchoring**

| Source | Venue and version read | Read by |
|---|---|---|
| Kasner et al., [LLMs as Span Annotators](https://arxiv.org/abs/2504.08697) | v4, 2 Feb 2026 | Agent, checked |
| Kocmi et al., [Error Span Annotation](https://arxiv.org/abs/2406.11580) | v2, Oct 2024 | Agent, checked |
| Zouhar, Kocmi, Sachan, [AI-Assisted Human Evaluation of Machine Translation](https://arxiv.org/abs/2406.12419) | v3, Jan 2025 | Agent, checked |
| Semin, Dušek, Kasner, [Strategies for Span Labeling with LLMs](https://arxiv.org/abs/2601.16946) | v2, 8 Jul 2026 | Agent, checked |
| Almaghout, Federmann, Gao, [LLMs for MT Quality Annotation](https://arxiv.org/abs/2610.10918) | v1, 7 Oct 2026 | Agent, checked |
| W3C, [Web Annotation Data Model](https://www.w3.org/TR/annotation-model/) | Recommendation, 23 Feb 2017 | Agent, checked |
| Hypothesis, [`match-quote.ts`](https://github.com/hypothesis/client/blob/c2d2e73/src/annotator/anchoring/match-quote.ts) in the `hypothesis/client` repository | Commit `c2d2e73`, the latest change to the file on `main` when read on 2026-12-06 | Agent, checked |

**Statistics and sampling**

| Source | Venue and version read | Read by |
|---|---|---|
| Brown, Cai, DasGupta, [Interval Estimation for a Binomial Proportion](https://projecteuclid.org/euclid.ss/1009213286) | Statistical Science 16(2), 2001 | Agent, checked |
| Gwet, [Computing inter-rater reliability and its variance in the presence of high agreement](https://agreestat.com/papers/bjmsp2008_interrater.pdf) | BJMSP 61, 2008 | Agent, checked |
| Collot et al., [Balanced Accuracy: The Right Metric for Evaluating LLM Judges](https://arxiv.org/abs/2512.08121) | EACL 2026 Industry Track, v2 | Agent, checked |
| Angelopoulos et al., [Prediction-Powered Inference](https://arxiv.org/abs/2301.09633) | v4, 9 Nov 2023 | Agent, checked |
| Dorner, Nastl, Hardt, [Limits to scalable evaluation at the frontier](https://arxiv.org/abs/2410.13341) | v4, 17 Aug 2026 | Agent, checked |
| Lee et al., [How to Correctly Report LLM-as-a-Judge Evaluations](https://arxiv.org/abs/2511.21140) | ICML 2026, v4 | Agent, checked |
| Fiedler, [Bias and Uncertainty in LLM-as-a-Judge Estimation](https://arxiv.org/abs/2605.06939) | v1, 7 May 2026 | Agent, checked |
| Kossen et al., [Active Testing](https://arxiv.org/abs/2103.05331) | v2, 14 Jun 2021 | Agent, checked |
| Liu et al., [Active Testing of LLMs via Approximate Neyman Allocation](https://arxiv.org/abs/2605.10075) | v2, 18 May 2026 | Agent, checked |

Found but not read, and worth reading next: [When Does Persona Prompting Actually Help?](https://arxiv.org/abs/2605.29420) for persona judges, and Zrnic and Candès's "Active Statistical Inference" for choosing reviews without biasing the estimate.

**TypeSafe's Jev (section 5)**

All read by me. "Body" means I read the cited sections of the paper's text; "abstract" means I read only the abstract.

| Source | Tie to TypeSafe | Version or date read | Read |
|---|---|---|---|
| TypeSafe, [documentation](https://docs.typesafe.ai/introduction): introduction, System One, state, primitives (Choice, Score, Noul, advanced), confidence, machine learning primer, models, model jaggedness, API reference, errors, SDK and JavaScript SDK, changelog, legal, self-consistency and politeness cookbooks, verify-LLM-outputs cookbook, content-audit demo | Vendor | Read 2026-12-06; `jev-1.14.0` current | Full pages |
| TypeSafe, [OpenAPI schema](https://api.typesafe.ai/openapi.json) | Vendor | Read 2026-12-06 | Full |
| TypeSafe, [pricing](https://typesafe.ai/pricing) and [enterprise](https://typesafe.ai/enterprise) pages, with their FAQ answers | Vendor | Read 2026-12-06 | Full, FAQ answers from the page script |
| TypeSafe, [privacy policy](https://typesafe.ai/legal/privacy) and [data processing addendum](https://typesafe.ai/legal/data-processing) | Vendor | Read 2026-12-06 | Sections on use, retention, and transfers |
| Langfuse, [Decision model evaluators](https://langfuse.com/docs/evaluation/evaluation-methods/decision-models), [How do I use TypeSafe Jev?](https://langfuse.com/faq/all/decision-model-typesafe-jev), [How do I use System One-compatible decision models?](https://langfuse.com/faq/all/decision-model-system-one), [Jev as a judge](https://langfuse.com/changelog/2026-09-22-jev-as-a-judge), [Using TypeSafe's Jev for evals](https://langfuse.com/blog/2026-09-18-using-typesafes-jev-for-evals) | Partner | Read 2026-12-06 | Full |
| Arize, [Decision Judge](https://arize.com/docs/ax/evaluate/jev-as-a-judge), [TypeSafe integration](https://arize.com/docs/ax/security-and-settings/integrations-playground/typesafe), [Evaluate production traces with Jev-as-a-Judge](https://arize.com/blog/arize-ax-jev-as-a-judge/), [Can decision models replace LLM judges?](https://arize.com/blog/typesafe-jev-llm-judge/), [Jev vs. LLM-as-a-Judge: Accuracy and cost benchmarks](https://arize.com/blog/jev-as-a-judge/), [Real-time LLM guardrails with Jev](https://arize.com/blog/llm-guardrails-jev/) | Partner | Read 2026-12-06 | Full |
| Braintrust, [Eval agent responses with Jev](https://www.braintrust.dev/blog/evaluate-agent-responses-with-jev) | Partner | Read 2026-12-06 | Full |
| Good Start Labs, [Verification is the bottleneck](https://goodstartlabs.com/research/verification-is-the-bottleneck) | Early-access customer | 15 Sep 2026 | Full |
| Taylor, [Mini-Vibe Check: TypeSafe's Jev Judged Everything I've Written in 0.7 Seconds](https://every.to/also-true-for-humans/mini-vibe-check-typesafe-s-jev-judged-everything-i-ve-written-in-0-7-seconds) | Independent | Read 2026-12-06 | Opening only; the rest needs a sign-in |
| Near Here, [Testing TypeSafe Jev, Mistral and Gemini for local event validation](https://nearhere.events/blog/typesafe-jev-mistral-gemini-event-validation) | Independent user | 16 Sep 2026 | Full |
| [`jev-spam-eval` README](https://github.com/bitnovus/jev-spam-eval/blob/a3757a1/README.md) | Independent user | Commit `a3757a1`, the latest change to the file on `main` when read on 2026-12-06 | Full |
| Lukassen et al., [Cheap, Consistent, Calibrated, but Biased? Typed Decision Models as Judges](https://arxiv.org/abs/2610.18122) | Independent | v1, 13 Oct 2026 | Body: §1 to §5, Figure 1, Table 3, Limitations |
| Rao and Callison-Burch, [Decision Models vs. LLMs as Rubric Judges](https://arxiv.org/abs/2609.29769) | Independent | v3, 13 Oct 2026 | Body: §3.3, §5, Table 1, Appendices G, I, K |
| Li et al., [JEV-as-a-Judge: Accept When Confident, Escalate When Unsure](https://arxiv.org/abs/2609.26550) | Independent | v6, 29 Oct 2026 | Body: introduction, §6, §7 |
| Gao et al., [More Choices, Fewer Decisions: Ordinal-Scale Bias in JEV-like Direct-Decision Models](https://arxiv.org/abs/2609.38827) | Independent | v2, 14 Oct 2026 | Abstract |
| Sun et al., [Type-Safe Is Not Error-Free](https://arxiv.org/abs/2609.26758) | Independent | v3, 8 Oct 2026 | Abstract |
| Deußer et al., [Evaluating and Benchmarking the System One Model Jev](https://arxiv.org/abs/2609.37647) | Independent | v2, 29 Oct 2026 | Abstract |
| Denney and DiGiuseppe, [JEV versus LLMs: Accuracy, Cost and Calibration on Seven Political Science Replications](https://arxiv.org/abs/2610.06625) | Independent | v2, 6 Oct 2026 | Abstract |
| Tang and Zheng, [Typed Decision Models: An Early Evidence Audit and Evaluation Checklist](https://arxiv.org/abs/2609.32160) | Independent | v1, 26 Sep 2026 | Abstract |

Found but not read: [Labels Override Definitions in Jev-Style Typed Decision Models](https://arxiv.org/abs/2610.02586), whose abstract locates the option-name effect in how open models render each option rather than in the model, and Strands Decider's documentation, for a self-hosted model that accepts the System One request format.
