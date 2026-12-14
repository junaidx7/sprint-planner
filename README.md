# Sprint Planner

A single-page sprint time calculator. No build step, no dependencies — just open `index.html`.

Live: https://sprint-time-calculator-junaidx7s-projects.vercel.app

## Features

- **Sprint capacity** — pick start and end dates; capacity is working days × 8h. Saturdays and Sundays are days off and count 0h.
- **Tasks** — add a task with an optional code (e.g. `PRJ-101`), a name, and a duration set with day/hour steppers (1 day = 8h).
- **Totals** — capacity, total task hours, remaining (or over by), in both hours and days, with a progress bar and hours done.
- **Calendar** — each task is a block whose height matches its hours (8h fills a day). Tasks are laid out in order from the sprint start, skipping weekends.
  - Drag blocks to other days (mouse or touch); arrow keys move a focused block.
  - Days over 8h get a red outline; blocks outside the sprint are marked red.
  - Hover a block for its full name; right-click (long-press on touch) to edit, mark done or delete.
  - Coloured border around the sprint, with a choice of colours.
  - Auto-arrange resets manual moves; Full width hides the side panel.
- **Done** — tick a task to strike it through in the list and on the calendar.
- **Highlight** — click a task in the list to pulse its blocks on the calendar, and vice versa.
- **Saved locally** — everything is kept in the browser's localStorage; "Clear saved data" erases it.

## Run

Open `index.html` in a browser, or serve the folder with any static host (Vercel, GitHub Pages, Netlify).
