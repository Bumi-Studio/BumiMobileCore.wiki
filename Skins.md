[⬅ Back to Home](./Home)

# 🎨 Skins Module - BumiMobileCore

The **Skins** module provides a flexible and extensible system to manage unlockable and selectable skins (characters, themes, models, etc.) in your game. It supports saving, global skin rules, UI selection, and reward-based unlocking.

---

## 🚀 Key Features

- Abstract & generic architecture (works with any data type)
- `SkinController`: central controller to manage active/available skins
- `SkinsHandler`: coordinates save, apply, and notify behavior
- Save integration using `SkinSave` and `SkinGlobalSave`
- Compatible with reward system via `SkinReward`
- Editor attributes for previewing and selecting skins
- Generic database and interface system for customization

---

## 🛠️ Usage Guide

### 1️⃣ Define Your Skin Data

```csharp
public class CharacterSkin : AbstractSkinData
{
    public Sprite icon;
    public GameObject characterPrefab;
}
```

Create a ScriptableObject that inherits from `AbstractSkinDatabase<T>`:

```csharp
[CreateAssetMenu(menuName = "Database/CharacterSkinDB")]
public class CharacterSkinDatabase : AbstractSkinDatabase<CharacterSkin> {}
```

---

### 2️⃣ Assign Database to Controller

Attach `SkinController` to a GameObject and assign your skin database.

```csharp
public class CharacterSkinManager : MonoBehaviour
{
    public SkinController controller;

    private void Start()
    {
        controller.Initialize();
        controller.ApplySelectedSkin();
    }
}
```

---

### 3️⃣ Saving and Applying Skins

The system uses `SkinSave` (per skin unlock status) and `SkinGlobalSave` (for selected skin).

```csharp
controller.UnlockSkin("ninja");
controller.SelectSkin("ninja");
```

Skin status is saved automatically via `SaveController`.

---

### 4️⃣ Skin via Reward

You can connect skin unlocks to the Reward system:

```csharp
public class NinjaSkinReward : SkinReward
{
    public override string TargetSkinId => "ninja";
}
```

Attach `NinjaSkinReward` as a `Reward` to your `RewardsHolder` or `TimerRewardsHolder`.

---

## ✅ Quick Snippets

```csharp
if (controller.IsUnlocked("samurai"))
{
    controller.SelectSkin("samurai");
}
```

```csharp
var current = controller.SelectedSkin; // returns the selected ISkinData
```

---

## 📌 Notes

- All skins must have a unique `ID`
- `SkinSave` and `SkinGlobalSave` are saved using the Save module
- Use `[SkinPicker]` and `[SkinPreview]` in custom UI or inspectors
- Compatible with Reward Module out of the box
