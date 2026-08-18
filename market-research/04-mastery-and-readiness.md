# 04 — Mastery Estimation & Readiness Scoring

_Last reviewed: 2026-08-18_

"Am I ready?" is the question every reviewer app is actually being paid to answer. Approaches,
cheapest first:

## 1. Rolling accuracy (what most PH apps do)
`correct / attempted` per topic. Honest, trivial, and misleading in two ways: it treats a 3-item
sample like a 60-item one, and it never decays — a topic you nailed in June still reads 90% in September.

**Fixes that cost almost nothing:**
- **Shrinkage toward the mean:** `mastery = (correct + k·p₀) / (attempted + k)` with `k ≈ 5`,
  `p₀ ≈ 0.5`. A 2-of-2 topic reads ~64%, not 100%.
- **Recency weighting:** exponential decay (weight `0.9^(sessions ago)`), so mastery reflects now.
- **Show the sample size.** "72% · 18 items" is trustworthy; a bare "72%" is not.

## 2. Readiness gauges (NLE.ph pattern)
NLE.ph shows a circular gauge per subject = **average of the last 3 mock exams**. Cheap, legible,
and resistant to one bad night. Worth copying almost verbatim, with the LET twist below.

## 3. Bayesian Knowledge Tracing (BKT)
Used by Khan Academy and most intelligent tutoring systems. Models each skill as a hidden binary
state (mastered / not) updated after every response with four interpretable parameters:
**initial mastery, learn rate, guess, slip**. Guess matters a lot for us: a 4-option MCQ has a
floor of 0.25, so BKT will *discount* correct answers on easy items — which is the correct behaviour
and something rolling accuracy can't express.

Implementation cost: ~40 lines and one parameter table per component. Parameters can be hand-set
(`p(L0)=0.3, p(T)=0.15, p(G)=0.25, p(S)=0.1`) before there's enough data to fit them.

## 4. Elo / IRT-style ability
Treat each item as having a difficulty rating and each learner an ability rating; both update after
each response. Gives comparability across items of unequal difficulty and produces empirical item
difficulty as a by-product (see [03-item-writing.md](03-item-writing.md) §5). Elo-informed growth
models are an active research line for exactly this setting.

## 5. Communicating readiness

- **Anchor to the real rule.** For LET that's: overall ≥75% **and** ≥50% on every component. A single
  "readiness %" that ignores the floor is worse than useless — a learner at 78% overall with 44% in
  Gen Ed is *failing*, and our app is one of the few that can say so.
- **Predict a band, not a point.** "Likely 72–79%" beats "75%" — it's more honest given small samples.
- **Percentiles / peer stats** (UWorld's "% of users who chose this") add trust, but need a backend
  and a user base. Out of scope while we're local-only.
- **Never let the number only go up.** Decay is what makes it believable.

## 6. Our take (recommended path for this repo)
1. Shrinkage + recency on the existing per-topic accuracy. Half a day.
2. Readiness card = min(component readiness) surfaced against the 50% floor, plus overall projection.
3. BKT per component/topic only once question volume per topic is >20.
4. Elo/IRT and peer percentiles: not before a backend exists.

## Sources
- [Bayesian knowledge tracing — Wikipedia](https://en.wikipedia.org/wiki/Bayesian_knowledge_tracing)
- [Bayesian Knowledge Tracing (BKT) overview — Emergent Mind](https://www.emergentmind.com/topics/bayesian-knowledge-tracing-bkt)
- [Estimating abilities with an Elo-informed growth model (arXiv)](https://arxiv.org/pdf/2411.07028)
- [Representation Learning of Auxiliary Concepts for Improved Student Modeling (arXiv)](https://arxiv.org/pdf/2508.16269)
