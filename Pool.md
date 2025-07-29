[⬅ Back to Home](./Home)

# 🧩 Pool Module - BumiMobileCore

The **Pool** module provides a centralized, reusable, and memory-efficient object pooling system. It helps reduce instantiation overhead by reusing GameObjects, particularly useful for repeated objects like bullets, particles, effects, enemies, etc.

---

## 🚀 Key Features

- Central pool manager (`PoolManager`)
- Concrete implementation of object pooling (`Pool`)
- Auto container creation (`[POOL OBJECTS]`)
- Optional max size limitation (`capSize`)
- Supports:
    - Preloading objects
    - Reusing inactive objects
    - Returning all objects to pool
    - Clearing all instances
- Debug/error handling for edge cases

---

## 🛠️ Usage Guide

### 🏗️ Create and Register a Pool

```csharp
var bulletPool = new Pool(bulletPrefab, "BulletPool");
bulletPool.CreatePoolObjects(10); // preload objects (optional)
```

This will automatically register the pool to `PoolManager`.

---

### 🎯 Get Object from Pool

```csharp
GameObject bullet = bulletPool.GetPooledObject();
```

You can also get a specific component:

```csharp
Bullet bulletComponent = bulletPool.GetPooledComponent<Bullet>();
```

---

### ♻️ Return All Objects to Pool

```csharp
bulletPool.ReturnToPoolEverything();
```

---

### 🧼 Clear All Instances

```csharp
bulletPool.Clear(); // Warning: destroys objects!
```

---

### 🧠 PoolManager Access

```csharp
// Get pool from manager
IPool pool = PoolManager.GetPoolByName("BulletPool");
GameObject obj = pool.GetPooledObject();
```

---

### 🧩 With Default Container

If no container is specified, a default `Transform` named `[POOL OBJECTS]` will be created automatically in the scene and marked as `DontDestroyOnLoad`.

---

## ✅ Quick Snippets

```csharp
// Setup a new pool
var enemyPool = new Pool(enemyPrefab, "Enemy");
enemyPool.CreatePoolObjects(5);

// Use object
GameObject enemy = enemyPool.GetPooledObject();

// Return all enemies
enemyPool.ReturnToPoolEverything();
```

---

## 📌 Notes

- `capSize` can be enabled to restrict object creation beyond a max size.
- Object naming uses format: `"{poolName} e{index}"`.
- Automatically avoids name duplication in `PoolManager`.
- Safe error handling if prefab is missing or pool already exists.
