# ImGui 控件参考

本文提供 Luma Engine 中可用的 ImGui 控件完整参考。

---

## 文本显示

### 基础文本

```csharp
// 普通文本
ImGui.Text("Hello, World!");

// 格式化文本
ImGui.Text($"分数: {score}");

// 彩色文本 (R, G, B, A)
ImGui.TextColored(1.0f, 0.0f, 0.0f, 1.0f, "红色文本");
ImGui.TextColored(0.0f, 1.0f, 0.0f, 1.0f, "绿色文本");
ImGui.TextColored(0.0f, 0.5f, 1.0f, 1.0f, "蓝色文本");

// 禁用样式文本（灰色）
ImGui.TextDisabled("禁用的文本");

// 自动换行文本
ImGui.TextWrapped("这是一段很长的文本，会自动换行显示...");

// 带标签的文本
ImGui.LabelText("标签", "值");
```

### 提示文本

```csharp
ImGui.Text("悬停查看提示");
if (ImGui.IsItemHovered())
{
    ImGui.SetTooltip("这是提示信息");
}

// 或使用帮助标记
ImGui.Text("设置项");
ImGui.SameLine();
ImGui.TextDisabled("(?)");
if (ImGui.IsItemHovered())
{
    ImGui.SetTooltip("这是设置项的详细说明");
}
```

---

## 按钮

### 基础按钮

```csharp
// 普通按钮
if (ImGui.Button("点击"))
{
    DoSomething();
}

// 指定大小的按钮
if (ImGui.Button("大按钮", 200, 50))
{
    DoSomething();
}

// 小按钮
if (ImGui.SmallButton("小按钮"))
{
    DoSomething();
}
```

### 按钮布局

```csharp
// 同行显示
if (ImGui.Button("按钮1"))
{
    // ...
}
ImGui.SameLine();
if (ImGui.Button("按钮2"))
{
    // ...
}
ImGui.SameLine();
if (ImGui.Button("按钮3"))
{
    // ...
}

// 带间距的同行
ImGui.Button("左");
ImGui.SameLine(0, 20); // 20像素间距
ImGui.Button("右");
```

### 颜色按钮

```csharp
// 颜色按钮
if (ImGui.ColorButton("颜色", 1.0f, 0.5f, 0.2f, 1.0f))
{
    // 点击处理
}
```

---

## 输入控件

### 文本输入

```csharp
private string _text = "";
private string _multiText = "";
private string _password = "";

// 单行文本
ImGui.InputText("名称", ref _text);

// 带提示的文本输入
ImGui.InputTextWithHint("搜索", "输入关键词...", ref _text);

// 多行文本
ImGui.InputTextMultiline("描述", ref _multiText, 0, 100);

// 密码输入
ImGui.InputText("密码", ref _password, ImGuiInputTextFlags.Password);
```

### 数值输入

```csharp
private int _intValue = 0;
private float _floatValue = 0.0f;

// 整数输入
ImGui.InputInt("整数", ref _intValue);

// 浮点数输入
ImGui.InputFloat("浮点数", ref _floatValue);

// 带格式的浮点数
ImGui.InputFloat("精度", ref _floatValue, 0.01f, 0.1f, "%.3f");
```

### 向量输入

```csharp
private float _x = 0, _y = 0, _z = 0, _w = 0;

// 2D 向量
ImGui.InputFloat2("位置", ref _x, ref _y);

// 3D 向量
ImGui.InputFloat3("坐标", ref _x, ref _y, ref _z);

// 4D 向量
ImGui.InputFloat4("颜色", ref _x, ref _y, ref _z, ref _w);
```

---

## 滑块

```csharp
private float _floatSlider = 0.5f;
private int _intSlider = 50;

// 浮点滑块
ImGui.SliderFloat("音量", ref _floatSlider, 0.0f, 1.0f);

// 整数滑块
ImGui.SliderInt("等级", ref _intSlider, 1, 100);

// 带格式的滑块
ImGui.SliderFloat("百分比", ref _floatSlider, 0.0f, 1.0f, "%.0f%%");

// 角度滑块
ImGui.SliderAngle("角度", ref _floatSlider);
```

---

## 拖拽控件

```csharp
private float _dragFloat = 0.0f;
private int _dragInt = 0;

// 浮点拖拽
ImGui.DragFloat("速度", ref _dragFloat, 0.1f, 0.0f, 100.0f);

// 整数拖拽
ImGui.DragInt("数量", ref _dragInt, 1.0f, 0, 1000);

// 范围拖拽
float min = 0, max = 100;
ImGui.DragFloatRange2("范围", ref min, ref max, 0.5f, 0.0f, 200.0f);
```

---

## 复选框和单选框

```csharp
private bool _checkbox = false;
private int _radioValue = 0;

// 复选框
ImGui.Checkbox("启用功能", ref _checkbox);

// 单选框
if (ImGui.RadioButton("选项 A", _radioValue == 0))
    _radioValue = 0;
if (ImGui.RadioButton("选项 B", _radioValue == 1))
    _radioValue = 1;
if (ImGui.RadioButton("选项 C", _radioValue == 2))
    _radioValue = 2;
```

---

## 下拉框

```csharp
private int _selectedIndex = 0;
private string[] _options = { "选项1", "选项2", "选项3" };

// 下拉框
ImGui.Combo("选择", ref _selectedIndex, _options);

// 带搜索的下拉框
if (ImGui.BeginCombo("高级选择", _options[_selectedIndex]))
{
    for (int i = 0; i < _options.Length; i++)
    {
        bool isSelected = i == _selectedIndex;
        if (ImGui.Selectable(_options[i], isSelected))
        {
            _selectedIndex = i;
        }
        if (isSelected)
        {
            ImGui.SetItemDefaultFocus();
        }
    }
    ImGui.EndCombo();
}
```

---

## 颜色编辑

```csharp
private float _r = 1.0f, _g = 0.5f, _b = 0.2f, _a = 1.0f;

// RGB 颜色编辑
ImGui.ColorEdit3("颜色", ref _r, ref _g, ref _b);

// RGBA 颜色编辑
ImGui.ColorEdit4("颜色(含透明)", ref _r, ref _g, ref _b, ref _a);

// 颜色选择器
ImGui.ColorPicker4("选择颜色", ref _r, ref _g, ref _b, ref _a);
```

---

## 列表

```csharp
private int _listIndex = 0;
private string[] _listItems = { "项目1", "项目2", "项目3", "项目4", "项目5" };

// 列表框
ImGui.ListBox("列表", ref _listIndex, _listItems, 4);

// 可选择列表
for (int i = 0; i < _listItems.Length; i++)
{
    bool isSelected = i == _listIndex;
    if (ImGui.Selectable(_listItems[i], isSelected))
    {
        _listIndex = i;
    }
}
```

---

## 选项卡

```csharp
if (ImGui.BeginTabBar("MainTabs"))
{
    if (ImGui.BeginTabItem("常规"))
    {
        ImGui.Text("常规设置内容");
        ImGui.EndTabItem();
    }
    
    if (ImGui.BeginTabItem("高级"))
    {
        ImGui.Text("高级设置内容");
        ImGui.EndTabItem();
    }
    
    if (ImGui.BeginTabItem("关于"))
    {
        ImGui.Text("关于信息");
        ImGui.EndTabItem();
    }
    
    ImGui.EndTabBar();
}
```

---

## 树形结构

```csharp
// 基础树节点
if (ImGui.TreeNode("父节点"))
{
    ImGui.Text("子项目 1");
    ImGui.Text("子项目 2");
    
    if (ImGui.TreeNode("嵌套节点"))
    {
        ImGui.Text("嵌套内容");
        ImGui.TreePop();
    }
    
    ImGui.TreePop();
}

// 可折叠标题
if (ImGui.CollapsingHeader("折叠区域"))
{
    ImGui.Text("折叠内容");
}

// 默认展开的折叠标题
if (ImGui.CollapsingHeader("默认展开", ImGuiTreeNodeFlags.DefaultOpen))
{
    ImGui.Text("内容");
}
```

---

## 表格

```csharp
if (ImGui.BeginTable("MyTable", 3, ImGuiTableFlags.Borders | ImGuiTableFlags.RowBg))
{
    // 设置列
    ImGui.TableSetupColumn("ID", ImGuiTableColumnFlags.WidthFixed, 50);
    ImGui.TableSetupColumn("名称", ImGuiTableColumnFlags.WidthStretch);
    ImGui.TableSetupColumn("状态", ImGuiTableColumnFlags.WidthFixed, 80);
    ImGui.TableHeadersRow();
    
    // 数据行
    for (int i = 0; i < 5; i++)
    {
        ImGui.TableNextRow();
        
        ImGui.TableNextColumn();
        ImGui.Text($"{i + 1}");
        
        ImGui.TableNextColumn();
        ImGui.Text($"项目 {i + 1}");
        
        ImGui.TableNextColumn();
        ImGui.TextColored(0, 1, 0, 1, "活跃");
    }
    
    ImGui.EndTable();
}
```

---

## 布局

### 分隔和间距

```csharp
ImGui.Text("上方内容");
ImGui.Separator();      // 水平分隔线
ImGui.Text("下方内容");

ImGui.Spacing();        // 垂直间距
ImGui.Dummy(0, 20);     // 自定义间距
```

### 分组

```csharp
ImGui.BeginGroup();
ImGui.Text("分组内容 1");
ImGui.Text("分组内容 2");
ImGui.EndGroup();

// 分组可用于对齐
ImGui.BeginGroup();
ImGui.Button("按钮1");
ImGui.Button("按钮2");
ImGui.EndGroup();

ImGui.SameLine();

ImGui.BeginGroup();
ImGui.Text("文本1");
ImGui.Text("文本2");
ImGui.EndGroup();
```

### 子窗口

```csharp
// 固定大小的子窗口
ImGui.BeginChild("ChildWindow", 200, 150, true);
ImGui.Text("子窗口内容");
for (int i = 0; i < 20; i++)
{
    ImGui.Text($"行 {i}");
}
ImGui.EndChild();

// 填充剩余空间
ImGui.BeginChild("FillChild", 0, 0, true);
ImGui.Text("填充内容");
ImGui.EndChild();
```

### 列布局

```csharp
ImGui.Columns(3, "mycolumns");

ImGui.Text("列 1");
ImGui.NextColumn();

ImGui.Text("列 2");
ImGui.NextColumn();

ImGui.Text("列 3");
ImGui.NextColumn();

ImGui.Columns(1); // 恢复单列
```

---

## 弹出窗口

### 模态对话框

```csharp
if (ImGui.Button("打开对话框"))
{
    ImGui.OpenPopup("ConfirmDialog");
}

if (ImGui.BeginPopupModal("ConfirmDialog"))
{
    ImGui.Text("确定要执行此操作吗？");
    
    if (ImGui.Button("确定"))
    {
        DoAction();
        ImGui.CloseCurrentPopup();
    }
    
    ImGui.SameLine();
    
    if (ImGui.Button("取消"))
    {
        ImGui.CloseCurrentPopup();
    }
    
    ImGui.EndPopup();
}
```

### 上下文菜单

```csharp
ImGui.Text("右键点击这里");
if (ImGui.BeginPopupContextItem("ContextMenu"))
{
    if (ImGui.MenuItem("复制"))
    {
        Copy();
    }
    if (ImGui.MenuItem("粘贴"))
    {
        Paste();
    }
    ImGui.Separator();
    if (ImGui.MenuItem("删除"))
    {
        Delete();
    }
    ImGui.EndPopup();
}
```

---

## 进度条

```csharp
private float _progress = 0.5f;

// 基础进度条
ImGui.ProgressBar(_progress);

// 带文本的进度条
ImGui.ProgressBar(_progress, -1, 0, $"{_progress * 100:F0}%");

// 自定义大小
ImGui.ProgressBar(_progress, 200, 20);
```

---

## 图片

```csharp
// 显示图片（需要纹理 ID）
// ImGui.Image(textureId, 100, 100);

// 图片按钮
// if (ImGui.ImageButton(textureId, 50, 50))
// {
//     OnImageClick();
// }
```

---

## 相关文档

- [[插件开发指南]]
- [[EditorPlugin-基类]]
- [[EditorPanel-面板]]

