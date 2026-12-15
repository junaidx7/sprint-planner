# Sprint Planner

A single-page sprint time calculator. No build step, no dependencies — just open `index.html`.

Live: https://sprint-time-calculator-junaidx7s-projects.vercel.app

## Features

- **Multiple sprints** — the top level. The sprint dropdown at the top lists every sprint; pick one to switch. "+ New sprint" opens a form where the name, start and end dates and border colour are set once (it suggests the working day after the latest sprint, with the same length). "Edit this sprint" corrects dates or deletes a sprint.
- **Sprint capacity** — working days × 8h. Saturdays and Sundays are days off and count 0h.
- **Tasks** — "+ Add new task" at the end of the list opens a pop-up for an optional code (e.g. `PRJ-101`), a name, and a duration set with day/hour steppers (1 day = 8h).
- **List order = calendar order** — the list is sorted by each task's first day on the calendar. Drag a row by its handle (or Alt+↑/↓) to move it up or down; the calendar re-packs from that point to match.
- **Show dates** — groups the list under date headings (with hours used that day), plus a "Not in calendar" group.
- **Totals** — capacity, task hours on the calendar, remaining (or over by), and the number of tasks not in the calendar, with a progress bar and hours done.
- **Calendar** — each task is a block whose height matches its hours (8h fills a day). Tasks are laid out in order from the sprint start, skipping weekends.
  - Drag blocks to other days (mouse or touch); arrow keys move a focused block.
  - Days over 8h get a red outline; blocks outside the sprint are marked red.
  - Hover a block for its full name.
  - Right-click a block or a task in the list (long-press on touch) for a menu: Edit (opens the task pop-up), Mark done, Remove from calendar (it stays in the list as "Not in calendar"), Move to sprint, Delete.
  - The Edit button on a list row opens the same pop-up, which also has Delete.
  - Coloured border around the sprint (colour picked in the sprint form).
  - Grid / Vertical switch: Vertical lists days top to bottom, each task on its own row, stacked under the day — as wide as its hours and starting where the previous task ends, like a timeline (full width with hours on phones); dragging, menus, highlighting and the sprint border work the same.
  - Auto-arrange resets manual moves.
- **Notes** — every task can hold notes. The Notes button on a task row (or "Add/View notes" in the right-click menu) opens a pop-up with the task's details, a notes box, Save (Ctrl/⌘ + Enter) and Clear notes. The **Notes** tab shows every task in the sprint as a card — code and name as the title, then its hours, dates and notes — with an "Only tasks with notes" filter.
- **Done** — tick a task to strike it through in the list and on the calendar.
- **Highlight** — click a task in the list to pulse its blocks on the calendar, and vice versa.
- **Views** — List + calendar (default), List, Calendar or Notes tabs above the work area.
- **Theme** — Auto (follows the device), Light or Dark.
- **Highlight today** — checkbox on the calendar that marks today's date and keeps it current past midnight.
- **Saved locally** — everything (including the view, theme and highlight-today choice) is kept in the browser's localStorage; "Clear saved data" erases it.

## Run

Open `index.html` in a browser, or serve the folder with any static host (Vercel, GitHub Pages, Netlify).
