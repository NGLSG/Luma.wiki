# Script 生命周期

本文详细介绍 Luma Engine 中 C# 脚本的生命周期方法。

---

## 生命周期概览

```
┌─────────────────────────────────────────────────────────┐
│                    脚本实例化                            │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                     OnCreate()                          │
│                   （仅调用一次）                          │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                     OnEnable()                          │
│                  （脚本启用时调用）                        │
└─────────────────────────────────────────────────────────┘
                           │
           ┌───────────────┴───────────────┐
           │                               │
           ▼                               ▼
┌─────────────────────┐         ┌─────────────────────────┐
│   OnUpdate(dt)      │         │   物理回调              │
│   （每帧调用）        │         │   OnCollision/Trigger   │
└─────────────────────┘         └─────────────────────────┘
           │                               │
           └───────────────┬───────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    OnDisable()                          │
│                  （脚本禁用时调用）                        │
└─────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    OnDestroy()                          │
│                  （脚本销毁时调用）                        │
└─────────────────────────────────────────────────────────┘
```

---

## 初始化阶段

### OnCreate

脚本实例创建后调用一次，用于初始化。

```csharp
public override void OnCreate()
{
    // 获取组件引用
    _transform = Self.GetComponent<Transform>();
    _rigidbody = Self.GetComponent<Rigidbody2D>();
    
    // 初始化状态
    _health = MaxHealth;
    _isAlive = true;
    
    // 查找其他对象
    _gameManager = FindGameManager();
    
    Debug.Log($"{Self.Name} 初始化完成");
}
```

**适合做的事情：**
- 获取并缓存组件引用
- 初始化变量和状态
- 查找其他实体或脚本
- 注册事件监听

**注意事项：**
- 此时其他脚本可能尚未初始化
- 不要依赖其他脚本的 OnCreate 执行顺序

---

## 启用/禁用阶段

### OnEnable

脚本启用时调用。

```csharp
public override void OnEnable()
{
    Debug.Log($"{Self.Name} 已启用");
    
    // 重置状态
    _isActive = true;
    
    // 订阅事件
    EventManager.OnGamePause += HandlePause;
}
```

### OnDisable

脚本禁用时调用。

```csharp
public override void OnDisable()
{
    Debug.Log($"{Self.Name} 已禁用");
    
    // 清理状态
    _isActive = false;
    
    // 取消订阅事件
    EventManager.OnGamePause -= HandlePause;
}
```

**使用场景：**
- 对象池中对象的激活/回收
- 暂停/恢复游戏逻辑
- 事件订阅/取消订阅

---

## 更新阶段

### OnUpdate

每帧调用，是主要的游戏逻辑入口。

```csharp
public override void OnUpdate(float deltaTime)
{
    // deltaTime: 上一帧到当前帧的时间（秒）
    
    // 处理输入
    HandleInput();
    
    // 更新状态
    UpdateState(deltaTime);
    
    // 更新动画
    UpdateAnimation();
}
```

**参数说明：**
- `deltaTime`: 帧间隔时间（秒），用于帧率无关的计算

**最佳实践：**

```csharp
// ✅ 使用 deltaTime 确保帧率无关
position += velocity * deltaTime;

// ❌ 不使用 deltaTime，速度会随帧率变化
position += velocity;
```

---

## 物理回调

### 碰撞回调

```csharp
// 碰撞开始
public override void OnCollisionEnter(Entity other)
{
    Debug.Log($"与 {other.Name} 开始碰撞");
}

// 碰撞持续
public override void OnCollisionStay(Entity other)
{
    // 持续碰撞时每帧调用
}

// 碰撞结束
public override void OnCollisionExit(Entity other)
{
    Debug.Log($"与 {other.Name} 结束碰撞");
}
```

### 触发器回调

```csharp
// 进入触发器
public override void OnTriggerEnter(Entity other)
{
    if (other.Tag == "Coin")
    {
        CollectCoin();
        Scene.Destroy(other);
    }
}

// 在触发器内
public override void OnTriggerStay(Entity other)
{
    // 持续在触发器内时每帧调用
}

// 离开触发器
public override void OnTriggerExit(Entity other)
{
    Debug.Log($"离开触发区域: {other.Name}");
}
```

**碰撞 vs 触发器：**

| 类型 | 物理响应 | 使用场景 |
|------|----------|----------|
| Collision | 有 | 物理碰撞、弹跳、阻挡 |
| Trigger | 无 | 区域检测、拾取物品、传送门 |

---

## 销毁阶段

### OnDestroy

脚本销毁前调用，用于清理资源。

```csharp
public override void OnDestroy()
{
    Debug.Log($"{Self.Name} 正在销毁");
    
    // 取消订阅事件
    EventManager.OnGamePause -= HandlePause;
    
    // 释放资源
    _cachedData?.Clear();
    _cachedData = null;
    
    // 通知其他系统
    GameManager.Instance?.OnPlayerDestroyed();
}
```

**适合做的事情：**
- 取消事件订阅
- 释放托管资源
- 通知其他系统
- 保存状态（如需要）

---

## 完整示例

```csharp
using Luma.SDK;
using Luma.SDK.Components;

public class CompleteLifecycleExample : Script
{
    [Export] public float MoveSpeed = 200.0f;
    [Export] public int MaxHealth = 100;
    
    private Transform _transform;
    private Rigidbody2D _rigidbody;
    private int _health;
    private bool _isActive;
    
    // ===== 初始化 =====
    public override void OnCreate()
    {
        Debug.Log($"[{Self.Name}] OnCreate");
        
        _transform = Self.GetComponent<Transform>();
        _rigidbody = Self.GetComponent<Rigidbody2D>();
        _health = MaxHealth;
    }
    
    // ===== 启用 =====
    public override void OnEnable()
    {
        Debug.Log($"[{Self.Name}] OnEnable");
        _isActive = true;
    }
    
    // ===== 每帧更新 =====
    public override void OnUpdate(float deltaTime)
    {
        if (!_isActive) return;
        
        // 移动逻辑
        float h = 0, v = 0;
        if (Input.IsKeyPressed(Scancode.A)) h -= 1;
        if (Input.IsKeyPressed(Scancode.D)) h += 1;
        if (Input.IsKeyPressed(Scancode.W)) v -= 1;
        if (Input.IsKeyPressed(Scancode.S)) v += 1;
        
        var pos = _transform.Position;
        pos.X += h * MoveSpeed * deltaTime;
        pos.Y += v * MoveSpeed * deltaTime;
        _transform.Position = pos;
    }
    
    // ===== 碰撞 =====
    public override void OnCollisionEnter(Entity other)
    {
        Debug.Log($"[{Self.Name}] 碰撞: {other.Name}");
        
        if (other.Tag == "Enemy")
        {
            TakeDamage(10);
        }
    }
    
    public override void OnCollisionExit(Entity other)
    {
        Debug.Log($"[{Self.Name}] 碰撞结束: {other.Name}");
    }
    
    // ===== 触发器 =====
    public override void OnTriggerEnter(Entity other)
    {
        if (other.Tag == "HealthPack")
        {
            Heal(25);
            Scene.Destroy(other);
        }
    }
    
    // ===== 禁用 =====
    public override void OnDisable()
    {
        Debug.Log($"[{Self.Name}] OnDisable");
        _isActive = false;
    }
    
    // ===== 销毁 =====
    public override void OnDestroy()
    {
        Debug.Log($"[{Self.Name}] OnDestroy");
    }
    
    // ===== 辅助方法 =====
    private void TakeDamage(int damage)
    {
        _health -= damage;
        Debug.Log($"受到 {damage} 伤害，剩余生命: {_health}");
        
        if (_health <= 0)
        {
            Die();
        }
    }
    
    private void Heal(int amount)
    {
        _health = Math.Min(_health + amount, MaxHealth);
        Debug.Log($"恢复 {amount} 生命，当前生命: {_health}");
    }
    
    private void Die()
    {
        Debug.Log($"{Self.Name} 死亡");
        Scene.Destroy(Self);
    }
}
```

---

## 执行顺序

同一帧内的执行顺序：

1. 所有脚本的 `OnCreate`（首次）
2. 所有脚本的 `OnEnable`（如果启用）
3. 所有脚本的 `OnUpdate`
4. 物理模拟
5. 碰撞/触发器回调
6. 渲染

---

## 相关文档

- [[C#-脚本开发指南]]
- [[组件系统]]
- [[物理系统]]

