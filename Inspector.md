[⬅ Back to Home](./Home)

# 🧩 Inspector Module - BumiMobileCore

> **Note:** Inspector is now part of the [Core](./Core) package (`com.bumimobile.core`).

The **Inspector** module in BumiMobileCore provides a set of custom attributes and editor tools to enhance and organize Unity's default Inspector. It's a lightweight and integrated alternative to tools like Odin Inspector.

---

## 🚀 Key Features

### 🎛️ Custom Attributes
Various attributes to control and style the Inspector UI:

- `[Button]` – Show a clickable button in the Inspector that invokes a method.
- `[Foldout]`, `[BoxGroup]`, `[HorizontalGroup]`, `[Tab]` – Group related properties visually.
- `[ShowIf]`, `[HideIf]`, `[DisableIf]`, `[EnableIf]` – Show/hide or enable/disable fields based on conditions.
- `[Slider(min, max)]`, `[MinMaxSlider(min, max)]`, `[Toggle]`, `[OnOff]` – Use UI sliders or toggles.
- `[HelpButton]`, `[InfoBox]` – Display inline documentation or info messages.
- `[OnValueChanged("methodName")]` – Call a method when a field value changes.
- `[UniqueID]` – Assign a globally unique identifier to an object.

### 🧩 Modular Drawers & Renderers
- Field drawers based on attributes.
- Group drawers for visual property layout.
- GUI renderers for serialized and non-serialized properties.

### 🎨 UI & Themes
- Custom GUISkin support (dark/light).
- Inspector and Hierarchy icons included.

### 🧭 Hierarchy Customization
- Automatically display icons next to GameObjects in the Hierarchy based on component or tag.
---

## 🛠️ Usage Guide

### 1. Add Attributes to Your Script

```csharp
using BumiMobile.Inspector;

public class PlayerStats : MonoBehaviour
{
    [BoxGroup("Basic Stats")]
    public int health;

    [Slider(0, 100)]
    public float speed;

    [Foldout("Advanced Settings")]
    public bool isInvincible;

    [OnValueChanged("PrintMessage")]
    public string playerName;

    [Button]
    public void ResetStats()
    {
        health = 100;
        speed = 10f;
    }

    private void PrintMessage()
    {
        Debug.Log("Player name changed: " + playerName);
    }
}
```

### 2. Editor-Only Separation
Make sure all editor-related scripts are placed under the `Editor/` folder to avoid them being included in build builds.

## 📦 Requirements
Unity 6 or newer
No external dependencies

## 📌 Notes
- Use `[HideScriptField]` to hide the default `Script` field in the Inspector.
- Use `UniqueIDHandler` to validate and manage consistent IDs across your project.

## ✅ Quick Example
```csharp
[BoxGroup("Settings")]
[HelpButton("https://docs.bumimobile.com/inspector/settings")]
public int level;

[ShowIf("level", 10)]
public string secretCode;
```