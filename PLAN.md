# To-Do App Plan

## Goal
A simple personal planner that records, per item, the **task**, its **status**, its **priority** and an optional **date and time**. It runs as a single HTML page, with no setup, accounts or server.

## Chosen approach
One self-contained `index.html` file using plain HTML, CSS and vanilla JavaScript. Tasks are stored in the browser's `localStorage`.

**Why**
- No setup: no Node, build step, framework or server. Double-click the file to open it.
- Private and offline: data stays on your machine.
- Easy to maintain: one readable file, no libraries (even the `.xlsx` writer is hand-rolled).

## Scope (decided)

### Add form
- Fields: task text, **Date**, a **No date** button, **Time** (optional), **Priority** (default Medium) and **Add**. There are no Today/Tomorrow/Next-week preset buttons.
- The date is pre-filled with today. It can be changed, or cleared with the browser's clear control or the **No date** button (cleared = no date).
- A time is only kept when a date is set.
- After adding, the text box is emptied and focused. The date, time and priority are kept, so several tasks can be added to the same day.
- Clicking a calendar day copies that day into the form's date. Empty or whitespace-only text is ignored.
- New tasks are inserted newest-first. The task appears in whichever section its date implies (a past date lands in Overdue).

### Task list
- The list is split into fixed sections, in this order. A section with no tasks is not rendered, and each heading shows a count:
  1. **Overdue**: not done, has a date, and the date (and time, if set) has passed. A date with no time is overdue once that day is over.
  2. **Today**: dated today and not overdue.
  3. **Upcoming**: dated after today.
  4. **No date**: no date.
  5. **Completed**: every Done task, collapsed by default (toggle shows the count). Done tasks are never removed automatically. Ordered by `completedAt`, most recent first.
- Within a section tasks sort by date, then time (untimed last), then priority High, Medium, Low. Ties keep newest first.
- With no tasks at all the page shows "No tasks yet. Add one above."
- Each task is a one-line row: checkbox, task text, an "In Progress" badge (if applicable), an "Overdue" badge (if applicable), a date chip (e.g. "Thu, 10 Dec 14:30"; the time is omitted when none), a priority dot (red High, amber Medium, blue Low) and a delete button.
  - Done rows show the text struck through and "Done <weekday, date, time>" (from `completedAt`) instead of the date chip. Older done tasks without `completedAt` show the normal date chip.
  - The delete button (x) appears on hover or keyboard focus, and is always visible on touch devices. Delete has no confirmation.
  - The left border shows status (grey To Do, amber In Progress, green Done); overdue rows get a red border and tint.
- The checkbox toggles between To Do and Done and stamps or clears `completedAt`. An In Progress task that is ticked and then unticked returns to To Do.
- In Progress is set from the edit panel's Status field and shown as a badge. There is no status filter.

### Inline edit panel
- Clicking a row (anywhere except the checkbox and delete button) opens an edit panel under it, with Task, Date, Time, Priority, Status, **Save** and **Cancel**. Only one panel is open at a time, and the text box is focused and selected on open.
- Save (button, or Enter in the text, date or time field): empty text is rejected (field marked invalid, panel stays open). A time without a date is dropped. Changing the status stamps or clears `completedAt`. Focus returns to the row's text button.
- Cancel (button, or Escape inside the panel) discards the changes. Blur neither saves nor closes.
- Typed but unsaved edits survive other re-renders.

### Calendar (right column on wide screens, below the list on narrow ones)
- **Month** view (default): each day shows a count of open (not done) tasks and up to four priority dots with "+n" beyond that. No task text. Days containing an overdue task are tinted red. Today has a blue border and the selected day a dark outline.
- **Week** view (Sunday first): seven taller cells listing every task of the day (including done) as chips with time and text. Under 600px the week is one column.
- Prev/Next move one month (month view) or 7 days (week view); **Today** returns to the current month or week. Switching to Week centres on the selected day if there is one.
- Clicking a day (or pressing Enter/Space on it) **selects** it: the **Selected day** panel lists that day's tasks (open and done, ordered like the list), and the add form's date is set to that day. The panel's **Clear** button hides it without touching the form's date. A row in the panel has no edit panel of its own: clicking it opens that task's edit panel in the list (Completed auto-expands for a done task) and scrolls to it. Checkbox and delete work as in the list.
- An **Unscheduled** tray lists open tasks with no date as chips (with a count). Clicking a chip opens that task in the list.

### Drag and drop
- Draggable: list rows, week-view chips, Selected-day panel rows and tray chips. An expanded row is not draggable, so text can be selected in its fields.
- Dropping on a day cell (month or week) schedules the task for that day (a Done task too).
- Dropping on the tray, or on the list pane, unschedules it (date becomes none and the time is cleared). Dragging a list row within the list pane does **not** unschedule it.
- The edit panel's date field is the non-drag alternative.
- The selected day and calendar view are kept after a drop.

### Missed-task reminder
- A bell (top right) shows the count of overdue tasks. Clicking it opens a pop-out listing each one with a **Mark done** button (which sets `completedAt`). Click outside or press Escape to close. With nothing overdue it says "No missed tasks. You are all caught up."
- It re-checks every 60 seconds, refreshing only the bell, so a task becomes overdue when its time passes without disturbing an open edit panel.

### Export
- An **Export** button (top right, next to the bell) opens a popover with a date picker (default today), an **All dates** checkbox (disables the picker), **Export Excel** and **Export PDF**. Opening it closes the bell pop-out and vice versa. Click outside or Escape closes it (focus returns to the Export button), and it closes after a successful export.
- Columns: Task, Status, Priority, Date, Time, Completed at, sorted by date, time, then priority.
- Excel downloads `todo-tasks-<date>.xlsx` (or `todo-tasks-all.xlsx`). PDF opens a print-ready table in the browser's print dialog (choose "Save as PDF").
- When nothing matches, an alert says "No tasks are scheduled for that date." (or "There are no tasks to export." for All dates).

### Persistence
- Everything saves to `localStorage` on every change and loads on startup. Older saved tasks without a priority become Medium, without a date become unscheduled, and the removed `duration` field is dropped.

## Out of scope
Tags, dark mode, import, recurring tasks, an hourly day/week grid, natural-language date parsing, and preset date buttons (Today/Tomorrow/Next week).

## Data model
`{ id, text, status, priority, date, time, completedAt }`
- `status`: `"todo" | "doing" | "done"`
- `priority`: `"low" | "medium" | "high"`
- `date`: `"YYYY-MM-DD"` or `null` (unscheduled)
- `time`: `"HH:MM"` or `""` (no time; always empty when there is no date)
- `completedAt`: ISO timestamp set when the task is marked Done and cleared if reopened, otherwise `null`. Tasks completed before this field existed have none.

Saved under the `localStorage` key `todo-tasks-v1`.

## Implementation structure
Built in two phases, each verified before the next.

**Phase 1: sections, rows, edit panel, add form**
1. HTML skeleton: add form, `#sections` and `#empty` in `#listPane`.
2. State and ordering: `sectionOf`, `cmpTasks`, `renderSections` (sections plus the collapsible Completed list).
3. Rows and editing: `makeRow`, `makeEditPanel`, `openEdit`/`closeEdit`/`toggleEdit`/`saveEdit`, with `expandedId` and `editDraft` as state; shared `setStatus`/`toggleDone`.
4. Add form submit handler; `makeDraggable` with a drag source, the list-pane drop guard and `setDate`.
5. `render()` = `renderReminder(); renderSections(); renderCalendar();`.

**Phase 2: calendar and export popover**
1. Calendar header with Month/Week toggle; `renderMonth`, `renderWeek` and the shared `makeDay`.
2. `selectDay`, `renderDayPanel`, `focusTask`, `renderTray`, and the day-cell and tray drop wiring.
3. Export controls moved into the `#exportBtn` / `#exportPop` popover (`setExportOpen`); the export internals are unchanged.
4. Manual browser testing (checklist below).

## Limitations
- `localStorage` is per browser and per device, with no sync.
- Clearing browser data erases tasks.
- The reminder only works while the page is open.
- PDF export goes through the browser's print dialog; the user picks "Save as PDF".
- In Progress is shown as a badge and set from the edit panel. The row checkbox cycles To Do and Done only.

## Deliverable
`ToDo/index.html`

## Manual test checklist
Setup: a fresh page (empty `tasks`) unless stated; "seed" means add via the form, or assign to `tasks` then `save(); render();`. D = today, Y = yesterday, T1 = tomorrow. Use dates relative to today, not hardcoded ones.

**List, rows and edit panel**
1. Load an empty app: no section headings, `#empty` says "No tasks yet. Add one above.", no filter or By date/By priority buttons exist.
2. Add "A" with the default date: the date field was pre-filled with today; "A" appears under "Today" with count 1.
3. Add "B" after clearing the date (No date button): it appears under "No date"; its row has no date chip.
4. Add "C" with date T1 and time 09:00: it appears under "Upcoming" with chip "<day> 09:00".
5. After adding, the text box is empty and focused, and the date/time/priority values are unchanged (add two tasks on the same day without re-picking the date).
6. Add with empty/whitespace text: nothing is added.
7. Seed a task dated Y (not done): it appears under "Overdue" with red left border, red "Overdue" badge and red chip; the bell count equals the number of overdue tasks.
8. Sections appear in the order Overdue, Today, Upcoming, No date, Completed; a section with no tasks is not rendered.
9. Ordering within Today: tasks at 15:00, 09:00 and untimed sort 09:00, 15:00, untimed. Same time: High, Medium, Low. Same time and priority: the one added last is first.
10. Ordering within Upcoming: earlier date first, regardless of priority.
11. Tick the checkbox on "A": it leaves Today and the Completed count increases; Completed stays collapsed; `completedAt` is set.
12. Expand Completed via the toggle (`aria-expanded` becomes true): the done row is struck through and shows "Done <weekday, date, time>"; its checkbox is checked.
13. Untick that checkbox: the task returns to its date section and `completedAt` is null.
14. Click the row text of a task: the edit panel opens inline with text, date, time, priority and status prefilled; the text box is focused; the checkbox did not toggle.
15. Click the checkbox or the delete button: the panel does not open and the click does what it should.
16. Click a second row: the first panel closes, the second opens (only one open at a time).
17. In the panel change the text and priority, press Save: the row shows the new text/priority dot, the panel closes, focus is on the row's text button, and the change persists (check storage).
18. Type in the panel text box, press Escape: the panel closes with no change, and the typed text is discarded.
19. Press Enter in the panel's text input: it saves (same as Save). Enter in the date or time input also saves.
20. Clear the panel text to empty and Save: not saved, panel stays open, text box gets `aria-invalid="true"` and focus.
21. Change the panel's status to "In Progress" and Save: row shows an "In Progress" badge, amber border, it stays in its date section, `completedAt` null. Set status Done in the panel: moves to Completed with a `completedAt` timestamp. Set back to To Do: it leaves Completed and `completedAt` is cleared.
22. In the panel clear the date and Save: the task moves to "No date" and its time is cleared.
23. Open a panel, type a draft into the text box, then call `renderReminder()` (the 60 s tick): the open panel and typed text are untouched. Also call `render()`: the panel is restored from `editDraft` with the typed text.
24. Delete a task whose panel is open: it disappears, `expandedId` is null, no console error. The delete button shows on hover and keyboard focus (`.del` gets opacity 1 via `:hover`/`:focus-within`).
25. Keyboard only: Tab reaches checkbox, text button, delete for each row; Space toggles the checkbox; Enter on the text button opens the panel; the checkbox `aria-label` is "Mark done: <text>".
26. Reminder: the bell pop-out lists overdue tasks; "Mark done" there marks the task done, sets `completedAt`, and the row moves to Completed.
27. Persistence: after a mix of actions, `JSON.parse(stored)` has the 7 fields per task; old-format entries (no priority/date/completedAt, or with `duration`) still load (priority medium, date null, no `duration`); no console errors; dragging a list row onto a calendar day schedules it and it moves to Today/Upcoming; dragging a list row within the list pane does NOT unschedule it.

**Calendar and export**
28. Month view shows no task text, only a count pill (open tasks) and up to 4 priority dots (+n beyond); a day with 5 open tasks shows count 5 and "+1".
29. A day containing an overdue task is tinted red (`.has-overdue`); a day with only future/done tasks is not.
30. Click a day: it gets `.selected`, the add form's date equals that day, the Selected day panel appears with that day's tasks (including done ones, struck through) ordered by time then priority; the form's time/priority are unchanged.
31. Add a task right after selecting a day: it is created on that day, shows in the panel, and the day's count increments.
32. Selected day with no tasks: the panel shows "Nothing scheduled..."; the "Clear" button hides the panel without changing the form date.
33. Click a panel row's text: the list pane's row for that task expands (Completed auto-expands if it is done) and scrolls into view; the panel row itself has no inline edit panel.
34. Toggle Week: the grid shows the 7 days of the week containing the selected day (or today), with chips showing time and text; `aria-pressed` updates; Prev/Next move by 7 days; the label shows the date range. Toggle back to Month: Prev/Next move one month; Today returns to the current month/week.
35. Month navigation from Jan 31 / Mar 31 does not skip a month.
36. The Unscheduled tray lists open no-date tasks as chips with a count; done no-date tasks are excluded; an empty tray shows "No unscheduled tasks."
37. Drag a tray chip onto a day (dispatch `dragstart`/`dragover`/`drop` with a DataTransfer): the task gets that date, leaves the tray and the "No date" section, and appears in the day's count.
38. Drag a week-view chip or a day-panel row onto another day: the date changes. Drag it onto the tray: date becomes null (and time cleared). Drag it onto the list pane: date becomes null. Dragging a list row onto the list pane: unchanged.
39. During `dragover` no re-render occurs (a marker element added to `#sections` survives until the drop).
40. After a drop, `selectedDay` and `calView` are unchanged and the panel refreshes.
41. Export button: closed by default (`#exportPop` hidden, `aria-expanded=false`); click opens it with the date input (today), the "All dates" checkbox, Export Excel and Export PDF; click outside or Escape closes it and focus returns to the Export button; opening Export closes the bell pop-out and vice versa.
42. The "All dates" checkbox disables the date input; unchecking re-enables it.
43. Export Excel for a date with tasks downloads `todo-tasks-<date>.xlsx` (spy on `download`) with the 6 columns and closes the popover; a date with none shows the alert "No tasks are scheduled for that date."; with All dates the file is `todo-tasks-all.xlsx`. Export PDF opens the print iframe.
44. No element ids are duplicated (`document.querySelectorAll('[id]')` has unique ids).
45. Responsive: at 375px and 800px width the layout is a single column with no horizontal scroll, list above calendar; the row wraps cleanly; week view is one column under 600px; at 1100px it is two columns. No console errors in any of the above.

**Known limitations found in testing**
- After a keyboard checkbox toggle, focus drops to the body because `render()` rebuilds the rows.
- Ticking the checkbox on a row whose edit panel is open leaves the panel state (`expandedId`/`editDraft`) set; the panel becomes visible again when Completed is expanded.
- Export PDF opens the browser print dialog and was not automatically tested.
