[⬅ Back to Home](./Home)

# 🧩 Defines Module

The `Defines` module provides a custom attribute `[Define]` to mark classes or systems that should only be recognized or registered when a specific `#define` symbol is active.

This is useful for managing optional modules, conditional compilation, or editor-only systems based on active scripting symbols.

---

## ✅ Features
- 🎯 Attribute-based define control for cleaner modular code
- 🔒 Avoids unnecessary component registration if symbol is not defined
- 🧱 Supports assembly filtering (if needed)
---

## ⚙️ Usage

### 1. Add `[Define("SYMBOL_NAME")]` to any class:

```csharp
[Define("ENABLE_CUSTOM_MODULE")]
public class MyCustomModule : MonoBehaviour
{
    // This class will only be recognized when ENABLE_CUSTOM_MODULE is defined
}
```

### 2. Optionally, filter by assembly:
```csharp
   [Define("ENABLE_DEV_TOOLS", assemblyType: "Editor")]
   public class DevToolsModule { ... }
```

## 📝 Notes
- You still need to define the symbol manually in Project Settings > Player > Other Settings > Scripting Define Symbols
- This is not automatic conditional compilation — it depends on how your system reads or reflects this attribute
- Often used with custom Initializer, ModuleLoader, or editor-only scanners