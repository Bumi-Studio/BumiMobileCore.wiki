[⬅ Back to Home](./Home)

# 🧩 Localization Module - BumiMobileCore

The **Localization** module provides an extensible and editor-friendly system for localizing text, UI elements, and dropdowns. It supports syncing from Google Sheets, runtime switching of languages, and integration with TextMeshPro components.

---

## 🚀 Features

- Language enum (`LanguageType`) support
- Auto-sync from Google Sheets (via scriptable `Sheet` settings)
- Editor tooling (custom editors for settings, text, dropdown)
- Support for:
  - `LocalizedText` (Unity UI Text)
  - `LocalizedTextMeshPro` (TextMeshPro)
  - `LocalizedDropdown` (Dropdown with localized options)
- Simple runtime switching
- Integration via `LocalizationSettings` and `LocalizationController`
- Auto-initialization through `LocalizationInitModule`

---

## 📁 Folder Structure

```
Localization/
├── LanguageType.cs                   # Enum list of supported languages
├── Sheet.cs                          # Holds Google Sheet sync info
├── LocalizationSettings.cs          # ScriptableObject storing all localized data
├── LocalizationController.cs        # Runtime logic for accessing translations
├── LocalizationSync.cs              # Downloads and processes sheet data
├── LocalizationInitModule.cs        # Auto initialization module
├── LocalizedText.cs                 # For Unity UI Text
├── LocalizedTextMeshPro.cs          # For TextMeshPro components
├── LocalizedDropdown.cs             # For Dropdowns with localized options
├── Editor/
│   ├── LocalizationSettingsEditor.cs
│   ├── DropdownEditor.cs
│   ├── TextEditor.cs
│   ├── LocalizationSyncEditor.cs
│   └── EditorActions.cs
```

---

## 🛠️ Usage Guide

### 🌐 Setup Languages

1. Edit `LanguageType.cs` to define your language options:

```csharp
public enum LanguageType
{
    English,
    Indonesian,
    Japanese
}
```

2. Set default language in `LocalizationSettings.asset`

---

### 📦 Add Localized Content

1. Add a `LocalizedText`, `LocalizedTextMeshPro`, or `LocalizedDropdown` component to a UI object.
2. Assign `localizationKey` (e.g., `"home_title"`).
3. Add corresponding translation in the Google Sheet or `LocalizationSettings`.

---

### 🔄 Change Language at Runtime

```csharp
LocalizationController.SetLanguage(LanguageType.Indonesian);
```

---

### ☁️ Sync from Google Sheets

Set up `Sheet.cs` with:
- `sheetUrl`
- `gid`
- `destinationFilePath`

Then click **Sync From Google Sheet** in the editor to download and convert data into usable format.

---

## ✅ Quick Snippets

```csharp
// Get localized string manually
string welcomeText = LocalizationController.Get("welcome_message");

// Get current language
LanguageType lang = LocalizationController.CurrentLanguage;
```

---

## 🧠 Notes

- You can extend `LocalizedText` to support other UI components
- `LocalizationSettings.asset` must be placed in `Resources/` or loaded manually
- All UI bindings auto-update when language is changed
- Each sheet is parsed into a dictionary keyed by `localizationKey`

---

## 🧪 Example Usage

```csharp
// Change language based on dropdown
public void OnDropdownChanged(int index)
{
    LocalizationController.SetLanguage((LanguageType)index);
}
```

---

## 🏁 Initialization

All components are initialized via `LocalizationInitModule`, which ensures settings are loaded and current language is applied at runtime.
