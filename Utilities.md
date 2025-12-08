[⬅ Back to Home](./Home)

# 🛠️ Utilities Module

The **Utilities** module (`com.bumimobile.utilities`) provides a collection of shared helper functions and utilities used across multiple Bumi Mobile modules.

---

## ✨ Features

- **Extension Methods** – Useful extensions for common Unity types
- **Helper Functions** – Commonly needed utility functions
- **Type Conversions** – Safe type conversion helpers
- **String Utilities** – String manipulation and formatting
- **Collection Helpers** – Array and list manipulation utilities
- **Shared Constants** – Common constants used by modules

---

## 🚀 Installation

### Via Package Manager

1. Open `Window ▸ Bumi Mobile Core ▸ Package Manager`
2. Find **Utilities** and click **Install**

### Via Manifest

```json
{
  "dependencies": {
    "com.bumimobile.utilities": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.utilities#utilities-v0.1.0"
  }
}
```

---

## 💻 Common Utilities

### Extension Methods

```csharp
using BumiMobile.Utilities;

// Transform extensions
transform.ResetLocal();  // Reset position, rotation, scale
transform.SetX(5f);      // Set only X position
transform.AddY(2f);      // Add to Y position

// GameObject extensions
gameObject.SetLayerRecursively(LayerMask.NameToLayer("UI"));
var component = gameObject.GetOrAddComponent<Rigidbody>();

// String extensions
string text = "hello world";
string capitalized = text.ToTitleCase();  // "Hello World"
bool isValid = email.IsValidEmail();
```

### Collection Helpers

```csharp
using BumiMobile.Utilities;

// Random element from list
var randomItem = myList.GetRandom();

// Shuffle list
myList.Shuffle();

// Safe access
var item = myList.GetSafe(index);  // Returns default if out of range

// Remove random
var removed = myList.RemoveRandom();
```

### Type Conversion

```csharp
using BumiMobile.Utilities;

// Safe enum parsing
LanguageType lang = "English".ToEnum<LanguageType>();
LanguageType langSafe = "Invalid".ToEnum(LanguageType.English);  // Returns default

// Number formatting
int number = 1234567;
string formatted = number.ToShortString();  // "1.2M"
```

### Color Utilities

```csharp
using BumiMobile.Utilities;

// Hex to Color
Color color = ColorUtility.FromHex("#FF5733");

// Color with alpha
Color transparent = color.WithAlpha(0.5f);

// Random color
Color randomColor = ColorUtility.RandomColor();
```

---

## 📚 Available Utilities

### Extension Classes

- `TransformExtensions` – Transform manipulation helpers
- `GameObjectExtensions` – GameObject utilities
- `StringExtensions` – String manipulation
- `ListExtensions` – List and array helpers
- `ColorExtensions` – Color manipulation
- `Vector3Extensions` – Vector3 utilities

### Helper Classes

- `MathHelper` – Math utility functions
- `TimeHelper` – Time and date formatting
- `FileHelper` – File system operations
- `PlatformHelper` – Platform detection utilities

---

## 🎯 Practical Examples

### Safe Component Access

```csharp
// Get or add component
var rigidbody = gameObject.GetOrAddComponent<Rigidbody>();

// Try get component from parent
if (transform.TryGetComponentInParent<Canvas>(out var canvas))
{
    // Use canvas
}
```

### Random Utilities

```csharp
// Random from weighted list
var item = RandomHelper.WeightedRandom(items, weights);

// Random bool with probability
bool shouldSpawn = RandomHelper.Chance(0.75f);  // 75% chance

// Random point in bounds
Vector3 randomPos = RandomHelper.InsideBounds(bounds);
```

### Time Formatting

```csharp
// Format seconds to time string
int seconds = 125;
string time = TimeHelper.FormatTime(seconds);  // "02:05"

// Countdown format
string countdown = TimeHelper.FormatCountdown(seconds);  // "2m 5s"
```

---

## 📌 Notes

- Utilities module is a dependency for many other Bumi Mobile modules
- Extensions are in the `BumiMobile.Utilities` namespace
- All utilities are designed to be lightweight and performant
- Core module includes its own utilities; this module provides additional shared helpers

---

## 🔗 Related

- [Core Module](./Core)
- All other Bumi Mobile modules depend on Utilities for shared functionality
