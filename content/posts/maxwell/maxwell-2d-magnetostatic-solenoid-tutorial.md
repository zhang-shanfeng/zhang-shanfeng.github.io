---
title: 'ANSYS Maxwell 2D 静磁螺线管入门：从建模到参数化扫描（中文教程）'
date: '2026-12-08T01:08:26+08:00'
draft: false
lastmod: '2026-12-08T01:08:26+08:00'

categories: ['Maxwell']
tags: ["ANSYS Maxwell", "静磁场", "螺线管", "有限元", "参数化扫描", "教程"]

cover: "/images/posts/pics/fig31-magh-limited.png"
slug: "maxwell-2d-magnetostatic-solenoid-tutorial"
showtoc: true
comments: true
math: true
---

这是 ANSYS 官方入门文档 *Getting Started with Maxwell: A 2D Magnetostatic Solenoid Problem*（Release 2021 R2，2021 年 7 月，共 92 页）的**全文中文对照版**。

<!--more-->

- 原文章节结构（1～10 章）、小节顺序、每一步的对话框设置项、所有数值表格全部保留；
- **原文 49 张插图全部收录**，编号 `图 1`～`图 49` 与原文出现顺序一致，插在对应步骤处；
- 菜单、对话框、字段名一律保留英文原名，方便对着英文界面操作；
- 原文的 `Note:` 提示保留为引用块——那些往往正是容易踩坑的地方；
- 原文的版权页、目录、索引（第 1–8 页、第 87–92 页）不含操作信息，未收录。

## 阅读约定

原文的排版约定，对应本文的写法：

- 程序步骤用编号列表；单个项目符号表示只有一步。
- 粗体表示**键盘输入**、**屏幕提示/选项/对话框名称**、**菜单命令**（如 `Draw > Line`），或**键帽**（如 `Enter`）。
- 斜体表示强调、出版物标题，或需要替换成实际值的占位符（如 `filename`）。
- `Shift+F1` 这种加号表示同时按：先按住修饰键，再按最后那个键。
- 命令有三种入口：**Ribbon 功能区**、**菜单栏**、**右键快捷菜单**。原文写 `Draw > Line` 指功能区 `Draw` 选项卡下的 `Line`；`On the File menu, click ...` 指菜单栏；`Right-click and select ...` 指选中对象后右键。
- 任何对话框按 `F1` 可打开对应的上下文帮助。

---

## 1 - Introduction（引言）

Maxwell 是一个交互式软件包，用**有限元分析（FEA）**求解二维电磁问题。

要分析一个问题，你给出器件（或器件系统）的**几何、材料属性、激励**，软件随后完成三件事：

1. **自动生成所需的有限元网格**；
2. 计算出所需的电场或磁场解，以及力、转矩、电感、电容、功率损耗等派生量——能算哪些取决于你选的 Maxwell 2D 求解类型（静电场、直流磁场、交流磁场、瞬态场等）；
3. 允许你对场解进行分析、处理和显示。

用 Maxwell 建出来的示例几何如下：

![图 1　在 Maxwell 中创建的示例几何](/images/posts/pics/fig01-sample-geometry.png)

模型本质上是三维物体。Maxwell 2D 把二维几何当作模型的**一个截面**来处理，再针对这个截面求解。

除了 XY 平面模型，Maxwell 2D 也能算**轴对称（axi-symmetric）模型**，利用几何绕某根轴的旋转对称性。本文这个例子就属于这一类。

下图是软件为这个二维几何**自动生成**的有限元网格：

![图 2　自动生成的有限元网格](/images/posts/pics/fig02-mesh.png)

把结构划分成许多小区域（有限单元），系统就能在每个单元里分别计算场解。**单元越小，最终解越精确。**

### 1.1 The Sample Problem（示例问题）

示例是一个螺线管，由五个对象组成：

- **Core**（铁芯）
- **Bonnet**（罩壳）
- **Coil**（线圈）
- **Yoke**（磁轭）
- **Plugnut**（插头）

二维图上的位置关系如下：

![图 3　五个对象与背景区域的位置关系](/images/posts/pics/fig03-objects-labeled.png)

那张 2D 图其实代表一个绕对称轴旋转出来的三维结构。下面这张三维图把模型剖开，让你能看见螺线管内部：

![图 4　绕轴旋转 360° 后的三维结构，剖开以显示内部](/images/posts/pics/fig04-3d-cutaway.png)

因为截面沿轴向不变，它可以在 Maxwell 2D 里建成轴对称模型。当然，**材料属性、激励、边界条件也必须按轴对称的方式设置**，这一点不能忘。

### 1.2 Goals（目标）

本教程要达成：

- 确定**线圈中的源电流在铁芯上产生的力**；
- 判断**非线性材料是否达到了饱和点**。

具体通过以下几步完成：

1. 用 `Modeling` 命令画出 plugnut、core、coil、yoke、bonnet；
2. 定义材料并赋给每个对象；
3. 定义求解所需的边界条件和电流源；
4. 通过项目树的 `Parameters` 部分，请求计算铁芯上的力；
5. 用 `Add Solution Setup` 和 `Analyze` 指定求解判据并生成解（静磁场解与铁芯受力同时算出）；
6. 查看力计算结果；
7. 通过后处理器绘制**饱和等级**与**等磁位线**。

这个简单问题覆盖了 Maxwell 2D 最常用的功能。

---

## 2 - Setting Up the Design（建立设计）

本章要完成：

- 打开并保存一个新工程；
- 往工程里插入一个新的 Maxwell design；
- 为设计选择求解类型；
- 设置绘图的长度单位。

### 2.1 Open and Save a New Project（打开并保存新工程）

一个 **project** 是一个或多个 design 的集合，保存在单个 `*.aedt` 文件里。启动 Ansys Electronics Desktop 时会自动新建一个 project。

1. 双击桌面上的 **Ansys Electronics Desktop** 图标启动。
   - 也可以从 Windows 开始菜单 `Start > All Programs > Ansys EM Suite [版本] > Ansys Electronics Desktop [版本]` 启动。
2. 点 `Project > Insert Maxwell 2D Design`。
   新设计出现在项目树里，默认名 `Maxwell2DDesign1`。Modeler 窗口出现在项目管理器（项目树的另一个叫法）右侧：

   ![图 5　插入设计后的项目树](/images/posts/pics/fig05-project-tree.png)

3. 点 `File > Save As`，弹出 `Save As` 对话框。
4. 定位并选择要保存工程的文件夹。
5. 在 `File name` 里输入 `Solenoid`，点 `Save`。
6. 工程保存为 `Solenoid.aedt`。接着重命名设计：
   a. 右键 `Maxwell2DDesign1`，弹出快捷菜单；
   b. 选 `Rename`，设计名变成高亮可编辑状态；
   c. 输入 `Solenoid`，回车。

此时工程和设计都叫 `Solenoid`。

### 2.2 Specify a Solution Type（指定求解类型）

引言里说过，可用的求解类型有多个，取决于具体应用。本例选 `Magnetostatic`。

1. 菜单 `Maxwell 2D > Solution Type`，弹出 `Solution Type` 对话框。
2. 选 `Magnetostatic` 单选按钮。
3. 在 `Geometry Mode` 下拉里选 `Cylindrical about Z`。
4. `OK`。

> `Maxwell 2D` 菜单里很多命令在项目树的右键菜单里也有。比如右键项目树里的 `Solenoid (Magnetostatic about Z)`，就能直接从弹出菜单里改 `Solution Type`。

### 2.3 Set the Drawing Units（设置绘图单位）

1. `Modeler > Units`，弹出 `Set Model Units`。
2. 在 `Select units` 下拉里选 `in`（英寸）。
3. `OK`。

---

## 3 - Creating the Geometric Model（建立几何模型）

本章要完成：

- 用矩形绘制模式创建插头 plugnut；
- 用多段线（polyline）命令创建铁芯 core、磁轭 yoke、罩壳 bonnet；
- 试用键盘输入模式（keyboard entry）创建线圈、磁轭和罩壳；
- 创建线圈 coil；
- 创建背景对象。

**建模约定**：轴对称结构的对称轴是 Z 轴，绘图在 **XZ 平面**进行，所有对象都在 **X > 0** 的一侧。尺寸单位英寸：

![图 6　螺线管截面尺寸（单位：英寸）](/images/posts/pics/fig06-dimensions.png)

### 3.1 Draw the Plugnut（画插头）

1. `Draw > Rectangle`。光标变成一个小黑框，表示进入绘图模式。
2. 点 `(0, 0, -0.2)` 作为矩形的一个角点，按 `TAB` 把焦点跳到屏幕底部状态栏的手工输入区。
3. 状态栏此时提示输入矩形的对角点（`Opposite corner`）。在 `dX` 里输入 `0.3`，确认 `dY` 为 `0`，`dZ` 输入 `-1.0`，按 `Enter`。默认属性显示在 `Properties` 窗口。
4. 在 `Attribute` 卡片里把 `Name`（此时 `Rectangle1`）改成 `Plugnut`——点一下 `Rectangle1`，字段变可编辑，输入新名字。
5. 可选：改颜色为蓝色。在 `Color` 行点 `Edit`，调色板里从 `Basic colors` 选一种蓝，`OK`。注意对象处于选中状态时看不出来颜色变化。
6. 可选：点 `Command` 卡片查看几何数据（本例不需要改）。
7. 可选：若用弹出式 `Properties` 对话框，点 `OK` 关闭。此时模型里多了个叫 `Plugnut` 的矩形。

> 也可以把 `Properties` 窗口配置成弹出式（在用户选项里设）。
> `Command` 卡片还可以在历史树里双击 `CreateRectangle` 条目打开。

### 3.2 Draw the Core（画铁芯）

1. 先调网格：`View > Grid Settings`，在 `Grid Spacing` 对话框里取消勾选 `Auto adjust density`，`dX`、`dY`、`dZ` 都填 `0.05`，`OK`。
2. `Draw > Line`，光标变黑框，进入绘图模式。
3. 点 `(0.1, 0, 1.2)` 锁定第一个顶点，然后移到第二个顶点 `(0.1, 0, -0.15)`。
4. 依次点击下表的每个点：

| X | Y | Z |
|---|---|---|
| 0.2 | 0 | -0.15 |
| 0.2 | 0 | -0.1 |
| 0.3 | 0 | -0.1 |
| 0.3 | 0 | 1.2 |
| 0.1 | 0 | 1.2 |
| 0.1 | 0 | 1.2 |

5. 最后那个顶点**点两次**，建模器结束多段线创建。因为多段线要形成闭合多边形，软件会由这串顶点自动生成一个 2D sheet 对象 `polyline1`。
6. `Properties` 窗口切到 `Attribute` 卡片。
7. `Name` 改为 `Core`。
8. 可选：颜色改绿色。

> 第一个顶点可能在可视范围之外。这时按住 `Shift` 稍微移动鼠标，模式会切到 `Pan`；保持按住 `Shift` 并按左键拖动即可平移建模窗口，让正 Z 轴更多区域露出来；松开鼠标和 `Shift` 自动退出平移。

### 3.3 Keyboard Entry（键盘输入）

建模时可以用鼠标点，也可以手工输入坐标。**当尺寸落在网格间距之间时，手工输入特别有用。**

按 `TAB`，焦点从绘图窗口移到状态栏的键盘输入区，可以直接输入顶点坐标，或按正在创建的对象类型输入尺寸。状态栏同时给出提示。进入输入模式后，继续按 `TAB` 可在各字段间切换。

### 3.4 Draw the Coil（画线圈）

1. `Draw > Rectangle`，光标变黑框。
2. 按 `TAB` 把焦点切到屏幕底部的键盘输入区。
3. 输入矩形位置 `(0.375, 0, 0.7)`，用 `TAB` 在各字段间切换，输完按 `Enter`。
4. 状态栏提示输入对角点。输入线圈尺寸：`dX` 填 `0.4`，`dY` 填 `0`，`dZ` 填 `-1.5`，回车完成，默认属性出现在 `Properties`。
5. `Attribute` 卡片里 `Name` 改成 `Coil`。
6. 可选：颜色改红色（`Color` 行的 `Edit` → 选一种红 → `OK`）。

> 焦点切到键盘输入区之后**不要再动鼠标**，一动就退回鼠标输入模式，已输入的数据全部丢失。
> 想直接输入对角点的绝对坐标，可以把输入模式下拉从相对（relative）改成绝对（absolute）。

### 3.5 Draw the Yoke（画磁轭）

1. `Draw > Line`。
2. 按 `TAB` 进入键盘输入模式。
3. 按顺序输入下表每个点，每输完一个按 `Enter`：

| X | Y | Z |
|---|---|---|
| 0.35 | 0 | -1.05 |
| 1.1 | 0 | -1.05 |
| 1.1 | 0 | 0.8 |
| 0.35 | 0 | 0.8 |
| 0.35 | 0 | 0.75 |
| 1.05 | 0 | 0.75 |
| 1.05 | 0 | -1.0 |
| 0.35 | 0 | -1.0 |
| 0.35 | 0 | -1.05 |

4. 最后一个顶点输入后按两次 `Enter`，生成 `polyline1`。
5. `Attribute` 卡片，`Name` 改为 `Yoke`；颜色可选改紫。

> 最后一个顶点选两次（按两次回车），建模器才结束创建；多段线是闭合多边形，软件会自动由顶点串生成 2D sheet 对象。

### 3.6 Draw the Bonnet（画罩壳）

1. `Draw > Line`，按 `TAB` 进入键盘输入模式。
2. 依次输入：

| X | Y | Z |
|---|---|---|
| 0.35 | 0 | 0.8 |
| 0.5 | 0 | 0.8 |
| 0.5 | 0 | 0.95 |
| 0.425 | 0 | 0.95 |
| 0.425 | 0 | 1.177 |
| 0.35 | 0 | 1.177 |
| 0.35 | 0 | 0.8 |

3. 最后一个顶点按两次 `Enter`，生成 `polyline1`。
4. `Attribute` 卡片，`Name` 改为 `Bonnet`；颜色可选改浅黄。
5. 此时五个零件画完，几何模型如下：

![图 7　五个零件（此时还没有背景区域）](/images/posts/pics/fig07-model-parts.png)

6. `File > Save` 保存到此为止的所有操作。

### 3.7 Create the Background / Region（创建背景区域）

定义背景区域矩形：原点 `(0, 0, -2)`，尺寸 `(2, 0, 4)`。

1. `Draw > Rectangle`。
2. 在屏幕底部的 `X`、`Y`、`Z` 字段输入位置 `(0, 0, -2)`，回车。
3. 在 `dX`、`dY`、`dZ` 字段输入尺寸 `(2, 0, 4)`，回车。默认属性出现在 `Properties`。
4. `Attribute` 卡片，`Name` 改为 `bgnd`。
5. 透明度设为 `0.9`：点 `Transparent` 属性的按钮，弹出 `Set Transparency`，输入 `0.9`，`OK`。
6. 最终几何应如下，然后 `File > Save`：

![图 8　加上背景区域（region）后的完整几何](/images/posts/pics/fig08-model-with-region.png)

> 也可以用 `Draw > Region` 命令自动创建背景对象。

---

## 4 - Setting Up the Solenoid Model（设置螺线管模型）

本章要完成：

- 给几何模型里的每个对象赋上带合适材料属性的材料；
- 定义所需的边界条件和源，例如线圈的源电流；
- 请求在求解过程中计算作用在铁芯上的力。

### 4.1 Assign Materials to Objects（分配材料）

材料通过 `Properties` 窗口赋给对象。要做的是：

- 给线圈赋 `copper`；
- 定义材料 `ColdRolledSteel`（非线性磁性材料），赋给罩壳和磁轭；
- 定义材料 `Neo35`（永磁体），赋给铁芯；
- 定义材料 `SS430`（非线性磁性材料），赋给插头；
- 背景对象接受默认材料 `vacuum`。

#### 4.1.1 Access Material Database（访问材料库）

选中线圈（在 Model 窗口点，或在历史树里选），然后在 `Properties` 窗口点 `Material Value` 字段并选 `Edit`，弹出 `Select Definition` 对话框：

![图 9　Select Definition：材料库界面](/images/posts/pics/fig09-material-dialog.png)

原文对这个对话框只交代了一句：它用来把材料定义赋给选中的对象。下面这些构成是从上图（原文截图）里读出来的，方便你对照界面找位置：

- 顶部两个选项卡：`Materials`（选材料）、`Material Filters`（按求解类型过滤可用的材料属性）；
- `Search Parameters` 区：`Search by Name` 输入框 + `Search` 按钮，按名字找材料；
- `Search Criteria`：可按 `by Name` 或 `by Property`（如按 `Relative Permeability`）检索；
- `Libraries` 列表：`Project Materials`（本工程自建）、`(sys) Materials`（系统库）、`(sys) RMxprt`（电机库），右侧有 `Show Project definitions` / `Show all libraries` 复选框；
- 中间材料表的列：`Name`、`Location`（Project / Materials）、`Origin`（B-H Curve. 或具体数值）、`Relative Permeability`、`Bulk Conductivity`、`Magnetic Coercivity`；
- 底部按钮：`View/Edit Materials...`、`Add Material...`、`Clone Material(s)...`、`Remove Material(s)...`、`Export to Library...`。

图里能看到的材料包括本工程自建的 `ColdRolledSteel`、`SS430`，系统库里的 `copper`、`NdFe35`、`steel_1008`、`steel_1010`、`vacuum`，以及本例马上要建的 `Neo35`。

#### 4.1.2 Assign Copper to the Coil（给线圈赋铜）

实际产品里线圈是铜的。在材料表里滚动到 `copper`，点名字选中，`OK`。`Properties` 窗口的 `Material Value` 会显示 `copper`，`Object` 列表里 `coil` 会挂在 `copper` 下面。

**给对象赋材料的通用步骤：**

1. 选中对象，两种方式：点 `Object` 列表里的名字，或在几何窗口里点对象本体。对象和名字同时高亮。
2. 在 `Properties` 窗口选 `Material Value` 字段。
3. 在材料库列表里滚动选中目标材料。也可以用 `Search Parameters` 缩小范围，或在库里快速跳转。
4. 点 `OK` 完成赋值。

#### 4.1.3 Cold Rolled Steel 与 B-H 曲线

罩壳和磁轭是冷轧钢。材料库里没有这个材料，需要新建 `ColdRolledSteel`。它是**非线性**材料——相对磁导率不是常数，必须用 B 对 H 的曲线描述。所以输入材料属性时，还要定义一条 B-H 曲线。

**选中对象并创建材料：**

1. 同时选中 `bonnet` 和 `yoke`（先点 bonnet，按住 `Ctrl` 再点 yoke）。
2. 在 `Properties` 窗口点 `Material Value` 字段。
3. 选 `Add Material`，弹出 `View/Edit Material`。
4. `Material Name` 下把新材料名从 `Material1` 改为 `ColdRolledSteel`。
5. 把 `Relative Permeability` 的 `Type` 从 `Simple` 改为 `Nonlinear`（点 `Type` 字段看可选项）。`Rel. Permeability` 的值字段随之变成 `BH Curve` 按钮。

**B-H Curve Entry 窗口**（原文只说“左边是空表、右边是随输入实时绘图的曲线”）：

![图 10　B-H Curve Entry：左侧是数据表，右侧实时绘图](/images/posts/pics/fig10-bh-entry.png)

- 标题为 `B-H Curve`，左上是 `Normal` / `Intrinsic` 两个单选，决定画常规曲线还是内禀曲线；
- `Swap XY Data`（交换横纵轴）、`Import Dataset...` / `Export Dataset...`（导入/导出曲线数据文件）；
- 左侧 `Coordinates` 表两列：`H [A_per_meter]`、`B [tesla]`，一个点一行；
- 右上角是图形区，随输入实时绘点；
- 表格编辑按钮：`Add Row Above`、`Add Row Below`、`Append Rows...`、`Delete Rows`；
- `Intercepts` 的 `H`、`B` 两个框显示曲线与坐标轴的交点；
- `Units` 两个下拉分别指定 H 与 B 的单位（本例即 `A_per_meter`、`tesla`）。

> 定义 B-H 曲线时注意：
> - 一条 B-H 曲线可以用在多个模型里。保存（导出）成磁盘文件，就能导入其它 2D 模型。
> - Maxwell 3D 能读从 Maxwell 导出的 B-H 曲线文件，2D 与 3D 模型可以共用同一套曲线。
> - 本教程不导出文件。

**输入曲线点：**

1. 点表头 `H` 列第 1 行的单元格。
2. 输入最小 H 值 `0.0`，按 `TAB`。
3. 输入最小 B 值 `0.0`，按 `TAB`。
4. 按下表输入其余数据，用 `TAB` 确认并跳到下一格：

| H (A/m) | B (T) |
|---|---|
| 0.0 | 0.0 |
| 1080 | 0.858 |
| 1480 | 1.06 |
| 2090 | 1.26 |
| 3120 | 1.44 |
| 5160 | 1.61 |
| 9930 | 1.77 |
| 1.55e4 | 1.86 |
| 2.50e4 | 1.88 |
| 3.50e4 | 1.90 |

5. 每输入一个点，图自动更新；软件自动对输入点拟合曲线，并列出全部 B-H 曲线点。输完的曲线如下：

![图 11　冷轧钢的 B-H 曲线：拐点之后迅速压平，即进入饱和](/images/posts/pics/fig11-bh-curve.png)

6. 最后一个值输完按 `Enter` 退出输入模式，`OK` 回到 `View/Edit Material`。

> 数值可以用科学计数法简写，`35000` 也可以写成 `3.5e4`，两种写法都能用。

**保存并赋给对象：**

1. 在 `View/Edit Material` 点 `OK`，把材料属性（含 B-H 曲线）保存并加入材料库。`ColdRolledSteel` 会在库列表中高亮，位置字段旁标 `Project`，表示只属于 `Solenoid` 这个工程。
2. 再点 `OK`，把 `ColdRolledSteel` 赋给 yoke 和 bonnet。

#### 4.1.4 Assign Neo35 to the Core（给铁芯赋 Neo35）

`Neo35` 是永磁材料。

> 实际产品里铁芯和插头是同一种材料；本例特意给铁芯设成永磁体，只为演示永磁材料的设置方法。

**选中对象并创建材料：**

1. `Object` 列表里选 `core`。
2. `Properties` 窗口点 `Material Value` 字段，选 `Edit`。
3. `Select Definition` 里选 `Add Material`，弹出 `View/Edit Material`。
4. `Material Name` 改为 `Neo35`。

**Select Independent Material Properties（只指定独立属性）**

静磁问题里，四个可用材料属性中只需指定两个——在 Maxwell 里可以只输入 `Permeability (μ)` 和 `Magnetic Coercivity (Hc)`，另外两个由它们换算出来。这四个量和它们的关系是：

![图 12　永磁体四个参数之间的关系](/images/posts/pics/fig12-magnet-properties.png)

图里给出的关系是：

$$B_r = \mu_0 M_p = \mu_0 \mu_r H_c, \qquad \mu = \frac{B_r}{H_c}$$

其中 $\mu_r$ 是相对磁导率，$H_c$ 是磁矫顽力（图中横轴负方向的截距），$B_r$ 是剩磁（纵轴截距），$M_p$ 是磁化强度。所以只要给两个，另外两个可算。对话框里的 `Calculate Properties for` 下拉，就是在两套参数之间互相换算。

**用换算对话框输入：**

1. `Calculate Properties for ...` 下拉里选 `Permanent Magnet`，弹出 `Properties for Permanent Magnet` 窗口。
2. `Rel. Permeability (Mu)` 填 `1.05`，**先不要按回车**。
3. 点 `Hc` 旁的复选框，取消勾选。
4. 勾选 `Br/Mp` 旁的复选框。
5. `Mag. Retentivity (Br)` 填 `1.25`，按 `TAB` 或鼠标切换焦点，其余字段自动填上。
6. 点 `OK` 接受所有值并关闭。使用 `Calculate Properties` 时，关闭即自动把数据带回。

**手动输入的等价做法：**

1. `Rel. Permeability (Mu)` 填 `1.05`。
2. `Mag. Coercivity Magnitude (Hc)` 填 `-947350.85`。磁矫顽力是矢量量，对话框会展开 X、Y、Z 分量字段指定方向。
3. 点 `OK`，`Neo35` 作为本地材料出现在材料库。

> 需要矢量方向时，材料库里大多数材料默认取向是 x 轴 `(1,0,0)`。要改方向得先建坐标系再让材料与之对齐——库里一旦指定了方向矢量，只能这样改。
> 另外确认对话框顶部的 `Material Coordinate System Type` 是 `Cartesian`。

#### 4.1.5 指定磁化方向

材料属性必须与某个坐标系对齐。默认磁化方向沿 R 轴（或 x 轴），而本例铁芯的磁化方向指向**正 z 轴**，即比默认方向转 90°。

**先赋材料：**

1. 确认 `Material` 列表里 `Neo35` 高亮。
2. `Select Definition` 点 `OK`，把 `Neo35` 赋给 `core`。此时 `Properties` 里 `Orientation` 自动设为 `Global`。

**建相对坐标系：**

1. `Modeler > Coordinate System > Create > Relative CS > Rotated`。
2. 用鼠标把新坐标系的 X 轴与全局的 Z 轴对齐后点一下，生成 `RelativeCS1`，自动成为当前工作坐标系。

**完成对齐：**

1. 确保 `core` 选中。
2. 在 `Properties` 点 `Orientation` 旁的 `Value` 单元格，弹出可用坐标系列表。
3. 选 `RelativeCS1`：

   ![图 13　属性窗口：Material 为 Neo35，Orientation 为 RelativeCS1](/images/posts/pics/fig13-orientation.png)

4. 想回到全局坐标系，在历史树 `Coordinate Systems` 下点 `Global`：

   ![图 14　项目树里的 Global 与 RelativeCS1，以及挂在 Neo35 下的 Core](/images/posts/pics/fig14-tree-cs.png)

> 也可以用键盘输入指定新坐标系：按 `TAB` 把焦点移到屏幕底部输入区，输入精确坐标，本例 `(0, 0, 1)`；`TAB` 还能在 X、Y、Z 框间切换。

#### 4.1.6 Create SS430 and Assign to Plugnut（插头材料）

`SS430` 和 `ColdRolledSteel` 一样是非线性材料，相对磁导率要用 B-H 曲线定义。

**选中对象并创建材料：**

1. `Object` 列表里选 `plugnut`。
2. `Properties` 点 `Material Value`，选 `Edit`。
3. `Select Definition` 里点 `Add Material`。
4. `Material Name` 改为 `SS430`。
5. `Relative Permeability` 的 `Type` 从 `Simple` 改为 `Nonlinear`，值字段变成 `BH Curve` 按钮。

**输入 B-H 曲线**：点 `B-H curve` 按钮，弹出 `B-H Curve Entry`。

1. 选 `H` 列第 1 行，输入 `0.0`，按 `TAB`。
2. 用 `Append Rows` 按钮给表追加行，以容纳下表的数据。

   > 原文写“追加 9 行”，但下面一共 19 个点，第 1 行的 `0.0` 之外还要 18 行，所以按 18 行来加（或者连续使用 `Append Rows` 直到够用）。这是原文的一处笔误。

3. 逐点输入（H 单位 A/m，B 单位 T）：

| H (A/m) | B (T) |
|---|---|
| 0.0 | 0.0 |
| 143 | 0.125 |
| 180 | 0.206 |
| 219 | 0.394 |
| 259 | 0.589 |
| 298 | 0.743 |
| 338 | 0.853 |
| 378 | 0.932 |
| 438 | 1.01 |
| 517 | 1.08 |
| 597 | 1.11 |
| 716 | 1.16 |
| 955 | 1.20 |
| 1590 | 1.27 |
| 3980 | 1.37 |
| 6370 | 1.43 |
| 1.19e4 | 1.49 |
| 2.39e4 | 1.55 |
| 3.98e4 | 1.59 |

4. 最后一个值输完按 `Enter` 接受，`OK` 回到 `View/Edit Material`。

**保存并赋值：**

1. `View/Edit Material` 点 `OK`，保存材料与 B-H 曲线并加入材料库。
2. 确认 `SS430` 高亮，`Select Definition` 点 `OK`，赋给 `plugnut`。

#### 4.1.7 Accept Default Material for Background（背景用默认材料）

- `bgnd` 是唯一使用默认材料的对象。对象一创建，软件就自动赋一个默认材料，并显示在 `Properties` 窗口。
- 本例中 `vacuum` 对 `bgnd` 完全够用。

> 建模过程中也可以在创建下一个对象之前就把材料赋好。好处是：复制已赋材料的对象时，副本会保留材料赋值，能省不少重复操作。

### 4.2 Set Up Boundaries and Current Sources（边界与电流源）

材料设好后，要定义边界条件和电流源。它们通过项目树的 `Boundaries`、`Excitations` 条目设置，也可以用 `Maxwell 2D > Boundaries`、`Maxwell 2D > Excitations` 菜单。

默认情况下所有对象的表面都是 Neumann（自然）边界：磁场垂直于问题空间的边界，并在所有对象界面上连续。要完成本例，还必须显式定义两类：

- **暴露在问题区域之外的那部分表面上的边界**。因为把背景也算进了问题区域，这个暴露面就是 `bgnd` 的外表面。由于螺线管被假定离其它磁场或电流源非常远，这些边界定义为 **Balloon（气球）边界**。
- **线圈上的源电流**。线圈有 10000 匝，每匝流过 1 A，净源电流 **10000 A**。

> 不指定任何源或磁场（电流源、通过边界条件施加的外场、永磁体），Maxwell 2D 不会求解。本例里铁芯上的永磁体和线圈电流两者都是磁场源。

**Types of Boundary Conditions and Sources（本例用到的两种边界条件/源）：**

- **Balloon boundary（气球边界）**：只能加在求解区域的外边界上。用于模拟“结构距其它一切电磁源无穷远”的情形。
- **Current source（电流源）**：指定模型里流过某个对象的直流源电流。

这两个条件分别赋给几何里的两个对象：

- **bgnd**：在求解区域的外边界上，把该表面的**外侧各边**设为 balloon，用来模拟一个磁绝缘（isolated）的系统。**沿 Z 轴的那条边不赋**，因为对这个 `Cylindrical about Z` 问题来说，它就是旋转轴。
- **Coil**：把这个对象定义成 10,000 A 的直流电流源。电流在线圈截面上均匀分布，流向为截面正法线方向。

#### 4.2.1 Assign a Current Source to the Coil（给线圈加电流源）

在指定边界或源之前，必须先选中要施加条件的对象或表面。

1. 在建模窗口点选线圈，或在历史树里选 `coil`：

   ![图 15　选中 Coil 后（洋红色高亮）](/images/posts/pics/fig15-coil-selected.png)

2. `Maxwell 2D > Excitations > Assign > Current`，弹出 `Current Excitation`：

   ![图 16　Current Excitation：Name、Value、Ref. Direction](/images/posts/pics/fig16-current-excitation.png)

3. `Value` 填 `10000`，单位 `A`。
4. `Ref. Direction` 选 `Positive`，表示电流沿正 PHI 方向（本例中垂直纸面向里）。
5. `OK`，把名为 `Current1` 的源赋给 `coil`。
6. `Current1` 出现在项目树 `Excitations` 下。

> 静磁问题里电流总是均匀分布在整个对象上。`Positive` 在 XY 问题里是正 Z 方向，在 RZ 问题里是正 PHI 方向。
> 对话框还有 `Defaults` 选项卡，点 `Use Defaults` 可一键恢复默认设置。

#### 4.2.2 Assign Balloon Boundary to the Background（给背景加气球边界）

1. `Edit > Selection Mode > Edges`，选中背景对象上对应开放区域的三条边：先点第一条，再按住 `Ctrl` 点其余：

   ![图 17　被选中的三条外边](/images/posts/pics/fig17-edges-selected.png)

2. `Maxwell 2D > Boundaries > Assign > Balloon`。
3. 弹出 `Balloon Boundary`，`Name` 里是 `balloon1`，`OK`。
4. `Balloon1` 出现在项目树 `Boundaries` 下：

   ![图 18　项目树：Boundaries 下的 Balloon1、Excitations 下的 Current1](/images/posts/pics/fig18-tree-balloon.png)

> 笛卡尔（XY）模型里四条外边都可定义为边界。但轴对称（RZ）模型里，问题区域的**左边界不能加气球边界**——螺线管模型是轴对称的（代表绕中心轴旋转 360° 的器件截面），软件会自动对那条边施加另一种边界条件，把它当作旋转对称轴。

### 4.3 Set Up Force Computation（设置力计算）

1. `Edit > Selection Mode > Objects`，在建模窗口点 `core`。
2. `Maxwell 2D > Parameters > Assign > Force`，弹出 `Force Setup`。
3. `OK` 接受默认名，把力计算赋给 `core`。
4. 力计算出现在项目树 `Parameters` 下。

### 4.4 Set Up Inductance Computation（设置电感计算）

除了铁芯受力，线圈电感也是关心的量。

1. `Maxwell 2D > Parameters > Assign > Matrix`，弹出 `Matrix` 设置对话框。
2. 勾选 `Current1` 旁的 `Include` 复选框，把该电流激励纳入矩阵计算。

因为只有一个激励，返回电流只能取默认值（无穷远）；不过轴对称模型里电流在线圈自身内部返回，因为线圈绕 Z 轴旋转了 360°。

3. `OK`。
4. `File > Save`，保存边界、激励、参数的所有设置。

---

## 5 - Generating a Solution（生成解）

现在可以指定求解参数并生成解。本章要：

- 查看影响 Maxwell 2D 求解方式的判据；
- 生成静磁解。轴对称静磁求解器会算出问题区域内每一点的**磁矢位** $A_\varphi$，由此确定磁场强度 $H$ 与磁感应强度 $B$；
- 计算铁芯上的力（已用 `Parameters` 请求，会随常规求解自动完成）；
- 查看收敛过程与计算资源使用情况。

### 5.1 Add Solution Setup

用默认判据生成解。

1. 在项目树里右键 `Analyze`（或 `Analysis` 分组），选 `Add Solution Setup`：

   ![图 19　右键 Analysis → Add Solution Setup](/images/posts/pics/fig19-add-solution-setup.png)

2. 弹出 `Solve Setup` 窗口。

软件生成解时，会显式计算有限元网格每个节点上的场值，再对问题区域内其它位置做插值。

### 5.2 Adaptive Analysis（自适应分析）

`Solve Setup` 的选项卡依次是 `General`、`Convergence`、`Expression Cache`、`Solver`、`Defaults`。在 `General` 选项卡的 `Adaptive Setup` 区做设置：

![图 20　Solve Setup 的 General 选项卡](/images/posts/pics/fig20-solve-setup.png)

1. `Maximum Number of Passes` 填 **10**，即最多做 10 次自适应加密求解。

   这样软件会迭代求解，逐轮细化误差最大的网格区域。网格加密使高误差区更密，从而得到更准确的场解。

2. `Percent Error` 保持默认 **1%**。

   `Percent Error` 告诉软件在允许的 pass 数内要达到的目标误差。一旦达到，求解提前结束，哪怕还有剩余 pass。多数情况下默认值足以在合理时间内给出准确解。

满足任一判据后，求解完成，不再迭代。

> 每次迭代后，系统会计算系统总能量，以及其中由求解误差造成的百分比；然后检查请求的 pass 数是否完成，或最后两次的百分比误差及其变化量是否达到要求值。

**`Parameters` 区**（同在 General 选项卡）：

- `Solve Fields Only`：本例**不勾**，这样每次自适应求解后都会算力；
- `Solve Matrix`：`After last pass`（默认，最后一轮之后算矩阵）/ `Only after converging`（只在收敛后算）。本例保持默认。

对话框底部还有 `Use Default`（恢复默认）和 `HPC and Analysis Options...`（并行与高性能计算设置）。

### 5.3 Mesh Refinement Criteria（网格细化判据）

`Convergence` 选项卡的 `Standard` 区控制自适应期间的网格细化：

1. `Refinement Per Pass` 设为 **30%**：每轮自适应后三角形数量最多增加 30%。
2. `Minimum Number of Passes` 设为 **2**：不管初始解多准，至少解两轮。
3. `Minimum Converged Passes` 设为 **1**：设更大值会要求连续多次低于误差判据才停止。

### 5.4 Solver Residual（求解器残差）

`Solver` 选项卡里 `Nonlinear Residual` 保持 **0.0001**，规定每个解必须多接近地满足用于计算磁场的方程。其余字段保持默认。

点对话框底部 `OK`，完成 `Solve Setup`。

### 5.5 Start the Solution（开始求解）

1. 在 `Project Manager` 窗口右键 `Setup1 > Analyze`。

系统为结构生成初始有限元网格，屏幕底部 `Progress` 区出现进度条，显示网格生成与自适应求解进度：

![图 21　求解进度条；右键可 Abort / Clean Stop / Change Priority](/images/posts/pics/fig21-progress.png)

进度条上会写明当前在做什么，例如 `Solving for Magnetostatic adaptive pass 6 on Local Machine`，下面一行是当前子步骤（如 `Calc Convergence`）。右键菜单可 `Abort`（中止）、`Clean Stop`（干净停止）、`Change Priority`（改优先级）。

你得到的百分比能量误差、总能量或力可能和本文略有出入，结果应大体一致。

求解完成（或出错）后，`Message Manager` 会说明终止原因。正常时：

```
Normal completion of simulation on server: Local Machine
```

> 求解生成后，如果改了几何、材料属性或边界条件，系统会让这个解失效。**改了模型就必须重新求解**。

### 5.6 Monitoring the Solution（监控求解）

求解运行时，右键 Project Manager 里的求解设置条目即可查看：

![图 22　Setup1 右键菜单：Profile / Convergence / Solutions / Mesh Statistics](/images/posts/pics/fig22-monitor-menu.png)

- `Profile`：Solution 对话框的 Profile 选项卡，列出每个进程占用的计算资源（内存与计算时间）及累计值；
- `Convergence`：每次自适应 pass 的网格规模、误差计算与能量变化量；
- `Solutions`：参数计算结果，本例是 `core` 上的力；
- `Mesh Statistics`：各对象的三角形数量及各类三角形属性。

> 如果几次 pass 之后仍不收敛，问题多半定义有误——例如边界条件没设对。此时：1）右键进度条选 `Abort`；2）检查问题定义，再重新求解。

### 5.7 Viewing Convergence Data（查看收敛数据）

右键 `Setup1` 选 `Convergence`。本例跑完 8 次自适应 pass：

![图 23　收敛信息：左侧判据，右侧每一轮的结果](/images/posts/pics/fig23-convergence-table.png)

**Solution Criteria（左侧判据区）**

- `Number of passes`：自适应 pass 已完成多少、最多允许多少、最少要求多少。本例已完成 8，`Maximum` 10，`Minimum` 2。
- `Target Error`：Add Solution Setup 里填的百分比误差目标，本例 1%。
- `Energy Error`：最近一次求解的百分比误差。因为小于 `Target Error`，解被视为已收敛——本例 0.69%。
- `Delta Energy`：最近两次解之间百分比误差的变化量，本例 0.003%。

**Completed Solutions（右侧逐轮结果）**

- `Pass`：已完成的解序号。上图共 8 轮。
- `Triangles`：该轮解所用网格的三角形数（原文这句误写成 tetrahedrons，2D 模型里其实是三角形）。第 8 轮为 880。
- `Total Energy (J)`：该轮解的总能量，单位焦耳。第 6 轮为 1.9385 J。
- `Delta Energy (%)`：本轮与上一轮总能量之差，换算成上一轮的百分比。第 6 轮为 0.010804%。
- `Energy Error (%)`：该轮解的能量百分比误差。第 8 轮为 0.698%。

> 由于机器差异以及各版本网格划分差异，你自己的解可能略有不同。

### 5.8 Plotting Convergence Data（绘制收敛数据）

默认是表格，也可以画成图。要画每次 pass 的能量误差：

- 在 `Convergence` 选项卡点 `Plot` 单选按钮，用下拉菜单选 `Energy Error` 作为 Y 轴：

![图 24　能量误差随自适应 pass 下降（X 轴 Pass，Y 轴 Energy Error %）](/images/posts/pics/fig24-convergence-plot.png)

图形化更容易看出收敛趋势。也可以用 `Convergence Display` 下其它命令，画三角形数、总能量或能量变化量。

### 5.9 Viewing Statistics（查看统计信息）

点 `Profile` 选项卡查看求解消耗的计算资源：

![图 25　Profile 表：每个 pass 的任务、耗时、内存与信息](/images/posts/pics/fig25-profile-table.png)

方框顶部显示求解开始时间。下面为每一次自适应场解与网格细化步骤逐行列出：

- `Task`：所用的系统命令名称；
- `Realtime`：该步骤实际耗时；
- `Cputime`：CPU 花在该步骤上的时间；
- `Memory`：占用的内存量；
- `Information`：三角形数、CPU 数以及该过程相关的其它信息。

除逐行记录外，表里还有 `Adaptive Passes Converged`、`Solution Process`（含 `Elapsed time` 总耗时）、`Total`（`Status: Normal Completion`）等汇总行。数据超出一屏会出现滚动条，也可以点 `Export...` 导出。看完点 `Close`。

---

## 6 - Analyzing the Solution（分析结果）

拿到静磁解后，用后处理功能分析：

- 检查算出来的力；
- 绘制螺线管内部及周围的磁通与磁场。

### 6.1 View Force Solution（查看力）

右键 `Parameters` 下的 `Force1`，选 `View Solution`：

![图 26　项目树：Force1 → View Solution](/images/posts/pics/fig26-view-solution.png)

`Force` 选项卡里可以看到 `Parameter` 为 `Force1`、`Force Unit` 为 `newton`、`Pass` 序号（截图里为 7）以及分量的结果表：

![图 27　力结果表：F(z) 为负值，说明沿 −Z 方向](/images/posts/pics/fig27-force-table.png)

原文的结论：铁芯上的**净力约 117 N**，方向**负 Z**（把铁芯往螺线管里拉）；由于轴对称，R 方向没有力的分量。截图里 `F(z)` 显示 `-119.13`，与正文的 117 N 有 2 N 左右的出入，原文未解释这处差异（网格、机器与版本都会带小幅波动）。点 `Close` 关闭。

### 6.2 Plot the Magnetic Field（绘制磁场）

在整个问题区域上画磁场图。

1. 在 Modeler 窗口任意位置点一下，按 `Ctrl+A` 选中所有对象。
2. 从 Project Manager 的 `Field Overlays` 区（或 `Maxwell 2D > Fields` 菜单）选 `Fields > H > MagH`，弹出 `Create Field Plot`：

   ![图 28　Create Field Plot：数量、类别、对象与上下文设置](/images/posts/pics/fig28-create-field-plot.png)

   对话框里几个位置对照（原文正文只提到 `MagH`、`In Volume` 默认已选、数据源默认最后一轮自适应 pass）：

   - `Specify Name` / `Specify Folder`：给这张图命名、指定存放目录；
   - `Fields Calculator...`：打开场计算器自定义要画的量；
   - `Category`：量类别，默认 `Standard`；
   - `Quantity` 列表：`Flux_Lines`、`A_Vector`、`Mag_H`、`H_Vector`、`Mag_B`、`B_Vector`、`Jphi`、`J`、`energy`、`coEnergy`、`Ohmic_Loss`、`surfaceForceDensity`、`Temperature` 等；
   - `In Volume` 列表：要出图的对象（`Plugnut`、`Core`、`Coil`、`Yoke`、`Bonnet`、`bgnd`、`background`、`AllObjects`）；
   - `Context` 区：`Solution`（默认 `Setup1 : LastAdaptive`）、`Field Type`（`Fields`）、`Intrinsic Variables`；
   - 右下一个复选框 `Plot on edge only`（只在所选 volume 的边界面出图）、`Streamline`（流线）；
   - `Save As Default`：把当前设置存为默认。

3. `MagH`、`In Volume`、所有对象都已是默认（因为是从选中对象启动的），数据源默认 `LastAdaptive`。
4. 可选：勾 `Plot on edge only`，只在所选 volume 的边界面出图；勾 `Streamline` 出流线。
5. 点 `Done`，得到默认色标的 MagH 云图：

   ![图 29　默认色标下的 MagH 云图](/images/posts/pics/fig29-magh-default.png)

6. 双击色标（color key），弹出 `Modify Plot`，点 `Scale` 选项卡。
7. 点 `Use Limits` 单选按钮，在 `Min` 里填 **1000**：

   ![图 30　Modify Plot 的 Scale 选项卡：Num. Division、Use Limits、Linear/Log、单位](/images/posts/pics/fig30-scale-tab.png)

   这一页的其它控件：

   - `Num. Division`：色阶分几档，图中为 15；
   - `Auto` / `Use Limits` / `Specify Values`：自动取值、按上下限、或逐档指定；
   - `Min`、`Max`：色标上下限；`dB` 复选框切分贝显示；
   - `Units`：图中为 `A_per_m`；
   - `Linear` / `Log`：线性或对数色标；
   - `Auto Scale Options`：`Limit Max/Min precision to 4 digits`，限值保留几位小数；
   - `Number Format`：`Type`、`Width`、`Precision`，图中为 `Auto` / 9 / 4；
   - 底部 `Real time mode` 勾上后，改动即时生效。

   > 这里有个原文自身的不一致要提醒你：正文说“在 `Min` 里填 1000”，但截图里显示的是 `Min = 74.0930`、`Max = 1000.0000`。按字面把 `Min` 填成 1000 会大于上限而被拒绝，实际效果对应的是把**上限**压到 1000、下限保留自动值。

8. 点 `Apply`，图按新的下限更新，低场区层次更清楚。
9. 点 `Close`，得到最终图：

   ![图 31　限制下限后的 MagH 云图，色标单位 A/m](/images/posts/pics/fig31-magh-limited.png)

10. `File > Save` 保存到此为止的所有操作。

> 色标单位是 **A/m**，即磁场强度 $H$ 的单位；它和磁感应强度 $B$（特斯拉）不是同一个量。

---

## 7 - Adding Variables to the Solenoid Model（给模型加变量）

现在要用 Maxwell 做参数化求解。本章示范如何给模型加设计变量：

- 加一个几何变化：把铁芯与插头之间的距离定义成变量，求解时可扫描；
- 定义一个源电流变量并赋给线圈；
- 请求在求解中把铁芯受力与线圈电感算成「铁芯位置」与「线圈电流」的函数。

**变量代表什么**：本章定义的几何设计变量，表示铁芯与插头之间**相对标称设计增加的间隙**。让这两个对象的距离变化，就能模拟螺线管在一段铁芯位置范围内的行为。求解时 `deltagap` 从 0.0 变到 0.5 in，对应间距从 0.075 in 变到 0.575 in；铁芯永远不会真的碰到插头，保留 0.025 in 的最小空气隙：

![图 32　deltagap、最小/最大气隙与 0.025 in 的保留空气间隙](/images/posts/pics/fig32-gap-dimension.png)

先另存一份：`File > Save As`，把工程副本存成 `Actuator_param`。后面都在这个参数化工程上操作。

### 7.1 Adding Geometric Variables（添加几何变量）

在 Maxwell 建模器里参数化几何有很多办法。本例用 `Edit > Arrange > Move`，把变量赋给**移动距离**，之后 Parametric Analysis 通过改变这个变量来移动铁芯。

其它做法例如：在创建铁芯的 rectangle 命令里用变量代替精确坐标，这样矩形角点可变，铁芯既能移动也能变形。但所有几何参数化都遵循同一套基本流程：

- 在创建几何对象时，把一个或多个点/尺寸设为变量；
- 给变量一个默认值；
- 指明该变量用于优化（Optimization）、灵敏度（Sensitivity）或调谐（Tuning）分析；局部设计变量自动对参数化分析可用；
- 指定参数化分析时的取值范围。

**给 core 加变量：**

1. 在 Modeler 窗口点选 `core`，或在历史树里选它。
2. `Edit > Arrange > Move`，建模器切到移动模式，状态栏提示选参考点。
3. 在原点点击给参考点；也可在状态栏键盘输入区输入 `(0, 0, 0)` 后回车。
4. 沿 Z 轴点一下给目标点；也可输入 `(0, 0, 0.2)` 后回车。

   > 选哪两个点不重要，这一步只是要在模型历史里留下一条 `Move` 命令，真正的位移由变量控制。

5. `Properties` 窗口更新到 `Command` 卡片，把 `Move Vector` 行的 `Value` 在 Z 方向填成 `deltagap`，确认 X、Y 位移为 0，回车：

   ![图 33　Command 卡片：Move Vector 的 Z 分量填 deltagap](/images/posts/pics/fig33-move-command.png)

6. 弹出 `Add Variable` 对话框，说明你在数值字段里输入了变量。`Value` 填 `0.0`：

   ![图 34　Add Variable：Name 为 deltagap，Type 为 Local Variable](/images/posts/pics/fig34-add-variable-gap.png)

7. 点 `OK` 完成几何变量赋值。

> 若在 `Modeler Options` 里设了 `Edit Properties of New Primitives`，这里弹出的会是完整的 `Properties` 对话框。

### 7.2 Set the Coil Current to a Variable（把电流设为变量）

变量不仅用于几何移动或形状改变，也能用在材料、边界和激励里。

1. 在项目树 `Excitations` 区**双击** `Current1`。
2. 弹出 `Current Excitation`，把 `Value` 里的 `10000` 换成变量 `curr`，`OK`。
3. `Add Variable` 里 `Unit` 选 `A`，`Value` 填 `10000`：

   ![图 35　把电流值替换成变量 curr，并给 10000 A 默认值](/images/posts/pics/fig35-current-variable.png)

4. 点 `OK` 完成赋值。

### 7.3 Set Variable Ranges for Parametric Analysis（设扫描范围）

1. `Maxwell 2D > Optimetrics Analysis > Add Parametric`，弹出 `Setup Sweep Analysis`。
2. `Sweep Definitions` 选项卡点 `Add`，弹出 `Add/Edit Sweep`，默认已选中一个变量。
3. 确认变量为 `deltagap`、类型为 `Linear Step`，然后填：`Start` = 0.000，`Stop` = 0.500，`Step` = 0.050。
4. 点 `Add`，把这条规格送到右侧表格。
5. 把变量切到 `curr`，类型改为 `Linear Count`，填：`Start` = 0，`Stop` = 1500，`Count` = 11。

6. 再点 `Add`，右侧应有两条记录：

   ![图 36　Add/Edit Sweep：deltagap 线性步长、curr 线性点数](/images/posts/pics/fig36-sweep-dialog.png)

   `Add/Edit Sweep` 的扫描类型有：`Single value`、`Linear step`、`Linear count`、`Decade count`、`Octave count`、`Exponential count`；右侧表格列出 `Variable` 与 `Description`，可 `Update` 或 `Delete` 选中行。

7. `OK` 关闭。
8. `Setup Sweep Analysis` 里切到 `Options` 选项卡，勾选 `Copy geometrically equivalent meshes`。这样电流变化时求解器能复用网格，省剖分与整体时间。
9. 同样在 `Options`，确认 `Save Fields and Mesh` 已勾选（后画场图与动画靠它）。
10. 切到 `Calculations` 选项卡，点 `Setup Calculations`，弹出 `Add/Edit Calculation`。
11. 在 `Trace` 选项卡的 `Category` 里选 `Force`，点 `Add Calculation`。
12. 再在 `Category` 里选 `L`，点 `Add Calculation`。
13. 点 `Done` 回到 `Setup Sweep Analysis`，此时两条计算已经列在表里：

    ![图 37　Calculations 选项卡：Force1.Force_z 与 Matrix1.L(Current1,Current1)](/images/posts/pics/fig37-calculations.png)

参数化设置基本完成。关闭前还有几点值得记：

- `Table` 选项卡可以直接编辑单条记录，或增删整行；
- `General` 选项卡可以为设计里**没参与扫描**的变量设值，还能在 `Sim Parameters` 区选求解设置；
- `Options` 选项卡决定是否为后处理保存 `Fields` 和 `Mesh`。

14. 点 `OK` 关闭对话框。

### 7.4 Redefining Zero Current Sources（改写零电流取值）

变量表此时填满，共 **121 条 setup**，对应 `deltagap` 与 `curr` 每种组合。但 `curr` 从 0 A 开始扫，解全零场纯属浪费时间；而且既然要复用网格，起始行就得能给出整体上足够好的网格。所以把 `curr` 列所有 0 换成 **−1 A**。

1. 在项目树双击 `Optimetrics` 下的 `ParametricSetup1`，弹出 `Setup Sweep Analysis`。
2. 选 `Table` 选项卡。
3. 滚动表格，把 `curr` 为 `0A` 的每一行改成 `-1A`。
4. 点 `OK` 完成修改。

### 7.5 Save Variables and Parameter Setup（保存）

- 选 `File > Save`。`Solenoid_param` 几何被保存，可以进入参数化模型的求解。

> 原文这里的工程名前后不一致：章首先说另存为 `Actuator_param`，这一句又写成 `Solenoid_param`。两者指同一个参数化副本，按你实际另存的名字走即可。

---

## 8 - Generating a Parametric Solution（生成参数化解）

几何约束与参数化变量表都设好了，现在生成参数化解。本章要：

- 对原始模型的每个变体分别生成静磁解；
- 把铁芯受力算成「铁芯位置」与「线圈电流」的函数（已用 `Parameters` 请求，自动完成）；
- 把线圈电感算成同样两个量的函数（同理）；
- 复查参数化分析的 `Convergence`、`Profile` 与 `Force` 结果。

### 8.1 Model Verification（模型校验）

先快速确认变量表里的几何扫描参数都能生成有效几何。

1. 选 `View > Animate`，再选 `New`，弹出 `Setup Animation` 窗口。
2. `Start` 填 `0`，`Stop` 填 `0.5in`（与扫描设置一致）；截图里 `Steps` 为 `15`，原文正文只提到 Start 与 Stop 两项。

   ![图 38　Setup Animation：deltagap 0 → 0.5in](/images/posts/pics/fig38-animate-model.png)

3. `OK`。
4. 弹出 `Animation` 对话框，建模窗口里模型随 `deltagap` 连续运动。

   > 注意在整个 `deltagap` 取值范围内，**几何没有发生重叠**。

5. `Animation` 对话框里选 `Close` 结束动画。

### 8.2 Start the Parametric Solution（开始求解）

按惯例**先解标称（nominal）问题**确认设置正确；标称能正常求解，参数化解一般也没问题。

**解标称问题：**

1. 在 Project Manager 右键 `Analysis` 下的 `Setup1`，快捷菜单选 `Analyze`，按标称参数生成解。
2. 解完后右键 `Setup1` 选 `Convergence` 查看：`Triangles` 应随 pass 增加，`Energy Error` 降到 1% 以下。

**解参数化问题：**

参数化表每一行都要解，按机器性能每行几分钟。设置时勾了 `Copy Geometrically Equivalent Meshes`，时间会改善；仍建议留出 10～15 分钟。

- 右键 Project Manager 里 `Optimetrics` 下的 `ParametricSetup1`，快捷菜单选 `Analyze`，求解开始。

> 你得到的百分比能量误差、总能量、电感或力与本文有差异是正常的，结果应大体一致。

### 8.3 Monitoring the Solution（监控求解）

参数化分析时 `Progress` 窗口显示**两条**进度条：

![图 39　双进度条：上面是整表进度，下面是当前行的求解进度](/images/posts/pics/fig39-param-progress.png)

- **上面一条**：分析表总体进度，本例因 `deltagap` 与 `curr` 组合共 **120 个分析**（`Solved / Solving / Remaining` 分列）；
- **下面一条**：当前这一行的常规求解进度（如 `Solving for Magnetostatic adaptive pass 9`）。

### 8.4 Viewing Parametric Solution Data（查看某一行数据）

1. 右键 Project Manager 的 `Results`，快捷菜单选 `Solution Data`。弹出 `Solutions`，默认设计变量为 `Nominal`。
2. 点设计变量旁的省略号按钮，弹出 `Set Design Variation`。
3. 取消勾选 `Use nominal design`，表里列出 `curr` 与 `deltagap` 的所有组合：

   ![图 40　Set Design Variation：取消 nominal 后可任选一行](/images/posts/pics/fig40-set-variation.png)

4. 点选任意一行使其高亮，`OK`。
5. `Solutions` 里的设计变量此时显示该组变量值对应的 profile、收敛信息、力等。

### 8.5 Viewing Parametric Convergence Data（查看参数化收敛）

选定设计变量后，选 `Convergence` 观察该行的收敛过程。例如选 `Curr = -1A`、`deltagap = 0.1in`：

![图 41　该变量组的收敛表：8 轮，1249 个三角形，误差 0.657%](/images/posts/pics/fig41-variation-convergence.png)

- `Triangles` 列显示网格被逐轮加密，对应 `Energy Error` 降到 1% 以下；
- 点 `Plot` 单选按钮，可把 `View` 从 `Table` 切成图，并选 X、Y 轴要画的量；
- 左下有 `Save Defaults` / `Clear Defaults`，可保存或清除这套显示设置。

### 8.6 Plotting Parametric Convergence Data（按变量画结果）

除逐行看结果，还能把结果画成设计变量的函数。

1. 右键 `Optimetrics` 下的 `ParametricSetup1`，选 `View Analysis Results`，弹出 `Post Analysis Display`。
2. 用下拉菜单选 `deltagap` 作为 X 轴变量。多变量参数化会先弹 `Setup Plot`。
3. `curr` 选 `1050A`，点 `OK`。
4. 想看线圈电感，就在 Y 轴下拉里选 `L (Current1, Current1)`。
5. 点 `Set Other Sweep Variables Value` 可以换别的 `curr` 值看性能。

![图 42　Post Analysis Display：力随 deltagap 变化的曲线](/images/posts/pics/fig42-postanalysis-result.png)

### 8.7 Viewing Parametric Solver Profile（查看求解器 profile）

1. 在 `Post Analysis Display` 里选 `Profile` 选项卡，表格列出每个变体的 `Variation`、`curr`、`deltagap`、`Start`、`Stop`、`Elapsed`、`Analysis Machine`，右下有 `Export...`：

   ![图 43　Profile 选项卡：逐变体的起止时间与耗时](/images/posts/pics/fig43-postanalysis-profile.png)

2. 在表里点选 `Variation 8`。
3. 点 `Solver Profile` 按钮。
4. 弹出 `Solutions`，已加载该设计变量并停在 Profile 选项卡，逐条列出 `Task`、`Realtime`、`CPU time`、`Memory`、`Information`（三角形数、矩阵规模、磁盘占用等）。
5. 点 `Close` 关闭 `Solutions`。
6. 再点 `Close` 关闭 `Post Analysis Display`。

---

## 9 - Plotting Results from a Design Variation（按设计变量绘图）

有了各设计变量的结果，就可以用后处理器做报告、画多变量场图。本章要：

- 做一张「力 vs 间隙」报告，每个电流等级一条曲线；
- 为某个设计变量设置「按该变量画场图」；
- 用 `deltagap` 的取值做场图动画。

### 9.1 Access Parametric Post Processor（进入后处理器）

1. 选 `Maxwell 2D > Results > Create Magnetostatic Report > Rectangular Plot`。也可右键 Project Manager 的 `Results`，快捷菜单里选 `Create Magnetostatic Report > Rectangular Plot`。弹出 `Report` 对话框：

   ![图 44　Report 对话框的 Trace 选项卡](/images/posts/pics/fig44-report-trace.png)

   对话框里的位置对照（原文正文只交代了“`Primary Sweep` 选 `deltagap`、`Category` 选 `Force`、到 `Families` 页设 `curr`”这三件事）：

   - 左侧 `Context`：`Solution` 下拉（默认 `Setup1 : LastAdaptive`）、`Parameter` 下拉；
   - `Primary Sweep`：`deltagap`，右边是 `All` 下拉；
   - `X:` 保持 `Default`（即 `deltagap`）；`Y:` 为要画的量，截图里是 `Force1.Force_z`（旁边有 `Range Function...` 可做范围运算）；
   - `Category` 列表：`Variables`、`Output Variables`、`Force`、`Coupling Coeff`、`Lnom`、`MagFlux`、`MagFluxNom`、`Design`、`Expression Cache`、`Expression Converge` 等；
   - `Quantity`（如 `Force1.Force_z`）与 `Function`（`<none>`、`abs`、`acos`、`acosh`、`ang_deg`、`ang_rad`、`asin`、`atan` 等）；
   - 左下 `Update Report`（`Real time`）、`Output Variables...`、`Options...`；底部 `New Report`、`Apply Trace`、`Add Trace`、`Close`。

2. 确认 `Primary Sweep` 变量是 `deltagap`。
3. 确认 `Category` 里选的是 `Force`。
4. 点 `Families` 选项卡设置要画的 `curr` 取值。
5. 在 `Families` 里可以选 `Sweeps`，也可以逐条勾选具体变体：

   ![图 45　Families 选项卡：按电流值生成曲线族](/images/posts/pics/fig45-report-families.png)

6. 点 `New Report`，得到「力 vs 间隙」的一族曲线：

   ![图 46　力-气隙曲线族，图例列出每个 curr 取值](/images/posts/pics/fig46-force-family-plot.png)

7. 点 `Close` 关闭 `Report` 对话框查看曲线。

### 9.2 Plotting Fields of a Design Variation（按变量画场图）

要画某个设计变量的场图，前提是参数化设置时保存了场——也就是第 7 章 `Options` 里勾过的 `Save Fields and Mesh`。

**应用某个已求解的变量组合：**

1. 用 `Maxwell 2D` 菜单或右键菜单里的 `Results > Apply Solved Variation`，弹出 `Set Design Variation`：

   ![图 47　Apply Solved Variation：取消 nominal，选定一行](/images/posts/pics/fig47-apply-variation.png)

2. 取消勾选 `Use nominal design`。
3. 滚动到 `curr = 1500A`、`deltagap = 0.5in` 那一行，点一下高亮。
4. 点 `OK`，它成为新的「标称设计」，可以据此画场图。

> 注意应用设计变量后模型视图的变化。

**为该变量组合画场图：**

1. `Edit > Select All`，或建模窗口点一下按 `Ctrl+A`，模型所有对象高亮。
2. `Maxwell 2D > Fields > Fields > H > Mag_H`，弹出 `Create Field Plot`。
3. 点 `Done` 接受绘图定义，生成场图：

   ![图 48　变量被应用后的 MagH 场图（铁芯已上移）](/images/posts/pics/fig48-magh-variation.png)

4. 右键图例 `Key`，快捷菜单选 `Modify`。
5. 点 `Scale` 选项卡。
6. 因为场图被铁芯内高场主导，点 `Log` 单选按钮改用对数色标，才能看清低场区分布。
7. 点 `Close` 关闭对话框。

**跨变量做场图动画**：想看场如何随间隙大小变化，就做动画。

1. 右键 Project Manager 里 `Field Overlays` 文件夹下的 `Mag_H`。
2. 快捷菜单点 `Animate`，弹出 `Setup Animation`。
3. `deltagap` 的所有取值默认全选，`OK` 开始动画：

   ![图 49　Setup Animation：deltagap 从 0 到 0.5in 共 11 个取值](/images/posts/pics/fig49-animate-field.png)

4. 点 `Export` 可把动画存成 `.gif` 或 `.avi`。
5. `Animation` 对话框点 `Close`。

---

## 10 - Exit the Electronics Desktop（退出）

到这里，这个 2D 静磁螺线管的入门问题就完整走完了。收尾两步：

1. `File > Save` 保存工程、图与报告。Ansys Electronics Desktop 会把包括你生成的图在内的所有数据保存下来，供以后使用。
2. `File > Exit` 退出软件。

---

## 附录 A：界面术语对照

- `Solution Type`：求解类型 → `Magnetostatic`
- `Geometry Mode`：几何模式 → `Cylindrical about Z`
- `Set Model Units`：模型单位 → `in`
- `Draw > Rectangle` / `Draw > Line`：矩形 / 多段线
- `Draw > Region`：自动生成背景区域
- `Keyboard Entry`：键盘输入模式，按 `TAB` 进入
- `bgnd` / Region：求解区域（背景对象），材料 `vacuum`
- `Select Definition`：材料选择对话框
- `View/Edit Material`：材料属性编辑对话框
- `Relative Permeability`：相对磁导率，非线性时改用 B-H 曲线
- `B-H Curve Entry`：B-H 曲线输入窗，`Normal` / `Intrinsic`
- `Magnetic Coercivity (Hc)`：磁矫顽力 → `-947350.85` A/m
- `Mag. Retentivity (Br)`：剩磁 → `1.25` T
- `Relative CS > Rotated`：旋转相对坐标系 → `RelativeCS1`
- `Orientation`：材料取向（对齐到哪个坐标系）
- `Balloon Boundary`：气球边界 → `balloon1`
- `Current Excitation`：电流激励 → `10000` A，`Positive`
- `Parameters > Force`：力参数 → `Force1`
- `Parameters > Matrix`：电感矩阵参数 → `Matrix1`
- `Maximum Number of Passes`：最大自适应轮次 → 10
- `Percent Error`：目标误差 → 1%
- `Refinement Per Pass`：每轮细化比例 → 30%
- `Nonlinear Residual`：非线性残差 → 0.0001
- `Solve Matrix`：矩阵求解时机 → `After last pass`
- `Setup Animation`：几何/场动画设置
- `Optimetrics > Parametric`：参数化分析 → `ParametricSetup1`
- `Linear Step` / `Linear Count`：线性步长 / 线性点数
- `Apply Solved Variation`：应用已求解的变量组合
- `Set Design Variation`：选择设计变量组合
- `Post Analysis Display`：参数化结果汇总窗口（Result / Profile 页）

## 附录 B：结果对照

- 铁芯受力：约 117 N（界面 `F(z) = -119.13`），方向 −Z
- 自适应 pass 数：8（上限 10）
- 第 8 轮三角形数：880
- 最终能量误差：0.698%
- 参数化组合：121 行 setup，实解 120 个
- 某变量组（`curr` −1A / `deltagap` 0.1in）：8 轮，1249 三角形，误差 0.65658%
- 气隙范围：0.075 ～ 0.575 in（`deltagap` 0 ～ 0.5）

## 附录 C：原文自身的不一致（已逐处标注）

校对时发现原文有几处前后不符，本文按“照抄数据 + 就地提示”处理，不擅自统一：

1. **力的数值**：正文写“约 117 N”，截图 `F(z)` 为 `-119.13`。
2. **色标上下限**：正文说“在 `Min` 填 1000”，截图是 `Min = 74.0930`、`Max = 1000.0000`。
3. **`Append Rows` 行数**：SS430 的 B-H 曲线要 19 个点，正文说追加 9 行（应为 18 行）。
4. **参数化工程名**：章首另存为 `Actuator_param`，章末又写 `Solenoid_param`。
5. **`Triangles` 的定义**：原文写成“四面体数量（tetrahedrons）”，2D 模型里是三角形。
6. **`View > Animate` 的 `Steps`**：正文只提 Start 与 Stop，截图里还有 `Steps = 15`。

## 附录 D：容易踩的坑

1. **单位没选 `in`**：原文尺寸都是英寸，忘了改会让几何放大 25.4 倍，气隙与边界全部失真。
2. **多段线没闭合**：最后一个顶点需点两次（或按两次回车），否则生成的是开放线而不是 sheet，赋材料会失败。
3. **RZ 模型给对称轴加 Balloon**：`Cylindrical about Z` 的左边界是对称轴，不允许加气球边界。
4. **材料赋错对象**：`ColdRolledSteel` 给 yoke/bonnet，`SS430` 给 plugnut，永磁体 `Neo35` 只给 core。
5. **永磁体方向没改**：默认沿 x 轴，本例要沿 +Z，必须建 `RelativeCS1` 并在 `Orientation` 里选中。
6. **勾了 `Solve Fields Only`**：力不会算，后面 `Force1` 无结果。
7. **参数化没勾 `Save Fields and Mesh`**：`Apply Solved Variation` 与场图动画都做不了。
8. **忘了把 `curr` 的 0A 改成 −1A**：白算一轮零场，首行网格质量也差，影响后续复用。
9. **改了几何没重解**：Maxwell 会自动让旧解失效，看到结果为空就是这个原因。

---

原文：*Getting Started with Maxwell: A 2D Magnetostatic Solenoid Problem*, Release 2021 R2, ANSYS, Inc. © 1986–2021。本文为学习用途的中文整理，49 张界面截图均取自原文，版权归 ANSYS, Inc. 所有。
