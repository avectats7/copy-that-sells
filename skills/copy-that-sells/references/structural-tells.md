# Structural Tells: What Copy Gives Away After the Words Are Clean

`self-edit.md` removes the surface tells: the banned words, the phrases, the dashes. This file covers what is left when the surface is clean. A headline can pass every word check and still read as machine-written, because of how the piece is built: what it explains, what it names, where it starts, how it ends, and how much its variants look alike.

Read it before you write, not only before you ship. Most of these tells are decided at the idea and structure stage. They are expensive to fix in the self-edit pass.

## Table of contents

- Where this comes from
- What does not transfer to copy
- Ten rules for copy
- The structural check
- Evidence table
- Source

---

## Where this comes from

StoryScope (Russell, Rajendhran, Pham, Iyyer and Wieting, COLM 2026) built a parallel corpus: for each of 10,272 writing prompts, one published human story and one story from each of five models (Claude Sonnet 4.6, GPT-5.4, Gemini 3 Flash, DeepSeek V3.2, Kimi K2.5). 61,608 stories, about 5,000 words each, 304 discourse features per story.

Four results matter for copy.

1. **Structure alone gives AI away.** With every style feature held out, the discourse features separated human from AI writing at 93.2% macro-F1.
2. **Cleaning the surface does not fix the structure.** After a phrase by phrase edit removed cliché, purple prose and redundant exposition from 278 Gemini stories, the structural classifier still caught them at 93.9%, against 95.5% before the edit.
3. **The models converge.** The five models sit in one tight cluster of the feature space and human writers scatter around it. Human stories are rarer: mean rarity percentile 0.71 against 0.49, and for the same prompt the human story was the rarest of six versions 57.8% of the time. The paper uses that rarity as its working proxy for originality.
4. **Claude has its own fingerprint.** It is the most distinctive of the five models: the flattest event escalation, the most uniform voice, a reverent stance toward convention, epilogues and quiet endings. It also has the fewest stories in the rarest 5% and 10% of the feature space.

**The honest limit.** Every number in this file was measured on fiction. Copy is not fiction. The rules below are this skill's reading of the findings for persuasive writing, not measurements on ads. Two consequences:

- Never quote these percentages to a client or a user as proof that their copy is "AI." Name the habit. Leave the corpus out of it.
- Where a rule conflicts with direct-response practice that has a century of testing behind it, the direct-response practice wins, and the rule below says so.

---

## What does not transfer to copy

Several human signals in the paper are wrong for copy. Do not import them.

- **Subplots, loose ends and unresolved endings.** Human fiction carries more of them. Conversion copy has one job and one CTA. A second thread in a landing page is a leak.
- **Time jumps and delayed revelation.** Human fiction holds the main fact back. Copy leads with the point. A withheld promise is a lost reader.
- **Morally ambiguous protagonists.** The copy version of this signal is self-deprecation and the honest concession, covered in rule 8. Not a muddled brand.
- **Plain emotion labels in the brand's voice.** "We're thrilled" is not more human. In brand and client copy the correct emotional register is usually none. The exception is a signed founder voice (Voice 8), where "I was angry about this" can be the most credible line on the page.
- **Direct address as a human marker.** In fiction, talking to the reader is rare and human. In copy, "you" is the register. It proves nothing either way.

What does transfer is everything about explaining too much, vagueness, sensation used as decoration, slow starts, flat volume, the extra ending, convention followed by default, and convergence.

---

## Ten rules for copy

### 1. Land the line. Do not explain it.

The finding: AI narrators explain the theme in 77% of stories against 52% for humans, score higher on moralising (3.94 against 3.28 on a 1 to 5 scale), and use dialogue to argue the point (59% against 34%). The paper calls it over-determination: spelling out the meaning instead of trusting the reader.

In copy it is the line after the line. "Because the details are what matter." "That's what real craftsmanship looks like." "It's a reminder that small habits add up." The body already proved it. The explanation insults the reader and kills the close.

The distinction that matters: the Patek Philippe close ("You merely look after it for the next generation") is not an explanation. It puts what the reader already feels into words the reader had not found. It does not restate the argument. Test the last line: does it add a fact, a turn or an instruction, or does it restate what the reader just understood? Restating dies.

The same reflex shows up in quotes. A testimonial whose only job is to state the moral ("It made me realise sleep is about more than a mattress") is the copy version of philosophical dialogue. Use the quote that carries a fact or a moment instead.

### 2. Name the real thing.

The finding: humans name a specific text, author, brand or place at nearly double the AI rate (47% against 24%), and AI keeps 72% of its references as vague echoes against 50% for humans.

In copy it is the unsourced authority. "Studies show." "Experts agree." "Industry research suggests." "Trusted by leading brands." No name, no number, no date.

Rule: an appeal to authority names the authority, or it does not run. The study and the year. The customer and the result. The competitor, if the comparison is provable. The street the billboard stands on. This is the Ultra-specific U, applied to references and not only to numbers.

### 3. Sell the fact, not the sensation.

The finding: AI renders emotion through the body in 81% of stories against 38% for humans. It reaches for smell in 82% against 57%, piles on sensory density, uses weather and nature more, makes the setting mirror the inner state, and narrates deeper into inner life.

In copy it shows up in three places.

- **The agitation step.** "Your stomach drops when the invoice lands." "That familiar knot in your chest every Sunday night." PAS needs the pain felt. Make it felt through the situation and its cost: "Sunday, 9pm, and the invoice is still not sent. That is two days of float you are lending your client."
- **Sensory garnish on a product that is not sensory.** "The quiet hum of a dashboard that just works." "Fresh as morning coffee." Smell, light, weather and season on a reconciliation tool are decoration the reader reads past.
- **The inner monologue.** "You'll find yourself wondering how you ever managed without it." Report the outcome, not the feeling of arriving at it.

The exception is a product that is sensory: coffee, food, fragrance, fabric, a mattress. There the sense is the proof, and it must be precise. "Notes of citrus" is the vague version. "Picked ten days early, so it is brighter and thinner than last year" is the precise one.

### 4. Start where the stakes are.

The finding: AI builds more investment before the threat arrives (2.99 against 2.76), grounds the opening in a place more clearly, and introduces characters by external description 52% of the time against 30%. Humans, as a fingerprint, introduce characters through what they say.

In copy: the warm-up paragraph before the problem, the lead that sets a scene ("It was a Tuesday like any other..."), and the persona introduced by a description ("Meet Sarah, a busy mother of three who loves her morning run"). The story lead in `frameworks.md` is allowed only when something happens in the first sentence or the stakes arrive in the second. "Maria opened her laptop at 6.47 on a Sunday. She had four hours to close the round." passes. Introduce a person by what they did or said, not by a profile.

### 5. Let one line be louder.

The finding: Claude's most distinctive fingerprint, first in the paper's ranking by uniqueness, is flat event escalation. Event intensity rises less than in any other source, and its voice is the most uniform of the five models.

In copy: every paragraph of a long-copy ad at the same weight, every bullet the same length, every claim stated with the same calm. Nothing builds to the proof or the offer. A sales page is a closing argument, and closing arguments rise.

Rule: in anything longer than a hero, find the one line that carries the idea and give it room: short, alone, after a longer sentence. Build the argument so the proof hits harder than the setup. Hold the voice (that is the voice bank's rule) but not the volume.

### 6. The small close is not an epilogue.

The finding: Claude favours epilogues and quiet endings over abrupt ones, and Gemini produces the tidiest endings and extended wind-downs.

`craft.md` says the close of a long-copy ad is small. Keep that rule. The tell is different: the extra paragraph after the work is done. A warm wrap-up after the CTA. A PS that restates the mood instead of the offer. "We can't wait to see what you build." The test: delete the last paragraph. If the reader loses nothing they need to act, it was the epilogue.

A PS is not an epilogue when it does a job. Bly's PS restates the offer, adds a real deadline, or carries the strongest testimonial. That PS stays.

### 7. Bend the convention once.

The finding: Claude takes a reverent, continuist stance toward convention in 62% of its stories, against 39% to 56% for the other sources. It honours the expected form rather than bending it.

In copy, the expected form is the category's default: the SaaS hero that says what the product does, the fintech ad with a smiling couple, the manifesto that opens with "We believe." Following it is safe and invisible, which is the failure the idea pass already tests for ("Is it slightly uncomfortable to publish?").

Rule: keep the format conventions the reader needs (a pricing grid, a clear CTA, a legal line). Bend the category convention once, on purpose, at the idea level. This is the reframe, the self-deprecation and the negative headline in `frameworks.md`, and the market sophistication rule says when the reader needs it.

### 8. Tell one truth against yourself.

The finding: humans frame the protagonist's choices as morally ambivalent in 59% of stories against 38% for AI. Models make the hero clean.

In copy the hero is the brand, and the AI version is spotless. The copy tradition has the fix already: the Avis move. Admit one true, small, recoverable weakness, and turn it. Do not invent one. A fabricated flaw is a fabricated proof.

### 9. Let other people talk.

The finding: human stories carry more dialogue relative to narration, and Claude's voice is the most uniform of the models. The AI pattern is one narrator voicing everything.

In copy: every line in the brand's voice, every customer paraphrased. The fix is voice-of-customer language, verbatim, from real reviews, tickets and calls (`frameworks.md`). One real customer sentence carries more than a paragraph of brand narration. Only cleared, real quotes. A quote nobody said fails the truth layer.

### 10. Make variants that actually differ.

The finding: the five models cluster in one region of the feature space, the human stories scatter, and Claude produces the fewest stories in the rarest tails of any source: 33 of its 1,377 test stories in the rarest 5%, against 180 for the human source.

This is the rule with the most purchase in copy, because copy ships in sets: alternates, A/B variants, RSA headline inventories, hook banks, email sequences, the twelve billboards across a city. Left alone, a model tends to write every variant on the same skeleton with different words.

Rules:

- **Across a set, vary the structure, not the vocabulary.** Different headline category, different opening move, different length by a real margin, different close. Three variants that open on a number are one variant.
- **In the idea pass, write past the first idea.** The first idea a model reaches for probably sits at the centre of the cluster, where every model's first idea sits. Keep it on the list, then make the remaining candidates move away from it. This is an inference from the convergence finding, not a measurement on copy, and it adds one question to the idea test: would five models write this first?
- **Over a sequence, check the set as a set.** If five emails open the same way, rewrite three openers. If every subject line is a question, change half.

Rarity is not oddness. In the paper, rarity belongs to a whole combination of choices, and the rarest stories are almost evenly split between human and AI. One strange word does not make a line original. A sharper idea does.

---

## The structural check

Run it in the self-edit pass, after the surface check. A yes is a fix.

1. Does the last line explain what the copy meant, instead of adding a fact, a turn or an instruction?
2. Does any claim lean on an unnamed authority ("studies show," "experts agree," "leading brands")?
3. Is pain or pleasure rendered as a body sensation, or is a product that is not sensory dressed in smell, light, weather or an inner monologue?
4. Does the copy warm up before the stakes arrive, or introduce a person by a description instead of an action or a line?
5. In long copy, does every paragraph sit at the same volume, with nothing rising?
6. Is there a paragraph after the work is done (after the CTA, or a PS with no job)?
7. Does the idea follow the category's default when the market is tired of it?
8. Is the brand spotless where one true admission would buy trust?
9. Is every voice on the page the brand's own, when a real customer line exists?
10. Across the set of variants or the sequence, do the pieces share one skeleton?

Report it in Notes as one line, the same way as the banned list: "Structural check: clean," or name the habits you fixed. Do not quote the statistics.

---

## Evidence table

The core features from the paper that the rules above stand on. Values marked % are prevalence; the others are means on the paper's 1 to 5 or ordinal scales. All are measurements on fiction.

| Feature | Human | AI | Rule |
|---|---|---|---|
| Thematic explicitness and moralising | 3.28 | 3.94 | 1 |
| Narrator comments on the theme | 52% | 77% | 1 |
| Dialogue as philosophical debate | 34% | 59% | 1 |
| Explicit named references | 47% | 24% | 2 |
| References as implicit echoes | 50% | 72% | 2 |
| Emotion through the body | 38% | 81% | 3 |
| Smell among the dominant senses | 57% | 82% | 3 |
| Sensory density | 3.66 | 3.93 | 3 |
| Setting as psychological mirror | 3.58 | 4.07 | 3 |
| Environmental and ecological emphasis | 2.83 | 3.21 | 3 |
| Depth of interior access | 3.67 | 3.93 | 3 |
| Investment built before the stakes | 2.76 | 2.99 | 4 |
| Opening spatial grounding | 2.12 | 2.33 | 4 |
| Character introduced by external description | 30% | 52% | 4 |
| Morally ambivalent protagonist | 59% | 38% | 8 |
| Dialogue relative to narration | 2.95 | 2.70 | 9 |

Claude fingerprints (rules 5, 6, 7, 10): flattest event escalation of the five models, most uniform voice, epilogues and flash-forward endings, a reverent stance toward convention (62% against 39% to 56%), and the fewest stories in the rarest 5% and 10% of the feature space.

Features from the paper that this file leaves out on purpose, because they do not belong in conversion copy: subplots and thematic unity, causal chain continuity, resolution by the protagonist's choice or by internal understanding, chronological discontinuity, anachrony, nonlinear framing, rereading forced by a surprise, location variety, fourth-wall breaks and direct reader address, plain emotion labels, spatial granularity. See "What does not transfer to copy."

---

## Source

Jenna Russell, Rishanth Rajendhran, Chau Minh Pham, Mohit Iyyer and John Wieting. "StoryScope: Investigating idiosyncrasies in AI fiction." Published as a conference paper at COLM 2026. University of Maryland and Google DeepMind. arXiv:2604.03136v6 (10 August 2026). Code and data: https://github.com/jenna-russell/storyscope

The model fingerprints are specific to the model versions studied and will drift as models change. The paper measured fiction. This file translates it into copy rules, and any error in the translation belongs to this skill.
