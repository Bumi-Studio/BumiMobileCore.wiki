[⬅ Back to Home](./Home)

# 🎞️ Tween Module - BumiMobileCore

> **Note:** Tween is now part of the [Core](./Core) package (`com.bumimobile.core`).

The **Tween** module is a lightweight and extensible tweening system for Unity. It allows smooth value interpolation and animations using custom easing functions and a modular design. It's ideal as a customizable, DOTween-like alternative.

---

## 🚀 Key Features

- Lightweight, DOTween-inspired animation engine
- Tween via simple extension methods (`transform.DoMoveX`, `canvasGroup.DoFade`, etc.)
- Group tweens using `TweensHolder`
- Custom tween cases with `TweenCase`, `TweenCaseCollection`
- Fully extensible system (add custom easing, behaviors, sequences)
- Built-in Unity Editor support (via `Editor/`)
- Auto-init via `TweenInitModule`

---

## 🛠️ Usage Guide

### 🧱 Simple Tween with Extension

```csharp
transform.DoMoveX(0.5f, 100f, () => {
    Debug.Log("Tween complete!");
});
```

```csharp
canvasGroup.DoFade(1f, 0.2f);
transform.DoScale(Vector3.one * 1.5f, 0.4f);
```

All extension methods are in `TweenExtension.cs`.

---

### 🧩 Group Tweens with TweensHolder

Attach multiple `Tween` or `TweenCase` to a GameObject and group them via `TweensHolder`.

```csharp
public class ButtonTweenGroup : TweensHolder
{
    void Start()
    {
        Initialize();
        PlayAll();
    }
}
```

---

### 🗂️ TweenCase & Collections

For reusable or editor-configured tweens, use `TweenCase`:

```csharp
TweenCase scaleUp = new TweenCase();
scaleUp.Setup(() => transform.localScale, v => transform.localScale = v, Vector3.one * 2, 0.4f);
scaleUp.Play();
```

Or define them in inspector via `TweenCaseCollection`.

---

## ✅ Quick Snippets

```csharp
// Fade UI
canvasGroup.DoFade(0, 0.3f);

// Move on Y
transform.DoMoveY(1f, 0.5f);

// Scale with callback
transform.DoScale(Vector3.one * 2f, 0.4f, () => Debug.Log("Done!"));
```

---

## 📌 Notes

- Tween extensions require `TweenInitModule` to be present in scene or called once
- Custom easing can be added via `EasingFunction` in the `Easing/` folder
- Tween objects are managed and updated via static update loop (no coroutine)
- Works well with UI and GameObjects alike
- `TweensHolder` lets you combine multiple tweens for one-time play or sequences

