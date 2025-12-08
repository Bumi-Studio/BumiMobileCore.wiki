[⬅ Back to Home](./Home)

# 🗂️ Project Setup

Learn how to set up your Unity project structure and configure Core Settings for BumiMobileCore.

---

## 📁 Recommended Folder Structure

BumiMobileCore follows a specific folder structure for consistency across projects.

### Default Structure

```text
Assets/
├── Bumi Mobile Core/
│   └── Core Settings.asset
└── Project Files/
    ├── Data/
    └── Game/
        ├── Animations/
        ├── Audio/
        ├── Fonts/
        ├── Images/
        ├── Materials/
        ├── Models/
        ├── Prefabs/
        ├── Scenes/
        ├── Scripts/
        ├── Shaders/
        └── Textures/
```

### Folder Purposes

- **Bumi Mobile Core/** – Framework settings and configuration
- **Project Files/Data/** – ScriptableObject data assets (settings, configs)
- **Project Files/Game/** – All game-specific assets organized by type

---

## ⚙️ Core Settings Asset

After installing Core, a `Core Settings.asset` file is automatically created at:

```
Assets/Bumi Mobile Core/Core Settings.asset
```

### What It Configures

- **Folder Structure** – Define custom folder paths
- **Initializer Behavior** – Configure initialization settings
- **Module Defaults** – Default settings for modules
- **Editor Preferences** – Editor-specific configurations
- **Debug Options** – Logging and debugging settings

### Accessing Core Settings

```csharp
using BumiMobile.Core;

// Access settings
var settings = CoreSettings.Instance;
string dataPath = settings.DataFolderPath;
```

---

## 🚀 Automated Setup (Prepare Project)**

The fastest way to set up a new project.

### Using Prepare Project Tool

1. Open Unity
2. Go to `Tools ▸ Bumi Mobile Core ▸ Prepare Project`
3. The tool will:
   - Create recommended folder structure
   - Generate Core Settings asset
   - Set up initial scenes
   - Configure project settings

### What Gets Created

- All folders from the recommended structure
- Core Settings asset with defaults
- Initial scene with Initializer
- .gitignore entries (if using Git)

---

## 🛠️ Manual Setup

If you prefer manual setup or need custom structure.

### 1. Create Folders

Create the following folders in your Assets directory:

```
Assets/Bumi Mobile Core/
Assets/Project Files/Data/
Assets/Project Files/Game/Animations/
Assets/Project Files/Game/Audio/
Assets/Project Files/Game/Fonts/
Assets/Project Files/Game/Images/
Assets/Project Files/Game/Materials/
Assets/Project Files/Game/Models/
Assets/Project Files/Game/Prefabs/
Assets/Project Files/Game/Scenes/
Assets/Project Files/Game/Scripts/
Assets/Project Files/Game/Shaders/
Assets/Project Files/Game/Textures/
```

### 2. Configure Core Settings

1. Locate `Core Settings.asset` in `Assets/Bumi Mobile Core/`
2. Adjust paths if you use custom structure
3. Configure initialization preferences

### 3. Add Initializer to Scene

Either:
- Add the Initializer prefab to your first scene manually
- Or rely on auto-instantiation (recommended)

[→ More on Initializer](./Initializer)

---

## 📝 Core Settings Configuration

### Folder Paths

```csharp
// In Core Settings Inspector
Data Folder: "Assets/Project Files/Data"
Game Folder: "Assets/Project Files/Game"
Scenes Folder: "Assets/Project Files/Game/Scenes"
Prefabs Folder: "Assets/Project Files/Game/Prefabs"
```

### Initializer Settings

```csharp
Auto Initialize: true
Manual Activation: false
Load First Scene: true
Use Input System: Auto Detect
```

### Module Defaults

Configure default behaviors for:
- Audio settings
- Localization default language
- Save system preferences
- UI theme

---

## 🎮 Initial Scene Setup

### Option 1 – Auto-Load Initializer

No setup needed! The Initializer auto-instantiates if not in the scene.

### Option 2 – Manual Initializer

1. Find Initializer prefab in Core package
2. Drag into your first scene
3. Initializer runs automatically on Awake

---

## 📦 Module-Specific Setup

Some modules require additional setup:

### Localization

1. Create `LocalizationSettings` asset in Data folder
2. Add CSV files with translations
3. Configure in settings

[→ Localization Setup](./Localization)

### Security

1. Generate `SaveCryptoConfig` via `Tools ▸ Security ▸ Generate SaveCryptoConfig`
2. Add to `.gitignore`

[→ Security Setup](./Security)

### Audio

1. Create `AudioSettings` asset
2. Configure audio sources and mixer
3. Import audio files to Audio folder

[→ Audio Setup](./Audio)

---

## 🎨 Best Practices

### Folder Organization

- Keep all ScriptableObjects in Data folder
- Use subfolders in Scripts for organization (e.g., `Scripts/Player/`, `Scripts/UI/`)
- Name prefabs clearly and consistently
- Group related assets in subfolders

### Settings Management

- Always edit Core Settings through Inspector
- Don't hardcode paths; use Core Settings references
- Back up settings before major changes
- Document custom configurations

### Version Control

Recommended `.gitignore` entries:

```gitignore
# Bumi Mobile Core
Assets/Project Files/Game/Scripts/Security/SaveCryptoConfig.cs

# Unity generated
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Bb]uild/
```

---

## 🔧 Customization

### Custom Folder Structure

If you need a different structure:

1. Update Core Settings paths
2. Ensure paths are relative to Assets
3. Update module-specific settings
4. Test initialization flow

### Example Custom Structure

```text
Assets/
├── _Core/
│   └── Settings/
├── Content/
│   ├── Art/
│   ├── Audio/
│   └── Scenes/
└── Code/
    └── Scripts/
```

Update Core Settings:
```csharp
Data Folder: "Assets/_Core/Settings"
Game Folder: "Assets/Content"
Scenes Folder: "Assets/Content/Scenes"
```

---

## 📌 Checklist

After setup, verify:

- [ ] All recommended folders exist
- [ ] Core Settings asset configured
- [ ] Initializer in first scene or auto-load enabled
- [ ] Module-specific assets created (if needed)
- [ ] Project compiles without errors
- [ ] Initialization works in Play mode

---

## 🔗 Related

- [Core Module](./Core)
- [Initializer](./Initializer)
- [Installation Guide](./Installation)
- [Home](./Home)
