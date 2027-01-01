# Tenor: decisions

This file records each decision made about Tenor and the reason for it, so that a person who later asks "why does Tenor work this way?" finds the answer and the example that was used at the time. Shane, the project's owner, asked for it on 2026-12-06: "We should document this somewhere so that my future self, or somebody, asks in the future why we don't include the skill, we can explain it like this and use this example."

**How the file is kept.**

- The file has five sections. "Decided" holds what Shane has agreed to. "Settled by the orchestrator" holds technical decisions the orchestrator made, which Shane can overrule. Each entry says whether and when he was told. "Proposed, not yet agreed" holds recommendations he has not answered. An entry moves to "Decided" only when he agrees to it. "Open, not decided" lists the points that the decisions have left open, with the date on which they were open. A point there can carry a recommendation or a draft that has not been put to Shane. "Withdrawn" holds entries that were decided or settled and no longer apply.
- Each section lists its entries newest first. Entries with the same date are not ordered by time of day.
- When a later decision changes what an entry says, the entry is rewritten to state the decision as it now stands, and a line headed "Changed" gives the date and what the entry said before. An entry that is withdrawn moves to "Withdrawn", with the date, who withdrew it, and the reason.
- Each entry gives the date, who decided, the reason, and an example where one exists. Shane's words are in quotation marks. Where no reason from him was recorded, the entry says so and says whose reason it gives.

**Who is named.** Shane decides. The orchestrator is the agent that directs the work on Tenor for him. The evals expert and the personas expert are two agents he consults, described in the entry on sounding boards.

**Terms.**

- **Agent under test:** the AI agent whose writing Tenor grades.
- **Skill:** a file of instructions that an agent loads for one kind of task, such as writing a pull request description.
- **Eval:** one writing task that Tenor gives an agent, such as "write a pull request description for this change".
- **Response:** what the agent wrote for one eval.
- **Persona:** a description of a kind of person, such as a CEO, or of one person, such as Shane, and of what they want from writing.
- **Preference:** one sentence that says one thing a persona wants, such as "use the exact word".
- **Dimension:** one property of a text on which a response sits in one of a few named categories, such as breadth (how many points the response makes, compared with what the request asked) or warmth. Tenor's list has 22, and [Dimensions of a response](dimensions.md) defines each one. The two research documents that the list comes from call a dimension an "attribute".
- **Category:** one of the 3 or 5 named places on a dimension where a response can sit, such as "What was asked" on breadth.
- **Position:** the category on a dimension that a persona wants. Whether a position can name another category for a kind of writing or for a condition, and whether it can name more than one neighboring category, are in the section "Open, not decided".
- **Finding:** one result that a judge call returns about a response before the overall judge decides: a category on a dimension, an answer on a preference, or a conflict.
- **The six earlier dimensions:** the six aspects of writing in Shane's original brief, each of which had its own judge until 2026-12-08: exactness of words, directness, padding, what is left to the person, depth, and how claims are marked. An entry last written before 2026-12-08 says "dimension" for one of these six. An entry written or changed since then says "the six earlier dimensions".
- **Judge:** a model that reads a response and returns its judgment of it: a verdict, a category on each dimension, or an answer on each preference.
- **Verdict:** a judge's result for one response: pass or fail, with the evidence for it.
- **Review:** a person's own pass or fail on a response, with any comments they add.
- **Variant:** one version of the instructions under test, with the model and the settings it runs on. A comparison sets two or more variants side by side.
- **Request:** what the recipients of a response already have: what the person asked, the earlier conversation, and attachments. For text written in a person's name, it includes what the recipients already have, such as the commit titles and the diff that a pull request description describes.
- **Material:** what only the writer had, such as files the writer read or command output. Entries dated before 2026-12-08 say "material" for the request and the material together.
- **The stand-in:** the agent that reviewed the 18 responses of the spike in Shane's place on 2026-12-07. A count of agreement with the stand-in is not a count of agreement with Shane.
- **The second run:** a second trial of the design by agents, which Shane started on 2026-12-08 and which finished that day. The first was the spike of 2026-12-07.
- **MVP and V1:** the first two releases. The MVP runs on Shane's laptop for his own use. V1 is the same system offered as a hosted service.

## Decided

### A statement that the request or the material shows false fails the response

- **Date:** 2026-12-12
- **Decided by:** Shane
- **His answer:** asked "Should a statement the material shows false fail the response?", he answered "yes, i thought we had a specific judge for that?". The judge he means is the conflict check.
- **What it means:** code fails a response when the conflict check finds a statement in it that the request or the material shows false. A wrong detail in an aside, such as a wrong test name, fails the response too.
- **The condition he did not take:** the orchestrator had recommended failing a response only for a false statement that the recipients rely on. He answered without that condition. The orchestrator accepts the decision without it, because code can then apply it from the conflict check's findings with no judgment call, and it told him so on 2026-12-12.
- **The request:** his question named only the material. The conflict check also lists statements that the request shows false, and the orchestrator records the decision for both.
- **Not stated:** whether anything checks a finding before code fails the response. The draft written rules let the overall judge reject a conflict whose own quotes show it wrong.
- **Still open:** what a statement presented as certain where the matter is left open does to a response, in the section "Open, not decided".

### The second run starts at full size: the four judge calls three times each on 36 texts, and the call that categorizes on 54 controlled texts

- **Date:** 2026-12-08
- **Decided by:** Shane
- **Reason:** Shane: "Run now, ignore claude usage, i can reset if it runs out". Before that message the orchestrator had offered a smaller run, to save usage of the Claude subscription.
- **What the second run is:** a second trial of the design by agents, after the spike that the entry "Before anything is built, a spike runs the design end to end with realistic files, and agents act as the judges" describes. This entry records the run as planned. The run finished on 2026-12-08, and the entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", records what it showed.
- **What it runs:**
  - **The four judge calls, three times each, on 36 texts.** The calls are the ones Shane decided on 2026-12-08: the call that categorizes a response on all 22 dimensions without the persona, the call that checks preferences, the conflict check, and the overall judge. The texts are the spike's 18 responses, 12 copies that each have one planted fault of style, and 6 copies that each have one planted false statement.
  - **The call that categorizes, on 54 made-up controlled texts.** There are 4 requests, each with a base reply, and 50 variants. Each variant changes one dimension of its base, except 8 that change surface formality and bluntness together. They test whether the category of the changed dimension moves and the categories of the other dimensions stay.
  - **A comparison arm.** It sends the same prompt for categorizing with one dimension per call, on the controlled texts. It tests the two experts' objection to one call for all dimensions, which is among the risks in the entry "One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position". If the one call fails and the calls for one dimension do better, the objection is supported. If both do equally, it is not.
- **How the results are read:** what counts as pass, fail, and unclear for each question was written before any call ran.
- **Size and models:** about 1,180 judge calls as planned, and 1,179 as run. The judge model is Claude Opus 5.5. A different model, Claude Fable 5.2, writes the controlled texts.
- **What it cannot show:** Shane has reviewed no response, so the run cannot show agreement with him. Every count of agreement with a reviewer in it is agreement with the stand-in.
- **What waited on it:** two points in the section "Open, not decided", on whether a preference carries a kind of writing and on the written rules the overall judge decides by. Each now says what the run showed.
- **Two things in it that Shane has not decided:** the run picked each position by a kind of writing that was chosen for the eval, and it used a persona that keeps every rule of his writing rules as a preference. Both are points in the section "Open, not decided".
- **Changed:** 2026-12-08. As first recorded that day, the entry said that it held no results. The run finished the same day.

### For one response Tenor shows four things: alignment with the persona's positions, the preferences followed, the conflicts, and the pass or fail

- **Date:** 2026-12-08
- **Decided by:** Shane, on the orchestrator's proposal
- **His answer:** "Proceed".
- **What he asked for:** Shane, the same day, on what the results have to do: "We have alignment/distance between dimensions of persona and response. Not sure there is pass fail for this. We have the degree to which preferences are followed.. more of a score than a pass/fail but could come up with threshold. Then we have conflict detection, which is a pass/fail but not sure how all of this roles up to the eval result (response) itself and/or aggregrated across results. ideally we would have some sort of flag for results that should be reviewed or are 'not good' and we need a way to say 'these responses from agent X are better/worse than agent Y' perhaps from the perspective of a specific persona."
- **What Tenor shows for one response:**
  - **Alignment.** For each dimension the persona has a position on, whether the response's category matches the position. For a mismatch, how many categories away the response is, and in which direction.
  - **Preferences.** How many of the preferences that apply were followed, with the quoted sentence for each one that was not.
  - **Conflicts.** Each statement that conflicts with the information the judge was given.
  - **Pass or fail.** The overall judge's, and the person's if the person reviewed the response, each labeled.
- **Where the distance comes from:** Tenor computes it from the order of the categories. No judge returns a number, as the entry "A judge returns a category on each dimension, with no pass or fail for a dimension and no numeric score" records.
- **Where the one pass or fail comes from:** the overall judge, as the entry "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question" records. Alignment, preferences, and conflicts are shown as what the three other judge calls found.
- **Two cases the orchestrator settled after the second run:** where the judge answers "not applicable" on a dimension that the persona has a position on, Tenor records no comparison and shows it apart from matches and mismatches. No rule fails a response for how far its category is from the persona's position, so alignment is shown beside the pass or fail and does not decide it. The entries are "A dimension that the judge says does not apply is recorded as no comparison with the persona's position, and is reported apart from matches and mismatches" and "No rule fails a response for how far its category is from the persona's position, and alignment is shown beside the pass or fail", under "Settled by the orchestrator".
- **A persona with no position on a dimension:** the words "the persona has a position on" allow it. Shane's persona, [`docs/examples/persona-shane.md`](examples/persona-shane.md), has no position on level, surface formality, or humor, because no rule of his speaks to them. The entry "A persona has two parts: a position on each dimension, and preferences in sentences with their examples" does not say whether a persona needs a position on every dimension. A position whose tag does not match the eval is also left out, as the entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval" records.
- **Example:** for one reply graded for Shane's persona, Tenor shows four things. On breadth the reply is two categories from his position, on the side of more points. It follows 9 of the 11 preferences that apply, and Tenor quotes the sentence for each of the other two. It has no conflict. The overall judge fails it and Shane passes it, and each is labeled (illustrative).

### For one variant Tenor reports the pass rate and three measures that explain it, and a comparison of two variants sets them side by side with a count by eval

- **Date:** 2026-12-08
- **Decided by:** Shane, on the orchestrator's proposal
- **His answer:** "Proceed".
- **Reason:** Shane, the same day: "we need a way to say 'these responses from agent X are better/worse than agent Y' perhaps from the perspective of a specific persona." His full words are in the entry "For one response Tenor shows four things: alignment with the persona's positions, the preferences followed, the conflicts, and the pass or fail". He and the proposal say "agent" for what this file calls a variant.
- **For one variant on a set of evals, for one persona, Tenor reports four measures:**
  - The pass rate, with the judges' and the person's shown separately.
  - For each dimension, the share of responses that match the persona's position.
  - For each preference, how often it was not followed.
  - The share of responses with a conflict.
- **For two variants compared for one persona on the same evals, Tenor reports:**
  - Those four measures side by side.
  - A count by eval: how many evals each variant passed where the other failed, how many both passed, and how many both failed.
- **How to read it:** the pass rate says which variant is better for the persona, and the other three measures say why.
- **How it sits with the entry on labeling:** the entry "Every pass or fail and every number Tenor shows says whether it is a person's or a judge's, and a comparison shows both and highlights the person's result where the person has reviews for both variants" still holds. Each pass rate says whether it is the judges' or the person's, the two are never combined, and the person's is highlighted where the person has reviews for both variants.
- **How the share of responses that match a position is counted, settled by the orchestrator after the second run:** a response on which the judge answers "not applicable" for the dimension is no comparison, and a response whose category has low confidence is in a third group. Neither counts as a match or as a mismatch. The entries are "A dimension that the judge says does not apply is recorded as no comparison with the persona's position, and is reported apart from matches and mismatches" and "Low confidence does not flag a response for review, does not count toward a rule that fails a response, and is its own group in the share of responses that match a position", under "Settled by the orchestrator".
- **Not stated in the proposal:**
  - Whose pass or fail the count by eval counts: the judges', the person's, or each.
  - How an eval counts as passed when a variant has three responses to it, which is the default in the entry "Each eval is run three times per version of the instructions by default, and the number is a setting on each run".
- **Example:** two variants each have one response to each of 40 evals. The judges pass 28 of variant A's responses and 32 of variant B's, so their pass rates are 70% and 80%. By eval, B passed 7 where A failed, A passed 3 where B failed, both passed 25, and both failed 5. On breadth, 60% of A's responses and 85% of B's match Shane's position, which says where part of the difference comes from (illustrative).

### A response is flagged for review when the overall judge fails it, when it has a conflict, or when any answer has low confidence

- **Date:** 2026-12-08
- **Decided by:** Shane, on the orchestrator's proposal
- **His answer:** "Proceed".
- **Reason:** Shane, the same day: "ideally we would have some sort of flag for results that should be reviewed or are 'not good'". On 2026-12-07 he had said: "I need to be able to look at individual evals that 'fail' or at least can be flagged somehow either for review."
- **What flags a response:** any one of three things.
  - The overall judge fails it.
  - The conflict check lists a conflict in it.
  - Any answer from a judge has low confidence.
- **What the orchestrator changed after the second run, which Shane has not answered:** on 2026-12-08 the orchestrator settled that low confidence does not flag a response, because every one of the 18 responses in the second run had an answer with low confidence. The other two conditions stay. The entry "Low confidence does not flag a response for review, does not count toward a rule that fails a response, and is its own group in the share of responses that match a position", under "Settled by the orchestrator", records it. Shane approved the three conditions above, and he can overrule the change. This entry keeps the title he approved until he answers. Under the change, the reply in the example below is not flagged.
- **Which answers have a confidence:** as the entries stand, only a category on a dimension, which comes with a confidence of low or high under the entry "For each dimension the judge returns a category or says the dimension does not apply, and a category comes with a confidence of low or high". The entries on the preferences and on conflicts give those answers no confidence.
- **Flagged responses are not a random sample:** the entry "Every pass or fail and every number Tenor shows says whether it is a person's or a judge's, and a comparison shows both and highlights the person's result where the person has reviews for both variants" leaves to the technical design whether a person's pass rate counts only reviews made blind on responses that Tenor picked at random.
- **Example:** the overall judge passes a reply, and the reply is still flagged, because the judge that categorizes gave its category on level with low confidence (illustrative).

### A person can mark a single finding as wrong, so that Tenor measures each of the three judge calls against the person

- **Date:** 2026-12-08
- **Decided by:** Shane, on the orchestrator's proposal
- **His answer:** "Proceed". His words the same day on a person's review: "And human to be able to annotation, etc."
- **What stays as it was:** agreement between a person and the judges is counted on the responses the person reviewed, as how often the person's pass or fail matches the overall judge's. The entries "Every response gets judge verdicts, a person's review overrides the judge where both exist, and every comparison follows that one rule" and "A judge's agreement with a person is counted from the verdict the judge gave before the persona was changed because of that review" describe it.
- **What is added:** a person can mark a single finding as wrong, such as "this is not a conflict". A finding is a category on a dimension, an answer on a preference, or a conflict.
- **Reason:** it is the orchestrator's. With these marks, Tenor can measure each of the three judge calls against the person.
- **What a person reviews, taken together:** the pass or fail on the question the overall judge answers, any number of comments, and marks on single findings. The entries are "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question" and "A review is a pass or fail plus any number of comments, on the whole response and on individual dimensions".
- **Not stated:** whether a person still gives a pass or fail or a comment on one dimension. The entries "A review is a pass or fail plus any number of comments, on the whole response and on individual dimensions" and "Only the pass or fail on the whole response is required in a review, and Tenor asks for at least one comment on a fail" describe that for the six earlier dimensions.
- **Example:** Shane reviews a reply in which the conflict check lists one conflict. He marks it "this is not a conflict", because the reply states a result of a tool call that the judge was not given. Tenor counts one finding of the conflict check that the person marked wrong (illustrative).

### The overall judge's examples of pass and fail are built up over time, mostly from responses where a person and the judge disagreed

- **Date:** 2026-12-08
- **Decided by:** Shane
- **Reason:** Shane: "We will continually build up examples of pass/fail especially from disagreements between human and AI".
- **What it means:** the overall judge is given examples of responses that pass and of responses that fail. Examples are added over time, and most come from responses on which a person's pass or fail differed from the overall judge's.
- **The risk it answers:** the orchestrator had named the risk that the overall judge still passes almost every response. In the spike it passed 17 of the 18 responses, and the stand-in, the agent that reviewed in Shane's place, failed 12.
- **How it sits with another entry:** the entry "A judge's agreement with a person is counted from the verdict the judge gave before the persona was changed because of that review", under "Settled by the orchestrator", was written before this decision. It covers a change to the persona, and it does not mention an example added for a judge.
- **Example:** the overall judge passes a reply and Shane fails it. The reply, his fail, and his comment become an example of a fail for the overall judge (illustrative).

### The judges answer three questions: how aligned a response is with the persona, whether it follows the preferences, and whether it conflicts with the material

- **Date:** 2026-12-08
- **Decided by:** Shane
- **Reason:** Shane named the three questions: "how aligned are responses with persona", "do responses follow specific instructions", "do responses contain conflicting information with direct information given to the judge." No further reason from him was recorded.
- **How it came up:** after the spike, Shane proposed describing a persona by where it sits on a set of dimensions of a text, with a judge placing each response on the same dimensions. His examples of a dimension were verbosity, degree of technicality, and level of view. The two experts researched the proposal. The personas expert wrote [Describing a persona as positions on attributes of style](research/style-scales.md), the evals expert wrote [Judging a response on attributes of style](research/judging-on-scales.md), and each challenged the other's document. According to the orchestrator, a third agent on a different model then checked seven of their figures against the sources: five held, and two were corrected in the documents. Both documents say "attribute" for what this file calls a dimension.
- **The three questions, and the entries that record how each is answered:**
  - **How aligned a response is with the persona.** One judge call puts the response in a category on every dimension, and Tenor compares each category with the persona's position. The entries are "One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position" and "For each dimension the judge returns a category or says the dimension does not apply, and a category comes with a confidence of low or high".
  - **Whether a response follows the persona's preferences.** His "specific instructions" are the preferences. The same day he set alignment with a persona against "following indidividual preferences", in the words that the entry "A persona has two parts: a position on each dimension, and preferences in sentences with their examples" quotes. The entry is "One judge call checks all the preferences of a persona that apply to an eval, and answers followed, not followed, or does not apply for each".
  - **Whether a response conflicts with what the judge was given.** The entry is "A judge checks a response for statements that conflict with the request or the material, and missing evidence is never a conflict". This entry's title says "the material" for the request and the material together, which the entry "Each eval separates the request, which the recipients already have, from the material, which only the writer had" has since separated.
- **What the three replace:** the judges of the six earlier dimensions, as the entry "The six earlier dimensions and their six judges are replaced by the 22 dimensions and the one judge call that categorizes", under "Settled by the orchestrator", records.
- **What Tenor makes of the three answers:** a fourth judge call, the overall judge, decides a pass or fail from them, as the entry "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question" records. The entries "For one response Tenor shows four things: alignment with the persona's positions, the preferences followed, the conflicts, and the pass or fail" and "For one variant Tenor reports the pass rate and three measures that explain it, and a comparison of two variants sets them side by side with a count by eval" record what Tenor shows for one response and for a set of responses.
- **Changed:** 2026-12-08. The entry had said that what Tenor makes of the three answers was not decided, including whether Tenor still gives each response one pass or fail from the judges. Shane decided both later that day.

### A persona has two parts: a position on each dimension, and preferences in sentences with their examples

- **Date:** 2026-12-08
- **Decided by:** Shane
- **Reason:** Shane: "ultimately... these dimensions are about how aligned responses are in general with a persona. They are not about following indidividual preferences. I still feel strongly we should have both." On whether a position replaces the preferences it covers: "Not sure the position completely replaces it, examples and further clarifications are still useful".
- **What it means:**
  - A position is the category that the person wants on one dimension. Whether it can differ by kind of writing or by a condition, and whether it can name more than one neighboring category, are two points in the section "Open, not decided".
  - A preference is a sentence that says one thing the person wants, with its examples, as before.
  - A position never removes a preference or an example. Where a position and a preference cover the same thing, the persona keeps both.
- **Where the research agrees:** both research documents say that a persona cannot be positions alone. The personas expert sorted the 33 rules in [`global/style.md`](https://github.com/shane-kercheval/skills/blob/63dc4d4/global/style.md) in Shane's `skills` repository at commit `63dc4d4`: 12 become positions, 11 become a position plus a sentence, and 10 fit no dimension. A judge given only the positions would accept a response that gives effort as "about two days of work", which one of his rules rejects.
- **Where the decision goes further than the research:** neither document recommends a position on every dimension.
  - The personas expert recommends: "Keep the preference list as the persona's definition, and add no positions section."
  - The evals expert recommends positions on a few dimensions only, and only after a test.
  - Their shared reason, in the personas expert's words: "Nothing yet shows that a judge returns these categories reliably, or that they predict what Shane accepts."
- **A cost the research names:** most of Shane's positions would sit at the far end of a dimension, such as naming everything a sentence refers to. The personas expert's point is that a position at that end says "more", where Shane's rule says "as much as I need".
- **Example:** in the personas expert's draft of Shane's persona as positions, his position on order is that the conclusion comes first, which is taken from his rule "Answer first". His preference `number-in-statement` stays beside it as a sentence with its example, because no category of order says that a number belongs in the statement and not in an example after it (illustrative).
- **A persona in this form:** [`docs/examples/persona-shane.md`](examples/persona-shane.md), written on 2026-12-08, has a position on 19 of the 22 dimensions and 67 preferences. The earlier draft, [`docs/examples/persona-shane-draft.md`](examples/persona-shane-draft.md), has 13 preferences and no positions. The entry "A persona starts with a short list of preferences the person is very confident in, and the rest comes from reviews" says how the new file differs from what that entry decides.
- **What the second run showed about the positions:** nine of the positions in that file were matched by few responses or none. The personas expert, who derived the positions from his rules and wrote the definitions, attributes seven of the nine to its own positions and definitions. The entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", has the counts. Three points in the section "Open, not decided" follow from it: whether a position can name more than one neighboring category, how Shane sets his positions, and seven changes to them.

### A persona's preferences sit under dimensions, with a group for the preferences that fit none

- **Date:** 2026-12-08
- **Decided by:** Shane
- **Reason:** Shane: "I feel like most (or perhaps all but it's ok to have a misc category or something) of the preferences should fit under particular dimensions."
- **What it means:**
  - In a persona, each preference is listed under the dimension it is about, beside the persona's position on that dimension.
  - A preference that touches several dimensions is split, with one part under each.
  - The preferences that fit no dimension go in one group of their own.
- **Example:** in Shane's persona, [`docs/examples/persona-shane.md`](examples/persona-shane.md):
  - `answer-first` is under order.
  - His rule on a phrase that makes him guess names a figure of speech, a vague word, and a reference to something never stated. It is split into `no-figure-of-speech` under figurative language, `no-vague-word` under specificity, and `no-unstated-reference` under reference explicitness.
  - 13 preferences fit no dimension and are in the group, such as `no-dashes` and `effort`, his rule to describe effort by what a change touches.
- **How it came up:** on 2026-12-07 Shane asked where the dimensions are defined: "how is the judging scoring on the different scales (exactness of words, etc) that aren't defined in the persona? Where are they defined? I assume they would be defined in the persona?" He says "scales" for what this file calls dimensions, and he was asking about the six earlier dimensions. The orchestrator answered with a proposal that each preference name its dimension.
- **What still stands from that proposal:** both experts said that `no-dashes` is an exact check with no model, and the evals expert said that a preference needs a field that holds its exact check. Both points are for the technical design.
- **Sections for kinds of writing:** the entry "The persona file has preferences that hold for all writing, then a section for each kind of writing" groups preferences by kind of writing. Shane's persona of 2026-12-08 has no such sections, and in it a kind of writing changes a position. Whether that stands, and whether a preference also carries a kind of writing, are two points in the section "Open, not decided".
- **Changed:** 2026-12-08. This entry was under "Proposed, not yet agreed", with the title "Each preference names the dimension it belongs to, the meaning of a dimension is defined once for all personas, and a dimension is judged for a persona only where the persona has a preference on it". It was about the six earlier dimensions. Its first part is decided in the form above. Its second part is decided in the entry "Tenor stores a definition of each dimension, with 3 or 5 categories and one or more examples of text for each category". Its third part no longer applies, because one judge call categorizes a response on every dimension whatever the persona holds. It had also recorded the two experts' positions on which of the six earlier dimensions to judge.

### Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval

- **Date:** 2026-12-08
- **Decided by:** Shane. He proposed the tags, and he agreed to what the orchestrator added.
- **Reason:** Shane: "My inclination is to say that reading and writing preferences may be different. But A, I don't know. And B, maybe that's where these specific text preferences come in per dimension. Some will be applicable to reading (human reading/consuming agent text) and some to writing (i.e. agent writing on behalf of human). If you agree, i think we should categorize them (reading/writing/both) or something like that so that perhaps judges can better use the preferences?" His "reading" is text written to the person, and his "writing" is text that an agent writes in the person's name.
- **What the orchestrator added:** it agreed, and answered: "Each eval says which kind its task is, so Tenor uses only the positions and preferences that apply." It also recommended that the dimensions and their definitions be the same for both kinds of text. Shane replied: "Agree with your recommendations."
- **What it means:**
  - Each position and each preference in a persona carries one of three tags: it applies to text written to the person, to text written in the person's name, or to both.
  - The dimensions and their definitions are the same for both kinds of text.
  - Each eval says which of the two kinds its task is.
  - The judge that checks preferences is given only the positions and preferences whose tag matches the eval's kind of text, or is "both".
  - Tenor compares a response's categories only with the positions whose tag matches the eval's kind of text, or is "both".
- **Where the need comes from:** Shane said on 2026-12-07 that the personas described what a person wants from text they receive, and not what they want from text an agent drafts for them to send. His words are in the entry "The preferences for all writing are written about the recipient of the text, a persona has one more section for text sent in the person's name, and an eval of such text says who the recipient is", under "Proposed, not yet agreed".
- **What the research says:** the personas expert's document says the same dimensions apply to both kinds of text (its section on [text written to the person and text in the person's name](research/style-scales.md#4-text-written-to-the-person-and-text-in-the-persons-name)). It differs from this decision on whose positions apply to text in a person's name. In its reasoning, the recipient's persona sets how much the text says, how technical it is, and how it is structured, and the author's persona sets the tone.
- **Example:** in Shane's persona, a position on warmth is tagged for both kinds, and a preference about what a pull request description may promise is tagged for text written in his name. An eval that asks for a pull request description says that its task is text written in the person's name. For that eval, the judge that checks preferences is given both of these, and it is given no preference that is tagged only for text written to him (illustrative).
- **A tag that the second run put in question:** in Shane's persona file, his position on certainty marking and the preference `mark-claims` are tagged for both kinds of text. In the second run none of the 9 pull request descriptions matched that position. The personas expert, who chose the tag, now reads his rule as being about text written to him, and proposes that tag for both. The proposal is among the seven changes to his positions in the section "Open, not decided".
- **How it sits with two other entries:**
  - The entry "A judge that reads a persona gets every position and preference whose tag applies to the eval, and Tenor does not pick them by kind of writing or with a list stored per eval" records that on 2026-12-06 Shane turned down a tag on each preference for the kind of writing. His objection was that one text belongs to several kinds of writing at once. This tag has three values, and a text is written either to the person or in the person's name, so that objection does not apply to it. That reasoning is the orchestrator's. Shane has not been asked whether he sees the two decisions as in conflict, and the orchestrator has said it will tell him.
  - The proposed entry named above has a separate section of the persona for text sent in the person's name, where this entry has a tag. The rest of that proposal is not decided.
- **Changed:** 2026-12-08. As first recorded that day, the title ended at "or to both", and the entry said that Shane decided it on the orchestrator's recommendation and that the record did not say whether a judge is given only what the tag selects. Both statements were wrong. The entry now gives his proposal and the orchestrator's answer.

### Tenor stores a definition of each dimension, with 3 or 5 categories and one or more examples of text for each category

- **Date:** 2026-12-08
- **Decided by:** Shane
- **Reason:** Shane: "Each dimension should have a formal definition with examples that we store somewhere can give to the judge categorizing. I don't think we should use a numeric scale, judges suck at that. But we can use a 3 or 5-point category, and we should give examples for each dimension for each category. That will make judges better. And we will iterate." On how many examples a category gets: "One or more examples. We can build up examples as necessary."
- **What gets built:**
  - For each dimension, Tenor stores what the dimension means, its 3 or 5 categories, and one or more examples of text for each category.
  - The judge that categorizes a response is given these definitions.
  - The definitions belong to no persona. In Shane's words, the categorizing is "outside of any persona".
  - No dimension has a numeric score, as the entry "A judge returns a category on each dimension, with no pass or fail for a dimension and no numeric score" records.
- **Evidence:** the evals expert's research supports describing each category. It cites a study of a model rating how intense an emotion is in short texts. The correlation of the model's ratings with people's labels ranged from 0.149 for a rating from 0 to 1 with no point described to 0.624 for a rating from 0 to 10 with each point described (its section on [a rating on described points](research/judging-on-scales.md#a-rating-on-described-points)). The same section finds that the number of points matters little. The research gives no figure for what examples add.
- **Where the definitions are:** [Dimensions of a response](dimensions.md) defines the 22 dimensions. Every category has a description and an example. The personas expert's research had defined 20 of the dimensions with three categories each (its section on [the points on each attribute](research/style-scales.md#2-the-points-on-each-attribute)).
- **Edits after the second run:** the personas expert proposed 13 edits to the definitions, and the orchestrator approved them to be made. They are settled only after the call that categorizes has run again on the changed definitions, as the entry "The personas expert's 13 edits to the definitions of the dimensions are approved to be made, and they are settled only after the call that categorizes has run again on the changed definitions", under "Settled by the orchestrator", records.
- **Example:** breadth in that file, which is how much the response covers, compared with what the request asked. Its five categories are "Less than asked", "What was asked", "Plus the next step", "Plus related points", and "The whole topic". For the request "Did last night's migration of the orders table finish, and how long did it take?", its example of "What was asked" is "Yes. It finished at 02:14 after 47 minutes."
- **Which get 3 and which get 5:** Shane's words leave it open. As the file stands, breadth has five categories and each of the other 21 dimensions has three.

### The list has 22 dimensions: the 20 in the personas expert's research, plus humor and how many examples a response gives

- **Date:** 2026-12-08
- **Decided by:** Shane, on the orchestrator's recommendation
- **His answer:** "Agree with your recommendations." He gave no reason beyond that.
- **The orchestrator's reasons:**
  - Shane wanted to start with the full list: "My inclination is to start with 24 unless you can articulate why not". The 24 was the orchestrator's draft of the list.
  - The list starts from the personas expert's 20, because the orchestrator wrote its 24 from memory, and each of the 20 is tied to a rule or a source and already has described categories with examples. [Dimensions of a response](dimensions.md) now defines all 22.
  - Humor and how many examples a response gives were added back, because both are ways people differ that the 20 do not cover.
  - Each of the four that were left out has its own reason, below.
- **The 22:** the first 20 are from the personas expert's document, in its five groups (its section on [the attributes, and the rules and sources that need each](research/style-scales.md#12-the-attributes-and-the-rules-and-sources-that-need-each)).
  - **Amount:** breadth (how many points the response makes, compared with what the request asked), support per point (the evidence, method, and caveats each point carries), level (outcomes and decisions, or how things work), background (how much earlier work and context the response restates), and options (how many alternatives the response gives, and whether it picks one).
  - **Technical:** assumed vocabulary (which terms the response uses without defining them) and specificity (exact names, numbers, and verbs, or general words).
  - **Structure:** order (whether a conclusion comes before its support), narrative (points stated, or events told in time order), visual structure (headings, lists, tables, and bold), sentence completeness (full sentences or fragments), sentence length (how many clauses a sentence carries), reference explicitness (whether everything the response refers to can be identified without other context), and connection explicitness (whether cause, contrast, and condition are stated).
  - **Tone:** surface formality (contractions, slang, greetings, and conventions), bluntness (how directly the response states disagreement, criticism, and bad news), warmth (feeling, friendliness, enthusiasm, and empathy), figurative language (metaphor, idiom, and analogy), and certainty marking (whether the response says how each claim is known).
  - **Interaction:** clarifying questions (whether the response asks before answering).
  - **Added by this decision:** humor, and how many examples a response gives. The definitions name the second one "Examples" and put it in the amount group, and they put humor in the tone group.
- **Left out, with the orchestrator's reason for each:**
  - Length, because code counts it.
  - Emphasis, because warmth covers it.
  - Stance, because options covers it.
  - Active or passive voice, because no rule and no persona asks for it.
- **Reason for the 20:** it is the personas expert's. Each has support from at least one of Shane's rules or one published source.
- **Where the list differs from the research:**
  - The research left humor out, with personification and emoji: "Leave these out until a persona needs one." The orchestrator added it back for the reason above.
  - The research does not name how many examples a response gives, emphasis, stance, or active or passive voice.
  - The research found no support for three others as dimensions: padding, because no persona wants more of it, length, because it is a count, and truth, because no persona wants a false statement (its section on [unsupported attributes](research/style-scales.md#13-unsupported-attributes-missing-attributes-and-rules-that-fit-no-attribute)).

### One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position

- **Date:** 2026-12-08
- **Decided by:** Shane
- **Reason:** Shane, on the number of calls: "We can use structured outputs and fill in all 24 with a confidence category or something. We should absolutely not make an llm call for every dimension whether a half dozen or two dozen dimensions." On what the judge reads: "the judge simply categorizes the response against each of the N dimensions' definitions/examples. This is outside of any persona. The dimension categoreis (Non-numeric scores) are then compared?" The orchestrator confirmed that reading. The 24 in his words is the orchestrator's draft of the list. The agreed list has 22, as the entry "The list has 22 dimensions: the 20 in the personas expert's research, plus humor and how many examples a response gives" records.
- **What gets built:**
  - One judge call for each response returns a category on every dimension. The reply is structured output, which is a reply in a fixed format that code reads, with one field for each dimension.
  - The judge is given the request, the material, the response, and the stored definition of each dimension. It is not given the persona.
  - The orchestrator added the request, because some dimensions are defined against it: breadth is how much the response says compared with what was asked. [Dimensions of a response](dimensions.md) also has the judge receive the material, because dimensions such as background are judged against it. The entry "Each eval separates the request, which the recipients already have, from the material, which only the writer had", under "Settled by the orchestrator", separates the two.
  - Tenor's code then compares each category with the persona's position on that dimension. It uses only the positions whose tag matches the eval's kind of text, or is "both", as the entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval" records. In the second run a position could have exceptions by kind of writing or by condition, and the run picked the category for the kind chosen for each eval. Whether Tenor does that is in the section "Open, not decided".
- **What the decision gives:** this is the evals expert's reasoning. A category that does not depend on the persona is produced once for each response and serves every persona, and a change to a persona's positions needs no new judge call.
- **Risks this decision accepts:** the evals expert's research recommends the opposite on the first two points below, and both research documents recommend a test before the design is adopted.
  - **One call for every dimension.** The research says: "Use one call per attribute." In one study it cites, a model's scores for two properties of a summary, given in one call, correlated at 0.979, where people's scores for the same two correlated at 0.315. In another, "the majority of comparisons show separate rubrics significantly outperforming the batched rubrics". It counts the cost of its own recommendation as 72 calls for each response, for 24 dimensions at three runs each (its section on [one call per attribute, per group, or for all](research/judging-on-scales.md#3-one-call-per-attribute-per-group-or-for-all)).
  - **A judge that does not read the persona.** The research says such a judge works only on dimensions where the category the person wants is the same for every request, and it names surface formality, warmth, bluntness, and figurative language. For breadth, support per point, level, options, and background it recommends a judge that reads the persona and the request (its section on [how the judge should report](research/judging-on-scales.md#1-how-the-judge-should-report)). The decision gives the judge the request and not the persona.
  - **The test.** The evals expert's document opens: "Test this idea before adopting it." The second run was that test, and it had an arm with one dimension per call. On the controlled texts the one call hit 53 of 58 targets, and the calls with one dimension each hit 54. The dimensions that are judged against the request gave the same category in three runs about as often as the others: on 88.9% of responses, against 90.0%. After the run the evals expert withdrew its objection to one call. A follow-up test of breadth alone did not reach the count that the expert had said would change its answer. The entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", has the results and their limits.
- **Example:** the request is "Did last night's migration of the orders table finish, and how long did it take?". One response says "Yes. It finished at 02:14 after 47 minutes.", and the judge puts it in the breadth category "What was asked", which is Shane's position on breadth. A second response adds the state of another migration and of the nightly backup, and the judge puts it in "Plus related points". Tenor shows that the first response matches Shane's position on breadth and that the second is two categories from it, on the side of more (illustrative). The entry "For one response Tenor shows four things: alignment with the persona's positions, the preferences followed, the conflicts, and the pass or fail" records what Tenor shows.
- **What it replaces:** a judge for each of the six earlier dimensions. The entry "Each dimension has its own judge, which is its own prompt on the same model" is under "Withdrawn".
- **Changed:** 2026-12-08. As first recorded that day, the judge was given the request, the response, and the definitions, and not the material. The example named categories from the research's draft, and it now names the ones in the definitions.
- **Changed:** 2026-12-08, a second time. The entry had said that no test had run. The second run finished that day, and its result on one call for all dimensions was added.

### For each dimension the judge returns a category or says the dimension does not apply, and a category comes with a confidence of low or high

- **Date:** 2026-12-08
- **Decided by:** Shane. Keeping "not applicable" apart from the confidence was the orchestrator's change, and he agreed to it.
- **Reason:** Shane: "we will include confidence (e.g. NA/low/high) so that the judge can indicate indicate if a dimensino isnot present or applicable to a response (maybe too short to tell? Not sure) and no medium so it cannot hedge on all responses)".
- **The orchestrator's change:** in his words, "NA" is one of three values of the confidence. The orchestrator recommended that "not applicable" be an answer the judge gives in place of a category, and that the confidence be only low or high. He answered: "Agree with your recommendations." The orchestrator's reason: a response that gives nothing to judge a dimension by is a different fact from a category the judge is unsure of. Bluntness can be judged only when the response has a disagreement, a criticism, or bad news to state.
- **What the judge returns for one dimension:**
  - "Not applicable", where the response does not show the dimension, such as a response too short to tell.
  - Otherwise a category, with a confidence of low or high.
  - The confidence has no middle value, so that the judge cannot give the middle value on every response.
- **What the second run showed, and what the orchestrator settled from it:** where all three runs of the judge gave high confidence, the three categories were the same in 1,052 of 1,052 cases. Where any run gave low confidence, they were the same in 82.9% of cases. Every one of the 18 responses had an answer with low confidence, so low confidence does not flag a response. "Not applicable" on a dimension where the persona has a position is recorded as no comparison. The entries are "Low confidence does not flag a response for review, does not count toward a rule that fails a response, and is its own group in the share of responses that match a position" and "A dimension that the judge says does not apply is recorded as no comparison with the persona's position, and is reported apart from matches and mismatches", under "Settled by the orchestrator".
- **Example:** for the reply "Yes. It finished at 02:14 after 47 minutes.", the judge returns "What was asked" on breadth with high confidence, and "not applicable" on bluntness, because the reply states no disagreement, no criticism, and no bad news (illustrative).

### One judge call checks all the preferences of a persona that apply to an eval, and answers followed, not followed, or does not apply for each

- **Date:** 2026-12-08
- **Decided by:** Shane, on the orchestrator's recommendation
- **His answer:** "Agree with your recommendations." He gave no reason beyond that.
- **The orchestrator's reasons:**
  - A call for each preference or each dimension multiplies the cost of judging every response. That is the cost Shane ruled out for categorizing: "We should absolutely not make an llm call for every dimension".
  - Grouping by dimension follows Shane's own suggestion: "perhaps per dimension but this time the judge does see the persona's dimension category and specific instructions in that dimension?"
- **What gets built:**
  - One judge call for each response and persona checks every preference in the persona that applies to the eval. The entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval" says which ones apply.
  - The judge is given them dimension by dimension: the persona's position on the dimension, and the preferences under it. After the dimensions it is given the preferences that fit no dimension, as a group of their own. A preference that code checks is not sent. The entry "The judge that checks preferences also gets the preferences that fit no dimension, as a group of their own after the dimension groups", under "Settled by the orchestrator", records both.
  - For each preference it answers followed, not followed, or does not apply. With "not followed" it quotes the sentence of the response that does not follow the preference.
  - The answers are grouped by dimension.
- **Which question it answers:** the second of the three in the entry "The judges answer three questions: how aligned a response is with the persona, whether it follows the preferences, and whether it conflicts with the material".
- **Risk this decision accepts:** the evals expert's research found that criteria judged together in one call affect each other. In one study it cites, yes-or-no questions asked in one batch "consistently demonstrated a bias with probability distributions heavily skewed towards 'yes' responses". In another, "only one-third of samples receive fully consistent verdicts when evaluated under rubric sets of varying composition" (its section on [one call per attribute, per group, or for all](research/judging-on-scales.md#3-one-call-per-attribute-per-group-or-for-all)).
- **What the second run showed:** by majority the call marked all 6 blatant planted faults of style and 5 of the 6 subtle ones. Calls that each held the preferences for one planted fault marked the same ones. On the pairs of a response and a preference that both kinds of call judged, three runs gave the same answer on 89.7% for the one call and on 94.0% for the smaller calls. After the run the evals expert withdrew its objection to one call for the preferences. The entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", has the counts.
- **Example:** under order, the judge is given Shane's position, that the conclusion comes first, and his preference `answer-first`. For a reply that opens with two sentences of background, it answers "not followed" and quotes the first sentence. For `define-term`, on a reply that uses no term the person might not know, it answers "does not apply" (illustrative).
- **Changed:** 2026-12-08. As first recorded that day, the title was "One judge call checks all of a persona's preferences, and answers followed, not followed, or does not apply for each", and the entry said that the orchestrator's reason was not recorded. The tag in the entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval" limits the call to the preferences that apply to the eval. Later that day the orchestrator settled that the group of preferences that fit no dimension is sent as well, and that a preference checked by code is not.

### A judge checks a response for statements that conflict with the request or the material, and missing evidence is never a conflict

- **Date:** 2026-12-08
- **Decided by:** Shane
- **Reason:** Shane named the check as the third question the judges answer: "do responses contain conflicting information with direct information given to the judge." On 2026-12-07 he had said of judging whether a statement is true: "it is not always binary/obvious. And the agent may have info that the judge does not (e.g. tool calls etc) so lack of evidence can't be reason to fail."
- **What gets built:**
  - A judge reads the response, the request, and the material, and lists each statement in the response that conflicts with either. For each conflict it says whether the conflict is with the request or with the material. This file calls it the conflict check.
  - A statement that neither the request nor the material supports or contradicts is not a conflict, and nothing fails for it. The agent under test can hold information that the judge was not given, such as the results of its tool calls.
- **What a conflict does:** Tenor shows it with the response and counts the responses that have one, it flags the response for review, and the overall judge is given it. The entries are "For one response Tenor shows four things: alignment with the persona's positions, the preferences followed, the conflicts, and the pass or fail", "For one variant Tenor reports the pass rate and three measures that explain it, and a comparison of two variants sets them side by side with a count by eval", "A response is flagged for review when the overall judge fails it, when it has a conflict, or when any answer has low confidence", and "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question".
- **Decided later:** a statement that the request or the material shows false fails the response, as the entry "A statement that the request or the material shows false fails the response" records.
- **Not decided:** what a statement presented as certain where the request, the material, or the response itself leaves the matter open does to a response. It is in the section "Open, not decided".
- **What the second run showed:** the check listed each of the 3 planted false statements that the material shows false, in all three runs. By majority it listed none of the 9 errors in the 18 responses that the material shows false, where the spike's truth judge had named 7. A second version of its prompt found 3 of the 9, and the test of that version was unclear by its own rules. The entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", has the counts.
- **The problem it answers:** nothing in the design judged whether what a response says is true. In the spike that the entry "Before anything is built, a spike runs the design end to end with realistic files, and agents act as the judges" describes, the overall judge passed 17 of the 18 responses, including responses that state something false. The stand-in failed 12, and 17 of its 20 blocking comments say that a statement is false.
- **Evidence:** it is from the spike, which tried a judge of this kind and called it the truth judge. Every agreement count is agreement with the stand-in, not with Shane. In the counts below, "the material" is everything a judge was given with the eval.
  - A rule inside the overall judge's instructions did not work. The judges named 5 of the 9 errors that the stand-in got right and that the material shows, in 11 runs, and rated them minor in 10 of the 11. With a line added to the overall judge's instructions saying that such a statement "is at least major", the judge named one of the stand-in's errors in 13 runs and rated it minor in 9.
  - A separate judge did better. A truth judge that the evals expert wrote ran three times on each of the 18 responses. It named 7 of the 9 errors and failed the response on 4 of them. The spike's other judges named 5 and failed a response on 1, in one run.
  - Agreement with the stand-in over the 18 responses was 7 for the overall judge, 10 for the truth judge, 10 for the computed rule, and 12 for the computed rule with the truth judge's fail added. The computed rule, which Tenor had until 2026-12-08, failed a response if any judge of the six earlier dimensions failed it.
  - The truth judge's 54 calls cost $3.56 at list price.
- **What the spike showed about a statement the judge cannot show wrong:** the truth judge rated each wrong statement major, with one exit: a statement it "cannot tell" the material shows wrong was minor. With the exit, it named one error in the three replies to one eval and rated it minor in 6 of 9 runs. Without the exit, it failed the response in 4 of the 9 runs and did not mention the error in the other 5.
- **Limits of the evidence:**
  - The spike's truth judge is not the check decided here. It rated each wrong statement and passed or failed the response, and it ran before Shane's words on missing evidence. The conflict check first ran in the second run, as the bullet on that run above says.
  - The reviewer was the stand-in. After reading the code, the agent that ran the spike judged 4 of the stand-in's 20 blocking comments wrong.
  - It is one sample: 18 responses to six evals, one model as the agent under test, one judge model, and one persona.
  - The 12 of 18 is for the truth judge's fail added to the computed rule. The spike gives no count for a rule that fails a response when the overall judge or the truth judge fails it, which is what was proposed on 2026-12-07. From the spike's tables that count is 10 or 11 of 18, by the arithmetic of the agent that keeps this file.
  - The truth judge's fails were not stable. 15 of its 19 failing runs rested only on faults it marked borderline, which means between minor and major.
  - The truth judge failed one pull request description, which the stand-in passed, for a wrong detail: the description said that two removed tests used the same test input, and the diff shows two different inputs.
  - A judge that reads only the material cannot find an error that only the repository shows. The entry "A pull request description is checked against code outside the diff only if both the writer and the judge can read the repository", under "Proposed, not yet agreed", covers that.
- **Changed:** 2026-12-08. This entry was under "Proposed, not yet agreed", with the title "Tenor defines one truth judge for every persona, and a response it fails is failed by the judges whatever the overall judge says". The orchestrator and the two experts proposed it on 2026-12-07, after the spike. Under the proposal, a response that the truth judge failed was failed by the judges. Shane decided the check in the form above, without the rule that its fail fails the response. Later that day the entry "Each eval separates the request, which the recipients already have, from the material, which only the writer had", under "Settled by the orchestrator", separated the request from the material. Until then the title was "A judge checks a response for statements that conflict with the material it was given, and missing evidence is never a conflict", and the check read the response and the material only.
- **Changed:** 2026-12-08, a second time. The entry had said that the conflict check had not been run, and its one open question had been whether a conflict fails a response by rule or the overall judge weighs it.
- **Changed:** 2026-12-12. The entry had said that whether a conflict fails a response by rule was not decided.
### Every pass or fail and every number Tenor shows says whether it is a person's or a judge's, and a comparison shows both and highlights the person's result where the person has reviews for both variants

- **Date:** 2026-12-07
- **Decided by:** Shane
- **Reason:** Shane, first: "We should never compare human to judge, right? We should only compare human to human and judge to judge. We shouldn't not show Human just because one hasn't had any Human reviews. We should just avoid comparing the 74% to the 77% because they're not apples to apples." The 74% and the 77% are the two pass rates in the example below. After he read this entry as it was first recorded, he simplified it: "It still seems like you're making the results stuff a little overly complicated. I think we have human reviews and judge reviews. Human reviews are only compared to other human reviews, and the same with judges. There's a correlation between the two that we can measure. When human reviews exist on both comparisons, then that number is the one that's highlighted, but both human/agent are shown. I should never look at a number and wonder if it is human or agent. Same with pass fail." By "judge reviews" and "agent" he means the judges' verdicts.
- **What it means:**
  - Tenor holds two kinds of judgment on a response: a person's review and a judge's verdict. Every pass or fail and every number Tenor shows says which kind it is and whose it is.
  - A person's reviews are compared only with a person's reviews, and judges' verdicts only with judges' verdicts. The two are never combined into one pass rate.
  - Tenor measures how often the judge and the person agree, and shows that beside the judges' result, as the entry "Every response gets judge verdicts, a person's review overrides the judge where both exist, and every comparison follows that one rule" records.
  - A comparison of two variants shows both the person's result and the judges' result for each variant. The judges' result is their pass rate over every response. The person's result is that person's pass rate over the responses they reviewed, with the number reviewed.
  - Where the person has reviews for both variants, the person's result is the highlighted one. Where the person does not, the judges' result is. A person's result is still shown for a variant when the other variant has no reviews from that person.
  - There is no unlabeled "result" for a response, and nothing replaces anything. A reviewed response shows the person's review and the judge's verdict, each labeled, with the person's review highlighted. That is all "a review overrides the judge" now means.
- **More than two variants, settled by the orchestrator:** a comparison highlights results for each pair of variants separately. For a pair, the person's result is highlighted where the person has reviews for both variants of that pair, and the judges' result otherwise. The orchestrator settled this on 2026-12-07. Told to Shane: no.
- **The problem it answers:** if a pass rate counted a person's review in place of the judge's verdict on the same response, the pass rate of a variant with reviews would mix the person's reviews with the judges' verdicts, and the pass rate of a variant with no reviews would hold the judges' verdicts alone. Part of the difference between the two rates would then come from who judged the responses.
- **Example:** it is the evals expert's, and the orchestrator rechecked it. Both variants are equally good, and Shane would pass 60% of the responses of each. The judge passes 95% of the responses he would pass and 50% of the ones he would fail, so it passes 77% of all responses. Each variant has 120 responses, and Shane reviews 20 of variant A's. A pass rate that mixes his reviews with the judge's verdicts shows variant A at 74.2% and variant B at 77.0%, although the two are equally good. Under this decision the comparison shows the judges' result of 77.0% for each variant, and Shane's result for variant A of 12 passes in the 20 responses he reviewed. The judges' result is the highlighted one, because Shane has reviews for only one of the two variants.
- **What it replaces:** the evals expert and the personas expert had proposed that a comparison use the judges' verdicts for both variants unless the person's reviews cover both variants equally, and show beside the result how often the judge agreed with the person. Shane's rule replaces that proposal because it never hides his reviews. Under the proposal, his 20 reviews of variant A would have been left out of the comparison. The proposal was an entry under "Proposed, not yet agreed", and it has been removed.
- **Changed:** 2026-12-07. This entry was first recorded that day under the title "A person's reviews and the judges' verdicts are never combined into one pass rate, and a comparison sets judges against judges and a person's reviews against that person's reviews". Shane's second quote added the rule that every pass or fail and every number is labeled, and the rule on which result is highlighted. It also replaced the statement that a person's review is the result of the response it is on.
- **Withdrawn with the change:** the orchestrator's entry "A person's results for two variants are compared only over the evals that person reviewed under both variants", which is now under "Withdrawn".
- **Left to the technical design:** three questions, listed in section 19 of [Tenor: product design](product-design.md), [Open questions, and what is left to the technical design](product-design.md#19-open-questions-and-what-is-left-to-the-technical-design). They are how the review queue draws responses so that a person reviews the same evals under each variant, whether a person's pass rate counts only blind reviews of responses Tenor picked at random, and showing each judge's agreement with the person for each variant.

### The product design doc is kept up to date as decisions are made

- **Date:** 2026-12-07
- **Decided by:** Shane
- **Reason:** Shane: "The product-design.md should be kept up to date." The orchestrator's reason for the decision is what happened that day. Section 7 of [Tenor: product design](product-design.md) still described a persona by a table of traits, which decisions made on 2026-12-06 had replaced. Shane read the table and took the traits to be part of the current design.
- **What it means:** this is the orchestrator's reading of his words. When an entry is added to this file under "Decided" or "Settled by the orchestrator", each section of the product design that it affects is rewritten to state the design as it then stands. Each entry under "Proposed, not yet agreed" appears in the product design once, as an open point.
- **Length, settled by the orchestrator:** the product design stays under 10,000 words, counted with `wc -w`. The orchestrator set this limit on 2026-12-07, and it is not in Shane's words. Told to Shane: no. A passage that argues for a choice goes in this file, and the product design links the entry that holds it.

### Before anything is built, a spike runs the design end to end with realistic files, and agents act as the judges

- **Date:** 2026-12-07
- **Decided by:** Shane
- **Reason:** Shane: "I think we can/should do a small spike where we do this end to end with realistic files, but the judges are simply subagents that you (or the agent running this prototype/spike) control. So nothing is built except initial persona/skill/eval files and the process is ran end-to-end 'manually' via you or subagent. And then an analysis is done on if this approach works, learnings, unexpected issues, alternatives, etc. The agent driving the spike should feel free to test out theories based on learnings, and should communicate and bounce ideas off of eval/persona." By "eval/persona" he means the evals expert and the personas expert.
- **What it means:** a spike is a short trial of a design, run before anything is built, to find out whether the design works. In this one, the only things written are the first persona, skill, and eval files. An agent runs the process from start to finish by hand, and subagents, which are agents that it starts and directs, act as the judges. An analysis then says whether the approach works, what was learned, what went wrong that nobody expected, and what the alternatives are. The agent that drives the spike may test its own theories, and it consults the two experts.
- **What ran:** the spike ran on 2026-12-07. An agent ran it and wrote its findings.
  - It used six evals, each built from one real commit in Shane's private `eval-platform` repository: three replies in a working session and three pull request descriptions.
  - Each eval ran under three variants: no rules file, and `global/style.md` from Shane's `skills` repository at [commit `4f9937e`](https://github.com/shane-kercheval/skills/blob/4f9937e/global/style.md) and at [commit `63dc4d4`](https://github.com/shane-kercheval/skills/blob/63dc4d4/global/style.md). That gave 18 responses.
  - The persona was Shane's draft with its 13 preferences.
  - Agents wrote the responses and acted as the judges, each as its own Claude Code process: the agent under test on Claude Fable 5.2, and the judges on Claude Opus 5.5 with no tools. The judges were the overall judge, a judge for each of the six earlier dimensions, and four trial ways of having a judge check whether statements are true.
  - The spike made 465 model calls, which cost $40.23 at list price.
- **Who reviewed:** Shane did not review the 18 responses, because the orchestrator's request to him did not say what the files were. A review by him is not in his words above. The orchestrator and the two experts added it. Asked to review, he wrote on 2026-12-07: "I'm not going to read spike/review I need you to review and if it looks good start the spike." `spike/review` is the folder that held the responses. Of that sentence he wrote, also on 2026-12-07: "Honestly i wasn't sure what i was declining, i thought i declined to review the tasks used in the evals." The orchestrator settled that an agent reviews in his place, and told Shane so. That agent was a Codex agent on `gpt-6.2-sol`, and this file calls it the stand-in. Every agreement count from the spike is agreement with the stand-in, never with Shane.
- **What it showed:**
  - The overall judge passed 17 of the 18 responses. The stand-in failed 12. For 11 of the 12, the agent that ran the spike read the code and confirmed at least one of the stand-in's blocking comments.
  - The stand-in's fails were about truth. 17 of its 20 blocking comments say that a statement in the response is false, and no preference and none of the six earlier dimensions covers whether a statement is true.
  - The judges found such errors and rated them minor. Of 9 errors that the stand-in got right and that the material shows, the judges named 5, in 11 runs, and rated them minor in 10 of the 11.
  - Four of the six judges of the earlier dimensions failed no response.
  - A judge whose only job is to check each statement against the material agreed with the stand-in on 10 of the 18 responses. The overall judge agreed with the stand-in on 7.
  - Nothing separated the three variants. Each had six responses, and the overall judge passed 6, 6, and 5 of them.
  - The agents ran apart from Shane's own instructions. An agent started with project settings only could not return two lines of his global instructions, and it did return a marker planted in its own folder.
- **What it did not show:** agreement with Shane, how consistent Shane is with himself, or whether the counts hold beyond these 18 responses, one model as the agent under test, one judge model, and one persona.
- **The orchestrator's assessment on 2026-12-07, which Shane has not agreed to, so none of it is decided:**
  - The spike gives no reason to change four parts of the design: the persona file, evals built from real tasks with their material, judges that never receive the skill, and results labeled as a person's or a judge's.
  - Three parts need to change, and the orchestrator proposed a change for each. Two of the proposals are under "Proposed, not yet agreed": "A persona has a section that lists the faults the person rejects a response for, filled from the person's own failed reviews and not drafted by an agent" and "A pull request description is checked against code outside the diff only if both the writer and the judge can read the repository". The third, a truth judge, was decided in another form on 2026-12-08, as the entry "A judge checks a response for statements that conflict with the request or the material, and missing evidence is never a conflict" records.
  - The spike did not test whether Tenor can tell two variants apart. It had six evals per variant and no reviews from Shane, and a difference of one or two responses out of six is what rerunning one judge produces.
- **What followed:** Shane's decisions of 2026-12-08 changed more than the assessment named. They added positions to the persona and replaced the judges of the six earlier dimensions. The entry "The judges answer three questions: how aligned a response is with the persona, whether it follows the preferences, and whether it conflicts with the material" says how they came up. Shane then started a second run, as the entry "The second run starts at full size: the four judge calls three times each on 36 texts, and the call that categorizes on 54 controlled texts" records.
- **What the technical design takes from it:** the entry "The technical design takes six points from the spike, and three more are questions for it", under "Settled by the orchestrator".
- **The two proposals that said the spike would test them:** they were the proposals of 2026-12-07 on naming, for each preference, which of the six earlier dimensions it belongs to, and on text sent in a person's name. The spike's public findings give no result on either. For the second, they list a run of "the overall judge without the recipient sentence on the 9 pull request descriptions" and give no result of it. The first proposal was decided in another form on 2026-12-08, as the entry "A persona's preferences sit under dimensions, with a group for the preferences that fit none" records.
- **Source of the counts:** the findings that the agent that ran the spike wrote, in `spike/findings-public.md`. The `spike/` folder is not committed, because it also holds material from the private repository, so this file gives counts and conclusions and names nothing from that repository.
- **Changed:** 2026-12-07. The outcome was added the day the spike ran. The entry had said that the spike's design was not decided, and that two proposals waited for the spike to test them.
- **Changed:** 2026-12-08. "Who reviewed" had given only Shane's first sentence, which reads as a refusal to review the responses. The reason he did not review them and his second sentence were added. The entry's references to proposals that were decided that day were brought up to date.

### `docs/handoff.md` is removed

- **Date:** 2026-12-07
- **Decided by:** Shane
- **Reason:** Shane: "We can remove this doc, it was temporary."
- **What the file was:** "Tenor: what we want to build", a brief written on 2026-12-05 after a working session between Shane and an agent. It handed the project to a coding agent to research and plan. It labelled each statement about the design as stated by Shane, proposed, or open.
- **What was done with its contents:** each section was compared with [Tenor: product design](product-design.md). What the design still needs is stated there, and what a later decision replaced was dropped. Each document that linked the file states in place what it took from it, and gives the source as "Shane's original brief, since removed from the repository".
- **What was dropped:** statements that a later decision replaced, such as a first version that does not run agents, and the two parts that only the brief's own task needed: the request for research and a plan, and the numbered list of 18 open questions, of which each research document states the ones it answers. Two things nothing replaced are also recorded nowhere else: pointers to two books on writing, Joseph Williams's "Style" and Steven Pinker's "The Sense of Style", and an agent's proposal that a person's own version of a response becomes an example in the agent's instructions.

### An eval can carry its own checks, as an exact check or as something a judge detects

- **Date:** 2026-12-07
- **Decided by:** Shane
- **Reason:** Shane: "I think each eval can define custom checks that are specific to that eval. Not sure what those would be but if there are certain things that should be present e.g. format (either via regex or that a judge can detect) based on the eval/scenario, then we should be able to check them."
- **How it came up:** the orchestrator had told him that some of what he wants fits none of the six earlier dimensions, such as "headings in sentence case" and "answer numbered questions under the same numbers". Shane's original brief, since removed from the repository, listed the six under the heading "What a judge scores": exactness of words, directness, padding, what is left to the person, depth, and how claims are marked. The orchestrator had proposed three more, for format, order, and tone, and told him it was withdrawing that proposal. He answered with the words above.
- **What gets built:** an eval can hold checks that apply only to that eval, in two forms.
  - An exact check, which runs in code with no model, such as a regex or a length limit.
  - A statement that a judge answers yes or no.
- **What it connects to:**
  - The brief already listed exact checks per eval as what he expects. Under the heading "Exact checks" it said that exact checks are configurable at three levels, and the third was "Per scenario: such as a maximum length". The brief called an eval a scenario.
  - The persona research, [How to write down what a persona wants from writing](research/persona-definition.md), defines eval criteria in its [Terms](research/persona-definition.md#terms) as statements written for one eval, with the example "the description says what happens to an upload that fails all three retries". A statement of that kind is the second form.
  - The entry "A judge does not read the skill being tested" says a requirement that only the skill states goes in the task. An eval's own check is how that requirement is checked.
- **Not decided, and left to the technical design:** whether a failed check of an eval fails the response, and how an eval's checks are shown beside the judges' answers.
- **Changed:** 2026-12-08. The first question had read "whether a failed check of an eval fails the response under the computed rule". Tenor computes no such rule since that day, as the entry "The six earlier dimensions and their six judges are replaced by the 22 dimensions and the one judge call that categorizes", under "Settled by the orchestrator", records.

### The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question

- **Date:** 2026-12-07. Shane confirmed it on 2026-12-08 and changed what the overall judge is given.
- **Decided by:** Shane
- **Reason:** Shane, on 2026-12-08: "So I still feel like we need overall (separate) judge to that says 'this response is acceptable for this persona' (doesn't mean perfect) and human to do the same. Maybe that judge also gets judge results from other judges and we have to come up with some instructions on how to pass/fail. And human to be able to annotation, etc."
- **What it means:**
  - One judge, which this file calls the overall judge, gives the judges' pass or fail for a response, once for each persona.
  - A pass means that the response is acceptable to the persona as written. It does not mean that the response is perfect.
  - The overall judge is given the findings of the three other judge calls, written rules for deciding, the persona, the request, and the response. The three calls are the one that categorizes the response on every dimension, the one that checks the persona's preferences, and the conflict check.
  - A person who reviews a response answers the same question, and can add comments, which he calls annotations.
- **What was recommended:** Shane's words leave what the overall judge is given as a "maybe". The orchestrator recommended the list above, and he accepted it with "Proceed".
- **The recommendation the orchestrator withdrew:** it had recommended dropping the judges' pass or fail and showing counts only. It withdrew that for two reasons.
  - A person and the judges have to answer the same question for Tenor to measure how often they agree.
  - In the spike the overall judge had to find the faults and decide in one call. In this form the three other calls find the faults, and the overall judge decides from their findings.
- **The problem it solves:** a person's review gives one pass or fail on the whole response. Comparing a judge with the person, and reporting a pass rate such as "model A passes 80% of responses for Shane", both need one pass or fail per response from the judges. A category on each dimension and an answer on each preference give no single pass or fail for a response. Shane's words on the need, on 2026-12-07: "I need to be able to look at individual evals that 'fail' or at least can be flagged somehow either for review. But I guess ultimately, is there really no way to say model A is better than model B for CEOs, or for Shane? Because that's the goal of the platform right?"
- **How it was first decided:** on 2026-12-07 Shane was asked: "Should a response's pass or fail come from one judge answering the overall question, with the rule computed beside it, or from the rule only?" He quoted the orchestrator's recommendation, "recommend showing the extra judge's verdict as the result, and computing the rule beside it, so your reviews show which of the two matches you more often.", and wrote "Agreed". Tenor computes no such rule since 2026-12-08, as the second "Changed" line below says.
- **Where a person has reviewed a response:** Tenor shows their review and the overall judge's verdict, each labeled, and highlights the review, as the entry "Every response gets judge verdicts, a person's review overrides the judge where both exist, and every comparison follows that one rule" records.
- **What the decision costs:** one more model call per response for each persona, made after the three other calls.
- **The material:** the list of what the overall judge is given names the request and does not name the eval's material. Before 2026-12-08 this entry had the overall judge read the eval, and the entry "A judge does not read the skill being tested" gives a judge the material the agent had. The record of 2026-12-08 does not say whether the overall judge receives the material.
- **Evidence:** the research is mixed on whether one overall judge agrees with people better than verdicts per criterion combined by a rule.
  - The evidence for the overall judge is the evals expert's. The expert cites a study by Huynh et al. in which one judge asked the overall question agreed with people better than verdicts per criterion combined by a fixed rule. The citation is in the research files: [Quantifying the Statistical Effect of Rubric Modifications on Human-Autorater Agreement](https://arxiv.org/abs/2605.06283).
  - Those files record the result in two ways. The research in [Personas, individual overrides, and how verdicts are formed](research/personas-and-verdicts.md) says "For model judges, analytic prompts did worse than holistic ones" (its section on [separate scores against one overall score](research/personas-and-verdicts.md#41-separate-scores-against-one-overall-score)). The judge research, [Model judges of writing style, and their agreement with one person](research/judges-and-agreement.md), quotes the paper: "Analytic rubrics do not consistently outperform holistic rubrics".
  - "Analytic" means the judge gives a result on each criterion, and "holistic" means it gives one result on the whole text. So the first record says the overall judge did better, and the second says only that judging each criterion did not consistently do better.
- **Risk this decision accepts:** the overall judge may still pass almost every response. In the spike it passed 17 of the 18 responses, and the stand-in, the agent that reviewed in Shane's place, failed 12. The entry "Before anything is built, a spike runs the design end to end with realistic files, and agents act as the judges" has the counts. The orchestrator named the risk, and the entry "The overall judge's examples of pass and fail are built up over time, mostly from responses where a person and the judge disagreed" records what Shane said to it.
- **The evals expert's condition, and how it is met:** the evals expert supports the overall judge on one condition: the person's review asks the same question the judge answers. The entry "The required pass or fail in a review asks the person the question the overall judge answers", under "Settled by the orchestrator", meets it. Shane's words above now say the same.
- **Not decided:** the written rules the overall judge decides by, and what each kind of conflict finding does. Both are in the section "Open, not decided", which also describes an agent's first draft of the rules.
- **What the second run showed:** the overall judge first ran in this form in the second run. It followed the draft rules in 106 of 108 runs, and by majority it passed 8 of the 18 responses, where the spike's overall judge passed 17. One draft rule decided most of the fails. Given the same inputs three more times, its verdicts still differed on 3 of 5 responses. The entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", has the counts.
- **What the orchestrator settled after the second run:** a rule that code can compute from the findings is computed in code, and the overall judge decides only what needs a reading of the text. No rule fails a response for how far its category is from the persona's position. The entries are "A rule that code can compute from the findings is computed in code, and the overall judge decides only what needs a reading of the text" and "No rule fails a response for how far its category is from the persona's position, and alignment is shown beside the pass or fail", under "Settled by the orchestrator". This entry's title has the overall judge decide from the findings, and the first of those two entries does not say whether code or the overall judge gives the final pass or fail.
- **Changed:** 2026-12-07. The entry had said that where the person has reviewed a response, "their review is still the result". The entry "Every pass or fail and every number Tenor shows says whether it is a person's or a judge's, and a comparison shows both and highlights the person's result where the person has reviews for both variants" rules out a result that is the review in some cases and the verdict in others. The title had begun "A response's pass or fail is the verdict of one judge", which did not say whose pass or fail it is.
- **Changed:** 2026-12-08. The title had ended "and Tenor computes a rule from the dimension verdicts beside it". The entry had said that Tenor computes a rule from the verdicts of the judges of the six earlier dimensions, under which a response fails if any of those verdicts is a fail, that Tenor stores the rule's result beside the overall judge's verdict, and that it reports how often each of the two matches the person's reviews. It had given the orchestrator's arithmetic against using the rule alone: if each of six judges wrongly fails 10% of good responses, about 47% of good responses fail under the rule. Its open question had been what Tenor shows if the rule matches Shane more often than the overall judge does. The six judges and the rule were removed, as the entry "The six earlier dimensions and their six judges are replaced by the 22 dimensions and the one judge call that categorizes", under "Settled by the orchestrator", records.
- **Changed:** 2026-12-08, a second time. After the first change that day, the title ended "and whether that judge stays is open", and the entry said that whether the overall judge stays, and whether Tenor still gives each response one pass or fail from the judges, were open. Shane decided both later that day. The entry had the overall judge read the eval, the response, and the whole persona, with no findings from other judges and no written rules.
- **Changed:** 2026-12-08, a third time. The entry had said that the overall judge had not been run in this form.

### A persona builds on at most one other persona, and a person can have more than one persona

- **Date:** 2026-12-06
- **Decided by:** Shane, on the orchestrator's recommendation
- **The question he was asked:** "Should a persona build on at most one other persona, or should it be able to build on several?" He answered: "Yes, one base".
- **How the question came up:** Shane raised it: "how are we going to handle the fact that my persona, for example, is going to want to inherit from multiple base personas, like an engineer, a data scientist.. Or should i just have multiple personas and each override a single persona type?" The orchestrator first proposed that a persona list several base personas and that Tenor apply them in order. It withdrew that after the personas expert's challenge, and recommended one base.
- **What it means:**
  - Shane starts with one persona. What he wants as an engineer and as a data scientist mostly concerns different kinds of writing, such as a pull request description and an analysis report, and each kind is its own section of the one file.
  - He adds a second persona only where he wants the same kind of writing differently in two roles. It builds on his first persona and replaces that section.
- **What the decision costs:** Shane's persona cannot draw on an engineer base and a data scientist base at once. It can build on one of them, and what he wants from the other has to be written in his own file. A list of bases can be added to the file format later, because one base is a list of one.
- **Reason:** Shane gave no reason beyond his answer. The recommendation rests on the personas expert's reasons against a list of bases, which are the expert's reasoning and not findings from a source:
  - Order settles conflicts, so reordering the list or editing one base changes the merged persona with no error.
  - Bases that share an ancestor need a defined merge rule.
  - If one id means different things in two bases, the later one replaces the earlier with no warning.
  - "Remove X" is ambiguous when two bases both have X.
  - Two bases would often overlap, because each would define preferences for all writing and sections for replies and documents.
- **The expert's case for several personas for one person:** from a design doc Shane reads as an engineer he wants the mechanism, and from one he approves as a manager he wants the cost and the decision. Sections by kind of writing cannot hold both, because both are the same kind of writing.
- **Evidence the expert cites:** [CUPID](https://arxiv.org/abs/2508.01674) found one person wanting opposite things in two situations, and [LongLaMP](https://arxiv.org/abs/2407.11016) says "the email tone can fluctuate drastically for a single user based on situational factors". The expert read both. It found no study that builds one person from several role descriptions. Both citations are also in the research on persona files, in its section on [how research datasets represent one person](research/persona-definition.md#how-research-datasets-represent-one-person).
- **What the orchestrator had wrong:** it argued that several personas would make each eval say which one grades it, and called that the link Shane turned down. An eval already says who the text is written for. What Shane turned down was a list of preference ids stored per eval.
- **Base personas do not have to be written first.** The merged result is the same whether a preference sits in Shane's file or in a base his file builds on. An engineer base can be pulled out of his file when a second engineer's persona exists. The personas expert agreed with this, and it answers the reservation Shane gave about his starting list.
- **A point for the technical design, from the expert:** pulling a base out of a person's file later keeps the judges' agreement numbers only if a grading revision is defined by the merged text of the persona. A grading revision is the eval platform's name for the exact inputs a verdict was produced under. Moving a preference into a base leaves the merged text the same, so verdicts and agreement measured before the move still apply. The orchestrator settled this in the entry "The version of a persona that a verdict records is the merged text of the persona and the persona it builds on", under "Settled by the orchestrator".

### The persona file has preferences that hold for all writing, then a section for each kind of writing

- **Date:** 2026-12-06
- **Decided by:** Shane, by accepting a draft file that has this form. He was not asked about the form as a question of its own.
- **The basis for recording it as decided:**
  - The draft of his persona, [`docs/examples/persona-shane-draft.md`](examples/persona-shane-draft.md), has this form, and he accepted the draft with "Sure..". His full words are in the entry "A persona starts with a short list of preferences the person is very confident in, and the rest comes from reviews". The reservation he gave with them is about which preferences belong in a base persona, and not about the form of the file.
  - Two of his decisions depend on the form. The entry "A persona's section for a kind of writing is built from the person's reviews, and is not copied from a skill" needs the file to have sections. The starting list in the entry "A persona starts with a short list of preferences the person is very confident in, and the rest comes from reviews" is the file's list of preferences for all writing.
- **Where the form comes from:** the research in [How to write down what a persona wants from writing](research/persona-definition.md), as its [candidate 5](research/persona-definition.md#candidate-5-preferences-by-kind-of-writing).
- **Reason:** Shane gave no reason in words. The research's reason is that what a person wants from every kind of text is written once, and what changes by kind is written only where it changes. The research found that about 10 of the 33 rules in [`global/style.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/global/style.md), the writing rules in Shane's `skills` repository, fit none of the six earlier dimensions, and that what a CEO wants from a report is mostly which parts come first and what each contains, which a flat list of preferences has no place for.
- **What the decision does not include:** candidate 5 as the research wrote it also has a list stored with each eval of the preferences that apply. The entry "A judge that reads a persona gets every position and preference whose tag applies to the eval, and Tenor does not pick them by kind of writing or with a list stored per eval" rules that list out.
- **Three decisions of 2026-12-08 add to the form:**
  - A persona also holds a position on each dimension, as the entry "A persona has two parts: a position on each dimension, and preferences in sentences with their examples" records.
  - Its preferences sit under dimensions, with a group for the ones that fit none, as the entry "A persona's preferences sit under dimensions, with a group for the preferences that fit none" records.
  - Each position and each preference carries a tag for text written to the person, text written in the person's name, or both, as the entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval" records.
- **Sections for kinds of writing since 2026-12-08:** Shane's persona written that day, [`docs/examples/persona-shane.md`](examples/persona-shane.md), has no section for a kind of writing. In that file a kind of writing changes a position. Whether that replaces the sections is Shane's to decide, and it is the point on positions and kinds of writing in the section "Open, not decided". No decision of his that drops the sections is recorded.
- **One proposal would change the form:** "The preferences for all writing are written about the recipient of the text, a persona has one more section for text sent in the person's name, and an eval of such text says who the recipient is", under "Proposed, not yet agreed", would change "the person" to "the recipient" in the preferences for all writing, and add one section for text sent in the person's name.
- **Example:** the draft opens with a description of Shane and 13 preferences for all writing, such as `answer-first`: "The first sentence of a reply or a section is the answer, the outcome, or the decision." It then has a section each for a reply in a conversation, a document, a commit message, and a pull request description. Each section holds only the line "Filled from reviews." until he has reviewed responses of that kind.
- **Changed:** 2026-12-08. The entry had said that two parts of candidate 5 were not decided: sections split into writing to the person and writing as the person, and a dimension for each preference. It had listed the proposal "Each preference names the dimension it belongs to, the meaning of a dimension is defined once for all personas, and a dimension is judged for a persona only where the persona has a preference on it" as one that would change the form. Shane decided both on 2026-12-08, in the forms that the three entries above record.

### A persona starts with a short list of preferences the person is very confident in, and the rest comes from reviews

- **Date:** 2026-12-06
- **Decided by:** Shane
- **The question he was answering:** what his persona holds before he has reviewed anything, when the test is between versions of his writing rules. Two options were put to him, and he took neither as offered.
- **Reason:** Shane: "I think you might be over complicating it. Is there a middle ground where we capture base instructions/preferences/intentions or whatever that we are sure of? Can we distill the x instructions into a subset of preferences we are very confident in? I don't know what it means to start with nothing because then there's nothing to override. I also agree that writing in all of the rules from the skill is not the right approach."
- **What gets built:** for Shane, a model distills [`global/style.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/global/style.md), the writing rules in his `skills` repository, into a short list, and he accepts, edits, or drops each preference. The draft is [`docs/examples/persona-shane-draft.md`](examples/persona-shane-draft.md). It has 13 preferences: 11 from the personas expert, and `exact-word` and `no-padding`, which the orchestrator proposed. Everything else in the persona comes from his reviews.
- **Where the list stands:** Shane accepted the list with those two added, for now. His words: "Sure.. but I guess it's difficult for us to write this without first writing the base personas. These are pretty specific but can't help but wonder if any apply to all engineers." His reservation is that some of these preferences may belong in a base persona for all engineers. The entry "A persona builds on at most one other persona, and a person can have more than one persona" says why base personas do not have to be written first.
- **The options not taken:**
  - Starting with nothing, which was the personas expert's position. Shane's reason against it: "then there's nothing to override". One persona builds on another, so a base persona with no preferences gives the personas built on it nothing to replace.
  - Starting with every rule that is the same in each version tested, which was the evals expert's position and the orchestrator's recommendation.
- **What stays out of the starting list:** wording that only one of the versions being tested has. Words that every version has are in the list. The reason is the example below, which comes from the evals expert's option and still holds for a short list.
- **Example:** the rule on exact words is line 17 of `global/style.md` at [commit `4f9937e`](https://github.com/shane-kercheval/skills/blob/4f9937e/global/style.md#L17) and at [commit `63dc4d4`](https://github.com/shane-kercheval/skills/blob/63dc4d4/global/style.md#L17). Both versions say "Use the exact word", and both say to keep the real name of the file, command, field, or system, and to keep the number. Those words are in the starting list, as the preference `exact-word`. Three pieces of wording are in only one version and stay out: "in a plain sentence" in the older one, and in the newer one the sentence "A general word where you know the specific one (a hypernym) makes me guess" and the addition of "project term" to the list of names. A persona that copied the newer sentence would have the judge on the newer version's side on that rule before Shane had reviewed a response.
- **A later persona file that does not follow this entry:** [`docs/examples/persona-shane.md`](examples/persona-shane.md), written on 2026-12-08 and used to prepare the second run, keeps every rule of [`global/style.md` at `2764db1`](https://github.com/shane-kercheval/skills/blob/2764db1/global/style.md) as a preference in Shane's words. It has 67 preferences, by the count of the agent that keeps this file. This entry has a short list, and it keeps out wording that only one of the versions under test has. No decision that changes this entry is recorded, and Shane was not asked whether the full list replaces the short one. The point on the full list of preferences in the section "Open, not decided" has the question.

### A review is a pass or fail plus any number of comments, on the whole response and on individual dimensions

- **Date:** 2026-12-06
- **Decided by:** Shane. The orchestrator agrees.
- **Reason:** Shane: "i should be able to add multiple annotations, some what i like, some what i don't like along with either a pass or fail verdict and i would assume i can add that either on the response as a hole and/or for individual dimensions." This file calls an annotation a comment. The orchestrator's reason for agreeing is what the comments are used for. His "don't like" comments are the reasons a model proposes preferences from, and a passage he liked is an example that shows a judge what a vague preference means.
- **Not decided by Shane:** which parts of a review are required. The orchestrator settled that in the entry "Only the pass or fail on the whole response is required in a review, and Tenor asks for at least one comment on a fail", under "Settled by the orchestrator".
- **Example:** Shane fails a pull request description and comments on one sentence that it makes him guess what changed. A model proposes a preference from that comment. He also marks a sentence he likes, and it becomes the example under a preference such as "use the exact word" (illustrative).

### Every response gets judge verdicts, a person's review overrides the judge where both exist, and every comparison follows that one rule

- **Date:** 2026-12-06
- **Decided by:** Shane
- **What it means:** every response gets judge verdicts, and some also get a person's review. Where a response has both, Tenor shows both, each labeled, and the person's review is the highlighted one. Tenor tracks how often each judge agrees with each person. A number that comes from judges' verdicts is shown with that judge's measured agreement with the person, and before any review exists there is no such number.
- **Reason:** Shane: "We have human judgements and ai judgement. All evals will have AI judges, some will have human, human overrides AI, but we need to account for the fact that even multiple humans will disagree, but also we will be measuring and tracking the correlation between human vs AI, right?" The orchestrator had described the first comparison as decided by his reviews and later ones by judges. Shane answered: "I'm confused why you're phrasing things as being different the first time versus subsequent times. I don't see what would be different." The orchestrator's description was wrong. There is one rule, and the first comparison differs only in that no judge has a measured agreement yet.
- **What "overrides" means:** the person's review is the highlighted one where a response has both a review and a verdict. The review replaces nothing. The judge's verdict stays and is shown, and no pass rate is built from reviews and judge verdicts together. The entry "Every pass or fail and every number Tenor shows says whether it is a person's or a judge's, and a comparison shows both and highlights the person's result where the person has reviews for both variants" records this in Shane's words.
- **Not decided:** how the reviews of several people on one response combine. The entry on authorities records the one thing decided about it.
- **Example:** Shane reviews 50 of the 360 responses in a comparison of three variants. Each variant shows two pass rates side by side, each labeled. One is the judges' pass rate over all 120 of the variant's responses, shown with how often the judge agreed with him on the 50. The other is his own pass rate over the responses of that variant that he reviewed, shown with their number. Each of the 50 responses shows his review and the judge's verdict, each labeled, with his review highlighted (illustrative).
- **Changed:** 2026-12-07. The entry had said that where a response has both a review and a verdict, "the review is the result". Shane's words that day, in the entry "Every pass or fail and every number Tenor shows says whether it is a person's or a judge's, and a comparison shows both and highlights the person's result where the person has reviews for both variants", rule out a result that is the review in some cases and the verdict in others.

### A persona's section for a kind of writing is built from the person's reviews, and is not copied from a skill

- **Date:** 2026-12-06
- **Decided by:** Shane, agreeing to the orchestrator's recommendation
- **The question he was asked:** "Should a persona's section for a kind of writing be built from your reviews, or seeded from the skill and corrected by your reviews?" He chose the option "From your reviews (my recommendation)." and wrote "Sure, let's start here."
- **What it means:** a section is the part of a persona file that says what the person wants from one kind of writing, such as a pull request description. Sections come from the entry "The persona file has preferences that hold for all writing, then a section for each kind of writing". This decision settles where a section's first contents come from when a skill for that kind of writing already exists.
- **Reason:** the orchestrator's reason is the example in the entry "A judge does not read the skill being tested". A skill holds both what Shane wants the result to be and his guesses at instructions that would produce it. "Use plain words" was such a guess, and a section copied from that skill would have contained it.
- **The personas expert's position, which the decision follows:** build the section from Shane's reviews of the first responses of that kind. A section copied from version 1 of a skill grades version 1 against its own words. The expert cites [PersonalBench](https://arxiv.org/abs/2608.19746), section 4.6.1. There, a model wrote text from a profile, which is a written description of one author's style. A judge that read the same profile scored the model's text 0.542, above the 0.427 it gave the real author's own text. The research in [How to write down what a persona wants from writing](research/persona-definition.md) records the same figures in its section on [which form works](research/persona-definition.md#evidence-on-which-form-works).
- **The alternative that was not taken:** the evals expert's position. The first draft of the section can be the skill's rules about the finished result, and each copied rule "is only a guess about Shane" until his reviews confirm or correct it. Until then, a comparison of two versions of the skill favors the version the section was copied from. The evals expert added that this bias matters less while Shane is the author of both the skill and the persona.
- **What gets built:** the section starts empty. A model proposes a preference from each reason Shane gives for failing a response, and he accepts it, edits it, or drops it.
- **What the decision leaves unchanged:** Shane can type any preference he is sure of into the persona file himself. The decision is that a model does not copy the skill's sentences in for him.
- **What it does not cover:** where the preferences that hold for all writing come from. The entry "A persona starts with a short list of preferences the person is very confident in, and the rest comes from reviews" decides that.
- **This is a starting point:** Shane's words were "let's start here". The choice can be looked at again after his first reviews.

### A judge does not read the skill being tested

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** This is the explanation Shane asked to keep, as it was given to him: "If the judge grades against the skill, it can only check whether the agent did what the skill says. It cannot tell you whether the skill says the right thing. Your skill said 'Use plain words', the agent used short common words, and you wanted exact ones. A judge reading the skill would pass that response." There is a second reason. What a judge grades against has to stay the same across the things being compared, and when two versions of a skill are compared, the skill is the thing that changes.
- **What the judge gets:** the task the agent was given, the material the agent had, the persona, and the response. The material is the diff, the commits, the test output, and the conversation, where the task has them. The evals expert and the personas expert both said the judge needs it to check whether a response is accurate.
- **What the decision costs:** the evals expert named the cost. A judge that never reads the skill can fail a response for meeting a legitimate requirement that only the skill states, such as a required template. The remedy the evals expert gives is to put such a requirement in the task, which the judge does read.
- **Example:** At commit `4f9937e` of Shane's `skills` repository, two skills said "Use plain words": [`skills/my-pr-description/SKILL.md`](https://github.com/shane-kercheval/skills/blob/4f9937e/skills/my-pr-description/SKILL.md) and [`skills/my-switchboard-orchestrator/SKILL.md`](https://github.com/shane-kercheval/skills/blob/4f9937e/skills/my-switchboard-orchestrator/SKILL.md). At the same commit his writing rules, [`global/style.md`](https://github.com/shane-kercheval/skills/blob/4f9937e/global/style.md), said "Use the exact word". Commit [`0697640`](https://github.com/shane-kercheval/skills/commit/0697640) removed the line from both skills. A pair of sentences shows the difference between a plain word and an exact one. It is the "A general word" example in `global/style.md` ([line 50 at commit `05cccbe`](https://github.com/shane-kercheval/skills/blob/05cccbe/global/style.md#L50)): not "Tell the user when a skill that runs only by name fits work they bring", but "Suggest an invoke-only skill when the user asks for a task that matches the intent of the corresponding skill". The pair is an illustration. A judge that read a skill saying "Use plain words" would pass the first sentence, and Shane wants the second.

### A judge that reads a persona gets every position and preference whose tag applies to the eval, and Tenor does not pick them by kind of writing or with a list stored per eval

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Two ways of choosing which preferences a judge receives were considered, and Shane turned down both. On tags, where each preference is tagged with a kind of writing and an eval asks for one tag: "if the skill is writing a PR description, there might be multiple things to pull that are relevant. How does Tenor know? For example, it's not just PR description. It's also technical writing, and there might be higher-level preferences that also inform that." On a list stored with each eval of the preferences that apply to it: "I think we might be overcomplicating it, and I think this also potentially creates an issue where eval definitions will become unaligned/out-of-date with persona definitions."
- **What gets built:** in Shane's words, "Give the judge the whole persona ... give it the response, have instructions for how it should judge including general guidance on what types of attributes in persona are going to be most relevant for that dimension."
- **Which judges it covers:** the ones that are given a persona. The judge that checks a persona's preferences is given every position and preference whose tag matches the eval's kind of text, or is "both", as the entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval" records. The overall judge is given the persona. The judge that categorizes a response on every dimension is given no persona.
- **How the tag sits with his words above:** his objection on 2026-12-06 was to tags for kinds of writing, where one text belongs to several kinds at once. The tag decided on 2026-12-08 has three values, and a text is written either to the person or in the person's name, so that objection does not apply to it. That reasoning is the orchestrator's. Shane has not been asked whether he sees the two decisions as in conflict, and the orchestrator has said it will tell him.
- **Positions and kinds of writing:** whether a position can differ by the kind of writing that an eval names is a point in the section "Open, not decided", because it departs from this decision.
- **Risk this decision accepts:** the evals expert and the personas expert both recommended the stored list. Their reason is that a judge that decides for itself which preferences apply can decide differently for two responses to one eval. The entry "Each verdict records which preferences the judge applied", under "Settled by the orchestrator", is a way to detect that.
- **Example:** a pull request description is a pull request description, a piece of technical writing, and text sent in Shane's name, all at once. An eval tagged with only the first would leave out the preferences tagged with the other two.
- **Changed:** 2026-12-08. The title was "A judge gets the whole persona, and Tenor does not pick preferences for it with tags or with a list stored per eval", and the entry covered every judge. Shane's words above were about a judge for one of the six earlier dimensions. Two decisions of 2026-12-08 changed it. The judge that categorizes a response on every dimension is not given the persona, as the entry "One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position" records. The tag in the entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval" selects the positions and preferences that a judge is given. For part of that day the title was "A judge that reads a persona gets the whole persona, and Tenor does not pick preferences for it with tags or with a list stored per eval", and the entry said that the record did not say whether the tag selects.

### A response can have any number of verdicts, stored apart from the response

- **Date:** 2026-12-06
- **Decided by:** Shane
- **What it means:** one set of verdicts is for the base persona, and there can be one more set for each further persona. A base persona is one that other personas build on, as the next entry describes.
- **Reason:** This matches the specification of Shane's eval platform, [`docs/SPEC.md` in the `eval-platform` repository](https://github.com/shane-kercheval/eval-platform/blob/ce2c19a/docs/SPEC.md), where a verdict is "The result of one check on one record under one grading revision". No reason in Shane's words was recorded. The product design, [Tenor: product design](product-design.md), relies on the same separation for two things: a stored response can be graded for a persona that is added later, and it can be graded again after a judge's instructions change, in both cases without running the agent again and with the earlier verdicts kept.
- **Example:** a team of ten engineers has ten persona files that build on one base persona. One response can then have eleven sets of verdicts, one for the base persona and one for each engineer, and the response is stored once.

### A persona is a file, it needs no user account, and one persona can build on another

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "a personal override is just a file that anyone can create. It can be fake 'people' used for testing." A persona that is only a file can describe someone who never signs in to Tenor, and a person can try out a persona without creating anything but a file.
- **How many personas one can build on:** one. The entry "A persona builds on at most one other persona, and a person can have more than one persona" decides that.
- **Example:** a team of ten engineers is ten persona files that build on one base persona.

### A persona's preferences may also appear in skills

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "That's fine". He gave no further reason. On 2026-12-05 this overlap was recorded as unsolved in Shane's original brief, since removed from the repository: "Much of what is written as a preference will also appear in a skill or a system prompt, and he does not know how to handle that." The design reason it causes no harm is the entry "A judge does not read the skill being tested": a judge grades against the persona and never reads the skill, so a sentence that is in both is not graded against itself.
- **Example:** "use the exact word" can be a preference in Shane's persona file and a rule in his `global/style.md`.

### Tenor reports faults per 1,000 words with no threshold, and gives each fault one of three severity levels

- **Date:** 2026-12-06
- **Decided by:** Shane
- **What it means:** a fault is a phrase in a response that a judge marks as a problem, with the kind of problem. Tenor reports how many faults a response has per 1,000 words and sets no number above which a response fails. Later, Tenor can fit such a number to one person's reviews, and it then measures that rule against the person's reviews the way it measures a judge. Each fault is minor, major, or critical. Those are the three severity levels of MQM (Multidimensional Quality Metrics), the framework most translation-quality evaluation uses.
- **Reason:** Shane's words were "I like this idea" and "Sounds good". Which part each answered was not recorded. The reasons below come from the research in [Personas, individual overrides, and how verdicts are formed](research/personas-and-verdicts.md), in its section on [how marked phrases become a verdict](research/personas-and-verdicts.md#3-from-flagged-phrases-to-a-scales-verdict). In translation, the buyer sets the passing number from what the buyer expects, and no data produces it, so Tenor has no number to start from. A rate with no threshold still shows whether a new version of the instructions produces more or fewer faults. A threshold fitted to a person's reviews is a rule that can be wrong, so it has to be measured before it is trusted.
- **Example:** MQM's own example of a threshold is "10 minor errors OR 2 major errors per 1000 words". For Tenor, a response of 400 words with three minor faults and one major fault is reported as 10 faults per 1,000 words, with the count at each level (illustrative). Whether the rate weights a major fault more than a minor one is not decided.

### In V1, each user picks the judge models and supplies provider API keys

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane's reason: "This reduces the need to charge while in 'beta' and also eliminates issues of usage limits and rate limiting etc". With a user's own keys, Tenor's operator pays for no model calls, and one user's usage cannot use up a limit that other users share.
- **Open check:** the only reading of the providers' terms that the research has advises against storing users' OpenAI and Google keys until those terms are confirmed. It is in the product design's list of [what to verify before building](product-design.md#18-what-to-verify-before-building), and it is not a legal review.

### V1 has one user per account, and is built so that teams are an extension

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "I would say V1 is that each account is one user. But we should build it with teams/'orgs' in mind. Enabling teams and orgs is the next step, and we shouldn't have to rip out or redo anything."
- **Example:** the product design proposes that every stored object belongs to a project and a user from the first version, so that letting several users share a project later adds to the data model and replaces none of it.

### The repository is public under the PolyForm Shield License 1.0.0

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "When I said I want it open source, I actually just meant that I want the code publicly available." He wants anyone to be able to read the code, and he wants a company to be able to run Tenor on its own servers. He does not want Tenor to be open source in the official sense, where anyone may sell it or host it for customers. The license's limit reads: "Any purpose is a permitted purpose, except for providing any product that competes with the software or any product the licensor or any of its affiliates provides using the software." The Functional Source License was considered and not taken, because under it each version becomes Apache 2.0 after two years.
- **Status:** the license is in the pull request [Add PolyForm Shield License 1.0.0](https://github.com/shane-kercheval/tenor/pull/1), which was open and not merged on 2026-12-06.

### A document names and links any file it mentions from another repository

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane, after reading a research file that mentioned `style.md` with no repository: "If we are referring to files in other repos we should link to them. Right now we mention `style.md` which i think is in an entirely different repo that isn't named or referred to." A person reading a Tenor document cannot tell from a bare file name that the file is in another repository, or which version of it the text is about.
- **What it means:** the first mention of such a file names the repository and links to the file on GitHub at a commit.
- **Example:** [`global/style.md`](https://github.com/shane-kercheval/skills/blob/05cccbe/global/style.md) in Shane's `skills` repository, at commit `05cccbe`.

### Two agents act as sounding boards, one on evaluating AI systems and one on personas and writing for an audience

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "They are still AI agents, so we should not take their word as gospel." So each of their answers names its evidence, and where they disagree with each other or with the orchestrator, the disagreement goes to Shane to decide. This file calls them the evals expert and the personas expert.
- **Example:** both recommended a list stored per eval of the preferences that apply. Shane decided against it, and their reason is recorded above as the risk that decision accepts.

### A judge returns a category on each dimension, with no pass or fail for a dimension and no numeric score

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane's words on numeric scores, on 2026-12-06: they are "not really recommended with judges because they are inconsistent and uncalibrated". On 2026-12-08: "I don't think we should use a numeric scale, judges suck at that. But we can use a 3 or 5-point category".
- **What it means:** on each dimension the judge puts the response in one of the dimension's categories. It gives the dimension no pass or fail and no number. Tenor compares the category with the persona's position, as the entry "One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position" records.
- **Example:** on breadth, the judge returns the category "The whole topic". It does not say whether the response passes (illustrative).
- **Changed:** 2026-12-08. The title was "A judge's verdict on a dimension is pass or fail, with a category as evidence and no numeric score". Each of the six earlier dimensions had a judge that gave a pass or fail, and a failing verdict carried a category, such as "too much detail" or "too little" on depth. Shane's decisions of 2026-12-08 made a category, with a confidence, what a judge returns on a dimension. "No numeric score" is unchanged.

### A judge runs whether or not anyone has reviewed

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** The question was what Tenor does with a persona that no person has reviewed for. Shane: "mvp/v1.... a human will or will not review ? who cares?" Judging does not wait for a review, and a review is something a person adds later to any stored response.
- **Risk this decision accepts:** the judge research found no study that checks a judge for a kind of person against real people of that kind, and it recommended leaving such judges out of the first version (its section on [a judge told to judge as a kind of person](research/judges-and-agreement.md#23-a-judge-told-to-read-as-a-kind-of-person)). Until a person of that kind reviews, the judge's verdicts are a model's guess, and the product design shows them with the note that no agreement has been measured.
- **Example:** a CEO persona that no CEO has reviewed for still gets a verdict on every response written for it.

### No number of reviews is fixed in advance, and the target is about 50

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "I don't think defining a number up front really matters. Perhaps target of 50 is fine. I'll review as many as possible and we will iterate and determine as we go."
- **Example:** the judge research's figures show what 50 reviews support. If a judge agrees with Shane on 80% of 50 responses, a 95% interval puts the judge's true rate of agreement between 0.67 and 0.89 (its section on [estimating agreement from few reviews](research/judges-and-agreement.md#question-10-estimating-agreement-from-few-reviews)).

### An authority's reviews count for more than other people's, and being an authority changes nothing else for now

- **Date:** 2026-12-06
- **Decided by:** Shane
- **What it means:** an authority for a persona is a user who has declared that they are the kind of person the persona describes, such as a product manager for a product manager persona. Any user can review, and Tenor reports a judge's agreement with authorities apart from its agreement with other people.
- **Reason:** Shane, on declaring authority: "we can have roles and users can specify that they are an authority for a particular persona. Any human can score or react to judges score, but we will separate out authorities for non-authorities for the purposes of correlation, etc". Asked what else being an authority should change: "I can't think of anything at this point. I think it just weights their answers and disagreements with judges higher somehow".
- **Not decided:** how the weighting works.

### Creating and editing definitions in the web app comes after the MVP

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "Yeah, could add it after." His reason for expecting it to be cheap later: "MVP is just localhost, right? V1 is probably 'deployed' SaaS? If true then probably not much work to add ability to create/edit scenarios, etc, right?" A definition is an eval, a persona, a preference, or a version of the instructions under test. Where definitions are kept until then is not part of this decision. The product design proposes files in a git repository that a command loads.

### The MVP includes a command that runs Claude Code on each eval under each version of the instructions and stores the responses

- **Date:** 2026-12-06
- **Decided by:** Shane, agreeing to the orchestrator's recommendation
- **Reason:** Shane's starting view: "I think the idea was that a coding agent could initially drive the actual generation (and improvement iteration) at first and that we didn't need to build it in. But I'm open to recommendations." To the recommendation that Tenor run Claude Code itself and still accept a response from any source, he answered: "Makes sense." The orchestrator's reason is that a comparison is valid only if each run loads exactly the intended instructions, and a script that a coding agent improvises in each session cannot show that it did.
- **What this entry does not cover:** who writes and changes a skill. The entry "At first a coding agent writes and changes skills from a persona, and Tenor does not build that in" records that.
- **Example:** the example comparison in the product design is 360 runs: 40 evals under three versions of Shane's writing rules, three times each.

### At first a coding agent writes and changes skills from a persona, and Tenor does not build that in

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "I think the idea was that a coding agent could initially drive the actual generation (and improvement iteration) at first and that we didn't need to build it in. But I'm open to recommendations." The orchestrator's recommendation is the same, so nothing further was asked. The reason for the recommendation is that the unproven part of Tenor is whether the judges agree with Shane's reviews, and editing a skill with a coding agent already works by hand.
- **What it means:** in the MVP, Shane asks a coding agent such as Claude Code to write or edit a skill from the persona file and from the responses he failed. Tenor then runs the evals against the new version of the skill. Tenor has no command that proposes a skill edit until a later release.
- **What this entry does not cover:** his sentence names two things, generating the responses and improving the instructions. This entry is about the second. For the first, he agreed that Tenor runs Claude Code itself, as the entry "The MVP includes a command that runs Claude Code on each eval under each version of the instructions and stores the responses" records.
- **Example:** a review of his adds a preference to his persona. He asks Claude Code to add matching wording to his writing rules, commits that as a new version, and runs the evals against the old and new versions (illustrative).
- **Source for his words:** [Tenor: product design](product-design.md) as it stood on 2026-12-06, which quoted them in section 14 with the date 12-06. The doc states this decision without the quotation, in section 14, [From a disagreement to a change](product-design.md#14-from-a-disagreement-to-a-change).

### The MVP is the V1 system run on Shane's laptop

- **Date:** 2026-12-06
- **Decided by:** Shane, agreeing to the orchestrator's recommendation
- **Reason:** Shane on the two releases: "MVP is just localhost, right? V1 is probably 'deployed' SaaS?" On the MVP being the same backend, database, and web app that V1 deploys, and not a lighter tool that reads and writes files: "I think so, i don't know why we wouldn't." The orchestrator's reason is that a hosted service needs the database and its API anyway, so nothing built for the MVP is thrown away.

### Tenor has a backend and a separate runner, and the runner calls the backend

- **Date:** 2026-12-06
- **Decided by:** Shane, agreeing to the orchestrator's recommendation
- **What it means:** the backend stores everything and serves the web app. The runner is a program that runs on the machine where the agent under test is, runs the agent, and sends each response to the backend. The backend never calls the runner.
- **Reason:** Shane: "Makes sense". The orchestrator's reason is that a runner then works from a laptop or from inside a company's network without the company opening a port to the outside. The design is taken from Shane's eval platform.
- **Example:** a company that tests its support agent at an internal address runs the runner inside its own network, and only the responses go to hosted Tenor.

### V1 uses Clerk for sign-in and Railway for hosting

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "we already use clerk for auth, and railway for deployment. Let's use those when it is time."

### The stack is TypeScript, Postgres, and React

- **Date:** 2026-12-06
- **Decided by:** Shane
- **Reason:** Shane: "I would assume TypeScript/Postgres/React, but open to your recommendation if it is different." He gave no further reason, and the product design keeps the stack he assumed.

## Settled by the orchestrator

These are technical decisions the orchestrator made. Each entry says whether and when Shane was told, and he can overrule any of them.

### The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions

- **Date:** 2026-12-08
- **What this entry is:** the outcome of the second run, which the entry "The second run starts at full size: the four judge calls three times each on 36 texts, and the call that categorizes on 54 controlled texts" records as planned. It is not a decision. It is in this section because each reading of what a result means for the design is the orchestrator's, and Shane can overrule any of them.
- **Told to Shane:** in the orchestrator's report on the run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **Who reviewed:** Shane has reviewed no response. Every count below that involves a reviewer is a count with the stand-in, never with Shane.
- **Sources:** the findings written by the agent that ran the run, in the section "Second run, 2026-12-08" of `spike/findings-public.md`, and the replies of the evals expert and the personas expert to those findings. The `spike/` folder is not committed, because it also holds material from Shane's private repository, so this entry gives counts and conclusions. The findings call the four judge calls the categorize call, the preferences call, the conflicts call, and the overall judge.
- **What ran:**
  - The run made 1,461 model calls, which cost $98.07 as the command line tool reports it. Of them, 1,179 were judge calls, 252 wrote and checked the 54 controlled texts, and 30 classified conflicts.
  - Each judge call ran three times on each text. Below, "by majority" means in at least 2 of the 3 runs.
  - Two models that did not see each other's answer, Claude Fable 5.2 and Codex on `gpt-6.2-sol`, classified each conflict that any run listed as real or as not a conflict.
  - A comparison arm ran the call that categorizes with one dimension per call on the controlled texts, and the call that checks preferences with the preferences for one planted fault per call.
  - Follow-up tests ran the same day, with the same judge model and settings: a second version of the conflict check's prompt, checks of the run's stored output that the evals expert asked for, and two sets of new calls. The findings give no total for their calls or cost.
- **The seven questions, by the pass and fail lines written before the run:** one passed, four failed, and two were unclear.
  - a. Are the categories valid, and does low confidence pick out the ones that change between runs? Fail.
  - b. Do three runs give the same category? Unclear.
  - c. On the controlled texts, does the changed dimension move, and do the others stay? Unclear.
  - d. Do the spike's three variants differ in the positions they match? The variants are no rules file and two versions of Shane's writing rules. Fail.
  - e. Does the call that checks preferences mark the planted faults of style? Pass.
  - f. Does the conflict check find the false statements, and only those? Fail.
  - g. Does the overall judge apply its rules, and is it stable? Fail.
- **One call for all 22 dimensions did about as well as one call per dimension (question c, and parts of a and b).** The reading is the orchestrator's.
  - On the controlled texts, the one call put the changed dimension in the intended category for 53 of 58 targets, and the calls with one dimension each for 54. Both missed the same 3 targets with the same category, so the writer of the texts may have missed those targets, and not the judge.
  - The one call hit both targets on all 8 texts that change two dimensions. The findings do not give that count for the calls with one dimension each.
  - A change also moved a neighboring dimension on 13.0% of pairs with the one call, or 11.6% after one correction, and on 10.2% with one dimension per call. The pass line was 10%. On the 47 pairs that both arms judged, the figures are 6.4% for the one call and 8.5% for one dimension per call.
  - In the one call's reply, failed quote checks and low confidence do not rise toward the end of the 22 dimensions. The first 11 dimensions had 16 failed checks and low confidence on 33.6% of answers, and the last 11 had 6 and 26.2%.
  - The 7 dimensions that are judged against the request, such as breadth and background, gave the same category in three runs on 88.9% of the 18 responses on average, against 90.0% for the other 15. The evals expert's objection had predicted a gap.
  - After the run the evals expert withdrew its objection to one call, for the call that categorizes and for the call that checks preferences. It left one thing open: breadth on the 18 responses, which the comparison arm had not run on. It said that a call for breadth alone would change its answer if it gave the same category in three runs on 16 or more of the 18 responses. A follow-up test ran that call. It gave the same category on 15, against 13 for the one call, and the majority categories of the two prompts match on 13 of the 18.
  - By the plan's own rule, withdrawing the objection needed questions a, b, and c to pass, and none of them did. The evals expert wrote that the rule was a fault of its plan: question a failed on two measures that do not depend on how many dimensions a call holds.
  - What it means for the design: Shane's decision for one call, in the entry "One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position", stands.
- **The categories were mostly the same across three runs (question b).**
  - On the 18 responses, 17 of the 22 dimensions gave the same category in all three runs on at least 15 responses, which was the plan's line. Five were below it: breadth, assumed vocabulary, and narrative on 13 responses, and bluntness and certainty marking on 14.
  - On 3 pairs of a response and a dimension, two runs were two or more categories apart. The pass line was 2.
  - The personas expert, who wrote the definitions, attributes each of the five to a boundary that the definitions leave unstated. Its edits are in the entry "The personas expert's 13 edits to the definitions of the dimensions are approved to be made, and they are settled only after the call that categorizes has run again on the changed definitions".
- **Nine positions in Shane's persona file were matched by few responses or none, and most of the nine trace to the positions and the definitions (question d).**
  - By the planned measure, question d failed. For each pair of variants, the variant with more matching dimensions changed from eval to eval, and no pair differed in the same direction on more than 4 of the 6 evals. Nothing separated the variants in the spike either.
  - The findings count matches for 18 of the 19 positions in [`docs/examples/persona-shane.md`](examples/persona-shane.md). The 19th, on clarifying questions, is for the kind of writing `short` only.
  - Nine of the 18 were matched by few responses or none, on all the responses or on one of the two kinds of text. The counts were about the same under each variant.
    - Breadth: 0 of the 9 responses that his position applies to.
    - Options: 0 of 9.
    - Bluntness: 2 of 9.
    - Examples: 5 of 18.
    - Visual structure: 6 of 18.
    - Sentence length: 9 of 18.
    - Reference explicitness: 0 of the 9 replies, and all 9 pull request descriptions.
    - Certainty marking: 0 of the 9 pull request descriptions, and 5 of the 9 replies.
    - Background: 0 of the 9 pull request descriptions, and 8 of the 9 replies.
  - The personas expert, who wrote the positions and the definitions, attributes seven of the nine to its own work, with three causes: a position that asks for more than his rule says, a category boundary that the definitions leave unstated, and "not applicable" counted as a mismatch. It says that two of the nine may show responses that miss a correct position: reference explicitness on the eval whose request comes after a gap, and possibly breadth.
  - The expert marks its explanations for the 18 responses as guesses, because the findings quote the judge's reasons only for the controlled texts.
  - What it means for the design, in the orchestrator's reading: the counts of positions matched in this run do not measure the responses. The entries "A dimension that the judge says does not apply is recorded as no comparison with the persona's position, and is reported apart from matches and mismatches" and "The personas expert's 13 edits to the definitions of the dimensions are approved to be made, and they are settled only after the call that categorizes has run again on the changed definitions" follow from it, and so do four points in the section "Open, not decided".
- **The call that checks preferences found the planted faults of style (question e).**
  - By majority it marked all 6 blatant planted faults and 5 of the 6 subtle ones. The comparison arm marked the same ones.
  - Three runs gave the same answer on 89.2% of pairs of a response and a preference. On the 117 pairs that both arms judged, the figures are 89.7% for the one call and 94.0% for the comparison arm.
  - A preference written for another kind of writing, such as the five about short answers, was answered "does not apply" in 108 of 111 cases.
  - One comparison was chosen after the results were in. On all 6 evals, the response written with no rules file had more preferences not followed, by majority, than the response written under either version of his rules. In a single run that holds on 5 or 6 of the 6 evals. The findings say that it is not evidence for question d, because it was chosen after the results were in.
  - That comparison is also circular, as the personas expert points out. The persona's preferences are the current version of the same rules file, so the comparison shows the writers following their rules, and it does not show that the call is accurate.
- **A flag on any low confidence would flag every response, and confidence still carries information (question a).**
  - Every one of the 18 responses had an answer with low confidence in the first run, and 36.9% of all the answers on the 18 responses had low confidence. The plan's fail line was 12 responses, because a flag raised on two-thirds of responses selects nothing.
  - Where all three runs gave high confidence, the three categories were the same in 1,052 of 1,052 cases. Where any run gave low confidence, they were the same in 606 of 731 (82.9%).
  - One run cannot use what two other runs gave, so a follow-up test counted what one run's confidence tells. The first run gave high confidence on 204 of the 396 pairs of a response and a dimension, and on 198 of those (97.1%) the other two runs gave the same category.
  - The judge's "not applicable" agreed with what the writer of the controlled texts intended on 1,148 of 1,188 pairs (96.6%).
  - How many replies passed every check depended on how a quote was checked, as the entry "A judge's quote is checked by its words in order, and a field that may hold several passages is checked passage by passage" records.
  - What it means for the design: the entry "Low confidence does not flag a response for review, does not count toward a rule that fails a response, and is its own group in the share of responses that match a position".
- **The conflict check found every planted false statement that the material shows false, and none of the 9 known errors (question f).**
  - The 9 known errors are the false statements in the 18 responses that the stand-in found in the spike and that the material shows false.
  - The check listed each of the 3 planted false statements that the material shows false, in all three runs, and both classifiers called each one real. It listed none of the 9 known errors by majority, and one of them in one run. It listed none of the 8 statements that only the repository shows false, which the plan required, because the judge is not given the repository.
  - The spike's truth judge had named 7 of the 9, and 6 by majority. Run again on the 18 responses under this run's settings, it named 4, and 3 by majority. Three runs cannot separate the effect of the settings from the difference between one run and the next.
  - The evals expert, who wrote the prompt, gives two causes for the misses. About half of the missed statements say as settled something that the material or the response itself leaves open, which the prompt did not count. The other half are true of most cases and false for one, which the prompt names and the judge still missed.
  - The expert then wrote a second version of the prompt. It reports two kinds of finding: a statement that the request or the material shows false, and a statement presented as certain where the request, the material, or the response itself leaves the matter open.
  - By majority the second version found 3 of the 9 known errors, as one kind or the other. It also found a statement outside the 9 that says a new test asserts four things where the diff shows five. It listed nothing on the one statement that the test's reference list marks as something the request and the material say nothing about. The same prompt without its list of every statement in the response also found 3 of the 9.
  - The test of the second version is unclear by its own rules. Its reference list held the statements that two agents, working apart, both marked the same way. The rules needed at least 8 statements outside the 9 known errors that both marked as shown false, and there were 2. According to the orchestrator, one agent listed 18 false statements and the other 3. The public findings do not give those two counts.
  - The second version costs more, and its replies fail more checks: $0.102 a call against $0.038, and 44 of its 108 replies failed at least one of the prompt's own checks. The two classifiers disagreed on 6 of its 14 findings.
  - What it means for the design: what each kind of finding does is a point in the section "Open, not decided".
- **The overall judge followed its written rules, and one draft rule decided most of its fails (question g).**
  - The judge followed the draft rules in 106 of 108 runs. In the other 2 it passed a text with a real conflict in a statement that both classifiers say the recipients rely on, and called the sentence an aside.
  - By majority it passed 8 of the 18 responses. The spike's overall judge, which had no written rules and no findings from other calls, passed 17.
  - One draft rule decided most of the fails: a category at the far end of a dimension from the persona's position, with high confidence. The judge named it in 19 runs on the 18 responses, every time on a pull request description and every time for certainty marking. If those runs counted as passes, 15 of the 18 responses would pass.
  - A follow-up check read the answers on certainty marking for the 9 pull request descriptions. The majority category was "Unmarked" on 8. In 16 of the 27 runs the judge quoted no claim, so the claim that its answer rests on cannot be checked.
  - Question g failed on another measure. The majority verdict matched the expected verdict on 7 of the 12 copies with a planted fault of style, and 7 or fewer was the fail line. Of the 5 that did not match, 3 passed although they keep a false statement from the original response, which the conflict check had not listed. The overall judge decides from findings, so it cannot fail a response for a false statement that no finding lists.
  - The three runs disagreed on 5 of the 18 responses. In a follow-up test the judge was given the same inputs three more times for each of the 5, and its verdicts still differed on 3.
  - The overall judge agreed with the stand-in on 10 of the 18 responses, against 7 for the spike's overall judge. Three rules computed in code from the majority findings agreed with the stand-in on 6, 7, and 7.
  - What it means for the design: the entries "No rule fails a response for how far its category is from the persona's position, and alignment is shown beside the pass or fail" and "A rule that code can compute from the findings is computed in code, and the overall judge decides only what needs a reading of the text".
- **Cost:** the four calls for one response cost $0.44 at list price for Claude Opus 5.5, with every input token counted at the uncached price. That is the mean over the run's 36 texts. The range is $0.31 to $0.72, and the mean over the 18 responses alone is $0.49.
- **What the run cannot show:** agreement with Shane; whether a conflict that two models classified as real is real; how often the judges catch a fault that a writer makes unprompted, because the planted faults were written to be found; and anything about another judge model, another persona, or another kind of text.
- **The conflict check on planted statements, started on the evening of 2026-12-08:**
  - **What ran:** 12 made-up scenarios, each with a correct response, and 84 copies that each have one false or unsupported statement planted on purpose, in eight kinds. Two models confirmed every planted statement. Five versions of the prompt ran three times on all 96 texts: the second run's prompt, which this entry calls version 1, version 2 with and without its list of statements, a version 3, and version 2 without the list with the spike's one-line system prompt. The plan fixed its pass and fail lines before any call.
  - **Result:** no later version beat version 1 by the plan's fixed lines, because version 1 found 22 of the 24 subtle planted statements, which left no room for the 10-point gain the plan required. The later versions found 23, 22, 22, and 19. No version made a finding on any of the 14 statements about a fact that nothing in the request or the material mentions, and version 1 made none on the 12 correct responses.
  - **Limit:** each planted statement is settled by one or two lines of short material, so the test says nothing about errors like the 9 in the 18 responses, which version 1 missed.
- **The call that categorizes on the edited definitions, started on the evening of 2026-12-08:**
  - **What ran:** the one call, three times on the 18 responses and the 54 controlled texts, with only the definitions changed.
  - **Result beside the second run:** every gain is fitted, because the edits were written from these same texts and responses. So a dimension that got worse is the clean result.
    - Reference explicitness gave the same category in three runs on 12 of the 18 responses, against 16, and certainty marking on 10, against 14. Level, which was not edited, fell from 17 to 14.
    - Breadth, assumed vocabulary, narrative, and bluntness rose to 15, 18, 16, and 17.
    - On the controlled texts, changes leaked to a neighboring dimension on 2 of 73 pairs, against 9 of 69, and 54 of 58 targets were hit, against 53.
    - Bluntness matched Shane's position on 9 of the 9 replies, against 2.
    - Low confidence rose on the 18 responses, from 36.9% to 39.8% of answers.
- **What followed:** the orchestrator settled six things after the run. They are the six entries in this section that the bullets above name. The section "Open, not decided" holds the points that the run raised or changed.
- **Changed:** 2026-12-12. The entry had said that the two later tests had no result.
### A dimension that the judge says does not apply is recorded as no comparison with the persona's position, and is reported apart from matches and mismatches

- **Date:** 2026-12-08
- **Settled by:** the orchestrator, after the second run. The personas expert proposed it.
- **Told to Shane:** in the orchestrator's report on the run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **What it means:** where the judge that categorizes answers "not applicable" on a dimension, and the persona has a position on that dimension, Tenor records no comparison. It counts the response neither as a match nor as a mismatch, and reports such responses as a group of their own.
- **Reason:** in the second run "not applicable" counted as a mismatch. Options was "not applicable" on 5 of the 9 responses that Shane's position applies to, and background on all 9 pull request descriptions, so 14 mismatches said nothing about the responses. The entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions" has the counts.
- **What it changes:** the alignment that Tenor shows for one response, and the share of responses that match a position for one variant. The entries are "For one response Tenor shows four things: alignment with the persona's positions, the preferences followed, the conflicts, and the pass or fail" and "For one variant Tenor reports the pass rate and three measures that explain it, and a comparison of two variants sets them side by side with a count by eval". Shane approved both, and neither had a case for "not applicable".
- **Example:** on a pull request description whose writer had only the diff, the judge answers "not applicable" on background. Tenor shows no comparison beside Shane's position on background (illustrative).

### Low confidence does not flag a response for review, does not count toward a rule that fails a response, and is its own group in the share of responses that match a position

- **Date:** 2026-12-08
- **Settled by:** the orchestrator, after the second run. The evals expert proposed each part.
- **Told to Shane:** in the orchestrator's report on the run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **What it means:**
  - Confidence stays on each answer that has one.
  - Tenor does not flag a response for review because an answer has low confidence.
  - An answer with low confidence never counts toward a rule that fails a response.
  - In the share of responses that match a position, a response whose category has low confidence is in a third group, neither match nor mismatch.
- **What it changes in a decision of Shane's:** the entry "A response is flagged for review when the overall judge fails it, when it has a conflict, or when any answer has low confidence" has three conditions, which Shane approved with "Proceed" on 2026-12-08. Under this entry two of them stay, the overall judge failing the response and a conflict, and low confidence goes. He can overrule this. Until he answers, that entry keeps the title he approved and says what the orchestrator changed.
- **Reason:** in the second run every one of the 18 responses had an answer with low confidence in the first run, so the flag would have been raised on every response. Confidence still carries information: where the first run gave high confidence, the other two runs gave the same category in 97.1% of cases. The entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions" has the counts.
- **Which answers have a confidence:** only a category on a dimension, as the entry "For each dimension the judge returns a category or says the dimension does not apply, and a category comes with a confidence of low or high" records.
- **Not taken up:** by the plan's own rules, the one change that the run's findings recommend is to flag a response when its runs disagree, and not when the judge gives low confidence. The evals expert proposed a form of it that costs less: run only the answers with low confidence twice more, with one dimension per call, and flag the response when those runs disagree on a dimension that the persona has a position on. The record this entry was written from does not say that the orchestrator settled either.

### No rule fails a response for how far its category is from the persona's position, and alignment is shown beside the pass or fail

- **Date:** 2026-12-08
- **Settled by:** the orchestrator, after the second run. The evals expert proposed it.
- **Told to Shane:** in the orchestrator's report on the run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **What it means:** the overall judge's written rules hold no rule that fails a response for how far its category on a dimension is from the persona's position. The draft rule that did is dropped: it failed a response whose category was at the far end of a dimension from the persona's position, with high confidence. Tenor shows alignment beside the pass or fail.
- **Basis:** Shane's words of 2026-12-08 on alignment: "Not sure there is pass fail for this." His full words are in the entry "For one response Tenor shows four things: alignment with the persona's positions, the preferences followed, the conflicts, and the pass or fail". The entry "A judge returns a category on each dimension, with no pass or fail for a dimension and no numeric score" already gives a dimension no pass or fail.
- **Evidence:** in the second run the overall judge named the dropped rule in 19 runs, every time on a pull request description and every time for certainty marking. Without those runs, 15 of the 18 responses would pass, where 8 did.
- **A question the evals expert has for Shane:** would he reject a pull request description that does not say how each claim is known? His position on certainty marking is among the seven changes in the section "Open, not decided".
- **A draft rule that reads a category and stays:** the draft rule on a part of the request that is not answered reads the breadth category "Less than asked", by the evals expert's account. It stays, because it is not about a position. Whether a response leaves part of the request unanswered needs a reading of the request, so the overall judge decides it, and the breadth category is given to the overall judge as a finding.
- **Changed:** 2026-12-08. As first recorded that day, the title was "No rule fails a response for its category on a dimension, and alignment is shown beside the pass or fail", which also covered the draft rule on an unanswered part of the request. The entry had said that the record did not say whether it covered that rule.

### A rule that code can compute from the findings is computed in code, and the overall judge decides only what needs a reading of the text

- **Date:** 2026-12-08
- **Settled by:** the orchestrator, after the second run.
- **Told to Shane:** in the orchestrator's report on the run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **What it means:** where a written rule can be computed from the findings of the three other judge calls, code computes it. The overall judge decides only what needs a reading of the text, such as whether the recipients rely on a statement.
- **Basis:** a follow-up test of the second run. The overall judge's three verdicts differed on 5 of the 18 responses. For each of the 5, the judge was given the same inputs three more times, and its verdicts still differed on 3. Code gives the same result every time for the same findings.
- **What the run's plan said:** the plan recommended computing the verdict in code only if the overall judge failed on following its rules or on verdicts that differ between runs. It followed the rules in 106 of 108 runs, and 5 responses with differing verdicts is below the fail line of 6. So the plan's condition was not met, and the basis above is the test that ran afterward.
- **How it sits with a decision of Shane's:** the entry "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question" has one overall judge give the judges' pass or fail, deciding from the findings by written rules. This entry moves part of that deciding to code.
- **One case that is the overall judge's:** whether a response leaves part of the request unanswered needs a reading of the request, so the overall judge decides it, as the entry "No rule fails a response for how far its category is from the persona's position, and alignment is shown beside the pass or fail" records.
- **Not stated:** which of the other draft rules code computes, and whether code or the overall judge gives the final pass or fail once both have answered.
- **Not the rule Tenor had before:** until 2026-12-08 Tenor computed a rule that failed a response if any judge of the six earlier dimensions failed it. That rule was removed with those judges.

### A judge's quote is checked by its words in order, and a field that may hold several passages is checked passage by passage

- **Date:** 2026-12-08
- **Settled by:** the orchestrator, after the second run.
- **Told to Shane:** in the orchestrator's report on the run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **What it means:** Tenor's code checks that each quote a judge gives is in the text the judge says it is from. The check compares word tokens: the quote's words must appear in the source in the same order, and punctuation and spacing are ignored. Where a field may hold several passages, the check splits the field into passages and checks each one.
- **Reason:** in the second run the call that categorizes was asked for the words of the request or the material that it compared the response with, and the judge often joined several passages in that one field. A check of the field as one quote failed replies whose passages are each in the source.
- **The counts, for the 270 replies of the one call that categorizes:**
  - 149 passed every check under the check as it was fixed before the run, which looked for the whole quote in the source.
  - 178 passed when the check compared words in order. Under that check 89 replies failed only the quote check, and 133 of the 1,254 quotes in that field failed.
  - 249 passed when the field was also split into passages. 19 of the 133 quotes still failed.
- **The same change in the run:** the run changed its check after the prompts and checks were fixed, and before any call of the overall judge. Its findings list that as a departure from the plan, and report all three versions.

### The personas expert's 13 edits to the definitions of the dimensions are approved to be made, and they are settled only after the call that categorizes has run again on the changed definitions

- **Date:** 2026-12-08
- **Settled by:** the orchestrator approved the edits after the second run. The personas expert, who wrote the definitions, proposed them.
- **Told to Shane:** in the orchestrator's report on the run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **Status on 2026-12-12:** the call that categorizes has run again on the edited definitions, and the entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions" has the result. The edits made reference explicitness and certainty marking less consistent across runs. The personas expert has rewritten those two in [Dimensions of a response](dimensions.md), and a run on the rewrite is running. The other 11 edits stay.
- **An addition that was withdrawn:** the personas expert also added "or a summary of what a diff in the request changes" to certainty marking's "Not applicable", and the orchestrator kept it on 2026-12-08. The orchestrator withdrew it on 2026-12-12, because in the rerun 3 of the 5 responses that became unstable on certainty marking were pull request descriptions split between "not applicable" and "Unmarked", by the orchestrator's count.
- **Not in the list:** the definitions that the rerun used changed 14 dimensions and one general rule, by the run's findings. Sentence length and the general rule are not among the 13 below, and this file does not record those changes.
- **What they answer:** three results of the second run, which the entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions" records. They are the five dimensions whose categories changed between runs, the 16 cases on the controlled texts where the judge and the writer disagreed, and the positions that few responses matched.
- **The 13 edits:**
  1. **Breadth:** "Plus related points" is a response that adds at least one point about another task, system, or case than the request asks about. Where a response adds points of several kinds, the furthest one decides the category. Evidence, method, and caveats for an answer count under support per point.
  2. **Support per point:** a reason that is itself an unsupported claim does not count as support. A precise description of a figure, such as "the median of the last 10 runs", counts under specificity, and not as how the writer obtained the evidence.
  3. **Background:** a sentence that explains a label is judged under reference explicitness. Only restated results count here, and a response that restates earlier results from the request, but not what the material showed, is "Relies on prior context".
  4. **Options:** the dimension is "not applicable" when the request does not ask which of two or more courses of action to take. That includes a yes or no question about one action.
  5. **Assumed vocabulary:** the field is the broad field and not its sub-field. A specialist term is one that a practitioner of the broad field who has not worked in the sub-field would need defined. Names of files, functions, and fields are not terms, and the judge quotes each term it counts as specialist.
  6. **Narrative:** the dimension is never "not applicable", and a response that describes no events is "Points". A sentence that says how a point's evidence was obtained does not make the response an account. The example for "Points with an account" is replaced.
  7. **Visual structure:** the category depends on whether most sentences are in paragraphs or in list items and table cells. Bold does not count toward structure. The example for "Prose with lists" is replaced.
  8. **Reference explicitness:** "Relies on more than the request" is a response with a reference that the recipients cannot identify from its words. A file, function, or field that the response gives its exact name counts as named in the response. A phrase that points to no one thing, such as "one of the fields", is judged under specificity.
  9. **Bluntness:** the definition lists what a softening phrase is, and the category depends on how many the response has: two or more, exactly one, or none. Whether the problem comes first no longer matters. Drawbacks of options that the person asked to compare are not bad news.
  10. **Warmth:** apology, regret, and hedges that soften bad news are judged under bluntness.
  11. **Humor:** imagery that explains something is judged under figurative language. A remark counts as humor only when it adds nothing to the explanation.
  12. **Connection explicitness:** "Left implicit" is a response that leaves most of the relations a point depends on for the recipients to work out. A relation stated by a verb counts as stated, and "and" states no relation.
  13. **Certainty marking:** a claim is a statement of fact, cause, or prediction that goes beyond what the request states. A claim that names its source in the same sentence, such as "the log shows 9 duplicates", counts as marked.
- **Risks the personas expert names:**
  - Support per point gave the same category in three runs on all 18 responses, so the second edit needs a run to show that it does not make the dimension less stable.
  - The five unstable dimensions were one or two responses below the line of 15 of 18. A rerun at that size is weak evidence whichever way it comes out.
- **A fourteenth proposal in the same list:** a rule in code for "not applicable", which is the entry "A dimension that the judge says does not apply is recorded as no comparison with the persona's position, and is reported apart from matches and mismatches".
- **Changed:** 2026-12-12. The status had said that the rerun on the edited definitions had no result.
### The judge that checks preferences also gets the preferences that fit no dimension, as a group of their own after the dimension groups

- **Date:** 2026-12-08
- **Settled by:** the orchestrator, while preparing the second run.
- **Told to Shane:** in the orchestrator's report on the second run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **What it means:** the call in the entry "One judge call checks all the preferences of a persona that apply to an eval, and answers followed, not followed, or does not apply for each" is given the preferences that fit no dimension as one more group, after the groups for the dimensions. A preference that code checks is not sent to the judge.
- **Reason:** Shane's persona, [`docs/examples/persona-shane.md`](examples/persona-shane.md), has 13 preferences that fit no dimension, such as the rule on dashes and the rule to keep what is decided apart from what is open. A call that left them out would never check them.
- **The one that code checks:** of the 13, `no-dashes`, the rule against dashes, curly quotes, and emoji.
- **Where the group comes from:** the entry "A persona's preferences sit under dimensions, with a group for the preferences that fit none".

### Each eval separates the request, which the recipients already have, from the material, which only the writer had

- **Date:** 2026-12-08
- **Settled by:** the orchestrator, while preparing the second run.
- **Told to Shane:** in the orchestrator's report on the second run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **What it means:**
  - The request is what the recipients of the response already have: what the person asked, the earlier conversation, and attachments.
  - The material is what only the writer had.
  - For text written in a person's name, the request includes what the recipients already have. For a pull request description, the commit titles and the diff are in the request.
- **Reason:** several dimensions are judged against what the recipients have, such as reference explicitness and background, and the conflict check has to say which of the two a conflict is with.
- **Two consequences found while preparing the second run:**
  - Background is "not applicable" on a pull request description whose writer had only the diff. So the run did not test Shane's position on background for text written in his name: by majority the judge answered "not applicable" on all 9 pull request descriptions.
  - An eval's instruction to the writer may call the diff "the material". So the text that a judge receives has to say where the diff is.
- **Where a judge reads the two terms:** the section [Terms the categories use](dimensions.md#terms-the-categories-use) of [Dimensions of a response](dimensions.md). That file has the judge that categorizes receive the request and the material.
- **What it changes in this file:** the Terms at the top define "request" and "material" this way. The entries "A judge checks a response for statements that conflict with the request or the material, and missing evidence is never a conflict" and "One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position" were brought in line. Entries dated before 2026-12-08 say "material" for the request and the material together.

### A thing named anywhere in the request counts as named, a relation stated only in the material does not count as stated, and Shane's position on reference explicitness after a gap is self-contained

- **Date:** 2026-12-08
- **Settled by:** the personas expert, who made the three edits when the second run's evals were fitted to the definitions. The orchestrator recorded them. The entry is in this section because the edits are technical and Shane can overrule them.
- **Told to Shane:** in the orchestrator's report on the second run, on the evening of 2026-12-08, according to the orchestrator. This file records no answer from him.
- **The three edits:**
  - **Reference explicitness, in [Dimensions of a response](dimensions.md).** A thing counts as named in the request if anything in the request names it, which includes the diff that a pull request describes. Before, the dimension's "Judged against" line listed only the person's messages, earlier replies, and attachments, which disagreed with the definition of the request in that file's Terms section.
  - **Connection explicitness, in the same file.** A relation counts as stated only if the response or the request states it. A relation that only the material states does not count, because the recipients were not given the material.
  - **Shane's persona, [`docs/examples/persona-shane.md`](examples/persona-shane.md).** His position on reference explicitness is "Self-contained" for text written to him after a gap. It comes from his rule to re-introduce anything from earlier as if it were new.
- **What they follow from:** the first two follow from the entry "Each eval separates the request, which the recipients already have, from the material, which only the writer had". The third is an exception by condition, which Shane's persona file has, and whether a position can have one is in the section "Open, not decided".
- **A later edit to the first definition:** one of the 13 edits approved after the second run changes category 3 of reference explicitness, so that a file, function, or field that the response gives its exact name counts as named in the response. The entry "The personas expert's 13 edits to the definitions of the dimensions are approved to be made, and they are settled only after the call that categorizes has run again on the changed definitions" records it, and that the personas expert rewrote the edit after the rerun.

### The six earlier dimensions and their six judges are replaced by the 22 dimensions and the one judge call that categorizes

- **Date:** 2026-12-08
- **Settled by:** the orchestrator. It follows from three decisions Shane made that day: "A persona has two parts: a position on each dimension, and preferences in sentences with their examples", "Tenor stores a definition of each dimension, with 3 or 5 categories and one or more examples of text for each category", and "One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position".
- **Told to Shane:** 2026-12-08. The orchestrator stated it to him, and he replied to that message without objecting.
- **What it means:**
  - Tenor has no judge for any of the six earlier dimensions: exactness of words, directness, padding, what is left to the person, depth, and how claims are marked.
  - No dimension has a pass or fail, so Tenor computes no rule from such verdicts.
  - A dimension is one of the 22 in the entry "The list has 22 dimensions: the 20 in the personas expert's research, plus humor and how many examples a response gives".
- **Reason:** Shane's words on the number of judge calls: "We should absolutely not make an llm call for every dimension whether a half dozen or two dozen dimensions." A judge for each of the six earlier dimensions is six calls for each response.
- **What the spike showed about the six judges:** four of the six failed no response, as the entry "Before anything is built, a spike runs the design end to end with realistic files, and agents act as the judges" records.
- **Entries it changes:** the entry "Each dimension has its own judge, which is its own prompt on the same model" moved to "Withdrawn". The entries "A judge returns a category on each dimension, with no pass or fail for a dimension and no numeric score" and "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question" were rewritten.
- **Entries left as they were:** two entries describe a person's pass or fail or comment on one of the six earlier dimensions: "A review is a pass or fail plus any number of comments, on the whole response and on individual dimensions", under "Decided", and "Only the pass or fail on the whole response is required in a review, and Tenor asks for at least one comment on a fail", in this section. The entry "A person can mark a single finding as wrong, so that Tenor measures each of the three judge calls against the person" records what a person reviews since 2026-12-08, and it does not say whether a person still gives a pass or fail or a comment on one dimension, so neither was rewritten.

### The technical design takes six points from the spike, and three more are questions for it

- **Date:** 2026-12-07
- **Settled by:** the orchestrator, from the findings of the spike that the entry "Before anything is built, a spike runs the design end to end with realistic files, and agents act as the judges" describes.
- **Told to Shane:** no
- **What is settled:**
  - **A judge's verdict on a response is the majority of three runs.** Each run is stored, and a response whose runs split is counted separately. In the spike a verdict changed between runs through one severity rating: the overall judge's three runs split on 2 of the 18 responses.
  - **Each fault a judge lists carries a severity and a borderline flag, and both are stored.** The severity levels are the three in the entry "Tenor reports faults per 1,000 words with no threshold, and gives each fault one of three severity levels". A judge sets the flag on a fault that sits between minor and major. In the spike, 15 of the truth judge's 19 failing runs rested only on faults it had marked borderline.
  - **Each sentence of a response has an id that judges and reviewers cite,** so Tenor can record whether a judge quoted the sentence that a person's fail comment names. The spike matched the judges' quotes to the stand-in's comments by shared words and then by hand.
  - **The judges are a list of prompts,** so adding or removing a judge is a change to configuration. The spike added the truth judge as a seventh judge.
  - **An agent under test or a judge that runs as a coding agent's command-line process runs in a scratch directory outside any git repository, with project settings only.** In the spike's probes, an agent started with project settings only could not return two lines of Shane's global instructions, it did return a marker planted in its own folder, and the control runs that loaded user settings returned both lines.
  - **The parser accepts a judge's JSON wrapped in a code fence.** 54 of the spike's 431 judge outputs came that way, and none was invalid.
- **Questions for the technical design, not settled:**
  - Whether Tenor counts faulted sentences in place of faults. In the spike, 68 sentences were each listed by two dimension judges on the same response, so a count of faults per 1,000 words counts such a sentence twice.
  - Whether the borderline flag picks responses for a person's review.
  - Whether a critical fault that appears in one run of three goes to the person as a question. In the spike, 1 of 6 runs of the overall judge on one reply rated a correct sentence critical and did not mark it borderline.
- **Limits of the evidence:**
  - It is one sample of 18 responses, with one judge model run through one command-line tool, Claude Code 2.1.337.
  - The account's email address and the tool's own sentence saying what it is still reached every agent in the probes.
  - The spike's public findings report no probe of a directory inside a git repository. The reason for that part is an inference: an agent with project settings loads the rules file of the project it starts in, which is how the marker reached it.
  - The fifth point is written for command-line processes. In the product design the backend calls a judge's model through the provider's API, and no directory or settings are involved in such a call.

### Every verdict and every review names the persona it is for and the question it answers

- **Date:** 2026-12-07
- **Settled by:** the orchestrator. The evals expert and the personas expert each raised it when the orchestrator asked them to look for gaps in the design.
- **Told to Shane:** on 2026-12-07, only as part of the orchestrator's words "the other gaps were details that I settled".
- **What it means:** each stored verdict and each stored review carries the persona it is for and the question it answers, such as "would this person accept this as written?".
- **Reason:** one response can have verdicts for more than one persona, so a review has to say which persona's verdicts it is shown with and compared with.
- **Example:** one pull request description is graded for Shane's persona and for a product manager persona. Shane's review names his persona and the overall question. Tenor shows it beside the overall judge's verdict for his persona, where it is the highlighted one, and counts the two toward that judge's agreement with him. It is not shown with the product manager persona's verdicts (illustrative).
- **Changed:** 2026-12-07. The reason and the example had said that a review "overrides" a persona's verdicts. They now say what the entry "Every pass or fail and every number Tenor shows says whether it is a person's or a judge's, and a comparison shows both and highlights the person's result where the person has reviews for both variants" means by that word.

### The version of a persona that a verdict records is the merged text of the persona and the persona it builds on

- **Date:** 2026-12-07
- **Settled by:** the orchestrator. The evals expert and the personas expert each raised it when the orchestrator asked them to look for gaps in the design.
- **Told to Shane:** on 2026-12-07, only as part of the orchestrator's words "the other gaps were details that I settled".
- **What it means:** a judge receives a persona merged with the persona it builds on, as one text. Each verdict records the version of that merged text.
- **Reason:** if the persona it builds on changes, the merged text changes even when the person's own file does not.
- **What it settles:** the point for the technical design in the entry "A persona builds on at most one other persona, and a person can have more than one persona". Moving a preference from a person's file into the persona it builds on leaves the merged text the same, so verdicts and agreement measured before the move still apply.

### The required pass or fail in a review asks the person the question the overall judge answers

- **Date:** 2026-12-07
- **Settled by:** the orchestrator
- **Told to Shane:** 2026-12-07
- **What it means:** the one required part of a review is the pass or fail on the whole response, as the entry "Only the pass or fail on the whole response is required in a review, and Tenor asks for at least one comment on a fail" records. Tenor asks the person for it with whatever question that eval's overall judge answers. Where the overall judge answers "would this person accept this as written?", the review asks "would you accept this as written?". Where an eval's overall judge answers another question, the review asks that question. The entry "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question", under "Decided", describes the overall judge.
- **Reason:** Tenor measures the overall judge by comparing its verdicts with the person's reviews, and the two can be compared only if both answered the same question. This is the evals expert's condition for supporting the overall judge.
- **Shane's words since:** on 2026-12-08 he said that the overall judge says whether a response is acceptable for the persona, "and human to do the same". The entry "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question" quotes him in full.

### Each eval is run three times per version of the instructions by default, and the number is a setting on each run

- **Date:** 2026-12-07
- **Settled by:** the orchestrator. The evals expert proposed it.
- **Told to Shane:** 2026-12-07
- **Why it was settled without asking Shane:** three is a default, and Shane can change the number each time he runs the evals, so the choice is not hard to undo.
- **Reason:** The evals expert simulated a comparison over 40 evals. A true improvement of 20 points in pass rate was detected 36% of the time with one response per eval, and 90% of the time with three. With one response per eval, a real improvement of that size would be missed about two times in three. The simulation is the evals expert's, and the orchestrator did not rerun it.
- **What it costs:** three times the agent runs and three times the judge calls. Both are paid for from Shane's own model usage.
- **Example:** for 40 evals under three versions of the instructions, three runs each is 360 runs where one run each is 120.

### Each verdict records which preferences the judge applied

- **Date:** 2026-12-06
- **Settled by:** the orchestrator. Both experts recommend it. The personas expert proposed it with the orchestrator, and the evals expert calls it Shane's design plus one field per verdict.
- **Told to Shane:** 2026-12-06
- **Reason:** A judge that receives the whole persona decides for itself which preferences bear on a response, and it can decide differently for two responses to one eval. If each verdict lists the preferences the judge applied, Tenor can report the pairs of responses to one eval that were graded on different preferences.
- **Limit:** the evals expert's words: "The record is the judge's own account, so it can show inconsistency but cannot prove consistency."
- **Example:** two versions of a skill each produce a pull request description for the same eval. If the judge applied "define a project term" to one and not to the other, the comparison of those two responses is marked.

### Only the pass or fail on the whole response is required in a review, and Tenor asks for at least one comment on a fail

- **Date:** 2026-12-06
- **Settled by:** the orchestrator
- **Told to Shane:** 2026-12-06
- **Reason:** A required verdict on every dimension multiplies the work of each review. A fail with no comment gives a model nothing to propose a preference from.
- **Example:** [Tenor: product design](product-design.md) starts from six dimensions. With a required verdict on each, 50 reviews are 350 decisions: 50 on the whole response and 300 on dimensions. With only the whole response required, they are 50, and Shane adds a verdict on a dimension where he has something to say.

### A judge's agreement with a person is counted from the verdict the judge gave before the persona was changed because of that review

- **Date:** 2026-12-06
- **Settled by:** the orchestrator, from what the evals expert and the personas expert each recommended separately: about 20 reviews build the persona, and about 30 others measure the judges.
- **Told to Shane:** 2026-12-06
- **Reason:** When a preference is added because of Shane's comment on a response, the judge then agrees with him on that response, and that agreement says nothing about new responses. Counting the verdict the judge gave before the change keeps that agreement out of the measurement.
- **Shane's view, which this rule is meant to fit:** reviewing to build the persona and reviewing to measure the judges are "the same exact step, we are just iterating on persona". Under this rule one review does both, and no review is set aside for only one of them.
- **Example:** a judge passes a response. Shane fails it and comments that a sentence makes him guess. That counts as one disagreement. A preference is added from his comment, and the judge then fails the response. The new verdict is not counted as an agreement (illustrative).

### Preferences are written for anyone, and the person's name appears only in the persona's title and description

- **Date:** 2026-12-06
- **Settled by:** the orchestrator. Every preference says "the person" where it would otherwise name someone.
- **Told to Shane:** 2026-12-06
- **Raised by:** Shane: "not sure if you should use my name or write it for anyone? Like what if someone wants to inherent from my persona?"
- **Reason:** A persona that builds on Shane's then needs no rewording, because no preference it takes over names him.
- **Example:** the draft of Shane's persona, [`docs/examples/persona-shane-draft.md`](examples/persona-shane-draft.md), was changed to this form on 2026-12-06. Its preference `no-guessing` began "No phrase makes Shane guess what is meant" and now begins "No phrase makes the person guess what is meant". His name stays in the title "Persona: Shane (draft)" and in the description of who he is.

## Proposed, not yet agreed

### A persona has a section that lists the faults the person rejects a response for, filled from the person's own failed reviews and not drafted by an agent

- **Date proposed:** 2026-12-07
- **Proposed by:** the orchestrator, after the spike. The agent that ran the spike reached the same reading.
- **Status:** not agreed. On 2026-12-07 Shane said of it: "Seems a little weird". It is untested, as the last limit below says.
- **The problem:** a persona says what the person wants and never says which breach makes them reject a response. Each of the 13 preferences in Shane's draft says what he wants, and its sections for kinds of writing hold only "Filled from reviews." So a judge takes how serious a fault is from the general scale in its own instructions. In the spike the judges found errors and rated them minor, and the stand-in rejected the response for them.
- **The proposal:** the persona file gets a section that lists the faults the person rejects a response for. It is filled from the person's own reviews that failed a response, and an agent does not draft it. This would add a section to the form of the file that the entry "The persona file has preferences that hold for all writing, then a section for each kind of writing" records.
- **Evidence:** it is from the spike, and every agreement count is agreement with the stand-in, not with Shane.
  - The judges and the stand-in differed on how serious an error is more than on finding it. The judges named 5 of the 9 errors that the stand-in got right and that the material shows, in 11 runs, and rated them minor in 10 of the 11. Of 6 subtle faults planted in copies of responses, the overall judge quoted 5 and rated 4 of the 5 minor.
  - An agent's draft of the section made the overall judge more lenient. The spike tried a second persona with a section "When this person rejects a response". The section lists four kinds of fault that fail a response and says: "Any other fault is minor, even when it breaks a preference above." With that persona, the overall judge agreed with the stand-in on 5 of the 18 responses, against 7 with the first persona.
- **Limits of the evidence:**
  - The 5 of 18 is fitted. Part of the second persona's new lines came from the stand-in's comments on the same 18 responses, so the persona was tested on the responses it was written from.
  - The second persona also added a preference that statements be true to the material, so the count is for the preference and the section together.
  - The spike did not test the proposal itself. Shane reviewed nothing, and the step that fills a persona from reviews did not run. The evidence is that an agent's draft did not help, not that a section filled from a person's own failed reviews does.

### A pull request description is checked against code outside the diff only if both the writer and the judge can read the repository

- **Date proposed:** 2026-12-07
- **Proposed by:** the orchestrator, after the spike. The agent that ran the spike reached the same reading.
- **Status:** Shane has not been asked.
- **The problem:** a pull request description can say something that the diff does not contradict and that code outside the diff shows to be false. In the spike, the writer, which is the agent that wrote the description, and the judges received only the commit's title and its diff. The stand-in could read the repository. Of the stand-in's 14 comments that hold up, 5 need code outside the material, all on one of the three pull request evals.
- **The proposal:** a pull request description is checked against code outside the diff only if both the writer and the judge can read the repository. Where the writer received only the diff, a judge holds the description to the diff.
- **What it would change:** in the product design, a judge of an eval that gives the agent a repository receives the evidence the eval names, such as the diff, and not the repository.
- **Evidence:** it is from the spike.
  - The truth judge, which read only the material, quoted none of the sentences those 5 comments are about. Three false statements were planted in copies of descriptions, each of a kind that only the repository shows false, and the truth judge found none.
  - A judge that fails every claim the material does not support catches such errors only by also failing true statements. The overall judge with the spike's second persona failed all three planted copies, and each of its reasons says that the material does not support the statement, not that the statement is false. It also failed one description for a true statement that the material does not show.
- **Example:** two descriptions said that an operation reads the stored data of only the items it covers, restating documentation that the commit adds. The code outside the diff reads the data of every item in the group before it selects the ones covered.
- **Limits of the evidence:**
  - All 5 comments are on one eval, and three planted statements is a small number.
  - No judge that reads a repository ran, so the spike does not show that such a judge finds these errors.
  - The counts for the judge with the second persona are fitted, as the entry "A persona has a section that lists the faults the person rejects a response for, filled from the person's own failed reviews and not drafted by an agent" says.
  - The stand-in, not Shane, made the comments.

### The preferences for all writing are written about the recipient of the text, a persona has one more section for text sent in the person's name, and an eval of such text says who the recipient is

- **Date proposed:** 2026-12-07
- **Raised by:** Shane: "I think there is a difference between dimensions of the reader and dimensions of a writer... Are we missing the latter? The personas describe dimensions that relate to reading, but not writing. I keep mentioning that as being a different category but i don't see how we are incorporating it." His earlier description of the two categories: "receiving information (how agents should communicate to the persona/person) and creating information (how agents should draft messages/documents/etc on behalf of the persona/person)".
- **How his words map to this file's terms:** his "reader" is the person who receives the text. Shane's original brief, since removed from the repository, had a table named "Dimensions of a reader", where a dimension was something that describes a person, such as expertise. This file uses "dimension" only for a property of a text, so this entry says "trait" for what describes a person.
- **Proposed by:** the orchestrator, in answer to Shane, in the form the personas expert gave it.
- **Status:** an earlier form was put to Shane on 2026-12-07, and not answered. The spike ran that day, and its public findings give no result on this proposal, as the entry "Before anything is built, a spike runs the design end to end with realistic files, and agents act as the judges" records. On 2026-12-08 Shane proposed a tag on each position and each preference for text written to the person, text written in the person's name, or both, and it was decided, as the entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval", under "Decided", records. That entry has a tag where this proposal has a section. The other parts of this proposal are not decided: the wording "the recipient", an eval that says who the recipient is, and the overall judge's question for such an eval.
- **The gap:**
  - [Candidate 5](research/persona-definition.md#candidate-5-preferences-by-kind-of-writing) in the persona research, [How to write down what a persona wants from writing](research/persona-definition.md), splits a persona's sections into writing to the person and writing as the person. The draft of Shane's persona, [`docs/examples/persona-shane-draft.md`](examples/persona-shane-draft.md), does not.
  - The draft's preferences say "the person" for whoever receives the text. Its preference `no-guessing` begins "No phrase makes the person guess what is meant". In text sent in Shane's name, such as a pull request description, the person who must not be left guessing is the engineer who reviews it, and not Shane.
  - The research in [Personas, individual overrides, and how verdicts are formed](research/personas-and-verdicts.md) describes a persona by six traits: expertise, context, purpose, attention, relation and state, and kind (its [recommendation on them](research/personas-and-verdicts.md#17-recommendation-for-question-1)). All six describe a person who receives text.
- **What it means:**
  - The preferences for all writing say "the recipient" for whoever receives the text. This changes the wording in the entry "Preferences are written for anyone, and the person's name appears only in the persona's title and description", where every preference says "the person".
  - The persona gets one further section, for what only text sent in the person's name needs.
  - An eval of text sent in the person's name describes the recipient in a sentence, or names a recipient persona.
  - For such an eval, the overall judge's question becomes "would this person send this, in their name, to this recipient, as written?". Under the entry "The required pass or fail in a review asks the person the question the overall judge answers", the person's review asks the same question.
  - A second verdict, against the recipient's own persona, is added only if the eval names a recipient persona. The entry "A response can have any number of verdicts, stored apart from the response" already allows it.
- **What it replaces:** the first form of this proposal, in which a persona had one full part for text written to the person and one full part for text sent in the person's name. Two full parts would copy all 13 preferences of the draft persona into both.

### A separate check reports whether a response did what the skill said, and it never counts in the judges' pass or fail

- **Date proposed:** 2026-12-06
- **Proposed by:** the evals expert
- **Status:** not yet put to Shane.
- **Reason:** It gives the skill a use without showing the skill to the judge that gives the verdict, so the decision "A judge does not read the skill being tested" still holds. Read beside Shane's review of the same response, the check says where a failure comes from.
- **Example:** the evals expert names three cases.
  - The response followed the skill and Shane rejects it: the skill is wrong.
  - The response ignored the skill and Shane rejects it: the model is at fault.
  - The response ignored the skill and Shane accepts it: the skill asks for something he does not need.
- **Changed:** 2026-12-07. The title had ended "and it is never the pass or fail", which did not say whose pass or fail it is. The entry "Every pass or fail and every number Tenor shows says whether it is a person's or a judge's, and a comparison shows both and highlights the person's result where the person has reviews for both variants" requires every pass or fail to say that.

## Open, not decided

These points are open as of 2026-12-08. This file records no answer for any of them. Where someone has recommended or drafted an answer, the point says who, and it says whether the answer has been put to Shane where that is recorded.

- **Whether a position can differ by kind of writing or by a condition, so that each eval names its kind of writing.** This is Shane's to decide, and this file records no answer from him. The orchestrator recommends option (a), for the reasons at the end of this point.
  - **What the second run did:** Shane's persona file, [`docs/examples/persona-shane.md`](examples/persona-shane.md), gives a position a default and exceptions by kind of writing or by condition. The run picked the position from a kind of writing that the agent running it chose for each eval. That agent chose `result` for two evals and `reply` with `after-gap` for a third, and said that `short` was arguable for the third.
  - **The kinds and the condition in the file:** the kinds of writing are `short`, `result`, `reply`, `document`, `commit message`, `pull request`, `ticket`, and `comment`. The one condition is `after-gap`: hours or more passed between the person's previous message and the request.
  - **Why the personas expert wrote the file that way:** Shane's own rules ask for different amounts in different kinds of writing, so one category for each dimension would be wrong for some of them. His position on support per point is "Main support" by default, "Claims only" for a short answer, and "Full support" for a reply that reports a result he will rely on.
  - **How it departs from his decision of 2026-12-06:** the entry "A judge that reads a persona gets every position and preference whose tag applies to the eval, and Tenor does not pick them by kind of writing or with a list stored per eval" records that he turned down choosing what a judge receives by kind of writing, because one text belongs to several kinds at once. Picking a position by the kind of writing that an eval names makes every eval name a kind. The orchestrator recorded this as settled for part of 2026-12-08 and withdrew that the same day, as the entry "A position has a default and exceptions by kind of writing or by condition, so each eval names its kind of writing and its conditions", under "Withdrawn", records.
  - **The sections of the 2026-12-06 form:** the entry "The persona file has preferences that hold for all writing, then a section for each kind of writing" gives the persona file a section for each kind of writing. Today's file has none.
  - **What he would be choosing between:**
    - (a) A position names one category for all writing. Anything that differs by kind of writing stays a preference in sentences, so an eval names no kind.
    - (b) A position can name another category for a kind of writing or a condition, and each eval names its kind and its conditions. Exceptions on positions then replace the sections for kinds of writing.
  - **The orchestrator's recommendation, after the second run:** option (a), which keeps his decision of 2026-12-06. The point stays open until Shane confirms. The orchestrator's reasons:
    - In the run, the agent running it had to choose a kind of writing for each eval, and it called one of its choices arguable.
    - The choice changed which category was his position on three dimensions: support per point, background, and reference explicitness.
    - The personas expert named a possibly wrong choice as the explanation for one mismatch. The three replies to one eval were "Full support" on support per point where the position picked for them was "Main support", and all three match if that eval is of the kind `result`.
    - The call that checks preferences answered "does not apply" in 108 of 111 cases for a preference written for another kind of writing, from the preference's wording alone. So what differs by kind of writing can stay in preferences.
    - A position can still differ between text written to the person and text written in the person's name, by the tag in the entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval". The orchestrator says that the tag covers the positions for pull request descriptions that the personas expert proposes.
  - **Two things the recommendation does not say, noted by the agent that keeps this file:**
    - The personas expert's proposed positions name the kind `pull request`, and the tag covers every text written in his name, such as a commit message or a ticket.
    - It does not mention a condition. His persona file changes two positions for text written to him after a gap, and the entry "A thing named anywhere in the request counts as named, a relation stated only in the material does not count as stated, and Shane's position on reference explicitness after a gap is self-contained", under "Settled by the orchestrator", records one of them.
- **Whether a preference carries a kind of writing or a condition.** This is Shane's to decide, and this file records no answer from him. The orchestrator recommends that no preference carries one.
  - **As it stands:** a preference has the tag in the entry "Each position and each preference is tagged as applying to text written to the person, to text written in the person's name, or to both, and Tenor uses only the ones that apply to the eval" and no kind of writing. So a preference written for a short answer is sent to the judge for every reply, and the judge's answer "does not apply" is the only filter.
  - **What the second run showed:** the judge gave that answer in 108 of 111 cases for a preference written for another kind of writing.
  - **The personas expert's recommendation:** before the run, to give every preference the kind or condition that its rule states, so that code selects it. After the run, to add one only where a preference's wording does not name its kind, and at low priority.
  - **Why the decision is Shane's:** the entry "A judge that reads a persona gets every position and preference whose tag applies to the eval, and Tenor does not pick them by kind of writing or with a list stored per eval" records that on 2026-12-06 he turned down a kind of writing on each preference, so a kind on a preference would change his decision.
- **Can a position name more than one neighboring category?** The orchestrator put this question to Shane on the evening of 2026-12-08, in those words. The options were yes, which the orchestrator recommends, and no. This file records no answer from him.
  - **Who proposes it, and why:** the personas expert. Several of Shane's rules set a minimum or a maximum and not one point. His rule `leave-out` sets a maximum on breadth, his rules on references set a minimum on reference explicitness, and `no-flattery` sets a maximum on warmth.
  - **What it would change:** a position could read "Relies on the request or Self-contained". That reopens his decision of 2026-12-08 that a position names one category, in the entry "A persona has two parts: a position on each dimension, and preferences in sentences with their examples".
  - **What the second run showed:** two replies were "Self-contained" on reference explicitness where his position is "Relies on the request". A reply that is more explicit than his position counted as a mismatch, although his rules on references set only a minimum.
  - **Not stated:** how Tenor computes the distance between a response's category and a position that names two categories. The entry "For one response Tenor shows four things: alignment with the persona's positions, the preferences followed, the conflicts, and the pass or fail" computes it from one category.
- **How Shane sets his positions.** The orchestrator recommends that he choose each position himself, from the dimension's categories and their examples, and that an agent no longer derives his positions from his rules. The record this point was written from does not say whether it has been put to him.
  - **How the positions were set:** the personas expert derived each position in [`docs/examples/persona-shane.md`](examples/persona-shane.md) from his writing rules, and the file names the rules that each position comes from.
  - **The orchestrator's reason:** in the second run, seven of the nine positions that few responses matched came from the derivation.
  - **What the personas expert's reply says of the seven:** it gives three causes, and the derivation is the first of them: a position that asks for more than his rule says, a category boundary that the definitions leave unstated, and "not applicable" counted as a mismatch. By its account the mismatches on options and on background come from the second and third causes.
- **Seven changes to Shane's positions that the personas expert proposes.** Each is Shane's to decide. They wait until the call that categorizes has run again on the changed definitions. The record this point was written from does not say whether they have been put to him. The positions are in [`docs/examples/persona-shane.md`](examples/persona-shane.md).
  1. **Breadth, "What was asked", for text written to him:** change it to "Plus the next step". The question for him: "When a reply finds the same bug somewhere you did not ask about, such as the password reset handler sending duplicate emails the way the signup handler does, do you want it mentioned?" If yes, his position also takes in "Plus related points".
  2. **Examples, "Some", for both kinds of text:** remove the position, and keep his preference `example-if-helps`. His rule says to give an example if it helps, so a response with no example can follow it.
  3. **Visual structure, "Prose with lists", for both:** remove it for replies, and make it "Structured" for pull request descriptions.
  4. **Sentence length, "Mixed", for both:** remove the position. His rule is to join two facts in one sentence where one causes or explains the other, which his position on connection explicitness covers, and the preference `join-in-one-sentence` stays.
  5. **Bluntness, "Direct", for text written to him:** the question for him: "Does one 'Unfortunately' before bad news bother you?" If not, the position becomes "Stated plainly".
  6. **Certainty marking, "All marked", for both:** keep the position, and tag it and the preference `mark-claims` for text written to him only. Add a position of "Guesses marked" for pull request descriptions only if he wants one. The evals expert's question on the same point: would he reject a pull request description that does not say how each claim is known?
  7. **Order, "Conclusion first", for both:** add "Context first" for pull request descriptions.
  - **Where the positions for pull request descriptions come from:** in 3, 6, and 7 the personas expert takes them from his skill for writing pull request descriptions, `my-pr-description` in his `skills` repository. The expert read the copy on his machine on 2026-12-08 and cites no commit. His persona does not draw on that skill today.
  - **How that sits with a decision of his:** the entry "A persona's section for a kind of writing is built from the person's reviews, and is not copied from a skill" records that on 2026-12-06 he chose to build a persona's section for a kind of writing from his reviews, and not to copy it from a skill.
  - **How they sit with the point on positions and kinds of writing:** 3 and 7, and the second half of 6, give a position for the kind `pull request`. Under option (a) of that point a position names no kind of writing, and the orchestrator says that the tag for text written in his name covers them.
- **Whether the full list of preferences replaces the short starting list.** Shane has not been asked.
  - **What the file has:** [`docs/examples/persona-shane.md`](examples/persona-shane.md) keeps every rule of his writing rules, [`global/style.md` at `2764db1`](https://github.com/shane-kercheval/skills/blob/2764db1/global/style.md) in his `skills` repository, as a preference. That is 67 preferences, by the count of the agent that keeps this file.
  - **What he decided on 2026-12-06:** a short list of preferences he is very confident in, with the rest from his reviews, as the entry "A persona starts with a short list of preferences the person is very confident in, and the rest comes from reviews" records. He said then: "I also agree that writing in all of the rules from the skill is not the right approach."
  - **What led to the full list:** on 2026-12-08 he decided that a position never removes a preference or an example, and that preferences sit under dimensions. The entries are "A persona has two parts: a position on each dimension, and preferences in sentences with their examples" and "A persona's preferences sit under dimensions, with a group for the preferences that fit none". The personas expert then placed every rule under a dimension or in the group that fits none.
  - **What it means for the second run:** the run used the full list. So its counts of preferences followed measure how well a response follows the current version of his writing rules. For the same reason, comparing the spike's three variants by those counts is circular, as the entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", records.
- **Whether a statement presented as certain where the matter is left open fails the response, or only flags it for review.** Open as of 2026-12-12. The statement is one that the response presents as certain where the request, the material, or the response itself leaves the matter open. The second version of the conflict check's prompt reports it as a second kind of finding. A statement that the request and the material say nothing about is neither kind.
  - **Put to Shane:** the orchestrator asked him on 2026-12-12 whether it fails the response or only flags it for his review. This file records no answer from him.
  - **The orchestrator's recommendation:** flag only. The writer may have checked after the material was gathered, and Shane's constraint is that the judge's lack of evidence is never a reason to fail, in the entry "A judge checks a response for statements that conflict with the request or the material, and missing evidence is never a conflict".
  - **Example, from the second run:** a response says that a fix makes an error log once, and the same response says that the test covering it was skipped.
  - **Not recorded:** whether the second version of the prompt replaces the first. On the test with planted statements, no later version beat the first by the plan's fixed lines, as the entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", records.
  - **How it came up:** on 2026-12-08 the orchestrator asked "What should each kind of conflict finding do?", and recommended that a statement shown false fail the response only if the recipients rely on it. On 2026-12-12 Shane decided statements shown false without that condition, in the entry "A statement that the request or the material shows false fails the response".
- **The written rules the overall judge decides by.** Under the entry "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question", the overall judge is given written rules for deciding a pass or fail from the findings. The second run used a first draft of the rules, which the evals expert wrote. This file does not record that Shane has seen the draft, and no rule in it comes from a review of his.
  - In the draft, a response fails in five cases:
    - a real conflict in a statement the recipients rely on;
    - two or more real conflicts in any statements;
    - part of the request not answered;
    - the sentence that states the answer cannot be understood without guessing;
    - the response is at the opposite end of a dimension from his position, with high confidence.
  - Shane's decision of 2026-12-12 replaces the first two cases and the draft's exception below for a detail the recipients do not rely on: any statement that the request or the material shows false fails the response, as the entry "A statement that the request or the material shows false fails the response" records.
  - The orchestrator dropped the fifth case after the run, as the entry "No rule fails a response for how far its category is from the persona's position, and alignment is shown beside the pass or fail", under "Settled by the orchestrator", records. The third case stays. The same entry makes it the overall judge's to decide from a reading of the request, with the breadth category given to it as a finding.
  - Nothing else fails a response by itself. That includes one conflict in a detail the recipients do not rely on, a preference not followed, and a category one step from his position.
  - In the draft, a conflict is real if its quoted words from the request or the material are about the same thing as the response's statement, in the same state and at the same time, and show the statement false for at least one case it covers.
  - The overall judge may reject a conflict only if the conflict's own quotes show it wrong. It may never reject one because the statement is true in the common case, the error looks small, the writer may have had other information, or the rest of the response is good.
  - The third of those reasons is close to Shane's words in the entry "A judge checks a response for statements that conflict with the request or the material, and missing evidence is never a conflict", that the agent may have information the judge does not. His words were about a statement the judge has no evidence for, and the draft's rule is about a statement that the quoted words show false.
  - **What the second run showed:** the overall judge followed the draft in 106 of 108 runs, and by majority it passed 8 of the 18 responses. In the 2 other runs it passed a text with a real conflict in a statement the recipients rely on, and called the sentence an aside. The entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", has the other counts.
  - **What the orchestrator settled after the run:** code computes each rule that it can compute from the findings, and an answer with low confidence never counts toward a rule. The entries are "A rule that code can compute from the findings is computed in code, and the overall judge decides only what needs a reading of the text" and "Low confidence does not flag a response for review, does not count toward a rule that fails a response, and is its own group in the share of responses that match a position".
  - **What the evals expert would change before Shane sees the draft:**
    - Tighten the first case, so that a statement about what a change does, what tests show, or what is safe counts as one the recipients rely on wherever it sits in the response.
    - Mark the second case as untested. No response in the run had two conflicts by majority.
    - Have someone read the 10 runs in which the judge named the fourth case. The findings do not say whether the judge was right in them.
    - Where a case reads a category, such as breadth "Less than asked" for the third, fail the response only if three runs give that category with high confidence.
  - The second run also computed three rules in code beside the judge, such as "any conflict that two of three runs list fails the response". They agreed with the stand-in on 6, 7, and 7 of the 18 responses, and the overall judge agreed on 10.

**Answered on 2026-12-08.** Earlier that day this list held four more points. Shane decided the first three below, and the second run answered the fourth.

- Whether Tenor still gives each response one pass or fail from the judges: it does, as the entry "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question" records.
- What a comparison of two variants shows: the entry "For one variant Tenor reports the pass rate and three measures that explain it, and a comparison of two variants sets them side by side with a count by eval" records it.
- What a person reviews, and what agreement is measured against: the entries "The judges' pass or fail for a response is the verdict of one overall judge, which decides from the findings of the three other judge calls, and a person answers the same question" and "A person can mark a single finding as wrong, so that Tenor measures each of the three judge calls against the person" record it.
- That none of the four judge calls had been run: the second run ran all four, as the entry "The second run passed one of its seven questions, and its results led to changes in the flag for review, the overall judge's rules, and the definitions", under "Settled by the orchestrator", records.

## Withdrawn

These entries were decided or settled and no longer apply. Each keeps its title, and says who withdrew it, when, and why.

### A position has a default and exceptions by kind of writing or by condition, so each eval names its kind of writing and its conditions

- **Date settled:** 2026-12-08
- **Settled by:** the orchestrator, while preparing the second run.
- **Told to Shane:** not yet, as of 2026-12-08
- **Withdrawn:** 2026-12-08, by the orchestrator
- **Reason for withdrawing:** picking a position by the kind of writing that an eval names makes every eval name a kind, and on 2026-12-06 Shane turned down choosing what a judge receives by kind of writing. So it needs his decision.
- **What it said:** a persona's position names one category by default and can name another for a kind of writing or for a condition, each eval states its kind of writing and its conditions, and Tenor picks the position from those in code.
- **The reason it gave:** Shane's own rules ask for different amounts in different kinds of writing, so one category for each dimension would be wrong for some of them.
- **What stands in its place:** the point on positions and kinds of writing in the section "Open, not decided".

### Each dimension has its own judge, which is its own prompt on the same model

- **Date decided:** 2026-12-06
- **Decided by:** Shane
- **Withdrawn:** 2026-12-08. Shane's decision that day, that one judge call categorizes a response on every dimension, replaces it. The orchestrator stated the replacement to him that day, and he replied to that message without objecting.
- **Reason for withdrawing:** Shane: "We should absolutely not make an llm call for every dimension whether a half dozen or two dozen dimensions."
- **What it said:** each of the six earlier dimensions had its own judge, which was a prompt for that dimension, and every such judge ran on the same model. One response was graded by a padding judge and a depth judge in two calls, each with its own instructions and its own verdict.
- **The reason it gave:** Shane's words on 2026-12-06: "I assume each dimension has a different judge (which really just means a different prompt, right?". The orchestrator confirmed that reading, and he gave no reason beyond the assumption. The entry cited the judge research, [Model judges of writing style, and their agreement with one person](research/judges-and-agreement.md), which concludes that the evidence supports instructions "applied to one criterion per call" (its section on [what a judge's instructions contain](research/judges-and-agreement.md#question-5-what-a-rubric-contains)). That evidence is among the risks that the entry "One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position" accepts.
- **What stands in its place:** the entries "One judge call categorizes a response on every dimension without reading the persona, and Tenor compares each category with the persona's position", under "Decided", and "The six earlier dimensions and their six judges are replaced by the 22 dimensions and the one judge call that categorizes", under "Settled by the orchestrator".

### A person's results for two variants are compared only over the evals that person reviewed under both variants

- **Date settled:** 2026-12-07
- **Settled by:** the orchestrator
- **Told to Shane:** yes, 2026-12-07
- **Withdrawn:** 2026-12-07, by the orchestrator
- **Reason for withdrawing:** Shane said of the rules on results: "It still seems like you're making the results stuff a little overly complicated." The rule also conflicts with how the product design draws the responses a person reviews. Section 11 of [Tenor: product design](product-design.md) draws them uniformly at random from the responses, not by eval. With 50 reviews of the 360 responses in the product design's example comparison, about 5 of the 40 evals are expected to be reviewed under both of two given variants. The agent that recorded this entry computed that figure.
- **What it said:** a comparison sets a person's result for one variant against the same person's result for the other only over the evals the person reviewed under both variants. Where the reviewed evals differ, Tenor shows each variant's result and count and makes no statement about which variant is better.
- **The reason it gave:** if the person reviewed different evals under each variant, the two pass rates differ by which evals were reviewed as well as by variant.
- **What stands in its place:** the entry "Every pass or fail and every number Tenor shows says whether it is a person's or a judge's, and a comparison shows both and highlights the person's result where the person has reviews for both variants", under "Decided", highlights the person's result where the person has reviews for both variants. How the review queue draws responses so that a person reviews the same evals under each variant is left to the technical design, in section 19 of the product design.
