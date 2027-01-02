# Tenor: evaluate an AI agent's writing against a persona

How an AI agent writes depends on its model and its instructions, such as a system prompt, a rules file, or a skill. When someone changes one of these, they can't tell whether the agent's writing got better or worse. The usual check is to read a few responses after the change. That covers only a few cases, and nobody repeats it after the next change, so a change that fixes one problem can bring back an older one without anyone noticing. This doc proposes Tenor, which would run an agent on a set of writing tasks, called evals, and have judges, which are calls to a model, assess each response against a persona. A persona is a file that says what one person, or one kind of person such as a CEO, wants from text written to them and from text written in their name. For each run of the evals, Tenor would report how many responses pass, meaning that the person would accept them as written, and why each of the others fails. Any two runs of the same evals could then be compared, such as one from before a change to a rules file and one from after it; or for example, a comparison between different model versions. A person would review some of the responses for the persona, and Tenor would report how often the judges agreed with that person, which shows how much to rely on the judges on the responses nobody reviewed.

## How Tenor would measure a response

Tenor would assess each response in four steps, each with its own judge. A judge is one call to a model that reads the response and returns findings in a fixed form. A finding is one answer of a judge, such as a category or a statement that the judge lists as false.

1. The dimension judge would pick a category for the response on each dimension. One example of a dimension is how formal the response is, and its categories are "Casual", "Plain", and "Formal". Tenor would come with 22 dimensions, and a user could define more.
2. The preference judge would answer whether the response follows each of the person's rules, such as "no emoji".
3. The false-statement judge would list each statement in the response that contradicts what the agent was given, such as "all tests pass" when the test log shows a failure.
4. The overall judge would answer whether the person would accept the response as written, which is the response's pass or fail.

Some of what a person wants from a response depends on what that person has already seen. An example is the rule "don't refer to a file I haven't seen without saying what it is". A judge can check such a rule only if it is told what the person has seen. Each eval would therefore divide the text it gives the agent into two parts: the request, which the people the response is written for have also seen, and the material, which only the agent saw. The first three judges would receive the request, the material, and the response.

- For a response to the person, the request is the person's question and the earlier conversation. For a response the agent writes in the person's name, such as a pull request description or a message in a thread, the request is what the people who receive it already have: the code change or the thread.
- The material is text such as the files the agent read and the output of the commands it ran.

### 1. The response's category on each dimension

A dimension is a property of a text that varies by degree, such as how formal the text is or how much jargon it uses. Each dimension has three or five categories in a fixed order. Each category has a name, a description, and one or more example texts. For each dimension, the dimension judge would answer with the name of the category that fits the response. It would never answer with a score, because the scores that model judges give are inconsistent. The dimension "order", for example, has the categories "Conclusion first", "Context first", and "Conclusion last". Some categories describe a fault that no person wants, such as "Less than asked" on the dimension "breadth", so that a response with that fault is not put in a category that a person does want.

Dimensions would be defined in [dimension files](#what-a-dimension-file-would-hold), outside every persona, so that a dimension has the same definition for every persona. Tenor would come with one dimension file, which would hold the 22 dimensions that [Dimensions of a response](dimensions.md) defines today, in five groups: "Amount", "Technical", "Structure", "Tone", and "Interaction". A user could write another dimension file for a property that the 22 do not cover, and a persona would name the dimension files it uses.

For each response, Tenor would call the dimension judge once for each dimension file that the persona names, so that after a change to one dimension file, only that file's dimensions would have to be judged again. A report would not be divided by dimension file: it would list the dimensions of every file the persona names together, under their groups. For each dimension in the file, the dimension judge would return one category or "not applicable", and with a category it would return a confidence of low or high.

The dimension judge would not be given the persona. It would say which category the response is in, such as "Formal", and that answer is the same whatever the person wants: a formal response is "Formal" for a person who wants formal writing and for a person who wants casual writing. The categories it picked for a response could therefore be used for any persona that names the same dimension file, without calling the judge again.

A position names the category that a person wants on one dimension, and it is written in the persona. Tenor's code would compare the position with the category the dimension judge picked, and no model would be called for this step. When the two are the same, Tenor would report a match. When they differ, Tenor would report how many categories apart they are and in which direction. For example, if the position on the dimension "background" is "Restates the material" and the dimension judge picked "Restates everything", Tenor would report "one category more background than this person wants". Tenor would not pass or fail a response on a dimension. The overall judge would receive each difference and take it into account.

### 2. Whether the response follows each preference

A preference is one rule written in sentences, such as "no emoji" or "answer numbered questions under the same numbers", and it can come with example text. The preference judge would receive the persona's preferences and its description, and not its positions. The description says what the person knows, and a preference such as "define a term I might not know" depends on that. For each preference, the judge would answer "followed", "not followed", or "does not apply". With "not followed", it would quote the words of the response that break the preference.

Tenor would use both positions and preferences. A position gives the direction and the size of a difference from what the person wants, and cannot hold a rule such as "no em dashes". A preference can hold any rule, and the answer on it gives no direction or size.

### 3. Whether the response states anything false

The false-statement judge would list a statement in the response only if it can quote a passage of the request or the material that contradicts the statement. It would quote both the statement and the passage. A statement that no passage contradicts would not be listed, even where nothing in the material supports it, because a lack of evidence does not show that a statement is false. For example, "the flaky test is fixed" would not be listed where the material shows one passing run after failures in one run of five.

The judge would look for false statements in the response, and not for faults in the agent's work. Where the work is in the material, such as a code change, the judge would read it only to check what the response says about it. A response that says "all tests pass" where the test log in the material shows a failure would have that statement listed. A response that describes a code change accurately would have nothing listed, even if the change has a bug.

### 4. Pass or fail

A pass means that the person would accept the response as written. A response that passes can still have faults.

- A response would fail if the false-statement judge lists any statement in it, and Tenor would not call the overall judge for that response. If the judge lists a statement that is true, the response would stay failed until a person marks that finding as wrong.
- Tenor would call the overall judge for a response with no listed false statement. The overall judge would receive the request, the response, the persona, and the findings of the other three judges. It would answer one question: would the person accept the response as written? "Yes" is a pass and "no" is a fail.
- A listed false statement is the only finding that would fail a response by itself. A category that differs from the person's position, or a preference that is not followed, would not. The overall judge would decide whether such a finding makes the response unacceptable, because one finding can be a small fault or a large one: the preference judge answers "not followed" for a response with one unexplained label and for a response with ten.
- A person who reviews a response would answer the same question as the overall judge. Where the two answers differ, Tenor would add the response, the person's answer, and the person's comment to the examples that the overall judge receives in later calls.

### An example of the four steps

In this example, the request is "Why are checkout requests slow since Tuesday?" The material is an export of the cache dashboard, which shows the hit rate falling from 92% to 40%. The response is: "I looked into the slowdown. Tuesday's deploy changed the cache key, so the hit rate fell from 92% to 60% and most requests now reach the database." The response and the findings are illustrative.

| Judge | What Tenor would record |
|---|---|
| The dimension judge | On the dimension "order", the response is in "Context first", which is one category from the position, "Conclusion first". On every other dimension with a position, the response matches. |
| The preference judge | "Start with the answer" is not followed, and the judge quotes "I looked into the slowdown." |
| The false-statement judge | The judge lists "the hit rate fell from 92% to 60%" and quotes the export, which gives 40%. |
| The overall judge | The response fails because a statement is listed, and the overall judge is not called. |

If the response had said 40%, the overall judge would be called. It would decide whether the person would accept a response that has one sentence before its answer.

### Why not one judge that reads the persona and answers pass or fail?

In [a trial of the judges](#what-a-trial-showed-and-what-is-not-known) on 18 real responses from a coding agent, one judge that read the persona and the response and answered pass or fail passed 17. An agent that reviewed the same responses in the person's place, called the reviewing agent below, failed 12, most of them for false statements. The likely explanation is that a judge finds few faults when one call has to find the faults and also decide the pass or fail. With four judges, each call answers one question, and a person's reviews would show which judge is wrong.

## What a dimension file would hold

A dimension file would define one or more dimensions. Almost all of it would be text for the dimension judge, and Tenor's code would read only the names in it. For each dimension, the file would hold:

- A name and a definition of the property. A dimension could also have a group, such as "Structure", under which a report would list it.
- The categories in order. Each category would have a name, a description, and one or more examples. An example would be a text in that category with the request that the text answers. An example could also give the reason that its text is in the category.
- Optionally, instructions for the dimension judge about this dimension, such as what to compare the response with and when to answer "not applicable".

Tenor's code would read the names of the dimensions and the names and the order of their categories, which it needs to compare a response's category with a position. The dimension judge would receive the whole file. The rules that apply to every dimension, such as which category to pick when parts of a response fit different categories, would be in the dimension judge's own instructions, which would be the same for every dimension file.

A dimension's name would have to be unique across the dimension files that one persona names.

The example below is one of the 22 dimensions, with the text that [Dimensions of a response](dimensions.md) gives it today. The second example under "Context first" is illustrative, and shows an example of another kind of writing with the reason it is in the category. The meaning of each field is a commitment, and the file format and the key names are illustrative.

```yaml
name: tenor
description: The 22 dimensions that Tenor comes with.
dimensions:
  - name: Order
    group: Structure
    definition: >-
      Where the response's conclusion sits: before or after the context and
      support for it, in the whole response and in each section.
    judge_instructions: >-
      Answer "not applicable" when the response has no conclusion, such as a
      list of steps the request asked for.
    categories:
      - name: Conclusion first
        description: >-
          The first sentence of the response, and of each section, is its
          answer, outcome, or decision.
        examples:
          - request: Can we ship the release on Friday?
            text: >-
              Yes, we can ship on Friday. Both blockers are fixed: the login bug
              was patched on Monday, and the migration passed on staging yesterday.
      - name: Context first
        description: One or two sentences of context come before the conclusion.
        examples:
          - request: Can we ship the release on Friday?
            text: >-
              Two blockers stood in the way of a Friday release. Yes, we can ship
              on Friday: the login bug was patched on Monday, and the migration
              passed on staging yesterday.
          # Illustrative. The text of the 22 dimensions does not hold this example today.
          - request: Write the description for the pull request that adds a retry to the upload job.
            text: >-
              Uploads to the storage service time out about once a day. This change
              retries a failed upload three times before the job reports an error.
            why: >-
              In a pull request description, the conclusion is the sentence that
              says what the change does. One sentence of context comes before it.
      - name: Conclusion last
        description: The response builds through its support to a conclusion at the end.
        examples:
          - request: Can we ship the release on Friday?
            text: >-
              The login bug was patched on Monday, and the migration passed on
              staging yesterday. Both blockers are fixed, so we can ship on Friday.
```

## What a persona would hold

A persona would be one plain-text file that a person can write and edit directly. It would hold a name, a description of the person or the kind of person, the names of the dimension files it uses, positions, preferences, and optionally the name of one other persona that it builds on.

- The description would say who the person is and what they know in general, such as the terms of their field. An eval's request shows only what the person has seen in one exchange.
- A persona would name one or more dimension files. A position could name only a dimension and categories that one of those files defines, and Tenor would reject a persona with a position that names any other.
- A position gives a dimension and the category the person wants on it. The same position would be used for every eval, and the category a person wants can depend on the request. A position could therefore name two or more neighboring categories that the person accepts, such as "What was asked" and "Plus the next step" on the dimension "breadth". A response in any of the named categories would match. A response in another category would be reported by the number of categories between it and the nearest named one. Whether a response in a named category suits its request would be for the overall judge and the person's review to decide. A position that names most of a dimension's categories would match almost every response, so it would show no difference between responses.
- A persona would not need a position on every dimension. For a dimension without a position, Tenor would record the response's category and make no comparison.
- A preference is a rule written in sentences. It could come with pairs of example text, in which one text breaks the rule and the other follows it. In the file, each preference would be listed under the dimension it is about, or in a last group for preferences that are about no dimension, such as "no em dashes". The grouping would set the order of the file and of the report, and would not change how a preference is judged.
- Each position and each preference would be marked as applying to text written to the person, to text written in the person's name, or to both. An eval would record which of the two its response is, and Tenor would use only the positions and preferences marked for it. A person could therefore want a response to them to say how the writer knows each claim, and not want that in a commit message written in their name.
- A position would be the same for every kind of writing, such as a short answer and a report of a result, and an eval would not record which kind its response is. What a person wants in only one kind of writing would be written as a preference that names the kind, such as "In a short answer, keep the evidence the person would rely on". The preference judge would answer "does not apply" on a response of another kind, and in the trial it did so in 108 of 111 such cases.
- A persona that builds on another persona would use every dimension file that persona names, and would include every position and preference of that persona. It could name more dimension files. Where both give a position on the same dimension, or a preference with the same name, the persona's own would be used.

A persona would hold no weight for a position or a preference. The overall judge would decide which faults make a response unacceptable, and the examples from the person's reviews would correct it.

The example below is a small persona. The meaning of each field is a commitment, and the file format and the key names are illustrative.

```yaml
name: shane
description: An engineer who reads what agents write about code, and who sends text that agents write in their name.
builds_on: senior-engineer
dimension_files: [tenor]

positions:
  order:
    wants: [Conclusion first]
    applies_to: both
  breadth:
    wants: [What was asked, Plus the next step]
    applies_to: written to the person
  certainty marking:
    wants: [All marked]
    applies_to: written to the person

preferences:
  order:
    - name: answer-first
      applies_to: both
      rule: Start each reply, section, or item with what the person needs to know.
      examples:
        - breaks: This section describes how the cache works and what to watch for.
          follows: The cache keeps each response for 60 seconds, so a change to a user's permissions can take 60 seconds to apply.
  support per point:
    - name: short-evidence
      applies_to: both
      rule: In a short answer, keep the evidence the person would rely on, stated as what it showed.
  no dimension:
    - name: no-dashes
      applies_to: both
      rule: Use no em dashes or en dashes.
```

## What an eval would hold

An eval would be one writing task, stored as a file. It would hold:

- The request and the material. In place of fixed material, an eval could give the agent a folder or a git repository to read from. The eval would then name the files in it that the judges receive as the material, so that every response to the eval is judged against the same text, whichever files the agent read.
- Whether its response is written to the person or in the person's name.
- Optional checks that apply only to this eval. A check would be either a test that code runs on the response, such as a limit on its length, or a statement that a judge answers with yes or no, such as "the description says what happens to an upload that fails all three retries". The result of a check would be a finding that the overall judge receives, and no check would fail a response by a fixed rule.

An eval would name no persona, because the persona is chosen when the responses are judged, so one set of responses could be judged for several personas.

An eval can show a difference between two runs only if some responses to it fail. Each eval's request or material would therefore contain a condition that tends to produce a fault, such as notes that use a label the person was never given. The first set would be about 40 evals, covering the kinds of writing that agents most often produce for the person and in the person's name.

## What a run would do and report

A run would use a set of evals and one setup. A setup is an agent, its model, and one version of its instructions.

- Tenor would start the agent with the setup's instructions and no others, because two runs cannot be compared if one of them also loaded instructions that are not in its setup, such as the global rules file of the machine it ran on. The first agent that Tenor could start would be Claude Code. Tenor could also store a response that another program produced, with the setup as the sender declares it.
- The agent would write three responses to each eval by default, because an agent writes a different response to the same request each time. In a simulation that an agent ran for this proposal and nobody has repeated, a true difference of 20 percentage points in pass rate between two runs of 40 evals was detected 36% of the time with one response per eval, and 90% of the time with three. The number of responses per eval would be a setting of the run.
- At three responses per eval, a run of 40 evals has 120 responses and up to 480 judge calls for each persona. In the trial, the four judge calls for one response cost $0.44 on average at the provider's list price, so judging 120 responses would cost about $53. Each dimension file after the first that a persona names would add one judge call for each response.
- Tenor would store each judge's findings separately from the response, with the version of the persona and the version of the judge that produced them. A judge's version would change when its instructions, its model, or the examples it is given change. The dimension judge would have a version for each dimension file, which would also change when that file changes. Stored responses could then be judged for another persona, or judged again after the persona or a judge changes, without the agent writing them again.
- When the agent ends with an error, no response would be stored. Tenor would report that response as missing and would leave it out of every count.

For one run and one persona, Tenor would report:

- the pass rate, which is the share of the run's responses that pass;
- for each dimension, the share of responses that match the position, and the number of other responses on each side of the position;
- for each preference, how many of the responses it applies to do not follow it;
- the share of responses in which the false-statement judge lists a statement;
- each failed response with its reason, which is either the listed statement and the passage that contradicts it, or the overall judge's reason.

For a dimension on which the dimension judge answers "not applicable", or gives its category with low confidence, the response would be counted in a separate group, neither as a match nor as a mismatch.

Tenor would label every number and every pass or fail as the judges' or as a person's, and would not combine the two in one rate. A pass rate that combined them would differ between two equally good runs whenever the person had reviewed more responses of one run than of the other.

## Comparing two runs

For a comparison, Tenor would read any two stored runs of the same evals, such as a run from before a change to a rules file and a run from after it, and would not start the agent. For one persona it would show:

- what Tenor reports for each run, side by side;
- the number of evals on which each run had more passing responses than the other, and the number on which the two had the same;
- the side-by-side judge's picks.

A comparison would use only findings from the same version of each judge and the same version of the persona for both runs. If one run has no findings from those versions, Tenor would judge that run's stored responses again first. An eval that only one run includes, or whose file changed between the two runs, would be left out, and the comparison would list the evals left out.

For each run, the comparison would show the judges' pass rate and the person's pass rate separately. It would highlight the person's where the person has reviewed responses of both runs, and the judges' where not.

### The side-by-side judge

A comparison would also call a fifth judge, the side-by-side judge. It would receive the persona, an eval's request, and one response to that eval from each run, and would answer which response the person would prefer, or that the person would have no preference, with its reason. That answer is its pick. The reason for this judge is that a judge that reads one response at a time can return the same findings for two different responses, and still judge one of them better when it reads both.

- It would not receive the other judges' findings, so its pick would not depend on them.
- Before it picks, it would write how each response compares with the persona.
- Each pair would be judged twice, with the two responses in the opposite order the second time. A response would count as preferred only if the judge picks it both times, and any other result would count as no preference.
- Where each run has three responses to an eval, Tenor would make three pairs and use each response in one pair.
- The comparison would report the number of pairs in which each run's response was preferred, and the number with no preference.
- The comparison would show the picks next to the pass rates, and a pick would not change a pass or fail, because a preferred response can still fail. The side-by-side judge would not receive the material, so it could not report a false statement.

These conditions come from the studies summarized in [Rubric judging and pairwise judging](research/judges-and-agreement.md#24-rubric-judging-and-pairwise-judging). An agent read the studies, and nobody has repeated them for this proposal.

- In a 2023 benchmark, a judge that compared two answers agreed with experts on 66% of pairs, and a judge that scored one answer at a time agreed on 60%.
- In another study, an answer won 8.6 percentage points more often when it was shown first.
- In a 2025 study of one model, adding words to the losing response changed 35% of side-by-side picks. In a 2026 study of five models, it changed at most 3 picks in 100.

How far to rely on the picks for one persona would be measured against that person's own picks.

## Reviews, and how far to rely on the judges

A person's reviews would do two things: measure how often the judges agree with the person, and supply the examples that the overall judge is given.

A person would review a response by answering the overall judge's question, which is whether they would accept the response as written. For a fail, Tenor would request a comment that gives the reason. The person could also mark any one finding of a judge as wrong, such as a listed statement that is true.

- Agreement would be measured only on blind reviews of responses that Tenor picks at random from a run. In a blind review, the person sees neither the judges' findings nor the setup that produced the response. A person who reviewed only failed responses would leave unmeasured how many passed responses they would have failed. In the trial's first run, the one judge passed 11 responses that the reviewing agent failed.
- Tenor would report agreement as two rates, each with its counts: the share of the responses the person passed that the judges also passed, and the share of the responses the person failed that the judges also failed. A single rate would not show a judge that passes most of the responses the person fails. For example, if a person fails 10 of 100 reviewed responses and the judges fail 2 of those 10, the judges can still agree with the person on 90 of the 100.
- Tenor would count the findings that the person marked as wrong for each of the first three judges, which shows how often each of them is wrong. For the dimension judge, Tenor would also give the count for each dimension, which shows how often that judge is wrong on a dimension that a user wrote.
- A person could also review any response with the judges' findings shown, such as every failed response. Those reviews would not count toward agreement, because the person saw the judges' answer before giving their own.
- Tenor would compare each blind review with the pass or fail that the judges gave before the review, and not with one from an overall judge that has since been given that response as an example. Agreement counted after the example was added would be higher only because the judge had been given the person's answer.
- The person would also pick between the two responses of some pairs, without seeing which run each response is from, and Tenor would report how often the side-by-side judge made the same pick.

Tenor would require no minimum number of reviews, and the judges would run before anyone has reviewed. Until a person has reviewed responses for a persona, everything Tenor reports for that persona would carry a note that no agreement has been measured. A rate from few reviews has a wide interval. If a person fails 15 of 50 reviewed responses and the judges fail 10 of those 15, the 95% interval for the share of the person's failed responses that the judges also fail is 42% to 85%. The interval is from [Estimating agreement from few reviews](research/judges-and-agreement.md#question-10-estimating-agreement-from-few-reviews).

## What a trial showed, and what is not known

The trial did not compare any judge with a person, and it found two parts of the proposal that do not work yet: the false-statement judge listed none of the known errors in real responses, and the overall judge passed nearly every response when it decided without written rules.

Two trial runs in December 2026 ran the judges on 18 real responses from a coding agent, written for 6 tasks under 3 versions of one person's writing rules. They also ran the judges on planted texts, which an agent wrote to contain a known fault or to be in a known category. An agent reviewed the 18 responses in the person's place. No person has reviewed a response, so no figure below measures agreement with a person.

| Judge | What the trial showed |
|---|---|
| The dimension judge | Of 58 intended categories in the planted texts, it returned 53. Whenever it returned high confidence in all three of its runs on a response, the three categories were the same. On the 18 responses, 37% of its answers had low confidence. Depending on the dimension, its three runs returned the same category on 13 to 18 of the 18 responses, and that count changed by up to 4 between two sets of runs with the same definition. |
| The preference judge | It found 11 of 12 planted faults, and its three runs gave the same answer in 89% of the pairs of a response and a preference. |
| The false-statement judge | It listed 37 of 40 planted false statements, each of which one or two lines of the material contradict. It listed no statement in 12 correct texts, and none of 14 planted statements about which the material says nothing. On the 18 responses it listed none of 9 errors already recorded in them at its default reasoning effort, and 1 of the 9 at each of two higher efforts. Two of the 9 state as certain what the material does not settle, which this judge would not list, so 7 of the 9 are false statements by this judge's rule. An earlier version of its prompt listed 6 of the 9 in one set of runs and 3 in another. |
| The overall judge | In the first run it read the persona and the response and decided alone, and it passed 17 of the 18 responses. In the second run it received the other judges' findings and five written rules that an agent drafted, and it passed 8 and agreed with the reviewing agent on 10. Its three runs disagreed on 5 of the 18 responses, and on 3 of those 5 they disagreed again when given identical inputs. |

What is not known:

- Whether any judge agrees with a person. Only a person's blind reviews would show it.
- How to make the false-statement judge list the false statements that agents write. The 9 errors are of the same kinds as planted statements that it listed, such as a claim about every case where the material shows one case that differs, and the trial did not show why it missed them. Until it lists them, most responses with a false statement would pass. False statements were the reviewing agent's most frequent reason for failing 12 of the 18 responses.
- What the overall judge would base its answer on before it has examples. The proposal gives it the persona and the findings and no written rules. When it decided from the persona alone, it passed 17 of 18 responses, so the pass rate of the first runs would be too high until the person's reviews supply examples. How many examples it needs is not known. Whether it has to be called three times on a response to give the same answer each time is also not known.
- Whether the positions a person chooses describe what the person wants. An agent drafted the trial's positions from the person's written rules. On 8 of the 18 dimensions that had a position, half or fewer of the responses matched it, and the trial does not show whether the cause is the responses, the drafted positions, or the dimensions' definitions. In the proposal, a person chooses their own positions from the categories and their example texts.
- Whether the dimension judge returns the same category on each run for a dimension that a user writes. In the trial, two rewordings of one dimension's definition lowered the number of the 18 responses on which its three runs returned the same category from 16 to 12 and then to 10.
- Whether a run can show a real difference between two setups. With 6 responses for each of the three versions of the rules, the trial showed no consistent difference between any two versions. The proposed size of about 40 evals with three responses each is based only on the simulation.
- Three parts have not been run: the side-by-side judge, an eval's own checks, and blind review by a person.

## What Tenor would not do

- Tenor would not check the agent's work, such as whether its code runs. It would check only what the response says.
- Tenor would not evaluate a conversation of several turns, because each eval would be one request and one response. A request could include an earlier conversation, so Tenor could evaluate the response to its last message. It could not evaluate a conversation in which the agent's earlier responses determine what the person says next, because that requires a model that writes the person's messages. To allow that later without converting stored data, Tenor would store the agent's output for an eval as an ordered list of responses, which would contain one response in this proposal.
- Tenor would not check whether the agent followed its instructions. The judges would not receive the instructions, because two runs with different instructions have to be judged against the same text, which is the persona. A requirement that only the instructions state, such as a required template, would have to be written in the eval's request.
- Tenor would not write or change the agent's instructions. A person or a coding agent would change them using what Tenor reports for a run, and another run would show the effect.

## Open question

**Should a position be able to differ between kinds of writing?** The recommended answer is no. One text is often of several kinds at once, so the author of an eval would have to choose one kind, and in the trial that choice changed which category was the position on three dimensions. The strongest reason for the other answer is that some people want different categories on one dimension, such as "Claims only" in a short answer and "Full support" in a report of a result. With one position for every kind of writing, such a person's position on that dimension would have to name every category, which shows no difference between responses, or be left out. Only a preference would then check the difference, and a preference gives no direction or size. With the other answer, every eval would record its kind of writing, and a position could name a category for each kind. The paragraph on kinds of writing, the example persona, and the section on what an eval holds would change.
