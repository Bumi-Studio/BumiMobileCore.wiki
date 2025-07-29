# 🧩 Reward Module - BumiMobileCore

The **Reward** module is a flexible reward system that allows grouping and applying multiple rewards through a central handler. It supports extension via abstract base classes and works seamlessly with buttons, IAP, ads, or timers.

---

## 🚀 Key Features

- Base class `Reward` for all reward logic
- `RewardsHolder` manages and triggers multiple `Reward` components
- `TimerRewardsHolder` implements cooldown-based reward claim
- Built-in UnityEvent support (`rewardReceived`)
- Supports:
    - Custom rewards (coins, no ads, items, etc.)
    - Automatic disabling of rewards if no longer applicable
    - Save integration via timer system
    - UI timer feedback via `TextMeshPro`

---

## 📁 Folder Structure

```
Reward/
├── Reward.cs                # Base class for all reward logic
├── RewardsHolder.cs         # Component that manages multiple rewards
├── TimerRewardsHolder.cs    # Special holder that uses a countdown timer
```

---

## 🛠️ Usage Guide

### 🧱 Create a Reward

Extend the base class `Reward`:

```csharp
public class CoinReward : Reward
{
    public int amount = 100;

    public override void ApplyReward()
    {
        CurrencyController.Add(CurrencyType.Coin, 50);
    }

    public override bool CheckDisableState()
    {
        return false; // or logic to disable this reward
    }
}
```

---

### 🎁 Assign Rewards to a Holder

Attach multiple `Reward` components to a GameObject with a `RewardsHolder`:

```csharp
public class FreeGiftButton : RewardsHolder
{
    private void Start()
    {
        InitializeComponents();
    }

    public void Claim()
    {
        ApplyRewards();
    }
}
```

---

### ⏲️ Timer-Based Rewards

Use `TimerRewardsHolder` for cooldown-based rewards (like "Claim every X minutes"):

```csharp
// In the Inspector:
// - Assign button and TMP_Text
// - Set timer duration in minutes
// - Attach one or more Reward components

// At runtime:
bool isReady = myTimerRewardsHolder.IsAvailable();
```

---

### 🧪 Example Setup

1. Create an empty GameObject: `DailyRewardButton`
2. Add `TimerRewardsHolder` component
3. Add a `CoinReward` component (extends `Reward`)
4. Assign UI Button & TMP Text to `TimerRewardsHolder`
5. Set `timerDurationInMinutes` (e.g., 1440 for daily)

---

## ✅ Quick Snippets

```csharp
public class NoAdsReward : Reward
{
    public override void ApplyReward()
    {
        PlayerPrefs.SetInt("NoAds", 1);
    }

    public override bool CheckDisableState()
    {
        return PlayerPrefs.GetInt("NoAds", 0) == 1;
    }
}
```

```csharp
TimerRewardsHolder timerReward = GetComponent<TimerRewardsHolder>();
if (timerReward.IsAvailable())
{
    // Can claim
}
```

---

## 📌 Notes

- `Reward` is an abstract MonoBehaviour and must be attached to a GameObject
- `RewardsHolder` caches and manages all `Reward` components on the same object
- `rewardReceived` event is triggered after all rewards are applied
- `TimerRewardsHolder` uses binary-encoded `DateTime` and `SimpleLongSave` (requires Save module)

