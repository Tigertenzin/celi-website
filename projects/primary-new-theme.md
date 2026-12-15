---
layout: layouts/base.liquid
title: "Obsidian Theme - Primary-new"
date: 2026-11-26
updated: 2026-12-03
status: release
icon: 
subtitle: "My fork of the Primary theme for Obsidian. It fixes what newer versions of Obsidian broke, especially on iPhone and iPad, and adds a few things of my own, like colour palettes and styling for Bases and Dataview."
tags:
  - obsidian
---

**Status: Release (2.10.20) — not in the Community Themes list. Requires Obsidian 1.9.0 or later.**

## About

[Primary](https://github.com/primary-theme/obsidian) by Cecilia May is my favourite Obsidian theme, but it hasn't been updated since 2.10.0 in September 2024, and newer versions of Obsidian have broken bits of it, mostly on mobile. So I forked it to fix those things for myself, and added a few of my own along the way.

It shows up in Obsidian as a separate theme called **Primary-new**, so it can sit next to the original. It uses the same Style Settings IDs, so any Primary settings you already have carry over. All the credit for the theme itself goes to Cecilia; if you like it, consider [supporting her on Ko-fi](https://ko-fi.com/ceciliamay).

## Before and after

The original Primary on the left, Primary-new on the right, both on Obsidian 1.15. These are from a demo vault of made-up notes, and they follow your light or dark mode.

**Alternate checkboxes.** Fire, win and key checkboxes show their icons again.

<picture><source media="(prefers-color-scheme: dark)" srcset="/projects/attachments/primary-new/checkboxes-dark.webp"><img src="/projects/attachments/primary-new/checkboxes-light.webp" alt="A checklist in Primary and Primary-new. In Primary the fire, win and key checkboxes are blank; in Primary-new they show a flame, a trophy and a key." class="wide"></picture>

**Bases cards.** Primary has no styling for Bases, which arrived after its last update. Here cards are raised like Primary's buttons and lift slightly on hover.

<picture><source media="(prefers-color-scheme: dark)" srcset="/projects/attachments/primary-new/bases-cards-dark.webp"><img src="/projects/attachments/primary-new/bases-cards-light.webp" alt="A Bases card view of six books in Primary and Primary-new. Primary-new's cards are raised with a soft shadow." class="wide"></picture>

**Bases tables** match Primary's own markdown tables, with a tinted, bold header row.

<picture><source media="(prefers-color-scheme: dark)" srcset="/projects/attachments/primary-new/bases-table-dark.webp"><img src="/projects/attachments/primary-new/bases-table-light.webp" alt="A Bases table of six books in Primary and Primary-new. Primary-new's header row is tinted and bold." class="wide"></picture>

**Dataview.** Tables are a raised card like Bases cards, the result count is a small pill, and inline fields are two-part pills.

<picture><source media="(prefers-color-scheme: dark)" srcset="/projects/attachments/primary-new/dataview-dark.webp"><img src="/projects/attachments/primary-new/dataview-light.webp" alt="A Dataview table and inline fields in Primary and Primary-new. Primary-new shows the table as a rounded card, the count as a pill, and the inline fields as pills." class="wide"></picture>

**Callouts.** Since Obsidian 1.13, the original's callout icons lost their colour. They're back in Primary-new.

<picture><source media="(prefers-color-scheme: dark)" srcset="/projects/attachments/primary-new/callouts-dark.webp"><img src="/projects/attachments/primary-new/callouts-light.webp" alt="Three callouts in Primary and Primary-new. Primary's callout icons are the text colour; Primary-new's are green, orange and blue." class="wide"></picture>

## Palettes

Every palette, light on top and dark below, on the same made-up note.

<picture><source media="(prefers-color-scheme: dark)" srcset="/projects/attachments/primary-new/palettes-dark.webp"><img src="/projects/attachments/primary-new/palettes-light.webp" alt="The same note in each of Primary-new's seven palettes, side by side: Primary Classic, Everforest, Rosé Pine, Flexoki, iOS, Kanagawa · Sakura and Kanagawa · Crystal, each in light mode above and dark mode below." class="bleed"></picture>

## Fixes

- **Mobile toolbar.** It scrolls again, and on iPad it's no longer drawn as a double box.
- **Mobile buttons and icons.** No more doubled × or repeated icons. The red close button is visible, round and centred again, header icons don't stay coloured after a tap, and on iPhone the back, forward and tab icons in the bottom bar are full size again.
- **iPad sidebar.** The settings and pin buttons at the bottom are round glass buttons again, without white corner bits.
- **Properties on mobile.** The inner panel no longer spills past its border, and the sidebar properties lose their stray boxes.
- **Callouts and canvas cards** get their colours back on Obsidian 1.13 and later, and saved canvas colours from Style Settings keep working.
- **Alternate checkboxes.** Fire `[f]`, win `[w]` and key `[k]` render again, and the location `[l]` colour setting works.
- **Style Settings.** Link hover colours, non-markdown link colours and collapsed list marker colours now take effect, and the broken "Note Embed Presets" guide link is fixed.
- **Tasks queries.** Clicking or arrowing below a query with `hide toolbar` lands on the right line.
- **Smaller things.** Math blocks only show a scrollbar when they overflow, the active line highlight reaches both edges of the pane, blockquotes use a warm tint instead of a near-white box, and unticked checkboxes and `---` dividers are easier to see.

## Additions

- **Colour palettes.** A new Color Palette option in Style Settings, alongside Primary Classic:
  - **Everforest** (sage green, deep green at night), **Rosé Pine** (peach, warm brown at night), **Flexoki** (magenta accent), **Kanagawa · Sakura** (blossom pink, plum at night), **Kanagawa · Crystal** (grey-blue, slate at night), and **iOS** (Apple's system colours and greys).
  - Buttons, callouts, checkboxes, canvas cards and Bases all follow the palette, and active tabs rotate through each palette's own colours.
  - A **Dark Mode Palette** option, to use a different palette at night (like Flexoki by day and Kanagawa · Crystal at night).
  - A **Use Palette Accent** switch, so buttons use the palette's accent even if you've set an accent colour in Obsidian.
- **Bases.** Tables match Primary's markdown tables, and cards and kanban boards use Primary's card styling, lifting slightly on hover (on iPad with a trackpad too).
- **Dataview.** Tables are a raised card like Bases cards, the result count is a small pill, and inline fields are two-part pills. Lists and tasks stay plain.
- **A switch to turn off** Primary's alternate checkbox styling, for when another plugin styles them.

The full list, with links to the original issues on Primary's GitHub, is in the [theme's README](https://github.com/Tigertenzin/Primary-new#readme). It isn't in the Community Themes list, but you can install it with [BRAT](https://github.com/TfTHacker/obsidian42-brat): **Add beta theme**, then paste `Tigertenzin/Primary-new`.

## Versions

- [2.10.20](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.20): a separate palette for dark mode.
- [2.10.14](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.14)–[2.10.19](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.19): the iOS palette, and each palette gets its own tinted paper in light and dark mode.
- [2.10.13](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.13): Dataview support.
- [2.10.8](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.8)–[2.10.12](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.12): colour palettes: Everforest, Rosé Pine, Flexoki and Kanagawa.
- [2.10.3](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.3)–[2.10.7](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.7): Bases support, working link colour settings, and more iPhone and iPad fixes.
- [2.10.1](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.1)–[2.10.2](https://github.com/Tigertenzin/Primary-new/releases/tag/2.10.2): the first releases, with the mobile toolbar, properties, callout and checkbox fixes.

Every release, with full notes and downloads, is on the [releases page](https://github.com/Tigertenzin/Primary-new/releases).
