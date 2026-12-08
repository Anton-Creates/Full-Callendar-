# Full Calendar Custom

Standalone calendar plugin for Obsidian based on [FullCalendar](https://github.com/fullcalendar/fullcalendar), maintained independently by [Anton-Creates](https://github.com/Anton-Creates/Full-Callendar-).

## What is included

- **Docked Sidebar & Quick Add:** docked view switcher, Day/Week agenda scope, and inline Quick Add inside the calendar sidebar.
- **Offline Russian & Language Selector:** built-in Russian localization bundle, UI language switcher in settings, and locale-aligned date formatting.
- **Tasks in Markdown Notes:** create dated tasks directly inside chosen Markdown notes with shared task toggle support.
- **Responsive UX:** improved narrow toolbar layout, month day agenda drawer, hover feedback, and modals.
- **Calendar Sources & Integrations:** Full Note, Daily Note, Journals, ICS, CalDAV, CalDAV Tasks, Google Calendar, Google Tasks, Obsidian Tasks, TaskNote, and ActivityWatch.

## Installation

### Manual
1. Download `main.js`, `styles.css`, and `manifest.json` from the latest Release.
2. Put them into `<your-vault>/.obsidian/plugins/full-calendar-custom/`.
3. Enable **Full Calendar Custom** in Obsidian Settings -> Community Plugins.

### Via BRAT
1. Install the **BRAT** plugin in Obsidian.
2. Add `https://github.com/Anton-Creates/Full-Callendar-`.
3. Enable **Full Calendar Custom**.

## Build from source

```bash
pnpm install
pnpm run compile
pnpm run build
```

## License

The FullCalendar Standard library is released under the [MIT License](https://opensource.org/licenses/MIT). FullCalendar Premium and `fullcalendar-scheduler` are used under the [GPLv3 License](http://www.gnu.org/licenses/gpl-3.0.en.html). Original plugin by Davis Haupt and contributors.
