# Personas, individual overrides, and how verdicts are formed

A persona should be stored as a level on each of six reader dimensions plus a written target for each of the six scales, and the judge should read those targets rather than infer them from a role name. One person's overrides should be merged with the persona in code into one target per scale. The judge that answers for that person should also receive the reason for each override and a few of the person's labelled reviews. A scale's verdict should come from the rubric judge reading the whole response against a tolerance stated in the rubric, with tagged phrases as evidence and a critical fault failing the scale by itself. Fault density should be reported next to the verdict as a measurement. A density threshold fitted to the person's reviews should wait until there are enough reviews to test it against the judge. An eval should have no overall pass or fail and no headline count of scales passed. It should report each scale's verdict for each reader, and a comparison of two versions of an agent's instructions should show, for each scale and reader, how many scenarios moved from pass to fail and from fail to pass, with a test of whether the difference could be chance.

This document answers four research questions about personas and verdicts in Shane's original brief, since removed from the repository (the brief). Shane, the owner, raised them while thinking out loud, so his words are treated as direction, not as a design. The questions are:

1. What dimensions describe a reader, and how should a persona be defined on them?
2. How should one person's preferences combine with a persona's when a judge applies both, and what should a reviewer be asked?
3. How should phrases a tagger flags turn into a verdict on a scale?
4. Should an eval have an overall result, and what should a comparison between two versions show?

Shane has decided that a judge's verdict on a scale is pass or fail, with a category as evidence and no numeric score. This document takes that as fixed. It reuses findings from [Model judges of writing style, and their agreement with one person](judges-and-agreement.md) (the companion document) and links to them rather than repeating them. The research was done on 2026-12-06.

## How claims are marked

- Each claim about a source names where it was read: a section or table in the source's body, the abstract only, or a secondary source that summarizes the original. "Not verified" means nobody read a source for it.
- Six research agents working for me read the sources and saved their text. I searched the saved text for the figures this document cites and found them as quoted, except for the sources marked "Agent" in [Sources](#sources).
- **(computed)** marks a number I calculated. [Method](#method) describes the script.
- **(inference)** marks my own reasoning from the sourced facts.
- **Illustrative** marks the starter personas and their targets. They are drafts for Shane to edit, not measured definitions.

No study below measured a reader of an agent's business or technical answer. The evidence on what readers want comes from instructional design, web usability, customer service, and software engineering. The evidence on turning faults into a verdict comes from translation quality and essay scoring. Treat each result as a prior for Tenor to test.

## Summary

1. **Dimensions of a persona.** Frameworks from technical communication, linguistics, plain language, and model evaluation describe a reader by what the reader knows, what the reader will do with the text, how closely the reader reads, and the relation between writer and reader. The brief's five dimensions (expertise, context, purpose, attention, kind) cover all of these except the relation, which register theory calls tenor. I recommend adding a sixth dimension for the reader's standing and state, giving each dimension two to five defined levels, and storing a written target for each scale that the levels generate and a person can edit. The strongest evidence that a dimension changes what helps a reader is for expertise: in one experiment, definitions inserted in a text helped novice readers (d = 1.08) and hurt university students (d = −0.79). The evidence for attention and for an agent as reader is weaker and comes mostly from usability reports and vendor guides.
2. **A persona and one person's overrides.** A judge given only a description of a person did no better, and in one study worse, than a judge given nothing. Stated preferences, the reasons behind a person's labels, and a model of the group adjusted with the person's own labels each did better, but adjusting for one person needed at least 20 labels, and in one study 5 to 50 labels never beat the group model. People asked to imagine another person's view were no more accurate, and sometimes less accurate, than people who did not try; asking the person directly worked. So the reviewer should be asked "would I pass this?" for the person's verdict, and the persona's verdict should be judged against the persona's written targets, not by asking "would a typical software engineer pass this?".
3. **From flagged phrases to a scale's verdict.** Translation quality frameworks weight each error by severity (0, 1, 5, or 25 in MQM), divide by word count, and compare the result with a threshold that the buyer of the translation sets, not one fitted to data. A single critical error fails the text. Scores derived from marked error spans matched people's overall judgments less well than direct overall scores in two of three studies, and dividing by length weakened the match in one. Below about 250 words, density scoring is unstable: with a threshold of 5 faults per 1,000 words, one fault fails a 150-word response (computed). I recommend that the rubric judge decide pass or fail from the whole response, that Tenor report fault density next to the verdict, and that a density rule fitted to Shane's reviews be tested later as a challenger to the judge.
4. **The result of an eval.** Report per-scale verdicts for each reader, with no overall pass or fail. If a response must pass all six scales, and the judge wrongly fails a good response on each scale 10% of the time, a good response fails overall 47% of the time (computed). Research on essay scoring supports separate scores for feedback, but finds the scores strongly correlated with each other. A comparison between two versions should show, per scale and reader, the pass rate of each version, the counts of scenarios that moved from pass to fail and from fail to pass, an exact test on those counts, and a warning that across 18 scale and reader pairs, one false regression is more likely than not (60%, computed).

The recommendations, tradeoffs, and what I am least sure of are collected in [Recommendations](#recommendations).

## 1. Dimensions of a persona

### 1.1 How established frameworks describe a reader

| Field | Framework | Dimensions of the reader | Where read |
|---|---|---|---|
| Technical communication | Audience types in the [Mayfield Handbook of Technical and Scientific Writing](https://web.mit.edu/course/21/21.guide/Demo/web/aud-type.htm) (MIT) | "audience type and level of expertise" (expert, technician, manager, layperson, or a mixed audience); the reader's "purpose in using the document"; and the reader's "attitude toward both you and the content". Managers "read for the bottom line". | Body, "Audience types". |
| Technical communication | Mathes and Stevenson's reader roles | Primary readers act on the document, secondary readers are affected by it, and immediate readers route it to others. One document can have all three. | Secondary: course slides. The 1976 book was not read. |
| Linguistics (register theory) | Halliday's field, tenor, and mode | Field is the activity and subject. Tenor is who takes part and how they relate, which later work (Martin, Poynton) splits into status (equal or unequal power), contact (how often and closely the parties deal with each other), and affect (feeling). Mode is the part language plays and its channel, such as written or spoken. | Secondary: Fenton-Smith's summary; Poynton's thesis. |
| Linguistics (register analysis) | Biber and Conrad's situational characteristics | Participants, relations among participants, channel, production circumstances, setting, communicative purposes, and topic. | Secondary: a course page summarizing Biber and Conrad; Biber 1995 for the dimensions of variation. |
| Sociolinguistics | Bell's audience design | Listeners ranked by whether the speaker knows them, whether they are ratified participants, and whether they are addressed: "Speaker > Addressee > Auditor > Overhearer", then eavesdropper. Speakers shift style most for the addressee. The same newsreaders shifted their style between two radio stations whose audiences differed. In referee design, a speaker shifts toward a group that is not present. | Body, scanned copy. |
| Psycholinguistics | Clark's common ground | Communal common ground comes from membership in a community, including a field's vocabulary. Personal common ground comes from shared experience with this person. | Body: Clark and Murphy 1982; Isaacs and Clark 1987; Schober and Clark 1989; Clark 1996. |
| Plain language | [ISO 24495-1](https://cdn.standards.iteh.ai/samples/78907/43608e20875f4928a5b6aa27fa1630ce/ISO-FDIS-24495-1.pdf) (final draft) | Identify readers by their "literacy and language skills, cultural backgrounds and subject-matter knowledge", their purpose, and the conditions of reading: technology, time, how long they stay focused, interest, and "what their emotional state will be when they read it". A reader includes "Someone who will skim or scan a document, looking only for particular information". Plain language is judged by whether readers can use the document "rather than on mechanical measures such as readability formulas". | Body, §3 and §5.1 of the published sample. |
| Plain language | [CDC Clear Communication Index](https://www.cdc.gov/ccindex/pdf/clear-communication-user-guide.pdf) | One named primary audience: "You can't use 'general public'". Twenty scored items, such as whether technical terms are explained. A score of 90 or more passes. | Body, user guide. |
| Documentation | [Diátaxis](https://diataxis.fr/) | Four kinds of document set by what the reader is doing: acquiring a skill or applying one, and acting or understanding. The four kinds are tutorial, how-to, reference, and explanation. | Body. |
| Documentation | DITA information types | Concept, task, and reference topics, which correspond to a reader who wants to understand, act, or look up. | Body, DITA 1.3 specification. |
| Readability | Readability formulas; [Coh-Metrix T.E.R.A.](https://soletlab.asu.edu/t-e-r-a/) | Formulas such as Flesch-Kincaid measure the text (word and sentence length), not the reader. T.E.R.A. profiles a text on five components: narrativity, syntactic simplicity, word concreteness, referential cohesion, and deep cohesion. | Body. |
| Model evaluation | [Janus, the Multifaceted Collection](https://arxiv.org/abs/2405.17977) | Four preference dimensions: "style, background knowledge, informativeness, and harmlessness". Background knowledge has five levels, from Basic to Expert. | Body, Table 1. |
| Model evaluation | [Personalized Soups](https://arxiv.org/abs/2310.11564) | "three preference dimensions (Expertise, Informativeness, Style)", two levels each, giving 8 simulated users. | Body, §4. |
| Model evaluation | [ELI-Why](https://arxiv.org/abs/2506.14200) | Three "educational grades: elementary, high-school" and graduate school. Model explanations matched the intended grade 50% of the time, against 79% for explanations curated by people. | Body. |
| Model evaluation | [FSPO](https://arxiv.org/abs/2502.19312) | "Explain Like I'm X" (ELIX): the user's education background sets the level of an explanation. The users are synthetic. | Body. |
| Model evaluation | [X+Slides](https://arxiv.org/abs/2606.19256) | Profiles record "target role, domain expertise, primary goal, preferred technical depth, and time budget". | Body. |
| Model evaluation | [PersonaHub](https://arxiv.org/abs/2406.20094), [PRISM](https://arxiv.org/abs/2404.16019), [LaMP](https://arxiv.org/abs/2304.11406) | No reader dimensions. PersonaHub's personas are free text. PRISM records demographics and the importance a person gives to attributes such as factuality. LaMP represents a user by the user's past documents. | Body. |

Two findings about readability measures bear on whether a judge can estimate how hard a text is for a reader:

- **A formula agreed poorly with people, and a model agreed well.** The Flesch-Kincaid grade level correlated 0.16 with people's judgments of how readable a text is, against 0.45 to 0.56 for language models ([Cachola et al.](https://arxiv.org/abs/2508.19221), body). GPT-4 Turbo's readability ratings correlated r = 0.76 with people's mean ratings, higher than the r = 0.63 between two halves of the people ([Trott and Rivière](https://arxiv.org/abs/2410.14028), body). Both studies measure a general reader, not a reader with a defined expertise.
- **ISO 24495-1 rejects formulas as the test of plain language**, as quoted in the table.

### 1.2 Evidence that each dimension changes what a reader wants

| Dimension | Evidence | How strong | Where read |
|---|---|---|---|
| Expertise | In an experiment summarized by [Kalyuga (2007)](https://www.uky.edu/~gmswan3/EDC608/Kalyuga2007_Article_ExpertiseReversalEffectAndItsI.pdf), definitions inserted in a text helped novice readers (d = 1.08, N = 84) and hurt university students (d = −0.79, N = 17). A 2025 meta-analysis found high instructional assistance helped low-knowledge learners (d = 0.505) and hurt high-knowledge learners (d = −0.428) ([Tetzlaff et al.](https://doi.org/10.1016/j.learninstruc.2025.102142)). In [McNamara (1996)](https://doi.org/10.1207/s1532690xci1401_1), added explanation was "beneficial only for low-knowledge readers" (as summarized by Kalyuga). Pairs of New Yorkers identified postcards of New York scenes in 10.5 words per postcard, against 15.0 words for pairs who did not know the city ([Isaacs and Clark 1987](https://web.stanford.edu/~clark/1980s/Isaacs,%20E.A.%20_%20Clark,%20H.H.%20_References%20in%20conversations%20between%20experts%20and%20novices_%201987.pdf)). | Strongest. The expertise reversal effect is replicated across many experiments in instruction. The finding that experts learn more from a less coherent text did not replicate ([McCarthy et al. 2020](https://easychair.org/publications/preprint/4Krz), χ2 = 0.03, p = .87). | Kalyuga Table 1; Tetzlaff abstract only; McNamara through Kalyuga; McCarthy body; Isaacs and Clark body. |
| Context | Developers' question "Why was the code implemented this way?" went unanswered in 44% of the searches for it ([Ko et al. 2007](https://doi.org/10.1109/ICSE.2007.45)). Developers new to a project reported that its documentation lacked the design and the rationale for it ([Dagenais et al. 2010](https://doi.org/10.1145/1806799.1806842)). In [Schober and Clark (1989)](https://web.stanford.edu/~clark/1980s/Schober,%20M.F.%20_%20Clark,%20H.H.%20_Understanding%20by%20addressees%20and%20overhearers_%201989.pdf), addressees identified the right figure 99% of the time, listeners who overheard every word 88%, and listeners who joined late 68%: the same words served a reader without the earlier conversation less well. | Moderate. | Ko body; Dagenais body; Schober and Clark body. |
| Purpose | Readers told to take the view of a burglar or of a home buyer rated the importance of the same story's ideas so differently that the two sets of ratings correlated .11, and recall followed the assigned view ([Pichert and Anderson 1977](https://www.ideals.illinois.edu/items/17804/bitstreams/63883/data.pdf)). About 93% of surveyed developers wanted a commit message to say both what changed and why, and about 56% of sampled messages did ([Tian et al. 2022](https://doi.org/10.1145/3510003.3510205)). | Moderate. Diátaxis and DITA are designs built on purpose, not measurements of it. | Pichert and Anderson body; Tian body. |
| Attention | Web users read "at most 28%" of the words on an average page, and "20% is more likely"; of words added to a page, about 18% are read ([Nielsen 2008](https://www.nngroup.com/articles/how-little-do-users-read/)). Concise text raised a measured usability score by 58%, and concise, scannable, and objective text together by 124% ([Morkes and Nielsen 1997](https://www.nngroup.com/articles/concise-scannable-and-objective-how-to-write-for-the-web/)). US Army Regulation 25-50 requires correspondence to put the bottom line up front but cites no measurement. | Weak for any persona in Tenor. Morkes and Nielsen had about 10 users per condition, and their report is internally inconsistent in places. No study of how executives read was found. | Nielsen body; Morkes and Nielsen body; AR 25-50 body. |
| Relation and state | Empathy words in a firm's reply helped calm an online complaint only when the complaint was high in arousal ([Herhausen et al. 2023](https://doi.org/10.1177/00222429221119977)). A chatbot with human features lowered customers' satisfaction only when the customer was already angry ([Crolic et al. 2022](https://doi.org/10.1177/00222429211045687)). In customer service calls, a one standard deviation increase in the agent's concreteness raised satisfaction by 8.9% ([Packard and Berger 2021](https://academic.oup.com/jcr/article-pdf/47/5/787/36105690/ucaa038.pdf)). | Moderate, from customer service only. Herhausen's abstract reports figures that do not match its body. | Bodies of all three. |
| Kind (person or agent) | Anthropic's prompting guide says recent Claude models interpret prompts "literally and explicitly" and that skills written for earlier models are "often too prescriptive" ([Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)). OpenAI says GPT-4.1 follows instructions "more literally" ([GPT-4.1 prompting guide](https://developers.openai.com/cookbook/examples/gpt4-1_prompting_guide)) and that for GPT-5.5, over-specified prompts "add noise" ([latest model guide](https://developers.openai.com/api/docs/guides/latest-model)). Coding agents ran the `uv` tool 1.6 times per task when a repository's context file named it, against fewer than 0.01 times when it did not, and context files raised cost by 20% to 23% ([Gloaguen et al. 2026](https://arxiv.org/abs/2602.11988)). The best model followed 68% of instructions when given 500 at once ([IFScale](https://arxiv.org/abs/2507.11538)). | Weak on what text an agent needs. The evidence shows that agents act on what a text names literally, and that more instructions are followed less reliably. No study compares writing styles for an agent reader. | Vendor guides read in full; Gloaguen body (its abstract changed between v1 and v3); IFScale body. |

### 1.3 The brief's five dimensions against the frameworks

| Dimension in the brief | Frameworks that use it | What I recommend |
|---|---|---|
| Expertise | All of them: Mayfield's audience types, Halliday's field, Clark's communal common ground, ISO's subject-matter knowledge, Janus's background knowledge, X+Slides' domain expertise. | Keep, with four levels. Keep it separate from literacy, which ISO lists as its own property. |
| Context | Clark's personal common ground; Bell's addressee and overhearer; Schober and Clark's late overhearers. | Keep, with three levels. |
| Purpose | Mayfield, ISO, Biber and Conrad's communicative purposes, Diátaxis, DITA, X+Slides' primary goal. | Keep the brief's five levels: decide, act, understand, check, look up. |
| Attention | ISO's time and focus; X+Slides' time budget; Nielsen. | Keep, with three levels. |
| Kind | None of the frameworks for human readers. Halliday's mode, the channel, is the nearest. | Keep. The frameworks predate readers that are agents. |
| Not in the brief | Halliday's tenor (status, contact, affect); Mayfield's attitude; ISO's emotional state; Bell's audience design. | Add a sixth dimension, relation and state. |

Shane listed "level of depth, technicality" as properties of a persona. I recommend treating them as targets on the depth scale and the exactness-of-words scale, set by the dimensions, rather than as dimensions (inference). X+Slides stores "preferred technical depth" as a profile field, which is the other choice. Storing depth as a scale target gives a person one place to override it, and keeps the dimensions to properties of the reader that the frameworks share.

### 1.4 Recommended dimensions and levels

| Dimension | Level | Definition |
|---|---|---|
| Expertise | Lay | Knows none of the field's terms. Every term needs a definition. |
| | Adjacent | Works next to the field, such as a product manager reading about an engineering decision. Knows the field's common terms, not its specialist ones. |
| | Field | Works in the field. Knows its common terms and most specialist ones. |
| | Specialist | Knows this sub-area in depth. Background on it is padding. |
| Context | None | Has seen none of this work and knows only what the text says. |
| | Project | Knows the project and its vocabulary, but not this thread of work. |
| | Thread | Has followed this conversation or task. |
| Purpose | Decide | Will choose between options or approve a request. |
| | Act | Will carry out steps. |
| | Understand | Will build a model of how something works or why it is so. |
| | Check | Will verify a claim or a change. |
| | Look up | Wants one fact. |
| Attention | Glance | Reads the first lines and stops unless they show a reason to read on. |
| | Scan | Reads headings and first sentences, and reads closely only the parts that concern the reader. |
| | Full | Reads every word. |
| Relation and state | Standing | Senior (the writer reports to the reader or asks the reader for a decision), peer, or customer (the writer's organization serves the reader). |
| | State | Neutral or upset. |
| Kind | Person | A person, who can ask a follow-up question. |
| | Agent | A model that follows the text literally and cannot ask. |

A persona can hold two purposes, such as "understand, then act". Literacy (ISO's "literacy and language skills") is an optional seventh dimension, for personas that stand for the public.

A persona stores a level on each dimension and a written target for each of the six scales. The levels produce default targets, and a person can edit the target text. The judge reads the target text, not the levels or the role name, for two reasons (inference). A judge given a role name produces the model's guess at that role, which is the brief's caution about persona judges. And a judge given only a description of a person matched that person's choices worse than a judge given nothing ([section 2.1](#21-what-a-judge-should-be-given)).

### 1.5 How each dimension sets a target on each scale

The targets below are my proposal (inference), drawn from the evidence in [section 1.2](#12-evidence-that-each-dimension-changes-what-a-reader-wants) where the evidence exists.

| Scale | Dimensions that set it | How the target changes |
|---|---|---|
| Exactness of words | Expertise, kind, relation and state | Every reader gets the exact term. For a lay or adjacent reader, the text defines each field term in the same sentence, as the CDC index requires. For an agent, the text uses exact identifiers and one name for each thing. For a customer, the text uses concrete words, which raised satisfaction in Packard and Berger. |
| Directness | Attention, purpose, relation and state | For a glancing reader or a reader who will decide, the first sentence states the answer or the request. For an upset customer, one sentence acknowledging the problem may come before the answer, because empathy words helped only high-arousal complaints (Herhausen). For an agent, the instruction comes first. |
| Padding | Attention, expertise, kind | Background that a specialist already knows counts as padding for a specialist. A definition is not padding for a lay reader. A restated instruction counts as padding for an agent, because more instructions are followed less reliably (IFScale). |
| What is left to the reader | Context, expertise, kind | For a reader with no context, the text defines every label and names every referent. For a lay reader, it also states how things relate. For an agent, it leaves nothing implicit, including conditions and the order of steps. |
| Depth | Purpose, context, expertise, attention | To decide, the reader needs the conclusion, the reason, the risk, and the cost. To act, the steps. To understand, the mechanism. To check, the evidence. To look up, the fact. A reader with no context in a codebase also needs the rationale for the design, which newcomers reported missing (Dagenais; Ko). |
| How claims are marked | Purpose, kind, relation and state | For a reader who will decide or check, the text marks which claims were checked, which came from a source, and which are guesses. For a customer, the text says what is confirmed and what is not yet known, as CDC asks. For an agent, the text keeps instructions separate from statements of fact. |

### 1.6 Six starter personas (illustrative)

These definitions are illustrative drafts for Shane to edit. No study validates any of them against people in the role.

| Persona | Expertise | Context | Purpose | Attention | Relation and state | Kind | Targets that differ most from the other personas |
|---|---|---|---|---|---|---|---|
| Chief executive | Adjacent | Project | Decide | Glance | Senior, neutral | Person | The decision or request is in the first sentence. The text gives the conclusion, reason, risk, and cost, and leaves out the mechanism. A field term appears only where no plain word will do, and is defined. Claims that bear on the decision are marked as checked or guessed. |
| Product manager | Adjacent | Project | Decide or understand | Scan | Peer, neutral | Person | What changes for users, and when, comes before how. Each technical term is defined once. Tradeoffs are stated with what each option costs. |
| Software engineer | Field | Project | Act or check | Full | Peer, neutral | Person | The text uses exact identifiers, commands, and file paths, and does not define common field terms. It gives steps or evidence, not background. Claims are marked as tested or untested. |
| Engineer new to the codebase | Field | None | Understand, then act | Full | Peer, neutral | Person | Every project-specific name is defined where it first appears. The text gives the reason for each design choice and says where to look next. |
| Customer of a support agent | Lay | None | Act | Scan | Customer, often upset | Person | The answer or next step comes first, after at most one sentence acknowledging the problem. The text uses concrete words and no internal names, and says what is confirmed and what is not yet known. |
| AI agent that follows a text literally | Field | None (only the text) | Act | Full | Not applicable | Agent | The text uses one name for each thing and exact identifiers, states every condition, does not restate instructions, and keeps instructions separate from background facts. |

### 1.7 Recommendation for question 1

Use six dimensions: expertise (lay, adjacent, field, specialist), context (none, project, thread), purpose (decide, act, understand, check, look up), attention (glance, scan, full), relation and state (senior, peer, or customer; neutral or upset), and kind (person or agent). Store the levels and an editable target for each scale, and give the judge the targets.

- **Tradeoff.** A judge that reads written targets is more predictable than one that reads a role name, but the targets are Shane's model of the reader, so a persona verdict measures whether a response meets Shane's model of a chief executive, not whether chief executives like it. Only reviews by people in the role can test the model, as the brief already says.
- **What I am least sure of.** Whether state belongs in the persona or in the scenario. The evidence on upset customers is about one conversation, so "upset" may be better set per scenario, with standing kept in the persona (inference). The attention levels are also the least supported: nothing shows that a judge can apply "glance" and "scan" consistently.

## 2. A persona and one person's overrides

### 2.1 What a judge should be given

| What the judge receives | Evidence | Where read |
|---|---|---|
| A description of the person or group only | Model agents simulating about 1,000 people predicted the people's answers to General Social Survey items 60.4% of the time from demographics and 59.7% from a persona the person wrote, both near a baseline that always picks the most common answer. Agents built from an interview with the person reached 69.4%, against 79.5% for the people's agreement with their own answers two weeks earlier ([Park et al. 2024](https://arxiv.org/abs/2411.10109)). A judge given only a synthesized persona chose the person's preferred response 53.70% of the time, below the 56.69% of a judge given nothing; a judge given examples reached 61.97%, and a reward model trained on all users together 71.48% ([SynthesizeMe](https://arxiv.org/abs/2506.05598)). Adding sociodemographic groups to models of annotators gave no significant gain ([Orlikowski et al. 2023](https://arxiv.org/abs/2306.11559)). Persona variables explained under 10% of the variance in annotations ([Hu and Collier](https://arxiv.org/abs/2402.10811), in [the companion document, section 2.3](judges-and-agreement.md#23-a-judge-told-to-read-as-a-kind-of-person)). | Bodies. |
| A group model adjusted with the person's labels | Mean absolute error in predicting one annotator's toxicity rating was 0.90 for a model of the aggregate label, 0.81 for a model of the annotator's group, and 0.61 for a model of the individual plus the group, for annotators with at least 20 labels ([jury learning](https://arxiv.org/abs/2202.02950)). In a 2026 study, adapting to a new user with 5 to 50 labels "never beats simply assigning a new user the population direction" ([RBD](https://arxiv.org/abs/2611.31640)). A reported gain for a low-rank personalized reward model on PRISM ([LoRe](https://arxiv.org/abs/2504.14439)) was affected by a preprocessing bug; a reproduction got 59.7% for LoRe against 60.2% for the shared model ([UAVRF](https://arxiv.org/abs/2604.00997)). | Bodies. The LoRe bug is described in a footnote in RBD and measured in UAVRF. |
| The person's stated preferences | In PRISM, the importance people said they gave to attributes correlated only 0.15 to 0.30 with the attributes that drove their later choices. A reward model given stated attributes reached 62.6%, one given learned summaries of the user 62.9%, one given examples in context 60.1%, and a model without personalization 59.8% ([PLUS](https://arxiv.org/abs/2507.13579); its text and table disagree on some figures). Models follow preferences stated outright more reliably than preferences implied in conversation ([PrefEval](https://arxiv.org/abs/2502.09597)). The best model evaluator recognized 63.9% of responses that violated a preference that applied to them, against 94.4% for people ([PersEvalBench](https://arxiv.org/abs/2610.19314)). | PRISM, PLUS, and PrefEval bodies; PersEvalBench abstract only. |
| The person's labelled examples | Examples of one person's labels added 1 to 3 points of accuracy, stopped helping after 4 examples, and did not beat always predicting the person's most common label ([PersonaJudge](https://arxiv.org/abs/2607.05742), in [the companion document, section 2.2](judges-and-agreement.md#22-matching-one-person)). Judges predicted users' satisfaction with answers no better than a baseline that always predicts the most common rating, and giving 0, 3, or 6 examples made no difference ([Balepur et al., MySQA](https://arxiv.org/abs/2603.16120)). Calibrating a judge per annotator with about 31 labels each cut error from 0.601 to 0.422 RMSE, because the calibration was trained on all annotators together ([LLM-Rubric](https://arxiv.org/abs/2501.00274), in the companion document, section 2.2). | Bodies. |
| The person's reasons | In PersonaJudge, the person's spoken reasoning added to each example helped more than more examples; the best setting reached 0.581 accuracy. | Body, through the companion document. |
| Results on synthetic users | With synthetic users, a model given the user's true description won 90.9% of comparisons, against 82.6% when given 8 of the user's labels ([FSPO](https://arxiv.org/abs/2502.19312)). Because each synthetic user's preferences are generated from the description, the description is correct by construction, which a real person's description is not (inference). For generating text rather than judging it, a model trained on a user's few demonstrations won 68.8% of comparisons, against 51.6% for few-shot prompting and 46.9% for prompts the users wrote ([DITTO](https://arxiv.org/abs/2406.00888)). | Bodies. |

Taken together (inference): a description of a reader, by itself, tells a judge little about one person's verdicts. The inputs that helped are explicit statements of what the person wants, the reasons behind the person's verdicts, and labels from the person, with the person's labels used to adjust a model of the group only once there are enough of them. Even the best of these reached accuracy in the 60s against one person, and no study measured them on a reader of business or technical writing.

### 2.2 How a persona and a person's overrides should combine

I recommend (inference):

1. **Resolve overrides in code before the judge runs.** For each scale, the person's statement replaces or extends the persona's target, and the judge receives one effective target per scale. A judge given two lists to reconcile has to work out which wins, and more instructions are followed less reliably (IFScale).
2. **Give the judge for the person's verdict three things:** the effective target for the scale, the reason for each override that changed it, and two to four of the person's reviews on that scale, balanced between pass and fail. The reasons are the input with the best evidence per unit of the person's time (PersonaJudge). The number of examples follows the plateau after four in PersonaJudge, and the balance follows the companion document's finding that the draw of examples moves agreement as much as the rubric does.
3. **Keep two verdicts per scale:** one against the persona's targets alone, and one against the person's effective targets. The persona verdict says whether the response meets the persona's targets; the person verdict predicts the person's own review. Disagreement between the two shows where the person's preferences differ from the persona's.
4. **Measure each input before keeping it.** Each addition to the judge's input should be kept only if it raises agreement with the person's held-out reviews, using the measurement in [the companion document, question 10](judges-and-agreement.md#question-10-estimating-agreement-from-few-reviews). With few reviews, expect the written targets to do most of the work; RBD and jury learning suggest that learning a person's adjustment from labels needs more than the 20 to 50 labels Tenor will have at first.

### 2.3 How accurately people judge on behalf of others

- **Imagining another person's view did not help; asking did.** In a paper reporting 25 experiments, people told to take another person's perspective were, across the first 15 experiments, no more accurate at reading that person's emotions, thoughts, and preferences than people given no instruction, and overall slightly less accurate (d = −0.26). People who asked the other person (perspective getting) raised their exact answers from 4.90 to 8.60 out of 20, and their correlation with the person's answers from .50 to .81. Predictions about strangers correlated with the strangers' answers at r = .07 for opinions, .16 for jokes, and .40 for movies ([Eyal, Steffel, and Epley 2018](https://doi.org/10.1037/pspa0000115), body).
- **People who know more overestimate what others know.** Better-informed traders failed to ignore their information when predicting less-informed traders' estimates; incentives and feedback did not remove the bias, and trading in a market cut it by about half ([Camerer, Loewenstein, and Weber 1989](https://www.cmu.edu/dietrich/sds/docs/loewenstein/CurseknowledgeEconSet.pdf), body). As students learned material, their overestimate of how many peers knew it grew from +.09 to +.12 ([Tullis and Feder](https://doi.org/10.3758/s13421-022-01382-3), body). Technical communicators substantially overestimated how many readers know a technical term ([Hayes and Bajzek 2008](https://doi.org/10.1177/0741088307311209), abstract only). Experts underestimated how long novices take to do a task ([Hinds 1999](https://doi.org/10.1037/1076-898x.5.2.205), abstract only).
- **Experts in a group were no better than members at predicting the group.** Marketing experts predicted consumers' answers no more accurately than consumers predicted each other's ([Hoch 1988](https://doi.org/10.1086/209169), abstract only). Managers asked to empathize with customers relied more on their own preferences when predicting the customers' ([Hattula et al. 2015](https://doi.org/10.1509/jmr.13.0296), body; I could not re-find the coefficients in the saved text, so only the direction is cited).
- **Answering as the other person would, rather than as oneself, reduced the gap.** Proxies who answered a questionnaire about a patient as the patient would answer it differed from the patient's self-rating by 0.250, against 0.532 for proxies giving their own view ([Engel et al. 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11286712/), body, not re-checked).
- **In annotation, the instruction mattered more than the annotator's group.** Annotators given prescriptive guidelines agreed 93.72% of the time (κ 0.78). Annotators asked "Do you personally feel..." agreed 73.90% (κ 0.20), and annotators given only a short definition 72.50% (κ 0.15) ([Röttger et al. 2022](https://aclanthology.org/2022.naacl-main.13/), body). Annotators asked to predict how another group would label offensive posts moved their agreement with that group by −0.04 to +0.04 relative to their own labels ([Weerasooriya et al. 2023](https://aclanthology.org/2023.emnlp-main.713/), body; the range is the agent's comparison across two of the paper's tables). People outside a targeted group disagreed with members of the group on about 26% of posts ([ModelCitizens](https://arxiv.org/abs/2507.05455), body).
- **An expert persona moved a model judge only slightly.** Telling a judge it was an expert raised its agreement with experts by about 4 points ([Szymanski et al.](https://arxiv.org/abs/2410.20266), in [the companion document, section 2.3](judges-and-agreement.md#23-a-judge-told-to-read-as-a-kind-of-person)).

### 2.4 What a reviewer should be asked

- **For the person's verdict, ask "would I pass this?".** Only the person can answer it, and the evidence above favors asking the person over imagining the person.
- **For the persona's verdict, ask "does this meet the persona's written targets?".** That is a prescriptive question in Röttger's sense, which produced κ 0.78 against 0.20 for a question about personal feeling.
- **Do not ask Shane "would a typical software engineer pass this?".** Answering it is perspective taking, which did not improve accuracy in Eyal's experiments, and an expert answering for a less expert reader overestimates what that reader knows (Camerer; Tullis and Feder; Hayes and Bajzek). Shane's answer would measure Shane's model of an engineer, not engineers (inference).
- **To validate a persona against real readers, collect "would I pass this?" reviews from people in that role.** This applies the brief's caution about persona judges.

### 2.5 Recommendation for question 2

Resolve the persona and the person's overrides into one written target per scale in code. Give the judge that answers for the person the target, each override's reason, and two to four balanced examples from the person's reviews; give the persona's judge only the persona's targets. Keep both verdicts. Ask the reviewer "would I pass this?", and judge the persona verdict against its written targets.

- **Tradeoff.** Two verdicts per scale double the judge calls and the results to read. The persona verdict also cannot be validated by Shane's reviews, only by reviews from people in the role.
- **What I am least sure of.** Whether examples help at all. PersonaJudge and MySQA found little or no gain from them, so the examples are a candidate to measure, not a settled input.

## 3. From flagged phrases to a scale's verdict

### 3.1 How translation quality turns marked errors into a score

MQM (Multidimensional Quality Metrics) is the framework most translation quality evaluation uses. A reviewer marks each error with a type and a severity, and a scoring model turns the marks into a score. From the [MQM scoring models page](https://themqm.org/mqm-pillars/the-mqm-scoring-models/) (body):

- **Severity weights.** Neutral 0, minor 1, major 5, critical 25.
- **Length.** The absolute penalty total is divided by the evaluation word count and scaled to a reference word count, which "is often set at 1000".
- **Thresholds.** The buyer of the translation sets the passing threshold from the buyer's expectations. In the page's example, "the acceptable error tolerance is defined as 10 minor errors OR 2 major errors per 1000 words, which yields a Raw Quality Score of 99". A buyer of legal translation might set a raw score of 99.5, five penalty points per thousand words.
- **Critical errors.** "In many systems, a single Critical Error would automatically trigger a Fail Rating."

Other schemes follow the same pattern with different numbers:

- **Freitag et al.** weighted a major error 5, a minor error 1, a minor punctuation error 0.1, and a non-translation 25, and capped the errors marked per segment at 5 ([Freitag et al. 2021](https://arxiv.org/abs/2104.14478), body). The authors chose the weights for stable system rankings, not by fitting them to people's overall judgments.
- **SAE J2450**, a standard for automotive service manuals, also weights errors by type and severity. Its threshold is "a business, not a technical decision" ([Godden 2002](https://aclanthology.org/W02-0716/), body).
- **Scores from different setups do not compare.** "A 99% in one model might be a 93% in another" ([Lommel 2014](https://www-live.dfki.de/fileadmin/user_upload/import/7717_77-374-1-PB.pdf), body).

### 3.2 How well span-derived scores match people's overall judgments

- **In ESA, the annotator's direct score matched a separate expert annotation better than a score derived from the same annotator's spans.** In Error Span Annotation (ESA), annotators mark error spans as minor or major and then give the segment a score from 0 to 100. Against expert MQM annotations, the direct scores reached segment-level Kendall τ of 0.227 and 0.250 in two rounds, and scores derived from the spans alone 0.170 and 0.236 ([Kocmi et al. 2024](https://arxiv.org/abs/2406.11580), Table 2).
- **In ESA, dividing error counts by length weakened their relation to the annotator's own score.** The count of major errors correlated −0.52 with the annotator's score, and the count per word −0.37; for minor errors, −0.20 against −0.13. The authors write that "the error counts normalized by segment length correlate less". The weights that best predicted the annotator's score were "−1 · #MINOR − 4.8 · #MAJOR", which the authors call "very close to the originally proposed 1:5 ratio" (body).
- **For a trained metric, the span-derived score alone did worse than the full metric.** xCOMET's score computed only from its predicted error spans correlated 0.514 with human judgments, against 0.607 for the full metric ([Guerreiro et al.](https://arxiv.org/abs/2310.10482), body).
- **One study found the opposite.** On English to German, a model's span-derived MQM score correlated 0.432 with human judgments, against 0.401 for the same model's direct score ([AutoMQM](https://arxiv.org/abs/2308.07286), body).
- **Other methods derive a score from marked faults without comparing it with a direct score.** Examples are [GEMBA-MQM](https://arxiv.org/abs/2310.13988), [INSTRUCTSCORE](https://arxiv.org/abs/2305.14282), and [TIGERScore](https://arxiv.org/abs/2310.00752), which derive a score from errors a model marks, and [FineSurE](https://arxiv.org/abs/2407.00908) and [FActScore](https://arxiv.org/abs/2305.14251), which report the share of sentences or facts without an error.

The companion document's [section 2.7](judges-and-agreement.md#27-a-model-marking-faulty-phrases) adds that model-marked spans overlap human-marked spans at a character-level F1 of about 0.1 to 0.35 when the fault type must match. A rule built on counts of tags inherits that error.

### 3.3 Length

- **Analytic scoring breaks down on short texts.** Below about 250 words, quality "cannot be measured by analytic quality evaluation methods", and linear scoring was "overly harsh" on short samples and "too lenient" on long ones ([Multi-Range Theory](https://arxiv.org/abs/2405.16969), body).
- **One proposal lets the tolerated penalty grow with the logarithm of length.** The tolerance is E(x) = 3.688 ln(1 + 0.00288x) for x words ([non-linear scoring model](https://arxiv.org/abs/2511.13467), body). That allows about 1.3 penalty points at 150 words, 2.3 at 300, 5.0 at 1,000, and 7.0 at 2,000 (computed), where a linear rule calibrated to 5 points at 1,000 words allows 0.75, 1.5, 5, and 10.
- **Even long samples give wide intervals.** The confidence interval of an MQM score goes "out of control" below about 200 sentences ([Gladkoff et al. 2022](https://arxiv.org/abs/2111.07699), body).
- **Model annotators mark length inconsistently, in opposite directions.** With model annotators, "Longer texts lead to fewer error spans" ([Domhan and Zhu 2025](https://arxiv.org/abs/2505.01761), body). Regression-based quality metrics over-predicted errors as text grew longer, while in gold annotations "error density is largely invariant" to length ([Zhang et al.](https://arxiv.org/abs/2510.22028), COLM 2026, body). The two papers measure different kinds of metric. In both, a model's fault count depends on length in a way that people's does not.

### 3.4 Error density in writing assessment

- **Raters agreed on how many errors an essay had more than on which words they were.** Error-free and error-count measures of second-language essays had interrater reliability up to .94, but raters agreed on which words were errors only .81, and the author "did not attempt to validate" the measures against writing quality ([Polio 1997](https://doi.org/10.1111/0023-8333.31997003), body).
- **The weighted clause ratio scores each clause by its worst error.** An error-free clause scores 1.0, and clauses with errors 0.8, 0.5, or 0.1 as the error grows more serious; the score is the mean over clauses ([Foster and Wigglesworth 2016](https://doi.org/10.1017/S0267190516000027), body). It is a severity-weighted density, normalized by clauses rather than words.
- **Raw error counts mostly measure length.** In e-rater, an automated essay scorer, "raw counts of errors are highly related to essay length", so e-rater uses rates. Its error features correlated .21 to .70 with holistic scores, and essay length alone gave agreement with human scores "almost as good as human" ([Attali and Burstein 2006](https://ejournals.bc.edu/index.php/jtla/article/view/1650), body).

### 3.5 How thresholds are set

- **Translation.** The buyer sets the threshold from expectations (MQM; Godden).
- **Testing.** Standard setting uses either panels who judge test items or examples of work, such as the Angoff method, or methods that compare people already judged qualified and unqualified, such as the contrasting groups and borderline group methods ([Zieky and Perie, ETS cut scores primer](https://www.ets.org/Media/Research/pdf/Cut_Scores_Primer.pdf), body). The contrasting groups method, which picks the cut that best separates responses a judge called acceptable from those called unacceptable, is the closest established method to fitting a threshold to Shane's reviews (inference).
- **No source fits a threshold to one reviewer's decisions.**

### 3.6 What simple rules would do (computed)

The tables below assume that faults occur independently, sentence by sentence or word by word. They show the behavior of the rules, not measured rates.

Chance that a rule failing a scale on any flagged fault fails a response:

| Chance a sentence has a fault | 10 sentences | 25 sentences | 50 sentences | 100 sentences |
|---|---|---|---|---|
| 1% | 10% | 22% | 39% | 63% |
| 2% | 18% | 40% | 64% | 87% |
| 5% | 40% | 72% | 92% | 99% |

This is Shane's concern in numbers: under a rule that fails a scale on any flagged fault, a long response fails almost always even when its writer rarely errs.

Chance that a density rule with a threshold of 5 faults per 1,000 words fails a response, when faults follow a Poisson distribution at the true density shown:

| True faults per 1,000 words | 150 words | 300 words | 600 words | 1,000 words | 2,000 words |
|---|---|---|---|---|---|
| 2.5 | 31% | 17% | 7% | 4% | 1% |
| 5 | 53% | 44% | 35% | 38% | 42% |
| 10 | 78% | 80% | 85% | 93% | 99% |

At 150 words, one fault exceeds the threshold, so the density rule becomes the any-fault rule. A response whose writer is well under the threshold (2.5 per 1,000) still fails 31% of the time at 150 words. Short responses would need a separate rule, such as the logarithmic tolerance in [section 3.3](#33-length).

### 3.7 The three options for Tenor

| Option | What it does well | What goes wrong | Evidence |
|---|---|---|---|
| A. The rubric judge decides pass or fail from the whole response; tags are evidence only. | It matches how the more reliable human scores were produced: a direct judgment of the whole text. It needs no threshold and handles length without a formula. | The verdict depends on the judge's reading, which is harder to audit than a count, and the judge may pass a response whose tags look damning or fail one with no tags. Model judges also have their own length biases ([the companion document, section 2.5](judges-and-agreement.md#25-bias-toward-longer-or-padded-answers)). | Direct scores matched expert annotations better than span-derived scores in ESA and xCOMET, though not in AutoMQM. |
| B. A rule over the tags fails a scale when its faults per 1,000 words, weighted by severity, pass a threshold fitted to the person's reviews. | It is transparent and repeatable given the tags, and its threshold is tied to the person. | Model tags overlap human tags poorly. Below about 250 words the rule is unstable, and at 150 words one fault fails the scale. Fitting a threshold needs many reviews, and no source has fitted one to one reviewer. In ESA, dividing counts by length weakened their relation to the reviewer's own score. | Sections [3.2](#32-how-well-span-derived-scores-match-peoples-overall-judgments) to [3.6](#36-what-simple-rules-would-do-computed). |
| C. Tenor reports fault density as a measured value with no threshold. | It needs no threshold to justify, and it shows trends across runs and differences between versions. | It does not give a verdict, so it cannot answer whether a scale passed. | It is how e-rater and MQM use rates before a threshold is applied. |

### 3.8 Recommendation for question 3

Use option A, and add option C. Test option B later as a challenger to the judge.

- **The rubric states the tolerance in words.** An example: "Fail this scale only if the faults would make this reader stop, misread, or need to ask. One vague sentence in a long response does not fail the scale unless that sentence carries the main point." (Inference, and the wording is illustrative.)
- **Each tag carries a severity defined by its cost to the reader.** Minor means the reader notices but loses nothing. Major means the reader slows down, rereads, or has to infer. Critical means the reader would act wrongly or miss the point. (My proposal, untested.)
- **A critical tag fails the scale by rule, enforced in code**, following MQM's convention.
- **The judge returns the verdict, the category, and the tags it relied on.**
- **Tenor reports, for each scale, the counts of minor, major, and critical tags, the word count, and the severity-weighted density per 1,000 words.** A density is shown only for responses of at least about 250 words. Below that, only the counts are shown, because density is unstable there (Multi-Range Theory; [section 3.6](#36-what-simple-rules-would-do-computed)).
- **Test option B once there are about 100 reviews of a scale with accepted or rejected tags.** Fit Shane's verdicts on the severity-weighted counts and the logarithm of word count, using the contrasting groups idea, and compare the rule's agreement with Shane's later reviews against the judge's. Adopt the rule only if it agrees better (inference). About 100 is a rough figure: at 50 reviews, agreement is known only to within about plus or minus 0.1 ([the companion document, question 10](judges-and-agreement.md#question-10-estimating-agreement-from-few-reviews)).

- **Tradeoff.** Option A puts the decision in a model's reading, which drifts with model versions and is harder to explain than a count. Option C's numbers and option A's verdict can disagree, and the review queue should show both when they do.
- **What I am least sure of.** The evidence that direct judgments beat span-derived scores comes from translation, where people marked the spans, and one of three studies found the reverse.

## 4. The result of an eval

### 4.1 Separate scores against one overall score

- **Separate scores serve feedback, and one score serves grading.** A review of rubric research concludes that analytic rubrics, which score each trait separately, are "better for feedback", and holistic rubrics, which give one score, are "better for grading" ([Brookhart 2018](https://www.frontiersin.org/articles/10.3389/feduc.2018.00022/pdf), body).
- **Trait scores correlate strongly, but still reveal some writers' weak spots.** In TOEFL writing, analytic dimension scores correlated above 0.90 at the true-score level and "did not contribute as much as desired" beyond the holistic score, but "more than 10%" of examinees had a profile that differed across dimensions ([Lee, Gentile, and Kantor 2008](https://files.eric.ed.gov/fulltext/EJ1111378.pdf), body).
- **One rater scoring every trait inflates their correlation.** When one rater scored all traits, the trait scores correlated 0.67, against 0.54 when a different rater scored each trait, and the data supported "at best, only two factors" ([Lai, Wolfe, and Vickers 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC5965510/), body). This halo effect is an argument for a separate judge call per scale (inference).
- **Raters varied more on trait scales than on one holistic scale.** In a small study of essay marking, the rater accounted for a small share of score variance on the holistic scale (4%) and the largest share on trait scales, up to 74% on style ([Barkaoui 2007](https://yorkspace.library.yorku.ca/bitstreams/3c0040b2-b830-4e8a-bea6-8611d317732d/download), body).
- **For model judges, analytic prompts did worse than holistic ones** ([Huynh et al. 2026](https://arxiv.org/abs/2605.06283), body).

### 4.2 Combining verdicts into one decision

- **A conjunctive rule is only as reliable as its least reliable part.** In a conjunctive rule, every part must pass, and "the least reliable score controls" ([Zieky and Perie](https://www.ets.org/Media/Research/pdf/Cut_Scores_Primer.pdf), body). In a medical examination, the overall pass or fail decision had κ 0.49, and conjunctive rules can "ruin the reliability" ([Möltner et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4606479/), body). In a simulation of combining university course grades, a conjunctive rule failed 31% of students whose true grades qualified them in one setting, against 2% for a compensatory rule that averages grades ([Yocarini 2019](https://repub.eur.nl/pub/119594/thesisirisyocarini.pdf), body).
- **For Tenor, a conjunctive rule over six scales fails good responses often (computed).** If the judge wrongly fails a good response on each scale 5%, 10%, or 15% of the time, independently, a good response fails overall 26%, 47%, or 62% of the time. If each scale passes 70%, 80%, or 90% of the time independently, all six pass 12%, 26%, or 53% of the time.
- **No aggregation is neutral.** HELM's authors write, "We do not believe there exists a universal aggregation" ([HELM](https://arxiv.org/abs/2211.09110), body). Applying different voting rules to the same benchmark results changed which system ranked first ([Vote'n'Rank](https://arxiv.org/abs/2210.05769), body).
- **Some benchmarks do report a share of criteria met.** [HealthBench](https://arxiv.org/abs/2505.08775) scores the share of rubric points a response earns, and [InfoBench](https://arxiv.org/abs/2401.03601) the share of decomposed requirements a response meets (bodies). Both are compensatory totals over many criteria, which Tenor's six correlated scales are not (inference).

### 4.3 How eval tools compare two versions

- **[EvalLM](https://arxiv.org/abs/2309.13633)** shows, for each criterion, how often each of two prompts wins or ties, so tradeoffs between criteria are visible (body).
- **[promptfoo](https://www.promptfoo.dev/docs/configuration/expected-outputs/)** reports a pass rate equal to the share of test cases in which all assertions passed, which is a conjunctive rule (documentation).
- **[Braintrust](https://www.braintrust.dev/docs/evaluate/compare-experiments)** shows the regressions and improvements on each score, an average over all scores, and labels a comparison as an improvement, a regression, a tradeoff, or a tie (documentation).
- **[LangSmith](https://docs.langchain.com/langsmith/compare-experiment-results)** shows, per metric, how many runs got better and how many got worse (documentation).
- **None of these tools' documentation shows a test of whether a difference could be chance.**
- **Use paired differences.** For model evals, Miller recommends analyzing paired differences between two systems on the same questions, which removes the variance between questions ([Miller 2024](https://arxiv.org/abs/2411.00640), body).
- **Correct for many comparisons.** Counting the datasets on which a difference is significant is invalid without a correction for the number of comparisons ([Dror et al. 2017](https://arxiv.org/abs/1709.09500), body).
- **The person's criteria change as the person reviews.** People's criteria drift as they grade outputs ([Shankar et al. 2024](https://arxiv.org/abs/2404.12272), body), so reviews from weeks apart may not measure the same thing (inference).

### 4.4 What a comparison between two versions should show

For each scale and each reader, over the same scenarios:

1. The pass rate of each version.
2. The number of scenarios that moved from pass to fail, and the number that moved from fail to pass.
3. An exact McNemar test on those two counts, which is a sign test on the scenarios whose verdict changed. The table below gives the smallest split that is significant at α = 0.05 (computed):

   | Scenarios whose verdict changed | Smallest significant split |
   |---|---|
   | 5 | None is significant |
   | 8 | 8 to 0 |
   | 10 | 9 to 1 |
   | 15 | 12 to 3 |
   | 20 | 15 to 5 |

4. A warning about multiple comparisons. With no real change, the chance of at least one apparent regression at α = 0.05 is 26% across 6 scales and 60% across 18 scale and reader pairs (computed). Flag only differences that survive a correction such as Holm's, and show the rest as leads to read.
5. The judge's measured agreement with the person on that scale, from the blind audit described in the companion document. A change in pass rate smaller than the judge's error rate cannot be told apart from judge error (inference).
6. The change in fault density per 1,000 words, by fault type (option C in [section 3.7](#37-the-three-options-for-tenor)).
7. Links to the scenarios whose verdict changed, so the person can read them.

A comparison should name no overall winner. A tradeoff, where one scale improved and another regressed, is a result to show, not to resolve with a formula.

### 4.5 Recommendation for question 4

Report per-scale verdicts for each reader, with no overall pass or fail and no headline count of scales passed. A count of scales passed treats the six scales as interchangeable and hides which one failed, and the scales are correlated, so the count overstates how much independent evidence it holds (Lee, Gentile, and Kantor; Lai, Wolfe, and Vickers). An overall pass or fail that requires every scale to pass would fail about half of good responses if the judge errs 10% of the time on each scale (computed).

An optional gate can block a version on things that are exact or nearly so: exact checks, such as a banned phrase, and critical faults.

- **Tradeoff.** Without one number, a dashboard cannot rank versions at a glance, and someone has to read six verdicts per reader. If Shane wants one number for a trend line, the share of (scenario, scale) verdicts passed for one reader is the least misleading choice, as long as it is always shown next to the per-scale breakdown (inference).
- **What I am least sure of.** Whether separate verdicts carry separate information for Tenor's scales. Essay scoring found trait scores correlated above 0.90, so if Tenor's six scales turn out to move together, fewer scales might do as well.

## Recommendations

| Question | Recommendation | Main tradeoff | What I am least sure of |
|---|---|---|---|
| 1. Dimensions | Six dimensions with defined levels: expertise, context, purpose, attention, relation and state, and kind. Store an editable written target per scale, and give the judge the targets. | A persona verdict measures Shane's model of a reader, which only reviews from people in that role can test. | Whether state (upset or neutral) belongs to the persona or the scenario, and whether a judge can apply the attention levels. |
| 2. Overrides | Merge the overrides into one target per scale in code. Give the person's judge the target, each override's reason, and two to four balanced examples. Keep a persona verdict and a person verdict. Ask the reviewer "would I pass this?". | Twice the judge calls and results. | Whether examples help at all, since two studies found little or no gain. |
| 3. Faults to verdict | The rubric judge decides from the whole response against a tolerance stated in words, and a critical fault fails the scale by rule. Report counts, word count, and severity-weighted density. Test a fitted density rule once there are about 100 reviews of a scale. | The verdict rests on a model's reading, which is harder to audit than a count. | The evidence for direct judgments comes from translation, and one of three studies points the other way. |
| 4. Eval result | Per-scale verdicts per reader, no overall pass or fail. A comparison shows pass rates, pass-to-fail and fail-to-pass counts, an exact test, a multiple-comparison warning, judge agreement, and density changes. An optional gate covers exact checks and critical faults. | No single number to rank versions. | Whether Tenor's six scales carry separate information. |

## Method

- **Research agents.** Six research agents searched and read sources in parallel, one for each topic: reader frameworks, expertise and reader needs, personalized judges, judging for others, faults to verdict, and scoring and eval results. Each saved the full text it read into a temporary folder outside the repository and reported each figure with the section it came from. I searched the saved text for the figures this document cites and found them as quoted, with three exceptions:
  - In Hattula et al. 2015, the scanned text is too noisy to find the coefficients, so only the direction of the finding is cited.
  - Engel et al. 2024 was read through a web fetch that saved no text, so its figures were not re-checked.
  - The expertise agent deleted a few saved files. They were error pages from failed downloads, and no source text was lost.
- **Calculations.** A Python script using only the standard library computed every number marked (computed). It assumes faults and judge errors are independent.
  - The chance that at least one of n sentences has a fault is 1 − (1 − p)^n.
  - The density rule fails when a Poisson count, whose mean is the true density times words divided by 1,000, exceeds the threshold times words divided by 1,000.
  - The conjunctive failure rate is 1 − (1 − e)^6.
  - The chance of at least one false regression across k comparisons is 1 − 0.95^k.
  - The McNemar thresholds come from an exact two-sided binomial test with p = 0.5.
  - The logarithmic tolerances evaluate the published formula.
- **Cleanup.** The temporary folder was deleted after this document was written. No file in the repository other than this one was changed, and nothing was committed.
- **Not read.** Paywalled originals were not read: Mathes and Stevenson's 1976 book, and Halliday's and Biber and Conrad's books, which were read through the secondary sources named in [section 1.1](#11-how-established-frameworks-describe-a-reader).

## Sources

"Agent, checked" means a research agent read the body and I re-found the cited figures in the saved text. "Agent" means an agent read the body and I did not re-check the figures. "Abstract" means only the abstract was read. "Secondary" means the framework was read through another author's summary.

**Reader frameworks**

| Source | Venue or year | Read by |
|---|---|---|
| [Mayfield Handbook of Technical and Scientific Writing, audience types](https://web.mit.edu/course/21/21.guide/Demo/web/aud-type.htm) | MIT, web edition | Agent, checked |
| Mathes and Stevenson, [reader roles, course slides](https://people.wallawalla.edu/~ralph.stirling/classes/engr480/lectures/2006/lecture2.pdf) | Slides, 2006 | Secondary |
| Halliday's field, tenor, and mode, through [Fenton-Smith](https://www.nucba.ac.jp/themes/s_cic@cic@nucba/pdf/njlcc071/07BFS.pdf) and Poynton's thesis | Secondary | Secondary |
| Biber and Conrad's situational characteristics, through a [course page](https://www.uni-bamberg.de/fileadmin/eng-ling/fs/Chapter_21/3Smallscaleregisteranalysis.html); [Biber 1995](https://jan.ucc.nau.edu/~biber/Biber/Biber%20(1995).pdf) | Secondary; 1995 | Secondary; Agent, checked |
| Bell, Language style as audience design ([DOI](https://doi.org/10.1017/S004740450001037X)) | Language in Society, 1984 | Agent, checked |
| [Clark and Murphy 1982](https://web.stanford.edu/~clark/1980s/Clark,%20H.H.%20&%20Murphy,%20G.L.%20_Audience%20design%20in%20meaning%20and%20reference_%201982.pdf); [Isaacs and Clark 1987](https://web.stanford.edu/~clark/1980s/Isaacs,%20E.A.%20_%20Clark,%20H.H.%20_References%20in%20conversations%20between%20experts%20and%20novices_%201987.pdf); [Schober and Clark 1989](https://web.stanford.edu/~clark/1980s/Schober,%20M.F.%20_%20Clark,%20H.H.%20_Understanding%20by%20addressees%20and%20overhearers_%201989.pdf); [Clark 1996](https://web.stanford.edu/~clark/1990s/Clark,%20H.H.%20_Communities,%20commonalities,%20and%20communication_%201996.pdf) | 1982 to 1996 | Agent, checked |
| [ISO 24495-1, Plain language, final draft sample](https://cdn.standards.iteh.ai/samples/78907/43608e20875f4928a5b6aa27fa1630ce/ISO-FDIS-24495-1.pdf) | ISO/FDIS | Agent, checked |
| [CDC Clear Communication Index user guide](https://www.cdc.gov/ccindex/pdf/clear-communication-user-guide.pdf) | CDC | Agent, checked |
| [Diátaxis](https://diataxis.fr/) | Web | Agent, checked |
| DITA 1.3 information typing | OASIS specification | Agent, checked |
| [Coh-Metrix T.E.R.A.](https://soletlab.asu.edu/t-e-r-a/) | Web | Agent, checked |
| Cachola et al., [readability judgments](https://arxiv.org/abs/2508.19221) | arXiv, 2025 | Agent, checked |
| Trott and Rivière, [GPT-4 readability ratings](https://arxiv.org/abs/2410.14028) | arXiv, 2024 | Agent, checked |
| [ELI-Why](https://arxiv.org/abs/2506.14200) | arXiv, 2025 | Agent, checked |

**Expertise and reader needs**

| Source | Venue or year | Read by |
|---|---|---|
| [Kalyuga 2007, expertise reversal effect](https://www.uky.edu/~gmswan3/EDC608/Kalyuga2007_Article_ExpertiseReversalEffectAndItsI.pdf) | Educational Psychology Review, 2007 | Agent, checked |
| [Tetzlaff et al. 2025, meta-analysis](https://doi.org/10.1016/j.learninstruc.2025.102142) | Learning and Instruction, 2025 | Abstract |
| [McNamara et al. 1996](https://doi.org/10.1207/s1532690xci1401_1) | Cognition and Instruction, 1996 | Through Kalyuga |
| [McCarthy et al. 2020, replication](https://easychair.org/publications/preprint/4Krz) | EasyChair preprint, 2020 | Agent, checked |
| [Pichert and Anderson 1977](https://www.ideals.illinois.edu/items/17804/bitstreams/63883/data.pdf) | Journal of Educational Psychology, 1977 | Agent, checked |
| [Nielsen 2008, How little do users read?](https://www.nngroup.com/articles/how-little-do-users-read/) | Nielsen Norman Group | Agent, checked |
| [Morkes and Nielsen 1997](https://www.nngroup.com/articles/concise-scannable-and-objective-how-to-write-for-the-web/) | Nielsen Norman Group | Agent, checked |
| Army Regulation 25-50, Preparing and Managing Correspondence | US Army; a state government copy | Agent, checked |
| [Ko, DeLine, and Venolia 2007](https://doi.org/10.1109/ICSE.2007.45) | ICSE 2007 | Agent, checked |
| [Dagenais et al. 2010](https://doi.org/10.1145/1806799.1806842) | ICSE 2010 | Agent, checked |
| [Tian et al. 2022, commit messages](https://doi.org/10.1145/3510003.3510205) | ICSE 2022 | Agent, checked |
| [Herhausen et al. 2023](https://doi.org/10.1177/00222429221119977) | Journal of Marketing, 2023 | Agent, checked |
| [Crolic et al. 2022](https://doi.org/10.1177/00222429211045687) | Journal of Marketing, 2022 | Agent, checked |
| [Packard and Berger 2021](https://academic.oup.com/jcr/article-pdf/47/5/787/36105690/ucaa038.pdf) | Journal of Consumer Research, 2021 | Agent, checked |
| [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Anthropic documentation, read 2026-12-06 | Agent, checked |
| [GPT-4.1 prompting guide](https://developers.openai.com/cookbook/examples/gpt4-1_prompting_guide); [latest model guide](https://developers.openai.com/api/docs/guides/latest-model) | OpenAI documentation, read 2026-12-06 | Agent, checked |
| [Gloaguen et al. 2026, context files for coding agents](https://arxiv.org/abs/2602.11988) | arXiv, v1 and v3 | Agent, checked |
| [IFScale](https://arxiv.org/abs/2507.11538) | arXiv, 2025 | Agent, checked |

**Personalized judges**

| Source | Venue or year | Read by |
|---|---|---|
| [Janus, Multifaceted Collection](https://arxiv.org/abs/2405.17977) | arXiv, 2024 | Agent, checked |
| [Personalized Soups](https://arxiv.org/abs/2310.11564) | arXiv, 2023 | Agent, checked |
| [PersonaHub](https://arxiv.org/abs/2406.20094) | arXiv, 2024 | Agent, checked |
| [PRISM](https://arxiv.org/abs/2404.16019) | NeurIPS 2024 | Agent, checked |
| [LaMP](https://arxiv.org/abs/2304.11406) | ACL 2024 | Agent, checked |
| [PrefEval](https://arxiv.org/abs/2502.09597) | ICLR 2025 | Agent, checked |
| [FSPO](https://arxiv.org/abs/2502.19312) | arXiv, 2025 | Agent, checked |
| [X+Slides](https://arxiv.org/abs/2606.19256) | arXiv, 2026 | Agent, checked |
| [Park et al. 2024, generative agents of 1,000 people](https://arxiv.org/abs/2411.10109) | arXiv, 2024 | Agent, checked |
| [SynthesizeMe](https://arxiv.org/abs/2506.05598) | arXiv, 2025 | Agent, checked |
| [Orlikowski et al. 2023, the ecological fallacy in annotation](https://arxiv.org/abs/2306.11559) | ACL 2023 | Agent, checked |
| [Hu and Collier, the persona effect](https://arxiv.org/abs/2402.10811) | arXiv, v2 | Agent, checked |
| [Jury learning](https://arxiv.org/abs/2202.02950) | CHI 2022 | Agent, checked |
| [RBD](https://arxiv.org/abs/2611.31640) | arXiv, 2026 | Agent, checked |
| [LoRe](https://arxiv.org/abs/2504.14439) | arXiv, 2025 | Agent, checked |
| [UAVRF](https://arxiv.org/abs/2604.00997) | arXiv, 2026 | Agent, checked |
| [PLUS](https://arxiv.org/abs/2507.13579) | arXiv, 2025 | Agent, checked |
| [PersEvalBench](https://arxiv.org/abs/2610.19314) | arXiv, 2026 | Abstract |
| [PersonaJudge](https://arxiv.org/abs/2607.05742) | arXiv, 2026, through the companion document | Agent, checked |
| [Balepur et al., MySQA](https://arxiv.org/abs/2603.16120) | arXiv, 2026 | Agent, checked |
| [LLM-Rubric](https://arxiv.org/abs/2501.00274) | ACL 2024, through the companion document | Agent, checked |
| [DITTO](https://arxiv.org/abs/2406.00888) | arXiv, 2024 | Agent, checked |

**Judging for others**

| Source | Venue or year | Read by |
|---|---|---|
| [Eyal, Steffel, and Epley 2018, Perspective mistaking](https://doi.org/10.1037/pspa0000115) | Journal of Personality and Social Psychology, 2018 | Agent, checked |
| [Camerer, Loewenstein, and Weber 1989, The curse of knowledge in economic settings](https://www.cmu.edu/dietrich/sds/docs/loewenstein/CurseknowledgeEconSet.pdf) | Journal of Political Economy, 1989 | Agent, checked |
| [Tullis and Feder](https://doi.org/10.3758/s13421-022-01382-3) | Memory and Cognition | Agent, checked |
| [Hayes and Bajzek 2008](https://doi.org/10.1177/0741088307311209) | Written Communication, 2008 | Abstract |
| [Hinds 1999](https://doi.org/10.1037/1076-898x.5.2.205) | Journal of Experimental Psychology: Applied, 1999 | Abstract |
| [Hoch 1988](https://doi.org/10.1086/209169) | Journal of Consumer Research, 1988 | Abstract |
| [Hattula et al. 2015](https://doi.org/10.1509/jmr.13.0296) | Journal of Marketing Research, 2015 | Agent |
| [Engel et al. 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11286712/) | PMC, 2024 | Agent |
| [Röttger et al. 2022, descriptive and prescriptive annotation](https://aclanthology.org/2022.naacl-main.13/) | NAACL 2022 | Agent, checked |
| [Weerasooriya et al. 2023, vicarious offense](https://aclanthology.org/2023.emnlp-main.713/) | EMNLP 2023 | Agent, checked |
| [ModelCitizens](https://arxiv.org/abs/2507.05455) | arXiv, 2025 | Agent, checked |
| [Szymanski et al.](https://arxiv.org/abs/2410.20266) | arXiv, through the companion document | Agent, checked |

**Faults to verdict**

| Source | Venue or year | Read by |
|---|---|---|
| [MQM scoring models](https://themqm.org/mqm-pillars/the-mqm-scoring-models/) | themqm.org, read 2026-12-06 | Agent, checked |
| [Lommel et al. 2014, Multidimensional Quality Metrics](https://www-live.dfki.de/fileadmin/user_upload/import/7717_77-374-1-PB.pdf) | Tradumàtica, 2014 | Agent, checked |
| [Freitag et al. 2021](https://arxiv.org/abs/2104.14478) | TACL 2021 | Agent, checked |
| [Godden 2002, SAE J2450](https://aclanthology.org/W02-0716/) | ACL workshop, 2002 | Agent, checked |
| [Kocmi et al. 2024, Error Span Annotation](https://arxiv.org/abs/2406.11580) | WMT 2024 | Agent, checked |
| [xCOMET](https://arxiv.org/abs/2310.10482) | TACL 2024 | Agent, checked |
| [AutoMQM](https://arxiv.org/abs/2308.07286) | WMT 2023 | Agent, checked |
| [GEMBA-MQM](https://arxiv.org/abs/2310.13988) | WMT 2023 | Agent |
| [INSTRUCTSCORE](https://arxiv.org/abs/2305.14282) | EMNLP 2023 | Agent |
| [TIGERScore](https://arxiv.org/abs/2310.00752) | TMLR 2024 | Agent |
| [FineSurE](https://arxiv.org/abs/2407.00908) | ACL 2024 | Agent |
| [FActScore](https://arxiv.org/abs/2305.14251) | EMNLP 2023 | Agent |
| [Multi-Range Theory](https://arxiv.org/abs/2405.16969) | arXiv, 2024 | Agent, checked |
| [Non-linear scoring model](https://arxiv.org/abs/2511.13467) | arXiv, 2025 | Agent, checked |
| [Gladkoff et al. 2022](https://arxiv.org/abs/2111.07699) | LREC 2022 | Agent, checked |
| [Domhan and Zhu 2025](https://arxiv.org/abs/2505.01761) | arXiv, 2025 | Agent, checked |
| [Zhang et al., length and error density](https://arxiv.org/abs/2510.22028) | COLM 2026 | Agent, checked |
| [Polio 1997](https://doi.org/10.1111/0023-8333.31997003) | Language Learning 47(1), 1997 | Agent, checked |
| [Foster and Wigglesworth 2016](https://doi.org/10.1017/S0267190516000027) | Annual Review of Applied Linguistics, 2016 | Agent, checked |
| [Attali and Burstein 2006, e-rater V.2](https://ejournals.bc.edu/index.php/jtla/article/view/1650) | Journal of Technology, Learning, and Assessment 4(3), 2006 | Agent, checked |

**Scoring and eval results**

| Source | Venue or year | Read by |
|---|---|---|
| [Brookhart 2018](https://www.frontiersin.org/articles/10.3389/feduc.2018.00022/pdf) | Frontiers in Education, 2018 | Agent, checked |
| [Lee, Gentile, and Kantor 2008, Analytic scoring of TOEFL CBT essays](https://files.eric.ed.gov/fulltext/EJ1111378.pdf) | ETS Research Report RR-08-01, 2008 | Agent, checked |
| [Lai, Wolfe, and Vickers 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC5965510/) | Educational and Psychological Measurement, 2015 | Agent, checked |
| [Barkaoui 2007](https://yorkspace.library.yorku.ca/bitstreams/3c0040b2-b830-4e8a-bea6-8611d317732d/download) | Assessing Writing, 2007 | Agent, checked |
| [Huynh et al. 2026](https://arxiv.org/abs/2605.06283) | arXiv, 2026 | Agent, checked |
| [Zieky and Perie, A primer on setting cut scores](https://www.ets.org/Media/Research/pdf/Cut_Scores_Primer.pdf) | ETS, 2006 | Agent, checked |
| [Möltner et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4606479/) | GMS Journal for Medical Education, 2015 | Agent, checked |
| [Yocarini 2019, thesis](https://repub.eur.nl/pub/119594/thesisirisyocarini.pdf) | Erasmus University, 2019 | Agent, checked |
| [HELM](https://arxiv.org/abs/2211.09110) | TMLR 2023 | Agent, checked |
| [Vote'n'Rank](https://arxiv.org/abs/2210.05769) | EACL 2023 | Agent, checked |
| [HealthBench](https://arxiv.org/abs/2505.08775) | arXiv, 2025 | Agent, checked |
| [InfoBench](https://arxiv.org/abs/2401.03601) | ACL Findings 2024 | Agent, checked |
| [EvalLM](https://arxiv.org/abs/2309.13633) | CHI 2024 | Agent, checked |
| [promptfoo documentation, expected outputs](https://www.promptfoo.dev/docs/configuration/expected-outputs/) | Read 2026-12-06 | Agent, checked |
| [Braintrust, compare experiments](https://www.braintrust.dev/docs/evaluate/compare-experiments) | Read 2026-12-06 | Agent, checked |
| [LangSmith documentation, compare experiment results](https://docs.langchain.com/langsmith/compare-experiment-results) | Read 2026-12-06 | Agent, checked |
| [Miller 2024, error bars for evals](https://arxiv.org/abs/2411.00640) | arXiv, 2024 | Agent, checked |
| [Dror et al. 2017, replicability analysis](https://arxiv.org/abs/1709.09500) | TACL 2017 | Agent, checked |
| [Shankar et al. 2024, Who validates the validators?](https://arxiv.org/abs/2404.12272) | UIST 2024 | Agent, checked |
