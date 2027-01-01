# Existing products and what Tenor should borrow

No product found does what Tenor is for. Tenor tests an agent's writing instructions against one reader's preferences, using a person's blind reviews to measure and correct the judges. Every part of that loop exists somewhere, but in separate products, and none of them treats the reader as something a judge scores for. This document answers open question 17 in Shane's original brief, since removed from the repository (the brief): whether an existing product already does what Tenor is for, and what Tenor should borrow. It was researched on 2026-12-06 and covers:

- the six general eval platforms: promptfoo, Braintrust, LangSmith, Langfuse, DeepEval with Confident AI, and Arize Phoenix;
- products closer to Tenor's purpose: writing-style and brand-voice tools, tools that learn one person's preferences, tools that evaluate writing for a reader, and rule sets for signs of AI writing;
- tools for aligning a model judge with a person's labels;
- tools for testing instructions for coding agents;
- open-source annotation tools Tenor could reuse.

## How claims are marked

- **(run)** means I ran a command on this machine and saw the result: a `curl` of a docs page or a `gh api` call.
- **(read: link)** means a research agent working for me read that page, source file, or paper on 2026-12-06.
- **(search summary)** or **(vendor page)** means only a search-result summary or a marketing page supports the claim.
- **(unverified)** means nobody checked it.
- **(inference)** marks my own reasoning from the sourced facts.

Where a feature is "not found", the research agent searched that product's docs and, for open-source products, its source code for the feature's usual names. A "not found" for a closed product means its docs do not describe the feature. A feature can exist in a closed product's UI without being documented.

## Summary

1. **No product runs Tenor's loop.** The brief's claim that none is built around a person comparing responses to record their own writing preferences holds, now on about 40 products and several dozen searches instead of two. The pieces exist in separate places:
   - Langfuse (MIT) has annotation queues, judge-versus-person agreement with Cohen's kappa, and comments on a selected range of text.
   - Potato (GPL-3.0) has blind labeling, span labels with model pre-labels that a person accepts or rejects, pairwise preference, and judge agreement.
   - EvalGen, in ChainForge (MIT), measures agreement with the same two rates the brief proposes: of the responses the person passed, the share the judge passed, and of the responses the person failed, the share the judge failed.
   - Markup AI (proprietary) returns writing issues with their position in the text and a reason, and has an agent that reads text as a configured persona.
   - Claude Code's `claude plugin eval`, Anthropic's skill-creator, and agent-harness-eval run a coding agent with and without its instructions.
2. **The brief's table needs corrections.**
   - promptfoo's row is right, and it should add that a person can override a verdict.
   - The row "DeepEval, OpenAI Evals, Langfuse, Mastra" is out of date. OpenAI's hosted Evals shut down on 2026-11-30 and `openai/evals` is unmaintained, and Langfuse measures judge agreement.
   - Two rows the brief marked as checked also changed: agents-md-evals is archived, and `claude plugin eval` loads no `CLAUDE.md`.
3. **Tenor can borrow formats and methods, but no codebase to build on.**
   - The candidates to copy are Vale's rule format for exact checks, EvalGen's agreement rates, and Phoenix's judge-alignment skill for revising a rubric.
   - For storing a phrase tag, Langfuse and Recogito both keep character offsets, and Recogito also keeps the quoted text.
   - For pairwise judging, DeepEval's `ArenaGEval` hides names and randomizes position.
   - For running coding agents, promptfoo's coding-agent providers and agent-harness-eval.
   - Found nowhere: the reader as a first-class object that judges score for and that agreement is measured per; a review queue that mixes a random blind sample with the cases most likely to be wrong; and any test of how instructions change a coding agent's writing.
4. **My view:** Tenor is different enough to build, and the difference is in the method and its defaults, not in any one feature. Details are in [My view](#my-view).

## 1. What the general eval platforms offer

| Part of Tenor's loop | promptfoo | Braintrust | LangSmith | Langfuse | DeepEval with Confident AI | Arize Phoenix |
|---|---|---|---|---|---|---|
| A person reviews or overrides a judge's verdict | Yes: Pass, Fail, Score, or Comment on each cell of the free viewer, with the judge's result kept. | A person adds a separate human score. No override found. | Yes: "Make correction" on an evaluator's score. | A person adds a score in an annotation queue, with the judge's score shown read-only beside it. | Yes, in paid Confident AI: the reviewer marks a verdict Correct or Incorrect. | A person adds an annotation beside the judge's. No queue in Phoenix; Arize AX has one. |
| Agreement between the judge and the person | Not computed. The guide compares labels with `jq`. | Not found. | Percent agreement only, in Align Evaluator. | Cohen's kappa, F1, percent agreement, and a confusion matrix, in Score Analytics (beta). | Percent aligned, split into too lenient and too strict, with a confusion matrix. | Not in the UI. Its judge-alignment skill computes recall, false-positive rate, precision, and kappa. |
| Review without seeing the judge's verdict | Partly: the reviewer can hide pass/fail indicators and reasons. | Other reviewers' scores are hidden. Whether the judge's score is hidden is not documented. | Other reviewers' feedback is hidden. Whether the judge's score is hidden is not documented. | No: the queue shows judge scores while the person scores. | No: evaluator results appear beside each item. | No. |
| Corrections revise the judge | No: the rubric is edited by hand. | Loop, Braintrust's built-in agent, rewrites a scorer when asked. | Corrections become few-shot examples automatically; prompt edits are manual. | An MIT agent skill proposes prompt edits from mismatches, and the person approves them. | Error Analysis proposes evaluator changes, and a person applies them. | An Apache-2.0 skill rewrites the rubric and scores it on held-out records. |
| Responses side by side across versions | Yes: one column per prompt and provider. | Yes: experiment diff mode and the playground grid. | Yes: the comparison view and the playground. | Yes: the compare view against a baseline run. | Yes, in Confident AI: Arena and Experiments. | Yes: the two-lane compare view. |
| Hiding which version produced a response | Not found. | Not found. | Not documented. | Not found. | Experiments hide "contestant details" until a person clicks the column header; how much they hide is unclear. | Not found. |
| A person records which of two responses is better | No: `select-best` is graded by a model. | Yes: a Pairwise card answered "Base" or "Comparison", so not blind. | Yes: pairwise annotation queues. | Not found. | No: `ArenaGEval` is graded by a model. | Not found. |
| A person marks a phrase in a response | No: "Highlight" flags a whole cell. | Not found. A team could build it as a custom view. | Not found. | Yes: inline comments on a selected character range, through the UI only. | Not found. | Not found. |
| A judge marks a phrase in a response | Not found. | Not for scorers. Loop's Patterns findings highlight the text they cite. | Not found. | Not found. | Not found. | Not found. |
| Defining the reader a response is judged for | Not found. Only simulated users. | Not found. | Not found. Only simulated users. | Not found. | Not found. Its "Personas" are simulated users. | Not found. |
| Testing coding-agent instructions | Claude Agent SDK and Codex SDK providers, with an example that compares two versions of a skill. | Traces Claude Code and Codex, including skill loads. No comparison of instruction versions. | Traces them. Its MIT `skills-benchmarks` repo compares sets of skills in Docker. | Traces them, versions skills, and has an example that compares no skill with two skill versions. | Traces the Claude Agent SDK only. | Traces them. Its Prompt Learning library optimizes `CLAUDE.md` and Cline's rules. |
| License of these features | MIT, all of them. | Closed platform. SDKs and `autoevals` are MIT or Apache-2.0. | Closed platform. SDKs and `openevals` are MIT. | MIT, all of them; only the `ee/` directories are licensed. | Closed platform. DeepEval, including `GEval` and `ArenaGEval`, is Apache-2.0. | Server and UI under Elastic License 2.0; clients and skills Apache-2.0. |

A "simulated user" is a model that plays the person talking to the agent in a multi-turn test. It is not the reader whose preferences a judge applies.

### Details and sources

**promptfoo.**
- **Overriding a verdict:** the viewer's cell actions are Pass, Fail, Score, and Comment. A rating is stored as an assertion of type `human` with the reason "Manual result (overrides all other grading results)", and the judge's results stay in the record (read: [promptfoo web UI](https://www.promptfoo.dev/docs/usage/web-ui/), source `src/app/src/pages/eval/components/ResultsTable.tsx`).
- **Agreement:** the LLM-as-a-judge guide has you put an `expected_label` in each test's metadata and compare it to the judge with `jq`, aiming for "agreement is >90%" (read: [promptfoo LLM-as-a-judge guide](https://www.promptfoo.dev/docs/guides/llm-as-a-judge/)).
- **Coding agents:** the `anthropic:claude-agent-sdk` provider loads no `CLAUDE.md` unless `setting_sources` asks for it. The repository example `skill-comparison` defines two providers whose working directories hold different versions of a `SKILL.md` (read: [Claude Agent SDK provider](https://www.promptfoo.dev/docs/providers/claude-agent-sdk/), [skill-comparison example](https://github.com/promptfoo/promptfoo/tree/main/examples/claude-agent-sdk/skill-comparison)).

**Braintrust.**
- **Blind reviews:** the setting hides other reviewers' work, and the docs say it is for "measuring agreement between annotators" (read: [Braintrust multiple reviewers](https://docs.braintrust.dev/annotate/human-review/multiple-reviewers)).
- **No agreement metric:** searching the human review, LLM-as-a-judge, scorer, and Loop pages and the full changelog for "agree", "kappa", "precision", "recall", "calibrat", and "align" found none.
- **Revising a scorer with Loop:** the docs give a prompt asking Loop to "Identify disagreements or ambiguous criteria, test a revised rubric on the same examples" (read: [Braintrust write scorers](https://docs.braintrust.dev/evaluate/write-scorers#optimize-with-loop)).
- **Pairwise scoring:** an answer of "Base" or "Comparison" adds up to a win rate (read: [Braintrust compare experiments](https://docs.braintrust.dev/evaluate/compare-experiments#pairwise-scoring)).
- **Custom views** are React components that receive evidence as `{ spanId, field, terms }` and can write to span metadata (read: [Braintrust custom views](https://docs.braintrust.dev/annotate/custom-views)).

**LangSmith.**
- **Align Evaluator:** its score "is the percentage of examples where the evaluator's judgment matches that of the human expert" (read: [LangSmith improve judge](https://docs.langchain.com/langsmith/improve-judge-evaluator-feedback)).
- **Few-shot evaluators** insert corrections into the judge prompt, 5 by default (read: [LangSmith few-shot evaluators](https://docs.langchain.com/langsmith/create-few-shot-evaluators)).
- **Pairwise annotation queues** pair runs from exactly two experiments, with Run A on the left (read: [LangSmith annotation queues](https://docs.langchain.com/langsmith/annotation-queues#pairwise-annotation-queues)).
- **Pairwise LLM evaluators** have a `randomize_order` option that defaults to False (read: [LangSmith pairwise](https://docs.langchain.com/langsmith/evaluate-pairwise)).
- **Feedback** has no field for a text range (read: [LangSmith feedback format](https://docs.langchain.com/langsmith/feedback-data-format)).
- **"Evaluating Skills":** LangChain's blog post of 2026-03-05 measured whether Claude Code invoked a skill and completed steps, not its writing (read: [Evaluating Skills](https://www.langchain.com/blog/evaluating-skills)).

**Langfuse.**
- **Score Analytics** compares two scores on the same object and reports Pearson, Spearman, MAE, and RMSE for numeric scores, and Cohen's kappa, F1, and "Overall Agreement" for categorical ones (run: `curl` of [Langfuse score analytics](https://langfuse.com/docs/evaluation/scores/score-analytics)).
- **The queue's scoring panel** lists other scores as "Read-only" beside the person's (read: source `web/src/features/annotation-queues/components/shared/AnnotationDrawerSection.tsx`).
- **Inline comments** store `dataField` (a JSON path) and `rangeStart` and `rangeEnd` in UTF-16 units, and are marked "detached" when the underlying data changes (read: [Langfuse inline comments changelog](https://langfuse.com/changelog/2026-01-07-inline-comments-on-trace-io), source `packages/shared/prisma/schema.prisma`). The public comments API does not accept the range fields, so a judge could not write one (read: source `web/src/features/public-api/types/comments.ts`).
- **Corrections:** a person can store a corrected output as a score of type `CORRECTION`, which is Tenor's rewrite (read: [Langfuse corrections](https://langfuse.com/docs/observability/features/corrections)).
- **The judge-calibration skill** runs the judge over a labeled dataset, shows mismatches, and proposes edits for the person to approve, without a held-out set (read: [Langfuse calibration skill guide](https://langfuse.com/guides/llm-as-a-judge-calibration-skill)).
- **Skill testing:** Langfuse tests its own skill with Harbor, an open-source framework that runs coding agents in containers. Each job compares no skill, the `production` version, and the `staging` version (read: [Engineering the Langfuse skill](https://langfuse.com/blog/2026-12-03-engineering-the-langfuse-skill)).
- **What the features need:** a server with Postgres, ClickHouse, Redis, and S3-compatible storage. The annotation and compare UIs are part of one Next.js app and cannot be lifted out (read: [Langfuse self-hosting](https://langfuse.com/self-hosting), source).

**DeepEval with Confident AI.**
- **Eval Alignment** "treats the human as ground truth" and reports percent aligned and a confusion matrix (read: [Confident AI eval alignment](https://www.confident-ai.com/docs/human-in-the-loop/eval-alignment)).
- **Error Analysis** groups reviewers' feedback into failure modes and proposes evaluator changes (read: [Confident AI error analysis](https://www.confident-ai.com/docs/human-in-the-loop/error-analysis)).
- **`ArenaGEval`** is a "blinded, randomized positioned, n-pairwise LLM-as-a-Judge" (read: [DeepEval Arena G-Eval](https://deepeval.com/docs/metrics-arena-g-eval)).
- **Experiments:** "Confident AI intentionally hides contestant details unless you explicitly click on the top of each column" (read: [Confident AI experiments](https://www.confident-ai.com/docs/llm-evaluation/experiments)).
- **What is paid:** DeepEval has only a terminal viewer, so human review needs the paid platform (read: [DeepEval CLI](https://deepeval.com/docs/command-line-interface), [Confident AI pricing](https://www.confident-ai.com/pricing), vendor page).

**Arize Phoenix.**
- **No annotation queue:** Phoenix's own comparison table marks annotation queues as missing from Phoenix and present in Arize AX (read: [Phoenix comparison FAQ](https://arize.com/docs/phoenix/resources/frequently-asked-questions/braintrust-open-source-alternative-llm-evaluation-platform-comparison)).
- **The `phoenix-judge-alignment` skill** (Apache-2.0) does the following (read: [skill source](https://github.com/Arize-ai/phoenix/tree/main/skills/phoenix-judge-alignment)):
  - joins human labels to the judge's results on the same records;
  - holds out a stratified 20 to 33% of records, or uses cross-validation on small sets;
  - rewrites the rubric from the disagreements, taking few-shot examples only from the tuning records;
  - scores the final judge once on the held-out records.
- **Prompt Learning** (Elastic License 2.0) rewrites a prompt from natural-language feedback. A Phoenix cookbook applies it to Cline's `.clinerules` (read: [Phoenix prompt learning cookbook](https://arize.com/docs/phoenix/cookbook/prompt-engineering/optimizing-coding-agent-prompts-prompt-learning)), and an Arize blog post applies it to `CLAUDE.md` (search summary: [CLAUDE.md best practices](https://arize.com/blog/claude-md-best-practices-learned-from-optimizing-claude-code-with-prompt-learning/)).

## 2. Products closer to Tenor's purpose

### Writing style, tone, and brand voice

- **Markup AI (formerly Acrolinx)** is the commercial product with the most overlap.
  - **Problems in the text:** its API returns each issue with `position` (`start`, `end`, `text`), `category`, `explanation`, `suggestion`, `severity`, and `confidence`. The docs' example flags "we think this might help" as "Hedged phrasing undercuts the confident voice." (read: [Markup AI MCP](https://docs.markup.ai/mcp.md)).
  - **A reader:** a `persona` agent reads "content through a target persona's lens", but the persona's fields are not documented (read: [Markup AI persona agent](https://docs.markup.ai/agents/persona)).
  - **Signs of AI writing:** an `ai_voice_detector` flags clichéd phrases and uniform rhythm by passage (read: [AI voice detector](https://docs.markup.ai/agents/ai-voice-detector)).
  - **Automation:** it runs through a REST API, an MCP server, and an Apache-2.0 GitHub Action (read: [content guardian action](https://github.com/markupai/content-guardian-action)).
  - **Missing from the public docs:** learning from a person's edits or ratings, and any measure of agreement with a person.
  - It is proprietary, with prices given only through sales (vendor page: [Markup AI pricing](https://markup.ai/pricing/)).
- **Writer, Grammarly, and Jasper** define style guides, brand tones, or voices from samples, mainly to generate or rewrite text inside their own editors.
  - Writer's API for checking text against a style guide is being deprecated (search summary).
  - Grammarly's Writing Score API returns a general score without issue positions or the style guide (read: [Grammarly Writing Score API](https://developer.grammarly.com/writing-score-api.html)).
  - Jasper's API creates voices but does not score text against them (read: [Jasper create tone](https://developers.jasper.ai/reference/createtone)).
- **Sitecore Brand Review** scores text from 1 to 5 against sections of a brand kit through a REST API (read: [Sitecore changelog](https://doc.sitecore.com/changelog/sitecoreai/19012026/brand-review-rest-api-for-ai-powered-brand-compliance)).
- **Adobe GenStudio** reports the share of brand guidelines a variant passes (read: [Adobe brand validation](https://experienceleague.adobe.com/en/docs/genstudio-for-performance-marketing/user-guide/guidelines/brand-validation)).
- Neither Sitecore nor Adobe marks phrases.

### Learning one person's preferences

- **RightBlogger** turns thumbs up or down, with a comment, into a per-project style guide that the person can "see, edit, or remove every rule it learned" (read: [RightBlogger AI learning](https://rightblogger.com/help/ai-learning)). The rules steer generation and are not used to evaluate anything.
- **Writer's Loop** (MIT) is an agent skill that learns "from user decisions, not from raw AI drafts" and stores a decision journal and a `prefs.md` (read: [Writer's Loop README](https://raw.githubusercontent.com/xxsang/writers-loop/main/README.md)). It is the closest open-source match to Tenor's capture of preferences, and it neither scores responses nor measures agreement.
- **Spiral** (from Every) builds a writing style from samples and evaluates it by having a judge pick the generated draft out of a "blind lineup" of the user's real writing (vendor page: [Spiral 4.0](https://every.to/on-every/spiral-4-0-goes-agent-native)).
- **Research:**
  - LAMP (CHI 2025) has professional writers edit 1,057 model-written paragraphs under a 7-category taxonomy of faults such as "clichés" and "unnecessary exposition". This is the closest published analog to Tenor's fault types (read: [LAMP abstract](https://arxiv.org/abs/2409.14509)).
  - PRELUDE/CIPHER infers a written description of a user's preference from the user's edits (search summary: [PRELUDE](https://arxiv.org/abs/2404.15269)).

### Evaluating writing for a reader

- **Grammarly Reader Reactions** lets the user pick a reader, such as a manager or a custom audience, and reports what that reader will remember and ask. It runs only in Grammarly's editor (read: [Grammarly Reader Reactions](https://support.grammarly.com/hc/en-us/articles/38552519578893)).
- **Research:**
  - A study of writer-defined AI personas found the feedback helpful but "often verbose and unspecific" (read: [abstract](https://arxiv.org/abs/2309.10433v2)).
  - LLM-Rubric calibrates a judge to individual annotators (search summary: [LLM-Rubric](https://arxiv.org/abs/2501.00274)).
  - Apple's "Evaluating the Evaluators" (NeurIPS 2026 workshop) found that comparing two responses gave more consistent judgments of personalized style than scoring each alone (read: [Apple ML research](https://machinelearning.apple.com/research/evaluating-evaluators-llm-judges)). That supports the brief's proposed pairwise judge.

### Rule sets for signs of AI writing

- **Vale** (MIT) is a prose linter with YAML rules of 12 types, among them `existence`, `substitution`, `occurrence`, `metric`, and `readability`. It layers project configuration through glob sections in `.vale.ini`, outputs JSON, and documents a Claude Code hook (read: [Vale checks](https://docs.vale.sh/checks/existence), [Vale config](https://docs.vale.sh/topics/.vale.ini), [Vale CLI](https://docs.vale.sh/topics/cli), [Vale for agents](https://docs.vale.sh/guides/agents.md)). Vale has no notion of a reader, so a set of rules per reader would be a separate style chosen by configuration (inference).
- **Rule packages for AI writing:**
  - Vale's "Voices" package turns writing instructions for agents into rules such as `Direct.Hedging` (read: [Vale Voices](https://vale.sh/blog/voices)).
  - AiTells (MIT) is a Vale package of 17 rules (read: [vale-ai-tells](https://github.com/krishnasunkam/vale-ai-tells)).
  - dslop (Apache-2.0) adds statistical checks on how much sentence length varies (read: [dslop](https://github.com/aaazzam/dslop)).
  - agent-style (MIT code, CC BY 4.0 rules) has a `--compare a.md b.md` that reports the change per rule between two drafts (read: [agent-style](https://github.com/yzhao062/agent-style)).
- **Other linters:** proselint (BSD-3-Clause) and write-good (MIT) return each match's position (read: [proselint](https://github.com/amperser/proselint), [write-good](https://github.com/btford/write-good)).

### Aligning a model judge with a person's labels

| Tool | What the person labels | Agreement reported | Review blind to the judge | How the judge changes | License |
|---|---|---|---|---|---|
| EvalGen, in ChainForge | Thumbs up or down on whole outputs. | Coverage (share of person-failed outputs the judge fails) and false failure rate (share of person-passed outputs the judge fails). | Yes: the grading screen hides evaluator results. | It picks among generated candidate checks; the person edits the criteria. | MIT |
| AlignEval (Eugene Yan) | Pass or fail. | Precision, recall, F1, Cohen's kappa. | Labels come before any judge exists. | The person edits criteria; an optimizer raises F1 on a dev split and reports a test split. | No license file; last push 2024-11-09 (run: `gh api`). |
| MLflow `align()` | Ratings with a rationale. | None built in. | No: reviewers see the judge's assessments. | MemAlign (default) distills guidelines from rationales; SIMBA and GEPA optimize the prompt. | Apache-2.0 |
| Kiln | 1 to 5 stars or pass/fail. | Kendall tau, Spearman, Pearson, MAE. | Not stated. | The person compares judges and edits instructions. | MIT library; app is source-available. |
| Potato | Categories, spans, free text. | Cohen's kappa, confusion matrix, and F1 by overlap for spans. | Both a blind and a visible mode. | Rubric versions; corrections become few-shot examples. | GPL-3.0 (run: `gh api`). |
| Galileo Autotune (now part of Splunk) | A corrected value with a reason. | Not stated. | Not stated. | Rewrites the metric prompt as a new version. | Proprietary. |

Sources (read): [EvalGen paper](https://arxiv.org/html/2404.12272), [AlignEval](https://eugeneyan.com/writing/aligneval/), [MLflow judge alignment](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/alignment/), [MemAlign](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/llm-judge/memalign/), [Kiln evaluations](https://docs.kiln.app/docs/evaluations), [Potato judge alignment](https://github.com/davidjurgens/potato/blob/master/docs/agent-evaluation/judge_alignment.md), [Potato judge calibration](https://github.com/davidjurgens/potato/blob/master/docs/ai-intelligence/judge_calibration.md), [Galileo continuous learning](https://docs.galileo.ai/concepts/metrics/custom-metrics/continuous-learning-via-human-feedback). Cisco's acquisition of Galileo, completed 2026-05-22, is a search summary. Patronus has retired its evaluation platform (read: [Patronus docs](https://docs.patronus.ai/docs/evaluators/reference_guide)).

The EvalGen paper also names "criteria drift": people refine their criteria while grading, so the criteria cannot be fully written before grading starts (read: [EvalGen paper](https://arxiv.org/abs/2404.12272)). That is the brief's premise that a reader's preferences are partly unstated until they review.

Potato's features rest on its documentation, which contradicts itself on whether span judging is finished. Nobody read or ran its code (unverified).

### Testing instructions for coding agents

| Tool | What it measures | Grades the writing | How a person reviews | License and activity |
|---|---|---|---|---|
| `claude plugin eval` | Grader pass rate with and without a plugin, three runs each. | Only through a rubric you write. | HTML report. | Built into Claude Code. |
| skill-creator | Assertion pass rate, time, and tokens, with and without a skill. | No. It says writing style is "better evaluated qualitatively". | Free-text feedback in an HTML viewer. Its blind comparison is done by an agent. | Apache-2.0. |
| agents-md-evals | Which `AGENTS.md` or `CLAUDE.md` rules change behavior. | No. | HTML viewer. | Archived. |
| agent-harness-eval | Pass rate, cost, and 95% intervals for `claude -p` and `codex exec`, with and without a harness. | No. | None described. | MIT; 0 stars; pushed 2026-12-06. |
| promptfoo coding-agent providers | Task assertions and skill use per provider entry. | Only through model-graded assertions. | promptfoo's viewer. | MIT. |
| LangChain `skills-benchmarks` | Task completion per set of skills, including distractor skills. | No. | None. | MIT. |
| Tessl, NVIDIA SkillEvaluator, UiPath `coder_eval` | Rubric scores or task criteria with and without a skill. | No. | Varies. | Hosted, unstated, and Apache-2.0. |
| claude-md-doctor | Whether each `CLAUDE.md` rule was followed, ignored, or never relevant in past sessions. | No. | None. | MIT; 41 stars. |

Sources (read unless marked): [plugin evals](https://code.claude.com/docs/en/plugin-evals.md), [skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator), [agents-md-evals](https://github.com/vltansky/agents-md-evals), [agent-harness-eval](https://github.com/R1ck29/agent-harness-eval), [skills-benchmarks](https://github.com/langchain-ai/skills-benchmarks), [Tessl](https://docs.tessl.io/improving-your-skills/evaluating-skills.md), [NVIDIA](https://docs.nvidia.com/skills/evaluating-agent-skills), [UiPath coder_eval](https://github.com/uipath/coder_eval), [claude-md-doctor](https://github.com/agent-clinic/claude-md-doctor).

- **Two checks I ran:** during `claude plugin eval` runs, "no `.claude/` directory, `CLAUDE.md`, or `.mcp.json` loads" (run: `curl` of the plugin evals page). agents-md-evals is archived (run: `gh api`).
- **Published comparisons:**
  - Vercel compared no docs, a skill, and an `AGENTS.md` docs index on Next.js tasks graded by build, lint, and test, and did not release its harness (read: [Vercel post](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals)).
  - The paper "Evaluating AGENTS.md" reports that context files generally lowered task success and raised cost (search summary: [arXiv 2602.11988](https://arxiv.org/abs/2602.11988)).
- **What none of these grades:** the agent's prose. The agentskills.io guide to evaluating skills runs each test with and without the skill, saves a person's notes in `feedback.json`, and says problems of writing style are "better caught during human review" (read: [agentskills.io evaluating skills](https://agentskills.io/skill-creation/evaluating-skills)).

### Open-source annotation tools

| Tool | Span labels | Model labels a person accepts or rejects | Pairwise preference | How a span is stored | Embeddable | License and status |
|---|---|---|---|---|---|---|
| Potato | Yes | Yes: accept, correct, or reject each pre-label. | Yes, with ties. | Character offsets in the text as displayed, after collapsing spaces and dropping HTML. | No: a local server with a REST API. | GPL-3.0; 2.15.0 on 2026-12-02. |
| Label Studio | Yes | Predictions are copied into the annotation; no per-span accept or reject. | Yes: a `Pairwise` tag. | Character offsets plus the text. | The standalone frontend is no longer supported. | Apache-2.0; 1.23.2 on 2026-09-29. |
| INCEpTION | Yes | Click accepts, double-click rejects. | No. | Unverified. | No: a server. | Apache-2.0; 42.5 on 2026-11-24. |
| Recogito `text-annotator-js` | Yes | No; it would have to be built. | No. | Character offsets plus the quoted text. | Yes: a JavaScript library with a React wrapper. | BSD-3-Clause; 3.4.10 on 2026-04-30. |
| Argilla | Yes | Suggestions pre-fill the form. | A ranking question. | Integer start and end. | No: a server. | Apache-2.0; bug fixes only. |
| doccano | Yes | Labels from a web API; accept and reject not described. | No. | Character offsets. | No: a server. | MIT. |

Sources (read): [Potato](https://github.com/davidjurgens/potato), [Potato export formats](https://github.com/davidjurgens/potato/blob/master/docs/data-export/export_formats.md), [Label Studio predictions](https://labelstud.io/guide/predictions), [Label Studio pairwise](https://labelstud.io/templates/pairwise_comparison), [INCEpTION user guide](https://eclipse-inception.github.io/releases/42.5/docs/user-guide.html), [Recogito text-annotator-js](https://github.com/recogito/text-annotator-js), [Argilla](https://github.com/argilla-io/argilla), [doccano auto-labeling](https://doccano.github.io/doccano/advanced/auto_labelling_config/).

## 3. Corrections to the brief's table

The brief's "Existing tools" table checked two rows only through search summaries. Two other rows have also changed.

**promptfoo.** The row says it "Runs prompts, models, and test cases as a grid and shows the outputs side by side in a browser, with model grading", and that search summaries say "it joined OpenAI in March 2026 and stays MIT licensed". Both are correct, and the row omits that a person can override a verdict.
- OpenAI announced the acquisition on 2026-03-09, subject to closing conditions (vendor page: [OpenAI to acquire Promptfoo](https://openai.com/index/openai-to-acquire-promptfoo/)).
- promptfoo's README has said Promptfoo joined OpenAI since 2026-03-18, and now reads "Promptfoo is now part of OpenAI. Promptfoo remains open source and MIT licensed." (read: [PR #8193](https://github.com/promptfoo/promptfoo/pull/8193)).
- Version 0.127.0 was released on 2026-12-02 (read: GitHub API, npm registry).
- OpenAI names Promptfoo as the replacement for its own hosted Evals (run: `curl` of [OpenAI deprecations](https://developers.openai.com/api/docs/deprecations), in the earlier research).

Corrected row: "Runs prompts, models, and test cases as a grid and shows the outputs side by side in a browser, with model grading and manual pass/fail overrides by a person. OpenAI announced the acquisition on 2026-03-09, and the README has said Promptfoo is part of OpenAI since mid-March 2026. It remains MIT licensed and is released regularly (0.127.0 on 2026-12-02)."

**DeepEval, OpenAI Evals, Langfuse, Mastra.** The row calls them "General frameworks for model judges with custom rubrics". That is correct for DeepEval and Mastra, out of date for OpenAI Evals, and incomplete for Langfuse.
- **DeepEval** is an Apache-2.0 framework with `GEval`, `DAGMetric`, and `ArenaGEval`; its human review is in the paid Confident AI (read: [DeepEval on PyPI](https://pypi.org/project/deepeval/)).
- **OpenAI Evals, hosted:** the hosted Evals API and dashboard shut down on 2026-11-30, with Promptfoo named as the replacement (run: `curl` of OpenAI deprecations).
- **`openai/evals` repository:** it is MIT, not archived, and has had no functional change since November 2025 (read: GitHub API).
- **Langfuse** is an open-source platform for tracing, prompt management, and evals, with annotation queues and judge-versus-person agreement. ClickHouse acquired it on 2026-01-16 with "no planned changes to licensing" (read: [Langfuse acquisition](https://langfuse.com/blog/announcing-acquisition)).
- **Mastra** is a TypeScript agent framework whose scorers in `@mastra/evals` (Apache-2.0) take a judge model and instructions, with no human review. Since March 2026 its `ee/` directories have their own license, which says "not open source" (read: [Mastra custom scorers](https://mastra.ai/docs/evals/custom-scorers), [Mastra LICENSE](https://github.com/mastra-ai/mastra/blob/main/LICENSE.md), [Mastra ee/LICENSE](https://github.com/mastra-ai/mastra/blob/main/ee/LICENSE)).

Corrected row: "DeepEval (Apache-2.0) and Mastra (Apache-2.0 except its `ee/` directories) are frameworks for model judges with custom rubrics. DeepEval's human review and judge agreement are in its paid platform, Confident AI. Langfuse (MIT except `ee/`, owned by ClickHouse since January 2026) adds human annotation queues and judge-versus-person agreement with Cohen's kappa. OpenAI's hosted Evals shut down on 2026-11-30 and point users to Promptfoo, and the `openai/evals` repository is MIT but no longer maintained."

**Two other rows that changed:**
- **agents-md-evals:** the repository is archived. The GitHub API reports `archived=true`, 4 stars, a last push on 2026-03-09, and no detected license file (run: `gh api`). The README says MIT.
- **`claude plugin eval`:** the row should add that its runs load no `CLAUDE.md`, personal or project, so it cannot test a `CLAUDE.md` (run: `curl` of [plugin evals](https://code.claude.com/docs/en/plugin-evals.md)).
- **skill-creator:** the row's "blind comparison step" gives two outputs to an agent without saying which version produced which; no person is blinded (read: [comparator agent](https://github.com/anthropics/skills/blob/main/skills/skill-creator/agents/comparator.md)).

## 4. What Tenor can borrow

"Build on" means using the code. "Copy" means taking the format or method and writing Tenor's own. The licenses are those of the parts named.

| Tenor feature in the brief | Closest existing source | License | What to take |
|---|---|---|---|
| Exact checks, configured globally, per reader, and per scenario | Vale, with the Voices and AiTells packages; proselint | MIT; BSD-3-Clause | Build on or copy. Vale's YAML rule types cover banned phrases, substitutions, counts, and length, and its JSON output gives positions. Either call Vale as a subprocess or copy its rule format. The per-reader level is Tenor's own, as a rule set chosen per reader. |
| Model judges per scale and per reader, with structured output | DeepEval `GEval` (criteria plus evaluation steps) | Apache-2.0 | Copy the idea only. Nothing scores for a reader. |
| Phrase tagger with accept and reject | Markup AI's issue shape; Potato's accept, correct, or reject; INCEpTION's click to accept | Proprietary; GPL-3.0; Apache-2.0 | Copy Markup AI's fields (position with start, end, and quoted text; category; explanation; suggestion). Copy the accept-or-reject interaction. |
| Storing a tag's position so it survives (the brief's open question 6) | Recogito stores offsets plus the quoted text; Langfuse stores offsets and marks a comment "detached" when the text changes | BSD-3-Clause; MIT | Copy: store the start, the end, and the quoted text, and mark a tag detached when the quote no longer matches. |
| UI for selecting and highlighting phrases | Recogito `text-annotator-js` | BSD-3-Clause | Build on. It is the one embeddable library found. Potato covers more but is a GPL-3.0 server. |
| Pairwise judge | DeepEval `ArenaGEval` (names hidden, position randomized); LangSmith's `randomize_order` | Apache-2.0; closed | Copy the hidden names and the randomized order. Apple's study supports comparing two responses for personal style. |
| Panel of judges from different families | `claude plugin eval` requires two of three votes; Potato samples each judge several times | Built into Claude Code; GPL-3.0 | Copy the idea only. |
| Human review: review, tag decision, note, preference, rewrite | Langfuse annotation queues, inline comments, and `CORRECTION` scores; Potato for spans and pairwise | MIT; GPL-3.0 | Copy the data model. Langfuse's correction is Tenor's rewrite. |
| Agreement as two rates on a blind random sample | EvalGen's coverage and false failure rate; AlignEval and Langfuse for kappa | MIT; none; MIT | Copy. The computation is small; EvalGen shows the two rates in use with a grading screen that hides the judge. |
| Review queue: random blind sample, judge disagreements, contradictions of earlier reviews | Kiln starts with the cases the judge is least sure of (vendor page); Judgment Labs queues failures | Mixed | Nothing found that combines them. |
| Revising a rubric from disagreements, with a fixed labeled set | Phoenix's `phoenix-judge-alignment` skill; MLflow MemAlign | Apache-2.0; Apache-2.0 | Copy the skill's method: a held-out set, few-shot examples only from tuning records, one final score on the held-out set. It fits the brief's plan for a coding agent to do this at first. |
| Grid of scenarios by variants, with variants hidden | promptfoo's viewer (grid and overrides, no hiding); Confident AI Experiments (hides details) | MIT; closed | Copy the layout. Nothing open hides the variant. |
| A person prefers one of two responses | LangSmith pairwise queues; Label Studio `Pairwise`; Potato pairwise | Closed; Apache-2.0; GPL-3.0 | Copy the interaction. |
| Readers with dimensions and layered preferences | Markup AI's persona agent; Grammarly Reader Reactions | Proprietary | Nothing to build on. Neither documents its persona fields or measures agreement per reader. |
| Fault types | LAMP's 7-category taxonomy of faults in model-written text | Paper | Compare with the brief's eight fault types, which [Tenor: product design](../product-design.md#10-checks-and-judges) lists in section 10. |
| Capturing failures from real sessions, and finding instructions that change nothing | claude-md-doctor replays rules against past sessions; agents-md-evals recommended cutting rules that change nothing | MIT; archived | Copy the ideas. |
| Running coding agents under instruction variants | promptfoo's Claude Agent SDK and Codex SDK providers; agent-harness-eval; Harbor | MIT; MIT; unverified | Build on, or copy their isolation. The CLI research covers this in [Running coding agents from Tenor](coding-agent-clis.md). None grades writing. |

### What I found nowhere

- **The reader as an object that judges score for.** No product attaches a reader to a judge, scores one response for several readers, or measures agreement separately for each reader. Every "persona" found is either a simulated user or, in Markup AI and Grammarly, an undocumented setting.
- **A review queue built for unbiased agreement.** No product samples randomly for review without showing the judge's verdict and also queues the cases where judges disagree or contradict an earlier review. Langfuse, Confident AI, Phoenix, and MLflow show the judge's verdict while the person reviews. EvalGen and Potato's calibration workflow are blind, but neither builds a queue from disagreements.
- **A judge's phrase tags, with the person's accept rate as the tagger's measure.** Markup AI's API returns tagged phrases but publishes no agreement with a person. Potato scores a judge's spans against a person's spans by overlap. That is the closest, and it is not tied to a taxonomy of writing faults.
- **Testing how instructions change a coding agent's writing.** Every coding-agent tool grades task completion, rule compliance, or whether a skill triggered. skill-creator and the agentskills.io guide both leave writing style to unstructured human review.
- **Preferences as the source that both rubrics and instructions cite.** RightBlogger and Writer's Loop record preferences as rules for generation. Nothing tests instructions against them.

## My view

Tenor is different enough to be worth building. The general platforms are built to measure whether an application does its task: they score each run, keep a person's score next to the judge's, and at most report percent agreement or kappa. Tenor is built to find out what one reader wants from writing and to test instruction text against it. The reader is an object that judges score for, a person's blind reviews are the measure that judges and instructions are tested against, a judge's evidence is the failing phrase, and the thing under test is a style file, a skill, or a system prompt for an agent that writes. No product combines those, and the writing-style products, the closest commercial category, neither measure agreement with a person nor test versions of instructions.

The difference lies in the method and its defaults, not in any feature a platform could not add. The defaults are the reader dimensions, the writing scales, the fault types, and the agreement protocol. Langfuse already stores comments on character ranges, and Braintrust's custom views can highlight text, so either could add phrase tags.

Two things are unproven. One is whether people who maintain writing instructions will spend the review time. The other is whether Markup AI, which already returns tagged phrases with reasons through an API, moves toward measuring agreement. Both bear on the hosted product more than on Tenor as Shane's own tool (inference).

**What a Braintrust or LangSmith customer would have to do today to get what Tenor offers** (inference from section 1):

1. **Readers and judges:** define readers as metadata, and write one judge per scale per reader, each with that reader's preferences pasted into its prompt.
2. **Blind review:**
   - In LangSmith, build a custom view that hides the judge's score.
   - In Braintrust, confirm whether blind reviews hide the scorer's score, which the docs do not say.
   - Then draw the random sample themselves.
3. **Agreement:** compute the two rates themselves from exported scores. LangSmith gives only percent agreement, and Braintrust gives none.
4. **Phrase tags:**
   - In Braintrust, write a React custom view that highlights phrases and stores accept and reject in metadata.
   - In LangSmith, keep phrases in feedback comments, because feedback has no text-range field.
5. **Pairwise preference:** use LangSmith's pairwise queues or Braintrust's Pairwise card, neither of which hides which version is which.
6. **Coding agents:** run Claude Code or Codex with each version of `CLAUDE.md` or a skill in their own harness, because both products only trace those agents.
7. **The review queue and rubric revision:** write the queue logic and the rubric-revision loop themselves, or ask Loop or Align Evaluator for each revision by hand.

## Questions for Shane

1. **Should Tenor's exact checks run Vale as a subprocess, or should Tenor implement its own checks in Vale's rule format?** Running Vale gives 12 check types and the published AI-writing rule packages at once, and adds a Go binary to install. Implementing them means writing regex, count, and length checks in Tenor and copying rules by hand.
2. **Should the phrase-tagging UI use Recogito's `text-annotator-js` (BSD-3-Clause) inside Tenor's own UI, or run Potato (GPL-3.0) as a separate annotation server?** Recogito gives an embeddable highlighter, and Tenor builds accept and reject, pairwise, and the queue around it. Potato gives all three already, as a separate server whose GPL terms apply if Tenor distributes a modified copy of it in a self-hosted product.

## What I am least sure of

**I am least sure whether the review screens of Braintrust, LangSmith, and Confident AI show the judge's verdict to the reviewer.** Their docs say they hide other reviewers' work, and none says whether it hides the judge's. This decides how much work blind review is for their customers, and checking it needs a trial account in each.

Other weak points:

- **Markup AI's brand-voice profiles** have a `source` field on each learned trait that defaults to "defined", which suggests the traits can come from somewhere else, such as reviewer feedback. If they learn from reviewers, Markup AI overlaps with Tenor more than this document says.
- **Potato's judge alignment and span judging** are documented inconsistently and were not run.
- **Products I may have missed:** a product that markets itself in other words, such as "voice consistency for support agents", could escape these searches.
