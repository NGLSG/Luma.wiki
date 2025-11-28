# EditorPlugin 基类

本文详细介绍 `EditorPlugin` 基类的属性、方法和生命周期。

---

## 类定义

```csharp
public abstract class EditorPlugin
{
    // 必须实现的属性
    public abstract string Id { get; }
    public abstract string Name { get; }
    public abstract string Version { get; }
    
    // 可选属性
    public virtual string Author => "";
    public virtual string Description => "";
    
    // 生命周期方法
    public virtual void OnLoad() { }
    public virtual void OnUnload() { }
    public virtual void OnEditorUpdate(float deltaTime) { }
    public virtual void OnEditorGUI() { }
    public virtual void OnMenuBarGUI() { }
    public virtual void OnDrawMenuItems(string menuName) { }
    
    // 面板注册
    protected T RegisterPanel<T>() where T : EditorPanel, new();
}
```

---

## 必需属性

### Id

插件的唯一标识符，推荐使用反向域名格式。

```csharp
public override string Id => "com.mycompany.myplugin";
```

### Name

插件的显示名称。

```csharp
public override string Name => "我的插件";
```

### Version

插件版本号，推荐使用语义化版本。

```csharp
public override string Version => "1.0.0";
```

---

## 可选属性

### Author

插件作者。

```csharp
public override string Author => "开发者名称";
```

### Description

插件描述。

```csharp
public override string Description => "这是一个示例插件，用于演示插件开发。";
```

---

## 生命周期方法

### OnLoad

插件加载时调用，用于初始化。

```csharp
public override void OnLoad()
{
    base.OnLoad();
    
    // 注册面板
    _myPanel = RegisterPanel<MyPanel>();
    
    // 初始化资源
    LoadResources();
    
    // 日志
    Log.Info($"[{Name}] 插件已加载");
    Log.Info($"项目: {Project.Name}");
}
```

### OnUnload

插件卸载时调用，用于清理资源。

```csharp
public override void OnUnload()
{
    Log.Info($"[{Name}] 插件正在卸载");
    
    // 清理资源
    CleanupResources();
    
    // 保存设置
    SaveSettings();
    
    base.OnUnload();
}
```

### OnEditorUpdate

编辑器每帧调用。

```csharp
public override void OnEditorUpdate(float deltaTime)
{
    // 更新逻辑
    _timer += deltaTime;
    
    // 定时任务
    if (_timer >= 1.0f)
    {
        _timer = 0;
        PerformPeriodicTask();
    }
}
```

### OnEditorGUI

绘制自定义编辑器 UI（在主编辑器区域）。

```csharp
public override void OnEditorGUI()
{
    // 绘制覆盖层或调试信息
    if (_showDebugOverlay)
    {
        ImGui.SetNextWindowPos(10, 10);
        if (ImGui.Begin("Debug Info", ImGuiWindowFlags.NoTitleBar))
        {
            ImGui.Text($"FPS: {1.0f / Time.DeltaTime:F1}");
            ImGui.Text($"Entities: {LumaAPI.GetEntityCount()}");
            ImGui.End();
        }
    }
}
```

### OnMenuBarGUI

绘制自定义菜单栏。

```csharp
public override void OnMenuBarGUI()
{
    if (ImGui.BeginMenu("我的工具"))
    {
        if (ImGui.MenuItem("工具 1", "Ctrl+1"))
        {
            DoTool1();
        }
        
        if (ImGui.MenuItem("工具 2", "Ctrl+2"))
        {
            DoTool2();
        }
        
        ImGui.Separator();
        
        if (ImGui.BeginMenu("子菜单"))
        {
            if (ImGui.MenuItem("子项目"))
            {
                DoSubItem();
            }
            ImGui.EndMenu();
        }
        
        ImGui.EndMenu();
    }
}
```

### OnDrawMenuItems

向现有菜单添加项目。

```csharp
public override void OnDrawMenuItems(string menuName)
{
    switch (menuName)
    {
        case "文件":
            if (ImGui.MenuItem("自定义导出"))
            {
                CustomExport();
            }
            break;
            
        case "项目":
            if (ImGui.MenuItem("项目分析"))
            {
                AnalyzeProject();
            }
            break;
            
        case "窗口":
            if (ImGui.MenuItem("打开我的面板"))
            {
                _myPanel.IsVisible = true;
            }
            break;
    }
}
```

---

## 面板注册

### RegisterPanel

注册并创建面板实例。

```csharp
public class MyPlugin : EditorPlugin
{
    private SettingsPanel _settingsPanel;
    private ToolsPanel _toolsPanel;
    
    public override void OnLoad()
    {
        base.OnLoad();
        
        // 注册多个面板
        _settingsPanel = RegisterPanel<SettingsPanel>();
        _toolsPanel = RegisterPanel<ToolsPanel>();
    }
}
```

---

## 完整示例

```csharp
using Luma.SDK.Plugins;

namespace MyPlugin;

public class MyPlugin : EditorPlugin
{
    // ===== 必需属性 =====
    public override string Id => "com.example.myplugin";
    public override string Name => "示例插件";
    public override string Version => "1.0.0";
    
    // ===== 可选属性 =====
    public override string Author => "开发者";
    public override string Description => "这是一个完整的插件示例";
    
    // ===== 私有字段 =====
    private MainPanel _mainPanel;
    private SettingsPanel _settingsPanel;
    private float _updateTimer = 0;
    private bool _showDebugInfo = false;
    
    // ===== 生命周期 =====
    
    public override void OnLoad()
    {
        base.OnLoad();
        
        // 注册面板
        _mainPanel = RegisterPanel<MainPanel>();
        _settingsPanel = RegisterPanel<SettingsPanel>();
        
        // 加载设置
        LoadSettings();
        
        Log.Info($"[{Name}] v{Version} 已加载");
        
        if (Project.IsLoaded)
        {
            Log.Info($"当前项目: {Project.Name}");
            Log.Info($"资产数量: {LumaAPI.GetAssetCount()}");
        }
    }
    
    public override void OnUnload()
    {
        // 保存设置
        SaveSettings();
        
        Log.Info($"[{Name}] 已卸载");
        base.OnUnload();
    }
    
    public override void OnEditorUpdate(float deltaTime)
    {
        _updateTimer += deltaTime;
        
        // 每秒执行一次
        if (_updateTimer >= 1.0f)
        {
            _updateTimer = 0;
            // 定时任务...
        }
    }
    
    public override void OnEditorGUI()
    {
        if (_showDebugInfo)
        {
            DrawDebugOverlay();
        }
    }
    
    public override void OnMenuBarGUI()
    {
        if (ImGui.BeginMenu("示例插件"))
        {
            if (ImGui.MenuItem("主面板", "Ctrl+M"))
            {
                _mainPanel.IsVisible = true;
            }
            
            if (ImGui.MenuItem("设置", "Ctrl+,"))
            {
                _settingsPanel.IsVisible = true;
            }
            
            ImGui.Separator();
            
            ImGui.MenuItem("显示调试信息", "", ref _showDebugInfo);
            
            ImGui.Separator();
            
            if (ImGui.MenuItem("关于"))
            {
                ShowAboutDialog();
            }
            
            ImGui.EndMenu();
        }
    }
    
    public override void OnDrawMenuItems(string menuName)
    {
        if (menuName == "窗口")
        {
            ImGui.Separator();
            
            if (ImGui.MenuItem("示例: 主面板"))
            {
                _mainPanel.IsVisible = true;
            }
        }
    }
    
    // ===== 私有方法 =====
    
    private void LoadSettings()
    {
        // 加载插件设置
    }
    
    private void SaveSettings()
    {
        // 保存插件设置
    }
    
    private void DrawDebugOverlay()
    {
        ImGui.SetNextWindowPos(10, 50);
        ImGui.SetNextWindowBgAlpha(0.7f);
        
        if (ImGui.Begin("Debug", ImGuiWindowFlags.NoTitleBar | ImGuiWindowFlags.AlwaysAutoResize))
        {
            ImGui.Text($"实体数: {LumaAPI.GetEntityCount()}");
            ImGui.Text($"资产数: {LumaAPI.GetAssetCount()}");
            ImGui.Text($"选中数: {Editor.SelectedEntityCount}");
            ImGui.End();
        }
    }
    
    private void ShowAboutDialog()
    {
        Log.Info($"=== {Name} v{Version} ===");
        Log.Info($"作者: {Author}");
        Log.Info($"描述: {Description}");
    }
}
```

---

## 相关文档

- [[插件开发指南]]
- [[EditorPanel-面板]]
- [[ImGui-控件参考]]
- [[菜单扩展]]

