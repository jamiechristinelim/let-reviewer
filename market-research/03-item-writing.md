# 03 — Question-Bank Quality & Item Writing

_Last reviewed: 2026-08-18_

The bank *is* the product. The reference standard for MCQ construction is the
**NBME Item-Writing Guide** (6th ed.) — written for medical licensure, but the rules are generic.

## 1. Anatomy of a one-best-answer item
- **Stem / vignette** — a scenario carrying the content, not a bare definition prompt.
- **Lead-in** — a single, focused question.
- **Options** — one key + 3–7 distractors, all *homogeneous* with the key (same category, similar
  length and grammar) and all plausible.

**The cover-the-options test:** a well-written item can be answered by a knowledgeable learner with
the options covered. If it can't, the stem is unfocused.

## 2. The two flaw families (NBME taxonomy)
**Testwiseness flaws** — let a test-savvy student score without knowing the content:
- Grammatical cue (only one option agrees with the stem)
- Longest / most-qualified option is correct
- Absolute terms ("always", "never") in distractors
- Word repeats between stem and key
- Convergence (the key shares the most elements with other options)

**Irrelevant-difficulty flaws** — make the item hard for the wrong reasons:
- Long, tangled options; unnecessary negation ("Which is NOT…")
- "All of the above" / "None of the above"
- Vague frequency terms ("usually", "rarely")
- Numeric ranges that overlap or aren't ordered

## 3. Rationale standard for this repo
Every item's `explanation` should do three things:
1. State **why the key is right** in one or two sentences.
2. Say **why the tempting distractor is wrong** (name it).
3. Leave a **transferable takeaway** — the rule, not the fact.

This is exactly the axis Topnotcher markets on ("every question comes with a rationale that
explains why"), and where free PH reviewers are weakest.

## 4. Metadata worth carrying per item
Our schema today is `{id, component, topic, difficulty, stem, choices[], answer, explanation}`.
Worth adding:
| Field | Why |
|---|---|
| `cognitive` (Bloom's: Remembering / Understanding / Applying / Analyzing / Evaluating) | NLE.ph tags this; LET's TOS is explicitly weighted toward higher-order items |
| `subtopic` | Enables real topic-tree mastery (PRD G2) |
| `source` / `reviewed_by` / `reviewed_at` | Provenance; lets us retire bad items |
| `stats` (times shown, times correct) | Empirical difficulty beats the author's guess |

## 5. Empirical item review (cheap psychometrics)
Once items have ~30 responses each, compute per item:
- **p-value** (proportion correct). Flag `<0.25` (broken or mis-keyed) and `>0.95` (no information).
- **Distractor usage** — a distractor chosen by ~0% of learners is dead weight; rewrite it.
- **Point-biserial-ish check** — if strong students get an item wrong more often than weak ones,
  it's probably mis-keyed.

A three-flag report over `state`-collected stats is a weekend's work and would put us ahead of
every free LET reviewer.

## 6. AI-generated items — guardrails
The app already has a Gemini proxy (`server.js`). If we generate items:
- Generate → **run the flaw checklist** → human review before entering the bank. Never straight to learners.
- Require the model to output the distractor rationale; if it can't justify a distractor, the distractor is bad.
- Tag `source: "generated"` so we can measure whether generated items underperform authored ones.

## Sources
- [NBME Item-Writing Guide](https://www.nbme.org/educators/item-writing-guide)
- [NBME Item-Writing Guide, 6th ed. (PDF)](https://www.nbme.org/sites/default/files/2021-02/NBME_Item%20Writing%20Guide_R_6.pdf)
- [Checklist for Writing Multiple-Choice Items — Univ. of Florida (PDF)](https://cpe.pharmacy.ufl.edu/wordpress/files/2022/09/Checklist-for-Writing-MCQs.pdf)
- [Topnotcher app — rationale positioning](https://topnotcher.app/)
