---
layout: layouts/base.liquid
title: "Obsidian Plugin - Tasks Things View"
date: 2026-12-03
updated: 2026-12-04
status: beta
icon: 
subtitle: "An obsidian plugin that shows my tasks from the Tasks plugin in a clean sidebar, styled after Things 3. On a Mac, it can also show my Apple Reminders and calendar events alongside them."
deviceScreenshots:
  - name: Dark
    aspect: "356 / 820"
    width: "200px"
    images:
      - /projects/attachments/tasks-things-view/sidebar-today-dark.webp
      - /projects/attachments/tasks-things-view/sidebar-upcoming-dark.webp
      - /projects/attachments/tasks-things-view/sidebar-anytime-dark.webp
      - /projects/attachments/tasks-things-view/sidebar-logbook-dark.webp
  - name: Light
    aspect: "356 / 820"
    width: "200px"
    images:
      - /projects/attachments/tasks-things-view/sidebar-today-light.webp
      - /projects/attachments/tasks-things-view/sidebar-upcoming-light.webp
      - /projects/attachments/tasks-things-view/sidebar-anytime-light.webp
      - /projects/attachments/tasks-things-view/sidebar-logbook-light.webp
tags:
  - obsidian
---

**Status: Beta (0.5.2) — not submitted to Community Plugins. Requires Obsidian 1.13.1 or later and Tasks 8.7.0 or later.**


<picture><source media="(prefers-color-scheme: dark)" srcset="/projects/attachments/tasks-things-view/window-dark.webp"><img src="/projects/attachments/tasks-things-view/window-light.webp" alt="Tasks Things View in the right sidebar, next to a note" class="wide"></picture>

## Motivation

I keep my tasks in Obsidian with the [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) plugin, which means every task is just a line in a note, right next to whatever it's about. I really like that. What I didn't like was *looking* at them. I had a few Tasks query blocks pinned in my sidebar, and they always felt cramped and messy compared to a proper to-do app like Things 3 or Todoist.

I tried Task Genius, which does a lot, but it had far more features than I wanted, and I didn't want to move my tasks into some other format. So I made this: a sidebar that looks and feels like Things, but doesn't keep any tasks of its own. Everything comes from Tasks, so my tasks stay ordinary lines in my notes, and Tasks still handles recurring tasks, done dates and statuses.

Later I added my Apple Reminders and calendar events on my Macs, so everything I need to do (or be at) for the day is in one place. Reminders stays the only copy of my reminders though, so there's nothing to sync and nothing to conflict.

## Screenshots

The four views: Today, Upcoming, Anytime and Logbook. These are from a demo vault full of made-up tasks, in my theme ([Primary](https://github.com/Tigertenzin/Primary-new)) and font (Maple Mono).

{% deviceGallery deviceScreenshots, "Tasks Things View" %}

## Features

- **Views like Things.** Switch between Today, Upcoming, Anytime and Logbook from a row of icons at the top of the sidebar.
  - **Today**: anything scheduled or due by today, overdue included.
  - **Upcoming**: every task with a due date, grouped into Overdue, Today, Tomorrow, the next few weekdays, then months.
  - **Anytime**: tasks without a start or due date.
  - **Logbook**: your 100 most recently completed tasks, newest first.
  - Every view is an ordinary Tasks query, so you can change them, add your own, and group them by date, note, heading, priority or tag.
- **Handle tasks without opening the note.**
  - Click the circle to complete a task, and click it again within a moment to undo.
  - Click a task to jump to its line in its note. Double-click to edit it in Tasks' own dialog.
  - Right-click to set any status from your Tasks settings, like In Progress or Cancelled.
  - Recurring tasks, done dates and custom statuses all go through Tasks itself, so they behave exactly like they would in a note.
- **Quick capture.** The **+** button opens Tasks' create dialog and adds the task to your inbox note or today's daily note, created from your daily template if it doesn't exist yet.
- **Tidy rows.** Your theme's own checkboxes, a small arrow for priority, little chips for scheduled, due and start dates, a repeat icon, the note's name, and tags (with the Tasks global filter hidden).
- **Apple Reminders (Mac only, optional).** Your reminders show up in the same views, labelled with their list.
  - Complete, edit, add and delete them right from the sidebar. Changes from your iPhone show up within a second or two.
  - Right-click a reminder to **move it to your notes**: it becomes a regular task with its due date, priority and repeat rule.
  - A small helper app does the reading, since Obsidian isn't allowed to read Reminders itself. The plugin downloads it for you, checks its signature, and it only runs while Obsidian is open.
- **Calendar events (Mac only, optional, read-only).** Like Things, Today starts with a box of today's events, and each of Upcoming's next 7 days starts with that day's events, with a **Join** button for video calls.
- **Built to survive updates.** It only uses Tasks' public API where it can, and if Tasks or Obsidian changes something, it falls back or shows a clear message instead of breaking.
- **Works on desktop, iPhone and iPad.** Reminders and calendar events are Mac-only, and are simply left out everywhere else.

For the full breakdown of how every feature works, see the [plugin's README on GitHub](https://github.com/Tigertenzin/obsidian-tasks-things-view#readme). It isn't in the Community Plugins list, but you can install it with [BRAT](https://github.com/TfTHacker/obsidian42-brat) using `Tigertenzin/obsidian-tasks-things-view`.

## Versions

- [0.5.2](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.5.2): the calendar event box now shows up in every theme.
- [0.5.1](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.5.1): macOS permission dialogs come to the front, and access granted in System Settings is picked up within seconds.
- [0.5.0](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.5.0): calendar events in Today and Upcoming, and settings split into tabs.
- [0.4.1](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.4.1): move a reminder into a note.
- [0.4.0](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.4.0): Apple Reminders on the Mac, through a small helper app, and a new icon.
- [0.3.1](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.3.1): the Logbook shows completed tasks only, newest first.
- [0.3.0](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.3.0): new tasks can go to today's daily note.
- [0.2.1](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.2.1): fixed the Upcoming and Anytime views.
- [0.2.0](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.2.0): separate date chips and a right-click status menu.
- [0.1.1](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.1.1): your theme's own checkboxes and priority as an arrow.
- [0.1.0](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases/tag/0.1.0): the first release.

Every release, with full notes and downloads, is on the [releases page](https://github.com/Tigertenzin/obsidian-tasks-things-view/releases).
