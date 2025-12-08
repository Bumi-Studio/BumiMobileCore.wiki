[⬅ Back to Home](./Home)

# 🎯 Core Package

The **Core** package (`com.bumimobile.core`) is the foundation of BumiMobileCore. It ships with essential editor tooling, inspectors, tween utilities, initializer helpers, and custom editor styles.

> All Bumi Mobile modules depend on Core. It's installed by default and provides the base functionality for the entire framework.

---

## ✨ Features

- **Custom Inspector Extensions** – Enhanced property drawers and editor utilities
- **Tween System** – Lightweight tweening for animations and transitions
- **Initializer Framework** – Automatic project bootstrap and initialization
- **Editor Styles** – Consistent custom editor UI across all modules
- **Shared Utilities** – Common helper functions used by all modules

---

## 📦 What's Included

### Inspector Extensions
Custom inspectors and property drawers that make Unity's editor more powerful and user-friendly.

[→ Learn more about Inspector](./Inspector)

### Tween Utilities
Lightweight tweening system for smooth animations without external dependencies.

[→ Learn more about Tween](./Tween)

### Initializer System
Automatic initialization framework that ensures your project's base systems are set up correctly.

[→ Learn more about Initializer](./Initializer)

---

## 🚀 Installation

Core is automatically installed when you add any Bumi Mobile module. To install it directly:

### Via Package Manager

1. Open `Window ▸ Bumi Mobile Core ▸ Package Manager`
2. Find **Core** in the list
3. Select desired version/tag (e.g., `core-v0.2.0`)
4. Click **Install**

### Via Manifest

Add to `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.bumimobile.core": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.core#core-v0.2.0"
  }
}
```

---

## ⚙️ Core Settings

After installation, a `Core Settings.asset` file is automatically created at:
```
Assets/Bumi Mobile Core/Core Settings.asset
```

Use this asset to configure:
- Project folder structure
- Initializer behavior
- Default module settings
- Editor preferences

---

## 🧠 Notes

- Core is a **required dependency** for all other Bumi Mobile packages
- Tween, Inspector, and Initializer features were previously standalone modules but are now integrated into Core
- Core provides base classes and interfaces that other modules extend
- Always keep Core updated to the latest compatible version

---

## 📚 Related Documentation

- [Inspector Extensions](./Inspector)
- [Tween System](./Tween)
- [Initializer Framework](./Initializer)
- [Project Setup](./Project-Setup)
