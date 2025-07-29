[⬅ Back to Home](./Home)

# 🧩 NativeShare Module - BumiMobileCore

The **NativeShare** module allows you to share text, images, and files using the device's native sharing system (Android and iOS). It's useful for inviting friends, sharing achievements, or promoting the app through social media and messaging apps.

---

## 🚀 Features

- Share plain text
- Share images (Texture2D or file path)
- Share files (any file type)
- Native support for:
    - **Android** via `NativeShare.aar`
    - **iOS** via `NativeShare.mm`
- Optional callback for share result (success, cancel, etc.)
- Automatic post-processing on build

---

## 🛠️ Usage Guide

### 📤 Share Text

```csharp
new NativeShare()
    .SetSubject("Check this out!")
    .SetText("Play this game with me!")
    .Share();
```

---

### 🖼️ Share Image

```csharp
NativeShare nativeShare = new NativeShare();
nativeShare.AddFile(imagePath); // Full path to image file
nativeShare.SetText("Look at this screenshot!");
nativeShare.Share();
```

You can also save `Texture2D` to file first, then share.

---

### 📦 Share Any File

```csharp
new NativeShare()
    .AddFile("/path/to/file.pdf")
    .SetText("Here's the document!")
    .SetSubject("Document Share")
    .Share();
```

---

### 🔁 Callback on Share Result

```csharp
new NativeShare()
    .SetText("Share this!")
    .SetCallback((result, shareTarget) =>
    {
        Debug.Log("Share Result: " + result);
        Debug.Log("Shared via: " + shareTarget);
    })
    .Share();
```

Possible results:
- `Success`
- `Canceled`
- `NotShared`

---

## ⚙️ Build Process

No manual setup required. The module includes a post-process script (`NSPostProcessBuild.cs`) to automatically:
- Add permissions
- Handle platform-specific adjustments

---

## 🧪 Notes

- On **iOS**, make sure you’ve enabled sharing-related permissions in your Xcode project if needed.
- On **Android**, ensure `READ_EXTERNAL_STORAGE` permission is granted if you're sharing files.
- The `NativeShare.aar` contains the native bridge code.

---

## ✅ Quick Snippets

```csharp
// Share score with image
NativeShare share = new NativeShare();
share.AddFile(Application.persistentDataPath + "/screenshot.png");
share.SetText("I just scored 9999! Can you beat me?");
share.SetSubject("My Score");
share.Share();
```
