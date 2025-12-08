[⬅ Back to Home](./Home)

# 📦 FullSerializer Module

The **FullSerializer** module (`com.bumimobile.fullserializer`) provides a battle-tested JSON serialization system for Unity with support for complex save graphs, Unity types, and cyclic references.

---

## ✨ Features

- **Comprehensive Serializer** – `fsSerializer`, `fsData`, and converter pipeline
- **Unity Type Support** – Built-in converters for `Vector3`, `Color`, `AnimationCurve`, GUI styles, and more
- **Cycles & Inheritance** – Handles object graphs with references, polymorphic fields, and versioning
- **Compact JSON** – `fsJsonPrinter.CompressedJson` for small payloads
- **Debug-Friendly** – `PrettyJson` available for readable output
- **Bumi Integration** – Distributed as UPM package with proper asmdefs

---

## 🚀 Installation

### Via Package Manager

1. Open `Window ▸ Bumi Mobile Core ▸ Package Manager`
2. Find **FullSerializer** and click **Install**

### Via Manifest

```json
{
  "dependencies": {
    "com.bumimobile.fullserializer": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.fullserializer#fullserializer-v0.1.0"
  }
}
```

---

## 💻 Usage

### Basic Serialization

```csharp
using FullSerializer;

var serializer = new fsSerializer();

// Serialize
fsData data;
serializer.TrySerialize(saveData.GetType(), saveData, out data).AssertSuccessWithoutWarnings();
string json = fsJsonPrinter.CompressedJson(data);

// Deserialize
var parsed = fsJsonParser.Parse(json);
object boxed = null;
serializer.TryDeserialize(parsed, typeof(MySaveData), ref boxed).AssertSuccessWithoutWarnings();
var restored = (MySaveData)boxed;
```

### Pretty JSON for Debugging

```csharp
string prettyJson = fsJsonPrinter.PrettyJson(data);
Debug.Log(prettyJson);
```

### Custom Unity Types

```csharp
// Unity types are automatically supported
public class GameData
{
    public Vector3 playerPosition;
    public Color teamColor;
    public AnimationCurve speedCurve;
}
```

---

## 🔧 Advanced

### Custom Converters

Create custom converters for your own types:

```csharp
using FullSerializer;

public class MyCustomConverter : fsConverter
{
    public override bool CanProcess(Type type)
    {
        return type == typeof(MyCustomType);
    }

    public override fsResult TrySerialize(object instance, out fsData serialized, Type storageType)
    {
        // Custom serialization logic
        serialized = new fsData();
        return fsResult.Success;
    }

    public override fsResult TryDeserialize(fsData data, ref object instance, Type storageType)
    {
        // Custom deserialization logic
        return fsResult.Success;
    }
}
```

Register it:

```csharp
serializer.AddConverter(new MyCustomConverter());
```

---

## 📌 Notes

- Source kept close to upstream FullSerializer with minimal changes
- Namespace: `FullSerializer`
- Works seamlessly with [Save Module](./Save) for persistent data
- Can be used with [Security Module](./Security) for encrypted saves
- Custom converters should be in `FullSerializer.Internal.DirectConverters` namespace
- For complex graphs, cyclic references are automatically handled

---

## ✅ Integration with Save System

```csharp
using BumiMobile.Save;
using FullSerializer;

public class SaveManager
{
    private fsSerializer serializer = new fsSerializer();
    
    public void SaveGame(GameData data)
    {
        fsData fsData;
        serializer.TrySerialize(typeof(GameData), data, out fsData);
        string json = fsJsonPrinter.CompressedJson(fsData);
        
        // Use with Save module
        PlayerPrefs.SetString("GameData", json);
    }
    
    public GameData LoadGame()
    {
        string json = PlayerPrefs.GetString("GameData");
        var parsed = fsJsonParser.Parse(json);
        object boxed = null;
        serializer.TryDeserialize(parsed, typeof(GameData), ref boxed);
        return (GameData)boxed;
    }
}
```

---

## 🔗 Related

- [Save Module](./Save)
- [Security Module](./Security)
- [Core Module](./Core)
