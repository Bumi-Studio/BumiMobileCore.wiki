[⬅ Back to Home](./Home)

# 🚀 Initializer Module

The `Initializer` module is the main bootstrapper for BumiMobileCore.  
It ensures your project’s base systems are initialized before anything else.

---

## ✅ Features

- Auto-initializes `ProjectInitSettings` and base references
- Ensures only one `Initializer` instance exists
- Supports Input System or Legacy Input automatically
- 💡 Automatically instantiates itself if missing from scene (no Resources folder needed)
- Optional manual activation mode for custom flow

---

## ⚙️ Usage

### Option 1 – Manual

Add the `Initializer` prefab manually in your first scene.  
It will auto-initialize on `Awake()` and load the game.

```csharp
// No need to call anything manually
```
Option 2 – Auto-load (Recommended)
You can skip adding the prefab manually.

The system will:
- Detect if Initializer is not in the scene
- Automatically search for the prefab (not via Resources)
- Instantiate it using editor utility and run setup 
##### No need to place the prefab inside Resources folder.
