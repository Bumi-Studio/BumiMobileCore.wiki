[⬅ Back to Home](./Home)

# 📬 Push Notification Module

The **Push Notification** module (`com.bumimobile.pushnotification`) provides a data-driven push notification system for Unity projects with template-based configuration and automatic deduplication.

---

## ✨ Features

- **Template-Based Configuration** – ScriptableObject templates for notification setup
- **Predefined Notification Types** – Daily retention, re-engagement, event announcements, and more
- **Rule-Driven Scheduling** – Cooldowns, trigger constraints, and targeting rules
- **Automatic Deduplication** – Handles duplicate notifications intelligently
- **Cross-Platform Support** – Android and iOS via Unity Mobile Notifications
- **Flexible Triggers** – Daily at specific time, inactivity threshold, level stuck, feature events, and competition lifecycle
- **Auto-Initialization** – Integrates with BumiMobile initializer system

---

## 🚀 Installation

### Via Package Manager

1. Install Unity Mobile Notifications package (2.4.1+)
2. Open `Window ▸ Bumi Mobile Core ▸ Package Manager`
3. Find **Push Notification** and click **Install**

### Via Manifest

```json
{
  "dependencies": {
    "com.bumimobile.pushnotification": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.pushnotification#pushnotification-v0.2.3"
  }
}
```

---

## ⚙️ Setup

### 1. Create Notification Templates

1. Right-click in Project window
2. `Create ▸ BumiMobile ▸ Push Notifications ▸ Notification Template`
3. Configure:
   - **Type**: Daily retention, re-engagement, etc.
   - **Message**: Title, body, call-to-action
   - **Rules**: Max per period, cooldown hours
   - **Trigger**: Time, conditions, constraints

Templates auto-populate with defaults based on type.

### 2. Create Notification Catalog

1. `Create ▸ BumiMobile ▸ Push Notifications ▸ Notification Catalog`
2. Save in `Resources` folder (e.g., `Assets/Resources/NotificationTemplateCatalog.asset`)
3. Add templates to the catalog list

### 3. Create Notification Settings

1. `Create ▸ BumiMobile ▸ Push Notifications ▸ Notification Settings`
2. Assign catalog to `Template Catalog` field
3. Configure options:
   - **Schedule On Init**: Auto-schedule after permissions
   - **Enable Deduplication**: Handle duplicate notifications (default: enabled)

### 4. Hook into Initialization

1. Open `ProjectInitSettings`
2. Assign `NotificationSettings` to Notification Module's Settings field

---

## � Usage

### Schedule All Notifications

```csharp
using UnityEngine;

public class GameManager : MonoBehaviour
{
    void Start()
    {
        var context = new NotificationScheduleContext
        {
            LastLogin = DateTime.Now.AddDays(-2),
            HasLoggedInToday = false,
            DailyRewardClaimedToday = false
        };

        NotificationManager.ScheduleAllNotifications(context);
    }
}
```

### Schedule Specific Notification

```csharp
// Schedule a notification at specific time
NotificationManager.ScheduleNotification(
    NotificationType.DailyRetention,
    DateTime.Now.AddHours(24),
    repeatDaily: true
);
```

### Control Deduplication

```csharp
// Disable deduplication
NotificationManager.SetDeduplicationEnabled(false);

// Check if enabled
bool isEnabled = NotificationManager.IsDeduplicationEnabled();
```

---

## � Deduplication System

Automatically handles multiple notifications of the same type scheduled at the same time.

### How It Works

- **Same-Time Detection**: Notifications within 5 minutes are considered duplicates
- **Minimum Interval**: Notifications 4+ hours apart are not deduplicated
- **Random Selection**: One notification randomly stays at original time
- **Sequential Rescheduling**: Others rescheduled to +1, +2, +3 days, etc.

### Example

**Input:**
- 4 `DailyRetention` notifications at 10:00 AM

**Output:**
- One stays at 10:00 AM (randomly selected)
- Others: 10:00 AM +1 day, +2 days, +3 days

### Configuration

Toggle in `NotificationSettings` Inspector or via code:

```csharp
NotificationManager.SetDeduplicationEnabled(false);
```

The system logs all deduplication actions for debugging.

---

## 📋 Notification Schedule Context

Provide context to control notification scheduling:

```csharp
var context = new NotificationScheduleContext
{
    Now = DateTime.Now,
    LastLogin = DateTime.Now.AddDays(-3),
    HasLoggedInToday = false,
    LevelStuckSince = DateTime.Now.AddHours(-30),
    DailyRewardClaimedToday = false,
    HasInteractedWithLatestFeature = false,
    FeatureLaunchTime = DateTime.Now.AddMinutes(60),
    CompetitionStartTime = DateTime.Now.AddDays(1),
    CompetitionEndTime = DateTime.Now.AddDays(8)
};

NotificationManager.ScheduleAllNotifications(context);
```

---

## 📝 Notification Types

Built-in notification types:

- **DailyRetention** – Daily reminders for active players
- **Reengagement** – Re-engage inactive players (72h threshold)
- **MotivateLevelProgression** – Encourage progression after consecutive play
- **RewardReminder** – Remind about unclaimed rewards
- **FeatureAnnouncement** – Announce new features/events
- **SocialCompetition** – Competition start and last-call reminders

---

## 🎯 Trigger Types

- **DailyAtLocalTime** – Schedule at specific hour/minute in timezone
- **InactivityThreshold** – Trigger after X hours of inactivity
- **LevelStuck** – Trigger when stuck on level for X hours
- **FeatureEvent** – Trigger when feature launches
- **CompetitionLifecycle** – Trigger at competition start/end

---

## ⚠️ Platform Notes

### Android

- Default channel `"default_channel"` auto-registered
- Icons must exist in `res/drawable`
- Permissions requested automatically

### iOS

- Permission requested on first launch
- Must test on real device (not simulator)
- Calendar and time interval triggers supported

---

## 🔗 Related

- [Core Module](./Core)
- [Installation Guide](./Installation)
- [Home](./Home)

