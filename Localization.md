[⬅ Back to Home](./Home)

# 🌐 Localization Module

The **Localization** module (`com.bumimobile.localization`) provides multi-language support for Unity projects with CSV-based translation management and runtime language switching.

---

## ✨ Features

- **22 Language Support** – Built-in support for English, Indonesian, Chinese, Japanese, Korean, Arabic, and more
- **CSV-Based Management** – Easy translation management using CSV spreadsheets  
- **Runtime Language Switching** – Change languages at runtime with event notifications
- **Arabic Text Support** – Integrated Arabic text shaping and rendering
- **Unity UI Integration** – Components for automatic text localization with Unity UI and TextMeshPro
- **Editor Tools** – Custom editors for settings, text, and dropdown components
- **Fallback System** – Automatic fallback to English when translations are missing
- **Auto-initialization** – Integrates with BumiMobile initializer system

---

## 🚀 Installation

### Via Package Manager

1. Open `Window ▸ Bumi Mobile Core ▸ Package Manager`
2. Find **Localization** and click **Install**

### Via Manifest

```json
{
  "dependencies": {
    "com.bumimobile.localization": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.localization#localization-v0.1.2"
  }
}
```

---

## 🗣️ Supported Languages

The module supports 22 languages through the `LanguageType` enum:

English, Indonesian, Mandarin Simplified, Mandarin Traditional, Japanese, Korean, Italian, Spanish, French, German, Vietnamese, Portuguese, Filipino, Arab, Tamil, Russian, Thai, Dutch, Hindi, Turkish, Persian, Kurdish

---

## ⚙️ Setup

### 1. Create Localization Settings

1. Right-click in Project window  
2. Create a `LocalizationSettings` asset
3. Place in `Assets/Project Files/Data/` or Resources folder

### 2. Prepare Translation CSV Files

Create CSV files with this format:

```csv
Key,English,Indonesian,Japanese
welcome_message,Welcome!,Selamat datang!,ようこそ！
start_button,Start,Mulai,スタート
```

**Format Rules:**
- First column: Unique translation keys
- First row: Language names (must match `LanguageType` enum values exactly)
- Subsequent rows: Translations for each key

### 3. Configure Settings

1. Open your `LocalizationSettings` asset
2. Add CSV file references to the Sheets list
3. Configure default language

### 4. Initialize in Code

```csharp
using BumiMobile;

public class GameInitializer : MonoBehaviour
{
    [SerializeField] private LocalizationSettings localizationSettings;
    
    void Start()
    {
        LocalizationController.Init(localizationSettings);
        LocalizationController.Read();
    }
}
```

---

## 💻 Usage

### Get Localized String

```csharp
using BumiMobile;

// Simple localization
string welcomeText = LocalizationController.Localize("welcome_message");

// With parameters
string greetingText = LocalizationController.Localize("greeting", userName);
```

### Change Language at Runtime

```csharp
// Change language using property
LocalizationController.Language = LanguageType.Indonesian;

// Get current language
LanguageType currentLang = LocalizationController.Language;
```

### Listen to Language Changes

```csharp
void Start()
{
    LocalizationController.OnLocalizationChanged += OnLanguageChanged;
}

void OnLanguageChanged()
{
    Debug.Log("Language changed to: " + LocalizationController.Language);
    // Update UI, reload localized content, etc.
}
```

### Check if Key Exists

```csharp
if (LocalizationController.HasKey("some_key"))
{
    string text = LocalizationController.Localize("some_key");
}
```

---

## 🎨 UI Components

### LocalizedText (Unity UI)

1. Add `LocalizedText` component to a Text GameObject
2. Set the `localizationKey` (e.g., `"home_title"`)
3. Text updates automatically on language change

### LocalizedTextMeshPro

1. Add `LocalizedTextMeshPro` to a TextMeshProUGUI GameObject
2. Set the `localizationKey`
3. Supports parameters for formatted text

### LocalizedDropdown

Use `LocalizedDropdown` or `LocalizeDropdownTextMeshPro` for localized dropdown menus:

```csharp
// Dropdown options automatically update when language changes
```

---

## 🔤 Arabic Text Support

The module includes built-in Arabic text shaping support. Arabic text is automatically processed when the language is set to `LanguageType.Arab`:

```csharp
// Automatically applies Arabic text shaping
LocalizationController.Language = LanguageType.Arab;
string arabicText = LocalizationController.Localize("arabic_key");
```

### Requirements for Arabic

- Use TextMeshPro for best results
- Ensure font asset supports Arabic glyphs
- No additional configuration needed

---

## 📝 Best Practices

1. **Consistent Key Naming** – Use hierarchical keys (e.g., `ui.menu.start_button`)
2. **Always Provide English** – English is used as fallback language
3. **Avoid Empty Translations** – Empty cells trigger fallback to English
4. **Test Language Switching** – Test UI with different languages for layout issues
5. **Handle Missing Keys** – Use `HasKey()` before localizing
6. **Parameter Formatting** – Use standard C# string format syntax (`{0}`, `{1}`, etc.)

---

## ⚠️ Troubleshooting

### "Translation not found" Warning

- Verify the key exists in your CSV file
- Check CSV file is referenced in LocalizationSettings
- Ensure CSV format is correct (no duplicate keys)

### "Duplicated key" Error

- Each translation key must be unique across all CSV files
- Check for duplicate entries

### "Language not found" Error

- Language name in CSV header must match `LanguageType` enum
- Check for typos (case-sensitive)

### Arabic Text Not Rendering

- Verify TextMeshPro is configured for Arabic fonts
- Ensure font asset supports Arabic glyphs
- Arabic text shaping is automatic when language is Arab

---

## 🔗 Related

- [Core Module](./Core)
- [UI Module](./UI)
- [Installation Guide](./Installation)

