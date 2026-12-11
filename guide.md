---
layout: guide
title: PrismaLog Guide
heading: How to use PrismaLog
lead: Everything about projects, stories, tasks and logs – from your first time entry to exporting the results.
description: >-
  The PrismaLog user guide: create projects, stories and tasks, record and
  correct time entries, use favorites and the menu bar, filter, search, and
  import or export your data.
nav: guide
---

## Getting started {#getting-started}

PrismaLog organizes your work in three levels. A **project** contains **stories**, a story contains **tasks**, and every time you work on a task, PrismaLog records a **log** entry. Your first time entry takes four steps:

<ol class="steps">
  <li><strong>Create a project.</strong> Click the first button in the toolbar, enter a name and, if you like, a comment and an estimated duration.</li>
  <li><strong>Create a story.</strong> Select the project and click the second toolbar button.</li>
  <li><strong>Create a task.</strong> Select the story and click the third toolbar button. Click the star to make it a favorite.</li>
  <li><strong>Start the timer.</strong> Select the task and click the Start button on the right of the toolbar. Click it again to stop.</li>
</ol>

<figure class="shot shot-dialog">
  <img src="/img/screens/dialog-task.webp" alt="The task dialog with name, comment, project, story and the favorite star" width="800" height="804" loading="lazy">
  <figcaption>Every project, story and task has a name and an optional comment.</figcaption>
</figure>

<div class="callout tip"><p>A <strong>double-click</strong> on any row opens it for editing. This works for projects, stories, tasks and logs.</p></div>

## The main window {#main-window}

<figure class="shot">
  <img src="/img/screens/main-window.webp" alt="The PrismaLog main window" width="2800" height="1280" loading="lazy">
</figure>

The main window has five areas:

- **Toolbar** at the top: buttons for new projects, stories and tasks, the favorites list, the status field and the Start/Stop button.
- **Filter list** on the left: shows all logs of a period, see [Time filters](#time-filters).
- **Project, story and task lists** at the top. Selecting an entry on the left filters the lists to its right. The *Time* column shows the total time of each entry.
- **Log list** at the bottom: all logs of the selected task.
- **Status line** at the bottom edge: short messages, for example after an export or an import.

All columns can be sorted by clicking their header.

<figure class="shot">
  <img src="/img/screens/toolbar-running.webp" alt="The status field shows project, story, task and begin of the running log; the Start button has turned into a Stop button" width="1800" height="112" loading="lazy">
  <figcaption>While a log is running, the status field shows its project, story, task and begin time.</figcaption>
</figure>

You can close the main window at any time. PrismaLog keeps running in the menu bar. To open the window again, click the PrismaLog icon in the Dock, choose **Show App** in the menu bar window or choose **PrismaLog › Show PrismaLog**.

## Projects, stories and tasks {#structure}

### Create

Use the three buttons on the left of the toolbar. The story button is only active when a project is selected, and the task button only when a story is selected.

### Edit, move and delete

Double-click an entry to change its name or comment. In the same dialog you can:

- **move** a story to another project, or a task to another story or project. All tasks and logs move with it;
- **delete** the entry. Deleting also removes everything below it, including all logs.

<div class="callout note"><p>Entries that contain the running log cannot be deleted. Stop the log first.</p></div>

### Estimated duration and traffic light {#estimate}

For a project you can enter an estimated duration in hours. The dot next to the project then shows how much of it has been used:

| Dot | Meaning |
|---|---|
| <span class="dot green"></span> green | less than 45 % used |
| <span class="dot yellow"></span> yellow | 45 % to less than 75 % used |
| <span class="dot red"></span> red | 75 % or more used |
| <span class="dot none"></span> gray | no estimate entered |

<figure class="shot shot-dialog">
  <img src="/img/screens/dialog-project.webp" alt="The project dialog with name, comment and an estimated duration of 24 hours" width="816" height="608" loading="lazy">
</figure>

### Duplicate

Select a project or story and choose **Edit › Duplicate** or press <kbd>⌘</kbd><kbd>D</kbd>. PrismaLog copies the whole structure with the same names, but **without** logs. This is useful for recurring projects, for example one project per month or per sprint. Single tasks cannot be duplicated.

### Archive

Finished projects can be hidden without deleting them: select the project and choose **Edit › Archive Project**.

- **Edit › Show Archived Projects** shows them again, marked with “(archived)”.
- **Edit › Restore Project from Archive** brings a project back into the normal list.
- The logs of archived projects stay visible in the time filters. Their favorites are hidden in the menu bar.
- The project of the running log cannot be archived.

## Recording time {#recording-time}

### Start and stop

Select a task and click the **Start** button on the right of the toolbar. PrismaLog creates a new log with the current time as begin. Click the button again to stop. You can also start and stop your favorites in the [menu bar](#menu-bar).

When you quit PrismaLog, a running log is stopped and saved. If the app was not quit normally, for example after a crash, the open log continues the next time you start PrismaLog.

### Add a log manually

For time you worked away from your Mac, select the task and choose **Edit › Add Log Manually…** or press <kbd>⌥</kbd><kbd>⌘</kbd><kbd>L</kbd>. The dialog is pre-filled with the last full hour. Adjust begin and end and click **Save**. **Cancel** discards the new log.

### Correct a log

Double-click a log to change begin, end and comment, or to move it to another project, story or task. **Delete** removes the log. The running log cannot be deleted.

<figure class="shot shot-dialog">
  <img src="/img/screens/dialog-log.webp" alt="The log dialog with begin, end, comment and the project, story and task it belongs to" width="808" height="856" loading="lazy">
</figure>

### Reminder for long logs

If a log runs for four hours, macOS shows a notification with a **Stop Log** button, and the status line shows a message. The reminder repeats every four hours. Without permission for notifications, the Dock icon bounces instead.

To change the interval, for example to six hours, enter this in Terminal:

```
defaults write com.PrismaTools.PrismaLog LongLogReminderHours -float 6
```

### Negative durations

If the end of a log lies before its begin, the duration is negative, for example −4:00:00. You can use this to enter planned time and offset it against the time actually worked. In the ideal case, the totals add up to zero. Negative logs count everywhere, including the filters and the CSV export and import.

## Menu bar {#menu-bar}

PrismaLog adds an icon to the macOS menu bar. While a log is running, today's time of the running task appears next to the icon. The icon color follows the [traffic light](#estimate) of its project: black when no log is running, green when no estimate is entered or less than 45 % is used.

<figure class="shot-plain popover-figure">
  <img src="/img/screens/menubar-popover.webp" alt="The menu bar window with the running task, today's and total time, the favorites list and the buttons Quit App and Show App" width="261" height="330" loading="lazy">
</figure>

Click the icon to open the menu bar window. It has three parts:

- **At the top: one task** with its project and story, its time for today and in total (updated every second) and the Start/Stop button. While a log is running, this is the running task. Otherwise it is the task you clicked in the favorites list, or the task selected in the main window.
- **In the middle: your favorites.** This list contains **only the tasks you have marked as favorites**, not all tasks. Favorites of archived projects are not listed. Click a favorite to show it at the top, then click Start.
- **At the bottom:** the buttons **Show App** and **Quit App**.

<div class="callout tip"><p>To start a task from the menu bar, mark it as a favorite first: double-click the task and click the star. See <a href="#favorites">Favorites</a>.</p></div>

## Favorites {#favorites}

Favorites are the tasks you work on most often. They appear in the menu bar window, so you can start them without opening the main window.

- **Add a favorite:** double-click a task and click the star in the top right corner of the dialog. The star also appears when you create a new task.
- **Manage favorites:** click the star button in the toolbar. The list shows all favorites with their project and story. Select one and click **Delete selected favorite** to remove it from the list. The task itself is not deleted.

<figure class="shot shot-dialog wide">
  <img src="/img/screens/favorites-list.webp" alt="The favorites list with two tasks" width="1016" height="612" loading="lazy">
</figure>

<div class="callout note"><p>Favorites can only be changed while no log is running.</p></div>

## Time filters {#time-filters}

The list on the left of the main window shows all logs of a period, independent of the selected project:

all · today · yesterday · last 2 days · last 7 days · this week · last week · 2 weeks ago · last 2 weeks · this month · last month · last 2 months · this quarter · last 2 quarters · this year · last year

A log belongs to a period by its begin time. When a week starts depends on the region settings of your Mac.

<figure class="shot">
  <img src="/img/screens/time-filter.webp" alt="The filter “today” is selected; the log list shows today's three logs from different tasks" width="2800" height="1000" loading="lazy">
</figure>

## Search {#search}

Choose **Edit › Find…** or press <kbd>⌘</kbd><kbd>F</kbd>. The search looks through the names and comments of projects, stories and tasks and the comments of logs. Upper and lower case and accents are ignored.

Double-click a result or press <kbd>Return</kbd> to show it in the main window. For a log, PrismaLog selects its task and the log row.

<figure class="shot">
  <img src="/img/screens/search.webp" alt="The search window with one story, one task and one log found for “hero”" width="1435" height="840" loading="lazy">
</figure>

## Import and export {#import-export}

PrismaLog leaves reports and invoices to other apps. Export your logs and open them in Numbers, Excel or any other tool. All import and export commands are in the **File** menu. After each import or export, the status line shows the file name or the result.

### Export logs as CSV

**File › Export … › Export logs to simple csv…** or **Export logs to detailed csv…**

Both commands export the logs currently shown in the log list. To export a month, for example, select the filter *last month* first.

<div class="callout note"><p>Only logs are exported. Projects, stories and tasks without logs do not appear in a CSV file.</p></div>

The simple file contains these columns:

```
Begin;End;Duration;Project;Story;Task;Comment
```

The detailed file adds the IDs of all records and the comments of project, story and task:

```
Begin;End;Duration;Project;Story;Task;Log-Comment;ProjectID;StoryID;TaskID;LogID;Project-Comment;Story-Comment;Task-Comment
```

Format details: UTF-8, fields separated by semicolons and enclosed in quotation marks, dates as `yyyy-MM-dd HH:mm:ss`, durations as `H:MM:SS`. Line breaks in comments become spaces.

### Import logs from CSV

**File › Export … › Import detailed csv logs…** reads files in the detailed format.

- Projects, stories and tasks are matched by their ID, then by their name. Missing ones are created.
- Logs that already exist are skipped, so importing the same file twice creates no duplicates.
- Faulty lines are skipped. The status line shows how many lines were imported, skipped or faulty.

### Export and import projects as JSON

**File › Archive … › Export projects to json file…** saves the selected project, or all projects if none is selected, with all stories, tasks and logs. Use it as a backup or to move projects to another Mac.

**File › Archive … › Import projects from json file…** reads such a file. Existing projects, stories, tasks and logs are recognized and not created twice.

## iCloud sync {#icloud}

PrismaLog stores your data on your Mac. If you are signed in to iCloud, it also synchronizes the data between your Macs through your private iCloud database. Changes made on another Mac appear automatically.

## Keyboard shortcuts {#shortcuts}

| Shortcut | Command |
|---|---|
| <kbd>⌘</kbd><kbd>D</kbd> | Duplicate the selected project or story |
| <kbd>⌘</kbd><kbd>F</kbd> | Find |
| <kbd>⌥</kbd><kbd>⌘</kbd><kbd>L</kbd> | Add a log manually |
| <kbd>⌘</kbd><kbd>W</kbd> | Close the main window (PrismaLog keeps running) |
| <kbd>⌘</kbd><kbd>Q</kbd> | Quit PrismaLog and stop the running log |
| <kbd>⌘</kbd><kbd>?</kbd> | Open the PrismaLog help |

## Questions and answers {#faq}

<div class="faq">
<details>
<summary>Where is my data stored?</summary>
<p>On your Mac and, if you use iCloud, in your private iCloud database. The developer has no access to it. There is no PrismaLog server.</p>
</details>
<details>
<summary>How do I make a backup?</summary>
<p>Choose File › Archive … › Export projects to json file… without selecting a project. The file contains all projects, stories, tasks and logs and can be imported again.</p>
</details>
<details>
<summary>Can I track two tasks at the same time?</summary>
<p>No. Only one log runs at a time, so your times never overlap. To switch to another task, stop the running log and start the next one.</p>
</details>
<details>
<summary>I forgot to stop the timer. What now?</summary>
<p>Double-click the log in the log list and correct the end time. To be reminded in future, allow notifications for PrismaLog in System Settings › Notifications.</p>
</details>
<details>
<summary>Why is a task missing in my CSV file?</summary>
<p>The export contains logs only, and only those shown in the log list. Tasks without logs do not appear. Select a suitable time filter, for example “all”, before exporting.</p>
</details>
<details>
<summary>Is PrismaLog available in German?</summary>
<p>Yes. PrismaLog uses English or German, depending on the language settings of your Mac.</p>
</details>
</div>

## Requirements and support {#support}

- {{ site.macos_min }} or later
- Current version: {{ site.app_version }}
- Languages: English and German

Questions, ideas or a bug? Write to [{{ site.contact_email }}](mailto:{{ site.contact_email }}).
