---
layout: post
title: "I Built a Tennis Game with AI and Godot: What Actually Worked"
date: 2026-12-19
categories: [Dev Log]
---

*Disclosure: this post may contain affiliate links. If you buy something through them, I may earn a small commission at no extra cost to you. I only link to tools I actually use.*

I'm a second-year information engineering student in Japan, and for the past few weeks I've been building a tennis raising simulation called **Pocket Tennis Club** — mostly with AI writing the code, and me making the design decisions, playtesting, and running the live game.

This post is an honest report: what the game is, what the numbers look like, and what actually worked (and didn't) when building a game this way.

## The game

Pocket Tennis Club is a raising sim: you train one tennis player on weekdays, enter tournaments on weekends, and follow a career from high school nationals to university or pro tours, up the Japan ranking, onto the world tour, and eventually against fictional legends. Matches can be auto-watched or played manually with timing-based shots, including one-handed flick controls on phones.

It's built in **Godot 4.7.2** ([godotengine.org](https://godotengine.org)) and runs in the browser, so there's nothing to install.

You can play it here:
- PLiCy (Japanese game site, main version): [plicy.net/GamePlay/243444](https://plicy.net/GamePlay/243444)
- itch.io: [sn-gamess.itch.io/pocket-tennis-club](https://sn-gamess.itch.io/pocket-tennis-club)

## The numbers (dated, not rounded up)

As of **December 16, 2026**, the game had **489 plays** on PLiCy and was ranked **#3 in its genre** (sports simulation, 199 games in the genre) on that day. I should be precise about what that ranking means: on PLiCy, genre rank is based on plays from today and yesterday only, so it moves a lot — it has been #1 on good weekdays and dropped to #20 on a Sunday morning. Weekends are slower, probably because much of the audience is students playing between classes.

The game has been updated steadily and is at **version 26** as of mid-December 2026. Updates so far include a login bonus, a shop expansion (29 items), weather on practice days, tournament brackets, in-game news, a fame meter, an all-time ranking, a full UI refresh, and a "growth feel" update that shows decimal stat progress so training still feels rewarding at high stats.

On itch.io, by contrast, the numbers are tiny — single-digit views and plays in early December. Same game, completely different audience fit. That's a lesson by itself: where you publish matters as much as what you publish.

## Who did what: AI vs. me

I want to be straight about this, because it's the part people ask about.

**The AI wrote most of the code.** I use an AI coding environment with written briefs: I describe the feature, the constraints (save compatibility, no balance changes, Japanese/English text), and the acceptance tests. The AI implements, runs the test suite, exports the Web build, and reports back.

**The decisions were mine.** Which features to build and in what order. When a balance change felt wrong in playtesting — for example, early pro opponents feeling weaker than high school nationals finalists — I diagnosed it from playing, and we fixed the specific cause instead of applying a generic "make it easier" patch. When the UI looked, in my own words, "AI-generated," I iterated through mock after mock until we landed on a direction: fewer colors, sticker-style buttons, and depth in the background instead of flat code-drawn scenery. I also run the live game: reading player comments, watching the ranking, deciding what ships next.

If you're wondering whether this "counts" as making a game: my honest answer is that directing, judging, and operating are real work, and they're the parts that determined whether the game is any good. But I also couldn't have shipped 26 versions in a few weeks without AI writing code. Both things are true.

## Three things that worked

**1. Written briefs with hard constraints.** Every feature started as a document: what to build, what not to touch (growth formulas, save format), and how to verify. "Display-only change, formulas unchanged" is the kind of line that prevents a small UI feature from quietly breaking game balance.

**2. Tests and Git commits as safety rails.** The project has an automated test suite (34 tests passing as of v26) and frequent commits. When something breaks, we can find exactly which change did it. This matters more, not less, when an AI is writing the code.

**3. Shipping small and often to a real audience.** Publishing early on PLiCy meant real players, real comments, and real data — like the weekend ranking dips — instead of guessing. A login bonus, for instance, only made sense once I saw the daily-play pattern in the numbers.

## Three things that didn't work

**1. Quota management.** AI coding tools have usage limits, and I burned through them fast at first: heavy models and resuming long sessions are expensive. I learned to route small mechanical work to cheaper models and save the strong ones for big features. When quota ran out completely, I switched to handing files back and forth manually — slower, but it kept the game moving.

**2. My first UI direction.** My initial instinct produced something that looked like a website: lots of text, uniformly colorful rounded cards. It read as more AI-made, not less. The fix wasn't more polish — it was subtraction: five colors, no emoji icons, cards only where needed.

**3. Assuming numbers mean what they look like.** A genre ranking that swings from #1 to #20 looks like failure until you learn it's a two-day rolling window. I now date every number I write down and separate what the platform officially says from what I'm inferring.

## What I'd tell another student developer

Start with something small enough to ship, publish it somewhere with a real audience, and let player behavior — not your imagination — decide what to build next. Use AI for speed, but keep the decisions, the playtesting, and the honesty about numbers for yourself. And write things down: briefs, test results, dated metrics. Future you will not remember why version 14 changed the timing window. (Mine widened the timing window for fast incoming balls, because playtesting showed lateral movement speed was the real problem — it's all in the notes.)

Next posts will go deeper: how I split work between AI models without running out of quota, what publishing on a Japanese game site taught me, and how I balanced a growth curve so training still feels good at high stats.

*Pocket Tennis Club is free to play in your browser: [PLiCy](https://plicy.net/GamePlay/243444) / [itch.io](https://sn-gamess.itch.io/pocket-tennis-club). If you try it, I'd genuinely like to hear what felt off — that's how most of the last 26 versions happened.*
