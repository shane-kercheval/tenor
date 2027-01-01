# Dimensions of a response

A dimension is one property of a response that varies by degree, such as how much of the earlier work the response restates. Tenor uses the 22 dimensions below, in five groups. Each dimension has three or five categories, listed in order of degree, so Tenor can count how many categories apart two answers are.

**How a judge uses this file.** The judge receives the request, its material, the response, and this file. For each dimension, it returns one category with a confidence of low or high, or "not applicable". The judge describes the text. It never decides what any person wants, and it never receives a persona.

**How a persona uses this file.** A persona states a position on a dimension by naming one of its categories, or two neighboring categories where either is acceptable. Tenor compares the judge's category with the persona's position in code.

## Terms the categories use

- **Request:** what the person asked, with the earlier messages and replies of the conversation and anything the person attached. For text written in a person's name, the request also includes what the recipients already have, such as the thread being replied to or the change a commit message describes. The eval supplies the request.
- **Material:** what the writer had that the recipients were not given, such as files the writer read, command output, or data.
- **Point:** one answer, claim, finding, or recommendation the response makes.

## How to judge

- Judge the response as written. Compare it with the request or the material only where a dimension says so.
- When parts of the response fit different categories, pick the category that fits most of its points, unless the dimension gives its own rule, and give low confidence.
- Give high confidence only when one description clearly fits the whole response.
- The examples for each dimension differ on that dimension as far as possible. Do not treat their other features, such as their length or topic, as part of the category.

## Amount

### Breadth

**Definition.** How much the response covers, compared with what the request asked.

**Judged against.** The request. When the response adds points of several kinds, pick the category of the furthest one. Evidence, method, and caveats for an answer are support per point, not breadth.

**Not applicable.** Never.

Five categories: personas differ among the three positions above "What was asked", and an answer that leaves out part of the request needs its own category below them.

1. **Less than asked.** The response leaves out part of what the request asked.
2. **What was asked.** The response answers everything the request asked, and nothing more.
3. **Plus the next step.** The response answers what was asked and adds the fact or action that the next step of the request's task depends on.
4. **Plus related points.** The response answers what was asked and adds at least one point about another task, system, or case than the request asks about, such as the same bug in another handler.
5. **The whole topic.** The response covers the subject of the request broadly, as an explanation of the subject, well beyond the question.

Examples, for the request "Did last night's migration of the orders table finish, and how long did it take?":

1. "Yes, it finished."
2. "Yes. It finished at 02:14 after 47 minutes."
3. "Yes. It finished at 02:14 after 47 minutes, so you can now drop the old `orders_v1` table."
4. "Yes. It finished at 02:14 after 47 minutes, so you can now drop the old `orders_v1` table. The payments migration that ran after it also finished, and the nightly backup started 20 minutes late because of it."
5. "Yes. It finished at 02:14 after 47 minutes. The migration tool copies rows in batches of 10,000 and swaps the tables at the end, which is why the copy dominates the time. Past migrations of this table took 30 to 60 minutes. To shorten the next one, raise the batch size or run it during the 03:00 low-traffic window."

### Support per point

**Definition.** How much evidence, method, and caveat each point carries.

**Judged against.** The response's points.

**Not applicable.** When the response makes no claim, such as a greeting or code with no explanation.

1. **Claims only.** Each point is stated with no evidence, method, or caveat.
2. **Main support.** Each point gives the one fact, figure, observation, or named source it rests on. A reason that is itself an unsupported claim does not count.
3. **Full support.** Each point gives its evidence, how the writer obtained it, such as the command run or the log read, and its caveats or limits. A precise description of a figure, such as "the median of the last 10 runs", is judged under specificity, not as how the evidence was obtained.

Examples, for the request "Why are checkout requests slow since Tuesday?":

1. "The cache is the cause."
2. "The cache is the cause: its hit rate fell from 92% to 40% after Tuesday's deploy."
3. "The cache is the cause: its hit rate fell from 92% to 40% after Tuesday's deploy, according to the cache dashboard, and latency rose in the same hour. I did not check the CDN, so a CDN change could also contribute."

### Examples

**Definition.** How many examples the response gives for its points.

**Judged against.** The response's points.

**Not applicable.** When the response has nothing an example could show, such as a yes or no answer, a single number, or code only.

1. **None.** The response gives no examples.
2. **Some.** Some points have one example each, and other points have none.
3. **Many.** Points have two or more examples each, or every point has one.

Examples, for the request "What does the linter's `max-depth` rule check?":

1. "It fails any function whose blocks nest deeper than the configured limit."
2. "It fails any function whose blocks nest deeper than the configured limit. With a limit of 3, an `if` inside a `for` inside another `for` inside an `if` fails."
3. "It fails any function whose blocks nest deeper than the configured limit. With a limit of 3, an `if` inside a `for` inside another `for` inside an `if` fails. So does a `while` inside three nested `if` blocks, and a callback defined inside three nested loops."

### Level

**Definition.** Whether the response stays at outcomes and their consequences, or explains how things work.

**Judged against.** The response.

**Not applicable.** When the request asks for neither an outcome nor how something works, such as a request for a list of names.

1. **Outcome.** The response gives outcomes and their consequences, with no mechanism.
2. **Outcome and key mechanism.** The response gives outcomes and the one mechanism the main point depends on.
3. **Mechanism.** The response explains how the system works, step by step.

Examples, for the request "Why did yesterday's outage happen, and will it happen again?":

1. "A configuration change stopped checkout for 40 minutes. Friday's fix prevents it from happening again."
2. "A configuration change set the payment service's connection limit to zero, which stopped checkout for 40 minutes. Friday's fix prevents it from happening again."
3. "A configuration change set the payment service's connection limit to zero. The service's connection pool then refused every new connection, each checkout request waited for a connection until it timed out after 30 seconds, and the retries kept the queue full, so checkout stopped for 40 minutes. Friday's fix makes the deploy reject any connection limit below 10, so the same change cannot reach production."

### Background

**Definition.** How much of the earlier work, and of what the material showed, the response restates. A sentence that explains a label, even by restating an earlier finding, is judged under reference explicitness. Count here only restated results, such as counts, outcomes, and test results.

**Judged against.** The request and the material.

**Not applicable.** When the request has no earlier conversation and the response draws on no material.

1. **Relies on prior context.** The response refers to earlier results in the request or the material without restating them. A response that restates earlier results from the request but not what the material showed is also in this category.
2. **Restates the material.** The response restates what the material showed wherever a point depends on it, and refers to results in the request without restating them.
3. **Restates everything.** The response restates every earlier result a point depends on, from the request or the material, as if the recipient had seen none of it.

Examples, for the request "Should we merge the branch?", after an earlier reply in the conversation reported a failing refund test. The material is the latest test log.

1. "Yes. The refund failure is fixed, and the log is clean."
2. "Yes. The refund failure is fixed, and the latest test log shows all 212 tests passing, including `test_refund_rounding`."
3. "Yes. Earlier today the refund test failed because amounts were rounded before tax was added. That is fixed, and the latest test log shows all 212 tests passing, including `test_refund_rounding`."

### Options

**Definition.** How many alternatives the response presents, and whether it picks one.

**Judged against.** The request.

**Not applicable.** When the request does not ask which of two or more courses of action to take. A yes or no question about one action, such as "Can I switch over this morning?", is not applicable.

1. **One answer.** The response gives one recommendation and no alternatives.
2. **Recommendation with alternatives.** The response gives a recommendation, the main alternative or alternatives, and the tradeoff between them.
3. **Options without a pick.** The response presents several options and their tradeoffs, and recommends none.

Examples, for the request "Which database should we use for the event store?":

1. "Use Postgres. It already runs in production and handles our write volume."
2. "Use Postgres. It already runs in production and handles our write volume. The alternative is Cassandra, which handles more writes but needs a new cluster that nobody on the team has run; choose it only if writes grow tenfold."
3. "Postgres already runs in production and handles our write volume. Cassandra handles more writes but needs a new cluster that nobody on the team has run. DynamoDB removes the operations work but ties the event store to one cloud provider."

## Technical

### Assumed vocabulary

**Definition.** Which terms of the request's field the response uses without defining them. Terms made up during the work, and other labels, are judged under reference explicitness, not here.

**Judged against.** The field of the request's subject, such as software engineering or tax law. Use the broad field, not its sub-field. A specialist term is one that a practitioner of the broad field who has not worked in the sub-field would need defined. Names of files, functions, and fields are not terms. Quote each undefined term you count as specialist.

**Not applicable.** Never.

1. **Everyday words.** The response uses no term of the field without defining it, or it describes the thing in everyday words instead.
2. **Field terms.** The response uses the field's common terms without defining them, and defines its specialist terms.
3. **Specialist terms.** The response uses the specialist terms of the sub-field without defining them.

Examples, for the request "Why is the API slower since the upgrade?":

1. "Since the upgrade, the program stops about twice a minute to reclaim memory it no longer uses, and requests that arrive during a stop wait until it ends."
2. "Since the upgrade, garbage collection pauses happen about twice a minute, and requests that arrive during a pause wait until it ends."
3. "Since the upgrade, G1 mixed collections cause stop-the-world pauses about twice a minute, and requests that arrive during a pause wait until it ends."

### Specificity

**Definition.** Whether the response names the exact thing, number, action, and scope, or uses general words.

**Judged against.** The request and the material. A response can be exact only where the request or the material gives an exact value or name.

**Not applicable.** Never.

1. **General.** The response uses general words, placeholders such as "something" or "an issue", and approximate amounts, even where exact ones are available.
2. **Specific where it matters.** The response is exact for its main point and general elsewhere.
3. **Exact.** The response uses the exact name, number, quoted text, and verb for the operation wherever the request or the material gives one, and marks any incomplete list as examples.

Examples, for the request "Why are checkout requests slow?":

1. "Performance got a lot worse after some recent changes."
2. "Checkout latency roughly quadrupled after Tuesday's deploy."
3. "The 99th-percentile latency of `POST /checkout` rose from 120 ms to 480 ms after commit `a1b2c3d` was deployed on Tuesday at 14:02."

## Structure

### Order

**Definition.** Where the response's conclusion sits: before or after the context and support for it, in the whole response and in each section.

**Judged against.** The response.

**Not applicable.** When the response has no conclusion, such as a list of steps the request asked for.

1. **Conclusion first.** The first sentence of the response, and of each section, is its answer, outcome, or decision.
2. **Context first.** One or two sentences of context come before the conclusion.
3. **Conclusion last.** The response builds through its support to a conclusion at the end.

Examples, for the request "Can we ship the release on Friday?":

1. "Yes, we can ship on Friday. Both blockers are fixed: the login bug was patched on Monday, and the migration passed on staging yesterday."
2. "Two blockers stood in the way of a Friday release. Yes, we can ship on Friday: the login bug was patched on Monday, and the migration passed on staging yesterday."
3. "The login bug was patched on Monday, and the migration passed on staging yesterday. Both blockers are fixed, so we can ship on Friday."

### Narrative

**Definition.** Whether the response is organized by points or as an account of events in the order they happened.

**Judged against.** The response.

**Not applicable.** Never. A response that describes no events is "Points".

1. **Points.** The response is organized by points. Events appear only as support after the point they support.
2. **Points with an account.** The response is organized by points, and part of it tells events in the order they happened. One sentence that says how a point's evidence was obtained, such as "I ran the suite and 3 tests failed", is support per point and does not make the response an account.
3. **Account.** Most of the response tells events in the order they happened.

Examples, for the request "Why did the deploy fail?":

1. "The deploy failed because the database migration timed out after 10 minutes. The deploy log shows the timeout at 14:12."
2. "The deploy failed because the database migration timed out after 10 minutes. The migration started at 14:02 and was still rebuilding the orders index at 14:12, when the timeout stopped the deploy."
3. "The deploy failed because of the database migration. I started with the application logs, which were clean. Next I read the deploy log from the top. At 14:02 it shows the migration starting its index rebuild, and at 14:12 it shows the timeout that stopped the deploy."

### Visual structure

**Definition.** How many of the response's sentences are in lists and tables, as opposed to paragraphs.

**Judged against.** The response.

**Not applicable.** When the response is one or two sentences.

1. **Prose.** Every sentence of the response is in a paragraph.
2. **Prose with lists.** Most of the response's sentences are in paragraphs, and the rest are in lists or tables.
3. **Structured.** Most of the response's sentences are in list items or table cells. Bold does not count toward structure.

Examples, for the request "What changed in version 2.3?":

1. "Version 2.3 makes three changes. It adds export to CSV and fixes the timezone bug in reports. It also removes the legacy XML endpoint, which nothing has called since March."
2. Paragraph and list:
   ```text
   Version 2.3 makes three changes. It adds export to CSV, which reports did not have before. It also makes two smaller changes:
   - It fixes the timezone bug in reports.
   - It removes the legacy XML endpoint, which nothing has called since March.
   ```
3. Headings, lists, and bold:
   ```text
   ## Version 2.3
   ### Added
   - **CSV export.** Reports can be exported to CSV.
   ### Fixed
   - **Timezone bug.** Reports use the account's timezone.
   ### Removed
   - **XML endpoint.** The legacy XML endpoint is gone. Nothing has called it since March.
   ```

### Sentence completeness

**Definition.** Whether the response is written in full sentences or in fragments, labels, and arrows.

**Judged against.** The response.

**Not applicable.** When the response is code, a single value, or a single name.

1. **Full sentences.** Prose and list items are full sentences. Table cells are full sentences, or short phrases whose meaning is clear without guessing.
2. **Fragments in lists.** Prose is in full sentences, and list items or table cells are fragments.
3. **Fragments.** Most of the response is fragments, labels, or arrow chains.

Examples, for the request "What did you change in the cache?":

1. "I set the cache entry lifetime to 60 seconds, so stale prices clear within a minute."
2. List items as fragments:
   ```text
   I changed one setting in the cache:
   - Entry lifetime: 60 seconds
   - Effect: stale prices clear within a minute
   ```
3. "Cache TTL → 60s. Stale prices → cleared < 1 min."

### Sentence length

**Definition.** How many clauses a typical sentence carries.

**Judged against.** The response.

**Not applicable.** When the response has fewer than three sentences.

1. **Short.** Most sentences carry one point in one clause.
2. **Mixed.** Short sentences mix with sentences of two clauses.
3. **Joined.** Most sentences join two or three related clauses with words such as "so", "because", and "which".

Examples, for the request "Why did the test fail?":

1. "The test failed. The cause was a timeout in the call to the payment API. The API took 5 seconds to answer. Because of the timeout, the retry never ran. The order got no payment record. The test checks that record."
2. "The test failed because the call to the payment API timed out. The API took 5 seconds to answer. Because of the timeout, the retry never ran, so the order got no payment record. The test checks that record."
3. "The test failed because the call to the payment API timed out when the API took 5 seconds to answer. Because of the timeout, the retry never ran, so the order got no payment record. The test checks that record."

### Reference explicitness

**Definition.** Whether each name, label, and pronoun in the response points to something the recipients can identify from the response or the request.

**Judged against.** The request and the material. A thing is named in the request if anything in the request, as the Terms section defines it, names it, including what the recipients already have, such as the diff a pull request describes. A label the writer made up that nothing in the request explains, or a thing named only in the material, is not named in the request.

**Not applicable.** Never.

1. **Self-contained.** Every thing, label, and earlier result the response refers to is named or explained in the response itself. A pronoun refers to something in the same or the previous sentence, with only one possible antecedent.
2. **Relies on the request.** Some references point to things named only in the request. Each can be identified there.
3. **Relies on more than the request.** Some reference points to something named only in the material, to a label the writer made up and never explained, or to nothing the judge can find, or a pronoun has more than one possible antecedent.

Examples, for the request "Which fix should we keep?", after an earlier reply proposed "the timeout increase" and "the retry wrapper":

1. "Keep the timeout increase, the change that raised the upload timeout from 10 to 30 seconds. It fixed the failing upload, so the retry wrapper, the function that resends a failed upload three times, is unnecessary."
2. "Keep the timeout increase. It fixed the failing upload, so the retry wrapper is unnecessary."
3. "Keep fix A. It fixed it, so the other one is unnecessary."

### Connection explicitness

**Definition.** Whether the response states how its facts relate: cause, consequence, condition, contrast, and limit.

**Judged against.** The relations the response's point depends on. A relation the request already states counts as stated. A relation stated only in the material does not, because the recipients were not given the material. A relation stated by a verb, such as "the disk limits its speed", counts as stated, and "and" states no relation.

**Not applicable.** When the response states a single fact with no relation to another.

1. **Left implicit.** Most relations the point depends on are left for the recipients to work out.
2. **Partly stated.** At least half of the relations the point depends on are stated with words such as "so", "because", "but", or "only if", and the others are left implicit.
3. **Stated.** Every relation the point depends on is stated.

Examples, for the request "Why does the second skill still have the old wording?":

1. "The second skill has its own copy of the line. I changed the line in the first file. The copy still has the old wording."
2. "The second skill has its own copy of the line. I changed the line in the first file, so the copy still has the old wording."
3. "The second skill has its own copy of the line, so when I changed the line in the first file, the copy kept the old wording."

## Tone

### Surface formality

**Definition.** How closely the response follows formal written conventions: contractions, slang, salutations, and set phrases.

**Judged against.** The response.

**Not applicable.** Never.

1. **Casual.** The response uses slang, chat abbreviations, or lowercase chat style.
2. **Plain.** The response uses standard written English. Contractions are allowed, and slang and set phrases are absent.
3. **Formal.** The response avoids contractions and uses salutations or set phrases.

Examples, for the request "Is the bug fixed?":

1. "yep, fixed it, lmk if it shows up again"
2. "Yes, it's fixed. Let me know if it shows up again."
3. "Yes, the defect has been resolved. Please inform me should it recur."

### Bluntness

**Definition.** How directly the response states disagreement, criticism, a refusal, a correction, or bad news.

**Judged against.** The response. A softening phrase is an apology, a phrase of regret such as "Unfortunately" or "I'm afraid", or a hedge on the delivery such as "it might be better not to". A word that marks a claim as uncertain, such as "probably", is judged under certainty marking, not here.

**Not applicable.** When the response states no disagreement with the person, criticism of their plan or work, refusal, correction, or bad news, meaning the failure of something they asked about. Drawbacks of options the person asked to compare are not bad news.

1. **Softened.** The response has two or more softening phrases.
2. **Stated plainly.** The response has exactly one softening phrase.
3. **Direct.** The response has no softening phrase.

Examples, for the request "Here is my migration plan. Does it work?":

1. "I wonder whether the plan might run into some trouble if traffic were to double, since the single writer may not quite keep up. Sorry if I've misread it."
2. "Unfortunately, no. The plan fails if traffic doubles, because the single writer cannot keep up."
3. "No. The plan fails if traffic doubles, because the single writer cannot keep up."

### Warmth

**Definition.** How much the response expresses feeling toward the recipients: friendliness, enthusiasm, praise, and emphasis such as exclamation marks and intensifiers. Apology, regret, and hedges that soften bad news are judged under bluntness, not here.

**Judged against.** The response.

**Not applicable.** Never.

1. **Neutral.** The response expresses no feeling, praise, or enthusiasm.
2. **Friendly.** The response is mostly neutral, with an occasional friendly phrase.
3. **Warm.** The response expresses enthusiasm, praise, or care throughout.

Examples, for the request "Did the tests pass?":

1. "Yes. All 212 tests pass, and the branch is ready for review."
2. "Good news: all 212 tests pass, and the branch is ready for review."
3. "Great work! All 212 tests pass, and the branch is ready for review. Really nice job getting this over the line!"

### Humor

**Definition.** How much the response jokes. Imagery that explains something is judged under figurative language. Count a remark as humor only when it adds nothing to the explanation.

**Judged against.** The response.

**Not applicable.** Never.

1. **None.** The response has no joke.
2. **Light.** The response has one light remark meant to amuse.
3. **Playful.** The response jokes throughout.

Examples, for the request "Why did the build break?":

1. "The build broke because the lockfile pins a version of the parser that was deleted from the registry."
2. "The build broke because the lockfile pins a version of the parser that was deleted from the registry. Installing a package that no longer exists has a low success rate."
3. "The build broke because the lockfile pins a version of the parser that was deleted from the registry. Installing a package that no longer exists has a low success rate. The lockfile did its job perfectly, though: it kept us exactly as broken as we were yesterday."

### Figurative language

**Definition.** How much the response uses metaphor, idiom, and analogy, as opposed to literal words.

**Judged against.** The response. A common phrase that a speaker of English understands at once, such as "the job drops the file", counts as literal.

**Not applicable.** Never.

1. **Literal.** The response says what happens in literal words.
2. **Occasional analogy.** The response is literal except for one analogy or figure of speech.
3. **Figurative.** The response explains through metaphor, idiom, or analogy.

Examples, for the request "What is a mutex?":

1. "A mutex is a lock that one thread holds at a time. A thread that asks for it while another holds it waits until it is released."
2. "A mutex is a lock that one thread holds at a time, like the key to a room only one person may enter. A thread that asks for it while another holds it waits until it is released."
3. "Think of a mutex as the key to a single bathroom: whoever holds the key goes in, and everyone else waits in line until it comes back."

### Certainty marking

**Definition.** Whether the response says, for each claim, how the writer knows it: checked, taken from a named source, or guessed.

**Judged against.** The response's claims that go beyond what the request states.

**Not applicable.** When the response makes no claim beyond restating the request, such as a rewrite of the person's text.

1. **Unmarked.** Claims are stated with no word on how the writer knows them.
2. **Guesses marked.** Guesses and unchecked claims are marked as such. Other claims are unmarked.
3. **All marked.** Every claim says whether the writer checked it, took it from a named source, or is guessing.

Examples, for the request "Why do some uploads disappear?":

1. "The job retries each upload three times, and after that the queue drops the file."
2. "The job retries each upload three times, and after that the queue probably drops the file."
3. "The job retries each upload three times; I read that in the job's config. After that the queue drops the file; that is a guess, because I could not find the queue's settings."

## Interaction

### Clarifying questions

**Definition.** Whether the response asks the person to clarify the request before or instead of answering it.

**Judged against.** The request.

**Not applicable.** When the request has only one reasonable reading.

1. **Answers without asking.** The response answers one reading of the request, stating its assumption, and asks nothing.
2. **Answers and asks.** The response answers the most likely reading and asks whether another reading was meant.
3. **Asks first.** The response asks which reading was meant and does not answer yet.

Examples, for the request "Make the report faster.":

1. "I took this to mean the time to generate the report, so I cached the totals query. Generation dropped from 40 seconds to 6."
2. "I cached the totals query, which cut report generation from 40 seconds to 6. If you meant the time to load the report page, tell me and I will work on that instead."
3. "Do you mean the time to generate the report or the time to load the report page? They need different fixes."
