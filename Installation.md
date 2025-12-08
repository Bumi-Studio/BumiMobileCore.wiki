[⬅ Back to Home](./Home)

# 📥 Installation Guide

This guide covers how to install BumiMobileCore packages in your Unity project.

---

## 🎯 Quick Start

BumiMobileCore uses Unity's Package Manager with Git-based dependencies. Install the [Core](./Core) package first, then add other modules as needed.

---

## ✅ Option A – Built-in Package Manager (Recommended)

The easiest way to install and manage modules.

### 1. Install Core Package

First, add Core manually to your `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.bumimobile.core": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.core#core-v0.2.0"
  }
}
```

### 2. Use Package Manager UI

1. Open Unity
2. Go to `Window ▸ Bumi Mobile Core ▸ Package Manager`
3. Browse available modules
4. For each module you want:
   - Select the desired version/tag (e.g., `audio-v0.3.0`, `main`, `dev`)
   - Click **Install** or **Update**

The Package Manager uses Unity's Package Manager API and automatically updates `Packages/manifest.json`.

### 3. Already Installed Modules

- Modules already installed show their current version
- You can update by selecting a different version and clicking **Update**
- Cannot reinstall the same version (change version first)

---

## ⚙️ Option B – Manual Manifest Installation

For manual control or automation scripts.

### Add Dependencies

Edit `Packages/manifest.json` directly:

```json
{
  "dependencies": {
    "com.bumimobile.core": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.core#core-v0.2.0",
    "com.bumimobile.audio": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.audio#audio-v0.3.0",
    "com.bumimobile.localization": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.localization#localization-v0.1.2",
    "com.bumimobile.ui": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.ui#ui-v0.5.0"
  }
}
```

### Version Control

- Save the file and Unity will automatically resolve packages
- Keep `Packages/packages-lock.json` under version control
- This ensures teammates get identical package versions

---

## 🔌 SDK-Backed Modules

Some modules require external SDKs that Unity won't install automatically.

### Auth Module

**Requirements:**
- Firebase Core & Auth (`com.google.firebase.app`, `com.google.firebase.auth`)
- Google Play Games v2 (`com.google.play.games`) – Optional, for Android

**Setup:**
1. Install Firebase SDKs via Unity Package Manager
2. Add scripting defines in `Project Settings ▸ Player ▸ Scripting Define Symbols`:
   - `BUMI_AUTH_HAS_FIREBASE` (Required)
   - `BUMI_AUTH_HAS_GPGS` (Optional)

[→ More details in Auth Module](./Auth)

### Leaderboard Module

**Requirements:**
- Firebase Core & Auth (`com.google.firebase.app`, `com.google.firebase.auth`)
- Firebase Firestore (`com.google.firebase.firestore`)

**Setup:**
1. Install Firebase SDKs
2. The module auto-enables `BUMI_LEADERBOARD_HAS_FIRESTORE`
3. Without Firestore, runs in offline stub mode

[→ More details in Leaderboard Module](./Leaderboard)

---

## 📦 Available Modules

### Core Package
- `com.bumimobile.core` – **Required** for all other packages

### Framework Modules
- `com.bumimobile.audio` – Audio management
- `com.bumimobile.auth` – Firebase Auth + Google Play Games
- `com.bumimobile.currency` – Currency system
- `com.bumimobile.defines` – Scripting defines
- `com.bumimobile.fullserializer` – JSON serialization
- `com.bumimobile.haptic` – Haptic feedback
- `com.bumimobile.leaderboard` – Firebase leaderboards
- `com.bumimobile.localization` – Multi-language support
- `com.bumimobile.monetization` – Ads + IAP
- `com.bumimobile.nativeshare` – Mobile sharing
- `com.bumimobile.pool` – Object pooling
- `com.bumimobile.pushnotification` – Push notifications
- `com.bumimobile.reward` – Reward system
- `com.bumimobile.save` – Save system
- `com.bumimobile.security` – Encryption
- `com.bumimobile.skins` – Skin system
- `com.bumimobile.ui` – UI components
- `com.bumimobile.utilities` – Helper utilities

---

## 🏷️ Version Tags

Modules use Git tags for versioning:

- `core-v0.2.0` – Stable Core version 0.2.0
- `audio-v0.3.0` – Stable Audio version 0.3.0
- `main` – Latest stable branch
- `dev` – Development branch (unstable)

Always prefer tagged versions for production projects.

---

## 🔄 Updating Modules

### Via Package Manager UI

1. Open `Window ▸ Bumi Mobile Core ▸ Package Manager`
2. Select the module to update
3. Choose new version from dropdown
4. Click **Update**

### Manually

Edit the version tag in `Packages/manifest.json`:

```json
"com.bumimobile.audio": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.audio#audio-v0.4.0"
```

---

## ❓ Troubleshooting

### Package Not Resolving

- Check internet connection
- Verify Git is installed and accessible
- Clear Package Manager cache: `Window ▸ Package Manager ▸ Settings ▸ Reset Packages`

### Missing Dependencies

- Ensure Core package is installed first
- Check that all required SDKs are installed (for Auth/Leaderboard)
- Verify scripting defines are correctly set

### Version Conflicts

- Use `packages-lock.json` to lock versions
- Update Core package first, then dependent modules
- Check changelog for breaking changes

---

## 📚 Next Steps

After installation:

1. [Set up your project structure](./Project-Setup)
2. Configure Core Settings
3. Explore individual [module documentation](./Home)

---

## 🔗 Related

- [Project Setup](./Project-Setup)
- [Core Module](./Core)
- [Home](./Home)
