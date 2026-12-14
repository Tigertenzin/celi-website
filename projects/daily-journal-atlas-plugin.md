---
layout: layouts/base.liquid
title: "Obsidian Plugin - Daily Journal Atlas"
date: 2026-08-19
updated: 2026-12-14
status: release
icon: 
subtitle: "An obsidian plugin for journaling the way I do: log each day with my own emoji symbols, then look back with a calendar, stats, an explorer, and pages for the people I saw and my state of mind."
tags:
  - obsidian
---

**Status: Release (1.8.0) — not submitted to Community Plugins. Requires Obsidian 1.6.6 or later.**

*Formerly Symbol Atlas.* It started out as just a symbol picker, and grew into the whole system I use to journal, so it got a new name. The symbol picker is still at its heart.

## Motivation

I created this plugin as a way to make adding emoji into my daily journal more convenient. Why? 

I try and journal every day, it’s very helpful for me to reflect and remember my days, how i’m feeling, what i do, etc. I took from [this obsidian set-up on discord] the idea of using emoji to represent certain types of things happening during the day. examples include: 
- 🧭:: how i’m feeling, generally 
- ⭐:: something i accomplished and am proud of 
- 🛍️:: extraneously spending money 
- 🎮:: playing a video game 

i found the process of doing this, at base, kinda annoying on multiple fronts. for one, having to search amongst the entire set of emoji can be difficult, especially if it’s a symbol you don’t often use, so you forget the exact name or string to search for it. and it can be easy to forget certain symbols even exist without reference a note used to record all the symbols you use (in my case, a “Symbol Atlas”). 

that’s why i had the idea for this plugin. it essentially just presents a list of all the symbols on your Symbol Atlas, along with a description of what each symbol means to you. you can search based on either the emoji name *or* the meaning of that symbol, and quickly insert it. 

There’s also the option to append a predefined string after the symbol, in my case: `::`. this is useful for later querying these symbols using things like dataviewjs, to make tables or charts that include such emoji information. totally optional and user configurable. 

## Features

- **A picker for your own symbols.** Open it from the command palette or with a hotkey (Cmd/Ctrl+Shift+E by default), search, and the symbol goes in at your cursor.
  - Search by what a symbol means to you, its subtitle, or the emoji's own name: "brain" finds 🧠, even in combos like 🧠📺.
  - Sort by recently used or alphabetically.
  - Optionally add text after each symbol, like `::`, so entries are easy to query later.
- **Keep your Symbol Atlas wherever suits you.**
  - Manage symbols in the plugin's settings, each with an optional subtitle for extra context.
  - Or keep them in a note: list items like `- 🧭:: how i'm feeling` under a heading of your choice become symbols. Sub-bullets become subtitles, and the list re-syncs whenever you save the note.
  - Import and export the list as JSON.
- **Your journal, on its own terms.** "Open today's journal entry" creates or opens today's entry with your own folder, filename format and template, separate from the Daily notes plugin. Step to the previous or next entry with commands.
- **A calendar in the sidebar.** Click a day to open (or create) its entry. Dots show how many symbols you logged, or how much you wrote, and hovering a day lists its symbols and who you saw.
- **A sidebar for quick inserting.** A few totals at a glance, the symbols you've logged today, and your symbols as a list or a grid of emoji buttons: tap one to insert it into the note you were writing.
- **A stats page.**
  - An activity heatmap, for all your symbols or just one.
  - How the last 30 days compare to the 30 before, how many of your entries have symbols, and which symbols tend to show up together.
  - A card for each symbol: how often and how recently you've logged it, streaks, the weekday it leans towards, and its latest entries.
  - Upkeep: symbols you've been using that aren't in your atlas yet (one tap to add them), and ones you haven't logged in a while.
- **A symbol explorer.** Pick a symbol to read every entry you've written with it, grouped by day and rendered like the note itself, or search inside them ("every 🧭 entry mentioning *tired*").
- **People** (optional). Everyone from your journal, with their icons: pick someone to see every day you connected and what you wrote about them.
- **Mental** (optional). Log moods on each entry (like `stateOfMind: [Happy, Sigh]`) and see a state of mind graph over 30 days to all time, the general vibe of the last week, how often you log each mood, and averages by month and weekday.
- **Works on desktop, iPhone and iPad.**

For the full breakdown of how every feature works, see the [plugin's README on GitHub](https://github.com/Tigertenzin/obsidian-symbol-atlas#readme).

## Versions

- [1.8.0](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.8.0): Symbol Atlas becomes Daily Journal Atlas. Same plugin, same settings, nothing to migrate.
- [1.7.1](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.7.1): solid cards that sit on top of your theme's background pattern.
- [1.7.0](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.7.0): the Mental page, with a state of mind graph from moods on each entry.
- [1.6.3](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.6.3): page text follows your font size.
- [1.6.0](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.6.0)–[1.6.2](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.6.2): the People page, and a sidebar calendar that matches the Calendar plugin.
- [1.5.0](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.5.0)–[1.5.1](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.5.1): creating journal entries, the sidebar calendar, and settings tabs.
- [1.4.0](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.4.0)–[1.4.1](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.4.1): the symbol explorer, for reading every entry for a symbol.
- [1.3.1](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.3.1): a new stats page with an activity heatmap, trends, streaks and upkeep, using dates from your daily notes, and a simpler sidebar for quick inserting.
- [1.3.0](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.3.0): fixed the "source note not found" message on every launch on iPhone and iPad, and added the sidebar, insert counts, and subtitles for symbols managed in settings.
- [1.2.1](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.2.1): subtitles from the sub-bullets in your atlas note.
- [1.2.0](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.2.0): keep your symbols in a note, add text after each symbol (like `::`), a proper toolbar icon, and confirmation before deleting or importing.
- [1.1.0](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases/tag/1.1.0): the first release, with search by emoji name.

Every release, with full notes and downloads, is on the [releases page](https://github.com/Tigertenzin/obsidian-symbol-atlas/releases).
