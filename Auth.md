[⬅ Back to Home](./Home)

# 🔐 Auth Module

The **Auth** module (`com.bumimobile.auth`) provides Firebase Authentication integration with optional Google Play Games v2 sign-in support for Android.

---

## ✨ Features

- **Firebase Authentication** – Email, anonymous, and custom auth methods
- **Google Play Games v2** – Android-native Google sign-in integration
- **Conditional Compilation** – Uses scripting defines to enable/disable features
- **Auto-initialization** – Integrates with BumiMobile's initializer system
- **Cross-platform** – Works on iOS and Android

---

## 📋 Requirements

### External SDKs

1. **Firebase Core & Auth** (Required)
   - `com.google.firebase.app`
   - `com.google.firebase.auth`

2. **Google Play Games v2** (Optional, Android only)
   - `com.google.play.games`

### Scripting Defines

After installing the required SDKs, add these defines to `Project Settings > Player > Scripting Define Symbols`:

- `BUMI_AUTH_HAS_FIREBASE` (Required)
- `BUMI_AUTH_HAS_GPGS` (Optional, for Google Play Games support)

---

## 🚀 Installation

### Via Package Manager

1. Install Firebase SDKs via Unity Package Manager
2. Install Google Play Games v2 (optional, for Android)
3. Add scripting defines as mentioned above
4. Install Auth module:
   - Open `Window ▸ Bumi Mobile Core ▸ Package Manager`
   - Find **Auth** and click **Install**

### Via Manifest

```json
{
  "dependencies": {
    "com.bumimobile.auth": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.auth#auth-v0.1.0"
  }
}
```

---

## ⚙️ Setup

### 1. Firebase Configuration

1. Create a Firebase project at [firebase.google.com](https://firebase.google.com)
2. Download `google-services.json` (Android) and `GoogleService-Info.plist` (iOS)
3. Place them in your Unity project as per Firebase documentation

### 2. Google Play Games (Optional)

1. Set up Google Play Console and OAuth credentials
2. Configure Play Games Services in Firebase console
3. Ensure `BUMI_AUTH_HAS_GPGS` define is added

---

## 💻 Usage

### Initialize Authentication

The Auth module auto-initializes through the initializer system. No manual setup required.

### Sign In with Firebase

```csharp
using BumiMobile.Auth;
using Firebase.Auth;

// Anonymous sign-in
await FirebaseAuth.DefaultInstance.SignInAnonymouslyAsync();

// Email/password sign-in
await FirebaseAuth.DefaultInstance.SignInWithEmailAndPasswordAsync(email, password);
```

### Sign In with Google Play Games (Android)

```csharp
#if BUMI_AUTH_HAS_GPGS
using GooglePlayGames;
using GooglePlayGames.BasicApi;

PlayGamesPlatform.Activate();
PlayGamesPlatform.Instance.Authenticate(success =>
{
    if (success == SignInStatus.Success)
    {
        Debug.Log("Google Play Games sign-in successful!");
        // Get auth code and exchange with Firebase
    }
});
#endif
```

---

## 📌 Notes

- Always check for `BUMI_AUTH_HAS_FIREBASE` before using Firebase auth features
- Google Play Games only works on Android builds
- iOS uses Firebase's native Google Sign-In (different from Play Games)
- Test authentication flows on actual devices, not just the editor

---

## 🔗 Related

- [Installation Guide](./Installation)
- [Defines Module](./Defines)
- [Core Module](./Core)
