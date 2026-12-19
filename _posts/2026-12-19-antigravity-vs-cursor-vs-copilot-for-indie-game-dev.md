---
layout: post
title: "Antigravity vs Cursor vs Copilot for Indie Game Dev"
date: 2026-12-19
categories: [ai-workflow]
---

I need to start with an honest limitation: of the three tools in this title, I have only actually used **Antigravity** to build my game. I have not built anything real with Cursor or Copilot, so this is not a fair three-way benchmark, and I won't pretend otherwise.

What I can do is report what using Antigravity for a real, shipped game was actually like — including the part that surprised me most, which was not the code quality. It was the quota.

## What I built with it

[Pocket Tennis Club](https://plicy.net/GamePlay/243444) is a tennis raising simulation built in Godot 4.7.2. As of December 16, 2026, it had 489 plays on PLiCy, a Japanese free-game site, and was ranked #3 in its genre that day. By mid-December 2026 it was at version 26, with an automated test suite of 34 tests.

My workflow is brief-driven. For each version I write a document: the feature, the constraints (save compatibility, no balance changes, Japanese and English text), and how to verify it. The AI implements it in the project, runs the tests, exports the Web build, and reports back. I playtest, judge, and decide what ships.

That division of labor worked. What nearly stopped the project was running out of usage quota.

## The quota lesson

In December 2026 I hit the limits hard. On December 9, my Gemini weekly quota was down to 4% remaining, and a job stopped mid-run with a quota error. I switched to a heavier Claude model and resumed a long session; within the same evening, my Claude/GPT weekly quota fell from 64% to 20% remaining. Then a cheaper model immediately hit a separate third-party quota limit.

Three lessons came out of that night:

**1. Heavy models and long resumed sessions are expensive.** Resuming a long conversation re-sends a lot of context. For small, mechanical work, that is burning money — or quota — for nothing.

**2. Route work by size.** Small fixes and mechanical edits go to cheaper, faster models. The strong models are saved for large features where judgment actually matters.

**3. Have a fallback that is not "wait."** When quota ran out completely, I switched to handing project files back and forth manually: I sent the source files out, got edited files back as a ZIP, overwrote them, and tested on my own PC. Slower, but the game kept moving. Git commits before every change made this safe.

## What I would check before choosing Cursor or Copilot

Since I have not used them for a real project, here is the checklist I would apply — the same one Antigravity had to pass:

- **Quota and pricing shape.** Is the limit weekly, monthly, or per-request? What happens when you hit it mid-feature — a hard stop, a slower model, or a bill?
- **Project-wide edits.** Can it change several files consistently (for example, adding a save key, its default for old saves, and its UI text in two languages) without breaking the rest?
- **Running verification.** Can it run my test suite and a Web export itself, and report failures honestly instead of declaring success?
- **Respecting constraints.** When the brief says "display-only change, formulas unchanged," does the diff actually stay display-only?
- **Recovery.** Frequent Git commits are my safety net regardless of tool. Any tool that makes committing awkward is a problem.

If I test Cursor or Copilot later, I will update this post with dated, first-hand results instead of impressions.

## My current setup, plainly

- **Antigravity** for implementation, with written briefs and per-version commits.
- **Chat-based AI assistants** for planning, design discussion, and verifying reports against the brief.
- **VS Code** (Japanese UI) for reading code myself.
- **Godot 4.7.2** as the engine. It is free, which matters on a student budget.

No affiliate links in this post, and no tool here paid me anything. The honest summary: the tool mattered less than the workflow around it — briefs, tests, commits, and knowing which model a task actually deserves.
