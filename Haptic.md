[⬅ Back to Home](./Home)

# 📳 Haptic Module

The `Haptic` module provides cross-platform vibration feedback support for mobile (iOS/Android), with pattern-based control, persistent on/off state, and platform abstraction.

---

## ✅ Features

- ✅ Simple interface to trigger haptic feedback
- 📁 Built-in patterns (`LIGHT`, `MEDIUM`, `HARD`)
- 🎯 Persistent on/off toggle saved using `HapticSave`
- ⚙️ Platform-specific wrappers (iOS, Android, WebGL, Editor)
- 🧪 Pattern-based API for richer effects
- 🔍 Optional verbose logging for debugging

---

## ⚙️ Usage

### 1. Initialize once (usually at game start):
```csharp
Haptic.Init();
```

### 2. Play default haptic:
```csharp
Haptic.Play(Haptic.HAPTIC_LIGHT);
```

### 3. Play custom intensity/duration:
```csharp
Haptic.Play(duration: 0.1f, intensity: 0.8f);
```

### 4. Play a pattern:
```csharp
Haptic.Play(Haptic.PATTERN_LIGHT);
```

### 5. Enable or disable haptic globally:
```csharp
Haptic.IsActive = true; // or false
```

### 6. Subscribe to state changes (optional):
```csharp
Haptic.StateChanged += isActive =>
{
    Debug.Log("Haptic toggled: " + isActive);
};
```

## 🛠️ Custom Patterns
You can create and register your own haptic patterns:
```csharp
HapticPattern myPattern = new HapticPattern("custom", new HapticEvent[]
{
    new HapticEvent() { StartTime = 0.0f, Duration = 0.2f, Intensity = 1.0f, Sharpness = 0.2f }
});
Haptic.RegisterPattern(myPattern);
Haptic.Play("custom");
```

## 💡 Tips
- Make sure Haptic.Init() is called before any Play() methods
- On unsupported platforms, haptic calls are safely ignored
- Save state is persisted with SaveController