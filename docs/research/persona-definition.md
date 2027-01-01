# How to write down what a persona wants from writing

Tenor needs one written definition per persona, and that definition has to work for four uses: a judge grades against it, a person maintains it, a child persona overrides parts of it, and a coding agent turns it into instructions. It also has to cover several kinds of writing, such as a report, an email, and a summary, without the person writing everything once per kind. Three problems with the proposed form, a list of one-sentence preferences grouped by dimension with tags that limit some preferences to a kind of writing, show up when Shane's own rules are written in it:

- **About a third of the rules have no dimension.** About 10 of the 33 rules in [`global/style.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/global/style.md) in Shane's `skills` repository (commit `05cccbe`), the file of writing rules Shane's agents load today, fit none of the six dimensions. Examples are "answer numbered questions under the same numbers" and "no em dashes".
- **The form has no place for the shape of a kind of text.** What a CEO wants in a report is mostly which parts come first and what each contains. A dimension-grouped list holds that only as scattered sentences with tags.
- **Tags cannot select which preferences apply to an eval.** A pull request description is a technical document, text sent in Shane's name, and a pull request description at once. An eval tagged with one of these leaves out the preferences tagged with the others, and nothing reports what was left out.

I recommend candidate 5, "preferences by kind of writing", with the judge given the whole persona:

- **Base preferences.** A persona file has a short description and a list of preferences that hold for all writing to the persona.
- **One section per kind of writing.** Each section gives the order of the parts of that kind of text and adds the preferences that hold only for that kind. Writing to the persona is kept apart from writing as the persona. The sections organize the file for the person; they do not decide what a judge receives.
- **What a preference is.** Each preference is one sentence in the person's words, with an id, the dimension it is judged on, and an optional reason and an optional before-and-after pair.
- **What a judge receives.** The whole persona, after a child persona's changes are applied; the eval's own criteria, labelled as the eval's; and a mark on each preference that applies to this eval. A model drafts the list of applicable preferences once, when the eval is created, the person corrects it, and Tenor stores it with the eval.

The evidence for the form is indirect. Judges agree with people more when criteria are separate yes-or-no statements in a person's own words. Style tools, content-design guides, and coding assistants all keep what stays fixed apart from what changes by situation. No study compares these forms for a persona's writing preferences. The evidence for giving the judge the whole persona is closer to Tenor's case: judges given only the relevant part of a user's history raised false alarms on 24.0% of correct responses, against 12.5% for judges given all of it with that part highlighted, and judges were far worse than people at deciding which parts of the history applied (both in PersEvalBench). No study tests a definition as short as a persona file, which is a few hundred to about 2,700 tokens.

This file answers five questions and one follow-up, in this order, because the persona files matter most:

- Questions 3 and 4, the candidate forms with two personas in each: [The candidates, each with the two personas](#the-candidates-each-with-the-two-personas-illustrative).
- Shane's follow-up question, whether the judge should receive the whole persona: [When the judge receives the whole persona](#when-the-judge-receives-the-whole-persona-and-the-eval-adds-its-own-criteria).
- Question 1, how tools and practices write down what an audience wants: [How tools, guides, assistants, and research write it down](#how-tools-guides-assistants-and-research-write-it-down).
- Question 2, the evidence on which form works, including a judge given a whole definition: [Evidence on which form works](#evidence-on-which-form-works).
- Question 5, the recommendation: [Recommendation](#recommendation).

The research was done on 2026-12-06.

## How claims are marked

- **Where it was read.** Each claim about a source names where it was read: a vendor page or a paper's body (with the section, table, or page), the abstract only, or a search summary. "Not verified" means nobody read a source for it.
- **Who read it.** Six research agents working for me read the sources and saved their text. I searched the saved text for the quotations and figures cited here and found them as quoted, except where [Sources](#sources) marks a source "Agent".
- **(inference)** marks my own reasoning from the sourced facts. **Illustrative** marks the persona files, which are drafts for comparison.
- **Scope.** No study below tests what Tenor does: a judge or a writing model given one persona's written preferences, with only the form of the definition changed. Every result is a transfer from a nearby setting.

## Terms

- **Persona:** a kind of person, such as a CEO, or one person, such as Shane, together with the written definition of what they want from writing.
- **Persona definition:** the file that says what a persona wants. This document compares forms of it.
- **Preference:** one statement of one thing a persona wants, such as "the first sentence says what you need from them and by when".
- **Dimension:** an aspect of writing that a judge grades. The list in Shane's original brief, since removed from the repository, has six: exactness of words (the specific word or a general one), directness (the point stated outright or approached through a lead-in), padding (words that add nothing), what is left to the person to work out, depth (more or less detail than the request calls for), and how claims are marked (which claims were checked, sourced, or guessed).
- **Judge:** a model that reads an agent's response and the persona definition, and returns pass or fail on one dimension with evidence.
- **Kind of writing:** what the text is and who gets it. Shane named two groups. Writing to the persona includes a report, a technical explanation, a summary, and a reply. Writing as the persona is text an agent drafts for the person to send, such as an email. One text can be several kinds at once.
- **Parent and child persona:** a child persona starts from its parent's definition and replaces, removes, or adds parts. "Dana, a CEO" is a child of "CEO".
- **Eval:** one test case: a request to the agent under test, the persona or personas it is written for, the eval's criteria, and its applicability list.
- **Eval criteria:** statements written for one eval, in the person's words, that hold only for that request, such as "the description says what happens to an upload that fails all three retries".
- **Applicability list:** the list, stored with an eval, of the persona's preferences that apply to that eval. A model drafts it when the eval is created, and the person corrects it.
- **Agent under test:** the agent whose responses Tenor grades. Its instructions are files such as a rules file (`CLAUDE.md`, `AGENTS.md`) or a skill (a file of instructions that the agent loads when a request matches the skill's description).

## What a persona definition has to do

| Use | What it needs from the definition |
|---|---|
| A judge grades a response against it. | The judge needs every preference that could bear on the response, the eval's own criteria, and a record of which preferences this eval is graded on. No preference may be lost because nobody tagged it. |
| A person writes it and keeps it current. | After a disagreement with a judge, the person edits one preference, and the edit is easy to find and to see in a diff. |
| A child persona builds on it. | "Dana, a CEO" replaces or removes named parts of "CEO", and Tenor applies the change before any judge runs. |
| A coding agent generates instructions from it. | The agent copies the person's words into a rules file or a skill, as Shane expects, and can produce one skill per kind of writing. |
| It covers several kinds of writing. | What holds for every kind is written once, and what changes by kind is written only where it changes. |

## The candidates, each with the two personas (illustrative)

All persona files in this section are illustrative drafts for comparison, not proposals for Shane's or a CEO's actual wants. Shane's files are condensed from `style.md` at commit `05cccbe`, the file of writing rules his agents load today. Each Shane file notes what comes from somewhere else. The CEO files are invented. The nearest source is the statement in a technical writing handbook, cited in [personas-and-verdicts.md](personas-and-verdicts.md), that managers "read for the bottom line"; no study of how CEOs read was found. Each candidate ends with "Dana, a CEO", a child persona that starts from the CEO file, to show how replacing and removing parts works in that form.

The kinds of writing used in the examples are:

- **Writing to the persona:** a reply in a conversation, a decision report, a technical explanation, a summary, and a recap or status update.
- **Writing as the persona:** an email the CEO sends, and a commit message or a comment posted for Shane.

### Candidate 1: a preference list (the proposed three-part file)

**What the person writes.** A name and optional parent; two or three sentences describing the person; and a list of preferences, each one sentence with an id, grouped under the dimension a judge grades it on. A preference with a tag in brackets, such as `[email]`, applies only to evals with the same tag.

**Shane**

```markdown
# Persona: Shane
Parent: none
Shane is a software and machine learning engineer who knows the field. He reads an
agent's reply between other work. He has seen only his own messages and the agent's
replies, not the files the agent read or the commands it ran.

## Exactness of words
- exact-word: Use the specific word, the real name of the file, command, or field, and the number.
- software-verb: For what software does, use the verb for the operation, such as "reads" or
  "sends", not a verb of knowing, such as "learns" or "sees".
- literal: Say what happens in literal words, not in an idiom he has to translate.
- one-name: Define a term he might not know where it first appears, then use the same name every time.
- only-if: Write a condition with "only if", and keep every condition the statement needs.

## Directness
- answer-first: The first sentence of a reply or a section is the answer, the outcome, or the decision.
- point-first: State each point directly, with the quoted text or the number in the statement.
- limitation: State a limitation as what the thing cannot do, then the cause.

## Padding
- adds-nothing: Leave out words he will not use, such as the checks that passed before a commit.
- no-chatbot: No flattery, filler, slogans, inflated words, forced groups of three, or closing summary.

## What is left to the person
- no-guessing: No phrase that makes him guess. If he would ask "what do you mean?", write the answer.
- unseen: When a point depends on a file, command, or output, say what it showed.
- because: Join a cause and its effect in one sentence with "so" or "because".
- such-as: A list is complete, or marked as examples with "such as".

## Depth
- fewer-points: A short answer has fewer points at less depth, in the same exact words.
- scope: Answer at the scope he asked.

## How claims are marked
- source: For a claim he might act on, say whether you checked it, took it from a named source, or are guessing.

## No dimension fits these
- no-dashes: No em or en dashes, straight quotes, no emoji. Bold only what he must not miss.
- effort: Describe effort by what a change touches, never in hours or days.
- numbered [reply]: Answer numbered questions in the same order and numbering.
- recommend [reply]: Say what you would do and why, with the tradeoff.
- decided-open [reply]: Keep what is decided apart from what is still open.
- wrong [reply]: When you were wrong, state the correct fact, with no apology.
- gap [reply]: After hours or days, re-introduce earlier work as if it were new.
```

**CEO**

```markdown
# Persona: CEO
Parent: none
A chief executive who knows the business, its numbers, and each function's main terms,
but not the specialist terms of engineering or law. Reads between meetings, often on a
phone. Most of what they read asks for a decision or reports a risk.

## Directness
- ask-first: The first sentence says what you need from them and by when, or gives the conclusion.

## Exactness of words
- numbers: Give cost, time, and risk as numbers when there are numbers.
- define: Define a specialist term in the same sentence.

## Depth
- no-mechanism: Leave out how something works unless the decision depends on it.
- one-screen [report]: A report fits on one screen, with any detail after a clear break.
- three-changes [summary]: A summary gives at most three changes, each with what it means for the business.

## Padding
- no-preamble: No greeting, background, or account of the work before the point.

## How claims are marked
- confidence: Say what is confirmed and what is a guess, because they repeat it to the board.

## No dimension fits these
- email-length [email]: An email they send is under 120 words.
- sign [email]: An email they send is signed with their first name.
```

**Dana, a CEO**

```markdown
# Persona: Dana
Parent: CEO
Dana was an engineer before becoming a CEO.
- replace define: Use engineering terms without defining them.
- remove no-mechanism
- add options-table [report]: Put the options in a table with cost, risk, and time.
- replace sign [email]: Close with "Thanks, D".
```

**How the four uses work.**

- **A child persona** lists ids from the parent and says replace, remove, or add. Tenor applies these in code before any judge runs, so the judge receives one list, and Tenor stops with an error if an id does not exist in the parent. Vale, a style checker, handles a rule that extends another rule the same way.
- **A judge** for one dimension receives the description and the preferences under that dimension, leaving out tagged preferences whose tag the eval does not carry. It can check each preference as a yes-or-no question.
- **A coding agent** copies the preferences into a rules file, grouped by dimension, and puts each tag's preferences in a separate skill or a section that applies only to that kind of writing.
- **Kinds of writing** are tags. What a CEO wants in a report is scattered across the dimension groups, and the order of a report's parts can only be written as one more sentence.

**What writing the files showed.** About 10 of the 33 rules in `style.md` fit none of the six dimensions, so Shane's file needed a group called "No dimension fits these". The judges, which run one per dimension, would grade none of those rules.

### Candidate 2: a prose guide

**What the person writes.** A page of prose in the person's own words, the form of `style.md`, `CLAUDE.md`, and the instruction files of most assistants. There are no ids, dimensions, or tags. A child persona is a second page that says what differs.

**Shane**

```markdown
# Shane

Shane is a software and machine learning engineer who knows the field. He reads an agent's
reply between other work, and he has seen only his own messages and the agent's replies,
not the files it read or the commands it ran. He wants to understand each sentence the
first time he reads it, the way a good engineer writes for a colleague who knows the
field and has not seen the work.

Two things get in the way. The first is a phrase that makes him guess: a figure of speech,
a vague word, or a reference to something never stated. If he would ask "what do you
mean?", write the answer instead. The second is words that add nothing he will use, such
as the checks that passed before a commit, or an explanation of something an engineer
already knows.

Put the answer, the outcome, or the decision in the first sentence. State each point
directly, with the number or the quoted text in the statement. Use the exact word: the
real name of the file, command, or field, and a verb for what software does ("reads",
"sends"), not a verb of knowing ("learns", "sees"). Join a cause to its effect with "so"
or "because". Write conditions with "only if", and mark an incomplete list with "such
as". Define a term he might not know the first time, then use the same name every time.
For a claim he might act on, say whether it was checked, came from a named source, or is
a guess. A short answer has fewer points at less depth, not easier words or analogies.

In a reply, answer numbered questions under the same numbers, answer at the scope he
asked, say what you would do and why with the tradeoff, and keep what is decided apart
from what is open. Push back when you disagree. When you were wrong, state the correct
fact without an apology. When he says he does not like something you wrote, talk it
through before you redraft it. When hours have passed since his last message,
re-introduce what came before.

No em or en dashes, straight quotes, and no emoji. Headings in sentence case. Bold only
what he must not miss. No flattery, filler, slogans, or closing summary. Describe effort
by what a change touches, never in hours. When following one of these rules makes a
sentence worse, keep the sentence that reads best.
```

**CEO**

```markdown
# CEO

A chief executive knows the business, its numbers, and each function's main terms, but
not the specialist terms of engineering or law. They read between meetings, often on a
phone, and decide from the first lines whether to read on. Most of what they read asks
them to decide something or reports a risk.

Start with what you need from them and by when, or with the conclusion. Give the reason,
the cost, and the risk next, as numbers where there are numbers. Leave out how something
works unless the decision depends on it, and define any specialist term in the same
sentence. Say what is confirmed and what is a guess, because they repeat it to the board.
Do not open with a greeting, background, or an account of the work.

A report fits on one screen, with detail after a clear break. A technical explanation
says what the system does for customers, what can go wrong, and what it costs, not how it
is built. A summary gives at most three changes and what each means for the business. An
email they send is under 120 words and signed with their first name.
```

**Dana, a CEO**

```markdown
# Dana
Everything in "CEO" applies, except: Dana was an engineer, so use engineering terms
without defining them, and explain how something works when it matters. Put options in
a table with cost, risk, and time. Dana's emails close with "Thanks, D".
```

**How the four uses work.**

- **A child persona** is a second page of prose. Tenor cannot apply "everything applies, except" in code, so it joins the two pages and leaves the model to settle conflicts. Claude Code, Gemini CLI, and GitHub Copilot join instruction files the same way, and Claude Code's documentation says that "if two instructions contradict each other, Claude may pick one arbitrarily".
- **A judge** receives the whole guide and has to find the sentences that bear on its dimension.
- **A coding agent** copies the guide whole, or rewrites it. `style.md` is used this way today.
- **Kinds of writing** are mentioned in the prose. Nothing selects the part that applies to an eval.

**What writing the files showed.** This form was the easiest to write for Shane, because `style.md` is already in it, and it keeps the reasons and the caveats, such as "When following one of these rules makes a sentence worse, keep the sentence that reads best". Dana's page could only say what differs in prose.

### Candidate 3: settings

**What the person writes.** A value for each of a fixed set of settings, chosen from a list, and a short list of additions for anything the settings do not cover. Tenor holds a library that turns each value into preference text for each dimension. The settings and their values come from the earlier file [Personas, individual overrides, and how verdicts are formed](personas-and-verdicts.md), which used the word "dimensions" for them. This file calls them settings and keeps the word "dimension" for an aspect of writing that a judge grades.

- `expertise`: `lay` (knows none of the field's terms), `adjacent` (knows the common terms of a neighboring field, such as a product manager reading about engineering), `field` (works in the field), or `specialist` (knows this sub-area in depth).
- `context`: `none` (has seen none of the work), `project` (knows the project, not this piece of work), or `thread` (has followed this conversation).
- `purpose`: `decide`, `act`, `understand`, `check`, or `look-up`.
- `attention`: `glance` (reads the first lines and stops unless they show a reason to go on), `scan` (reads headings and first sentences), or `full` (reads every word).
- `standing`: `senior`, `peer`, or `customer`.
- `kind`: `person`, or `agent` (a model that follows the text literally).

**Shane**

```yaml
persona: shane
parent: none
expertise: field            # software and machine learning
context: none               # has seen only his messages and the agent's replies
purpose: [understand, decide]
attention: full             # reads every word, but has little time
standing: peer
kind: person
kinds:
  reply: {}
  recap: {length: fewest points that answer the question}
additions:                  # what no setting produces; all from style.md
  - No em or en dashes, straight quotes, no emoji.
  - Use the verb for what software does ("reads"), not a verb of knowing ("learns").
  - Write a condition with "only if". Mark an incomplete list with "such as".
  - Join a cause and its effect with "so" or "because".
  - A short answer has fewer points, not easier words or analogies.
  - When a point depends on a file or command, say what it showed.
  - Say whether each claim was checked, came from a named source, or is a guess.
  - In a reply, answer numbered questions under the same numbers.
  - Say what you would do and why, with the tradeoff.
  - Keep what is decided apart from what is still open.
  - Describe effort by what a change touches, never in hours.
  # about 15 more rules from style.md would follow here
```

What Tenor's library would produce from two of the settings, for the dimension "what is left to the person": `expertise: field` gives "Do not define the field's common terms", and `context: none` gives "Define every name that belongs to this project or this conversation, and say what any file or output showed."

**CEO**

```yaml
persona: ceo
parent: none
expertise: adjacent         # each function's main terms, not engineering's specialist ones
context: project            # knows the company, not this piece of work
purpose: decide
attention: glance
standing: senior
kind: person
kinds:
  report: {length: one screen}
  summary: {length: three points}
  technical-explanation: {purpose: decide, depth: effect on customers and cost}
  email-sent-as: {length: 120 words, sign-off: first name}
additions:
  - Say what is confirmed and what is a guess.
```

**Dana, a CEO**

```yaml
persona: dana
parent: ceo
expertise: field
kinds:
  email-sent-as: {sign-off: "Thanks, D"}
additions:
  - Put the options in a table with cost, risk, and time.
```

**How the four uses work.**

- **A child persona** sets a different value for a setting, which is exact and cannot conflict.
- **A judge** receives the text that Tenor's library produces for the persona's values on its dimension, plus the additions.
- **A coding agent** receives the same generated text and additions.
- **Kinds of writing** are blocks of settings that change for one kind, such as length.

**What writing the files showed.** The CEO fit in a few lines. Shane's settings produced little of what `style.md` says, and about 25 of its 33 rules went to the additions, which is a preference list without ids or dimensions.

### Candidate 4: an example bank

**What the person writes.** Two or three sentences describing the person, then examples: rewrites (a sentence before and after, with one line on why), and whole responses the person passed or failed in review, each with a one-line note. Rules, if a judge or an instruction file needs them, are written from the examples by a model. Each example carries a dimension and, where it applies, a kind of writing.

**Shane**

```markdown
# Persona: Shane
Parent: none
Shane is a software and machine learning engineer who knows the field. He reads replies
between other work and has seen only his own messages and the agent's replies.

## Rewrites (before, after, why)
1. [exactness] Before: "The loader handles schema validation."
   After: "The loader compares the file's columns to the expected list and fails the build on any difference."
   Why: "handles" leaves him to guess what the loader does.
2. [directness] Before: "The result is higher, but for the wrong reason."
   After: "Signups rose 12% because of the pricing-page change, not the email campaign we assumed."
   Why: the number and the cause go in the statement.
3. [left to the person] Before: "The skill has its own copy of the line. I changed the line in the other file. The copy still has the old wording."
   After: "The skill has its own copy of the line, so when I changed the line in the other file, the copy kept the old wording."
   Why: join a cause to its effect.
4. [padding] Before: "Committed and pushed as a1b2c3d. Before committing I confirmed that the branch matched the remote, that the diff was unchanged, and that validation reported 0 errors."
   After: "Committed and pushed as a1b2c3d."
   Why: the checks that passed add nothing he will use.
5. [depth] Before: "Think of a mutex as the key to a single bathroom: whoever holds the key goes in."
   After: "A mutex is a lock that one thread holds at a time. A thread that asks for it while another holds it waits until it is released."
   Why: a simple explanation is a definition, not an analogy.
6. [directness] Before: "An agent connected to the app acts only when a person asks it to."
   After: "An agent connected to the app cannot react to events in the app, such as a new order. Nothing tells the agent that the event happened, so a person has to ask it to act."
   Why: say what it cannot do, then the cause.

## Whole responses reviewed (invented for illustration)
- Passed [reply]: review 31, a reply about a failed deploy. "Answered in the first sentence and said what the log showed."
- Failed [document]: review 44, a plan. "Three new labels, none defined, and effort given in days."
- Failed [recap]: review 52. "I asked for fewer points and got simpler words and an analogy."
```

Rewrites 1 to 6 are from the paired examples in `style.md`. Nothing in the file says "no em dashes" or "only if" unless an example shows it.

**CEO**

```markdown
# Persona: CEO
Parent: none
A chief executive who knows the business and its numbers but not engineering's specialist
terms. Reads between meetings, often on a phone.

## Rewrites (before, after, why)
1. [directness, report] Before: "Following up on last week's discussion, I wanted to share some thoughts on our payments vendor."
   After: "I need your approval by Friday to move payouts to Vendor B. It saves $240,000 a year; the risk is up to two days of delayed payouts during the switch."
   Why: the request, the deadline, the saving, and the risk come first.
2. [depth, technical explanation] Before: "The migration uses idempotent webhooks to guarantee exactly-once delivery."
   After: "After the switch, a customer cannot be paid twice for one order, even if a message is sent twice."
   Why: what it means for customers, not how it is built.
3. [exactness] Before: "Revenue was strong this quarter."
   After: "Revenue was $4.1M, 12% above plan."
   Why: a number, not an adjective.
4. [email sent as the CEO] Before: a 300-word note thanking the team.
   After: "Team, we hit plan: $4.1M, 12% above target. Thank you. Next quarter's priority is churn, and Priya will share the plan Monday. Alex"
   Why: short, one point per sentence, signed with a first name.

## Whole responses reviewed (invented for illustration)
- Passed [report]: a one-screen board update with a table of three options.
- Failed [report]: a two-page incident report that reached the customer impact on page two.
```

**Dana, a CEO**

```markdown
# Persona: Dana
Parent: CEO
- remove rewrite 2 (Dana reads engineering terms)
- add rewrite [report]: Before: three options described in three paragraphs.
  After: the same options in a table with columns for cost, risk, and time.
  Why: Dana compares options in a table.
```

**How the four uses work.**

- **A child persona** adds examples and removes the parent's by number.
- **A judge** receives the examples labelled with its dimension and the eval's kind of writing, and grades the response by comparing it with them.
- **A coding agent** has a model write rules from the examples, or copies the examples into the instructions.
- **Kinds of writing** are labels on the examples.

**What writing the files showed.** `style.md` has 15 before-and-after pairs, and Shane's file uses 6. A rule such as "no em dashes" or "write conditions with 'only if'" reaches the judge only if some example happens to show it.

### Candidate 5: preferences by kind of writing

**What the person writes.** A description; preferences that hold for all writing to the person; then a section for each kind of writing, split into writing to the person and writing as the person. A kind's section gives the order of the parts of that kind of text, and adds preferences that hold only for that kind. Every preference has an id and the dimension it is judged on, and may carry a reason and a before-and-after pair. Examples from reviews are added to a preference or a kind later. Ids are unique within the file, so a kind's section adds preferences and never replaces a base preference.

**Shane**

```markdown
# Persona: Shane
Parent: none
Shane is a software and machine learning engineer who knows the field. He reads replies
between other work and has seen only his own messages and the agent's replies.

## All writing to Shane or sent in his name
- answer-first (directness): The first sentence of a reply or a section is the answer, the outcome, or the decision.
- no-guessing (left to the person): No phrase that makes him guess. Why: he cannot ask what a document meant.
  Before: "The loader handles schema validation." After: "The loader compares the file's
  columns to the expected list and fails the build on any difference."
- exact-word (exactness): Use the specific word, the real name, and the number. Software verbs name the operation ("reads"), not knowing ("learns").
- unseen (left to the person): When a point depends on a file, command, or output, say what it showed. Why: he has seen only the messages.
- because (left to the person): Join a cause and its effect with "so" or "because".
- conditions (exactness): Write conditions with "only if". Mark an incomplete list with "such as".
- one-name (exactness): Define a term he might not know where it first appears, then keep the same name.
- source (claims): Say whether a claim he might act on was checked, came from a named source, or is a guess.
- adds-nothing (padding): No filler, flattery, slogans, forced groups of three, or closing summary.
- marks (format): No em or en dashes, straight quotes, no emoji. Bold only what he must not miss.

## Kinds of writing to Shane
### Reply in a conversation
Order: the answer; each numbered question answered under its number; what you recommend, why, and the tradeoff; what is decided and what is open, kept apart; what you read and ran, and what it showed.
- scope (depth): Answer at the scope he asked.
- wrong (padding): When you were wrong, state the correct fact, with no apology.
- gap (left to the person): After hours or days, re-introduce earlier work as if it were new.
### Document (design doc, plan, report)
Order: the outcome or decision in the first paragraph; then sections whose first sentence is the section's point.
- effort (depth): Describe effort by what a change touches, never in hours or days.
### Recap or status update
- fewer-points (depth): Fewer points at less depth in the same exact words, and no label that only the earlier conversation explains.

## Kinds of writing as Shane (from his global instructions and skills, not style.md)
### Commit message
Order: an imperative title under 50 characters with no trailing period; then what changed and why, in bullets when there are several changes.
### Pull request description
Order: what the change does and why; the decisions that shaped it; what to look at; how it was tested.
### Comment posted for him
- attribution (format): End with "Drafted by <agent>, reviewed by <reviewer>".
```

**CEO**

```markdown
# Persona: CEO
Parent: none
A chief executive who knows the business, its numbers, and each function's main terms,
but not engineering's or law's specialist terms. Reads between meetings, often on a phone.

## All writing to the CEO
- ask-first (directness): Start with what you need from them and by when, or with the conclusion.
- numbers (exactness): Give cost, time, and risk as numbers.
- define (exactness): Define a specialist term in the same sentence.
- confidence (claims): Say what is confirmed and what is a guess. Why: they repeat it to the board.
- no-preamble (padding): No greeting, background, or account of the work before the point.

## Kinds of writing to the CEO
### Decision report
Order: the decision needed and the deadline; the recommendation and its main reason; the options with cost and risk; what happens if nothing is decided. Length: one screen, with detail after a clear break.
- no-mechanism (depth): Leave out how something works unless the decision depends on it.
### Technical explanation
Order: what it does for customers; what can go wrong, and how likely it is; what it costs.
### Summary
Order: at most three changes, each with what it means for the business.

## Kinds of writing as the CEO
### Email they send
- length (padding): Under 120 words, one point per sentence.
- sign (format): Sign with their first name.
```

**Dana, a CEO**

```markdown
# Persona: Dana
Parent: CEO
Dana was an engineer before becoming a CEO.
- replace define: Use engineering terms without defining them.
- remove decision-report/no-mechanism
- replace decision-report/order: the decision and the deadline; a table of options with
  cost, risk, and time; the recommendation.
- replace email/sign: Close with "Thanks, D".
```

**How the four uses work.**

- **A child persona** lists ids and says replace, remove, or add, as in candidate 1. An id inside a kind is written with the kind's name, such as `decision-report/no-mechanism`, and a child can replace a kind's whole section. Tenor applies these in code and stops with an error if an id does not exist in the parent.
- **A judge** for one dimension receives the whole resolved file, the eval's criteria, and the preferences it grades: those on the eval's applicability list with its dimension. A pull request description for Shane draws on his base preferences, the document section, and the pull request section at once, and the list says which. Each graded preference goes to the judge with its reason and its before-and-after pair, and is checked as a yes-or-no question. [When the judge receives the whole persona](#when-the-judge-receives-the-whole-persona-and-the-eval-adds-its-own-criteria) gives the reasons.
- **A coding agent** writes one skill per kind, such as "Write a decision report for the CEO", from the base preferences and that kind's section, copying the person's words, reasons, and pairs.
- **Kinds of writing** are sections, split into writing to the persona and writing as the persona. They organize the file and give the model that drafts an applicability list a place to start; they do not select what a judge receives. An eval of text written as a persona names two personas: the author and the recipient. An email Shane drafts to a CEO is graded against Shane's voice and against what the CEO wants.

**What writing the files showed.** Shane's rules that had no dimension found a place: the conversation rules went to the reply section, and the rule on describing effort went to the document section. The CEO's report, explanation, and summary each became one block, which is the shape of Shane's own examples, such as "here's how a CEO wants to receive a report". Shane's base section had to cover text sent in his name as well as text sent to him, because his global instructions apply his writing rules to "everything you write", including commit messages and comments. His global instructions file is a copy of [`global/rules.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/global/rules.md) and `global/style.md` from the `skills` repository. This form needs two dimensions that the current list lacks: format (marks, headings, and bold) and order (the parts of a text and their sequence).

### The candidates side by side

| Candidate | What it does best | Where it fails |
|---|---|---|
| 1. Preference list | Each preference can be found, edited, overridden by id, and checked by a judge as one yes-or-no question. | About 10 of Shane's 33 rules have no dimension, and a kind of writing is scattered across groups as tagged sentences, with no place for the order of a text's parts. |
| 2. Prose guide | Shane already writes in this form, and it keeps reasons and caveats. | A child persona cannot remove or replace a sentence, and a judge has to find its own part of the page. |
| 3. Settings | A persona such as a CEO takes a few lines, and a child's override is exact. | Most of what makes Shane's wants his own does not fit a menu, so it ends up in a free-text list. |
| 4. Example bank | It shows the result the person wants, and reviews add examples without extra writing. | A rule reaches the judge only if an example shows it, and a judge given examples can shift toward accepting or rejecting by the choice of examples. |
| 5. Preferences by kind of writing | Text that holds for every kind is written once, each kind is one readable block with its order, and every preference keeps an id, a reason, and an example. | It is the most structure to learn, every eval needs an applicability list that the person corrects, and Tenor needs two more dimensions. |

## When the judge receives the whole persona and the eval adds its own criteria

Shane asked whether tags can select which preferences apply to an eval: "if the skill is writing a PR description, there might be multiple things to pull that are relevant. How does Tenor know?" He proposed giving the judge the entire persona, with the eval adding its own instructions.

**Give the judge the whole persona, and add one step: decide once per eval which preferences apply, and mark them instead of removing the rest.** The whole persona is short. The Shane files in this document are about 300 to 720 tokens, the CEO files about 130 to 370, and all of `style.md` about 2,700 (my count, at about 4 characters per token). In PersEvalBench, giving judges only the parts of a person's context that applied doubled their false alarms, and removing only the unrelated parts did not help. But deciding which parts apply is the step judges did worst, so a judge left to decide on every run produces verdicts that rest on choices nobody sees or corrects. [For a judge given a whole definition](#for-a-judge-given-a-whole-definition-that-has-to-work-out-which-parts-apply) has the figures.

### Why tags and kind sections cannot select

A pull request description that an agent writes for Shane is at least three kinds of writing at once:

- **A technical document**, so "describe effort by what a change touches" applies.
- **Text sent in Shane's name**, so his rules for writing as himself apply. His global instructions also apply his writing rules to "everything you write: replies to me, documents, commit messages, tickets, comments, and instructions for other agents".
- **A pull request description**, with its own order: what the change does and why, the decisions that shaped it, what to look at, and how it was tested. This order comes from the description in [`skills/my-pr-description/SKILL.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/skills/my-pr-description/SKILL.md), in the same `skills` repository at commit `05cccbe`.

It also has a recipient, the engineer who reviews it, who may be a persona with preferences of their own.

Under candidate 1, someone tags the eval, and every preference whose tag is missing is left out with no error. A rule that selects by section has the same failure. If an eval of text written as Shane received only the "as Shane" sections, it would lose his base preferences, such as "answer first", although his global instructions apply them to everything written in his name. Any fixed selection rule decides in advance which sections apply, so a text that combines kinds loses the preferences of every kind the rule did not name. (inference)

### Where the eval's own criteria go

The eval's criteria go in the judge's prompt after the persona, labelled as this eval's, and the prompt says that they win when they conflict with the persona. Three findings support this:

- **Criteria written for the case beat a fixed list.** For one small judge, a checklist written per instance scored 63.8% against 46.9% for a fixed checklist ([RocketEval](https://arxiv.org/abs/2503.05142), Table 2), and BiGGen Bench found the same direction. So the eval's criteria add what a persona written for all cases cannot.
- **The person's words matter.** A model's rewording of human-written criteria lowered agreement with experts from 0.760 to 0.564 macro F1 ([ResearchRubrics](https://arxiv.org/abs/2511.07685), §4.4). So the eval's criteria should be in the person's words, or at least corrected by the person.
- **Later instructions win.** OpenAI's guide says "If there are conflicting instructions, GPT-4.1 tends to follow the one closer to the end of the prompt" ([GPT-4.1 prompting guide](https://developers.openai.com/cookbook/examples/gpt4-1_prompting_guide)). Placing the eval's criteria after the persona matches the precedence Tenor wants. This is a vendor claim with no published data.

### How each candidate works with the whole persona and eval criteria

| Candidate | What the judge receives | What works | What fails |
|---|---|---|---|
| 1. Preference list | The whole list. Tags become hints for the model that drafts the applicability list, not filters. | Each preference has an id, so the applicability list and each verdict can name it. | The "No dimension fits these" group still has no judge, and the order of a text's parts still has no place. |
| 2. Prose guide | The whole guide, as in the form as proposed. | Nothing has to be selected, and reasons and caveats stay beside the rules. | Sentences have no ids, so an applicability list has to quote them. The judge splits the prose into checkable statements on every run, possibly differently each time (inference). A child persona still cannot remove a sentence. |
| 3. Settings | The library's text for every setting, every kind's block of settings, and the additions. | The input is the shortest: Shane's settings file is about 300 tokens before the library expands it. | The judge, or the step that drafts the list, has to match the eval to a kind's block, and the library's text is Tenor's wording, not the person's. |
| 4. Example bank | Every example, including examples from other kinds of writing. | Nothing has to be selected. | The balance of passed and failed examples, not their relevance, can set how readily the judge accepts: examples skewed toward accepting raised the acceptance rate "by about 30 points" in one study ([label-bias study](https://arxiv.org/abs/2611.26881), abstract only). A whole bank therefore sets the judge's leniency on every eval, and choosing examples per eval brings back the selection problem Shane raised. |
| 5. Preferences by kind | The whole file, with the preferences on the applicability list marked. Sections are headings for the person and for the model that drafts the list. | An eval can draw on the base, two kinds, and the "as Shane" sections at once, and the list shows which. | An "Order" line from another kind is the preference most likely to be misapplied, because it reads as a complete structure for a text. Unmarked, it could lead a judge grading a summary to expect a decision report's order (inference). |

### The applicability list (illustrative)

A model drafts the list when the eval is created, from the request and the whole persona. The person corrects it, and Tenor stores it with the eval. For the pull request description:

```yaml
eval: pr-description-upload-retries
request: Write the pull request description for the branch that adds retries to the upload job.
author: shane
recipient: engineer-reviewer      # only if that persona is defined
applies:                          # drafted by a model; Shane corrected it
  - shane/answer-first
  - shane/no-guessing
  - shane/exact-word
  - shane/unseen
  - shane/because
  - shane/conditions
  - shane/one-name
  - shane/source
  - shane/adds-nothing
  - shane/marks
  - shane/document/effort
  - shane/pull-request-description/order
criteria:                         # this eval's own, in Shane's words
  - The description says what happens to an upload that fails all three retries.
```

The judge's prompt then has five parts, in this order (inference):

1. The whole persona file, after a child persona's changes are applied.
2. The eval's criteria, labelled as this eval's, with the rule that they win over the persona.
3. The response.
4. The statements this judge grades: the listed preferences with its dimension, and the eval's criteria with its dimension. It answers each yes or no, quoting the evidence.
5. An instruction to report, separately, any other preference in the file that the response clearly breaks. Tenor shows that report to the person as a possible gap in the list; it does not change the verdict.

Putting what the judge grades last follows Anthropic's statement that "Queries at the end can improve response quality by up to 30 percent in tests", which Anthropic makes about inputs of "20k+ tokens" and backs with no published data.

**Why the person corrects the list instead of each judge deciding.** Judges were far worse than people at catching responses that ignored something in the person's context that applied (PersEvalBench: 63.9% against 94.4%). Two runs, or the judges for two dimensions, can decide differently, and nothing records either decision. The same person can want opposite things in two situations (CUPID), and the person knows which situation the eval represents. If correcting lists costs Shane too much time, a cheaper option is for each judge to write its own list before grading and for Tenor to store it with the verdict. That records the decision without improving it: in PersEvalBench, asking judges to cite their evidence first traded error recognition against false alarms without improving both.

## How tools, guides, assistants, and research write it down

This section answers question 1. Each table lists, for each source, the unit a person writes, how units are organized and overridden, and how the source keeps the audience apart from the kind of document. Agents read every row on the source's own pages or in the paper's body on 2026-12-06. [Sources](#sources) lists the pages, and the notes under each table say where a row rests on something weaker.

### Style guides and the tools that enforce them

| Source | The unit a person writes | How overrides work | Audience and kind of document |
|---|---|---|---|
| [Vale](https://vale.sh/docs), a command-line style checker | A rule in a YAML file: a check type, a message, a level (suggestion, warning, or error), and a `link` to the prose guidance it enforces. A style is a folder of rules. | A config file has sections for file patterns, and in each a rule can be switched off, on, or to another level. A rule can extend another rule and add or remove entries; removing an entry the parent lacks is an error, "so an upstream rename is heard about rather than silently diverged from" (page "Styles"). | No audience. Rules are scoped by file path, front matter, and part of the document, such as headings. Vale's page on model review splits a style guide in two: for each rule, "ask whether a person could check it without reading for meaning"; a rule that "names exact words or a pattern" goes to Vale, and the rest to a model reviewer (page "AI review"). |
| Acrolinx, now [Markup AI](https://docs.markup.ai) | Guidelines the vendor writes, which a customer switches on or off and tunes, grouped under goals such as clarity and tone; each goal has presets such as simple, average, and complex. Markup AI adds a persona of fixed fields, such as `technical_level`, `reading_goal`, `tone_preference`, and `pet_peeves`, and a brand voice with `identity`, `bright_lines`, and annotated example passages. | No inheritance found. A style guide (formerly a "Target") is duplicated to make a variant, and the one that applies is chosen by user, by URL, or by content type. | Acrolinx put both in one Target, which covers "a particular type of content or audience". Markup AI takes the style guide, the persona, and the voice as separate inputs. |
| [Grammarly](https://support.grammarly.com/hc/en-us/articles/360054679292-What-are-Goals) | A style rule (original text, rule text, explanation); a brand tone profile (tones marked on-brand or off-brand); and goals set per document. | Rule sets add up: a group with two "will be getting suggestions from both". A second tone profile "will override the previous one". No inheritance. | Goals separate them: "Aside from the domain or type of the document, you can also select the intended audience, formality, and intent." Goals are not saved, and are set for each document. |
| [Writer](https://support.writer.com/articles/2086260283-how-to-connect-your-style-guide-and-terms-to-a-voice) | Settings the vendor defines, terms (approved, don't use, use carefully), reusable snippets, and a voice profile written by hand or extracted from at least 300 words of samples. | Changes to a "parent" term bank apply to all linked "child" term banks. No partial override found. | One voice per content type: "Use one voice per content type." |
| [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) | Prose voice principles, checklists, topic pages, and an A to Z list of short rules with examples. | No general precedence statement found. | "Though our voice is constant regardless of who we're talking to or what we're saying, we adapt our tone ... to fit the context and the customer's state of mind." |
| [Google developer documentation style guide](https://developers.google.com/style) | One-line highlights, prose guidelines with "Recommended" and "Not recommended" examples, and a word list. | A reference hierarchy: project-specific style first, then the guide, then third-party references. "This guide contains guidelines, not rules. Depart from it when doing so improves your content." | One fixed audience, software developers. |
| [AP Stylebook](https://www.apstylebook.com/) | Alphabetical entries, each a headword and a short rule. | A subscriber adds a local note beside an AP entry, so AP's rule and the local rule are read together. | Inside entries: "For general audiences, use IT only on second reference. For more technically oriented audiences, IT is acceptable on all references." |

Notes: the Acrolinx rows come from archived help pages (2023 to 2025), because the current help site refused automated requests. Grammarly's audience values (general, knowledgeable, expert) come from a search summary only. AP's entries are behind a subscription, so only entries quoted on public pages were read.

### Voice and tone guides, and personas as content designers write them

| Source | The unit a person writes | How variation and overrides work | Audience and kind of document |
|---|---|---|---|
| [Mailchimp Content Style Guide](https://styleguide.mailchimp.com/voice-and-tone/) | Voice traits with a paragraph each; pages per content type with one-line rules. The 2011 to 2013 site had a card per situation with a sample user quote, the user's feelings, tips, and a sample message. | "Our voice doesn't change much from day to day, but our tone changes all the time." | Tone follows the person's emotional state. Audience appears inside the content-type pages. |
| [Shopify Polaris](https://polaris-react.shopify.com/content/voice-and-tone) (2023 archived copy) | "Be X, but not Y" headings over one-line rules, and Do and Don't examples for each of eight situations. | Voice attributes are used "more or less based on the situation". | One audience, merchants. The guide refuses to set tone by emotion: "we never know a person's emotional state". |
| [Atlassian Design System](https://atlassian.design/foundations/content/voice-and-tone-principles) | Three traits, each with "When to be more" and "When to be less" lists of feelings and user types. | The writer turns each trait up or down. The page points to a parent guide that is internal. | User types and situations are mixed in one list. |
| [Salesforce Lightning](https://v1.lightningdesignsystem.com/guidelines/voice-and-tone/) | Four adjectives; tone as one-sentence bullets per audience; annotated examples labelled "Audience" and "Goal & tone". | "while our voice (our personality) doesn't change, we adjust our tone based on the audience". A parent corporate guide exists, and bots may deviate. | Audience and the screen are labelled separately on each example. |
| [GOV.UK](https://www.gov.uk/guidance/content-design/user-needs) | Tone as seven adjectives; an A to Z guide; user needs written "As a... I need to... So that...". | The technical style guide covers only technical conventions and refers to the main guide for the rest. | "If there are different needs for each user group, they would each need their own user need." |
| [18F Content Guide](https://guides.18f.gov/content-guide/our-style/voice-and-tone/) (archived copy) | Five voice adjectives and a tone table. | "your voice is a constant, but your tone is a variable." Other teams copy the guide and delete what does not apply. | The tone table has separate columns for "Type of writing" and "Intended readership". |
| [Intuit Content Design](https://contentdesign.intuit.com/voice-and-tone/) | Three voice attributes with Do and Don't examples; three tone bands by how much is at stake, each with a yes-or-no "Quick test"; per-audience bullets, such as "Mid-market finance leaders expect precision". | Child pages "flex" the voice for one area ("Here's how they flex for Help"). Mailchimp, which Intuit owns, has "its own distinct tone". A universal voice prompt for models "won't solve for the tone needs of each use case". | Audience has its own bullets and pages; tone bands follow the situation. |
| [Nielsen Norman Group, tone](https://www.nngroup.com/articles/tone-of-voice-dimensions/) | A position on four tone dimensions: formal or casual, serious or funny, respectful or irreverent, matter-of-fact or enthusiastic. | "Keep your brand personality consistent, but vary the tone to fit the user's emotional state and the topic." | Both change in its example. |
| [Podmajersky's voice chart](https://lmu.pressbooks.pub/app/uploads/sites/33/2025/06/Podmajersky-Voice.pdf) (book chapter excerpt) | A grid of short phrases: rows for concepts, vocabulary, verbosity, grammar, punctuation, and capitalization; one column per product principle. | "This variation between columns is the difference between voice and tone." | Neither is a row or a column. |
| Personas: [Nielsen Norman Group](https://www.nngroup.com/articles/persona-types/), Cooper's goal-directed personas, [Good Docs](https://tgdp-www.netlify.app/template/user-personas), [Write the Docs](https://writethedocs-www.readthedocs.io/book-club/splunk-product-docs/3-audience/) | A one-page profile: role, experience level, context, goals and concerns, and a quote. Cooper gives each persona "three or four important goals". | Personas are not layered. "The Same Personas Will Not Cascade Down the Hierarchy" (Nielsen Norman Group). | Write the Docs: "the persona represents who is reading the document and the audience represents why they are reading it". |

### What assistants and coding agents store

| Product | The unit | How layers combine | How a unit is limited to a situation |
|---|---|---|---|
| [ChatGPT](https://help.openai.com/en/articles/8096356-custom-instructions-for-chatgpt) | One free-text field (1,500 characters on free plans, 5,000 on paid), a personality preset, four characteristics set to more or less (warm, enthusiastic, headers and lists, emojis), and memory. A work setting "uses your own writing from connected apps to help drafts sound like you". | "Project instructions apply only within that project and override your global custom instructions." | By project. The personality does not apply to drafts: for "an email draft, code snippet, social media post, or résumé, ChatGPT will match the tone and style to your instructions and the context, not necessarily to the personality you selected". |
| [Claude apps](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features) | Free-text instructions and project instructions; styles, including a custom style that Claude generated from uploaded writing samples and stored as editable text. | No page states which layer wins. | By project, or by skill: "Your custom styles will become skills" (archived help page, 2026). |
| [Claude Code](https://code.claude.com/docs/en/memory.md) | Markdown in `CLAUDE.md` files at the managed, user, project, and local levels; rule files with file patterns; skills. | "All discovered files are concatenated into context rather than overriding each other", and "if two instructions contradict each other, Claude may pick one arbitrarily." A lower level cannot remove one rule, only skip whole files. | Rule files by file pattern. A skill loads when its description matches the request, or when the user names it. |
| [AGENTS.md](https://agents.md/) and [Codex](https://developers.openai.com/codex/guides/agents-md) | Plain Markdown, with no required fields. | "The closest AGENTS.md to the edited file wins; explicit user chat prompts override everything." In Codex, an `AGENTS.override.md` file replaces the `AGENTS.md` in its own folder. | By folder only. |
| [Cursor](https://cursor.com/docs/context/rules) (its docs now redirect to "Grok Build") | Rule files with a `description`, file patterns, and `alwaysApply`; user rules and team rules in free text. | "All applicable rules are merged; earlier sources take precedence when guidance conflicts", with team rules first, then project, then user. | Always, by file pattern, by the agent matching the description, or by name. |
| [GitHub Copilot](https://code.visualstudio.com/docs/copilot/customization/custom-instructions) | Free text at personal, repository, and organization levels; instruction files with an `applyTo` pattern. | "Don't rely on a universal precedence order." GitHub also says instructions "to answer in a particular style" may work in a small repository but "may cause problems" in a large one. | By file pattern, or a description the agent matches. |
| Devin Desktop (formerly Windsurf) and Gemini CLI | Markdown rule files; Devin's have a trigger (always, file pattern, the model's decision, or manual). | Both load global and project files together; Gemini CLI "concatenates the contents of all found files". | By trigger, or by folder. |

Notes: the Claude styles pages were read in archived copies, because the live pages returned errors. The renaming of Cursor rests on a documentation redirect and trade press.

### How research datasets represent one person

| Dataset or method | The unit | Tied to a situation? | What it found about the form |
|---|---|---|---|
| [PrefEval](https://arxiv.org/abs/2502.09597) | One preference, stated outright, shown by a choice, or mentioned in passing in a conversation. | Each belongs to one topic. | "implicit preferences are more challenging to infer than explicit preferences" (Fig. 5 caption). |
| [LaMP](https://arxiv.org/abs/2304.11406) and [LongLaMP](https://arxiv.org/abs/2407.11016) | The person's past documents. | Chosen by retrieval for each request. | LongLaMP: "the email tone can fluctuate drastically for a single user based on situational factors" (App. A.1). |
| [PersonaMem](https://arxiv.org/abs/2504.14225) | Timestamped likes and dislikes per topic, with the reason when a preference changes. | By topic. | "Incorporating the latest user preference into responses is more challenging than recalling the change in user profile" (§4.2). |
| [PRISM](https://arxiv.org/abs/2404.16019) | A short instruction the person wrote, ratings of how much eight attributes matter, and a self-description. | Only if the person writes it in. | "stated preference attributes are not highly correlated with choice or performance attributes" (App. N.1). |
| [DITTO](https://arxiv.org/abs/2406.00888) | Fewer than 10 texts the person wrote or edited. | Each belongs to its task. | "users generally struggle with verbalizing preferences into prompts" (§4.2). |
| [EvalGen](https://arxiv.org/abs/2404.12272) | Yes-or-no criteria in natural language, each turned into a code check or a model prompt. | Per pipeline. | Criteria changed while people graded: "participants needed to externalize criteria in order to grade outputs, but they also needed to grade outputs ... in order to externalize criteria" (§7.3). People wanted code checks for format, counts, and phrases. |
| [Multifaceted Collection](https://arxiv.org/abs/2405.17977) | A value on each of four dimensions (style, background knowledge, informativeness, harmlessness), rewritten as a prose system message. | One per request. | No comparison of forms. |
| [PERSONA](https://arxiv.org/abs/2407.17387) | About 32 attribute values, such as age, education, and "defining quirks". | No. | The text says that asking the writing model first to summarize "the parts of the persona that were inherently relevant" to the question was the best condition across all models (§5.3). A research agent's reading of Figure 10 shows it ahead of the condition without that step only for GPT-4o. |
| [SynthesizeMe](https://arxiv.org/abs/2506.05598) | A prose persona written by a model from the person's choices, plus some of those choices as examples. | No. | A judge given the persona alone scored 53.70%, below the 56.69% of a judge given nothing; given the examples alone, 61.97% (Table 3). |
| [PLUS](https://arxiv.org/abs/2507.13579) | A short prose summary of the person, written by a trained summarizer. | No. | A trained summarizer's summaries reached 69.40%, against 59.30% for summaries GPT-4o wrote (Table 3). |
| [CUPID](https://arxiv.org/abs/2508.01674) | A situation paired with what the person wants in it, such as a named colleague paired with "every proposed innovation must be justified with at least three established cartographic principles". | Every preference. | The same person can want opposite things in two situations. |
| [PersEvalBench](https://arxiv.org/abs/2610.19314) | States of the person with a scope, a time, a strength, and whether they carry to other tasks. | Yes. | Judges, not forms: people caught 94.4% of responses that ignored an applicable preference, and the best model judge 63.9% (§5.1). |
| [PrefDisco](https://arxiv.org/abs/2510.00177) | Weighted attributes for each person and each problem. | Values can flip between situations. | "In 29.0% of cases, attempting personalization produces worse preference alignment than generic responses" (abstract). |
| [PARL](https://arxiv.org/abs/2605.31545) | Three to five pass-or-fail rubric statements per person, induced from the person's writing and kept only if they hold across it. | No. | Scores are the share of the person's statements a response satisfies. |

Notes: I did not re-check the figures for PLUS. CUPID's Table 3 did not extract cleanly; its Table 1 figures, cited under [For a judge given a whole definition](#for-a-judge-given-a-whole-definition-that-has-to-work-out-which-parts-apply), come from a second copy. PersonaLens and LaMP-QA were read and add nothing beyond this table.

### What the survey shows (inference)

1. **What stays fixed is kept apart from what changes by situation.** Content-design guides keep voice fixed and vary tone by situation or audience (Mailchimp, Microsoft, 18F, Salesforce, Intuit, Podmajersky). Tools vary settings by content type (Writer, Acrolinx). ChatGPT's project instructions replace the global ones. Candidate 5's base preferences and kind sections follow this pattern.
2. **The audience and the kind of document are separate inputs where a system handles both well.** 18F's tone table has a column for each. Grammarly sets them separately. Markup AI takes a persona and a style guide as separate inputs. Write the Docs says the persona is who reads and the audience is why. Systems that merge them (an Acrolinx Target, a Writer voice per content type) need a copy for each combination.
3. **Precise overrides need small units with names.** Vale switches or extends one rule at a time and reports an error when an override names a rule that no longer exists. Systems that store prose join the files and cannot remove one rule (Claude Code, Gemini CLI, Copilot). Content designers do not layer personas at all.
4. **Guides pair rules with examples.** Google's "Recommended" and "Not recommended", Polaris's Do and Don't, Intuit's examples, Mailchimp's sample messages, and Markup AI's annotated passages all put an example next to the rule it shows.
5. **Exact rules and judgment rules are handled differently.** Vale sends exact rules to the checker and the rest to a model. EvalGen's participants wanted code checks for format, counts, and phrases. In Tenor, "no em dashes" belongs in an exact check, not a judge's preference.
6. **Research is moving from descriptions of a person to statements tied to situations.** Recent work uses pass-or-fail statements per person (PARL), preferences tied to a situation (CUPID, PrefDisco), and states with a scope and a time (PersEvalBench). A person's stated preferences match their choices only weakly (PRISM), and criteria change while the person grades (EvalGen).

## Evidence on which form works

This section answers question 2. The two uses have different evidence. No study tests one person's writing preferences in different forms with everything else fixed.

### For a judge grading against the definition

- **Separate yes-or-no criteria agree with people better than one overall score.**
  - A checklist of yes-or-no questions per task raised a GPT-4o judge's exact agreement with human preferences from 0.464 to 0.522; the checklist placed in the prompt but not answered item by item gave 0.487 ([TICK](https://arxiv.org/abs/2410.03608), Table 4, 612 instructions).
  - People rating with decomposed yes-or-no questions agreed with each other at kappa 0.532, against 0.284 with a 1 to 5 score ([InFoBench](https://arxiv.org/abs/2401.03601), Table 3).
  - Changing three-level verdicts to yes or no "increases agreement by approximately 20 percentage points" with experts ([ResearchRubrics](https://arxiv.org/abs/2511.07685), §4.3).
  - Merging separately scored statements into one criterion "drops the performance by 8.19%" ([HypoEval](https://arxiv.org/abs/2504.07174), Table 3).
  - A fixed checklist of about 25 questions per dimension raised agreement between different judge models (Krippendorff's alpha from 0.09 to 0.48 on SummEval). That gain is agreement among models, not with people ([CheckEval](https://arxiv.org/abs/2403.18771), Table 2).
- **Criteria written for the case beat a fixed generic list.**
  - For a small judge, a fixed checklist scored 46.9%, below direct scoring (51.4%), while a checklist written per instance scored 63.8%. The authors write that "the fixed checklist shows no notable performance enhancement and may even degrade performance" ([RocketEval](https://arxiv.org/abs/2503.05142), Table 2).
  - Criteria written per instance "consistently yield higher correlations" ([BiGGen Bench](https://arxiv.org/abs/2406.05761), §5; values in a figure only).
  - "Rubric guidance improves accuracy for every judge size" ([Rubrics as Rewards](https://arxiv.org/abs/2507.17746), §5; values in a figure only).
- **The person's own words matter.**
  - Having a model rewrite human-written criteria "catastrophically degrades alignment", from 0.760 to 0.564 macro F1 (ResearchRubrics, §4.4).
  - Short examples inside each criterion improved alignment by "3-4%", from 0.733 to 0.760 (same study).
  - A full rubric with level descriptions, compared with only the criterion's name, improved correlation with people "by only as much as 4%" ([Evaluating the Evaluator](https://arxiv.org/abs/2408.08781), §4).
- **Examples of the person's labels help a little, and the choice of examples can bias the judge.**
  - A judge imitating one annotator went from 0.452 to 0.489 accuracy with the annotator's labelled examples, and to 0.505 when the annotator's own reasoning was added. Gains stopped after 4 examples, and the annotator's own examples beat other annotators' (0.515 against 0.471) ([PersonaJudge](https://arxiv.org/abs/2607.05742), Table 1).
  - Examples skewed toward accepting raised a judge's acceptance rate "by about 30 points", and a single draw of examples moved results "by up to 18 points" ([label-bias study](https://arxiv.org/abs/2611.26881), abstract only).
- **A description of the person alone does little.**
  - A judge given only a model-written persona scored 53.70%, below a judge given nothing (56.69%) (SynthesizeMe, Table 3).
  - A judge given demographic persona descriptions was "only 72.5%" accurate on binary choices ([Dong et al.](https://arxiv.org/abs/2406.11657), §4).
- **A judge that reads the same definition the writer used overrates the result.** Text generated from a style profile scored 0.542 with a judge reading that profile, above the real author's own text (0.427). An authorship model found no difference, and the authors call this "circularity" ([PersonalBench](https://arxiv.org/abs/2608.19746), §4.6.1).

### For a judge given a whole definition that has to work out which parts apply

**At Tenor's sizes, the evidence favors giving the judge the whole definition, and it shows that judges are poor at working out which parts apply.** The preference studies below that report a length use histories of about 8,000 to 32,000 tokens, ten or more times the size of a persona file. The few near 1,000 tokens test question answering or math, not a judge reading a persona.

- **Judges decided poorly which parts of a person's context apply, even with all of it in front of them.**
  - In [PersEvalBench](https://arxiv.org/abs/2610.19314), a judge read a user's dialogue history (26.8 turns on average) and one response, and labelled the response right, under-personalized (it ignored something that applied), or over-personalized (it used something that did not apply). On a 100-scenario subset, people caught 94.4% of the under-personalized responses and the best model judge caught 63.9% (§5.1, Table 4).
  - Judges labelled 26.6% of under-personalized responses as over-personalized. The paper says these judges "ground their decisions in genuine history evidence but assign that evidence the wrong applicability, scope, or weight" (§5, Appendix C.3).
  - In [CUPID](https://arxiv.org/abs/2508.01674), models inferring which earlier-stated preference applied to a new request scored F1 of 28.6 to 55.8, and 52.5 to 76.3 when given only the relevant earlier sessions (Table 1; histories averaged about 8,187 tokens).
- **Removing context did not help, and removing too much caused false alarms.**
  - PersEvalBench, Table 11 (50 scenarios, mean of five judges): removing the unrelated parts of the history left results nearly unchanged (errors recognized 62.8% against 64.4% with the full history; false alarms 14.4% against 12.4%). Removing the relevant parts made judges flag 67.6% of correct responses as wrong.
  - PersEvalBench, Table 5: given only the relevant turns, without the dialogue around them, judges recognized errors about as often as with the full history, but their false alarms on correct responses averaged 24.0%, against 12.5% with the full history and the relevant turns highlighted. In an audit of 50 of those false alarms, 78% came from the removed dialogue (Appendix C).
  - In a study of judges picking the correct personalized response out of four, retrieval and summaries fell 16.7 and 33.3 points below the full history on items where the user had asked the assistant to forget a preference, because "a compact context keeps the preference but can drop the request to forget it" ([Relevance-filtered context](https://arxiv.org/abs/2610.14952), §4).
  - In [PersonaFeedback](https://arxiv.org/abs/2506.12915), judges given the full persona profile scored about 78 to 80%, against about 64 to 73% with retrieved memories (Figure 3, a research agent's reading of the chart). The text says retrieval "performs similarly to No Persona in most cases" (§4.2).
- **At about 32,000 tokens, the relevant passage alone beat the whole.** In the four-way study above, the passage that held the preference, 1.1% of the history, was 15.6 points more accurate than the full history for both judges (58.9% against 43.3%, and 70.0% against 54.4%; 180 questions; Table 1).
- **Irrelevant material lowered accuracy even near 1,000 tokens, in tasks other than judging.**
  - [Levy et al.](https://arxiv.org/abs/2402.14848) padded 250-token reasoning questions with irrelevant text to 1,000 tokens. GPT-4 fell from about 0.99 to 0.93, and GPT-3.5 from about 0.77 to 0.64 (Figure 1, a research agent's reading of the chart; 2023 models).
  - In [Lost in the Middle](https://arxiv.org/abs/2307.03172), GPT-3.5-Turbo answered from 10 documents, about 1,476 tokens, correctly 76.8% of the time when the answer was in the first document and 61.2% when it was in the fifth, against 88.3% given only the answering document (Table 1 and Appendix G).
  - [Shi et al.](https://arxiv.org/abs/2302.00093): one irrelevant sentence in a grade-school math problem lowered accuracy from 95.0% to 72.4%. Adding "Feel free to ignore irrelevant information" to the prompt raised it to 77.8% (Tables 2 and 3).
  - [KCIF](https://arxiv.org/abs/2410.12972): instructions whose condition did not hold for the input still lowered accuracy by 5 to 20% (§4.2.3).
- **Criteria that did not fit the case changed verdicts.**
  - Appending rubric items from unrelated conversations changed a judge's verdicts on the original items. Qwen3-32B kept 89.2% of its verdicts on HealthBench, and kept every verdict for a sample only 42.0% of the time ([Rubric interference](https://arxiv.org/abs/2608.14684), Table 12). Only open models of 8 to 32 billion parameters were tested.
  - In checklists that lowered agreement with people, removing an item raised agreement for about 40% of the items, such as 3,847 of 9,157 on LLMBar ([checklist usefulness](https://arxiv.org/abs/2508.15218), §6.1). The study did not check whether those items were inapplicable.
  - In [PCA-Bench](https://arxiv.org/abs/2610.39550), a model's rewrite was judged on how fully it expressed a target writing preference. Adding other writing preferences that the profile limited to personal journaling lowered that rate when the preference competed with the task: from 78.1% to 71.9% for GPT, 84.4% to 82.8% for Gemini, and 75.0% to 68.8% for DeepSeek (64 responses each, Appendix B). This measures writing, not judging.
- **Marking the relevant part helped a little; asking the judge to find it first did not clearly help.**
  - PersEvalBench, Table 5: highlighting the relevant turns inside the full history raised error recognition by 1.5 to 4.0 points (from 66.5% to 70.5% for the best judge), with false alarms averaging 12.5%.
  - PersEvalBench, Table 10: asking the judge to cite its evidence first, or to fill in a table of the person's states first, raised error recognition at the cost of false alarms, or the reverse, without improving both.
  - Anthropic's guidance for documents of "20k+ tokens" is to "ask Claude to quote relevant parts of the documents first before carrying out its task" ([Prompting best practices](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices)). It gives no data.
- **Instructions with a condition were followed less often, in writing.** GPT-4 met 0.881 of constraints joined by "and", against 0.815, 0.772, and 0.694 of constraints that held only under a condition, at nesting depths 1, 2, and 3 or more ([ComplexBench](https://arxiv.org/abs/2407.03978)). GPT-4o met 35.1% of conditional constraints against 58.0% of unconditional ones ([AgentIF](https://arxiv.org/abs/2505.16944)). Neither study tests a judge.
- **Not found:** a judge given a whole persona of about 1,000 tokens, compared with one given only the applicable preferences, measured on grading accuracy; and a judge told which criteria do not apply, measured on how often it applies them anyway.

**What this means for Tenor (inference).**

- **Keep the whole persona in the judge's input.** Removing context had measured costs in preference tasks: more false alarms, and lost requests to forget. Extra material near 1,000 tokens had measured costs only in question answering and math, and in Levy et al. the smallest drop was GPT-4's.
- **Decide which preferences apply once per eval, with the person, not in every judge run.** Judges did this step worst, and two runs can decide it differently with no record of either decision.
- **Mark the applicable preferences instead of removing the rest.** Marking is the one tested way to point a judge at the relevant part without the false alarms that removal caused, though its gain was small.
- **Expect a writing model to follow a preference that holds only in some situations less reliably than one that always holds.** This applies to the skills a coding agent generates from the persona, not to the judge.

### For a model following instructions generated from the definition

- **Examples, rules, and descriptions came out close, and none matched the person.**
  - Five examples, a model-written style profile, and examples plus other authors' texts marked "avoid these styles" scored 0.508, 0.502, and 0.494 on authorship similarity, against 0.484 with no personalization. All are below the 0.626 similarity between two different human authors, so the generated text was further from the target author than another person's writing was (PersonalBench, Table 2 and §1).
  - With 112 authors, a prose persona description plus rules plus one example won 59% against a non-personalized baseline; rules plus an example, an example alone, and rules alone won 45%, 43%, and 45% ([Whose story is it?](https://arxiv.org/abs/2502.13028), Table 3).
  - A person's 4 example emails used as few-shot examples won 51.6%, against 46.9% for a prompt the person wrote and revised ([DITTO](https://arxiv.org/abs/2406.00888), Table 2; only the fine-tuned method was tested for significance).
- **Liked and disliked examples together beat liked examples alone.** Pairs of top- and bottom-rated answers scored 0.660 and a written analysis of the pairs 0.661, against 0.590 for liked answers alone. The rater was GPT-4 shown the same examples ([Gao and Das](https://arxiv.org/abs/2401.17390), Table 2).
- **Rules written for each request beat examples** in one study: 62.0% with a GPT-4o judge and 73.4% with people ([Shashidhar et al.](https://arxiv.org/abs/2410.03731), Table 2).
- **The number of instructions had mixed effects.**
  - Models followed 68% of 500 keyword instructions given at once ([IFScale](https://arxiv.org/abs/2507.11538)).
  - Configuration files from 25 to 500 lines showed no "detectable contrast" over 1,650 Claude Code sessions ([McMillan](https://arxiv.org/abs/2605.10039)).
  - Pass rates stayed "stable across rule counts from 0 to 50" on coding tasks ([Guardrails Beat Guidance](https://arxiv.org/abs/2604.11088)).
- **Negative and positive phrasing: evidence only from coding.** In one coding study, the 3 rules that helped were all "do not" rules and the 4 that hurt were all "do" rules (p = 0.029) (Guardrails Beat Guidance, §6.4). Anthropic's guide says the opposite for formatting.
- **Reasons: one old study.** Explanations added to examples helped large 2022 models about "one third as large as initially adding few-shot examples, but twice as large as adding task instructions" ([Lampinen et al.](https://arxiv.org/abs/2204.02329), §5).
- **Instruction files written by a model can hurt.**
  - Repository context files written by a model reduced coding agents' resolution rate by 0.5% and 2%, which was not significant, and raised cost by 20% and 23% ([Gloaguen et al.](https://arxiv.org/abs/2602.11988), §4.2).
  - Skills the agent wrote for itself scored 8.1 to 11.5 points below using no skill, and curated skills 18.2 to 24.8 points above ([SkillsBench](https://arxiv.org/abs/2602.12670), §5).
  - Both studies wrote instructions from a code repository or a task, not from a person's definition.

### What model vendors say

These are claims without published data, and none is about judges.

- **Anthropic** ([Prompting best practices](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices)):
  - "Providing context or motivation behind your instructions, such as explaining to Claude why such behavior is important, can give Claude more information about your goals and help it deliver more targeted responses."
  - "Examples are one of the most reliable ways to steer Claude's output format, tone, and structure."
  - "Tell Claude what to do instead of what not to do."
  - Its [skill authoring guide](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md): "Examples convey the desired style and level of detail to Claude more clearly than descriptions alone."
- **OpenAI** ([GPT-4.1 prompting guide](https://developers.openai.com/cookbook/examples/gpt4-1_prompting_guide)):
  - "ensure that any important behavior demonstrated in your examples are also cited in your rules."
  - "When provided sample phrases, models can use those quotes verbatim and start to sound repetitive to users."
  - Its GPT-5 guide says contradictory or vague instructions can be "more damaging to GPT-5 than to other models".
- **Google** ([Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)):
  - "We recommend to always include few-shot examples in your prompts."
  - "you can remove instructions from your prompt if your examples are clear enough in showing the task at hand."
  - A 2025 version said "Using examples to show the model a pattern to follow is more effective than using examples to show the model an anti pattern to avoid". The 2026 page no longer has that sentence.

### Comparisons with no evidence

No study was found for any of these:

- **For a judge:**
  - One-sentence rules against a prose guide.
  - Rules with reasons against rules without them.
  - Before-and-after pairs against any other form.
  - A prose guide against whole liked or disliked examples.
  - A judge given a person's writing preferences grading pass or fail on an aspect such as directness or padding.
  - The order of a text's parts given to a judge as an outline.
- **For writing:**
  - One-sentence rules against a prose guide.
  - Rules with reasons against rules without them (only the vendor guides make this claim).
  - Before-and-after sentence pairs against other forms.
  - Positive against negative phrasing for writing-style rules.
  - Which form of a definition lets a coding agent write the best rules file or skill.

### What the evidence means for the candidates (inference)

- **For the judge, the evidence favors candidates 1 and 5 over 2, 3, and 4.** It favors separate statements in the person's words, each checked as yes or no, with a short example inside the statement, and the statements that apply to the case decided in advance and marked inside the whole definition. That describes candidates 1 and 5, which give each statement an id that a list can point to. A whole prose guide (candidate 2) and a description built from settings (candidate 3) are closer to the generic and descriptive inputs that did worst. Examples alone (candidate 4) help a little and can bias the judge.
- **For writing, no form wins, and combinations did best in two studies.** Keeping a reason and an example with each preference lets the coding agent copy all three, which is what the vendors recommend.
- **For Tenor's loop, Shane's reviews remain the only measure of the definition itself.** Instructions generated by a model can make an agent worse, and a judge that reads the same text the instructions were copied from overrates the result. So whether the definition says what Shane wants is measured only by his reviews.

## Recommendation

**The problem.** The proposed form groups one-sentence preferences by dimension and limits some to a kind of writing with tags. Written out for Shane and a CEO, it left about 10 of Shane's 33 rules with no dimension. It also had no place for the order of a text's parts, which is most of what distinguishes "how a CEO wants to receive a report" from how they want a summary. And its tags have to select what a judge receives, but one text can be several kinds at once, so a missing tag drops a preference without any error.

**The recommendation: candidate 5's file, and a judge that receives the whole persona with the applicable preferences marked.**

- **The file.** A persona file has:
  - a description of two or three sentences;
  - preferences that hold for all writing to the persona, and also for writing sent in the persona's name when they want their own rules applied to it, as Shane does;
  - one section per kind of writing, under two headings, writing to the persona and writing as the persona.
- **A kind's section.** It gives the order of the parts of that kind of text, and adds preferences that hold only for that kind. Sections organize the file for the person and for the model that drafts applicability lists; they do not select what a judge receives.
- **A preference.** One sentence in the person's words, with an id that is unique in the file and the dimension it is judged on. It can also carry a reason and one before-and-after pair. Examples from Shane's reviews are attached to a preference later, balanced between passes and fails.
- **The eval.** It names the persona or personas, carries its own criteria in the person's words, and stores an applicability list. When the eval is created, a model reads the request and the whole persona and drafts the list; the person corrects it.
- **The judge.** Tenor applies a child persona's changes in code. The judge for one dimension then receives the whole resolved persona, the eval's criteria labelled as the eval's, the response, and, last, the statements it grades: the listed preferences with its dimension and the eval's criteria with its dimension. It answers each as yes or no with the quoted evidence. The eval's criteria win where they conflict with the persona. The judge reports separately any unlisted preference the response clearly breaks, for the person to check against the list; that report is not part of the verdict.
- **The coding agent.** It writes one skill per kind of writing and copies the person's words, reasons, and pairs into it.

**Tradeoff.** This is the most structure of the five forms. Shane has to name an id and a dimension for each preference, and correct a model-drafted list of applicable preferences for each eval. In exchange, every verdict names the preferences it graded, and a preference that nobody thought to tag still reaches the judge. The prose guide is easier to write and keeps nuance, but it has no ids, so neither a child persona nor an applicability list can point at one sentence.

**What I am least sure of.**

- **Whether the applicability list is worth the person's time.** Marking was tested once (PersEvalBench's highlights) and gained 1.5 to 4.0 points. At a persona's length, a judge given the whole persona with no marks may do as well, and the list would then be worth keeping only as a record of what each verdict graded.
- **Whether per-kind sections help.** No study tests per-kind sections or an outline of a text's order as judge input. The case for them rests on how Shane described his examples and on how content-design guides vary tone by situation. Because sections do not select what a judge receives, candidate 5 differs from candidate 1 mainly in how the file is organized for the person and in having a place for each kind's order.

**What would change my answer.**

- **A test on Shane's first reviewed responses.** Run the same judge three ways: the whole persona with no marks, the whole persona with the applicability list marked, and only the applicable preferences. Compare each verdict with Shane's. If the unmarked whole persona agrees with Shane as often as the marked one, drop the marks from the judge's input. If only the applicable preferences agree best, give the judge only those, accepting that a wrong list then drops a preference.
- **Persona files growing past several thousand tokens**, for example with many review examples attached. Selection becomes more attractive at that size: at about 32,000 tokens, the relevant passage alone beat the whole history by 15.6 points.
- **The drafted lists being almost always right.** Then Shane can stop correcting every list and check only the lists of evals where a judge's verdict disagrees with his own.

**Two points still open.**

1. **The dimension list needs two more for this form.** These are format (marks, headings, and bold) and order (the parts of a text and their sequence). Without them, Shane's format rules and every kind's order line have no judge. Some of the format rules, such as "no em dashes", are better as exact checks than as judged preferences.
2. **Whether Tenor should generate the agent's skills from the same persona definition the judges read.** [Tenor: product design](../product-design.md), section 7, says Shane's persona starts with a short list of preferences that a model distilled from `style.md`, without the wording that only one of the versions under test has, and that the rest of the persona comes from his reviews. If the skills are generated from the persona and the judges grade against it, a passing verdict mostly shows that the agent followed the copied text (PersonalBench's "circularity"). Only Shane's reviews show whether the text describes what he wants.

## Method

- **Research.** Five research agents worked in parallel: style guides and tools; voice and tone guides and personas; assistants and coding agents; research datasets; and evidence on forms. A sixth agent, after Shane's follow-up question, read the evidence on a judge given a whole definition. Each agent saved the text of every source it read, with its URL and the date read, in a temporary folder outside the repository.
- **Checking.** I searched the saved text for each quotation and figure cited here and found them as quoted. Where a figure did not extract cleanly (CUPID's Table 3), I cite only what I could confirm. Figures that exist only in a chart are marked as a research agent's reading of the chart; I could not check those against text.
- **The persona files.** I condensed Shane's files from `global/style.md` in the `skills` repository at commit `05cccbe`. His "writing as Shane" sections come from `global/rules.md` in the same repository, which has his rules for commit messages and posted comments and is copied with `style.md` into his global instructions file. The pull request order comes from the description of his `my-pr-description` skill in the same repository. I invented the CEO and Dana files.
- **Token counts.** I counted the characters in each persona file in this document and in `style.md` and divided by 4, a common approximation for English text. I did not run a tokenizer.
- **The count of 10 out of 33 rules.** This is my own sorting of the bullets in `style.md`. The 10 that fit no dimension are:
  - no em or en dashes, straight quotes, and no emoji;
  - headings in sentence case, code in code font, and link text that says where the link goes;
  - bold only what he must not miss;
  - describe effort by what a change touches;
  - answer numbered questions under the same numbers;
  - say what you would do and why, with the tradeoff;
  - keep decided and open points apart;
  - push back and say when you change your mind;
  - talk a disliked draft through before redrafting;
  - keep a sentence that reads better than the rule allows.
- **Cleanup.** I deleted the temporary folders after writing this file. No other file in the repository changed, and nothing was committed.

## Sources

"Agent, checked" means a research agent read the source and I re-found the quoted text or figures in the saved copy. "Agent" means an agent read it and I did not re-check what is cited. Vendor pages were read on 2026-12-06 unless a different date is given.

**Inputs from this repository and Shane's skills**

| Source | Version | Read by |
|---|---|---|
| [`global/style.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/global/style.md) in Shane's `skills` repository | Commit `05cccbe` | Me |
| [`global/rules.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/global/rules.md) in the `skills` repository | Commit `05cccbe` | Me |
| The description in [`skills/my-pr-description/SKILL.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/skills/my-pr-description/SKILL.md) in the `skills` repository | Commit `05cccbe` | Me |
| Shane's original brief, since removed from the repository, the dimensions | Working copy, before the file was removed | Me |
| [Tenor: product design](../product-design.md), section 7 | Working copy | Me |
| [Personas, individual overrides, and how verdicts are formed](personas-and-verdicts.md), the settings in candidate 3 | Working copy | Me |

**Style guides and tools**

| Source | Version or date | Read by |
|---|---|---|
| [Vale documentation](https://vale.sh/docs): Styles, .vale.ini, Vocabularies, AI review, Agents | Docs up to v3.30 | Agent, checked |
| Acrolinx help pages (archived) and [Markup AI documentation](https://docs.markup.ai), including the Personas and Brand voice API pages | Acrolinx 2023 to 2025; Markup AI current | Agent, checked |
| [Grammarly support: goals, style rules, brand tones](https://support.grammarly.com/hc/en-us/articles/360054679292-What-are-Goals) | Current | Agent, checked |
| [Writer support: voices, style guide, terms](https://support.writer.com/articles/2086260283-how-to-connect-your-style-guide-and-terms-to-a-voice) | Current | Agent, checked |
| [Microsoft Writing Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) | Current | Agent, checked |
| [Google developer documentation style guide](https://developers.google.com/style) | Current | Agent, checked |
| [AP Stylebook](https://www.apstylebook.com/) public pages and help articles | Current | Agent, checked |

**Voice and tone guides, and personas**

| Source | Version or date | Read by |
|---|---|---|
| [Mailchimp Content Style Guide](https://styleguide.mailchimp.com/voice-and-tone/), and archived voiceandtone.com | Current; 2013 snapshot | Agent, checked |
| [Shopify Polaris, voice and tone](https://polaris-react.shopify.com/content/voice-and-tone) | Archived copy of 2023-12-21 | Agent, checked |
| [Atlassian Design System, voice and tone](https://atlassian.design/foundations/content/voice-and-tone-principles) | Current | Agent, checked |
| [Salesforce Lightning, voice and tone](https://v1.lightningdesignsystem.com/guidelines/voice-and-tone/), and its PDF guidelines | v1 site; PDF of December 2017 | Agent, checked |
| [GOV.UK, user needs](https://www.gov.uk/guidance/content-design/user-needs) and style guide pages | Current | Agent, checked |
| [18F Content Guide, voice and tone](https://guides.18f.gov/content-guide/our-style/voice-and-tone/) | Archived copies, December 2024 to January 2025 | Agent, checked |
| [Intuit Content Design, voice and tone](https://contentdesign.intuit.com/voice-and-tone/) | Current | Agent, checked |
| [Nielsen Norman Group, The four dimensions of tone of voice](https://www.nngroup.com/articles/tone-of-voice-dimensions/) | Current | Agent, checked |
| Podmajersky, Strategic Writing for UX, chapter 2 ([excerpt](https://lmu.pressbooks.pub/app/uploads/sites/33/2025/06/Podmajersky-Voice.pdf)), and [VTEX's voice chart](https://uxwriting.vtex.com/docs/principles/voice-chart/) | Excerpt only | Agent, checked |
| [Nielsen Norman Group, persona articles](https://www.nngroup.com/articles/persona-types/) | Current | Agent, checked |
| Cooper and Goodwin, Cooper Journal articles on personas | Archived copies | Agent, checked |
| [Good Docs Project, user persona template](https://tgdp-www.netlify.app/template/user-personas) | Current | Agent, checked |
| [Write the Docs book club, chapter 3: audience](https://writethedocs-www.readthedocs.io/book-club/splunk-product-docs/3-audience/) | Current | Agent, checked |

**Assistants and coding agents**

| Source | Version or date | Read by |
|---|---|---|
| OpenAI Help Center: [custom instructions](https://help.openai.com/en/articles/8096356-custom-instructions-for-chatgpt), [projects](https://help.openai.com/en/articles/10169521-projects-in-chatgpt), [personality](https://help.openai.com/en/articles/11899719-customizing-your-chatgpt-personality), memory; learn.chatgpt.com, Personalize | Pages updated 2026-12-01 to 2026-12-04 | Agent, checked |
| Claude Help Center: [personalization](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features), projects, memory, skills; styles pages in archived copies | October to December 2026; styles archived March and June 2026 | Agent, checked |
| Claude Code docs: [memory](https://code.claude.com/docs/en/memory.md), [skills](https://code.claude.com/docs/en/skills.md), output styles | Undated | Agent, checked |
| [agents.md](https://agents.md/) and [Codex AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md) | Undated | Agent, checked |
| [Cursor rules](https://cursor.com/docs/context/rules), served from docs.grok.com | Last updated 2026-11-25 | Agent, checked |
| GitHub Copilot custom instruction pages and [VS Code custom instructions](https://code.visualstudio.com/docs/copilot/customization/custom-instructions) | Source committed 2026-10-19; VS Code 2026-12-02 | Agent, checked |
| Devin Desktop rules (formerly [Windsurf](https://docs.windsurf.com/windsurf/cascade/memories)) and [Gemini CLI GEMINI.md](https://raw.githubusercontent.com/google-gemini/gemini-cli/main/docs/cli/gemini-md.md) | Undated; Gemini source 2026-06-18 | Agent, checked |

**Research datasets**

| Source | Version | Read by |
|---|---|---|
| [PrefEval](https://arxiv.org/abs/2502.09597) | v1 | Agent, checked |
| [LaMP](https://arxiv.org/abs/2304.11406) and [LongLaMP](https://arxiv.org/abs/2407.11016) | v4; v3 | Agent, checked |
| [PersonaMem](https://arxiv.org/abs/2504.14225) | v2 | Agent, checked |
| [PRISM](https://arxiv.org/abs/2404.16019) | v2 | Agent, checked |
| [DITTO, Show, Don't Tell](https://arxiv.org/abs/2406.00888) | v2 | Agent, checked |
| [EvalGen, Who Validates the Validators?](https://arxiv.org/abs/2404.12272) | v1 | Agent, checked |
| [Multifaceted Collection (Janus)](https://arxiv.org/abs/2405.17977) | v2 | Agent, checked |
| [PERSONA](https://arxiv.org/abs/2407.17387) | v1 | Agent, checked (text); Figure 10 is an agent's chart reading |
| [SynthesizeMe](https://arxiv.org/abs/2506.05598) | v1 | Agent, checked |
| [PLUS](https://arxiv.org/abs/2507.13579) | v4 | Agent, checked |
| [CUPID](https://arxiv.org/abs/2508.01674) | v2 | Agent, checked (Table 1 only) |
| [PersEvalBench](https://arxiv.org/abs/2610.19314) | v1; one judge's results are withheld from the public version | Agent, checked |
| [PrefDisco](https://arxiv.org/abs/2510.00177) | v2 | Agent, checked |
| [PARL](https://arxiv.org/abs/2605.31545) | v1 | Agent, checked |

**Evidence on forms**

| Source | Version | Read by |
|---|---|---|
| [TICK](https://arxiv.org/abs/2410.03608) | v1 | Agent, checked |
| [InFoBench](https://arxiv.org/abs/2401.03601) | v1 | Agent, checked |
| [ResearchRubrics](https://arxiv.org/abs/2511.07685) | v1 | Agent, checked |
| [HypoEval](https://arxiv.org/abs/2504.07174) | v1 | Agent, checked |
| [CheckEval](https://arxiv.org/abs/2403.18771) | v3 | Agent, checked |
| [RocketEval](https://arxiv.org/abs/2503.05142) | v1 | Agent, checked |
| [BiGGen Bench](https://arxiv.org/abs/2406.05761) | v2 | Agent, checked |
| [Rubrics as Rewards](https://arxiv.org/abs/2507.17746) | v2 | Agent, checked |
| [Evaluating the Evaluator](https://arxiv.org/abs/2408.08781) | v1 | Agent, checked |
| [PersonaJudge](https://arxiv.org/abs/2607.05742) | v1 | Agent, checked |
| [In-context label bias in judges](https://arxiv.org/abs/2611.26881) | v1, abstract only | Agent, checked |
| [Dong et al., Can LLM be a personalized judge?](https://arxiv.org/abs/2406.11657) | v1 | Agent, checked |
| [PersonalBench](https://arxiv.org/abs/2608.19746) | v1 | Agent, checked |
| [Whose story is it?](https://arxiv.org/abs/2502.13028) | v3 | Agent, checked |
| [Gao and Das, contrastive in-context learning](https://arxiv.org/abs/2401.17390) | v2 | Agent, checked |
| [Shashidhar et al.](https://arxiv.org/abs/2410.03731) | v3 | Agent, checked |
| [IFScale](https://arxiv.org/abs/2507.11538) | v1 | Agent, checked |
| [McMillan, configuration file adherence](https://arxiv.org/abs/2605.10039) | v1 | Agent, checked |
| [Guardrails Beat Guidance](https://arxiv.org/abs/2604.11088) | v2 | Agent, checked |
| [Lampinen et al., explanations in context](https://arxiv.org/abs/2204.02329) | v4 | Agent, checked |
| [Gloaguen et al., context files for coding agents](https://arxiv.org/abs/2602.11988) | v3 | Agent, checked |
| [SkillsBench](https://arxiv.org/abs/2602.12670) | v4 | Agent, checked |
| [Anthropic, prompting best practices](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices), and [skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices.md) | Current | Agent, checked |
| [OpenAI, GPT-4.1 prompting guide](https://developers.openai.com/cookbook/examples/gpt4-1_prompting_guide), and the GPT-5 guide | Cookbook source | Agent, checked |
| [Google, Gemini prompt design strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies) | Live page, and archived 2025 and 2026 copies | Agent, checked |

**Evidence on a judge given a whole definition**

| Source | Version | Read by |
|---|---|---|
| [Do Personalized LLMs Need the Whole Conversation? (relevance-filtered context)](https://arxiv.org/abs/2610.14952) | v1 | Agent, checked |
| [PersonaFeedback](https://arxiv.org/abs/2506.12915) | v1 | Agent, checked (text); Figure 3 is an agent's chart reading |
| [Levy et al., Same Task, More Tokens](https://arxiv.org/abs/2402.14848) | v2 | Agent; Figure 1 is an agent's chart reading |
| [Lost in the Middle](https://arxiv.org/abs/2307.03172) | v3 | Agent, checked |
| [Shi et al., Large Language Models Can Be Easily Distracted by Irrelevant Context](https://arxiv.org/abs/2302.00093) | v3 | Agent, checked |
| [KCIF: Knowledge-Conditioned Instruction Following](https://arxiv.org/abs/2410.12972) | v3 | Agent, checked |
| [Mitigating Rubric Interference in LLM Judges (rubric interference)](https://arxiv.org/abs/2608.14684) | v2 | Agent, checked |
| [Are Checklists Really Useful for Automatic Evaluation of Generative Tasks? (checklist usefulness)](https://arxiv.org/abs/2508.15218) | v1 | Agent, checked |
| [Beyond Preference Following: Benchmarking Profile-Query Arbitration (PCA-Bench)](https://arxiv.org/abs/2610.39550) | v2 | Agent, checked |
| [ComplexBench](https://arxiv.org/abs/2407.03978) | v3 | Agent, checked |
| [AgentIF](https://arxiv.org/abs/2505.16944) | v1 | Agent, checked |
