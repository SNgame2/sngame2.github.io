---
layout: post
title: "Godot Web Export: A Beginner's Checklist"
date: 2026-12-19
categories: [godot-notes]
---

My game [Pocket Tennis Club](https://plicy.net/GamePlay/243444) is a Godot 4.7.2 project that lives entirely in the browser — published on PLiCy in Japan and on [itch.io](https://sn-gamess.itch.io/pocket-tennis-club). It reached version 26 by mid-December 2026, which means I have done the Web export many times, including a few times wrong.

Here is the checklist I wish I had at the start. It is written from my own project's setup, so treat version-specific details as "true for Godot 4.7.2, December 2026" and check your own version's docs.

## 1. Use the Compatibility renderer for Web

For a 2D game targeting browsers, the Compatibility renderer is the safe choice. It is what my project uses, and it keeps the Web build working on the widest range of devices, including phones. Decide this early; switching renderers late is not a fun afternoon.

## 2. Embed a subset font, or Japanese becomes tofu

This one bit me directly. On Web, you cannot rely on system fonts the way you might on desktop. My game's Japanese text rendered as tofu — empty boxes — until I embedded a subset of Noto Sans JP Bold containing only the characters the game actually uses.

Two habits help here:

- Keep a glyph audit in your test suite: collect every character used in your text files and check the embedded font covers them. My project checks this automatically (about 1,000 characters as of recent versions).
- When you add new text, re-run the audit before exporting, not after a player reports boxes.

## 3. Know exactly which files the export produces

A Godot Web export produces a small set of files — in my case, 9 files, all named `index.*` (HTML, JavaScript, WebAssembly, the game data pack, and friends). For PLiCy and itch.io, I upload a ZIP containing exactly those files, flat, with no extra folder wrapping them.

Before uploading, open the ZIP and count. A ZIP with a nested folder, or last version's leftover files, is an easy way to publish a broken or stale build while thinking you shipped the new one.

## 4. Export to a dedicated folder, and expect overwrites

I export to a separate folder outside the project. Every export overwrites it. That is fine — the live game on PLiCy or itch.io does not change until I upload a new ZIP — but it means the export folder is never a backup. The project folder plus Git history is the backup.

Also note: if an AI coding tool is doing the export for you, exporting outside the project folder may need explicit permission in its settings. Decide that in advance so a release does not stall on a permission prompt at midnight. (Ask me how I know.)

## 5. Browser saves are per-origin

Save data in a Web build lives in the browser, tied to the site's origin. Consequences that surprised me:

- A local test build, the PLiCy embed, the PLiCy large-screen page, and itch.io each have **separate saves**. Testing on one tells you nothing about another's save.
- Updating the game files normally does **not** erase saves. Deleting browser site data does.
- Old saves must keep working after updates. Every time I add a save field, I give it a safe default for saves that predate it, and a test checks that.

## 6. Design for portrait and landscape from the start

Phones are a real audience for browser games. My game supports portrait (720×1280) and landscape (1280×720) with automatic switching, including a vertical court layout in portrait and one-handed flick controls. Retrofitting portrait layouts onto every screen and modal later was one of the biggest jobs in the project. If your game might be played on a phone, sketch the portrait layout while the UI is still small.

## 7. Put the version number on the title screen

A tiny version label on the title screen (`v26`, in my case) pays for itself the first time a player reports a bug. "Which version?" is answerable from a screenshot. I also added an in-game error panel that shows the error type, scene, and version, with guidance to screenshot it — because a silent white screen gives you nothing to fix.

## 8. Test before you export, export before you announce

My release order is fixed now: run the full test suite (34 tests as of v26), export, open the exported build in a browser, check the console for errors, confirm the title screen shows the new version, then ZIP and upload. Every step is cheap. Skipping one is how a broken build reaches players.

## The short version

Compatibility renderer. Embedded subset font with a glyph audit. Flat ZIP of exactly the export files. Dedicated export folder. Per-origin saves with old-save defaults. Portrait layouts early. Version on the title screen. Tests, then export, then upload.

None of this is advanced. All of it was learned by shipping — which, for a browser game, you can do this week, for free.
