# 09 — Design Languages: Teardown & Borrowed Best Practices

_Last reviewed: 2026-08-18. Marketing sites and free surfaces visited directly on this date;
logged-in QBank interiors are marked **[reported]** where I'm relying on published descriptions
rather than my own observation._

## 1. What the competition actually looks like

### NLE.ph — "SaaS default" *(observed)*
- **Palette:** indigo/violet primary (~`#4F46E5`) on white with a lavender-tinted hero band; near-black navy ink.
- **Type:** single geometric sans throughout, very heavy display weights, tight tracking on headlines.
- **Form:** centered marketing column, one high-contrast pill CTA ("Start Practicing for FREE"),
  icon + heading + prose feature blocks, arrow-glyph bullet lists.
- **Read:** competent, generic, trustworthy-ish. It looks like every B2B SaaS template of the last
  five years, which is both its strength (familiar, no learning curve) and its ceiling (nothing
  about it says *Philippine nursing boards*). Zero personality budget spent.

### Topnotcher PH (free web reviewers) — "ad-supported content site" *(observed)*
- **Palette:** black/graphite chrome, red accent, white body.
- **Form:** WordPress article layout. Breadcrumb → H1 → **ad unit above the fold** → several hundred
  words of SEO prose → *then* the quiz. A sticky ad overlay and a floating "back to top" sit on top
  of the content while you read.
- **Read:** the design serves the ad model, not the learner. The actual product — the quiz — is the
  last thing you reach. This is exactly the experience our app should feel like an escape from, and
  it's the clearest argument in the repo for why "better than free" is achievable
  ([08-revenue-models.md](08-revenue-models.md)).

### Quizlet — "consumer scale, high energy" *(observed)*
- **Palette:** saturated indigo `#4255FF` primary, pastel per-category card colors (mint, teal, rust).
- **Type:** heavy rounded-geometric sans, big and confident.
- **Form:** search bar as the primary navigation element, pill buttons, illustrated product cards
  with real UI shown inside them.
- **Read:** built for browsing a library of millions of sets. Discovery-first. Not our problem shape —
  we have one exam, not a marketplace — but the **product-in-a-card** pattern (show the UI, don't
  describe it) is worth stealing for any landing page we build.

### Duolingo — "toy-like, single-action" *(observed)*
- **Palette:** signature green `#58CC02`, white ground, near-total absence of secondary chrome.
- **Type:** rounded, friendly display (Feather-style), **uppercase button labels**.
- **Form:** mascot illustration as the emotional center; exactly **two** buttons on the entire first
  screen; chunky buttons with a hard bottom edge that gives a physical, pressable quality.
- **Read:** the most disciplined screen in the set. One decision per screen, everything else deleted.
  The *restraint* is the lesson, not the cartoon owl.

### Brilliant — "premium, editorial, tactile" *(observed)*
- **Palette:** warm off-white paper with a faint grid texture, restrained green and violet accents.
- **Type:** **serif display + geometric sans body** — the only competitor pairing a serif.
- **Form:** rounded-rectangle "pill" containers everywhere (even the nav bar floats as a pill), and
  an *interactive diagram* as the hero instead of a screenshot or a stock photo.
- **Read:** closest in spirit to our own "study journal" identity, and proof that a serif +
  paper-toned ground reads as *premium* rather than dated. Their hero teaches the product by letting
  you touch it.

### Pocket Prep — "warm, human, exam-anxious-friendly" *(observed)*
- **Palette:** cream/blush ground (`#FDF6EF`-ish), navy ink, blue accent — remarkably close to our
  own paper system.
- **Type:** bold humanist sans headline, generous line height.
- **Form:** hand-drawn illustration (a phone character being cheered on by people holding signs),
  and a "Financial Support — needs-based free study prep" card placed high on the page.
- **Read:** the only competitor whose design acknowledges that **exam prep is emotionally hard**.
  Warmth and encouragement are the design brief, not decoration. Directly transferable to a PH
  audience where the LET carries family and financial weight.

### Khan Academy — "institutional, calm, audience-routed" *(observed)*
- **Palette:** deep blue-violet, white, muted geometric confetti shapes.
- **Form:** the hero's job is **routing** — "Get started as a… Student / Family / Teacher" as large
  stacked cards. Italic serif-ish emphasis inside an otherwise sans headline.
- **Read:** when a product serves several audiences, make the fork the hero. Our equivalent fork is
  Elementary vs Secondary (+ specialization), which we already do in onboarding.

### UWorld — "clinical, exam-mirroring, deliberately un-fun" *(partly observed / **[reported]**)*
Marketing surface is corporate blue-on-white, understated. The QBank interior is **[reported]** to
deliberately mirror the real testing interface — dense split-pane layout, system-ish chrome, long
illustrated rationales — so that practice feels like the exam. The design principle underneath is
sound and worth naming: **for a high-stakes exam, familiarity beats delight in the testing surface.**

## 2. The patterns worth stealing (from this industry)
1. **One decision per screen** (Duolingo). Our mode-select screen currently stacks component +
   difficulty + mode + instant-toggle on one view; that's four decisions before a single question.
2. **Show the product, don't describe it** (Quizlet, Brilliant) — for any landing/onboarding surface.
3. **Route the audience early** (Khan) — we already do.
4. **Design for anxiety, not just engagement** (Pocket Prep). Encouragement, plain language about
   cost and access, no punishing red.
5. **Make the test surface familiar, not novel** (UWorld). Our quiz screen should be the *least*
   decorated screen in the app — the paper texture and motion belong to home/progress, not to a
   timed mock exam.
6. **Serif + paper reads as premium** (Brilliant), which validates our existing direction against the
   indigo-SaaS monoculture everyone else is in.

## 3. Best practices worth importing from *other* industries

| Industry | Pattern | Why it transfers to a reviewer |
|---|---|---|
| **Fitness / health (Apple Activity, Oura, Whoop)** | Closed rings, a single daily "did I do my part?" glance, and readiness scores framed as a *band* with a why | We already draw mastery rings. The bigger idea: one glanceable daily verdict on the home screen, and a readiness number that can go **down** — health apps taught users to accept that ([04](04-mastery-and-readiness.md)) |
| **Fintech / banking (GCash, Maya, Wise)** | Big legible numbers, plain-language state, transaction-level detail on tap, and *trust chrome* — receipts, timestamps, "last updated" | Directly applicable to a paywall + progress. If we ever take payment ([08](08-revenue-models.md)), Filipino users' fluency baseline is GCash's UI, not Stripe's |
| **Meditation / wellbeing (Headspace, Calm)** | Slow motion curves, muted palette, permission to stop, streak framing that never shames | The LET is a fear-driven purchase. A "you missed 3 days" screen should read like Calm, not like Duolingo's crying owl |
| **Aviation & clinical dashboards** | Status hierarchy: normal / caution / critical, with critical reserved and unmistakable | Perfect fit for the **50% component floor** — that's a caution/critical state, and it should be the one place in the app allowed to use alarm styling |
| **Task apps (Things, Linear)** | Ruthless information hierarchy, keyboard/gesture speed, empty states that teach | Our progress screen risks becoming a wall of percentages; Things' discipline about *what not to show* is the antidote |
| **Reading apps (Kindle, Instapaper)** | Measure (~60–75 characters), line height, warm ground, no pure-white | Question stems and rationales are long-form reading. This is a real accessibility win on a phone at night |
| **Games (checkpoint/save design)** | Never lose progress; resume exactly where you were | A reviewer interrupted by a jeepney ride should resume mid-quiz. We persist state but don't resume an in-progress session |
| **Government / civic forms (GDS)** | One question per page, plain language, generous targets | The gold standard for stressful, mandatory, low-tolerance-for-error interfaces — which is exactly a licensure exam |

### Non-negotiable baselines (accessibility)
- **Targets:** WCAG 2.2 AA sets a floor of **24×24 CSS px** (SC 2.5.8), but platform guidance is
  higher — Apple HIG **44×44 pt**, Material **48×48 dp**. Answer choices are the most-tapped element
  in the app and should be at the platform number, with hit-area padding beyond the visual box.
- **Never encode meaning in color alone.** Topnotcher's green/red-only feedback fails for
  color-blind users; pair color with an icon and a label (we already letter the choices — add a mark).
- **Contrast** on cream grounds is easy to get wrong: `--ink-faint` on `--surface-sunk` needs checking
  against 4.5:1.
- **Respect `prefers-reduced-motion`** — our staggered entrance animations should have an off switch.

## 4. Where our design language stands

Current system (`public/style.css`): cream paper (`--paper #F3ECDC`), warm surfaces, emerald ink
(`--green #1D9E75`), **Fraunces** display + **Hanken Grotesk** body, SVG grain overlay, 14px radius,
and a desktop treatment that renders the app as a journal page on a desk.

**Verdict: this is a genuine asset.** Every direct competitor is indigo-on-white geometric sans.
Our nearest neighbours in feel are Brilliant (serif + paper + premium) and Pocket Prep (cream +
warmth), which are the two best-designed products in the survey — not a coincidence.

**Where it's at risk:**
1. **Texture in the wrong place.** Grain, glow and entrance motion on a *timed mock exam* screen work
   against the UWorld principle. Proposal: a "focus mode" — during quiz/mock, drop the grain, freeze
   motion, flatten to a single surface, keep only the timer and the item.
2. **Decoration competing with status.** If the paper glow is the most colorful thing on Home, a
   component sitting below the 50% floor doesn't read as urgent. Reserve saturated red for the floor
   warning and nothing else.
3. **Serif legibility on long stems.** Fraunces is a display face — it must not creep into question
   stems or rationales at small sizes on a phone.
4. **Light-only.** Every competitor surveyed is light-mode-first too, so this isn't a competitive gap
   — but "reviewing in bed at 1am" is the actual use case, and a warm dark theme (dark paper, not
   black) would be differentiated and kind.
5. **No empty-state or error design** yet, which is where warmth pays off most (Pocket Prep's lesson).

## 5. Concrete proposals
1. **Focus mode for quiz/mock screens** — strip texture and motion; the exam surface should be boring.
2. **A status scale** (calm / caution / critical) used *only* for mastery and the 50% floor.
3. **Reading-optimized rationales** — measure capped ~65ch, body face only, sunk surface.
4. **Choice targets at 48px min** with padded hit areas, and a non-color correctness mark.
5. **Resume-in-place** after interruption (games' checkpoint pattern).
6. **Warm dark theme** as a later differentiator.
7. **A tokens pass**: our colors are duplicated between `style.css` variables and hardcoded values in
   `app.js`. One source of truth is the precondition for any of the above.

## Sources
Sites visited 2026-08-18: [NLE.ph](https://nle.ph/), [Topnotcher PH LET reviewer](https://topnotcher.ph/let-general-education-filipino-reviewer/),
[Quizlet](https://quizlet.com/), [Duolingo](https://www.duolingo.com/), [Brilliant](https://brilliant.org/),
[Pocket Prep](https://www.pocketprep.com/), [Khan Academy](https://www.khanacademy.org/), [UWorld Nursing](https://nursing.uworld.com/nclex/).

- [WCAG 2.2 SC 2.5.8 Target Size (Minimum) — implementation guide](https://www.allaccessible.org/blog/wcag-258-target-size-minimum-implementation-guide)
- [Guidance on Applying WCAG 2.2 to Mobile Applications — W3C](https://www.w3.org/TR/wcag2mobile-22/)
- [Mobile touch target size guide 2026 — AccessiTool](https://www.accessitool.com/blog/mobile-touch-target-size-complete-guide-fixes-accessibility-2026)
