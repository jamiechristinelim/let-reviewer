# 01 — Market Scan: What Reviewer Apps Actually Ship

_Last reviewed: 2026-08-18_

## 1. The players

### Global QBanks (the "serious exam" tier)
| App | Exam | Defining traits |
|---|---|---|
| **UWorld** | USMLE, NCLEX, CPA, SAT, bar | Gold-standard QBank. Exam-mirroring UI, long teaching-point rationales with images, per-question peer percentages, custom blocks (timed/tutor mode), notebook, and a spaced-repetition deck built *from* the QBank |
| **Kaplan / Magoosh / Princeton Review** | GRE/GMAT/SAT/MCAT | Video lessons + QBank + full-length simulated exams; score predictors and study plans by exam date |
| **Pocket Prep** | 175+ certification/licensure exams | Mobile-first, short sessions, "Question of the Day", per-domain analytics, exam-readiness estimate. The clearest template for a *phone-sized* reviewer |
| **AMBOSS** | Medical | Library ↔ QBank cross-linking: every rationale deep-links into an encyclopedia article |

### Flashcard / retention tier
| App | Defining traits |
|---|---|
| **Anki** | FSRS scheduling, total user control, decks shared by community (e.g. AnKing for USMLE). A 2023 cohort study found medical students using Anki scored ~6–13% higher on standardized exams than non-users |
| **Quizlet** | Huge pre-made set library, multiple study modes (Learn / Match / Test), gamified and low-friction — better for quick sessions than long-term retention |
| **RemNote / Brainscape** | Notes-plus-cards; confidence-based repetition (rate 1–5, schedule follows) |

### Philippine reviewer apps (our actual neighbourhood)
| App | Notes |
|---|---|
| **Topnotcher PH** (web + app) | Free web reviewers per LET subject; instant green/red feedback; the premium app adds rationales "built from the textbooks you actually use", streaks, accuracy trends, per-topic mastery, class leaderboards and shared topic comments |
| **NLE.ph** | Already reverse-engineered in `docs/PRD.md`: ranking, readiness rating (avg of last 3 mocks), topic-level progress tracker, 10-item timed practice tests with Bloom's tags, collections/bookmarks, freemium + referrals |
| **Nursing Board Exam Reviewer PH, Panyero (Law), various LET apps on Play Store** | Mostly static question dumps + ads. Low bar: no scheduling, no mastery model, no persistence beyond a score list |

## 2. The recurring feature set

Ranked by how consistently it shows up across the serious products:

1. **A question bank with a real rationale per item** — non-negotiable. The rationale, not the score, is the product.
2. **Two modes: tutor (instant feedback) and exam (timed, feedback at the end).** Every QBank has both. We currently only have tutor-style inline feedback.
3. **Per-topic mastery breakdown**, not just an overall score.
4. **A reviewable post-test screen** — every item, your answer, correct answer, rationale, and a way to flag/bookmark.
5. **Bookmarks / collections / "my mistakes" deck** — a way to funnel wrong answers back into practice.
6. **Full-length simulated exam** matching the real test's length, timing and section structure.
7. **A readiness/score estimate** tied to the real exam's passing rule.
8. **Spaced repetition over missed items** (UWorld, Anki, Brainscape) — the single biggest retention lever.
9. **Streaks + daily goal**, short sessions sized for a phone.
10. **Offline access** — the PH market especially; data is expensive and commutes are long.

## 3. What the good ones deliberately *don't* do

- **No infinite-scroll content feed.** Sessions are bounded (10–40 items) and end with a summary.
- **No score inflation.** UWorld is famously "harder than the real thing"; students trust it *because* the percentage feels punishing.
- **No leaderboard as the primary loop.** Where leaderboards exist (Topnotcher classes, NLE ranking) they're secondary to per-topic mastery.

## 4. Pricing (as of Aug 2026)

### Philippine market — the numbers that actually bound our decision
| Product | Price | Model |
|---|---|---|
| **NLE.ph** | Free: **1 practice test/day**. Premium **₱299/mo**. "Plan 999" = **₱999 one-time, lifetime** | Freemium, daily-quota gate, GCash-only payments, progress preserved on upgrade |
| **Topnotcher app** | **₱100/mo**, or **₱500 / 6 months** (≈₱83/mo) | Subscription + a marketing guarantee: full refund if you place in PRC's national top 10 |
| **Topnotcher PH (web reviewers)** | **Free**, ad-supported | Free content is the funnel into the paid app |
| App-based LET review, generally | ~**₱1,999/year** | Cited as the budget alternative in PH cost guides |
| **LET review centers (classroom)** | **₱5,000–₱25,000 per cycle**; e.g. CEVAS ₱5,950 promo / ₱8,950 regular | The real incumbent — and the price anchor students compare against |
| Full DIY LET prep budget | ~**₱8,000–₱12,000 per cycle** (app + books + commute + PRC fees) | |

### Global comparators (for model shape, not for price level)
| Product | Price | Model |
|---|---|---|
| **UWorld NCLEX** | $129 / 30 days → $199 / 90 days → $269 / 180 days; self-assessments ~$39 each | Time-boxed access, priced to the exam cycle, not per month |
| **Pocket Prep** | ~$9.99/mo entry; bundles $14.99–$29.99/mo, ~$99.99/yr; annual ≈20% cheaper | Per-exam-family subscription |
| **Quizlet Plus** | $7.99/mo, or $35.99/yr ($2.99/mo); Unlimited $44.99/yr | Cheap consumer subscription at huge scale |
| **Anki** | Free everywhere except iOS: **$24.99 one-time** | One-time platform fee, no subscription |

### What the pricing tells us
1. **The PH ceiling is low and well-established: ₱100–₱300/month, or ₱999 lifetime.** Anything above
   that competes directly with a classroom review center, which bundles teachers and accountability.
2. **Time-boxing beats monthly for exam prep.** UWorld sells 30/90/180-day windows because demand is
   deadline-shaped: usage spikes for one cycle and then goes to zero. A monthly subscription for a
   product used for ~4 months a year invites churn immediately after the exam; a **cycle pass**
   (priced to the LET cycle, e.g. ₱499 through exam day) matches how people actually buy.
3. **One-time / lifetime pricing works here.** NLE.ph's ₱999 lifetime and Anki's $24.99 both exist
   because learners hate recurring charges for a finite goal. It also removes churn management
   entirely — relevant for a project with no billing team.
4. **The free tier is a quota, not a feature cut.** NLE.ph gates on *volume* (1 test/day), not on
   capability. That preserves the product's credibility while making the paywall unavoidable for
   anyone seriously reviewing.
5. **GCash is the payment rail.** NLE.ph takes GCash only. Card-first checkout would exclude much of
   the market.
6. **Free-and-ad-supported is a real competitor** (Topnotcher PH web). Our floor isn't "cheaper than
   a review center" — it's "better than free."

See [08-revenue-models.md](08-revenue-models.md) for the options this opens up.

## 5. Our take

The differentiators available to us are: **the 50% per-component LET floor** (nobody models this well),
**Taglish tone / local voice**, **offline-first with zero account friction**, and **rationale quality**.
Feature parity with NLE.ph is table stakes; the floor rule and the tone are the moat.

## Sources
- [Best Exam Preparation Apps and Tools for 2026 — Jobaaj](https://www.jobaajlearnings.com/blog/best-exam-preparation-apps-and-tools-for-2026)
- [Anki vs Quizlet (2026) — LearnLog](https://learnlog.app/vs/anki-vs-quizlet/)
- [Quizlet vs Anki comparison — ToolDiscovery](https://www.aitooldiscovery.com/guides/quizlet-vs-anki)
- [Best NCLEX Flashcard Apps — TestPrepInsight](https://testprepinsight.com/best/best-nclex-flashcard-apps/)
- [TOPNOTCHER PH — free online LET reviewer](https://topnotcher.ph/online-let-reviewer/)
- [Topnotcher app — feature list & pricing](https://topnotcher.app/)
- [NLE.ph — Pricing Plans](https://nle.ph/pricing/)
- [UWorld Pricing 2026 — PracticeTestGeeks](https://practicetestgeeks.com/uworld/uworld-pricing)
- [Pocket Prep review & pricing — EduReviewer](https://edureviewer.com/test-prep/pocket-prep-review/)
- [Quizlet Plus cost 2026 — StudyGuides](https://studyguides.com/articles/how-much-is-quizlet-plus-pricing-plans-and-free-alternatives)
- [Anki cost 2026 (iOS one-time $24.99)](https://blog.educate-ai.com/en/anki-pricing-cost-ios-android-desktop)
- [How Much LET Prep Costs in 2026 — SuperTutor PH](https://supertutor.ph/blog/let-cost-2026-prc-fees-review-centres/)
- [LET Review Center Guide 2026 — SchoolFinderPH](https://www.schoolfinderph.com/blog/review-center-guide-let)
- [CEVAS LET review pricing](https://www.cevasphilippines.com/let-review-teachers)
