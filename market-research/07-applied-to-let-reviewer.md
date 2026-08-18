# 07 — Applied to LET Reviewer

_Last reviewed: 2026-08-18_

Everything in files 01–06, filtered through what this repo already has
(`public/app.js`, `public/store.js`, `docs/PRD.md`).

## 1. Where we already match best practice
| Practice | Status here |
|---|---|
| Question-first, retrieval-based | Yes — the app has no passive-reading mode |
| Instant rationale (tutor mode) + a toggle | Yes — `toggleInstant`, plus a post-test review screen |
| Bounded sessions with an end summary | Yes |
| Durable local progress with a schema version + migration | Yes — `Store` v1 with `migrate()` |
| Per-topic mastery (`byTopic`) and mastery rings | Yes |
| Timed mode | Yes — `startQuizTimer` |
| Zero-friction onboarding (no account) | Yes — and worth defending |
| Modelling the real passing rule (50% component floor) | Yes — this is our clearest differentiator |

## 2. Highest-value gaps, ranked

**1. No service worker → not actually offline.** ([06](06-offline-and-data.md))
The app is installable but dies without network. For commuting PH learners this is the biggest
single gap between us and a "real" reviewer. Precache the shell + `questions.js`; one file.

**2. Mastery numbers are raw accuracy.** ([04](04-mastery-and-readiness.md))
`byTopic[c][t] = {total, correct}` reads 100% off a 2-item sample and never decays. Add shrinkage
(`k=5`, `p₀=0.5`) and recency weighting, and always render the sample size next to the percentage.

**3. Missed questions don't come back on a schedule.** ([02](02-learning-science.md))
`sessionWrong` is collected and then dropped. An SM-2-lite queue over missed items (intervals
1/3/7/16 days, reset on a miss) is the biggest retention lever available and needs no new UI beyond
a "Due today (N)" launcher on Home.

**4. `collections` exists in the store but there's no bookmark UI.** ([01](01-market-scan.md))
Every serious QBank has one. Cheapest remaining table-stakes feature.

**5. The exam date is collected and barely used.** ([05](05-engagement-retention.md))
Days-to-exam countdown + a derived daily target ("28 items/day to cover your weak topics") converts
a high-stakes deadline into the app's motivation engine — no badges required.

**6. No item quality loop.** ([03](03-item-writing.md))
We log responses but never look at them per item. A three-flag report (p-value <0.25 or >0.95, dead
distractors) over the existing stats would surface broken items before learners complain.

**7. Confidence tagging / calibration.** ([02](02-learning-science.md) §6)
"Sure / not sure" before reveal → a "confidently wrong" remediation list. Nobody in the PH market
ships this; it's differentiated *and* pedagogically the highest-yield set.

## 3. Deliberately not doing (and why)
| Feature | Why not |
|---|---|
| Global ranking / leaderboards | Needs a backend and a user base; PH evidence favours *class-sized* social, not global |
| Peer answer percentages (UWorld-style) | Same — backend-dependent |
| Leagues / XP economy | Documented XP-farming failure mode; wrong incentive for a deadline-driven exam |
| FSRS | Overkill until the bank and review volume justify it; SM-2-lite first |
| Video lessons / content library | Different product. We are a reviewer, not a course |

## 4. Suggested sequencing
1. Service worker + offline shell (unblocks the core promise)
2. Mastery shrinkage + recency + sample sizes shown
3. SM-2-lite review queue over missed items, surfaced as "Due today"
4. Bookmarks UI over the existing `collections`
5. Exam-date countdown + daily target
6. Confidence tagging + calibration recap
7. Item-quality report (internal tool)

Items 1–4 are all table stakes; 5–7 are where we'd be ahead of Topnotcher and NLE.ph.
