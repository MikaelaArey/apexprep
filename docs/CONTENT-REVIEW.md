# Question bank: sources and review status

This explains where ApexPrep's questions come from, how each kind was checked and
what still needs a human expert. Every question in the app is still marked
`status: review`. None has been approved by a human expert yet.

## Why there are no official questions

- **AAMC (MCAT):** the terms of use forbid copying AAMC materials or making
  derivative works from them, including for AI or machine-learning use. Students
  should still take the official AAMC practice exams. They can log those scores
  in ApexPrep's score history.
- **LSAC (LSAT):** real LSAT questions require an LSAC license, and each student
  would also need a LawHub Advantage subscription.

Everything in `content/` is original. Never paste in or paraphrase official
questions.

## The MCAT bank (1,037 questions)

| Source | B/B | C/P | P/S | CARS | Total |
|---|---:|---:|---:|---:|---:|
| Written by hand | 31 | 25 | 23 | 130 | 209 |
| Computed calculations (`scripts/item-models/{bb,cp,ps}.mjs`) | 47 | 121 | 31 | — | 199 |
| Concept sets (`scripts/item-models/concepts-*.mjs`) | 262 | 155 | 212 | — | 629 |
| **Total** | **340** | **301** | **266** | **130** | **1,037** |

There are 40 passages: 26 CARS passages and 14 science passages built around
experiments, with tables. All of their data are invented, although the
phenomena are real.

## The LSAT bank (1,008 questions)

| Source | LR | RC | Total |
|---|---:|---:|---:|
| Written by hand, through October 2026 | 124 | 38 | 162 |
| Formal logic (`scripts/item-models/lsat-logic.mjs`) | 94 | — | 94 |
| Written by hand, November 2026 | 444 | 308 | 752 |
| **Total** | **662** | **346** | **1,008** |

The split follows the scored test: two Logical Reasoning sections and one
Reading Comprehension section, so about two-thirds LR. LSAC's format change in
August 2027 reorders the sections but keeps the same question types and counts.
There are no Logic Games, which left the LSAT in August 2024.

LR question types, by count: Flaw 100, Strengthen 70, Weaken 65, Necessary
Assumption 55, Must Be True 49, Principle 45, Sufficient Assumption 40,
Paradox 40, Main Conclusion 30, Most Strongly Supported 25, Point at Issue 25,
Role 25, Must Be False 21, Parallel Reasoning 20, Parallel Flaw 20, Method 20,
Evaluate 12. The mix roughly follows how often each type appears on recent
tests, with Flaw, Strengthen, Assumption and Inference the most common.

RC has 50 passages with 5 to 8 questions each. Ten are comparative pairs
(Passage A and Passage B), as on the real test. Domains rotate among law,
natural science, social science and the humanities.

### How the November 2026 LSAT questions were checked

Claude (an AI) wrote and checked them. A human expert has not reviewed them.

- **One defensible answer.** Each question was re-read for a second answer
  that could be argued for. The ones found and fixed while writing: "too broad"
  Principle options that would still justify the conclusion (10 replaced), Flaw
  options that named a real second flaw (4), a Weaken option that actually
  strengthened, an argument in a Sufficient Assumption question that was already
  valid without any assumption, and two parallel arguments whose structure
  didn't quite match.
- **Answer length.** Test-wise students learn to pick the longest option. The
  build now reports how often the key is the strictly longest or shortest option
  among hand-written questions. The new LSAT questions were rebalanced so the
  key is the longest option about 15% of the time, close to the 20% you'd
  expect by chance. Older hand-written questions are still at 72% (MCAT) and
  83% (LSAT); see "Still to do."
- **Overlap.** One new Paradox question repeated the shape of two older ones
  (brighter streetlights, more crime reported) and was replaced. No near
  duplicates are flagged by the build.
- **Real-world claims in RC passages.** These were kept to well-established
  points and hedged where the science is unsettled. An expert should still check
  them first: the zebra-stripe and horsefly studies, the deuterium ratio of
  comet 67P, Card and Krueger's New Jersey minimum-wage study, the 2014
  European "right to be forgotten" ruling, Kelo v. City of New London (2005),
  Campbell v. Acuff-Rose (1994, parody as fair use), fecal transplants for
  recurrent C. difficile, Milankovitch cycles and the 100,000-year problem,
  Wegener and continental drift, monarch butterfly navigation, mycorrhizal
  networks and the "mother tree" debate, Ostrom's work on the commons, Venuti on
  foreignizing translation, Booth on unreliable narrators, Sullivan's "form
  follows function," coral bleaching, periodical cicadas, and Australia's
  compulsory voting.

## How each kind was checked

All of this checking was done by Claude (an AI) and by automated tests. None of
it is a substitute for review by a top scorer or a subject expert.

**Computed calculations.** The correct answer is computed in code. Each wrong
option comes from a named mistake, such as leaving out the ½ in ½CV², inverting
a ratio, or slipping a power of ten. Its explanation describes that mistake, so
it is true by construction. The generator skips duplicate options and refuses to
write a question that runs out of distinct ones.

**Concept sets.** A short scenario points to one term in a family of look-alike
terms, for example SN1, SN2, E1 and E2. The wrong options are other terms from
the same family, and each one is explained by its definition. Where a second
term could also be defended as the answer, it is excluded from that question's
options (the set's `not` list).

**Hand-written questions.** Claude wrote each one and then re-read it against
the passage and standard textbook facts. Facts were checked from Claude's own
knowledge. There are no per-item source citations yet.

**Automated checks on every build** (`npm run content`, `npm test`):

- There is exactly one correct answer, every wrong answer has a trap label, and
  every knowledge point exists.
- No explanation refers to an answer letter, because answer order is shuffled.
- Near-duplicate questions are flagged.
- The build reports where correct answers fall. It is currently A 23%, B 26%,
  C 26%, D 25% overall, and A 23%, B 26%, C 27%, D 23% on numeric questions.
- Unit tests check every compiled question: the right number of options, one
  correct answer, an explanation for every option, valid knowledge points, and
  passages linked to their questions.

## Fact-check log

**The original 66 questions (34 LSAT, 32 MCAT):**

- **LSAT:** three explanations named answer letters, or used A/B/C as logic
  symbols that read like answer letters. They were fixed when answer shuffling
  arrived. A full factual re-check of the 34 LSAT originals is still to do.
- **MCAT, re-checked 27 Oct 2026:** every answer key and every calculation was
  re-derived. This included the enzyme-inhibition table, where the values fit
  Km = 1 mM, Vmax ≈ 100 µM/min and an apparent Km of 2 mM with the inhibitor. No
  errors were found. One tag was changed: `mcat-cars-0003` now uses the
  inference knowledge point.

**Fixes made while writing later batches:**

- **`mcat-bb-0027`:** a wrong answer said black-bodied, vestigial-winged flies
  can't undergo crossing over. Male fruit flies really don't, so the option could
  have been true. It was replaced.
- **`mcat-cp-0024`:** the critical-angle question gave sin 42° in the prompt,
  which gave away the answer. It now gives sin 45° for estimating.
- **`mcat-ps-6604`, `mcat-ps-6606`, `mcat-cp-6556`:** these concept questions
  each had a wrong option that could be argued for. The arguable options were
  "self-fulfilling prophecy" for stereotype threat, "in-group bias" for
  ethnocentrism and "surface tension" for capillary rise. Each is now excluded
  from that question.
- **`mcat-cp-6552`:** a garden-hose example for the continuity equation was
  replaced with blood slowing in the capillaries. Why a partly covered hose
  speeds up is really a pressure question, so the example was contestable.
- **Numeric answers:** answers are sorted, and the usual wrong answers sit on
  either side of the correct value. So the correct answer was B or C 76% of the
  time (D only 9%). The item models now offer more wrong answers, and each
  question takes whichever answer slot has been used least. Numeric answers are
  now spread across A–D.

## Difficulty ranking

Within each section, the build ranks every question from easiest (rank 1) to
hardest and gives it a level:

| Level | Share of the section |
|---|---|
| Warm-up | easiest 20% |
| Easy | next 25% |
| Medium | next 25% |
| Hard | next 20% |
| Boss | hardest 10% |

The 1–5 rating behind the rank comes from a rubric in
`scripts/build-content.mjs`:

- the author's 1–5 difficulty
- the number of solution steps in calculations
- the reading load of the prompt and options
- passage questions versus stand-alone questions
- how many wrong answers are subtle traps

These are estimates. Once real students answer the questions, ratings should be
recalibrated from the share who get each question right and from how well it
separates strong students from weak ones.

## Before launch: what an expert should check first

For the LSAT, a 170+ scorer should first check the Principle, Parallel and
Sufficient Assumption questions, where a second defensible answer is most likely,
then the RC passages listed above.


1. **CARS passages that make real historical claims.** These include Kafka and
   Brod, Fermat's margin note, Lamb and Coleridge, Mercator and Peters, Ariès,
   Modern Hebrew and default organ-donor consent. Each claim should be checked
   against a source.
2. **Science passages.** The data are invented. Check that each table is
   realistic and that every conclusion follows from it.
3. **Concept sets.** Look for any remaining case where a look-alike term could
   also be defended as the answer.
4. **Boss-level questions.** The hardest 10% are where a flawed question does
   the most damage to a student's confidence.

The review steps in [CONTENT.md](CONTENT.md#review-before-live) still apply:

1. A top scorer (515+ on the MCAT) checks each question.
2. A second reviewer adds a source for every factual claim.
3. After launch, item analysis from real answers flags weak questions.

## Still to do

- **Answer length in older questions.** In the hand-written questions written
  before November 2026, the key is the longest option 72% of the time in the MCAT
  and 83% in the older LSAT questions. `npm run content` reports this as "key longest." Those
  questions should be rebalanced the same way the new LSAT questions were.
- **Padded wrong answers.** To balance lengths, many new wrong answers carry an
  extra clause ("..., especially on weekends"). A reviewer should watch for
  this becoming a tell of its own and vary it where it reads as filler.
- **Expert review and item analysis.** Every question is still `status: review`.
  The steps in [CONTENT.md](CONTENT.md#review-before-live) apply to the new
  LSAT bank too.
