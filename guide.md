---
layout: guide
title: PrismaLog Guide
heading: How to use PrismaLog
lead: Everything about projects, stories, tasks and logs on your Mac, iPhone and iPad – from your first time entry to exporting the results.
description: >-
  The PrismaLog user guide for Mac, iPhone and iPad: create projects, stories
  and tasks, record and correct time entries, use favorites, the menu bar,
  widgets and Siri, filter, search, and import or export your data.
nav: guide
---

## Getting started {#getting-started}

PrismaLog organizes your work in three levels. A **project** contains **stories**, a story contains **tasks**, and every time you work on a task, PrismaLog records a **log** entry. PrismaLog runs on the Mac, iPhone and iPad. All devices signed in to the same iCloud account share the same data.

### On the Mac {#start-mac}

<ol class="steps">
  <li><strong>Create a project.</strong> Click the first button in the toolbar, enter a name and, if you like, a comment and an estimated duration.</li>
  <li><strong>Create a story.</strong> Select the project and click the second toolbar button.</li>
  <li><strong>Create a task.</strong> Select the story and click the third toolbar button. Click the star to make it a favorite.</li>
  <li><strong>Start the timer.</strong> Select the task and click the Start button on the right of the toolbar. Click it again to stop.</li>
</ol>

### On the iPhone {#start-iphone}

<ol class="steps">
  <li><strong>Create a project.</strong> Tap <strong>+</strong> in the list of projects.</li>
  <li><strong>Create a story and a task.</strong> Tap the project, then <strong>+</strong> to add a story. Tap the story, then <strong>+</strong> to add a task.</li>
  <li><strong>Start the timer.</strong> Swipe the task to the left and tap <strong>Start</strong>.</li>
  <li><strong>Stop the timer.</strong> Tap <strong>Stop</strong> in the bar at the bottom of the screen, on the Lock Screen or in a widget.</li>
</ol>

### On the iPad {#start-ipad}

<ol class="steps">
  <li><strong>Create a project.</strong> Tap <strong>+</strong> above the list of projects.</li>
  <li><strong>Create a story and a task.</strong> Select the project and tap <strong>+</strong> in the stories column. Select the story and tap <strong>+</strong> in the tasks column.</li>
  <li><strong>Start the timer.</strong> Select the task and tap the Start button above its logs, or press <kbd>⌘</kbd><kbd>↩</kbd>.</li>
  <li><strong>Stop the timer.</strong> Tap <strong>Stop</strong> in the bar at the bottom, or press <kbd>⌘</kbd><kbd>.</kbd>.</li>
</ol>

<div class="callout tip"><p>To edit an entry, <strong>double-click</strong> it on the Mac, tap it on the iPhone, or select it and tap the info button on the iPad.</p></div>

## The Mac app {#mac}

<figure class="shot-plain">
  <img src="/img/screens/mac-main.webp" alt="The PrismaLog main window on the Mac" width="2400" height="1500" loading="lazy">
</figure>

The main window has five areas:

- **Toolbar** at the top: buttons for new projects, stories and tasks, the favorites list, the status field and the Start/Stop button.
- **Filter list** on the left: shows all logs of a period, see [Time filters](#time-filters).
- **Project, story and task lists** at the top. Selecting an entry on the left filters the lists to its right. The *Time* column shows the total time of each entry.
- **Log list** at the bottom: all logs of the selected task.
- **Status line** at the bottom edge: short messages, for example after an export, after syncing with iCloud or when a log was taken over from another device.

All columns can be sorted by clicking their header. The lists update themselves after every change, including changes from your other devices.

<figure class="shot">
  <img src="/img/screens/toolbar-running.webp" alt="The status field shows project, story, task and begin of the running log; the Start button has turned into a Stop button" width="1800" height="112" loading="lazy">
  <figcaption>While a log is running, the status field shows its project, story, task and begin time.</figcaption>
</figure>

You can close the main window at any time. PrismaLog keeps running in the [menu bar](#menu-bar). To open the window again, click the PrismaLog icon in the Dock, choose **Show App** in the menu bar window or choose **PrismaLog › Show PrismaLog**.

## The iPhone app {#iphone}

On the iPhone, PrismaLog shows one level at a time: tap a project to see its stories, a story to see its tasks and a task to see its logs. Each list shows the time of today, the total time and the planned time.

<div class="phone-row">
  <figure class="device device-phone">
    <img src="/img/screens/iphone-projects.webp" alt="The list of projects with status dots and total times" width="660" height="1434" loading="lazy">
  </figure>
  <figure class="device device-phone">
    <img src="/img/screens/iphone-logs.webp" alt="The logs of a task, grouped by day, with the running log at the top" width="660" height="1434" loading="lazy">
  </figure>
  <figure class="device device-phone">
    <img src="/img/screens/iphone-edit-log.webp" alt="The form for editing a log with task, begin, end, duration and comment" width="660" height="1434" loading="lazy">
  </figure>
</div>

- **Logs** of a task are grouped by day, newest first, with a daily total. The running log is green and counts up, planned (negative) time is red. The buttons at the top right add a log afterwards and start or stop the task.
- **The bar at the bottom** of every screen shows the running log: its path, the running time, today's time of the task and a **Stop** button. Tap the bar to open the logs of the task.
- **The menu “…”** at the top of the project list opens Time Filter, Favorites, Add Log Manually, Show Archived Projects and Settings.
- **Search:** use the search field above the list of projects. Choose a scope – all, projects, stories, tasks or logs – and tap a result to open it with its full path.

### Swipe and long press {#gestures}

| Where | Gesture | Actions |
|---|---|---|
| Project, story, task | swipe left | Delete, Edit, and Start for tasks |
| Task | swipe right | Favorite on or off |
| Project, story, task | long press | Start Log, Edit, Move …, Duplicate, Archive, Delete |
| Log | swipe left | Delete |
| Log | swipe right | Continue – a new log for the same task |
| Log | long press | Edit, Continue, Delete |

Before anything is deleted, PrismaLog asks and shows what would be deleted, for example “Stories: 1 · Tasks: 2 · Logs: 11”.

### Forms

Projects, stories, tasks and logs open in a form. Changes are only saved when you tap **Save**. The form of a project, story or task shows its name, comment, planned hours and its time today and in total. For a task you can switch on **Favorite** and start a log, for a project you can switch on **Archived**.

## The iPad app {#ipad}

On the iPad, PrismaLog uses columns like on the Mac: **projects** (with time filters, favorites and settings), **stories**, and **tasks and logs**. On a 13-inch iPad in landscape, tasks and logs get a column each, so you see four columns at once.

<figure class="device device-tablet">
  <img src="/img/screens/ipad-columns.webp" alt="PrismaLog on the iPad with projects, stories, tasks and logs in four columns" width="1800" height="1350" loading="lazy">
</figure>

- Each column has its own buttons at the top: the **info** button edits the selected entry, **+** adds a new one. Above the logs you find the buttons to add a log afterwards and to start or stop the selected task.
- Forms open as a window in the middle of the screen.
- In portrait, all columns are visible until you choose a project; then PrismaLog shows its stories and tasks.
- In a narrow window, for example in Split View, PrismaLog uses the iPhone layout.
- With a trackpad or mouse, buttons react to the pointer and a right click opens the context menu.

<figure class="device device-tablet">
  <img src="/img/screens/ipad-project-form.webp" alt="The project form on the iPad with planned hours, time used and the status dot" width="1800" height="1350" loading="lazy">
  <figcaption>The project form shows how much of the planned time is used.</figcaption>
</figure>

## Projects, stories and tasks {#structure}

### Create

- <span class="tag">Mac</span> Use the three buttons on the left of the toolbar. The story button is only active when a project is selected, and the task button only when a story is selected.
- <span class="tag">iPhone</span> Tap **+** in the list of projects, stories or tasks.
- <span class="tag">iPad</span> Tap **+** at the top of the column, or press <kbd>⌘</kbd><kbd>N</kbd>. PrismaLog adds a project, story or task depending on what is selected.

### Edit, move and delete

Open an entry to change its name or comment. There you can also:

- **move** a story to another project, a task to another story, or a log to another task. Everything below moves with it. On iPhone and iPad, choose **Move …** and pick the new place from a list with search;
- **delete** the entry. Deleting also removes everything below it, including all logs.

<div class="callout note"><p>Entries that contain the running log cannot be deleted. Stop the log first.</p></div>

### Estimated duration and traffic light {#estimate}

For a project you can enter an estimated duration in hours. A dot next to the project then shows how much of it has been used:

| Dot | Meaning |
|---|---|
| <span class="dot green"></span> green | less than 45 % used |
| <span class="dot yellow"></span> yellow | 45 % to less than 75 % used |
| <span class="dot red"></span> red | 75 % or more used |
| <span class="dot none"></span> gray | no estimate entered |

<figure class="shot shot-dialog">
  <img src="/img/screens/dialog-project.webp" alt="The project dialog on the Mac with name, comment and an estimated duration of 24 hours" width="816" height="608" loading="lazy">
</figure>

### Duplicate

PrismaLog copies a project or story with its whole structure and the same names, but **without** logs. This is useful for recurring projects, for example one project per month or per sprint. Single tasks cannot be duplicated.

- <span class="tag">Mac</span> Select the project or story and choose **Edit › Duplicate** or press <kbd>⌘</kbd><kbd>D</kbd>.
- <span class="tag">iPhone</span> Long press the project or story and choose **Duplicate**.
- <span class="tag">iPad</span> Select it and press <kbd>⌘</kbd><kbd>D</kbd>, or use the context menu.

### Archive

Finished projects can be hidden without deleting them.

- <span class="tag">Mac</span> Select the project and choose **Edit › Archive Project**. **Edit › Show Archived Projects** shows them again, marked with “(archived)”, and **Edit › Restore Project from Archive** brings a project back.
- <span class="tag">iPhone</span> <span class="tag">iPad</span> Long press the project and choose **Archive**, or switch on **Archived** in its form. The menu “…” shows archived projects again.

The logs of archived projects stay visible in the time filters. No log can be started in an archived project, and its favorites are not offered. The project of the running log cannot be archived.

## Recording time {#recording-time}

### Start and stop

Only one log runs at a time. Starting a task creates a new log with the current time as begin; stopping it saves the end.

- <span class="tag">Mac</span> Select a task and click the **Start** button on the right of the toolbar, or use the [menu bar](#menu-bar).
- <span class="tag">iPhone</span> Swipe a task to the left and tap **Start**, use the button in the logs of the task, or start a favorite.
- <span class="tag">iPad</span> Select a task and tap the Start button above its logs, or press <kbd>⌘</kbd><kbd>↩</kbd>. <kbd>⌘</kbd><kbd>.</kbd> stops the log.
- Everywhere on iPhone and iPad: the **Stop** button in the bar at the bottom, the [Live Activity, widgets, Shortcuts and Siri](#widgets).

**When you quit the app:** on the Mac, a running log is stopped and saved when PrismaLog quits. If the app was not quit normally, for example after a crash, the open log continues with the next start. On iPhone and iPad, a running log keeps running when you close the app.

### Add a log afterwards

For time you worked away from your devices, choose **Add Log Manually**:

- <span class="tag">Mac</span> Select the task and choose **Edit › Add Log Manually…** or press <kbd>⌥</kbd><kbd>⌘</kbd><kbd>L</kbd>.
- <span class="tag">iPhone</span> Open the logs of the task and tap the button at the top right, or choose it in the menu “…”.
- <span class="tag">iPad</span> Tap the button above the logs or press <kbd>⌥</kbd><kbd>⌘</kbd><kbd>L</kbd>.

The new log is pre-filled with the last full hour. Adjust begin and end and save. **Cancel** creates nothing.

On iPhone and iPad you can also **continue** a log: swipe it to the right to start a new log for the same task.

### Correct a log

Open a log to change begin, end and comment, or to move it to another task. **Delete** removes the log. The running log has no end yet and cannot be deleted.

<figure class="shot shot-dialog">
  <img src="/img/screens/dialog-log.webp" alt="The log dialog on the Mac with begin, end, comment and the project, story and task it belongs to" width="808" height="856" loading="lazy">
</figure>

### Reminder for long logs

If a log runs for four hours, a notification asks whether you forgot to stop it. Its **Stop Log** button ends the log. The reminder repeats after every further four hours.

- <span class="tag">iPhone</span> <span class="tag">iPad</span> In **Settings**, you can switch the reminder off or choose an interval between 1 and 12 hours.
- <span class="tag">Mac</span> The status line shows a message as well. Without permission for notifications, the Dock icon bounces instead.

### Negative durations

If the end of a log lies before its begin, the duration is negative, for example −4:00. You can use this to enter planned time and offset it against the time actually worked. In the ideal case, the totals add up to zero. Negative logs count everywhere, including the filters and the CSV export and import.

## One running log on all devices {#sync}

All devices signed in to the same iCloud account share their projects, stories, tasks and logs. Changes appear on the other devices after a few moments, without restarting the app.

Only one log runs at a time, across all your devices: **the latest start wins**. If you start a task on the iPhone while a log is running on the Mac, the log on the Mac ends at the moment of the new start, and the Mac shows the new log. A log stopped on one device stops on the others as well.

<div class="callout note"><p>If a device is not signed in to iCloud, PrismaLog shows “iCloud is not available” and keeps the data on this device only.</p></div>

## Menu bar <span class="tag">Mac</span> {#menu-bar}

PrismaLog adds an icon to the macOS menu bar. While a log is running, today's time of the running task appears next to the icon. The icon color follows the [traffic light](#estimate) of its project: black when no log is running, green when no estimate is entered or less than 45 % is used.

<figure class="shot-plain popover-figure">
  <img src="/img/screens/menubar-popover.webp" alt="The menu bar window with the running task, today's and total time, the favorites list and the buttons Quit App and Show App" width="261" height="330" loading="lazy">
</figure>

Click the icon to open the menu bar window. It has three parts:

- **At the top: one task** with its project and story, its time for today and in total (updated every second) and the Start/Stop button. While a log is running, this is the running task. Otherwise it is the task you clicked in the favorites list, or the task selected in the main window.
- **In the middle: your favorites.** This list contains **only the tasks you have marked as favorites**, not all tasks. Favorites of archived projects are not listed. Click a favorite to show it at the top, then click Start.
- **At the bottom:** the buttons **Show App** and **Quit App**.

<div class="callout tip"><p>To start a task from the menu bar, mark it as a favorite first: double-click the task and click the star. See <a href="#favorites">Favorites</a>.</p></div>

## Lock Screen, widgets and Siri <span class="tag">iPhone</span> <span class="tag">iPad</span> {#widgets}

<div class="phone-row">
  <figure class="device device-phone">
    <img src="/img/screens/iphone-live-activity.webp" alt="The Live Activity on the Lock Screen with the running task, its time and a Stop button" width="660" height="1434" loading="lazy">
  </figure>
  <figure class="device device-phone">
    <img src="/img/screens/iphone-favorites.webp" alt="The favorites on the iPhone, each with a start or stop button" width="660" height="1434" loading="lazy">
  </figure>
</div>

- **Live Activity:** while a log is running, the Lock Screen shows the task, its path, the running time, today's time and a **Stop** button. On iPhones with a Dynamic Island, the time appears there as well. The Live Activity follows the running log, also when you start or stop it on another device. iOS ends Live Activities after eight hours (on the Lock Screen after up to twelve); the log keeps running in the app.
- **Widget “PrismaLog”** for the Home Screen (small and medium) and the Lock Screen: today's time, the running log with **Stop** and, in the medium size, up to three favorites with Start and Stop.
- **Shortcuts and Siri:** the actions **Start Log** (for a task you choose, favorites first) and **Stop Log** are available in the Shortcuts app. With Siri, say for example “Start *task name* in PrismaLog” or “Stop the log in PrismaLog”.

## Favorites {#favorites}

Favorites are the tasks you work on most often. You can start them quickly without searching for them.

- <span class="tag">Mac</span> Double-click a task and click the star in the top right corner of the dialog. Favorites appear in the [menu bar](#menu-bar). The star button in the toolbar opens the list of all favorites; **Delete selected favorite** removes a task from the list without deleting it.
- <span class="tag">iPhone</span> <span class="tag">iPad</span> Swipe a task to the right and tap **Favorite**, or switch on **Favorite** in its form. The favorites list shows each favorite with its path, today's time and a Start or Stop button. Swipe a favorite to the left to remove it.

<figure class="shot shot-dialog wide">
  <img src="/img/screens/favorites-list.webp" alt="The favorites list on the Mac with two tasks" width="1016" height="612" loading="lazy">
</figure>

<div class="callout note"><p>On the Mac, favorites can only be changed while no log is running.</p></div>

## Time filters {#time-filters}

Time filters show all logs of a period, independent of the selected project. On the Mac they are in the list on the left of the main window; on the iPhone in the menu “…”; on the iPad at the top of the first column.

all · today · yesterday · last 2 days · last 7 days · this week · last week · 2 weeks ago · last 2 weeks · this month · last month · last 2 months · this quarter · last 2 quarters · this year · last year

A log belongs to a period by its begin time. When a week starts depends on the region settings of your device. On iPhone and iPad, each filter shows its dates and total time, and the logs are grouped by day.

<figure class="shot-plain">
  <img src="/img/screens/mac-time-filter.webp" alt="The Mac app with the filter “last 7 days” selected and all logs of these days below" width="2400" height="1500" loading="lazy">
</figure>

## Search {#search}

The search looks through the names and comments of projects, stories and tasks and the comments of logs. Upper and lower case and accents are ignored.

- <span class="tag">Mac</span> Choose **Edit › Find…** or press <kbd>⌘</kbd><kbd>F</kbd>. Double-click a result or press <kbd>Return</kbd> to show it in the main window.
- <span class="tag">iPhone</span> <span class="tag">iPad</span> Use the search field above the list of projects and choose a scope: all, projects, stories, tasks or logs.

<figure class="shot">
  <img src="/img/screens/search.webp" alt="The search window on the Mac with one story, one task and one log found for “hero”" width="1435" height="840" loading="lazy">
</figure>

## Import and export {#import-export}

PrismaLog leaves reports and invoices to other apps. Export your logs and open them in Numbers, Excel or any other tool.

- <span class="tag">Mac</span> All commands are in the **File** menu. After each import or export, the status line shows the file name or the result.
- <span class="tag">iPhone</span> <span class="tag">iPad</span> Open **Settings** in the menu “…”. An export opens the share sheet, where you can save the file to Files, send it or open it in another app. An import opens the file picker.

### Export logs as CSV

- <span class="tag">Mac</span> **File › Export … › Export logs to simple csv…** or **Export logs to detailed csv…** exports the logs currently shown in the log list. To export a month, for example, select the filter *last month* first.
- <span class="tag">iPhone</span> <span class="tag">iPad</span> Choose the format and the time filter whose logs you want to export.

<div class="callout note"><p>Only logs are exported. Projects, stories and tasks without logs do not appear in a CSV file.</p></div>

The simple file contains these columns:

```
Begin;End;Duration;Project;Story;Task;Comment
```

The detailed file adds the IDs of all records and the comments of project, story and task:

```
Begin;End;Duration;Project;Story;Task;Log-Comment;ProjectID;StoryID;TaskID;LogID;Project-Comment;Story-Comment;Task-Comment
```

Format details: UTF-8, fields separated by semicolons and enclosed in quotation marks, dates as `yyyy-MM-dd HH:mm:ss`, durations as `H:MM:SS` with a leading minus for negative durations. Line breaks in comments become spaces.

### Import logs from CSV

PrismaLog imports files in the detailed format (Mac: **File › Export … › Import detailed csv logs…**).

- Projects, stories and tasks are matched by their ID, then by their name. Missing ones are created.
- Logs that already exist are skipped, so importing the same file twice creates no duplicates.
- Faulty lines are skipped. PrismaLog reports how many lines were imported, skipped or faulty.

### Export and import projects as JSON

A JSON file contains one project, or all projects, with all stories, tasks and logs. Use it as a backup or to move projects to someone else's PrismaLog.

- <span class="tag">Mac</span> **File › Archive … › Export projects to json file…** saves the selected project, or all projects if none is selected. **Import projects from json file…** reads such a file.

When importing, existing projects, stories, tasks and logs are recognized and not created twice. Imported data is synced to your other devices.

## MCP server for AI assistants <span class="tag">Mac</span> {#mcp-server}

With the MCP server, an AI assistant such as Claude can read and change your PrismaLog data. Ask for example “How many hours did I record for project X this week?” or “Create a story with three tasks in project X”. The assistant can list projects and logs, create stories and tasks, start and stop logs, and move or archive entries. Changes reach your iPhone and iPad through iCloud.

<ol class="steps">
  <li><strong>Switch it on.</strong> Choose <strong>PrismaLog › MCP Server › Enable MCP Server</strong>. It is off by default. With <strong>Read Only</strong>, the assistant can only read.</li>
  <li><strong>Connect your assistant.</strong> Choose <strong>Copy Configuration for Claude Desktop</strong> and add it to the Claude Desktop configuration, or choose <strong>Copy Command for Claude Code</strong> and run it in Terminal.</li>
  <li><strong>Restart the assistant.</strong> It now starts PrismaLog in the background when it needs it.</li>
</ol>

The assistant follows the same rules as the app: entries that contain the running log cannot be deleted or archived, and deleting shows what would be removed first. Only programs of PrismaLog itself can reach the server; it opens no network port. What you ask the assistant is processed by its provider, so check what you share.

## Keyboard shortcuts {#shortcuts}

| Command | Mac | iPad |
|---|---|---|
| New project, story or task | – | <kbd>⌘</kbd><kbd>N</kbd> |
| Duplicate project or story | <kbd>⌘</kbd><kbd>D</kbd> | <kbd>⌘</kbd><kbd>D</kbd> |
| Add a log manually | <kbd>⌥</kbd><kbd>⌘</kbd><kbd>L</kbd> | <kbd>⌥</kbd><kbd>⌘</kbd><kbd>L</kbd> |
| Start a log for the selected task | – | <kbd>⌘</kbd><kbd>↩</kbd> |
| Stop the log | – | <kbd>⌘</kbd><kbd>.</kbd> |
| Find | <kbd>⌘</kbd><kbd>F</kbd> | – |
| Close the main window | <kbd>⌘</kbd><kbd>W</kbd> | – |
| Quit and stop the running log | <kbd>⌘</kbd><kbd>Q</kbd> | – |
| Open the help | <kbd>⌘</kbd><kbd>?</kbd> | – |

## Questions and answers {#faq}

<div class="faq">
<details>
<summary>Do I have to buy PrismaLog separately for each device?</summary>
<p>No. PrismaLog is one App Store purchase for Mac, iPhone and iPad.</p>
</details>
<details>
<summary>Where is my data stored?</summary>
<p>On your devices and in your private iCloud database. The developer has no access to it. There is no PrismaLog server.</p>
</details>
<details>
<summary>Why don't my devices show the same data?</summary>
<p>Check that all devices are signed in to the same iCloud account. After installing PrismaLog on a new device, the first download can take a minute or two. If stories or tasks briefly appear as projects, wait until the download has finished and restart the app.</p>
</details>
<details>
<summary>How do I make a backup?</summary>
<p>On the Mac, choose File › Archive … › Export projects to json file… without selecting a project. On iPhone and iPad, export all projects as JSON in Settings. The file contains all projects, stories, tasks and logs and can be imported again.</p>
</details>
<details>
<summary>Can I track two tasks at the same time?</summary>
<p>No. Only one log runs at a time, also across your devices, so your times never overlap. If you start a task while another log is running, for example on another device, the running log ends at that moment.</p>
</details>
<details>
<summary>I forgot to stop the timer. What now?</summary>
<p>Open the log and correct its end time. To be reminded in future, allow notifications for PrismaLog in the system settings of your device.</p>
</details>
<details>
<summary>Why is a task missing in my CSV file?</summary>
<p>The export contains logs only. Tasks without logs do not appear. Choose a suitable time filter, for example “all”, before exporting.</p>
</details>
<details>
<summary>Is PrismaLog available in German?</summary>
<p>Yes. PrismaLog uses English or German, depending on the language settings of your device.</p>
</details>
</div>

## Requirements and support {#support}

| Device | Requirement |
|---|---|
| Mac | {{ site.macos_min }} or later |
| iPhone | {{ site.ios_min }} or later |
| iPad | {{ site.ipados_min }} or later |

- One purchase for all devices: [PrismaLog on the App Store]({{ site.app_store_url }})
- Current version: {{ site.app_version }}
- Languages: English and German
- Sync between devices requires iCloud.

Questions, ideas or a bug? Write to [{{ site.contact_email }}](mailto:{{ site.contact_email }}).
