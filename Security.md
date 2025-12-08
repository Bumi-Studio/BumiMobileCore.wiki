[⬅ Back to Home](./Home)

# 🔒 Security Module

The **Security** module (`com.bumimobile.security`) provides AES-256 encryption with HMAC verification for tamper-resistant save data, keeping your game data secure without extra effort.

---

## ✨ Features

- **Encrypted Saves** – `SaveCrypto.EncryptJson`/`DecryptJsonIfNeeded` wrap JSON before storage
- **AES-256-CBC Encryption** – Industry-standard encryption algorithm
- **HMAC-SHA256 Signing** – Detects tampering attempts
- **Per-Install Secrets** – Uses unique `SaveCryptoConfig` per project + player UID
- **PBKDF2 Key Derivation** – Secure key generation with 10k iterations
- **Version Tagging** – Encrypted blobs prefixed with `enc1:` for compatibility
- **Legacy Support** – Plaintext saves continue working during migration
- **Editor Tools** – Generate `SaveCryptoConfig` with one click

---

## 🚀 Installation

### Via Package Manager

1. Open `Window ▸ Bumi Mobile Core ▸ Package Manager`
2. Find **Security** and click **Install**

### Via Manifest

```json
{
  "dependencies": {
    "com.bumimobile.security": "https://github.com/Bumi-Studio/BumiMobileCore.git?path=Packages/com.bumimobile.security#security-v0.1.0"
  }
}
```

---

## ⚙️ Setup

### 1. Generate SaveCryptoConfig

1. In Unity, go to `Tools ▸ Security ▸ Generate SaveCryptoConfig`
2. This creates `Assets/Project Files/Game/Scripts/Security/SaveCryptoConfig.cs`
3. **Important:** Keep this file out of source control (add to `.gitignore`)

The config contains a random `AppSecret` unique to your project/environment.

---

## 💻 Usage

### Encrypt Save Data

```csharp
using BumiMobile.Security;

string uid = playerProfile.UserId; // Stable user identifier
string json = JsonUtility.ToJson(saveData);
string encrypted = SaveCrypto.EncryptJson(json, uid);

// Save to disk
PlayerPrefs.SetString("SaveData", encrypted);
```

### Decrypt Save Data

```csharp
string raw = PlayerPrefs.GetString("SaveData");
string json = SaveCrypto.DecryptJsonIfNeeded(raw, uid);
var saveData = JsonUtility.FromJson<MySaveData>(json);
```

### Full Save/Load Example

```csharp
using BumiMobile.Security;
using UnityEngine;

public class SecureSaveManager
{
    private string playerId = "player_12345";
    
    public void SaveGame(GameData data)
    {
        string json = JsonUtility.ToJson(data);
        string encrypted = SaveCrypto.EncryptJson(json, playerId);
        PlayerPrefs.SetString("GameData", encrypted);
        PlayerPrefs.Save();
    }
    
    public GameData LoadGame()
    {
        if (!PlayerPrefs.HasKey("GameData"))
            return new GameData();
            
        try
        {
            string raw = PlayerPrefs.GetString("GameData");
            string json = SaveCrypto.DecryptJsonIfNeeded(raw, playerId);
            return JsonUtility.FromJson<GameData>(json);
        }
        catch (System.Security.Cryptography.CryptographicException)
        {
            Debug.LogWarning("Save data corrupted or tampered! Resetting...");
            return new GameData();
        }
    }
}
```

---

## 🔐 Security Features

### Encryption Details

- **Algorithm:** AES-256-CBC
- **Key Derivation:** PBKDF2 with 10k iterations
- **MAC:** HMAC-SHA256 for integrity verification
- **IV:** Random initialization vector per encryption
- **Salt:** Derived from UID

### Format

Encrypted saves use the format:
```
enc1:<base64-encrypted-data>
```

Plaintext saves (legacy) have no prefix and are returned as-is.

---

## 📌 Best Practices

1. **Stable UID:** Always use a non-empty, stable user ID (device ID or authenticated user ID)
2. **Secret Rotation:** Only rotate `AppSecret` when you want to invalidate all existing saves
3. **Error Handling:** Catch `CryptographicException` for corrupted/tampered data
4. **Gitignore:** Never commit `SaveCryptoConfig.cs` to version control
5. **Per-Environment:** Generate different configs for dev/staging/production

---

## 🧩 Integration with Other Modules

### With Save Module

```csharp
using BumiMobile.Save;
using BumiMobile.Security;

// Encrypt before saving
string json = SaveSystem.SerializeData(gameData);
string encrypted = SaveCrypto.EncryptJson(json, userId);
SaveSystem.WriteToDisk(encrypted);
```

### With FullSerializer

```csharp
using FullSerializer;
using BumiMobile.Security;

var serializer = new fsSerializer();
fsData data;
serializer.TrySerialize(typeof(GameData), gameData, out data);
string json = fsJsonPrinter.CompressedJson(data);
string encrypted = SaveCrypto.EncryptJson(json, userId);
```

---

## ⚠️ Important Notes

- **UID Required:** `DecryptJsonIfNeeded` needs the same UID used during encryption
- **Platform Consistency:** UIDs must be consistent across app sessions
- **Data Loss:** Changing `AppSecret` or UID will make old saves unreadable
- **Legacy Migration:** Old plaintext saves automatically work without changes

---

## 🔗 Related

- [Save Module](./Save)
- [FullSerializer Module](./FullSerializer)
- [Core Module](./Core)
