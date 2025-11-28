# C# 脚本开发指南

本指南介绍如何使用 C# 脚本在 Luma Engine 中构建游戏逻辑。

---

## 快速入门

### 创建脚本

所有游戏脚本都需要继承 `Script` 基类：

```csharp
using Luma.SDK;
using Luma.SDK.Components;

namespace GameScripts
{
    public class PlayerController : Script
    {
        [Export] public float MoveSpeed = 5.0f;
        
        private Transform _transform;
        
        public override void OnCreate()
        {
            _transform = Self.GetComponent<Transform>();
            Debug.Log($"玩家脚本已创建: {Self.Name}");
        }
        
        public override void OnUpdate(float deltaTime)
        {
            if (_transform == null) return;
            
            Vector2 movement = Vector2.Zero;
            if (Input.IsKeyPressed(Scancode.W)) movement.Y -= 1;
            if (Input.IsKeyPressed(Scancode.S)) movement.Y += 1;
            if (Input.IsKeyPressed(Scancode.A)) movement.X -= 1;
            if (Input.IsKeyPressed(Scancode.D)) movement.X += 1;
            
            var pos = _transform.Position;
            pos += movement * MoveSpeed * deltaTime;
            _transform.Position = pos;
        }
    }
}
```

### 导出属性

使用 `[Export]` 特性将属性暴露到编辑器：

```csharp
public class EnemyAI : Script
{
    [Export] public float Health = 100f;
    [Export] public float AttackRange = 2.0f;
    [Export] public string EnemyType = "Normal";
    [Export] public AssetHandle DeathEffect;
}
```

---

## 生命周期方法

| 方法 | 调用时机 |
|------|----------|
| `OnCreate()` | 脚本实例创建时调用一次 |
| `OnEnable()` | 脚本启用时调用 |
| `OnUpdate(float deltaTime)` | 每帧调用 |
| `OnDisable()` | 脚本禁用时调用 |
| `OnDestroy()` | 脚本销毁时调用 |

### 示例

```csharp
public class LifecycleDemo : Script
{
    public override void OnCreate()
    {
        Debug.Log("OnCreate - 初始化资源");
    }
    
    public override void OnEnable()
    {
        Debug.Log("OnEnable - 脚本已启用");
    }
    
    public override void OnUpdate(float deltaTime)
    {
        // 每帧执行的逻辑
    }
    
    public override void OnDisable()
    {
        Debug.Log("OnDisable - 脚本已禁用");
    }
    
    public override void OnDestroy()
    {
        Debug.Log("OnDestroy - 清理资源");
    }
}
```

---

## 碰撞回调

```csharp
public class CollisionDemo : Script
{
    // 物理碰撞
    public override void OnCollisionEnter(Entity other)
    {
        Debug.Log($"碰撞开始: {other.Name}");
    }
    
    public override void OnCollisionStay(Entity other)
    {
        // 持续碰撞中
    }
    
    public override void OnCollisionExit(Entity other)
    {
        Debug.Log($"碰撞结束: {other.Name}");
    }
    
    // 触发器
    public override void OnTriggerEnter(Entity other)
    {
        if (other.Tag == "Coin")
        {
            Debug.Log("收集到金币!");
            Scene.Destroy(other);
        }
    }
    
    public override void OnTriggerStay(Entity other) { }
    
    public override void OnTriggerExit(Entity other) { }
}
```

---

## Self 属性

`Self` 是当前脚本附加的实体引用：

```csharp
public override void OnCreate()
{
    // 实体信息
    string name = Self.Name;
    string tag = Self.Tag;
    
    // 激活状态
    bool isActive = Self.ActiveSelf();
    Self.SetActive(false);
    
    // 层级关系
    Entity parent = Self.Parent;
    Entity[] children = Self.Children;
    
    // 获取其他脚本
    var otherScript = Self.GetScript<OtherScript>();
    var allScripts = Self.GetScripts();
}
```

---

## 相关文档

- [[组件系统]]
- [[输入系统]]
- [[物理系统]]
- [[场景管理]]
- [[任务系统]]

