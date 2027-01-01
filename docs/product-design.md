# Tenor: product design

Tenor tests how AI agents write. It gives an agent a set of writing tasks, stores what the agent wrote, and has model judges decide whether the person the text is for would accept it. A person reviews some of the same responses, and Tenor reports how often each judge agreed with them.

This document describes the product: who uses Tenor, what each person does and sees, what the objects are, and what each release contains. The technical design owns the database schema, the API routes, the runner's protocol, and library choices (section 19).

## 1. Summary and how to read this doc

**The product.** A person who directs AI agents writes instructions for how the agents should write: a style file, a skill, or a system prompt. Tenor runs a fixed set of writing tasks, called evals, under two or more versions of those instructions. Exact checks and model judges grade each response for a persona, which is a file that describes a person and what they want from writing. A person reviews some of the responses, and each difference between the person's review and a judge's verdict leads to a new preference in the persona, a corrected judge, or changed instructions.

**Releases.** The MVP runs on the laptop of Shane, the project's owner, for his own use. V1 is the same system as a hosted service. A spike tested the design by hand on 2026-12-07, before anything was built (section 18).

**Sections 7, 10, 12, and 13 are being replaced.** They describe personas and judging as they were before 2026-12-08, when Shane decided that a persona also holds [a position on each dimension](decisions.md#a-persona-has-two-parts-a-position-on-each-dimension-and-preferences-in-sentences-with-their-examples) and that [the judges answer three questions](decisions.md#the-judges-answer-three-questions-how-aligned-a-response-is-with-the-persona-whether-it-follows-the-preferences-and-whether-it-conflicts-with-the-material), one of them through [one call that categorizes a response on every dimension](decisions.md#one-judge-call-categorizes-a-response-on-every-dimension-without-reading-the-persona-and-tenor-compares-each-category-with-the-personas-position). [Three points are still open](decisions.md#open-not-decided).

**Two examples run through the doc:** Shane's comparison of three versions of his writing rules (section 5), and a company that tests the voice of a support agent at an HTTP endpoint, where the persona is a customer and the reviewer is an employee.

**How to read a statement.**

- **A link that reads "decided" or "settled"** goes to an entry in [Tenor: decisions](decisions.md), which holds the reason and Shane's words. "Decided" means Shane agreed to it. "Settled" means the orchestrator, the agent that directs the work on Tenor for him, made a technical decision that he can overrule.
- **"(Shane, 12-05)" or "(Shane, 12-06)"** means Shane said it on that date in 2026 and the decision record has no entry for it. The first date is his original brief, since removed from the repository.
- **An open point** is a proposal Shane has not decided. Each appears once, in section 7, 10, or 19, with a link to its entry.
- **Every other statement is a default:** a recommendation Shane has not confirmed and can overrule.
- **Section 17 is the only place that assigns a capability to a release.**

**The research behind the doc.** Six documents, each written on 2026-12-06, hold the evidence, and this doc links to them without repeating it.

- The judge research: [Model judges of writing style, and their agreement with one person](research/judges-and-agreement.md).
- The CLI research: [Running coding agents from Tenor](research/coding-agent-clis.md).
- The model-APIs research: [Getting responses from base models, skills, and custom agents](research/model-apis-and-custom-agents.md).
- The products research: [Existing products and what Tenor should borrow](research/existing-products.md).
- The verdict research: [Personas, individual overrides, and how verdicts are formed](research/personas-and-verdicts.md).
- The persona research: [How to write down what a persona wants from writing](research/persona-definition.md).

## 2. The problem, and what Tenor is and is not

**The problem.** People who direct AI agents write instructions for how the agents should write. Those instructions change one failure at a time, and nothing tests a change (Shane, 12-05).

- **Shane's case.** His writing rules are [`global/style.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/global/style.md) in his public `skills` repository, and every agent he runs loads them. Between 2026-09-28 and 2026-12-05 the file had 18 commits. Each fixed a failure someone had just seen, and none was checked against the failures that earlier commits had fixed.
- **A contradiction found by reading.** At commit `4f9937e`, two of his skills said "Use plain words" while `global/style.md` said "Use the exact word". Commit [`0697640`](https://github.com/shane-kercheval/skills/commit/0697640) removed the line from both skills. Nothing shows whether the removal changed what agents write.
- **A request agents misread.** When Shane asks an agent to "explain simply", the agent uses easier words, adds analogies, and writes more. He means fewer points, in exact words, for an engineer short on time (Shane, 12-05).

Two things make the problem hard:

- **What a person wants from writing is partly unstated, and people differ.** Shane recognizes writing he dislikes before he can say why, so Tenor has to help a person state their preferences as well as test against them (Shane, 12-05).
- **A model that judges writing is unreliable until it is measured against a person** (the judge research's [summary](research/judges-and-agreement.md#summary)).

**What Tenor is** (Shane, 12-05, for each).

- It treats the agent as a black box that produces a response: a coding agent with skills, a product with a system prompt, or one model call. Its input is an eval, which says what was asked, and a response.
- It measures where a person's reviews and the judges' verdicts differ. Those differences correct the judges and bring out the person's unstated preferences.
- It keeps every response and verdict with what produced them, so earlier verdicts and reviews stay comparable with later ones, and a small web app shows responses side by side across all the evals.

**What Tenor is not.**

- It does not check whether an agent followed steps, called the right tools, or built working software. Shane's eval platform covers that (Shane, 12-05).
- It drives no conversation. An eval is one request and one response, so a support thread is tested as the thread so far, with one reply graded.

**The name.** In linguistics, "tenor" is the relationship between a writer and the person they write for (Shane, 12-05).

**Relation to the eval platform.** Tenor is a separate product from Shane's eval platform (Shane, 12-06). The platform's specification is [`docs/SPEC.md` in the `eval-platform` repository](https://github.com/shane-kercheval/eval-platform/blob/ce2c19a/docs/SPEC.md), which is private.

- Tenor is consistent with the spec where that makes sense, and it does not have to match exactly (Shane, 12-05). [Appendix A](#appendix-a-terms) says where its terms differ.
- Like the spec, which gives a run a pass or fail and rules out a composed score, Tenor's judges give each response one pass or fail and no score (section 10).

## 3. Who uses Tenor

- **The owner of the instructions** writes the instructions under test, defines the evals, personas, and variants, starts runs, and decides which changes to keep.
- **A reviewer** reads responses in the web app and records reviews (section 11). Any user can review.
- **An authority for a persona** is a reviewer who has declared that they are the kind of person the persona describes, such as a product manager for a product manager persona. An authority's reviews count for more than other people's, and being an authority changes nothing else ([decided](decisions.md#an-authoritys-reviews-count-for-more-than-other-peoples-and-being-an-authority-changes-nothing-else-for-now)).
- **A coding agent** works through Tenor's commands and the definition files. It loads definitions, starts runs, reads where the person and the judges differ, and proposes edits.
- **A persona is not a user.** It is a file, and it needs no account ([decided](decisions.md#a-persona-is-a-file-it-needs-no-user-account-and-one-persona-can-build-on-another)).
- **V1 has one user per account, and it is built so that teams are an extension** ([decided](decisions.md#v1-has-one-user-per-account-and-is-built-so-that-teams-are-an-extension)). Every object belongs to a project, and a project belongs to one user. Letting several users share a project later adds to the data model and replaces none of it.
- **In the support example,** a prompt engineer owns the system prompt, runs the runner, and reviews. Nobody at the company is a customer, so the customer persona has no authority.

## 4. Releases and deployments

- **The MVP is the V1 system run on Shane's laptop** ([decided](decisions.md#the-mvp-is-the-v1-system-run-on-shanes-laptop)): the same backend, Postgres database, and web app that V1 deploys.
- **The stack is TypeScript, Postgres, and React** ([decided](decisions.md#the-stack-is-typescript-postgres-and-react)).
- **The repository is public under the PolyForm Shield License 1.0.0** ([decided](decisions.md#the-repository-is-public-under-the-polyform-shield-license-100)). A company may run Tenor on its own servers, and nobody may offer a product that competes with it. The pull request [Add PolyForm Shield License 1.0.0](https://github.com/shane-kercheval/tenor/pull/1) was open on 2026-12-07.

**Two programs** ([decided](decisions.md#tenor-has-a-backend-and-a-separate-runner-and-the-runner-calls-the-backend)).

- **The backend** stores every definition, response, verdict, and review, serves the web app, and calls the judges.
- **The runner** is a command-line program on the machine where the agent under test is. It reads what to run from the backend, runs the agent, and sends each response back. The backend never calls the runner, so a runner works from inside a company's network without an open port.
- **The backend sends a runner data and never a command.** The runner runs only adapters configured on its own machine, and it stages what the backend sends as files. An adapter receives only the environment variables its configuration names, and never the runner's token for the backend.

**Tenor is designed for three deployments** (Shane, 12-06).

- **Laptop (MVP).** The backend, the database, the web app, and the runner run on one machine. Nobody signs in. The backend listens only on the loopback address and accepts a request only with a local token, which it generates at install and keeps in a file only the user can read.
- **Hosted (V1).** Tenor's operator runs the backend, database, and web app on Railway. Each user signs in through Clerk ([decided](decisions.md#v1-uses-clerk-for-sign-in-and-railway-for-hosting)) and runs the runner on a machine they control.
- **A company's own infrastructure (later).** The company runs all of it, and its users sign in through a method decided with that release.

**What the MVP builds so that the later deployments need no rewrite.** Every object carries its project and user, and every command calls the backend's API. The backend's client for each model provider takes a configurable endpoint, so a company can point the judges at a model it hosts. Sign-in is replaceable, and the backend depends on no feature that only Railway offers.

## 5. The loop

Every comparison follows one rule: every response gets judge verdicts, a person reviews some responses, and every pass or fail and every number Tenor shows says whether it is the person's or a judge's ([decided](decisions.md#every-pass-or-fail-and-every-number-tenor-shows-says-whether-it-is-a-persons-or-a-judges-and-a-comparison-shows-both-and-highlights-the-persons-result-where-the-person-has-reviews-for-both-variants)). Where a response has both, Tenor highlights the person's review ([decided](decisions.md#every-response-gets-judge-verdicts-a-persons-review-overrides-the-judge-where-both-exist-and-every-comparison-follows-that-one-rule)).

1. **Define.** A coding agent drafts the evals, the personas, the variants, and the checks as files, the person reviews them, and a command loads them. A persona starts with a short list of preferences the person is very confident in (section 7).
2. **Run.** One command has the runner run each eval under each variant, three times by default, and store each response with what produced it (section 9).
3. **Grade.** The backend gives each response the exact checks, one judge per dimension, and the overall judge, for each persona its eval names (section 10).
4. **Review.** In the web app, the person gives a pass or fail and comments on some responses (section 11).
5. **Read the reports.** The person sees how often each judge agreed with them (section 12) and the comparison of the variants (section 13).
6. **Change.** A difference between the person and a judge leads to a new preference, a changed judge, or changed instructions, each approved by the person (section 14). A change to the persona or a judge re-grades the stored responses. A change to the instructions is a new variant and new runs.
7. **Compare again.** A comparison shows whether the change helped and whether anything got worse.

**The example: three versions of Shane's writing rules.**

- **The question.** Does the text of `global/style.md` cause agents to use short, common words in place of exact ones, or does that happen without it (Shane, 12-05)?
- **The variants.** One stages no rules. One stages [`global/style.md` at commit `4f9937e`](https://github.com/shane-kercheval/skills/blob/4f9937e/global/style.md), before the edit of 2026-12-05. One stages [the file at commit `63dc4d4`](https://github.com/shane-kercheval/skills/blob/63dc4d4/global/style.md), which made that edit. Each runs Claude Code on one model at one reasoning effort that Shane picks.
- **The size.** 40 evals under three variants, three times each, is 360 runs.
- **What it tests.** The text of `style.md` alone, staged as a project rules file, with tools and skills switched off. Shane's real sessions load the file at the global layer, after his working rules, with his skills available.
- **What it does not test.** No variant stages a skill, so the comparison says nothing about the "Use plain words" line that two skills held. A second comparison stages those skills, [`my-pr-description`](https://github.com/shane-kercheval/skills/blob/63dc4d4/skills/my-pr-description/SKILL.md) and [`my-switchboard-orchestrator`](https://github.com/shane-kercheval/skills/blob/63dc4d4/skills/my-switchboard-orchestrator/SKILL.md), as they were at `63dc4d4` and at `0697640`.
- **What Shane wants under test in the end.** Every instruction of his that has to do with responding, writing, or explaining: `global/style.md` and his skills that write (Shane, 12-05).

## 6. Evals and inputs

- **An eval is one writing task with its checks,** such as "write a pull request description for this change". It names the persona or personas it is graded for.
- **An eval's input has three parts.** The request is always present. Material is optional text included with the request, such as a diff, notes, a thread, or a table. A workspace is an optional folder or git repository that is stored with the eval and that the agent reads for itself.
- **Each eval names the fault it is built to expose, and its input contains the condition that produces that fault,** such as notes that use a label the persona has never seen. A judge can be measured only on responses that the person sometimes fails.
- **The set is dozens of evals,** covering most of what agents write often (Shane, 12-05). [Appendix B](#appendix-b-the-first-40-evals) groups the first 40.
- **A requirement that only the skill under test states, such as a required template, goes in the eval's request,** because judges read the eval and never the skill ([decided](decisions.md#a-judge-does-not-read-the-skill-being-tested)).
- **Every change to an eval creates a new eval version, and a run names the version it used.** A comparison pairs runs of the same version.
- **The evals for Shane's instructions live in his `skills` repository,** with his personas and reviews (Shane, 12-05). That repository is public, so every input is made up and holds no private names or data. A coding agent writes the inputs, and Shane reviews them.
- **An eval can be marked held back.** The two commands a coding agent reads from, Differences and Compare, leave out held-back evals, and the web app shows held-back evals apart from the rest.

**Where definitions live.**

- **Creating and editing definitions in the web app comes after the MVP** ([decided](decisions.md#creating-and-editing-definitions-in-the-web-app-comes-after-the-mvp)).
- **Until then, evals, personas, variants, and checks are files in a git repository.** A command loads them, and the web app displays them.

**Evals that give the agent a workspace.** Shane asked for evals that hand the agent something real, such as a git repository with changes for a pull request description (Shane, 12-06). The CLI research tested one in [Claude Code with a repository fixture](research/coding-agent-clis.md#claude-code-with-a-repository-fixture).

- **Material or a workspace.** An eval uses material when it asks how the agent writes from fixed facts, and a workspace when it also asks the agent to find its evidence.
- **The workspace's own agent files.** A repository's `CLAUDE.md` and `.claude/settings.json` change a run, so the eval says whether they are part of the workspace.
- **The evidence a judge receives.** The eval names it, such as the diff, and the runner captures it from the workspace. Every variant is then graded against the same evidence, whatever the agent chose to read.

## 7. Personas and preferences

**A persona is a file** that describes a kind of person, such as a CEO, or one person, such as Shane, and what they want from writing. It needs no user account, so it can describe someone who never signs in to Tenor, or a made-up person used for testing ([decided](decisions.md#a-persona-is-a-file-it-needs-no-user-account-and-one-persona-can-build-on-another)).

**The form of the file** ([decided](decisions.md#the-persona-file-has-preferences-that-hold-for-all-writing-then-a-section-for-each-kind-of-writing)).

1. A few sentences that describe the person.
2. Preferences that hold for all writing.
3. A section for each kind of writing, such as a reply in a conversation or a pull request description.

**A preference** is one sentence, with an id, that says one thing the person wants.

- Example: `answer-first`, "The first sentence of a reply or a section is the answer, the outcome, or the decision."
- A preference can carry an example, and a passage the person marks in a review can become one.
- Preferences are written for anyone. They say "the person", and the person's name appears only in the persona's title and description ([settled](decisions.md#preferences-are-written-for-anyone-and-the-persons-name-appears-only-in-the-personas-title-and-description)).

**The example** is the draft of Shane's persona, [`docs/examples/persona-shane-draft.md`](examples/persona-shane-draft.md). It has a description of Shane, 13 preferences for all writing, and four sections: a reply in a conversation, a document, a commit message, and a pull request description. Each section holds only the line "Filled from reviews."

**Where a persona's contents come from.**

- **A persona starts with a short list of preferences the person is very confident in** ([decided](decisions.md#a-persona-starts-with-a-short-list-of-preferences-the-person-is-very-confident-in-and-the-rest-comes-from-reviews)). For Shane, a model distilled the list from `global/style.md`, and he accepts, edits, or drops each preference. Wording that only one of the versions under test has stays out of the list, so that the judges do not start on that version's side.
- **The rest comes from reviews.** A section for a kind of writing starts empty and is not copied from a skill ([decided](decisions.md#a-personas-section-for-a-kind-of-writing-is-built-from-the-persons-reviews-and-is-not-copied-from-a-skill)). A model proposes a preference from each comment the person gives when they fail a response, and the person accepts it, edits it, or drops it. The person can also type a preference into the file.
- **A preference may also appear in a skill** ([decided](decisions.md#a-personas-preferences-may-also-appear-in-skills)). Judges never read the skill (section 10).

**Building on another persona.**

- **A persona builds on at most one other persona** ([decided](decisions.md#a-persona-builds-on-at-most-one-other-persona-and-a-person-can-have-more-than-one-persona)). It adds preferences, and it replaces or removes the other persona's preferences by id. A team of ten engineers is ten persona files that build on one engineer persona.
- **Judges receive the merged text of the two, and each verdict records the version of that merged text** ([settled](decisions.md#the-version-of-a-persona-that-a-verdict-records-is-the-merged-text-of-the-persona-and-the-persona-it-builds-on)). Moving a preference from a person's file into the persona it builds on changes no verdict.
- **A person can have more than one persona.** They add a second one only where they want the same kind of writing differently in two roles, such as a design doc read as an engineer and one approved as a manager.

**Personas, evals, and people.**

- **Each eval names one or more personas, and the judges run for each.** Most evals name one. A response has one set of verdicts for each persona, stored apart from the response ([decided](decisions.md#a-response-can-have-any-number-of-verdicts-stored-apart-from-the-response)).
- **Judges run for a persona whether or not anyone has reviewed for it** ([decided](decisions.md#a-judge-runs-whether-or-not-anyone-has-reviewed)). Until a person of that kind reviews, the judges' verdicts for it are shown with the note that no agreement has been measured.

**Open point: text sent in the person's name.** The draft's preferences describe text written to the person, and a pull request description sent in Shane's name is read by the engineer who reviews it. The proposal is that the preferences for all writing say "the recipient", that a persona gets one more section for what only text sent in the person's name needs, and that an eval of such text says who the recipient is ([proposal](decisions.md#the-preferences-for-all-writing-are-written-about-the-recipient-of-the-text-a-persona-has-one-more-section-for-text-sent-in-the-persons-name-and-an-eval-of-such-text-says-who-the-recipient-is)).

**Traits.** A persona file has no traits and no levels. The research tested describing a persona by a level on each trait, such as expertise, and found that sentences did most of the work: about 25 of the 33 rules in Shane's `global/style.md` fit no level ([candidate 3 in the persona research](research/persona-definition.md#candidate-3-settings)).

## 8. Agents, instructions, and variants

**Tenor is designed for four kinds of agent** (Shane, 12-06).

- A base model with a system prompt.
- A base model with skills attached through a provider's API or agent SDK.
- A coding agent CLI.
- A custom agent at an endpoint.

**Tenor can test a skill four ways:** its text in a system prompt, under the coding agent CLI invoked by name, under the CLI chosen by the agent, and through a provider's skills API. Each is its own variant. Tenor builds the test that invokes a skill by name first, because whether a skill's description causes the agent to load it is not a question about writing. A skill run through an API is [not the same test as the skill in a CLI](research/model-apis-and-custom-agents.md#2-a-base-model-with-skills).

**Variants.**

- **A variant is a definition a person writes.** It names one version of the instructions under test and where they come from (a repository, a commit, and a path, or none for a baseline). It also names where they are placed (a rules file, a system prompt, or a skill folder), and the adapter, model, and reasoning effort.
- **The runner reads the instructions from a repository on its own machine, at the commit the variant names, and records their content hash.** It uploads the text only when the project stores instruction text. On the laptop the project stores it, so the web app shows what changed between two variants beside their comparison ([Appendix C](#appendix-c-questions-that-only-v1-needs-answered) has the hosted default).
- **Tenor records what produced each response:** the agent and its version, the model id, the reasoning effort, the instructions' content hash and placement, the way a skill was invoked, the tools the run allowed, the type of credential, usage, and timing.
- **Each of those fields records where its value came from:** observed by Tenor, reported by the agent or adapter, or declared by the person. A comparison shows which values are only reported or declared. Tenor fails a run when a requested setting cannot be sent as asked.

## 9. How a response reaches Tenor

**There are four connection methods, and one intake stores every response.** The model-APIs research gives the [evidence for each method](research/model-apis-and-custom-agents.md#four-connection-methods).

- **Model call.** The runner calls Anthropic, OpenAI, or Google with a system prompt and the eval's input.
- **Command adapter.** The runner launches a program configured on its own machine, gives it the input and the variant's settings, and reads back the response and what the program reports about what produced it. Tenor ships the adapter for Claude Code.
- **HTTP endpoint.** The runner sends a request built from a template and extracts the reply with a path expression.
- **Push.** A command, or the customer's own code, sends a response that was produced elsewhere, with what produced it declared.

**Who runs the agent.**

- **The MVP includes a command that runs Claude Code on each eval under each variant and stores the responses, and Tenor accepts a response from any source** ([decided](decisions.md#the-mvp-includes-a-command-that-runs-claude-code-on-each-eval-under-each-version-of-the-instructions-and-stores-the-responses)).
- **The runner makes every call to an agent under test.** Tenor's servers never run a customer's program and never hold a coding agent's subscription login ([what the vendors allow](research/coding-agent-clis.md#what-the-vendors-allow), in one agent's reading).

**Batches.**

- **A batch is the expected runs of one variant:** each selected eval, three times by default. The number of times is a setting on each run command ([settled](decisions.md#each-eval-is-run-three-times-per-version-of-the-instructions-by-default-and-the-number-is-a-setting-on-each-run)).
- **Run and Push both fill expected runs,** and starting the Run command again fills only the runs that are empty or failed.
- **Three outcomes are kept apart.** A failed run is one in which the agent exited with an error, timed out, or broke a rule of the run, and it stores no response. A failed grading call leaves the response stored and that check without a verdict until the call is retried. A response that a check or a judge fails is a graded response.
- **The runner runs several evals at once,** up to a limit per credential. Shane expects evals to run in parallel and considers tokens cheap (Shane, 12-05).
- **When one command fills several batches, the runner rotates the order of the variants from one eval to the next,** so a change in the vendor's service during the run falls on every variant.

**How the command runs Claude Code on a subscription login.** Each run is a new process in a temporary folder that the runner controls, outside any git repository ([settled](decisions.md#the-technical-design-takes-six-points-from-the-spike-and-three-more-are-questions-for-it)). The rules under test are staged as that folder's `CLAUDE.md`, the user's own settings, tools, skills, hooks, and plugins are switched off, and the model and effort are pinned ([the CLI research's runs](research/coding-agent-clis.md#load-only-the-rules-under-test-with-the-existing-login)).

- **A check at the start of every batch has two halves, and the batch stops if either fails.** A marker staged the same way as the rules has to reach the model, and two identifiers taken from the user's own global rules file must not. A passed check is evidence that the user's rules were left out. It cannot show that nothing else reached the model.
- **A run with no workspace is a failed run if the agent called a tool.**
- **The Claude Code adapter that ships to customers requires an API key,** until the vendor's terms on customers' subscription logins are confirmed.

**A workspace run.** The runner copies the workspace into the run's temporary folder and stages the instructions under test there. The agent gets read access to that folder and a fixed list of git read operations, with no write tool and no general shell. The record stores the file paths the agent read and the commands it ran. Until a repository written to attack the run has been tested, a workspace is one that the eval's owner wrote.

## 10. Checks and judges

A response is graded once for each persona its eval names.

**Exact checks** use no model. They run in code, and each either asserts (pass or fail) or measures (a value).

- **Exact checks are configured at three levels** (Shane, 12-05, as what he expects): for every response (no em dash), for a persona (that persona's banned phrases), and for one eval (a maximum length).
- **A person writes an exact check in the eval platform's check types:** `regex`, `contains`, `threshold`, and `count`.

**An eval's own checks** ([decided](decisions.md#an-eval-can-carry-its-own-checks-as-an-exact-check-or-as-something-a-judge-detects)) apply only to that eval and take two forms: an exact check, such as a regex or a length limit, and a statement that a judge answers yes or no, such as "the description says what happens to an upload that fails all three retries".

**The dimension judges.**

- **A dimension is one aspect of writing that is judged separately.** Each dimension has its own judge, which is its own prompt on the same model ([decided](decisions.md#each-dimension-has-its-own-judge-which-is-its-own-prompt-on-the-same-model)). The user picks the judge model (section 16), by default from a provider other than the agent's.
- **A dimension judge's verdict is pass or fail, with a category as evidence and no numeric score** ([decided](decisions.md#a-judge-returns-a-category-on-each-dimension-with-no-pass-or-fail-for-a-dimension-and-no-numeric-score)). On depth, a failing verdict says "too much detail" or "too little".
- **The dimensions start as these six:** exactness of words, directness (the point stated outright, with no lead-in), padding (words that add nothing), what is left to the person (labels, pronouns, and relations the person has to work out), depth (more or less detail than the request and the persona call for), and how claims are marked (as checked, from a source, or a guess).

**Open point: where a dimension is defined, and which dimensions are judged.** The proposal is that Tenor holds one definition of each dimension for all personas, that each preference names the dimension it belongs to, and that a dimension is judged for a persona only where the persona has a preference on it ([proposal](decisions.md#a-personas-preferences-sit-under-dimensions-with-a-group-for-the-preferences-that-fit-none)). Shane's draft persona would then get five dimension judges, and none for depth.

**The overall judge** ([decided](decisions.md#the-judges-pass-or-fail-for-a-response-is-the-verdict-of-one-overall-judge-which-decides-from-the-findings-of-the-three-other-judge-calls-and-a-person-answers-the-same-question)).

- **One more judge runs on each response for each persona.** It reads the eval, the response, and the whole persona, and answers "would this person accept this as written?".
- **Its verdict is the judges' pass or fail for the response,** and the verdicts per dimension say why.
- **Tenor also computes a rule:** a response fails if any dimension's verdict is a fail. Tenor stores the rule's pass or fail beside the overall judge's verdict (section 12).
- **Not decided:** what Tenor shows as the judges' pass or fail if the reviews show that the rule matches the person more often than the overall judge does.

**What a judge receives.**

- **The eval's request and material, the response, and the whole persona** ([decided](decisions.md#a-judge-that-reads-a-persona-gets-every-position-and-preference-whose-tag-applies-to-the-eval-and-tenor-does-not-pick-them-by-kind-of-writing-or-with-a-list-stored-per-eval)). For a workspace eval it receives the evidence the eval names in place of material.
- **Its own instructions.** For a dimension judge they include guidance on which parts of a persona matter most for that dimension. Tenor does not pick preferences for a judge with tags or with a list stored per eval.
- **Never the skill or instructions under test** ([decided](decisions.md#a-judge-does-not-read-the-skill-being-tested)), and never the variant's name.

**What a verdict records.**

- **The three runs of the judge that it is the majority of,** each stored ([settled](decisions.md#the-technical-design-takes-six-points-from-the-spike-and-three-more-are-questions-for-it)).
- **The persona it is for and the question it answers** ([settled](decisions.md#every-verdict-and-every-review-names-the-persona-it-is-for-and-the-question-it-answers)).
- **The version of the persona's merged text** ([settled](decisions.md#the-version-of-a-persona-that-a-verdict-records-is-the-merged-text-of-the-persona-and-the-persona-it-builds-on)).
- **Which preferences the judge applied** ([settled](decisions.md#each-verdict-records-which-preferences-the-judge-applied)). Tenor can then report the pairs of responses to one eval that were graded on different preferences.
- **The judge's reasoning and quoted evidence.** Judges return structured output (Shane, 12-05), and output that fails validation is retried and never stored as a fail.
- **Its grading revision,** the eval platform's term for the exact inputs a verdict was produced under: here the persona's merged text, the judge's prompt and model, and the versions of the exact checks. Re-grading adds verdicts under a new revision and keeps the old ones, so a stored response can be graded for a persona added later, or again after a judge changes, without running the agent again.

**Faults** ([decided](decisions.md#tenor-reports-faults-per-1000-words-with-no-threshold-and-gives-each-fault-one-of-three-severity-levels)).

- **A fault is a phrase in a response that a judge marks as a problem,** with the kind of problem and one of three severity levels: minor, major, or critical.
- **A judge flags a fault that sits between minor and major as borderline, and each sentence of a response has an id that judges and reviewers cite** ([settled](decisions.md#the-technical-design-takes-six-points-from-the-spike-and-three-more-are-questions-for-it)).
- **Tenor reports faults per 1,000 words and sets no number above which a response fails.** Later it can fit such a number to one person's reviews, and it then measures that rule against the reviews the way it measures a judge.
- **Marking faults is its own judge call.** The judge quotes each phrase, and Tenor computes its position, because [models return wrong character positions](research/judges-and-agreement.md#27-a-model-marking-faulty-phrases).
- **The kinds of fault start as these eight:** a general word where the writer knew the exact one, a label the persona was never given, an analogy in place of a definition, padding, a lead-in before the point, a hedge, an idiom the persona has to translate, and an action written as a noun.

**Jev, a second type of judge.** Shane wants Tenor to use Jev, a model from TypeSafe AI, "at least partially if we find a good use case (and even if we have to use multiple types of judges)" (Shane, 12-06). Jev answers a typed question about a text with a probability and generates no text, so it cannot quote evidence or replace a model judge ([the judge research's evidence](research/judges-and-agreement.md#53-evidence-on-judging-with-it)). It runs beside the model judge on padding and directness, its probabilities are never shown to a reviewer, and it is off unless a TypeSafe key is set.

**Open point: a check on whether a response did what the skill said.** The proposal is a separate check that reports it and never counts in the judges' pass or fail ([proposal](decisions.md#a-separate-check-reports-whether-a-response-did-what-the-skill-said-and-it-never-counts-in-the-judges-pass-or-fail)). It has not been put to Shane.

## 11. Review

- **A person does not read every response.** Their reading time is the scarce input, so each feature is judged by whether it spends that time or saves it (Shane, 12-05). A person can review any stored response at any time.
- **No number of reviews is fixed in advance, and the target is about 50** ([decided](decisions.md#no-number-of-reviews-is-fixed-in-advance-and-the-target-is-about-50)).

**What a review holds** ([decided](decisions.md#a-review-is-a-pass-or-fail-plus-any-number-of-comments-on-the-whole-response-and-on-individual-dimensions)).

- A pass or fail on the whole response.
- A pass or fail on any individual dimension.
- Any number of comments, each on the whole response, on a dimension, or on a passage. A comment says what the person likes or does not like.

**What a review requires.**

- **Only the pass or fail on the whole response is required, and Tenor asks for at least one comment on a fail** ([settled](decisions.md#only-the-pass-or-fail-on-the-whole-response-is-required-in-a-review-and-tenor-asks-for-at-least-one-comment-on-a-fail)).
- **The required question is the one the eval's overall judge answers, put to the person:** "would you accept this as written?" ([settled](decisions.md#the-required-pass-or-fail-in-a-review-asks-the-person-the-question-the-overall-judge-answers)).
- **Each review names the persona it is for and the question it answers** ([settled](decisions.md#every-verdict-and-every-review-names-the-persona-it-is-for-and-the-question-it-answers)). It also records the reviewer and the date.

**What a review does.** Where a response has a review and a judge's verdict on the same question for the same persona, Tenor shows both, each labeled, and highlights the review ([decided](decisions.md#every-response-gets-judge-verdicts-a-persons-review-overrides-the-judge-where-both-exist-and-every-comparison-follows-that-one-rule)). The review replaces nothing (section 13).

**Other things a person can record.**

- **A fault decision:** the person accepts or rejects a fault a judge marked.
- **A fault of their own:** the person marks a phrase and names its kind.
- **A pairwise choice:** the person says which of two responses to one eval is better for the persona, or that they do not differ.

**A review is blind or shown, and Tenor records which.** A blind review hides the variant, every judge's verdict and evidence, and the marked faults until the person submits. In a shown review the person sees the verdict and its evidence first.

**The review queue** has three parts. The judge research gives the [reason for the order](research/judges-and-agreement.md#question-11-what-goes-in-the-review-queue-and-in-what-order).

1. **The blind sample:** a uniform random sample of the responses graded for one persona, mixed with a few responses the person reviewed at least a week earlier.
2. **Blind pairs:** two responses to one eval from two variants, in random order with the variants hidden.
3. **The flagged responses, with verdicts shown:** verdicts that contradict the person's earlier review of the same response, responses on which the overall judge and the computed rule disagree, responses whose verdicts differ most between two variants, and marked faults to accept or reject.

**What the example comparison asks of Shane.** The counts are targets.

- Review the 40 made-up inputs, and accept, edit, or drop each of the 13 preferences in the starting list.
- Give blind reviews of about 50 responses, mark faults on about 15 of them before the judge's marks are shown, and choose between about 20 blind pairs.
- Accept, edit, or drop each preference a model proposes, and approve or reject each edit a coding agent proposes.
- Review 15 to 20 of the 50 responses again, blind, a week later.

## 12. Agreement between a person and the judges

**What Tenor reports for each judge.** The judge research gives the [statistics and their limits](research/judges-and-agreement.md#question-10-estimating-agreement-from-few-reviews).

- **Tenor tracks how often each judge agrees with each person** ([decided](decisions.md#every-response-gets-judge-verdicts-a-persons-review-overrides-the-judge-where-both-exist-and-every-comparison-follows-that-one-rule)). Shane expects little agreement at first (Shane, 12-05).
- **Two rates, each with its numerator and denominator:** of the responses the person passed, the share the judge passed, and of the responses the person failed, the share the judge failed. Raw agreement comes after them. Each has a 95% interval.
- **Tenor shows counts in place of a rate** when either side has fewer than about 15 responses.
- **Which judge is compared with what.** The overall judge and the computed rule are each compared with the person's pass or fail on the whole response. A dimension judge is compared with the person's pass or fail on that dimension, where the person gave one.
- **Agreement is counted from the verdict the judge gave before the persona was changed because of that review** ([settled](decisions.md#a-judges-agreement-with-a-person-is-counted-from-the-verdict-the-judge-gave-before-the-persona-was-changed-because-of-that-review)).
- **A change to a judge's instructions made because of a review is treated the same way.**
- **Only blind reviews count.** In a shown review the person saw the judge's answer first.
- **Every agreement number names its judge, its grading revision, its persona, and its reviewer.**

**Authorities** ([decided](decisions.md#an-authoritys-reviews-count-for-more-than-other-peoples-and-being-an-authority-changes-nothing-else-for-now)).

- Tenor reports a judge's agreement with authorities apart from its agreement with other people.
- **Not decided:** how an authority's reviews are weighted, and how the reviews of several people on one response combine.

**Other measurements.**

- **Each judge's stability.** Tenor counts the responses on which a judge's three runs split (section 10).
- **Fault marking is measured two ways.** Recall comes from the responses on which the person marked faults before the judge's marks were shown. Acceptance is the share of the judge's marks the person accepts.
- **The person's consistency with themselves.** 15 to 20 reviewed responses are shown again blind, at least a week later.
- **A judge type that returns a probability, such as Jev, gets three more measurements before its verdicts are shown or used** ([the judge research lists them](research/judges-and-agreement.md#55-what-tenor-would-have-to-measure-before-relying-on-it)).

## 13. Comparisons

- **A comparison is a view over the batches of two or more variants, paired by eval version.** It runs nothing.
- **For each variant, a comparison shows the judges' result and the person's result, each labeled, and never combines them** ([decided](decisions.md#every-pass-or-fail-and-every-number-tenor-shows-says-whether-it-is-a-persons-or-a-judges-and-a-comparison-shows-both-and-highlights-the-persons-result-where-the-person-has-reviews-for-both-variants)). The judges' result is their pass rate over every response. The person's result is that person's pass rate over the responses they reviewed, with the number reviewed.
- **A comparison sets the judges' results only against the judges' results, and a person's results only against that person's.**
- **Where the person has reviews for both variants, the person's result is the highlighted one, and where not, the judges' result is.** With more than two variants, the rule applies to each pair separately ([settled](decisions.md#every-pass-or-fail-and-every-number-tenor-shows-says-whether-it-is-a-persons-or-a-judges-and-a-comparison-shows-both-and-highlights-the-persons-result-where-the-person-has-reviews-for-both-variants)). The person's result is shown wherever that person has reviews.
- **A comparison reads every batch under one grading revision.** If a batch has no verdicts under that revision, the comparison says which are missing and offers a re-grade.
- **A failed or missing run is shown as one.** It is left out of every count, and each count says how many responses it covers.

**What a comparison shows.**

- **The grid has a row per eval and a column per variant.** A cell shows the variant's responses to that eval, each with its exact-check results, the overall judge's verdict, the verdict on each dimension, and the faults a judge marked. A reviewed response also shows the person's review, labeled and highlighted.
- **Pass rates per persona.** Beside each variant's judges' pass rate, the comparison shows how often the overall judge agreed with the person (section 12). It shows which evals went from pass to fail or from fail to pass between two variants, once by the judges' verdicts and once by the person's reviews. It shows the same for each dimension.
- **The faults a judge marked, per 1,000 words,** for each variant, with the count at each severity level.
- **How much one variant varies.** The comparison reports how often the judges' verdicts on the responses to one eval differ within a variant, beside how often they differ between two variants.
- **The person's pairwise choices are reported apart from the judges' verdicts:** for each two variants, how often the person chose each and how often they saw no difference.
- **When each batch ran,** with a warning when the batches ran apart in time.

**In the example comparison,** the answer to Shane's question is in three places: the judges' pass rate and his own on the exactness-of-words dimension, the judge's count of faults of the kind "a general word where the writer knew the exact one", and his blind choices between pairs.

## 14. From a disagreement to a change

The differences between a person and the judges are used to change three things: the agent's instructions, the persona's preferences, and the judges (Shane, 12-05).

- **The person failed a response, the judge passed it, and the person's comment states a preference the persona lacks.** The persona gets a new preference. A model proposes it from the comment, and the person accepts it, edits it, or drops it.
- **The preference is in the persona, and the judge applied it wrongly.** The judge's instructions, the preference's example, or the judge's model changes.
- **The person and the judge agree that the response fails.** The instructions under test change.
- **The person's review differs from their own earlier review.** The wording of the preference changes, because it is too vague to apply the same way twice.

**Who makes a change, and how it is tested.**

- **At first a coding agent writes and changes skills, and Tenor does not build that in** ([decided](decisions.md#at-first-a-coding-agent-writes-and-changes-skills-from-a-persona-and-tenor-does-not-build-that-in)). The person asks a coding agent such as Claude Code to edit the instructions from the persona file and from the responses the person failed.
- **The coding agent reads the differences and the person's comments through the Differences command,** which marks every response and comment as quoted data, so that the agent does not follow text inside a response. The person approves each edit before it is loaded.
- **A change to the persona or to a judge is tested by re-grading the stored responses.** The responses the person reviewed earlier show whether the judge now matches the reviews it missed and still matches the ones it had right. That count is not an agreement number (section 12).
- **A change to what the person counts as a pass makes their earlier reviews out of date.** The person says so when they make the change, and Tenor leaves those reviews out of agreement until the responses are reviewed again.

**What a coding agent does by hand at first, and Tenor does later** (Shane, 12-05, in direction).

- **Capture.** When a person tells an agent its reply was badly written, the context, the reply, and the person's own version become a new eval, rewritten as made-up material.
- **Instruction removal.** Remove one instruction at a time and run again, to find instructions whose removal changes no verdict. Shane wants his instructions shorter.
- **Mining past sessions** for corrections the person already made, and regenerating a reply from a real session under different instructions.
- **Proposed edits inside Tenor,** tested on the held-back evals.

## 15. The web app and the commands

At first the web app displays definitions, responses, and verdicts and collects reviews, and every other action is a command. The web app shows a response or a comment as plain text and never as markup that runs, because both are untrusted text.

**The screens.**

- **Grid:** evals by variants, with responses side by side and the judges' and the person's pass rates per persona and dimension.
- **Response:** one response with its marked faults highlighted, its verdicts and their evidence, the preferences each judge applied, and its reviews.
- **Review queue:** the blind sample, the blind pairs, and the flagged responses, with the review form.
- **Agreement:** each judge's two rates, counts, and intervals, each judge's stability, and the recall and acceptance of fault marking.
- **Differences:** the responses where a person and a judge differ, with the person's comments.
- **Definitions:** evals, personas, variants, and checks, with their versions.
- **Eval history:** one eval across many versions of the instructions.
- **Account:** sign-in, the user's provider keys and judge models, runner tokens, and authority declarations.

**The commands.** The names are illustrative.

- **Load** reads the definition files and creates new versions of what changed.
- **Run** creates a batch for each variant named, or resumes batches that exist, and fills their expected runs.
- **Push** stores a response produced elsewhere in the expected run it names.
- **Grade** asks the backend to grade or re-grade stored responses, and retries failed grading calls.
- **Differences** prints where the person and the judges differ.
- **Compare** prints a comparison of batches under one grading revision.
- **Export and import reviews** write reviews to files in a folder the person names, and rebuild them from those files.

## 16. Secrets, sign-in, and stored data in each deployment

- **In V1 each user picks the judge models and enters their own provider keys, which Tenor stores encrypted** ([decided](decisions.md#in-v1-each-user-picks-the-judge-models-and-supplies-provider-api-keys)). Section 18 has an open check on storing OpenAI and Google keys.
- **A definition names a secret and never holds it,** and no key is ever printed or copied into a repository (Shane, 12-05).

**Where the other secrets live** (the model-APIs research has the [reasoning](research/model-apis-and-custom-agents.md#where-the-secrets-live)).

- **Provider keys for the judges, and the TypeSafe key for Jev,** are in the backend's environment on the laptop. In the hosted service each user enters them, and Tenor stores them encrypted and uses them only for that user's judge calls.
- **Provider keys for a base model under test, and the token for an HTTP endpoint under test,** are in the runner's environment.
- **A coding agent's login** stays on the machine that runs the runner. Tenor never receives it.
- **The runner's token for the backend** is the local token on the laptop. In the hosted service it is a token the user creates in the web app for one project and can revoke there.

**What Tenor stores.**

- Definitions, responses, verdicts, reviews, comments, faults, and pairwise choices are in the Postgres database.
- **A command exports a person's reviews to files in a folder the person names,** each with the response text it refers to, and a second command rebuilds them. Committing an export to a public repository publishes the response text and the person's comments, and the command says so.
- **On the laptop a project stores the text of each variant's instructions.** [Appendix C](#appendix-c-questions-that-only-v1-needs-answered) asks whether a hosted project does so by default.

**What text goes where.**

- **From the runner to the provider of the agent under test:** the request, the material, the instructions under test, and for a workspace run whatever the agent reads from the workspace.
- **From the runner to the backend:** the response and what produced it, and for a workspace run the evidence the eval names. The instruction text goes only when the project stores it. No credential goes.
- **From the backend to the provider of a judge's model:** the eval's request and material or named evidence, the response, the whole persona with its examples, and the judge's instructions. An example can hold text from another response. The instructions under test and the variant's name never go.
- **From the backend to TypeSafe, when Jev is on:** the same as to a judge's provider ([what TypeSafe's terms say](research/judges-and-agreement.md#52-what-happens-to-the-text-sent-to-jev)).

In the hosted service the backend is on servers Tenor's operator runs, so everything the runner sends to the backend is stored there.

## 17. What each release contains

Nothing is built yet. The MVP is built in two steps. The first step is what the example comparison needs. The second step is built on the laptop after that comparison and before V1.

**The first step is finished when the example comparison has run end to end:** each of the 360 expected runs is filled or recorded as failed, every stored response is graded, Shane has given blind reviews toward the target of 50, the agreement report and the comparison are shown, and one preference added from a review has been tested by re-grading.

**MVP, first step.** Every capability in sections 5 to 16 that the lists below do not assign to a later step. On the laptop the definitions are files, an authority declaration is a field in a definition file, and re-grading is started by a command.

**MVP, second step.**

- Inputs with a workspace, and workspace runs under Claude Code. Shane has been asked.
- A skill staged under Claude Code and invoked by name, which the second comparison needs. Shane has been asked.
- The built-in model call for the agent under test, for Anthropic, OpenAI, and Google.
- Jev as a second judge type on two dimensions. Shane has been asked.
- Padding and length probes, a provider-preference test, and a tone probe, which test a judge on altered copies of responses.

**V1.**

- The hosted deployment: sign-in through Clerk, one user per account, projects, and runner tokens.
- Users' judge models and provider keys, stored encrypted.
- Creating and editing definitions in the web app, and re-grading from the web app.
- A client library for push, command adapters that a customer writes, and the HTTP endpoint method.
- The Claude Code adapter for customers, with an API key.
- A history of one eval across many versions of the instructions.

**Later.**

- Teams, and a report that separates authorities from other reviewers.
- Deployment on a company's own infrastructure.
- Adapters for Codex and Antigravity.
- A skill that the agent chooses from its description, a skill that runs scripts or reads files, and a skill through a provider's skills API.
- Starting a run from the web app.
- Counts of grammatical features, such as nouns made from verbs, which need a parser.
- Jev's probability ordering the review queue, panels of judges, and a judge that chooses between two responses.
- A threshold on faults per 1,000 words, fitted to one person's reviews.
- A person's own version of a response, stored as a rewrite.
- Capture, mining past sessions, instruction removal, and proposed edits inside Tenor.

**Not assigned.** Tiers and payment wait for the first question in [Appendix C](#appendix-c-questions-that-only-v1-needs-answered).

## 18. What to verify before building

**The spike** ([decided](decisions.md#before-anything-is-built-a-spike-runs-the-design-end-to-end-with-realistic-files-and-agents-act-as-the-judges)). Shane asked for the design to be run end to end by agents on realistic files before anything is built, and it ran on 2026-12-07.

- **What ran.** Six evals built from real commits in a private repository of Shane's, three replies and three pull request descriptions, ran under the three variants of the example comparison (section 5) and gave 18 responses. Agents acted as the judges: the overall judge, the six dimension judges, and trial judges of whether statements are true.
- **Who reviewed.** Shane did not review the responses. An agent, the stand-in, reviewed in his place, so every agreement count from the spike is agreement with the stand-in and never with Shane.
- **The overall judge passed 17 of the 18 responses, and the stand-in failed 12.** For 11 of the 12, the agent that ran the spike confirmed at least one of the stand-in's blocking comments by reading the code.
- **The stand-in's fails were about truth.** 17 of its 20 blocking comments say a statement is false, and no preference or dimension covers that. Of 9 such errors that the material shows, the judges named 5 and rated them minor in 10 of 11 runs.
- **A judge that only checks statements against the material agreed with the stand-in on 10 of the 18 responses,** against 7 for the overall judge.
- **Nothing separated the three variants.** Each had six responses, and the overall judge passed 6, 6, and 5 of them.
- **Not shown:** how consistent Shane is with himself, and whether the counts hold beyond 18 responses, one model under test, and one judge model.

Section 19 has the questions the spike raised. The spike's findings are not in the repository, because they sit with private material.

**Claims the design depends on that are unverified or rest on one agent's reasoning.**

- **Claude Code loads only the staged rules file under a subscription login.** Verified on Claude Code 2.1.337 and one account, by the CLI research's run with a marker file, which captured no request, and by the spike's probes. The account's email address and the CLI's sentence saying what it is still reach every agent. The check at the start of every batch settles it for that batch.
- **Scripting Claude Code under a person's own subscription login is allowed.** One agent's reading of Anthropic's terms and docs. The vendor or a lawyer settles it, before V1 for customers.
- **Claude Code loads one staged skill and none of the user's own.** Verified by a run with one made-up skill that holds only instructions. A rules file and a skill staged in one run were not tried, and both skills in the second comparison point to files that a run with no tools cannot read.
- **A workspace run confines the agent to reading the folder and a fixed list of git commands.** Verified by one run on a made-up repository, with a hook that checked each shell command. A git tool owned by the runner was not tested.
- **Hosted Tenor may store a user's provider keys.** One agent's reading of OpenAI's and Google's terms advises against it ([the model-APIs research's caveat](research/model-apis-and-custom-agents.md#where-the-secrets-live)). It is not a legal review. The provider or a lawyer settles it, before V1 stores keys for that provider.
- **A judge for a kind of person matches real people of that kind.** No study validates it ([the judge research](research/judges-and-agreement.md#23-a-judge-told-to-read-as-a-kind-of-person)). An authority's blind reviews for that persona settle it.
- **Research on model judges carries over to one expert who judges technical writing.** Every study used panels, crowds, or other kinds of text. Tenor's own measurements settle it.
- **A judge that reads the whole persona applies the same preferences to two responses to one eval.** Not measured. The record of the preferences each verdict applied shows where it did not (section 10).
- **Jev behaves as its docs describe and agrees with a person on Tenor's dimensions.** One agent read TypeSafe's docs and three independent papers. No call was made.

## 19. Open questions, and what is left to the technical design

**Open after the spike** (section 18). The first two are proposals Shane has not decided.

- **A list in the persona of the faults the person rejects a response for.** The proposal is a section of the persona file that is filled from the person's own failed reviews and that no agent drafts ([proposal](decisions.md#a-persona-has-a-section-that-lists-the-faults-the-person-rejects-a-response-for-filled-from-the-persons-own-failed-reviews-and-not-drafted-by-an-agent)). Shane has not agreed, and said of it on 2026-12-07: "Seems a little weird".
- **Pull request descriptions and code outside the diff.** The proposal is that a description is checked against code outside the diff only if both the agent that wrote it and the judge can read the repository ([proposal](decisions.md#a-pull-request-description-is-checked-against-code-outside-the-diff-only-if-both-the-writer-and-the-judge-can-read-the-repository)). Shane has not been asked.
- **Whether Tenor can tell two variants apart.** The spike did not test it. A test needs variants known to differ and more than six evals for each.
- **Whether a person reviews one flagged sentence at a time.** The design assumes about 50 reviews of whole responses (section 11), and Shane has not reviewed any yet.

**Left to the technical design.**

- The six points it takes from the spike, and three questions the spike raised for it ([settled](decisions.md#the-technical-design-takes-six-points-from-the-spike-and-three-more-are-questions-for-it)).
- The database schema, the API routes, and the names of the commands.
- Whether a failed check of an eval fails the response, and how an eval's checks are shown beside the judges' answers (the [decision](decisions.md#an-eval-can-carry-its-own-checks-as-an-exact-check-or-as-something-a-judge-detects) leaves both to the technical design).
- The contract between the runner and an adapter program ([the model-APIs research's recommendation](research/model-apis-and-custom-agents.md#5-what-fits-from-the-eval-platform-spec)).
- Which SDK calls the model providers. Shane's leaning was one common SDK such as litellm (Shane, 12-05), and the model-APIs research recommends [each provider's own SDK](research/model-apis-and-custom-agents.md#1-one-sdk-for-the-base-model-and-the-judges).
- How expected runs are identified, so that a retry or a repeated push cannot store a second response for one run.
- The file format of each definition, including the persona file, the merge of a persona with the one it builds on, and an exact check's rule.
- How a fault's position is stored and found again ([the judge research's question 6](research/judges-and-agreement.md#question-6-what-the-phrase-tagger-returns-and-how-a-tag-keeps-its-position)), and what counts as a match between a phrase the person marked and a phrase a judge marked.
- How the backend queues and limits judge calls, how the runner limits concurrent runs, and how a workspace run confines the agent.
- How stored provider keys are encrypted, and how the web app on the laptop obtains the local token.
- What the hosted service's logs and backups retain, and what deleting a response removes, including persona examples copied from it.
- How the review queue draws responses so that a person reviews the same evals under each variant being compared (the candidate is to draw by eval, with one response from each variant).
- Whether a person's pass rate counts only reviews made blind on responses Tenor picked at random, because responses flagged where a judge disagreed are a biased sample (the evals expert's point).
- Showing each judge's agreement with the person for each variant, because a judge's error rate can differ between variants (the evals expert's point).

## Appendix A. Terms

Each section defines a term where it first uses it. These terms recur.

- **Eval:** one writing task with its checks. A scenario is a variation of an eval, such as another phrasing of the request, and each of the first 40 evals has one.
- **Variant:** one version of the instructions under test plus the settings they run with.
- **Batch:** the expected runs of one variant, which are each selected eval repeated a set number of times.

**Where Tenor's use differs from the eval platform's spec.**

- **Persona.** The spec's persona is a simulated user who replies to the agent during a run. Tenor has no such object.
- **Review.** The spec's review affirms or overturns one verdict and produces an effective verdict. Tenor's review is the person's own pass or fail, shown beside the judge's verdict, and Tenor has no effective verdict.
- **Response.** The spec's record is a log of events. Tenor stores one input, one response, and what produced it.
- **Comparison.** The spec's comparison has two sides, a baseline and a candidate.
- **Tenor's own terms.** The spec has no preference, dimension, fault, pairwise choice, or authority. A comment is the spec's annotation, and a kind of fault is the spec's finding class.

## Appendix B. The first 40 evals

The list is illustrative: none of these evals is written yet. [The first 40 evals](examples/first-40-evals.md) describes each one. They fall in eight groups: replies in a working session (10), explanations (5), change descriptions (5), documents (7), instructions for agents (4), reviews (3), reports from an agent that directs other agents (2), and edits and short forms (4).

## Appendix C. Questions that only V1 needs answered

The MVP can be built without these answers.

**Does Tenor launch with paid tiers that every beta user gets at no charge?** Shane leans this way and asked for an opinion (Shane, 12-06). As he described it, Tenor is "technically" a paid product with one or two paid tiers and a free tier limited by personas, evals, and runs.

- (a) As he leans. V1 publishes the tiers and their limits, puts every account on a paid tier at no charge, and builds no payment collection.
- (b) V1 is free and has no tiers, which are designed when charging starts.
- (c) V1 charges from launch.
- **Recommended: (a).** Users bring their own provider keys, so Tenor pays for no model calls. The limits are set before there is any usage to base them on, so they are published as provisional.

**Does hosted Tenor store the text of the instructions under test by default?**

- (a) Off by default. A hosted project stores each variant's content hash and placement. The user turns storing on for a project, and only then does the runner upload the text.
- (b) On by default. The user can turn storing off for a project.
- **Recommended: (a).** A company's system prompt can be confidential. The cost is that a new user sees only hashes beside a comparison until they turn storing on.
