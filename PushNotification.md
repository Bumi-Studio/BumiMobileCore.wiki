# 🧩 Notification Module - BumiMobileCore

The **Notification** module provides a simple and unified API for scheduling local notifications on **Android** and **iOS**. It handles permission requests, notification channels, and timing logic including daily reminders, delays, and scheduled dates.

---

## 🚀 Features

- Cross-platform support (Android + iOS)
- Schedule notifications:
  - After a specific time
  - At a specific date and time
  - Repeating daily notifications
- Safe scheduling with auto-spacing to avoid conflict
- Auto-request notification permissions
- Default notification channel setup (Android)
- Integration via `NotificationManager` and `NotificationInitModule`

---


## 🛠️ Usage Guide

### 🔔 Schedule a Daily Notification

```csharp
NotificationManager.ScheduleDailyNotification(
    title: "Come Back!", 
    text: "Your bonus is ready!", 
    hour: 10, 
    minute: 0);
```

You can optionally delay the start with `startFrom`:

```csharp
NotificationManager.ScheduleDailyNotification(
    "Tomorrow Reminder", "See you!", 16, 0, startFrom: DateTime.Today.AddDays(1));
```

---

### ⏱️ Schedule After X Hours

```csharp
NotificationManager.ScheduleNotificationAfterHours(
    "Break Time", "Time to rest your eyes!", 2);
```

---

### 📅 Schedule at Specific Date/Time

```csharp
NotificationManager.ScheduleNotificationAtDate(
    "Event Reminder", "Live event starts now!", new DateTime(2025, 12, 24, 18, 0, 0));
```

---

### 🛡️ Safe Scheduling (No Overlap)

Use `SafeScheduleNotification()` to avoid overlapping:

```csharp
NotificationManager.SafeScheduleNotification(
    "Stage Bonus", "You've earned a reward!", DateTime.Now.AddHours(1));
```

This will push the notification later if needed to avoid conflict (min 4 hours apart).

---

### 📋 Batch Scheduling

```csharp
NotificationManager.ScheduleAllNotifications();
NotificationManager.ScheduleSafeAllNotifications(); // if multiple with delay control
```

---

## 🔧 Initialization

No setup needed. `NotificationInitModule` will:

- Request permissions automatically on Android/iOS
- Register the default notification channel on Android (`default_channel`)
- Cancel all previous scheduled notifications on startup

Make sure the module is included in your project initializer.

---

## ✅ Quick Snippets

```csharp
// Schedule daily reminder at 8AM
NotificationManager.ScheduleDailyNotification("Daily Bonus", "Claim now!", 8, 0);

// After 3 hours
NotificationManager.ScheduleNotificationAfterHours("Rest Reminder", "Time to relax!", 3);

// Exact time on a date
DateTime eventTime = new DateTime(2025, 8, 1, 12, 0, 0);
NotificationManager.SafeScheduleNotification("Launch Alert", "Game launching now!", eventTime);
```

---

## 📌 Notes

- Android icons (`SmallIcon`, `LargeIcon`) must exist in your `res/drawable` directory.
- iOS permission request happens at first launch via `RequestAuthorization()`.
- Notifications on iOS must be tested on a real device (not in editor/simulator).
- You can combine this system with reward/timer systems for "come back" logic.
