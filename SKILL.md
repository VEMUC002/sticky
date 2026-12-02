---
name: sticky
description: Audit or design an app or feature for daily-return engagement using the 6-step habit framework (Itch, Lazy Thumb, Paved Path, Slot Machine, Bottomless Pit, Piggy Bank).
---

# Sticky

Use this skill when someone wants to make an app, feature, onboarding flow, or product concept more engaging and habit-forming, or wants to know why users aren't coming back. It works on a written idea, a feature spec, screenshots, a screen-by-screen flow, or source code (for example Flutter, React Native, or web).

The framework has six steps in two phases. Phase 1 gets the user in. Phase 2 hooks the user so they keep coming back.

## The framework

### Phase 1: Getting the user in

**1. The Itch (internal trigger)**
The app should be tied to a feeling the user already has, such as boredom, curiosity, loneliness, stress, FOMO, or uncertainty. The goal is for that feeling to send them to the app on its own, without a notification.
- Questions: What feeling comes right before someone opens the app? Can you finish the sentence "When I feel ___, I open ___"? Are you relying only on external triggers (push, email, badges)?
- Strong signals: the product's moment of use is clear; external triggers are used early to build the link and then needed less over time.
- Weak signals: there's no clear emotional moment; the app is opened only when a notification arrives; the use case is "whenever".

**2. The Lazy Thumb (make the core action easy)**
The core action has to take almost no effort.
- Count the taps, screens, fields, and decisions from opening the app to the first payoff. Cut every one you can.
- Put primary actions in the thumb zone (bottom third of the screen) and make tap targets big enough for one-handed use (at least 48dp / 44pt).
- Lower the bar for what counts as "done": one swipe, one tap, a 10-second version of the task.
- Remove sign-up walls before the first value moment: guest mode, deferred auth, social login.
- Check for things that slow people down: load times, permission prompts, empty states, typing.

**3. The Paved Path (defaults over choices)**
Set a sensible default for every decision so the user just moves forward.
- Every choice screen should have a preselected, recommended option.
- Onboarding should be one linear path, not a menu.
- Use smart defaults (location, time, "most popular", content picked from earlier behavior).
- Use one clear primary CTA per screen; secondary options should look visually quieter.
- Watch for blank canvases, "choose your interests" grids with nothing selected, and settings that must be configured before first use.

### Phase 2: Hooking the user

**4. The Slot Machine (variable rewards)**
Rewards that vary in timing and size hold attention better than fixed, predictable ones. There are three kinds:
- Tribe (social): likes, replies, who's going, who viewed.
- Hunt (resources and information): new content, deals, matches, finds.
- Self (mastery and completion): streaks, levels, progress, unlocks.
- Questions: Is the payoff the same every time? Is there an element of surprise or discovery? Does variety come from real content rather than fake randomness?

**5. The Bottomless Pit (remove stopping cues)**
Natural endpoints like the end of a list, an episode, or a task give users a reason to leave.
- Show a next step on every completion screen (next item, related content, "up next").
- Use continuous feeds, autoplay, or chained tasks where they fit.
- Look for dead-end screens such as "You're all caught up" with nothing after it, or a confirmation page with no CTA.

**6. The Piggy Bank (stored investment)**
Each session, the user puts in a little: preferences, content, follows, history, progress, reputation, data. That makes the app better for them and harder to leave.
- Questions: What does the user build up that would be lost if they left? Does the app clearly get better the more they use it (personalization)? Does an investment set up the next trigger (for example, following someone means you'll be notified when they post)?
- Ask for investment after a reward, not before.

## How to run an audit

1. **Understand the product.** Find out the core action, the target user, and the intended moment of use. If the material doesn't say, ask once, or state your assumption and move on.
2. **Walk through all six steps in order.** For each one, give:
   - A score from 0 to 5 (0 = absent, 3 = present but weak, 5 = excellent)
   - What's working, with specific screens, flows, or code
   - Gaps
   - 2–4 concrete, prioritized fixes (specific enough to build: name the screen, the default, the tap count)
3. **Check how the steps connect.** A full loop is: trigger (1) → action (2–3) → variable reward (4–5) → investment (6) → loads the next trigger (back to 1). Point out where the loop breaks.
4. **Do the responsible-design check** (below).
5. **Summarize:** a scorecard table, the single highest-leverage fix, and a short roadmap (quick wins / medium / larger bets).

## How to design from scratch

When the user has an idea but nothing built yet, write a one-page habit loop spec instead of an audit:
- The internal trigger and when it happens
- The external triggers used early on (and how they fade)
- The core action in 3 taps or fewer, with defaults
- The variable reward type(s) and where the variability comes from
- How stopping cues are handled
- The investment mechanic and how it loads the next trigger
- Metrics to track: D1/D7/D30 retention, time-to-first-value, actions per session, sessions per day, stickiness (DAU/MAU)

## Implementation hints (when code is in scope)

- Flutter: put primary actions in a bottom bar or `FloatingActionButton`; use `ListView.builder` with pagination for continuous feeds; persist preferences early (shared_preferences, Firestore) so personalization is visible from session 2; use deep links from notifications that land directly on the payoff screen, not the home screen.
- Measure every step: log analytics events for trigger source, time-to-first-action, reward seen, and investment made so the loop can be measured.

## Responsible-design check (always include)

These techniques are powerful. Engagement that serves the user builds lasting retention and trust; compulsion that works against them leads to churn, bad reviews, and app-store or regulatory risk. Always end with a short section that covers:
- **The facilitator test:** Would you use this yourself, and does it really improve the user's life? If not, say so plainly.
- **Flag dark patterns:** fake scarcity or urgency, guilt-based streak loss, deceptive defaults (pre-checked consent, opt-out data sharing), hidden cancellation, gambling-style mechanics with real money, infinite feeds aimed at minors.
- **Healthy alternatives:** session-end summaries, optional "take a break" cues, streak freezes, honest notifications, easy data export.
- Note extra care for apps aimed at children, or apps involving health, finance, or gambling.

Give recommendations that make the product something people want to come back to, rather than something they feel trapped by.

## Output format

- Start with a 2–3 sentence verdict.
- Then a scorecard table: Step | Score | Biggest gap | Top fix
- Then the step-by-step detail, the loop analysis, the responsible-design check, and the roadmap.
- Keep fixes concrete and buildable. Avoid generic advice like "improve UX".