---
layout: post
title: "How I Got 400+ Plays on a Free Game Site in Japan"
date: 2026-12-19
categories: [dev-log]
---

[Pocket Tennis Club](https://plicy.net/GamePlay/243444), my tennis raising simulation built with AI in Godot, crossed 400 plays on PLiCy — a Japanese free browser-game site — on December 14, 2026. The last confirmed check I have is **489 plays, ranked #3 in its genre, on December 16, 2026**. I date these numbers because, as I learned, they move fast and mean something more specific than they look.

This post is what publishing there actually taught me.

## The ranking is a two-day window

The most important fact: on PLiCy, genre rank is based on plays from **today and yesterday only**. The points shown next to each game are derived from play counts, but points do not decide the rank. There is no overall ranking — only genre rankings, and my genre (sports simulation) had 199 games, with the top 50 displayed.

Once you know that, the scary swings make sense. My game has been #1 on good weekdays and dropped to #20 on a Sunday morning — not because players suddenly hated it, but because the two-day window rolled over a slow weekend.

## Weekends are slower, and that is data

The pattern was consistent in December 2026:

- Weekdays added roughly 28–50 plays per day.
- Saturday, December 12 added 22 plays; Sunday, December 13 added 20.
- Monday recovered immediately: 381 to 409 plays on December 14, the day it crossed 400.

My inference — and I label it as inference, not official fact — is that much of the audience is students playing between classes. Weekday breaks are prime time; weekends are not. If your game lives on a site like this, judging it by a Sunday-morning rank is judging it at its weakest hour.

## Give players a reason to come back tomorrow

A two-day ranking window rewards games people reopen daily. That insight changed my update priorities. In version 21.6 (December 13, 2026) I shipped a **login bonus**: a 7-day cycle of points, with 1.5× on weekends, resetting if you skip a day. The points feed an in-game shop, so the bonus is not just a number — it is progress toward something.

I cannot prove the login bonus caused any specific play count, and I won't claim it did. But designing for "a reason to open it tomorrow" fits how the platform measures success, and it fits a raising sim, where a career is built one in-game week at a time.

## Ship small, ship often, read the comments

Between early and mid-December 2026 the game went through many versions: a login bonus, a shop expansion to 29 items, weather on practice days, tournament brackets, in-game news, a fame meter, an all-time ranking, a full UI refresh, and decimal stat-progress display. Each update was small enough to test properly — 34 automated tests passing as of version 26 — and each gave existing players something new and new players a fresher game.

The other half of the loop is reading what players say and watching the numbers with dates attached. A bug report about a tournament bracket showing a finalist before the semi-finals were played became a fix in the very next version. That responsiveness is something a solo developer can actually offer.

## The same game elsewhere

On itch.io, the same game had only single-digit views and plays in early December 2026. I still keep it there — it is a good archive and home for the English version — but PLiCy is where the audience is. Where you publish can matter as much as what you publish, especially when your game's language and genre match a local platform's audience.

## What I would do again

1. Publish early on a site with a real, matching audience instead of waiting for "finished."
2. Learn how the platform's ranking actually works before interpreting any number.
3. Date every metric and separate official facts from your own inferences.
4. Design one honest reason for players to return tomorrow.
5. Update in small, tested steps, and fix reported bugs fast.

None of this required ads or a budget. It required showing up, in public, with a game that kept getting slightly better.
