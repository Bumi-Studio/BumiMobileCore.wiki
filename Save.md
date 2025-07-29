[⬅ Back to Home](./Home)

# 🧩 Save Module - BumiMobileCore

The **Save** module provides a robust and extensible save/load system for Unity. Designed to persist game state across sessions and platforms, including WebGL compatibility and editor integrations.

---

## 🚀 Key Features

- Centralized controller (`SaveController`) for initializing, saving, and loading
- Binary serialization via `Serializer`
- Game time and last exit time tracking
- Custom wrappers for cross-platform support (e.g., WebGL)
- Simple save components for basic data types
- Modular `ISaveObject` support for custom savable objects

---

## 🛠️ Usage Guide

### ✅ Initialization

Call once during game boot (e.g., `Awake()`):

```csharp
SaveController.Init(autoSaveDelay: 30f);
```

Optional parameters:
- `autoSaveDelay`: frequency in seconds to auto-save
- `clearSave`: start with a fresh save
- `overrideTime`: custom initial time

---

### 💾 Saving Custom Data

1. Create a class that implements `ISaveObject`

```csharp
using UnityEngine;

public class ExampleSave : ISaveObject
{
    public string SelectedTheme = "default";

    public void Flush()
    {
        // Optional: implement logic before saving
    }
}
```
2. How to use
```csharp
public class ThemeManager : MonoBehaviour
{
    private ExampleSave themeSave;

    private void Start()
    {
        // Ambil object save dari SaveController
        themeSave = SaveController.GetSaveObject<ExampleSave>("themeSave");

        Debug.Log("Current theme: " + themeSave.SelectedTheme);
    }

    public void ChangeTheme(string newTheme)
    {
        themeSave.SelectedTheme = newTheme;
    }
}

```

---

### 🧪 Example – Simple Save (Int)

```csharp
using UnityEngine;

public class HighScore : MonoBehaviour
{
    public SimpleIntSave save;

    private void Start()
    {
        save = SaveController.GetSaveObject<SimpleIntSave>("scoreSave");
    }

    public void AddScore(int value)
    {
        save.Value += value; // nilai otomatis disimpan
    }

    public int Current => save.Value;
}

```

---

### 🌐 WebGL Compatibility

For WebGL builds, the system uses `WebGLSaveWrapper`, which communicates with browser `localStorage` via `webgLibrary.jslib`.

```javascript
mergeInto(LibraryManager.library, {
    SaveGameData: function(key, data) { localStorage.setItem(Pointer_stringify(key), Pointer_stringify(data)); },
    LoadGameData: function(key) { return allocate(intArrayFromString(localStorage.getItem(Pointer_stringify(key))), ALLOC_NORMAL); }
});
```

---

### 🧩 Editor Support

- Use `SaveActionsMenu` (under Unity Editor menu) to trigger manual save/load/clear
- `SavePresetsWindow` provides visual preset saving for configurations

---

## 📌 Notes

- All savable data is serialized via `BinaryFormatter`
- WebGL wrapper requires JS interop setup
- `SavedDataContainer` is a serializable wrapper for runtime objects
- Compatible with the Reward system (`TimerRewardsHolder` uses `SimpleLongSave`)
