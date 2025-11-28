# EditorPanel 面板

本文介绍如何创建和使用编辑器面板。

---

## 类定义

```csharp
public abstract class EditorPanel
{
    // 必须实现
    public abstract string Title { get; }
    
    // 可选属性
    public virtual bool IsVisible { get; set; } = false;
    
    // 生命周期
    public virtual void OnCreate() { }
    public virtual void OnDestroy() { }
    
    // UI 绘制
    public abstract void OnGUI();
}
```

---

## 创建面板

### 基本面板

```csharp
public class SimplePanel : EditorPanel
{
    public override string Title => "简单面板";
    
    public override void OnGUI()
    {
        ImGui.Text("Hello, World!");
        
        if (ImGui.Button("点击我"))
        {
            Log.Info("按钮被点击了！");
        }
    }
}
```

### 注册面板

```csharp
public class MyPlugin : EditorPlugin
{
    private SimplePanel _panel;
    
    public override void OnLoad()
    {
        base.OnLoad();
        _panel = RegisterPanel<SimplePanel>();
    }
    
    public override void OnMenuBarGUI()
    {
        if (ImGui.BeginMenu("我的插件"))
        {
            if (ImGui.MenuItem("显示面板"))
            {
                _panel.IsVisible = true;
            }
            ImGui.EndMenu();
        }
    }
}
```

---

## 生命周期

### OnCreate

面板创建时调用。

```csharp
public override void OnCreate()
{
    // 初始化数据
    LoadData();
    
    // 设置默认值
    _selectedIndex = 0;
    
    Log.Info("面板已创建");
}
```

### OnDestroy

面板销毁时调用。

```csharp
public override void OnDestroy()
{
    // 保存数据
    SaveData();
    
    // 清理资源
    _cachedData?.Clear();
    
    Log.Info("面板已销毁");
}
```

### OnGUI

每帧调用，绘制面板内容。

```csharp
public override void OnGUI()
{
    // 绘制 UI
    DrawHeader();
    DrawContent();
    DrawFooter();
}
```

---

## 可见性控制

```csharp
public class TogglePanel : EditorPanel
{
    public override string Title => "可切换面板";
    
    // 默认隐藏
    public override bool IsVisible { get; set; } = false;
    
    public override void OnGUI()
    {
        ImGui.Text("面板内容");
        
        if (ImGui.Button("关闭"))
        {
            IsVisible = false;
        }
    }
}
```

---

## 完整示例

### 设置面板

```csharp
public class SettingsPanel : EditorPanel
{
    public override string Title => "设置";
    public override bool IsVisible { get; set; } = false;
    
    // 设置项
    private bool _enableFeatureA = true;
    private bool _enableFeatureB = false;
    private float _sensitivity = 1.0f;
    private int _quality = 2;
    private string _username = "Player";
    
    private readonly string[] _qualityOptions = { "低", "中", "高", "极高" };
    
    public override void OnCreate()
    {
        LoadSettings();
    }
    
    public override void OnDestroy()
    {
        SaveSettings();
    }
    
    public override void OnGUI()
    {
        // 标题
        ImGui.Text("插件设置");
        ImGui.Separator();
        
        // 功能开关
        ImGui.Text("功能");
        ImGui.Checkbox("启用功能 A", ref _enableFeatureA);
        ImGui.Checkbox("启用功能 B", ref _enableFeatureB);
        
        ImGui.Spacing();
        
        // 数值设置
        ImGui.Text("参数");
        ImGui.SliderFloat("灵敏度", ref _sensitivity, 0.1f, 3.0f);
        ImGui.Combo("画质", ref _quality, _qualityOptions);
        
        ImGui.Spacing();
        
        // 文本输入
        ImGui.Text("用户");
        ImGui.InputText("用户名", ref _username);
        
        ImGui.Spacing();
        ImGui.Separator();
        
        // 按钮
        if (ImGui.Button("保存"))
        {
            SaveSettings();
            Log.Info("设置已保存");
        }
        
        ImGui.SameLine();
        
        if (ImGui.Button("重置"))
        {
            ResetToDefaults();
        }
        
        ImGui.SameLine();
        
        if (ImGui.Button("关闭"))
        {
            IsVisible = false;
        }
    }
    
    private void LoadSettings()
    {
        // 从配置加载设置
    }
    
    private void SaveSettings()
    {
        // 保存设置到配置
    }
    
    private void ResetToDefaults()
    {
        _enableFeatureA = true;
        _enableFeatureB = false;
        _sensitivity = 1.0f;
        _quality = 2;
        _username = "Player";
    }
}
```

### 工具面板

```csharp
public class ToolsPanel : EditorPanel
{
    public override string Title => "工具箱";
    public override bool IsVisible { get; set; } = false;
    
    private int _selectedTab = 0;
    
    public override void OnGUI()
    {
        // 选项卡
        if (ImGui.BeginTabBar("ToolTabs"))
        {
            if (ImGui.BeginTabItem("场景工具"))
            {
                DrawSceneTools();
                ImGui.EndTabItem();
            }
            
            if (ImGui.BeginTabItem("资产工具"))
            {
                DrawAssetTools();
                ImGui.EndTabItem();
            }
            
            if (ImGui.BeginTabItem("调试"))
            {
                DrawDebugTools();
                ImGui.EndTabItem();
            }
            
            ImGui.EndTabBar();
        }
    }
    
    private void DrawSceneTools()
    {
        ImGui.Text("场景工具");
        ImGui.Separator();
        
        if (ImGui.Button("重新加载场景"))
        {
            // 重新加载当前场景
        }
        
        if (ImGui.Button("清空场景"))
        {
            // 清空场景中的所有实体
        }
        
        ImGui.Spacing();
        
        ImGui.Text($"当前场景: {LumaAPI.GetCurrentSceneName()}");
        ImGui.Text($"实体数量: {LumaAPI.GetEntityCount()}");
    }
    
    private void DrawAssetTools()
    {
        ImGui.Text("资产工具");
        ImGui.Separator();
        
        if (ImGui.Button("刷新资产"))
        {
            // 刷新资产数据库
        }
        
        if (ImGui.Button("清理未使用资产"))
        {
            // 清理未引用的资产
        }
        
        ImGui.Spacing();
        
        ImGui.Text($"资产数量: {LumaAPI.GetAssetCount()}");
    }
    
    private void DrawDebugTools()
    {
        ImGui.Text("调试工具");
        ImGui.Separator();
        
        if (ImGui.Button("打印选中实体"))
        {
            int count = Editor.SelectedEntityCount;
            for (int i = 0; i < count; i++)
            {
                string name = Editor.GetSelectedEntityName(i);
                var guid = Editor.GetSelectedEntityGuid(i);
                Log.Info($"选中: {name} ({guid})");
            }
        }
        
        if (ImGui.Button("打印项目信息"))
        {
            Log.Info($"项目: {Project.Name}");
            Log.Info($"路径: {Project.Path}");
            Log.Info($"资产目录: {Project.AssetsPath}");
        }
    }
}
```

### 数据浏览面板

```csharp
public class DataBrowserPanel : EditorPanel
{
    public override string Title => "数据浏览器";
    public override bool IsVisible { get; set; } = false;
    
    private List<DataItem> _items = new();
    private int _selectedIndex = -1;
    private string _searchText = "";
    
    public override void OnCreate()
    {
        RefreshData();
    }
    
    public override void OnGUI()
    {
        // 工具栏
        DrawToolbar();
        
        ImGui.Separator();
        
        // 主内容区
        // 左侧列表
        ImGui.BeginChild("List", new Vector2(200, 0), true);
        DrawList();
        ImGui.EndChild();
        
        ImGui.SameLine();
        
        // 右侧详情
        ImGui.BeginChild("Details", new Vector2(0, 0), true);
        DrawDetails();
        ImGui.EndChild();
    }
    
    private void DrawToolbar()
    {
        if (ImGui.Button("刷新"))
        {
            RefreshData();
        }
        
        ImGui.SameLine();
        
        if (ImGui.Button("添加"))
        {
            AddNewItem();
        }
        
        ImGui.SameLine();
        
        if (ImGui.Button("删除") && _selectedIndex >= 0)
        {
            DeleteItem(_selectedIndex);
        }
        
        ImGui.SameLine();
        
        ImGui.SetNextItemWidth(150);
        ImGui.InputText("搜索", ref _searchText);
    }
    
    private void DrawList()
    {
        for (int i = 0; i < _items.Count; i++)
        {
            var item = _items[i];
            
            // 搜索过滤
            if (!string.IsNullOrEmpty(_searchText) && 
                !item.Name.Contains(_searchText, StringComparison.OrdinalIgnoreCase))
            {
                continue;
            }
            
            bool isSelected = i == _selectedIndex;
            if (ImGui.Selectable(item.Name, isSelected))
            {
                _selectedIndex = i;
            }
        }
    }
    
    private void DrawDetails()
    {
        if (_selectedIndex < 0 || _selectedIndex >= _items.Count)
        {
            ImGui.Text("请选择一个项目");
            return;
        }
        
        var item = _items[_selectedIndex];
        
        ImGui.Text($"名称: {item.Name}");
        ImGui.Text($"ID: {item.Id}");
        ImGui.Text($"创建时间: {item.CreatedAt}");
        
        ImGui.Separator();
        
        ImGui.TextWrapped($"描述: {item.Description}");
    }
    
    private void RefreshData()
    {
        // 刷新数据
        _items.Clear();
        // 加载数据...
    }
    
    private void AddNewItem()
    {
        // 添加新项目
    }
    
    private void DeleteItem(int index)
    {
        if (index >= 0 && index < _items.Count)
        {
            _items.RemoveAt(index);
            _selectedIndex = -1;
        }
    }
    
    private class DataItem
    {
        public string Id { get; set; }
        public string Name { get; set; }
        public string Description { get; set; }
        public DateTime CreatedAt { get; set; }
    }
}
```

---

## 最佳实践

1. **保持简洁** - 面板 UI 应该简洁明了
2. **响应式布局** - 使用 `ImGui.BeginChild` 创建可滚动区域
3. **状态保存** - 在 `OnDestroy` 中保存用户设置
4. **错误处理** - 捕获异常并显示友好的错误信息
5. **性能优化** - 避免在 `OnGUI` 中执行耗时操作

---

## 相关文档

- [[插件开发指南]]
- [[EditorPlugin-基类]]
- [[ImGui-控件参考]]

