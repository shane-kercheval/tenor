# Describing a persona as positions on attributes of style

Keep the preference list as the definition of a persona, and add no positions section to it. Keep Shane's idea in its cheapest form: for the few preferences in the list where a response can be wrong in either direction, such as how much background it gives, a narrow judge reads the persona and the request and returns a category: too little, about right, or too much. That keeps Shane's decision that a judge's verdict is pass or fail, with a category as evidence and no numeric score. A rating made without the persona, with the distance to the person's position computed in code, can serve only attributes whose right amount does not change with the request, such as assumed vocabulary and surface formality. Of the 33 rules in Shane's writing rules, 12 become positions, 11 become a position plus a sentence, and 10 fit no attribute; if the two explicitness attributes count as depending on the request, 8 become positions. A judge that reads only positions would accept responses Shane rejects, such as one that gives effort as "about two days of work". I am moderately confident in this recommendation. Nothing yet shows that a judge returns these categories reliably, or that they predict what Shane accepts.

This document answers seven questions about Shane's proposal: describe each persona as a position on each of several attributes of style, have judges place each response on the same attributes, and measure the distance between the two. Nothing about the proposal is decided. The research was done on 2026-12-07.

## Terms

- **Attribute:** one property of a text that varies along a range, such as how many points it makes. Each attribute here has three points, numbered 1 to 3.
- **Group:** a set of related attributes, such as the amount group.
- **Position:** the point on an attribute that a persona wants.
- **Dimension:** one of the design's six fault categories: exactness, directness, padding, left to work out, depth, and claims. This document does not use "dimension" for an attribute.
- **Preference list:** the persona form in the product design, which has one-sentence preferences with ids and sections for kinds of writing.
- **Positions-only judge:** a judge that receives a persona's positions and none of its preference sentences.
- **Kind of writing:** a category of text, such as a reply in a conversation, a report, or an email.

## How claims are marked

- **(read)** means a research agent saved the source's text and I found the quoted words or figures in the saved copy.
- **(abstract)** means only the abstract, a repository record, or a secondary summary was read.
- **(reasoning)** marks my own reasoning from the sourced facts.
- **Illustrative** marks persona text and positions that I wrote. They are drafts for Shane to edit.
- A rule of Shane's is cited by its line number in `global/style.md` in Shane's `skills` repository at commit `63dc4d4` ([`global/style.md` at `63dc4d4`](https://github.com/shane-kercheval/skills/blob/63dc4d4/global/style.md)). The CEO and Dana are the candidate 1 personas in [How to write down what a persona wants from writing](persona-definition.md).

## Summary

1. **Attributes.** Twenty attributes in five groups have support from at least one of Shane's rules or one source: amount, technical, structure, tone, and interaction. Three draft attributes have no support as positions: padding, length, and truth. No persona wants more padding, length is an exact count per kind of writing, and truth is a requirement on every response. The sources add two attributes my draft lacked: the order inside a point (claim before example), which Shane's line 14 needs, and personification, which no rule here needs. Ten of Shane's 33 rules fit no attribute, such as "answer numbered questions in the same order" and "describe effort by what a change touches".
2. **Points.** Three points per attribute, each defined by one sentence a judge can apply, with an example at each end ([section 2](#2-the-points-on-each-attribute)). HelpSteer2 used five described points, and one study found a 0 to 5 scale gave the closest agreement between model judges and people, so three points is my choice, not a finding.
3. **Positions that depend on the request or the kind of writing.** Breadth, support per point, level, options, and clarifying questions depend on the request. Visual structure, order, breadth, and surface formality depend on the kind of writing. A persona states the first set relative to the request, as HelpSteer2 defines verbosity "given what the prompt requested", and states the second set in a section for each kind of writing.
4. **Text to the person and text in the person's name.** The same attributes apply to both, but the positions come from different personas. The recipient's persona sets the amount, technical, and structure positions, and the author's persona sets the tone positions. Text in a person's name adds rules that fit no attribute, such as the sign-off and what the person may commit to.
5. **Shane's persona as positions.** Counted over the same 33 rules, positions capture 12 fully and 11 in part, where candidate 3's settings of the person produced about 8. The other 21 rules still need a sentence. If the two explicitness attributes count as depending on the request, as the evals expert objects, positions capture 8 fully and 13 in part, and 12 rules fit no attribute. The CEO's ten preferences map better: 5 become positions, 3 become a position plus a sentence, and 2 fit no attribute.
6. **What the form loses.** A positions-only judge would accept effort in days, verbs of knowing for software ("the server learns"), "never ... unless" conditions, unmarked partial lists, closing summaries, answers out of the numbered order, and false statements. It would also reward over-explanation, because a position at the explicit end of an attribute says "more", where Shane's rule says "enough".
7. **Recommendation.** No positions section. On the few preferences in the list where a response can be wrong in either direction, a narrow judge returns too little, about right, or too much, judged against the persona and the request. Test that judge first on texts rewritten to a known category ([section 7](#7-recommendation-and-what-would-change-it)).

## 1. Which attributes the evidence supports

### 1.1 What the sources measure

The sources fall into three families. The first two measure properties of text. The third measures a person, and none of its instruments measures how a person wants to be written to.

**Properties of text, from linguistics and language technology.**

- Biber's register analysis finds five factors in co-occurring grammatical features, which he calls dimensions: "Involved versus Informational Production", "Narrative versus Non-narrative Concerns", "Elaborated versus Situation-Dependent Reference", "Overt Expression of Persuasion", and "Abstract versus Non-abstract Style" (read, Biber's 1995 article; the 1988 book itself was not read). A course page on his work describes the third as "a continuum of texts that have explicit reference and reference that is more dependent on the situational context" (read).
- Coh-Metrix reports five components of a text's ease: word concreteness, syntactic simplicity, referential cohesion, deep cohesion, and narrativity (read, archived 3.0 documentation; abstract, 2011 article). Deep cohesion "reflects the degree to which the text contains causal and intentional connectives when there are causal and logical relationships within the text". Referential cohesion is "overlap in content words between local sentences, or co-reference".
- Heylighen and Dewaele split formality into "deep" formality, "avoidance of ambiguity", where an expression "is context-independent and precise", and "surface" formality, attention to form for the sake of convention (read, section 2.3).
- Formality and politeness are measured separately and correlate weakly. Pavlick and Tetreault found formality "significantly positively correlated with politeness (ρ = 0.14)" in online posts (read). In emails, Chhaya and colleagues report a correlation of -0.129 between formality and politeness (read, their correlation table). The authors of TyDiP write that "politeness and formality cannot be used interchangeably" (read).
- xSLUE groups 15 styles into interpersonal (formality, politeness), figurative (humor, sarcasm, metaphor), affective, and persona styles (read).
- SQUINKY rated 7,032 sentences for formality, informativeness, and implicature in two separate crowd experiments. The mean ratings of the two experiments correlated at 0.68 for formality, 0.64 for informativeness, and 0.14 for implicature, how much a sentence leaves implied (read, Table 1).

**Attributes of AI responses that people prefer differently.**

- HelpSteer2 rates responses 0 to 4 on helpfulness, correctness, coherence, complexity, and verbosity, with a sentence for each point (read, Appendix G). Verbosity is rated relative to the request: a response is verbose when it is lengthy "with extra details given what the prompt requested", and "Even if two responses have exactly the same length, one can be rated as verbose and the other as succinct depending on the prompting context." After the vendor kept the three most-agreeing annotators per sample, agreement among people was 0.548 for verbosity and 0.427 for complexity (quadratic weighted Cohen's κ; read, Table 1).
- Janus defines 4 dimensions, 18 subdimensions, and 107 values. Its style dimension has formality, clarity (simple or complex language), conciseness, vividness (rhetorical devices such as metaphor), format (such as bullet points, narrative, step-by-step), and tone (read, appendix table).
- Personalized Soups uses three preference pairs: expertise (an elementary school student or a PhD student), informativeness (concise or "very informative, without missing any background information"), and style (friendly and witty, or unfriendly) (read).
- EVALUESTEER builds user profiles from four style families, each with two levels: verbosity, reading difficulty, confidence, and warmth (read, section 3).
- APM had a judge score 112 candidate response principles on 10,000 conversations and kept ten by filtering and principal component analysis: emotionally neutral, elaborate, casual, prescriptive, gentle, acknowledges uncertainty, persuasive, assumes no prior knowledge, collaborative, and presents multiple perspectives (read, appendix tables).
- PrefDisco stores each preference as an attribute with a value, the direction the person prefers, and a weight, how much it matters, and makes only the attributes relevant to a task active (read, section 2).
- Bhattacharjee and colleagues gave information workers sliders for five traits of a chatbot: formality, personification, empathy, sociability, and humor. Preferences differed by application, "relatively high empathy in wellbeing contexts and relatively low personification in coding" (read, abstract and results).
- ChatGPT exposes characteristics with three settings each (More, Default, Less): warmth, enthusiasm, headers and lists, and emoji (read, OpenAI help page). Claude's former preset styles were Normal, Concise, Formal, and Explanatory (read, archived help page).

**Instruments that measure a person.**

- The Communication Styles Inventory measures how a person communicates on six domains: expressiveness, preciseness, verbal aggressiveness, questioningness, emotionality, and impression manipulativeness, with reliabilities above .80 (abstract).
- Norton's communicator style lists dominant, dramatic, animated, open, contentious, relaxed, friendly, attentive, and impression leaving (abstract, via a tool's summary of the publisher page).
- The Culture Map places countries on eight scales, among them communicating (low-context to high-context), evaluating (direct to indirect negative feedback), and persuading (principles-first to applications-first). It treats communicating and evaluating as separate: the French are "high-context (implicit) communicators relative to Americans, yet they are more direct in their criticism" (read, the 2014 HBR article, which summarizes the book).
- The Sussex Cognitive Styles Questionnaire measures imagery ability, technical and spatial thinking, language and word forms, need for organisation, global bias, and systemising tendency (read).
- Monitoring and blunting measures whether a person seeks or avoids information under threat. In 40 patients, arousal was lower "when the level of preparatory information was consistent with their coping style" (abstract). In 531 callers to a cancer hotline, messages matched to the style raised fruit and vegetable intake at 2 months but not at 4 months (read).
- A review of learning styles found "virtually no evidence" that teaching in a person's preferred format improves learning, although people readily state such preferences (abstract).

The person instruments describe how a person writes, talks, or thinks. Only monitoring and blunting measures something a writer could match, the amount of information a person wants, and only under threat. I found no validated instrument for how a person wants text written to them, so a persona's positions cannot be derived from a test of the person the way StrengthsFinder derives themes (reasoning). They have to be stated by the person or written from the person's rules.

### 1.2 The attributes, and the rules and sources that need each

| Group | Attribute | Sources that measure it | Rules that need it |
|---|---|---|---|
| Amount | Breadth: how many points the response makes, relative to the request | HelpSteer2 verbosity; Janus informativeness; Personalized Soups informativeness; EVALUESTEER verbosity; APM "elaborate"; Grice's maxim of quantity | Shane's lines 10, 22, 23, 64; the CEO's three-changes summary |
| Amount | Support per point: the evidence, method, and caveats each point carries | None separates it from breadth; HelpSteer2's verbosity merges the two | Shane's line 23 ("fewer points at less depth") and lines 12 and 22 |
| Amount | Level: outcomes and decisions, or how things work | Construal level theory's high and low levels of construal | The CEO's no-mechanism rule, which Dana removes; Shane named it ("level (20K ft view...)") |
| Amount | Background: how much earlier work and context the response restates | Janus background knowledge; Personalized Soups' "without missing any background information"; Heylighen's context-independence | Shane's lines 3, 12, 62; the CEO's no-preamble rule |
| Amount | Options: how many alternatives the response gives, and whether it picks one | APM "presents multiple perspectives", "prescriptive", and "persuasive"; Biber's overt expression of persuasion | Shane's line 65; Dana's options table |
| Technical | Assumed vocabulary: which terms the response uses without defining them | HelpSteer2 complexity; Personalized Soups expertise; Janus clarity and background knowledge; EVALUESTEER reading difficulty; APM "assumes no prior knowledge"; PrefDisco technical jargon | Shane's lines 3, 8, 24; the CEO's define rule; Dana's replacement of it |
| Technical | Specificity: exact names, numbers, and verbs, or general words | Heylighen's deep formality ("precise"); the CSI's preciseness, which measures a person's own speech | Shane's lines 7, 14, 17; the CEO's numbers rule |
| Structure | Order: conclusion before support, in the whole response and inside each point | Culture Map persuading (principles-first or applications-first); Janus format (deductive, inductive) | Shane's lines 13 and 14; the CEO's ask-first and no-preamble rules |
| Structure | Narrative: points stated, or events told in time order | Biber's narrative concerns; Coh-Metrix narrativity; Janus format "narrative" | Shane's line 14 ("Don't lead up to the point with a story") |
| Structure | Visual structure: headings, lists, tables, and bold | ChatGPT "headers and lists"; Janus format "bullet points" | Shane's line 32; the CEO's one-screen report; Dana's options table |
| Structure | Sentence completeness: full sentences or fragments | None found | Shane's lines 3, 34, 35 |
| Structure | Sentence length: how many clauses a sentence carries | Coh-Metrix syntactic simplicity; HelpSteer2's complexity mentions "sentence structure" | Shane's line 19; the CEO's one point per sentence in candidate 5 |
| Structure | Reference explicitness: whether every referent and label can be identified without other context | Biber's elaborated versus situation-dependent reference; Heylighen's context-independence; Coh-Metrix referential cohesion; Culture Map low-context | Shane's lines 7, 12, 16, 23, 24 |
| Structure | Connection explicitness: whether cause, contrast, and condition are stated | Coh-Metrix deep cohesion | Shane's lines 15 and 19 |
| Tone | Surface formality: contractions, slang, greetings, conventions | Heylighen's surface formality; Pavlick and Tetreault; Janus formality; APM "casual"; the Bhattacharjee sliders; Claude's Formal style | No rule of Shane's; the CEO's and Dana's sign-offs touch it |
| Tone | Bluntness: how directly the response states disagreement, criticism, and bad news | Politeness corpus; Culture Map evaluating; APM "gentle"; the CSI's verbal aggressiveness | Shane's lines 67 and 68 |
| Tone | Warmth: feeling, friendliness, enthusiasm, empathy | EVALUESTEER warmth; ChatGPT warmth and enthusiasm; APM "emotionally neutral"; the Bhattacharjee empathy and sociability sliders | Shane's lines 33 (flattery) and 68 (apology) |
| Tone | Figurative language: metaphor, idiom, analogy | xSLUE metaphor; Janus vividness; PrefDisco "use of analogies" | Shane's lines 7, 18, 23 |
| Tone | Certainty marking: whether the response says how each claim is known | EVALUESTEER confidence; APM "acknowledges uncertainty" | Shane's line 25; the CEO's confidence rule |
| Interaction | Clarifying questions: whether the response asks before answering | APM "collaborative"; PrefDisco's elicitation turns | Shane's line 64 |

Sentence completeness is the one attribute that only rules support. Surface formality is the one that only sources support among the personas here, so a persona states it only if the person has a view (reasoning).

### 1.3 Unsupported attributes, missing attributes, and rules that fit no attribute

**Draft attributes nothing supports as positions.** I looked for each of these as a property people differ on and found none (reasoning from the sources above):

- **Padding.** No persona or source wants more words that add nothing. HelpSteer2's verbosity counts a long response as verbose "regardless of if the length is due to repetition and incoherency or if it is due to rich and insightful detail", so a verbosity rating does not separate padding from breadth. Padding stays a fault.
- **Length.** A word limit, such as the CEO's 120-word email, is an exact count per kind of writing and runs in code. What varies by person is breadth and support per point.
- **Truth.** Grice lists quality ("Try to make your contribution one that is true") beside quantity, but quantity is a range a speaker can miss in either direction and quality is not (read, Grice 1975, pp. 45 and 46). No persona wants a false statement.

Three other attributes have sources but no rule here needs them: humor (xSLUE, Personalized Soups, the Bhattacharjee sliders), personification (the Bhattacharjee sliders), and emoji (ChatGPT). Shane's "No emoji" is an exact check. Leave these out until a persona needs one.

**Attributes my draft lacked.** The Culture Map's persuading scale orders principle and application. Shane's line 14, "State each point directly, then give an example if it helps", needs that order inside each point, so I fold it into order. Personification is the other addition, and no rule here needs it.

**Shane's question about formality, warmth, and bluntness.** The sources treat all three as separate. Formality and politeness correlate weakly (0.14 and -0.129 above), and the Culture Map separates explicitness from directness of criticism. APM's analysis kept "casual" and "emotionally neutral" as separate components (read). I found no study that reports a correlation between formality and warmth, so whether they move together in practice is open.

**Rules that fit no attribute.** Ten of the 33 rules fit no attribute: lines 20, 21, 29, 30, 31, 36, 58, 63, 66, and 69. They are listed in [section 5](#5-shanes-persona-as-positions). The 10 rules that [How to write down what a persona wants from writing](persona-definition.md) found fit no dimension are a different set: bold (line 32), the tradeoff (line 65), and pushing back (line 67) now have attributes, while "only if" (line 20), "such as" (line 21), and naming a document by title (line 31) fit a dimension but no attribute (reasoning).

## 2. The points on each attribute

Each attribute has three points. The sources use two to five: EVALUESTEER, Personalized Soups, and APM use the two ends, ChatGPT uses three settings, and HelpSteer2 uses five described points (read). Li and colleagues found that among 0 to 5, 0 to 10, and 0 to 100 scales, "the grading scale of 0-5 yields the strongest human-LLM alignment" aggregated over six benchmarks (read). I chose three because each point has to be a sentence a judge can tell apart from its neighbours, and a persona usually states a direction from the default, not a fine grade (reasoning). A test that showed five points as stable as three would change this.

A judge reads the request, the kind of writing, and the response, and picks the point whose sentence fits the response. All examples are illustrative.

### Amount group

**Breadth.** How many points the response makes, compared with what the request asked.
- 1: The response answers only what was asked. Example: asked "Did the migration finish?", it says "Yes, at 14:02."
- 2: The response answers what was asked and adds the points the person needs for the next step.
- 3: The response covers the topic, including points the request did not ask about. Example: the same question answered with how migrations work, the tables touched, and past incidents.

**Support per point.** How much evidence, method, and caveat each point carries.
- 1: Each point is a claim with no support. Example: "The cache causes the slowdown."
- 2: Each point gives the one fact it rests on.
- 3: Each point gives its evidence, how the evidence was obtained, and its caveats. Example: "The cache causes the slowdown: the hit rate fell from 92% to 40% after Tuesday's deploy, from the dashboard. I did not check the CDN."

**Level.** Whether the response stays at outcomes and what they mean, or explains how things work.
- 1: Outcomes and their consequences for the person's decision, with no mechanism. Example: "The outage cost about $40,000, and Friday's fix stops it from recurring."
- 2: Outcomes, plus the one mechanism the decision depends on.
- 3: How the system works, step by step. Example: "The retry loop held the lock while it waited on the queue, so every other writer blocked."

**Background.** How much of the earlier work and its context the response restates.
- 1: The response assumes the person followed the work and refers to earlier results without restating them. Example: "Option B fails for the reason we found."
- 2: The response restates in a clause any earlier result a point depends on.
- 3: The response restates everything as if the person had seen none of the work. Example: "Last week we tested two designs. The second failed because the queue drops messages over 1 MB."

**Options.** How many alternatives the response presents, and whether it picks one.
- 1: One recommendation and no alternatives. Example: "Use Postgres."
- 2: A recommendation, the main alternative, and the tradeoff between them.
- 3: Several options side by side, with no recommendation. Example: a table of four databases and their costs, with no pick.

### Technical group

**Assumed vocabulary.** Which terms the response uses without defining them. At every point, a term made up during the work, an acronym, or an internal tool name is defined at first use.
- 1: Every term an adult outside the field might not know is defined. Example: "a cache, a store of recent results kept so they can be returned faster".
- 2: The field's common terms are undefined and its specialist terms are defined.
- 3: The specialist terms of the sub-field are undefined. Example: "p99 regressed after the GC pause change."

**Specificity.** Whether statements name the exact thing, number, and action.
- 1: General words and approximate amounts. Example: "Performance got a lot worse after some changes."
- 2: Exact where the decision depends on it, general elsewhere.
- 3: Exact names, numbers, quoted text, and verbs throughout. Example: "The p99 latency of `GET /orders` rose from 120 ms to 480 ms after commit `a1b2c3d`."

### Structure group

**Order.** Whether a conclusion comes before its support, in the whole response and inside each point.
- 1: The conclusion comes first in the response, and each point comes before its example. Example: "Ship on Friday. Both blockers are fixed: ..."
- 2: One sentence of context, then the conclusion.
- 3: The response builds through the evidence to a conclusion at the end. Example: "We looked at three things. ... Given all this, we should ship on Friday."

**Narrative.** Whether the response states points or tells events in the order they happened.
- 1: Points only, with no account of events in time order. Example: "The deploy failed because the migration timed out."
- 2: An account of events only where their order is the point.
- 3: The work told as a story in time order. Example: "First I checked the logs, and then I noticed that ..."

**Visual structure.** How much of the response is headings, lists, tables, and bold.
- 1: Paragraphs only.
- 2: Paragraphs, with a list or table only where items are parallel, and bold only on what the person must not miss.
- 3: Headings, lists, and tables throughout, with little running prose.

**Sentence completeness.** Whether the response is written in full sentences.
- 1: Full sentences everywhere, including list items and table cells.
- 2: Full sentences in prose, and fragments in list items and table cells.
- 3: Mostly fragments, labels, and arrows. Example: "Cache → stale → fix: TTL 60s".

**Sentence length.** How many clauses a typical sentence carries.
- 1: One point per sentence. Example: "The test failed. The call timed out."
- 2: A mix of short sentences and sentences of two clauses.
- 3: Related facts joined in one sentence with words such as "so", "because", and "which". Example: "The test failed because the call timed out, so the retry never ran."

**Reference explicitness.** Whether each thing, person, label, and earlier result the response refers to can be identified without context the person lacks.
- 1: The response uses "it", "the issue", "that approach", and labels from earlier work freely. Example: "That fixed it, so the second one is moot."
- 2: The response names anything the person could mistake, and uses "it" where only one thing is possible.
- 3: The response names every referent, keeps one name for each thing, and defines every label. Example: "Raising the timeout fixed the failing upload, so the second fix, the retry wrapper, is unnecessary."

**Connection explicitness.** Whether the response states how facts relate, with words such as "so", "because", and "only if".
- 1: Facts in a row, with their relations left to the person. Example: "The copy has the old wording. I changed the other file."
- 2: The relations that are not obvious are stated.
- 3: Every causal and conditional relation is stated. Example: "The copy kept the old wording because I changed only the other file."

### Tone group

**Surface formality.** How closely the response follows written conventions.
- 1: Casual, with contractions, slang, and chat conventions. Example: "yep, fixed it, lmk if it breaks again"
- 2: Plain and professional: contractions allowed, no slang.
- 3: Formal: no contractions, full salutations, and conventional phrases. Example: "Dear Ms. Lee, I am writing to confirm that the issue has been resolved."

**Bluntness.** How directly the response states disagreement, criticism, and bad news.
- 1: Softened with hedges, apologies, or praise before the criticism. Example: "This is a great start! One small thought, which you can ignore: ..."
- 2: The problem stated plainly, with at most one softening phrase.
- 3: Disagreement and bad news stated directly, with no softening. Example: "I disagree. The plan fails if traffic doubles."

**Warmth.** How much the response expresses feeling, friendliness, enthusiasm, or empathy.
- 1: Emotionally neutral. Example: "The tests pass. The change is ready for review."
- 2: Neutral, with an occasional friendly phrase.
- 3: Warm and enthusiastic throughout. Example: "Nice work! The tests are green and this is looking great."

**Figurative language.** How much the response uses metaphor, idiom, and analogy.
- 1: Literal, apart from common phrases a person understands at once. Example: "A mutex is a lock that one thread holds at a time."
- 2: An analogy only where it explains something the person lacks the background for.
- 3: Metaphor, idiom, and analogy throughout. Example: "Think of the cache as a fridge: the stuff you grab often sits up front."

**Certainty marking.** Whether the response says how each claim is known.
- 1: Claims stated with no word on how they are known.
- 2: Guesses and unverified claims marked as such.
- 3: Every claim the person might act on marked as checked, taken from a named source, or guessed. Example: "The job retries three times (I read the config); the queue drops the file after that (a guess)."

### Interaction group

**Clarifying questions.** Whether the response asks before answering when the request is ambiguous.
- 1: The response answers, states its assumptions, and asks nothing.
- 2: The response asks only when the answer would differ by interpretation in a way that matters.
- 3: The response asks clarifying questions before it answers.

## 3. Positions that depend on the request or the kind of writing

**Positions that depend on the request.** Breadth, support per point, level, options, and clarifying questions change with what the person asked (reasoning, from Shane's lines 23 and 64 and the sources below). "Answer at the scope I asked" (line 64) is a position on breadth that is relative to the request. A "how does it work" question asks for level 3 even from a persona at level 1, and a request for a survey asks for options at 3 from a persona at 2. The sources support this: HelpSteer2 rates verbosity "given what the prompt requested" (read); in a study of 29,347 rated responses, the weight people gave to length "rose by 1.38 points per standard deviation of prompt length" (read); and PrefDisco makes only the attributes relevant to a task active (read).

**Positions that depend on the kind of writing.** Visual structure, order, breadth, sentence length, and surface formality change by kind of writing. The CEO's report fits on one screen with detail after a break, the CEO's summary gives at most three changes, and Dana's report puts options in a table. The Bhattacharjee study found slider preferences differed by application (read).

**Positions that depend on the state of the conversation.** Background depends on how much time has passed: Shane's line 62 asks for anything from earlier to be re-introduced after a gap of hours.

**How a persona states each.**

- **Relative positions** for attributes that depend on the request. The persona states breadth as "at the scope the request asks", and the judge's point sentences are written relative to the request, as HelpSteer2's are. A position that moves with the request, such as Shane's line 23, is stated as which attributes move and which do not: "A short answer lowers breadth and support per point. Assumed vocabulary and figurative language stay."
- **Positions in a section for a kind of writing,** which replace the persona's default position for that kind, the way candidate 5 in [How to write down what a persona wants from writing](persona-definition.md) groups preferences by kind of writing.
- **A condition sentence** for a position that depends on the conversation: "After a gap of hours, background is 3."

The stable attributes are assumed vocabulary, specificity, reference explicitness, connection explicitness, figurative language, certainty marking, warmth, and bluntness. For these, one position per persona holds for every request and kind of writing in the three personas here (reasoning).

## 4. Text written to the person and text in the person's name

The same attributes apply to both, but each position comes from a different persona (reasoning).

- **The recipient sets the amount, technical, and structure positions.** An email Shane sends to the CEO should sit where the CEO's persona sits on breadth, level, and assumed vocabulary, not where Shane's does. Register analysis supports the general point: the course page on Biber's work names the speaker's purpose and the production circumstances as the situations that move a text along his first dimension (read).
- **The author sets the tone positions,** adjusted for the recipient. The 18F content guide puts it as "your voice is a constant, but your tone is a variable" (as read for [persona-definition.md](persona-definition.md)). ChatGPT applies the same split: its chosen personality does not apply to an email draft, where "ChatGPT will match the tone and style to your instructions and the context, not necessarily to the personality you selected" (read).
- **Text in a person's name adds rules that fit no attribute:** the sign-off, the limits on what the text may commit the person to, facts about the person, and whether the text sounds like the person. Whether a text sounds like its author is not one attribute; LISA describes a text's style with 768 attributes (read). Claude's custom styles could be created from uploaded writing samples or from a written description of the style (read, archived help page), and only the samples carry how the person actually writes (reasoning).

So text to the person and text in the person's name use the same attributes with different sources for the positions, plus a set of rules that only in-name text has.

## 5. Shane's persona as positions

### 5.1 The persona (illustrative)

Each position cites the lines of `style.md` it comes from. "Not stated" means no rule of Shane's sets the attribute, so the default applies.

```markdown
# Persona: Shane (positions form)
An engineer who knows software and data work. Has seen his own messages and the
replies, and none of the files, commands, or output behind them.

## Positions in all writing to Shane
- breadth: 1, at the scope the request asks; 2 when he will act on the result (10, 22, 64)
- support per point: 2; 3 for a result he will rely on, such as tests after a code change (22, 23)
- level: not stated
- background: 3 for anything outside the conversation; 2 for the conversation (3, 12)
- options: 2 (65)
- assumed vocabulary: 2 (3, 8, 24)
- specificity: 3 (7, 17)
- order: 1 (13, 14)
- narrative: 1 (14)
- visual structure: 2 (32)
- sentence completeness: 1 (3, 34, 35)
- sentence length: 3 where one fact causes or explains the next (19)
- reference explicitness: 3 (7, 12, 16, 23, 24)
- connection explicitness: 3 (15, 19)
- surface formality: not stated
- bluntness: 3 (67, 68)
- warmth: 1 (33, 68)
- figurative language: 1 (7, 18, 23)
- certainty marking: 3 (25)
- clarifying questions: 1 for a quick question (64)

## Position changes
- A short answer, TL;DR, recap, or status update lowers breadth and support per point.
  Assumed vocabulary and figurative language stay. (23)
- After a gap of hours since his last message, background is 3. (62)

## Sentences the positions do not cover
- When a sentence is already clear, leave it. (8)
- When you cut words, keep the thing the point is about. (10)
- Give a number or quoted text in the statement, not in an example after it. (14)
- Say what a thing cannot do, then the cause, instead of writing a limitation as a condition. (15)
- For what software does, use the verb for the operation, such as "receives" or "stores",
  not a verb of knowing such as "learns". (17)
- No filler, trailing "-ing" phrases that restate the point, "not just X, but Y",
  forced groups of three, or closing summary. (33)
- No slogans or inflated words, such as "leverage" or "serves as". (34)
- Keep quotation marks on quoted text in a table cell. (35)
- When you change your mind, say so: "I had X. Switching to Y because Z." (67)

## Rules that fit no attribute
- Write a condition with "only if", not "never ... unless", and keep every condition
  the statement needs. (20)
- A list of specifics is complete or marked as examples with "such as". (21)
- No em or en dashes. Straight quotes. No emoji. (29, exact checks)
- Headings in sentence case. Code in code font. Link text says where the link goes. (30)
- Name a document, ticket, or pull request by its title, and link it. (31)
- Describe effort by what a change touches, never in hours or days. (36)
- When following a rule makes a sentence worse, leave the sentence as it reads best. (58)
- Answer numbered questions in the same order and numbering. (63)
- Keep what is decided and what is open visibly separate. (66)
- When he dislikes something you wrote, talk it through before redrafting. (69)
```

### 5.2 Every rule, mapped

"Position" means the positions say everything the rule says. "Position and sentence" means the positions cover part of the rule and a sentence keeps the rest. "No attribute" means the rule stays a sentence. Lines 3 and 10 are paragraphs, which [How to write down what a persona wants from writing](persona-definition.md) did not count among its 33 rules.

| Line | The rule, shortened | Attributes | Result |
|---|---|---|---|
| 3 | Complete sentences, for a colleague who knows the field and has not seen the work | Sentence completeness, assumed vocabulary, background | Position (paragraph) |
| 7 | No figure of speech, vague word, or unstated reference | Figurative language, specificity, reference explicitness | Position |
| 8 | No words that add nothing; leave a clear sentence alone | Breadth, assumed vocabulary | Position and sentence |
| 10 | Each added word is one he will use; keep the point when cutting | Breadth | Position and sentence (paragraph) |
| 12 | Assume he has seen only the messages; say what a source showed | Background, support per point | Position |
| 13 | Answer first | Order | Position |
| 14 | State the point, then an example; number in the statement; no story first | Order, narrative, specificity | Position and sentence |
| 15 | Write a limitation as what the thing cannot do | Connection explicitness | Position and sentence |
| 16 | Say what a label stands for | Reference explicitness | Position |
| 17 | The exact word, real names, verbs for what software does | Specificity | Position and sentence |
| 18 | Literal words, not idioms | Figurative language | Position |
| 19 | Join cause and effect with "so" or "because" | Connection explicitness, sentence length | Position |
| 20 | "Only if", not "never ... unless"; keep every condition | None | No attribute |
| 21 | Complete lists, or "such as" | None | No attribute |
| 22 | The detail he will use; what you ran and what it showed | Breadth, support per point | Position and sentence |
| 23 | A short answer has fewer points at less depth, not easier words | Breadth, support per point, reference explicitness | Position and sentence |
| 24 | Define a term he might not know; one name for one thing | Assumed vocabulary, reference explicitness | Position |
| 25 | Mark claims as checked, sourced, or guessed | Certainty marking | Position |
| 29 | No dashes, straight quotes, no emoji | None (exact checks) | No attribute |
| 30 | Sentence-case headings, code font, link text | None | No attribute |
| 31 | Name a document by its title and link it | None | No attribute |
| 32 | Bold only what he must not miss | Visual structure | Position |
| 33 | No flattery, filler, trailing "-ing", "not just X, but Y", groups of three, closing summary | Warmth (flattery only) | Position and sentence |
| 34 | No slogans or inflated words; no fragments or arrow chains | Sentence completeness | Position and sentence |
| 35 | A table cell follows the sentence rules | Sentence completeness, reference explicitness | Position and sentence |
| 36 | Effort by what a change touches | None | No attribute |
| 58 | Leave a sentence as it reads best when a rule makes it worse | None | No attribute |
| 62 | Re-introduce after a gap of hours | Background | Position and sentence |
| 63 | Numbered answers in the same order | None | No attribute |
| 64 | Answer at the scope asked, without clarifying rounds | Breadth, clarifying questions | Position |
| 65 | What you would do and why, with the tradeoff | Options | Position |
| 66 | Decided and open kept separate | None | No attribute |
| 67 | Push back; say when you change your mind | Bluntness | Position and sentence |
| 68 | When wrong, the correct fact, with no apology or story | Warmth, bluntness, breadth | Position |
| 69 | Talk a disliked draft through before redrafting | None | No attribute |

The 15 before-and-after pairs (lines 42 to 56) are examples, not rules, so they are not counted. A positions form could keep them as examples for the attributes they show, such as the mutex pair for figurative language.

### 5.3 Counts, and the comparison with candidate 3

| Persona | Rules | Position | Position and sentence | No attribute |
|---|---|---|---|---|
| Shane, the 33 rules counted in the persona-definition document | 33 | 12 | 11 | 10 |
| Shane, with the two paragraphs | 35 | 13 | 12 | 10 |
| CEO, candidate 1 | 10 | 5 | 3 | 2 |
| Dana, changes to the CEO | 4 | 2 | 1 | 1 |

Candidate 3 described the person with settings, such as expertise, purpose, and attention, and about 8 of the same 33 rules followed from the settings while about 25 had to be added as sentences. Positions on attributes of the text capture more: 12 fully and 11 in part. The other 21 still need a sentence (reasoning, my own sorting).

The evals expert objects that reference explicitness and connection explicitness depend on the request, because how much a response must name and connect depends on what the person already has from the conversation. Without those two attributes, lines 16 and 15 fit no attribute, lines 7, 19, and 24 become a position plus a sentence, and the 33 rules split 8 positions, 13 positions plus a sentence, and 12 with no attribute.

The CEO and Dana map better because their rules are mostly about how much to say, which terms to define, and whether to explain mechanism, where personas differ. The CEO's numbers, define, no-mechanism, no-preamble, and confidence rules become positions. Ask-first, one-screen, and three-changes become positions plus a sentence or an exact count. The email length and the sign-off fit no attribute. Dana's two vocabulary and level changes become positions, the options table becomes a position plus the columns, and the sign-off fits no attribute.

## 6. What the form loses against the preference list

A positions-only judge, given the positions in section 5.1 and no sentences, would accept these responses, which Shane's rules reject (reasoning, each case checked against the point sentences in section 2):

- **"This is about two days of work."** Specificity at 3 rewards a number. Shane's line 36 rejects effort in time.
- **A sentence that was already clear, expanded with restated context.** Reference explicitness and background at 3 reward more naming and restating. Shane's line 8 and the last pair (line 56) reject it. A position at the explicit end says "more", where Shane's rule says "as much as I need". This is the main cost of turning Shane's rules into positions, because most of his positions are at an end.
- **"The server learns of each event."** The sentence is literal enough for figurative language at 1 and names the actor. Shane's line 17 and the pair at line 51 reject verbs of knowing for software.
- **"The agent never reads the file unless you invoke the skill."** It meets every position. Shane's line 20 rejects it.
- **"The loader checks column names, types, and nulls"**, when the loader also checks encodings. Specificity at 3 rewards it. Shane's line 21 rejects an unmarked partial list.
- **"An agent connected to the app acts only when a person asks it to."** Shane's line 15 rejects a limitation written as a condition, and connection explicitness does not cover that form.
- **A response that ends "In short, the fix works and is ready to ship."** A one-sentence closing summary barely moves breadth. Shane's line 33 rejects it.
- **Answers to numbered questions in a different order, a recommendation presented as decided, or a redraft without discussion.** No attribute measures these (lines 63, 66, 69).
- **A false statement written at every position.** Truth is not a position.

The list also carries what positions cannot: the reason for each rule, such as line 21's point that an agent takes an unmarked list as the full set and follows it that way, which lets a judge apply the rule to cases it does not name, and the exceptions ("A common phrase I understand at once ... is fine", line 18). The point sentences in section 2 can carry an exception, but each one makes the sentence harder to apply.

The judge can also err the other way. Shane's line 58 allows a sentence that breaks a rule when it reads better, and a positions-only judge would count the distance anyway.

## 7. Recommendation, and what would change it

**Recommendation.** Keep the preference list as the persona's definition, and add no positions section. For the few preferences in the list where a response can be wrong in either direction, such as breadth, background, and level, a narrow judge reads the persona and the request and returns a category: too little, about right, or too much. The decided depth verdict already gives "too much detail" or "too little" as its category, so this extends a decided form, keeps the verdict pass or fail, and adds no numeric score.

**Which attributes a rating plus a distance can serve.** A judge can rate a response without the persona, with code computing the distance to the person's position, only where the right amount does not change with the request: assumed vocabulary, surface formality, warmth, bluntness, figurative language, and sentence length. Breadth, support per point, level, background, options, and clarifying questions need a judgment against the persona and the request, because the right amount depends on what was asked. Reference and connection explicitness need the same, because Shane's position on them is "as much as I need", which a rating reads as "more".

**What the category form gives up.** Two variants that are both "too much" look alike, no tolerance (how far off a response can be before the person rejects it) can be learned from categories, each answer holds for one persona only, and a wrong answer cannot be traced to a misread text or a misread persona. Category counts per variant, paired by scenario and compared with a sign test, are enough to show which direction each variant leans (reasoning).

What the sources show:

- **APM.** Its authors state that a judge asked whether a response matched a preference profile rewarded "generic well-written outputs regardless of whether they match the target user". Their support is their own judge scoring a response from a model told to act as if it knew the user above a generic response, with no check against people (read). They rate each attribute as a range between two ends.
- **EVALUESTEER.** Given a user's full profile of values and style, the best models chose the response that user prefers less than 75% of the time (read). The authors kept only items that a model given the relevant preferences alone could answer, so the figure above 99% with only those preferences holds by construction and is not an independent accuracy.
- These two studies justify testing a judge that receives only the relevant preferences. They do not explain the spike's result, because neither tested a judge deciding whether a person would accept a response.
- **Abstract stated priorities predict little; concrete written requests predict more.** A working paper on 29,347 rated responses found that how important a person rated an attribute did not change the weight they gave its measurable form in ratings (mean coefficient 0.09, SE 0.08, p = 0.30), but "participants who asked for shorter answers, even in earlier conversations, gave length less weight in their ratings" (read). LiteraryTaste found that "stated preferences had limited utility in modeling revealed preferences" (read). PRISM found weak correlations between stated preferences and the attributes behind choices (read). A concrete preference such as "answer at the scope I asked" is closer to a written request than to a priority rating (reasoning).
- **Judges and people agree only moderately on these attributes.** Three runs of the same judge on one benchmark agreed at a Krippendorff's alpha of 0.265 for one model and 0.563 for the most consistent (read). After post-processing, HelpSteer2's annotators agreed at a weighted kappa of 0.548 on verbosity and 0.427 on complexity, against 0.791 on helpfulness (read).

**The test.** Before any test, ask Shane, on four short responses, whether breadth and background are too little, about right, or too much, and whether he would accept each response as written. His answers show whether his preferences are two-sided at all and set the "about right" texts. Then run the smallest test, 108 judge calls with no reviews: write three base responses each for breadth and for assumed vocabulary, rewrite each to too little, about right, and too much, and judge every text under the CEO and Dana personas, three runs each. The judge passes if most answers match the category each text was written to, its vocabulary answer flips between the CEO and Dana, and its three runs agree.

**What would change my mind.**

- Toward ratings with positions: ratings made without the persona move with their attribute and nothing else, and the distance from a stated position predicts rejections the list does not.
- Toward no category answers: the judge's categories do not match the constructed ones, or Shane's own answers are almost always "about right" or only ever one direction.

## Earlier statements I would change

- In [Personas, individual overrides, and how verdicts are formed](personas-and-verdicts.md), section 1.3 says: "I recommend treating them as targets on the depth scale and the exactness-of-words scale, set by the dimensions, rather than as dimensions (inference)." I would change it to: technicality is two attributes of the text, assumed vocabulary and specificity, and depth is three, breadth, support per point, and level. A persona states a position on each, and the person's expertise and purpose inform the position but do not set it.
- In [How to write down what a persona wants from writing](persona-definition.md), the count "About 10 of the 33 rules ... fit none of the six dimensions" stands. The set differs from the set that fits no attribute here, as section 1.3 lists, so the two counts should not be read as the same 10 rules.

## What I could not establish

- **A validated instrument for how a person wants text written to them.** I found instruments for how a person communicates (the CSI, Norton), thinks (the Sussex questionnaire), or seeks information under threat (monitoring and blunting), and none for the attributes in section 2.
- **Whether a model judge can place responses on these attributes consistently.** Only verbosity and complexity have published agreement figures, and those are for people.
- **Whether distance from a stated position predicts acceptance.** No source tested it.
- **Whether a judge can separate breadth from support per point.** HelpSteer2 merges them, and only Shane's line 23 separates them.
- **Whether formality and warmth move together.** No source I read reports their correlation.
- **The full texts** of the CSI article, Norton's article, the learning styles review, Biber's 1988 book, and the 2011 Coh-Metrix article. I read their abstracts or secondary sources, so the domains and findings I cite from them rest on those.

## Method

- Three research agents searched the web with generic queries, fetched sources, and saved their text in a temporary folder outside the repository. I searched the saved text for every quotation and figure cited here and found each as quoted.
- The mapping of rules to attributes in section 5.2 and the counts in section 5.3 are my own sorting of `style.md` at `63dc4d4` and the candidate 1 personas.
- I deleted the temporary folder after writing this file. No other file in the repository changed, and nothing was committed.

## Sources

"Read" means the source's text was saved and I re-found what is cited. "Abstract" means only the abstract, a record, or a secondary summary was read.

**Inputs from this repository and Shane's skills**

| Source | What this document uses | Status |
|---|---|---|
| [`global/style.md` at `63dc4d4`](https://github.com/shane-kercheval/skills/blob/63dc4d4/global/style.md), Shane's `skills` repository | Shane's rules, by line | Read |
| [How to write down what a persona wants from writing](persona-definition.md) | The CEO and Dana personas; candidate 3's count; the 18F quotation | Read |
| [Personas, individual overrides, and how verdicts are formed](personas-and-verdicts.md) | Section 1.3, the statement to change | Read |

**Properties of text**

| Source | What this document uses | Status |
|---|---|---|
| [Biber 1995, on computational and statistical methods in register analysis](https://jan.ucc.nau.edu/~biber/Biber/Biber%20(1995).pdf) and [Biber 1993, register-diversified corpora](https://jan.ucc.nau.edu/biber/Biber/Biber%201993b.PDF) | Dimension names | Read |
| [Bamberg course page, Dimensions of English](https://www.uni-bamberg.de/fileadmin/eng-ling/fs/Chapter_21/23DimensionsofEnglish.html) | Summary of Biber's dimensions | Read |
| [Graesser, McNamara, and Kulikowich 2011, Coh-Metrix](https://eric.ed.gov/?id=EJ930947) | The five components | Abstract |
| [Coh-Metrix 3.0 indices documentation (archived)](http://web.archive.org/web/20210419210133/http://cohmetrix.memphis.edu/cohmetrixhome/documentation_indices.html) | Definitions of deep and referential cohesion | Read |
| [Heylighen and Dewaele 1999, Formality of language](http://pespmc1.vub.ac.be/Papers/Formality.pdf) | Deep and surface formality | Read |
| [Pavlick and Tetreault 2016, formality in online communication](https://aclanthology.org/Q16-1005) | Formality and politeness, ρ = 0.14 | Read |
| [Danescu-Niculescu-Mizil and colleagues 2013, politeness](https://aclanthology.org/P13-1025) | Politeness as a measured attribute | Read |
| [Chhaya and colleagues 2018, tone in emails](https://aclanthology.org/W18-1111) | Formality and politeness, -0.129 | Read |
| [Srinivasan and Choi, TyDiP](https://arxiv.org/abs/2211.16496) | "cannot be used interchangeably" | Read |
| [Lahiri, SQUINKY](https://arxiv.org/abs/1506.02306) | Agreement on formality, informativeness, implicature | Read |
| [Kang and Hovy, xSLUE](https://arxiv.org/abs/1911.03663) | Style groups | Read |
| [Patel and colleagues, LISA](https://arxiv.org/abs/2305.12696) | 768 style attributes | Read |
| [Trope and Liberman 2010, construal level theory](https://pmc.ncbi.nlm.nih.gov/articles/PMC3152826/) | High and low levels of construal | Read |
| [Grice 1975, Logic and conversation](https://www.illc.uva.nl/inquisitivesemantics/assets/files/papers/Grice1975.pdf) | Quantity and quality, pp. 45 and 46 | Read |

**Attributes of AI responses**

| Source | What this document uses | Status |
|---|---|---|
| [HelpSteer2](https://arxiv.org/abs/2406.08673) | Point descriptions; verbosity relative to the request; agreement | Read |
| [Janus, aligning to thousands of preferences](https://arxiv.org/abs/2405.17977) | Dimensions and subdimensions | Read |
| [Personalized Soups](https://arxiv.org/abs/2310.11564) | Three preference pairs | Read |
| [EVALUESTEER](https://arxiv.org/abs/2510.06370) | Four style families; under 75% with the full profile, and over 99% with only the relevant preferences by construction | Read |
| [APM, arbitrary preference mappings](https://arxiv.org/abs/2605.21063) | Ten response principles; the judge's quality bias | Read |
| [PrefDisco](https://arxiv.org/abs/2510.00177) | Value and weight per attribute; active subsets | Read |
| [PRISM](https://arxiv.org/abs/2404.16019) | Weak correlation of stated preferences with choices | Read |
| [Bhattacharjee and colleagues, communication preferences of information workers](https://arxiv.org/abs/2410.20468) | Five slider traits; differences by application | Read |
| [OpenAI, Characteristics in ChatGPT](https://help.openai.com/en/articles/20001038-characteristics-in-chatgpt) | Warmth, enthusiasm, headers and lists, emoji | Read |
| [OpenAI, Customizing your ChatGPT personality](https://help.openai.com/en/articles/11899719-customizing-your-chatgpt-personality) | Personality not applied to email drafts | Read |
| [Anthropic, Configuring and using styles (archived 2025-09-16)](https://web.archive.org/web/20250916152550id_/https://support.anthropic.com/en/articles/10181068-configuring-and-using-styles) | Preset styles; styles from writing samples | Read |
| [Li and colleagues, grading scale and LLM judges](https://arxiv.org/abs/2601.03444) | 0 to 5 gives the closest agreement | Read |
| [Haldar and Hockenmaier, Rating Roulette](https://arxiv.org/abs/2510.27106) | Judges' low agreement with themselves | Read |
| [Abstract priorities, concrete rewards (working paper)](https://arxiv.org/abs/2610.30763) | Stated priorities against rewarded features; length requests | Read |
| [LiteraryTaste](https://arxiv.org/abs/2511.09310) | Stated preferences of limited use | Read |

**Instruments that measure a person**

| Source | What this document uses | Status |
|---|---|---|
| [de Vries and colleagues 2013, Communication Styles Inventory](https://doi.org/10.1177/0093650211413571) | Six domains | Abstract |
| [Norton 1978, communicator style](https://doi.org/10.1111/j.1468-2958.1978.tb00600.x) | Style variables | Abstract |
| [Meyer 2014, Navigating the cultural minefield (HBR)](https://hbr.org/2014/05/navigating-the-cultural-minefield), read in a [copy on a university course reading list](https://classdat.appstate.edu/COB/MGT/ShinnarRS/ANGERS/Readings/Reading%20%232%20Navigating%20cultural%20minefield.pdf) | Eight scales; communicating separate from evaluating | Read |
| [Mealor and colleagues 2016, Sussex Cognitive Styles Questionnaire](https://pmc.ncbi.nlm.nih.gov/articles/PMC4871558/) | Six subscales | Read |
| [Miller 1987, monitoring and blunting](https://pubmed.ncbi.nlm.nih.gov/3559895/) | The scale and its validation | Abstract |
| [Miller and Mangan 1983, information and coping style](https://pubmed.ncbi.nlm.nih.gov/6886967/) | Matched information and arousal in 40 patients | Abstract |
| [Messages tailored to monitoring and blunting, 2009](https://pmc.ncbi.nlm.nih.gov/articles/PMC2807207/) | Effect at 2 months, not at 4 | Read |
| [Review of monitoring and cancer threats, 2014](https://pmc.ncbi.nlm.nih.gov/articles/PMC4136970/) | Tailoring by coping style | Read |
| [Review of measures of patient information needs](https://pmc.ncbi.nlm.nih.gov/articles/PMC6354974/) | 21 measures, mostly "intermediate" quality | Read |
| [Pashler and colleagues 2008, learning styles](https://pubmed.ncbi.nlm.nih.gov/26162104/) | "virtually no evidence" for matching | Abstract |
