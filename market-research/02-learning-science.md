# 02 — Learning Science a Reviewer App Should Implement

_Last reviewed: 2026-08-18_

A reviewer app is a delivery mechanism for four well-replicated effects. Everything else is packaging.

## 1. Retrieval practice (the testing effect)
Answering a question is a stronger memory operation than re-reading the answer. Implication:
**default every surface to "question first"** — no "study the topic" mode that is really just prose.
Our whole app already does this; the risk is drifting toward content pages later.

## 2. Spaced repetition
Reviewing just before you'd forget beats massed review. Two algorithm families:

| | **SM-2** (SuperMemo 2, 1987) | **FSRS** (Free Spaced Repetition Scheduler, 2022; v6 in 2025) |
|---|---|---|
| Model | Fixed ease-factor formula, same curves for everyone | Fits difficulty / stability / retrievability (DSR) to the learner's own review history; v6 adds a trainable per-user forgetting-curve decay |
| Tuning | Manual ease tweaks | Optimizes parameters from logs |
| Cost/benefit | Trivial to implement (~30 lines) | Benchmarks on 500M+ Anki reviews: **20–30% fewer reviews for the same retention** |
| Availability | Public-domain formula | Open source, ports in JS (`ts-fsrs`), Python, Rust, Go, Swift, Dart |

**Our take:** ship SM-2-lite first (an interval ladder over *missed* questions only, stored locally),
because our question bank is small and every item is a 4-option MCQ, not a free-recall card.
Move to `ts-fsrs` only when the bank is large enough that review-count efficiency matters.
Note the MCQ caveat: recognition items leak the answer through the distractors, so raw flashcard
scheduling over-estimates knowledge — pair any scheduler with shuffled choice order.

## 3. Interleaving & mixed practice
Blocked practice ("30 questions on Assessment") feels better and performs worse than mixing topics.
Implication: a **Mixed drill** should be the default entry point; single-topic drills are a
remediation tool, offered *after* a weak topic is identified — not the main menu.

## 4. Desirable difficulty
Items that are too easy produce fluency illusions. Practical rules used by QBanks:
- Target ~60–75% accuracy in practice — noticeably harder than the real exam.
- Don't reveal the answer until the learner commits (no "peek").
- Delay feedback in exam mode; instant feedback is a *tutor-mode* affordance.

## 5. Feedback design
Instant right/wrong **plus why** beats right/wrong alone, and the rationale should explain the
**distractors** too, not just the key (see [03-item-writing.md](03-item-writing.md)).

## 6. Metacognition
Learners are bad at judging readiness. Two cheap interventions:
- **Confidence tagging** ("sure / not sure") before revealing — flags "confidently wrong" items,
  the highest-value remediation set.
- **Calibration feedback**: "You said you were sure on 12; you got 7." Genuinely under-served by
  every PH reviewer app we looked at.

## 7. Session shape
Short (10–20 items), bounded, ending in a summary. Matches phone usage and gives spaced repetition
a natural unit. Never an endless stream.

## Sources
- [FSRS — Open Spaced Repetition](https://github.com/open-spaced-repetition/free-spaced-repetition-scheduler)
- [awesome-fsrs — implementations in JS/Python/Rust/Go](https://github.com/open-spaced-repetition/awesome-fsrs)
- [What Is FSRS? — SimpleQuizMaker](https://simplequizmaker.com/blog/what-is-fsrs)
- [Spaced Repetition Algorithms: From SM-2 to FSRS — Mindomax](https://www.mindomax.com/spaced-repetition-algorithms)
- [Anki vs Quizlet (2026) — LearnLog](https://learnlog.app/vs/anki-vs-quizlet/) (cites the 2023 Cureus cohort study on Anki and exam scores)
