# 🖼️ UI Module - BumiMobileCore

The **UI** module is a complete navigation and UI management system for Unity. It handles full-page transitions, popups, safe area adjustments, and world-space UI elements in a modular way.

---

## 🚀 Key Features

- Centralized navigation with `UIController`
- Page-based UI system (`UIPage`) for full-screen menus
- Support for popups via `IPopupWindow` interface
- World Space UI (health bars, names, indicators)
- Safe area handling (`NotchSafeArea`)
- Helper extensions for showing/hiding UI
- Floating cloud visual effect (optional)
- Modular substructure: overlays, helpers, world-space utilities
- Editor support included

---

## 📁 Folder Structure

```
UI/
├── Scripts/
│   ├── UIController.cs             # Central UI handler
│   ├── UIPage.cs                   # UI Page logic and transitions
│   ├── IPopupWindow.cs             # Popup interface
│   ├── UIUtils.cs                  # Utilities for UI processing
│   ├── FloatingCloud.cs            # Optional animated UI cloud
│   ├── FloatingCloudSettings.cs    # Config for cloud behavior
│   ├── NotchSafeArea.cs            # SafeArea support for notched devices
│   ├── Helpers/                    # UI layout and animation helpers
│   ├── Overlay/                    # Overlay visual layer tools
│   ├── Components/                 # Reusable UI components
│   ├── World Space UI/             # 3D UI elements (name tags, health bars)
│   └── Editor/                     # Custom inspector editors
```

---

## 🛠️ Usage Guide

### 📄 Create a UI Page

1. Create a new UI canvas
2. Add a `UIPage` component
3. Set a unique `pageName` (e.g., `"MainMenu"`)
4. In `UIController`, register this page or access via `OpenPage`

```csharp
UIController.OpenPage<MainMenuPage>();
```

---

### 🪟 Create a Popup

Implement `IPopupWindow`:

```csharp
public class ExitPopup : MonoBehaviour, IPopupWindow
{
    public void ShowPopup()
    {
        gameObject.SetActive(true);
    }

    public void HidePopup()
    {
        gameObject.SetActive(false);
    }
}
```

Call it manually:

```csharp
FindObjectOfType<ExitPopup>().ShowPopup();
```

---

### 🌍 World Space UI

For indicators above objects (e.g., health bars):

```csharp
public class EnemyUI : MonoBehaviour
{
    public Transform followTarget;
    public RectTransform worldUI;

    void Update()
    {
        Vector3 screenPos = Camera.main.WorldToScreenPoint(followTarget.position);
        worldUI.position = screenPos;
    }
}
```

---

## ✅ Quick Snippets

```csharp
// Open a registered UI page
UIController.OpenPage<SettingsPage>();

// Close current page
UIController.CloseCurrentPage();

// Hide popup
myPopup.HidePopup();

// Setup safe area
GetComponent<NotchSafeArea>().ApplySafeArea();
```

---

## 🧪 Example Setup

1. Create 2 UI Pages: `MainMenu`, `Settings`
2. Add `UIPage` component to each canvas
3. Use button to trigger:
```csharp
UIController.OpenPage<SettingsPage>();
```
4. Add popup window (e.g., Exit confirmation)
5. Call `.ShowPopup()` manually when needed

---

## 📌 Notes

- Each `UIPage` must be uniquely named
- `UIController` handles stack of active pages
- Safe area adjustment is automatic if `NotchSafeArea` is attached
- World space UI must be positioned manually using `WorldToScreenPoint`
- Page transitions can be animated using tween or Animator

