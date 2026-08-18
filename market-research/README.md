# Market Research — Reviewer / Exam-Prep Apps

A single place for everything we learn about how *good* review apps (board exams, licensure
exams, admission tests) are designed — so product decisions in `docs/PRD.md` can cite evidence
instead of taste.

**Scope:** exam *reviewers* — board/licensure (LET, NLE, CPA, Bar, NCLEX, USMLE), admission
tests (UPCAT, SAT/GRE/GMAT), and the flashcard/QBank tooling students actually use around them.

## Index

| File | What's in it |
|---|---|
| [01-market-scan.md](01-market-scan.md) | The landscape: what UWorld, Anki, Quizlet, Pocket Prep, Topnotcher PH, NLE.ph etc. actually ship, **what they charge**, and the feature set that keeps recurring |
| [02-learning-science.md](02-learning-science.md) | Retrieval practice, spaced repetition (SM-2 → FSRS), interleaving, desirable difficulty — the mechanisms a reviewer app is supposed to deliver |
| [03-item-writing.md](03-item-writing.md) | Question-bank quality: stems, distractors, rationales, item flaws, review workflow |
| [04-mastery-and-readiness.md](04-mastery-and-readiness.md) | How apps estimate "are you ready?" — mastery per topic, BKT/Elo, readiness gauges, percentile framing |
| [05-engagement-retention.md](05-engagement-retention.md) | Streaks, XP, leagues, notifications — what works, and the documented ways gamification backfires |
| [06-offline-and-data.md](06-offline-and-data.md) | Offline-first PWA storage, sync, and progress-durability patterns |
| [07-applied-to-let-reviewer.md](07-applied-to-let-reviewer.md) | The part that matters: which of the above we should adopt, skip, or defer — mapped to this repo |
| [08-revenue-models.md](08-revenue-models.md) | The open debate: pricing models available to us, what each costs to build, and a recommendation |
| [09-design-language.md](09-design-language.md) | Visual teardown of competitors' design languages, patterns worth stealing from other industries, and where our "study journal" system stands |

## Conventions

- One topic per file. Findings first, opinions clearly labelled **Our take**.
- Every non-obvious claim carries a source link inline.
- Dated notes: research goes stale. Each file has a `Last reviewed` line.
- Nothing here is a commitment — commitments live in `docs/PRD.md`.
