# 08 — Revenue Model Options

_Last reviewed: 2026-08-18_

Written to settle the open debate. Prices and comparators are in
[01-market-scan.md §4](01-market-scan.md#4-pricing-as-of-aug-2026).

## 1. The constraints we're actually working under
- **Price ceiling ≈ ₱299/mo or ₱999 lifetime.** Set by NLE.ph and Topnotcher (₱100/mo), not by us.
- **Demand is deadline-shaped.** LET runs on a cycle; a user is intensely active for ~3–4 months and
  then gone forever. Lifetime value is one cycle unless they fail.
- **Free is a live competitor** (Topnotcher PH web reviewers, Play Store question dumps).
- **We have no billing infrastructure, no accounts, no backend** — state is local-only today. Any
  model requiring subscription management is a large architectural commitment, not a pricing tweak.
- **GCash, not cards**, is the rail that reaches this market.

## 2. The options

### A. Cycle pass (one-time, per exam cycle) — **recommended**
Sell access "through the March 2027 LET" for ~₱399–₱599. Matches UWorld's time-boxed logic and how
students already budget (review center = one payment per cycle). No churn to manage, no recurring
billing, and a natural repeat purchase from repeat takers.
*Cost to build:* payment link + a license key/receipt check. No subscription lifecycle.

### B. Lifetime one-time (NLE.ph's ₱999 "Plan 999")
Simplest to sell, strongest conversion in a market that distrusts recurring charges. Downside:
no repeat revenue, and "lifetime" is a real support obligation. Works best as the *upper* tier
alongside A.

### C. Monthly subscription (₱99–₱299)
The obvious model and probably the wrong one here: users cancel the week after the exam, so you get
2–4 months of revenue while carrying 12 months of billing complexity. Only worth it if we ever serve
multiple exams so a user has a reason to stay.

### D. Freemium with a volume quota — **the gate, whichever price model wins**
NLE.ph's pattern: full capability, limited *volume* (1 practice test/day). Preserves credibility
(the free user sees the real product, including rationales) and makes the paywall bite exactly when
someone gets serious. Far better than crippling features, which teaches users the product is weak.
Our natural quota: **N items/day free; unlimited + mock exams + review queue paid.**

### E. Ads
What free PH reviewers do. Yields very little at our likely scale, degrades a study experience built
around focus, and conflicts with the offline-first promise. Not recommended.

### F. B2B / institutional (TEIs, review centers)
Sell seats to teacher-education colleges or license the engine to a review center. Highest revenue
per deal in this market and the least price-sensitive buyer — but it needs cohort dashboards,
accounts, and a sales motion. A credible *later* pivot, not a v1.

### G. Free, no revenue (portfolio / public good)
Legitimate and worth naming explicitly: it keeps the app account-free, offline-first, and fast, and
it's the only option with zero architectural cost. If the goal is to help people pass the LET rather
than to build a business, this is the honest answer — and it can be revisited once there's usage.

## 3. Recommendation
**D + A: freemium volume quota, converting to a ₱399–₱599 cycle pass**, with an optional ₱999
lifetime tier (B) as the anchor that makes the cycle pass look cheap. Reasons:
- It's the only model whose billing complexity we can actually absorb (one-time payments, GCash link).
- It prices *below* every review center and near NLE.ph's lifetime tier, while our differentiators
  (50% floor modelling, offline, Taglish tone) justify not being the cheapest.
- It survives the deadline-shaped demand curve that kills monthly subscriptions here.

## 4. What has to be true before charging anything
1. A question bank large and good enough that unlimited access is worth ₱500 — quality of rationales
   is the whole value proposition ([03-item-writing.md](03-item-writing.md)).
2. Offline actually works ([06](06-offline-and-data.md)) — it's a headline reason to pay.
3. Accounts or license keys, so a purchase survives a phone wipe. This is the one architectural
   change monetization forces on us; everything else can stay local-first.
4. A refund/guarantee story. Topnotcher's "top 10 nationally → full refund" costs them almost nothing
   and buys enormous credibility. A "didn't pass? next cycle free" guarantee is the cheap version.

## Sources
- [NLE.ph — Pricing Plans](https://nle.ph/pricing/)
- [Topnotcher app](https://topnotcher.app/)
- [UWorld Pricing 2026 — PracticeTestGeeks](https://practicetestgeeks.com/uworld/uworld-pricing)
- [How Much LET Prep Costs in 2026 — SuperTutor PH](https://supertutor.ph/blog/let-cost-2026-prc-fees-review-centres/)
- [Best Online Review Centers in the Philippines 2026 — SchoolFinderPH](https://www.schoolfinderph.com/blog/best-online-review-centers-philippines)
