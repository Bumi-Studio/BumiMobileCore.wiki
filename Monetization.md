[⬅ Back to Home](./Home)

# 🧩 Monetization Module - BumiMobileCore

The **Monetization** module provides a modular and unified system for handling in-game monetization, including **advertisements** and **in-app purchases (IAP)**. It supports multiple ad providers, reward-based ads, and an extensible IAP setup with optional dummy modes for testing.

---

## 🚀 Key Features

### 📺 Advertisements
- Supports **Banner**, **Interstitial**, and **Rewarded Ads**
- Plug-and-play support for multiple ad networks:
    - Google AdMob
    - Unity Ads
    - IronSource (LevelPlay)
    - Dummy (for testing)
- Auto IDFA request (iOS) and UMP compliance (GDPR/CCPA)
- Centralized configuration via `AdsSettings`
- Reward callbacks via `AdsRewardsHolder` or direct delegate

### 🛒 In-App Purchases (IAP)
- Supports **Consumable** and **Non-Consumable** products
- Simple setup using `IAPSettings` and `ProductData`
- Reward system via `IAPRewardsHolder`
- Unity IAP & Dummy IAP wrapper support
- Ready-to-use `IAPButton` component for UI

---

## 🛠️ Usage Guide

### 📺 Show Ads

```csharp
using BumiMobile.Monetization;

AdsManager.ShowAd(AdType.Interstitial);
AdsManager.ShowRewardedAd("reward_key");
```

---

### 🎯 Rewarded Ads with Callback

You can use the optional `onComplete` callback when showing rewarded ads:

```csharp
AdsManager.ShowRewardedAd("reward_key", onComplete: success =>
{
    if (success)
    {
        Debug.Log("User watched the ad completely.");
        // Custom reward logic here
    }
    else
    {
        Debug.Log("Ad skipped or failed.");
    }
});
```

- `reward_key` is matched in `AdsRewardsHolder`
- `onComplete` gives flexibility if you want to handle reward logic directly without subclassing

---

### 🎁 Ads Reward Handler

```csharp
public class MyRewards : AdsRewardsHolder
{
    public override void OnRewardReceived(string rewardKey)
    {
        if (rewardKey == "coin_reward")
            CurrencyManager.AddCoins(100);
    }
}
```

---

### 🛒 Buy IAP Product

```csharp
IAPManager.BuyProduct("remove_ads");
```

---

### 🎁 IAP Reward Handler

```csharp
public class MyIAPRewards : IAPRewardsHolder
{
    public override void OnPurchaseComplete(string productId)
    {
        if (productId == "coin_pack_1")
            CurrencyManager.AddCoins(1000);
    }
}
```

---

### 🧩 Use IAPButton (UI)

- Drag `IAPButton` prefab into your UI
- Set the Product ID and Purchase Type in the Inspector

---

## 🧠 Initialization

All systems are auto-initialized via `MonetizationInitModule`.

If you use `Initializer`, you don't need to manually call any setup code.

---

## 🧪 Testing with Dummy Mode

Enable **Dummy Mode** from `AdsSettings` or `IAPSettings` to simulate ads and purchases without real SDKs.  
Great for development & testing environments.

---

## ✅ Quick Snippets

```csharp
// Check and show rewarded ad
if (AdsManager.IsRewardedAvailable)
{
    AdsManager.ShowRewardedAd("coin_reward");
}

// Buy product via button
IAPManager.BuyProduct("premium_bundle");
```

---

## 📌 Notes

- Make sure to set up SDK keys and platforms correctly per ad provider.
- You can mix and match providers (e.g., AdMob for banners, Unity Ads for rewarded).
- Reward keys are string-based and must be defined consistently.
