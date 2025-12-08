[⬅ Back to Home](./Home)

# 🏆 Leaderboard Module

The **Leaderboard** module (`com.bumimobile.leaderboard`) provides Firebase Firestore-backed leaderboards with support for global, regional, and country-specific rankings.

---

## ✨ Features

- **Firebase Firestore Integration** – Cloud-based leaderboard storage
- **Multiple Scopes** – Global, regional, and country leaderboards
- **Caching** – Local caching for improved performance
- **Save Integration** – Works seamlessly with Save module
- **Warmup Helpers** – Preload leaderboard data
- **Offline Stub Mode** – Works without Firebase (for testing)
- **Conditional Compilation** – Auto-enables with `BUMI_LEADERBOARD_HAS_FIRESTORE`

---

## 📋 Requirements

### External SDKs

1. **Firebase Core & Auth** (Required)
   - `com.google.firebase.app`
   - `com.google.firebase.auth`

2. **Firebase Firestore** (Required)
   - `com.google.firebase.firestore`

### Scripting Defines

The module automatically enables `BUMI_LEADERBOARD_HAS_FIRESTORE` when Firestore is present. If Firestore is missing, it runs in offline stub mode.

---

## 🚀 Installation

### Via Package Manager

1. Install Firebase SDKs (Core, Auth, Firestore)
2. Install Leaderboard module:
   - Open `Window ▸ Bumi Mobile Core ▸ Package Manager`
   - Find **Leaderboard** and click **Install**

### Via Manifest

```json
{
  "dependencies": {
    "com.bumimobile.leaderboard": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.leaderboard#leaderboard-v0.1.0"
  }
}
```

---

## ⚙️ Setup

### 1. Firebase Configuration

1. Set up Firebase project and enable Firestore
2. Download and add Firebase config files to your project
3. Configure Firestore security rules for leaderboard access

### 2. Firestore Structure

The module expects the following Firestore structure:

```
leaderboards/
  ├── global/
  │   └── scores/
  ├── regional/
  │   └── [region]/
  │       └── scores/
  └── country/
      └── [countryCode]/
          └── scores/
```

---

## 💻 Usage

### Submit Score

```csharp
using BumiMobile.Leaderboard;

// Submit to global leaderboard
LeaderboardManager.SubmitScore(playerName, score);

// Submit to regional leaderboard
LeaderboardManager.SubmitScore(playerName, score, region: "asia");

// Submit to country leaderboard
LeaderboardManager.SubmitScore(playerName, score, country: "ID");
```

### Fetch Leaderboard

```csharp
// Get global top 10
var globalLeaders = await LeaderboardManager.GetGlobalLeaderboard(limit: 10);

// Get regional leaderboard
var regionalLeaders = await LeaderboardManager.GetRegionalLeaderboard("asia", limit: 10);

// Get country leaderboard
var countryLeaders = await LeaderboardManager.GetCountryLeaderboard("ID", limit: 10);
```

### Display Leaderboard

```csharp
using BumiMobile.Leaderboard;

public class LeaderboardUI : MonoBehaviour
{
    public async void ShowGlobalLeaderboard()
    {
        var scores = await LeaderboardManager.GetGlobalLeaderboard(10);
        
        foreach (var entry in scores)
        {
            Debug.Log($"{entry.Rank}. {entry.PlayerName}: {entry.Score}");
        }
    }
}
```

---

## 🎯 Advanced Features

### Caching

```csharp
// Warm up cache
await LeaderboardManager.WarmupCache();

// Get from cache (if available)
var cachedScores = LeaderboardManager.GetCachedLeaderboard();
```

### Player Rank

```csharp
// Get player's current rank
var myRank = await LeaderboardManager.GetPlayerRank(playerId);
Debug.Log($"Your rank: {myRank}");
```

### Aggregates

```csharp
// Get aggregated stats
var stats = await LeaderboardManager.GetLeaderboardStats();
Debug.Log($"Total players: {stats.TotalPlayers}");
Debug.Log($"Highest score: {stats.HighestScore}");
```

---

## 📌 Notes

- Requires active internet connection for Firestore operations
- Caching reduces Firestore reads and improves performance
- Country codes should follow ISO 3166-1 alpha-2 standard (e.g., "US", "ID", "JP")
- Region naming is flexible (e.g., "asia", "europe", "americas")
- Offline stub mode allows testing without Firebase setup
- Always check for `BUMI_LEADERBOARD_HAS_FIRESTORE` before using Firestore features

---

## 🔐 Firestore Security Rules

Example security rules for leaderboards:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /leaderboards/{type}/{document=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

---

## 🔗 Related

- [Auth Module](./Auth)
- [Save Module](./Save)
- [Installation Guide](./Installation)
