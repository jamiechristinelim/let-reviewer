# 05 — Engagement & Retention Design

_Last reviewed: 2026-08-18_

## 1. What Duolingo actually proved
Duolingo's gamification stack (XP, streaks, leagues, badges, personalized push) is the most-studied
example in the category: churn cut from ~47% to ~28% in major markets and ~36% YoY DAU growth as of
2025, with one EdTech loyalty study reporting 80% of students crediting gamification for daily use.

The transferable principles:
1. **Pick one daily habit and reinforce only that.** For Duolingo, one lesson. For us: one drill.
   Every surface should ladder up to it; don't ship three competing "goals".
2. **Time-to-value in minutes.** First "I did it" before any account creation. We already win here —
   onboarding is name + track, no sign-up. Protect that.
3. **Layer motivations.** Intrinsic progress (mastery, path) + social (leagues, friends) so there's
   always a second reason to return.
4. **Loss aversion is the engine.** A 200-day streak is expensive to abandon; a 2-day streak isn't.
   Streak *repair* / freeze exists precisely so early streaks don't die and take the user with them.
5. **Notifications are the delivery system.** Personalized timing, not a fixed 8pm blast.

## 2. Where gamification backfires (documented)
A qualitative case study of Duolingo users found gamification misuse producing **XP-farming** —
learners repeating trivial lessons to protect a streak or league position, optimizing the metric
instead of learning. Concrete guards for a reviewer app:
- **Don't award XP for easy repeats.** Weight by item difficulty and novelty; near-zero for a
  question answered correctly twice already.
- **Streak = a real session** (e.g. ≥10 items with ≥1 unseen), not "opened the app".
- **Never make the streak the loudest thing on the home screen** — mastery and the weak-component
  warning should out-rank it. Ours currently shows streak in the stats row; that's about right.
- **A missed day must not erase progress.** Streaks reset; mastery doesn't.

## 3. What fits our product (PH, exam-dated, high-stakes)
Exam-prep motivation differs from language learning: there's a **hard deadline** and real fear.
That means we can lean on *urgency* rather than manufactured fun.
- **Days-to-exam countdown** (we already collect the exam date — currently under-used).
- **A study plan derived from the date**: items/day needed to cover weak topics before the exam.
- **Weakest-component nudge** — "Gen Ed is at 44%, below the 50% floor" is more motivating than a badge.
- **Weekly recap** instead of leagues while we're single-device: what improved, what slipped.
- **Social, if ever:** class/barkada leaderboards (Topnotcher's model) beat global rankings for PH users.

## 4. Notification ethics
The app is a PWA; push is possible but easy to abuse. House rule: **at most one prompt per day,
sent at the user's own usual study time, and always killable in one tap.** Nothing guilt-based.

## Sources
- [Duolingo Gamification Strategy: A Full Case Study (2026) — Trophy](https://trophy.so/blog/duolingo-gamification-case-study)
- [Duolingo gamification explained — StriveCloud](https://www.strivecloud.io/blog/gamification-examples-boost-user-retention-duolingo)
- [Duolingo streak system breakdown — Medium](https://medium.com/@salamprem49/duolingo-streak-system-detailed-breakdown-design-flow-886f591c953f)
- [When Gamification Spoils Your Learning (arXiv)](https://arxiv.org/pdf/2203.16175)
- [How Duolingo Gamified MAU — The PM Repo](https://www.thepmrepo.com/articles/how-duolingo-gamified-monthly-active-users-lessons-in-habit-formation)
