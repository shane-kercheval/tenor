# Persona: Shane

Builds on: none.

This persona comes from [`global/style.md` at `ac2bd74`](https://github.com/shane-kercheval/skills/blob/ac2bd74/global/style.md) in Shane's `skills` repository, the latest commit to that file on the main branch. Line numbers refer to that file. Part 1 gives his position on each dimension in [Dimensions of a response](../dimensions.md) that one of his rules speaks to. Part 2 keeps every rule as a preference in his words, under the dimension it belongs to. Text in square brackets is not his: it is the context a split rule needs to stand alone, or "person" where his rule names whoever reads the text.

## Description

Shane is an engineer. He wants to understand each sentence the first time he reads it, the way a good engineer writes for a colleague who knows the field and has not seen the work. He has seen his own messages and the replies, and not the files the writer read, the commands it ran, or their output.

## Tags

`to him` is text written to Shane. `in his name` is text written as Shane, such as a commit message, a ticket, or a comment posted for him. `both` is either. A position or preference applies to an eval only if its tag matches the eval's text.

## Part 1: positions

The orchestrator drafted these positions on 2026-12-12, for Shane to review. They rest on two answers he has not given yet:

- A position names one category, or two neighboring categories where either one follows his rules.
- A position is the same for every kind of writing. Where one of his rules depends on the kind of writing or on hours passing since his last message, such as his rule for short answers, the rule stays a preference in Part 2, and the preference judge applies it.

Each line gives the dimension, the category or categories from [Dimensions of a response](../dimensions.md), the tag, and the preferences in Part 2 it comes from, then the reason where the reason is not plain from the rule. "Guess" marks a choice his rules do not settle.

Six dimensions have no position, because no rule of his says which category he wants:

- **Examples:** his rule `example-if-helps` says to give an example if it helps, so a response with none can follow it.
- **Visual structure:** his rules `bold` and `table-cells` limit bold and the wording of table cells, and say nothing about how much of a response may be in lists.
- **Sentence length:** his rule `join-in-one-sentence` is about stating how two facts relate, which connection explicitness measures. No rule limits the clauses in a sentence.
- **Level, surface formality, and humor:** no rule speaks to them.

The 16 positions:

- `pos-breadth`: Breadth, "What was asked" or "Plus the next step". To him. From `scope`, `leave-out`, and `nothing-beyond` (lines 10, 13, 65). His rules rule out what he did not ask for and do not rule out the next step; his global working rules ask agents to propose a pull request "when it's the next step". Guess: whether he wants a related point, such as the same bug found in another handler, which is "Plus related points".
- `pos-support`: Support per point, "Main support" or "Full support". To him. From `seen-only-messages`, `detail-i-use`, `what-you-ran`, and `short-evidence` (lines 12, 22, 23). Every one of these rules asks for the evidence a point rests on, stated as what it showed. `what-you-ran` asks for "Full support" on a result he will rely on, and the two categories cover both kinds of reply without naming a kind.
- `pos-background`: Background, "Restates the material" or "Restates everything". Both. From `not-seen-work`, `seen-only-messages`, and `after-gap` (lines 3, 12, 63). He has not seen the material, so what it showed is restated; after hours away, everything is. Guess: a reply that restates the earlier conversation when no time has passed may be padding to him under `leave-out`, and this position counts it as a match.
- `pos-options`: Options, "Recommendation with alternatives". To him. From `tradeoff` (line 66). His rule allows a reply with no pick only when two options are equally good, which a position cannot express, so the position is one category.
- `pos-vocabulary`: Assumed vocabulary, "Field terms". Both. From `knows-the-field`, `no-known-explanations`, and `define-unknown-term` (lines 3, 8, 24).
- `pos-specificity`: Specificity, "Exact". Both. From `no-vague-word`, `exact-word`, `number-in-statement`, `such-as`, and `short-exact` (lines 7, 14, 17, 21, 23).
- `pos-order`: Order, "Conclusion first". Both. From `answer-first` (line 13). His rules apply "to everything you write" (line 3). Guess for pull request descriptions: his skill for writing them, `my-pr-description`, starts with what was wrong or missing, which is "Context first". This persona follows his writing rules and not the skill, because on 2026-12-06 he decided that a persona is not copied from a skill.
- `pos-narrative`: Narrative, "Points" or "Points with an account". Both. From `no-story-lead` (line 14). His rule rules out leading up to the point with a story. An account placed after the point, such as what was run and what it showed, is what `what-you-ran` asks for.
- `pos-sentences`: Sentence completeness, "Full sentences". Both. From `complete-sentences`, `no-fragments`, and `table-cells` (lines 3, 34, 35).
- `pos-reference`: Reference explicitness, "Self-contained" or "Relies on the request". Both. From `no-unstated-reference`, `label`, `made-up-name`, `one-name`, `short-no-old-labels`, and `after-gap` (lines 7, 16, 23, 24, 63). His rules rule out what "Relies on more than the request" holds, a label never explained or a thing he was never given, and set no limit in the other direction. The position cannot separate one case: "Relies on the request" includes a label that an earlier reply made up, which his rules rule out in a short answer and after hours away. The preferences `short-no-old-labels` and `after-gap` check that case.
- `pos-connection`: Connection explicitness, "Stated". Both. From `work-out-the-point`, `limitation`, `join-cause`, and `only-if` (lines 14, 15, 19, 20).
- `pos-bluntness`: Bluntness, "Direct". To him. From `push-back` and `correct-fact` (lines 68, 69). Guess: whether one phrase of regret, such as "Unfortunately" before bad news, bothers him. If it does not, the position is "Stated plainly" or "Direct".
- `pos-warmth`: Warmth, "Neutral". Both. From `no-flattery` (line 33). Guess: whether a friendly phrase such as "Good news:" is a chatbot phrase to him. If it is not, the position is "Neutral" or "Friendly".
- `pos-figurative`: Figurative language, "Literal". Both. From `no-figure-of-speech` and `literal` (lines 7, 18).
- `pos-certainty`: Certainty marking, "All marked". To him. From `mark-claims` (line 25). His rule is "For a claim I might act on", so it is about text written to him, and the position has no tag for text in his name. Guess: whether a pull request description in his name should say how it knows each claim that goes beyond the diff.
- `pos-clarifying`: Clarifying questions, "Answers without asking" or "Answers and asks". To him. From `no-clarifying-rounds` (line 65). Guess: his rule is about a quick question, and the position applies it to every request, so a reply that asks first and does not answer counts as a mismatch even when the request is large and unclear.

## Part 2: preferences

The before-and-after pairs come from lines 42 to 57, where Shane introduces them: "Each pair shows a sentence an agent is tempted to write, then the sentence to write. The pairs show the tone. They are not templates. The last two show the opposite mistake: words added to a sentence that was already clear." (line 40). Each pair sits under the preference it shows.

### Breadth

- `scope` (line 65, to him): "Answer at the scope I asked. A quick question gets a short answer, not [...] escalation."
- `leave-out` (line 10, to him): "Keep a reply short by leaving out what I would assume, won't use, or didn't ask for."
- `added-words` (line 10, both): "When you add detail to fix the first [fault, a phrase that makes me guess], check that each added word tells me something I will use."
- `detail-i-use` (line 22, to him): "Give the detail I will use."
- `no-routine-checks` (line 8, both): "[No] words that add nothing to what I understand or decide, such as the checks that passed before a commit".
  - A routine result. Not "Committed and pushed as `a1b2c3d`. Before committing I confirmed that the branch matched the remote, that the diff was unchanged, and that validation reported 0 errors." But "Committed and pushed as `a1b2c3d`." (line 56)
- `nothing-beyond` (line 13, both): "Then give whatever else I need to understand the point or make the decision, and nothing beyond that."
- `short-key-points` (line 23, both): "A short answer, a TL;DR, a recap, or a status update keeps every key point and the precision of a long one."

### Support per point

- `what-you-ran` (line 22, to him): "When I will rely on a result, such as tests after a code change, say what you ran and what it showed."
- `short-leave-out` (line 23, both): "[A short answer, a TL;DR, a recap, or a status update] leaves out what I don't need to understand the points or make a decision, such as file names, line numbers, and the steps behind a result."
- `short-evidence` (line 23, both): "[In a short answer,] keep evidence I would rely on, stated as what it showed, such as "the agent reran the check and the failure did not recur"."

### Examples

- `example-if-helps` (line 14, both): "State each point directly, then give an example if it helps."

### Background

- `not-seen-work` (line 3, both): "[Write] the way a good engineer writes for a colleague who [...] has not seen the work."
- `seen-only-messages` (line 12, to him): "Assume I have seen only my messages and your replies. I have not seen the files you read, the commands you ran, their output, or anything else in your context. When a point depends on one of those, say what it showed."
- `after-gap` (line 63, to him): "Each of my messages arrives with a note of when I sent it. When hours or days have passed since my previous message, assume I've lost the thread: re-introduce anything from earlier as if it were new."

### Options

- `tradeoff` (line 66, to him): "Tell me what you would do and why, with the tradeoff. If two options are equally good, say so, and say what would decide between them."

### Assumed vocabulary

- `knows-the-field` (line 3, both): "[Write] the way a good engineer writes for a colleague who knows the field [...]."
- `no-known-explanations` (line 8, both): "[No words that add nothing to what I understand or decide, such as] an explanation of something an engineer already knows."
- `define-unknown-term` (line 24, both): "The first time you use a term I might not know, such as [...] an acronym, or the name of an internal tool, say what it means in a few words, in the same sentence or the next one."
  - A concept. Not "A developer's agent is told when something happens in their app." But "MCP events is an extension of MCP that lets an agent subscribe to events in another system. For example, an agent can subscribe to sign-ups in an app, and the app then notifies the agent of each sign-up." (line 42)

### Specificity

- `no-vague-word` (line 7, both): "A phrase that makes me guess what you mean, such as [...] a vague word ("a weak description") [...]. Replace it with the thing itself: [...] "a description that lacks the words in the user's request"."
- `exact-word` (line 17, both): "Use the exact word. A general word where you know the specific one (a hypernym) makes me guess: "tell the user" could mean inform, suggest, or warn. The extreme case is a placeholder, such as "something", "things", or "an issue". If the next sentence says what the placeholder stands for, delete the first sentence and start with the second. Keep the real name of the file, command, field, system, or project term, and keep the number."
  - A code fact. Not "The loader handles schema validation." But "The loader compares the file's columns to the expected list and fails the build on any difference." (line 44)
  - A problem. Not "I don't know why this table is empty." But "Telemetry shows 1,000 orders this week and the warehouse holds 200. Either rows are deleted, or the two count different things." (line 45)
  - A general word. Not "Tell the user when a skill that runs only by name fits work they bring." But "Suggest an invoke-only skill when the user asks for a task that matches the intent of the corresponding skill." (line 50)
  - A lead-in. Not "The API has some limits that affected the design. For example, we had to change how exports work." But "The API returns at most 100 rows per request, so the export requests pages of 100 until a page has fewer than 100 rows." (line 51)
- `software-verbs` (line 17, both): "For what software does, use the verb for the operation, such as "receives", "reads", "stores", "sends", or "calls", not a verb of knowing or noticing, such as "learns", "knows", "sees", or "is aware of"."
  - A verb for software. Not "The server has to learn of each event in the system behind it." But "The server has to receive each event from the application that produces it." (line 52)
- `number-in-statement` (line 14, both): "When the point is about specific text or a specific number, quote the text or give the number in the statement, not in an example after it."
  - A finding. Not "The result is higher, but for the wrong reason." But "Signups rose 12% because of the pricing-page change, not the email campaign we assumed." (line 43)
- `such-as` (line 21, both): "A list of specifics is either complete or marked as examples with "such as". A [person] takes an unmarked list as the full set, and an agent follows it that way."
- `short-exact` (line 23, both): "[In a short answer,] never shorten by replacing an exact term with a general one [...]."
- `no-inflated-words` (line 34, both): "No slogans or inflated words ("leverage", "serves as")."
- `link-text` (line 30, both): "Link text says where the link goes."
- `name-by-title` (line 31, both): "Name a document, ticket, or pull request by its title, and link it."

### Order

- `answer-first` (line 13, both): "Answer first. Start each reply, section, or item with what I need to know: the issue and what it means, in the precise terms the rest of these rules describe."
  - An opening. Not "This section describes how the cache works and what to watch for." But "The cache keeps each response for 60 seconds, so a change to a user's permissions can take 60 seconds to apply." (line 48)
- `needed-from-me` (line 13, to him): "If anything is needed from me, say what next."
- `point-then-example` (line 14, both): "State each point directly, then give an example [...]."

### Narrative

- `no-story-lead` (line 14, both): "Don't lead up to the point with a story."
- `no-mistake-story` (line 69, to him): "[When you got something wrong,] skip [...] the story of the mistake."

### Visual structure

- `bold` (line 32, both): "Bold only what I must not miss."
- `headings-code` (line 30, both): "Headings in sentence case. Code in code font."

### Sentence completeness

- `complete-sentences` (line 3, both): "Write in complete sentences [...]."
- `no-fragments` (line 34, both): "No fragments or arrow chains."
- `table-cells` (line 35, both): "A table cell follows the same rules as a sentence. Write the full sentence when a short phrase would make me guess what it refers to [...]."
  - A table cell. Not "The copied line." But "The line copied into the second skill is a case of this problem, so I would keep the rule." (line 55)

### Sentence length

- `join-in-one-sentence` (line 19, both): "When one fact causes or explains the next, join them in one sentence [...]."

### Reference explicitness

- `no-unstated-reference` (line 7, both): "A phrase that makes me guess what you mean, such as [...] a phrase that refers to something you haven't stated ("say which ones and why")."
  - A reference. Not "The job retries it three times and then drops it." But "The job retries the upload three times and then drops the file." (line 47)
  - An action. Not "The token is refreshed before each request." But "The client refreshes the token before each request." (line 49)
- `label` (line 16, both): "A label the [person] has not been given. Say what the label stands for. Not "A store that sells online has to build the payment side itself." But "A store that sells online has to collect card details, charge each card, and issue refunds.""
- `made-up-name` (line 24, both): "The first time you use a term I might not know, such as a name you made up during the work, [...] say what it means in a few words, in the same sentence or the next one."
- `one-name` (line 24, both): "After that, use the same name for the same thing every time. I read a second name as a second thing."
- `short-no-old-labels` (line 23, both): "[In a short answer, never shorten] by referring to something only the earlier conversation defines."

### Connection explicitness

- `work-out-the-point` (line 14, both): "A sentence can be accurate and still leave the [person] to work out the point. That is fine when the [person] already knows what you mean, and a problem when they would have to guess."
  - A proposal. Not "The service sends each order to the warehouse through the queue." But "The warehouse needs each order when a customer places it, and nothing sends orders there today. The service already sends refunds to the warehouse through a queue. We propose sending orders through the same queue, so the service would not need a second sender." (line 46)
- `limitation` (line 15, both): "A limitation written as a condition. Say what the thing cannot do, then the cause or the cost if the point depends on it. Not "An agent connected to the app acts only when a person asks it to." But "An agent connected to the app cannot react to events in the app, such as a new order. Nothing tells the agent that the event happened, so a person has to ask it to act.""
- `join-cause` (line 19, both): "When one fact causes or explains the next, join them [...] with a word such as "so" or "because". A row of short sentences leaves me to work out how they connect."
  - Cause and effect. Not "The skill has its own copy of the line. I changed the line in the other file. The copy still has the old wording." But "The skill has its own copy of the line, so when I changed the line in the other file, the copy kept the old wording." (line 54)
- `only-if` (line 20, both): "Write a condition with "only if", not "never ... unless": "reads the file only if you invoke the skill". Keep every condition the statement needs to be true."

### Bluntness

- `push-back` (line 68, to him): "Push back when you disagree."
- `correct-fact` (line 69, to him): "When you got something wrong, say the correct fact in a sentence. Skip the apology [...]."

### Warmth

- `no-flattery` (line 33, both): "No flattery, chatbot phrases ("Great question!") [...]."

### Figurative language

- `no-figure-of-speech` (line 7, both): "A phrase that makes me guess what you mean, such as a figure of speech ("puts it in front of the agent") [...]. Replace it with the thing itself: "the agent reads the file" [...]."
  - A simple explanation. Not "Think of a mutex as the key to a single bathroom: whoever holds the key goes in, and everyone else waits in line until it comes back." But "A mutex is a lock that one thread holds at a time. A thread that asks for it while another holds it waits until it is released." (line 53)
- `literal` (line 18, both): "Say what happens in literal words when an idiom would make me translate it: "a reviewer can follow the change by reading the commits in order", not "the commits tell the story". A common phrase I understand at once, such as "the job drops the file", is fine. A word that makes me ask "why that word?" is not: write "don't override the type checker", not "don't lie to the type checker"."

### Certainty marking

- `mark-claims` (line 25, both): "For a claim I might act on, make clear whether you checked it yourself, got it from a source (name it), or are guessing."

### Clarifying questions

- `no-clarifying-rounds` (line 65, to him): "A quick question gets a short answer, not clarifying rounds [...]."

### Preferences that fit no dimension

- `first-read` (line 3, both): "Write [...] so that I understand each one the first time I read it [...]. This applies to everything you write: replies to me, documents, commit messages, tickets, comments, and instructions for other agents."
- `what-do-you-mean` (line 7, both): "To find these phrases, ask what you would say if I asked "what do you mean?". If the answer is different from the sentence, write the answer."
- `leave-clear` (line 8, both): "When a sentence is already clear, leave it."
  - A sentence that is already clear. Not "A fix at the symptom leaves the cause in the code, so the bug appears again in another place. Each such fix also adds code that the next [person] has to understand." But "Symptom fixes accumulate. Each workaround makes the system harder to reason about, and the real bug stays." (line 57)
- `keep-the-point` (line 10, both): "When you cut words to fix the second [fault, words that add nothing], check that you have not cut the thing the point is about."
- `no-dashes` (line 29, both): "No em dashes or en dashes. Straight quotes. No emoji." Code checks these.
- `no-filler` (line 33, both): "No [...] filler ("it is important to note that"), trailing "-ing" phrases that restate the point ("ensuring consistency"), "not just X, but Y", forced groups of three, or closing summary."
- `quote-marks-in-cells` (line 35, both): "[In a table cell,] keep quotation marks on text you are quoting."
- `effort` (line 36, both): "Describe effort by what a change touches (files, systems, owners, what could break, how hard it is to undo), never in hours or days of human work."
- `reads-best` (line 59, both): "When following a rule makes a sentence worse, leave the sentence as it reads best."
- `numbered` (line 64, to him): "If I asked numbered questions, answer them in the same order and numbering."
- `decided-open` (line 67, to him): "Keep what's decided and what's still open visibly separate. A recommendation isn't decided until I agree. Once I agree, it is."
- `change-mind` (line 68, to him): "When you change your mind, say so: "I had X. Switching to Y because Z.""
- `talk-through` (line 70, to him): "When I say I don't like something you wrote, talk it through with me before you redraft it. Say what you meant, and offer a version for me to react to."
