# FocusOS

A macOS menu bar app that records which application is in front, rebuilds the day into focus sessions, and tells you how focused you actually were. Everything stays on the Mac in a local SQLite database.

Screen-time tools report totals per app. That says little about focus: four hours in an editor can be one long block or two hundred short ones. FocusOS keeps the raw timeline and derives sessions from it, so it can report the longest uninterrupted block, how often you switched context, and what pulled you away.

## What it does

- **Tracking.** Samples the frontmost application every 2 seconds and marks a sample idle when there has been no mouse movement or key press for 60 seconds.
- **Sessions.** Rebuilds a day's samples into sessions. A session ends when the app changes, the user goes idle, or more than 10 seconds pass between samples. Sessions shorter than 10 seconds are dropped.
- **Daily metrics.** Total active time, longest focus block, context switches, the top five apps, and time split into deep work, shallow work and distraction.
- **Daily summary.** A short text summary with the context-switch rate per hour, a focus rating and up to three suggestions for the next day. It can be generated from the menu bar popover or scheduled as an 8 PM notification.
- **Focus Mode.** While it is on, bringing Messages, Spotify, Discord or Mail to the front logs a violation and sends a notification, at most once every 25 seconds per app.

## How it works

```mermaid
flowchart LR
    tracker[TrackingManager<br/>2 s timer] --> events[(app_events)]
    tracker --> violations[(focus_violations)]
    events --> sessionizer[Sessionizer]
    sessionizer --> sessions[(focus_sessions)]
    sessions --> metrics[MetricsEngine]
    metrics --> summary[DailySummaryGenerator]
    summary --> notify[NotificationManager]
```

| File | Role |
|---|---|
| `FocusOSApp.swift`, `StatusBarController.swift` | Menu bar item (`NSStatusItem`) with a SwiftUI popover. The app runs as an accessory, with no Dock icon. |
| `TrackingManager.swift` | The sampling timer, idle detection through `CGEventSource`, and Focus Mode checks. |
| `SQLiteManager.swift` | The SQLite C API directly, behind a serial queue. WAL mode, three tables indexed by timestamp, and a migration that adds the window-title column to older databases. |
| `Sessionizer.swift` | Turns raw samples into sessions for a given day. |
| `MetricsEngine.swift`, `AppCategorizer.swift` | Daily metrics, and the mapping from bundle id to deep work, shallow work or distraction. |
| `DailySummaryGenerator.swift`, `DailySummaryScheduler.swift` | Builds the summary text and schedules it. |
| `NotificationManager.swift` | Immediate and scheduled notifications through `UserNotifications`. |

The database is `FocusOS/focusos.sqlite` in the app's Application Support folder, inside its sandbox container. Nothing is sent over the network.

## Build and run

Requires Xcode and macOS 15.2 or newer.

1. Clone the repository and open `FocusOS.xcodeproj`.
2. Run the `FocusOS` scheme. A bar-chart icon appears in the menu bar.
3. Click it, choose **Start Tracking**, and allow notifications when asked.

After some activity, **Generate Daily Summary** shows the summary for today.

## Limitations

This is a working prototype, and these are the known gaps:

- Window titles are not recorded yet. `WindowTitleProvider` reads the focused window's title through the Accessibility API and `TitleBasedClassifier` classifies browser tabs by title, but neither is connected to the tracker, so all browser time counts as shallow work.
- App categories and the Focus Mode block list are fixed in code.
- The 8 PM notification carries the summary as it stood when it was scheduled.
- There are no unit tests beyond the Xcode templates.

Next on the list: connect window titles, make categories editable, and add a weekly summary.
