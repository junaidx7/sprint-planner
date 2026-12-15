# Sprint Planner

A single-page sprint time calculator. No build step, no dependencies — just open `index.html`.

Live: https://sprint-time-calculator-junaidx7s-projects.vercel.app

## Features

- **Multiple sprints** — the top level. The sprint dropdown at the top lists every sprint; pick one to switch. "+ New sprint" opens a form where the name, start and end dates and border colour are set once (it suggests the working day after the latest sprint, with the same length). "Edit this sprint" corrects dates or deletes a sprint. "Delete sprint" at the bottom of Edit sprint removes the sprint and its tasks (click twice to confirm).
- **Sprint capacity** — working days × 8h. Saturdays and Sundays are days off and count 0h.
- **Tasks** — "+ Add new task" at the end of the list opens a pop-up for an optional code made of a prefix picked from a dropdown (DIST-, IG-, DISA, DISP to start; "+ Add new code…" adds more, and the list is shared by every sprint) plus digits, e.g. DIST- + 9999 = DIST-9999; the task name goes on the row below, a name, and a duration set with day/hour steppers (1 day = 8h).
- **List order = calendar order** — the list is sorted by each task's first day on the calendar. Drag a row by its handle (or Alt+↑/↓) to move it up or down; the calendar re-packs from that point to match.
- **Group by date** — a Settings option that groups the list under date headings, with a small "Xh of 8h" on the right of a heading when that day is not exactly full (red when over 8h), plus a "Not in calendar" group.
- **Totals** — one line at the top: hours planned of the sprint capacity, hours left (or over by), % planned and hours done, with a progress bar. A red "not in calendar" tag appears only when some tasks are off the calendar. Hover a number for the same figure in days.
- **Calendar** — each task is a block whose height matches its hours (8h fills a day). Tasks are laid out in order from the sprint start, skipping weekends. By default it shows only the sprint's weeks (plus any days with tasks spilling outside); "Show full month" in Settings brings back the month view with ‹ › arrows. Weekends are narrow grey columns.
  - Drag blocks to other days (mouse or touch); arrow keys move a focused block.
  - The task pop-up has an optional **Start** date (empty = next free time) and **Split across days…**: pick days and hours per day. If the days hold fewer hours than the task, the rest shows as "Xh not in calendar"; more hours make the task longer.
  - Removing a block of a task that spans several days (right-click → Remove from calendar) asks "Only this day" or "All days". Hours taken off stay on the task as not in calendar; "Put remaining Xh on the calendar" in the menu, or dragging the task onto a day, schedules them again.
  - Dropping a task or block on a day asks how many hours to put there: 4 hours, 8 hours or all (only the options smaller than what is being placed are offered; with one option it just goes). From the list, 4 or 8 hours come first from the hours not in calendar, then from the task's latest days; "All" places everything from that day on. For a block, the hours not moved stay on their day.
  - Drag a task from the list onto a calendar day (Grid or Vertical; with a mouse drag the row, on touch use its ⋮⋮ handle) to start it there: it takes the free hours that day and fills free hours on the next working days. This also puts a "Not in calendar" task back. Dragging within the list still reorders.
  - Days over 8h get a red outline; blocks outside the sprint are marked red.
  - Blocks show the task name (and hours when tall enough); hover for the code, name and hours.
  - Right-click a block or a task in the list (long-press on touch) for a menu: Edit (opens the task pop-up), Mark done, Remove from calendar (it stays in the list as "Not in calendar"), Move to sprint, Delete.
  - List rows are two lines (name, then code · dates) with the hours on the far right and a notes icon beside them (always shown when the task has notes, on hover otherwise). Edit is in the right-click menu (long-press on touch).
  - Coloured border around the sprint (colour picked in the sprint form).
  - Grid / Vertical switch: Vertical lists days top to bottom, each task on its own row, stacked under the day — as wide as its hours and starting where the previous task ends, like a timeline (full width with hours on phones); an empty weekend shows as one dark line across the calendar labelled like "19 SAT, 20 SUN"; dragging, menus, highlighting and the sprint border work the same.
  - Auto-arrange (in Settings) resets manual moves.
- **Stages** — every task is in one stage, and its colour everywhere (list, calendar, board, notes) comes from the stage: Not started (red), Understand (blue, get to know the task and find the Figma), In progress (amber), Check with PO (violet), Complete (green). Set it in the task pop-up, from the right-click menu, by clicking the coloured stage dot before a task name in the list, or on the Board.
- **Board** — a Kanban tab with a column per stage, showing each column's task count and hours. Drag cards between columns (mouse), use ← / → on a focused card, click a card to edit it, or right-click / long-press for the menu.
- **Stage tabs** — small tabs above the task list (All, then each stage with its count) show only that stage; the choice is remembered and works together with search.
- **Search** — the search box in the task list filters by name, code, notes or stage (all words must match); Escape clears it.
- **Notes** — every task can hold notes. The Notes button on a task row (or "Add/View notes" in the right-click menu) opens a pop-up with the task's details and the notes as text, with web addresses (https://… or www.…) as clickable links that open in a new tab. Edit (or double-click the text) switches to the text box with Save (Ctrl/⌘ + Enter); Clear notes empties them. A task with no notes opens straight in the text box. Links in the Notes tab cards are clickable too. The **Notes** tab shows every task that has notes as a card — code and name as the title, then its hours, dates and notes. Tasks without notes are not shown there.
- **Done** — tick a task to strike it through in the list and fade it on the calendar.
- **Highlight** — click a task in the list to pulse its blocks on the calendar, and vice versa.
- **Views** — List + calendar (default), List, Calendar or Notes tabs above the work area.
- **Theme** — Auto / Light / Dark switch at the top right.
- **Grid / Vertical** — a switch at the top right of the calendar box.
- **Settings** — the Settings button next to the view tabs holds Show full month, Highlight today, Group by date, Auto-arrange, a colour key, help, and Clear saved data.
- **Highlight today** — marks today's date on the calendar and keeps it current past midnight.
- **Fits the window** — on wider screens the page itself does not scroll; the task list and the calendar scroll inside their own boxes, with their headings kept in view.
- **Saved locally** — everything (including the view, theme and highlight-today choice) is kept in the browser's localStorage; "Clear saved data" erases it.
- **No sprint** — with no sprint saved (first visit, after Clear saved data, or after deleting the last sprint) the page shows "No sprint saved" with a "+ Add sprint" button that opens the new-sprint form, plus "or import a backup".
- **Export / import** — in Settings: "Export backup" saves a .json file with every sprint, task, note and the code list; "Export tasks (.csv)" saves one row per task (sprint, code, name, hours, days, calendar start/end, done, notes) for Excel or Google Sheets; "Import backup…" loads a .json backup and asks whether to add its sprints to yours or replace everything (replace needs a second click). Inside Claude, files are saved through Claude's download prompt.

## Run

Open `index.html` in a browser, or serve the folder with any static host (Vercel, GitHub Pages, Netlify).
