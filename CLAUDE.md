# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-file to-do planner: [index.html](index.html) (HTML + CSS + vanilla JS, no dependencies). [PLAN.md](PLAN.md) records the current behaviour, the out-of-scope items (tags, dark mode, import, recurring tasks, hourly grid, natural-language dates, preset date buttons) and a numbered manual test checklist. Check it before adding features.

There is no build, package manager, linter or test suite. To run it, open `index.html` in a browser (double-click or `start index.html`). Verify changes manually in the browser against the checklist in PLAN.md.

**Editing rule:** do not edit `index.html` with PowerShell here-strings or scripted rewrites (they have corrupted the file before). Use the Edit/Write tools only.

**Browser testing tip:** a preview that loads the file from a `data:` URL makes `localStorage` access throw. `load()` and `save()` tolerate this (empty list, changes kept in memory only). For persistence tests, stub storage before the app script runs, e.g. `Object.defineProperty(window,'localStorage',{value:{getItem:k=>window.__store||null,setItem:(k,v)=>{window.__store=v}}})`, or inspect the in-memory `tasks`. Seed tasks with dates computed from `dateKey(new Date())`, not hardcoded dates.

## Architecture

Everything lives in `index.html`; keep it self-contained (no framework, no extra files).

- **Data model**: `{ id, text, status, priority, date, time, completedAt }`. `status` is `todo | doing | done`; `priority` is `low | medium | high`; `date` is `YYYY-MM-DD` or `null`; `time` is `HH:MM` or `''` (always empty without a date); `completedAt` is an ISO string set when status becomes `done`, else `null`. The `STATUSES`, `PRIORITIES` and `RANK` constants drive the dropdown options and the sort order.
- **Persistence**: the whole `tasks` array is saved to `localStorage` under `todo-tasks-v1`. `load()` migrates old entries: missing or invalid priority becomes `medium`, bad date becomes `null`, bad time becomes `''`, `completedAt` is kept only for done tasks, and the legacy `duration` field is dropped. If you change the data shape, keep `load()` backward compatible or bump the key.
- **State variables**: `tasks`, `expandedId` (row whose edit panel is open), `editDraft` (`{ id, text, date, time, priority, status }` working copy of that panel), `doneCollapsed` (default true), `dragSource` (`'list' | 'cal' | 'tray' | 'panel'` during a drag), `selectedDay` (`YYYY-MM-DD` or null), `calView` (`'month' | 'week'`), `viewDate` (calendar anchor), `exportOpen`, `reminderOpen`.
- **Rendering**: every state change follows `save(); render();`. `render()` resets `expandedId`/`editDraft` if that task no longer exists, then runs `renderReminder()`, `renderSections()` and `renderCalendar()`, each rebuilding its DOM from scratch. Do not patch the DOM in place. Static elements (add form, Export popover, bell) are not rebuilt; toggle their `hidden`/attributes instead.
- **List**: `sectionOf(t)` returns `overdue | today | upcoming | nodate | done`. `cmpTasks` sorts by date, then time (missing last), then `RANK`. `renderSections()` sorts a copy of `tasks` with the stable `Array.sort`, so newest-first (from `unshift` on add) is the final tie-break; do not add an id/timestamp comparator. Empty sections are not rendered. Completed is a collapsible section (`doneToggle`) ordered by `completedAt` descending, and its rows are only built when expanded. `makeRow(t, { inPanel })` builds one-line rows; `formatWhen` formats the date chip.
- **Status**: `setStatus(t, status)` is the one place a status changes (stamps or clears `completedAt`, calls `save(); render()`). `toggleDone`, the edit panel Save and the reminder's "Mark done" all use it. The checkbox only cycles todo and done; In Progress comes from the panel's Status field.
- **Edit panel**: `openEdit`, `closeEdit`, `toggleEdit`, `saveEdit`, `makeEditPanel`. The panel's controls are populated from `editDraft`, not from the task, and write to it on `input`/`change` without rendering.
- **Dates**: `setDate(id, date)` schedules or unschedules (clears `time` when the date is null) and keeps `editDraft` in step. `dateKey(d)` makes local `YYYY-MM-DD` keys and `parseKey(key)` reverses it. Never use `toISOString().slice(0,10)` or `new Date('YYYY-MM-DD')` for local dates.
- **Calendar**: `renderCalendar()` picks `renderMonth()` or `renderWeek()` (both built from `makeDay(key, opts)`, which also wires select and drop), then `renderDayPanel()` and `renderTray()`. `selectDay(key, focusCell)` sets `selectedDay`, copies the day into the add form's `newDate`, and renders. `focusTask(id)` opens a task's edit panel in the list (un-collapses Completed for done tasks) and scrolls to it; day-panel rows, week chips and tray chips use it. `shiftView(dir)` moves the calendar; `weekStart(d)` finds the Sunday.
- **Drag and drop**: `makeDraggable(el, t, source)` carries the task id in `dataTransfer` and sets `dragSource`. Drop targets: day cells (`setDate(id, key)`), `#tray` and `#listPane` (`setDate(id, null)`; `#listPane` ignores drops when `dragSource === 'list'`). Expanded rows are set `draggable = false`.
- **Reminder**: `isOverdue(t)` (not done, has a date, date/time passed; a date with no time is overdue after that day) drives the bell count and pop-out (`renderReminder()`, `reminderOpen`), the "Overdue" badge, row styling, the `sectionOf` result and calendar tints.
- **Export**: the Export button opens a static popover (`setExportOpen`; opening it closes the bell pop-out and the reverse). `exportScope()` reads `#exportDate` / `#exportAll`; `exportRows(scope)` builds rows for one date or all tasks (`null`); `runExport(fn)` alerts when empty and closes the popover on success. `buildXlsx()` writes a real `.xlsx` with the hand-rolled `makeZip()` (stored, uncompressed, no library); `exportPdf()` prints an HTML table from a hidden iframe via the print dialog. If columns change, update `EXPORT_HEAD`, `exportRows()` and the `widths` array in `buildXlsx()`.
- **Styling**: row colours come from the status class on the `<li>` (`todo`/`doing`/`done`, plus `overdue`); the priority dot uses `pdot high|medium|low`.

### Gotchas
- An open edit panel survives `render()` only because `expandedId` and `editDraft` are state. Never call `render()` from an `input` handler in the panel.
- `setStatus` and `setDate` update `editDraft` for the open task; keep that, or a later Save would revert the change.
- `dragover` handlers must only `preventDefault()` and toggle a CSS class. Calling `render()` there cancels the drag.
- The 60 s `setInterval` calls `renderReminder()` only, never `render()`, so typing in the panel is not interrupted.
- Month arithmetic is built from y/m/d (`new Date(y, m + dir, 1)`), never `setMonth` on the current date, to avoid overflow from the 31st.
- Outside-click checks use `e.composedPath()` because a clicked element may be detached by a re-render before the document handler runs.
- Escape inside the edit panel calls `stopPropagation` so it does not also close a pop-out.
- Known quirks: keyboard checkbox toggles drop focus to the body (rows are rebuilt), and ticking a row whose edit panel is open leaves `expandedId`/`editDraft` set (the panel reappears when Completed is expanded).
