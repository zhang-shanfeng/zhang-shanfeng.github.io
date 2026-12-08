---
title: 'ANSYS Maxwell 3D 旋转执行器建模入门（全文中文对照教程）'
date: '2026-12-08T12:48:22+08:00'
draft: false
lastmod: '2026-12-08T12:48:22+08:00'

categories: ['Maxwell']
tags: ["ANSYS Maxwell", "静磁场", "旋转执行器", "TEAM24", "布尔运算", "扫掠", "B-H 曲线", "参数化扫描", "教程"]
slug: "maxwell-3d-rotational-actuator-tutorial"
cover: "/images/posts/pics/fig14-bmag-plot.png"
covercaption: "两电枢中垂面上的磁通密度幅值云图"
nolastmod: true
showtoc: true
comments: true
math: false
---

ANSYS 官方 Getting Started 教程（Maxwell 3D Designing a Rotational Actuator，2021 R2，55 页）的全文中文对照版，15 张原版插图全部按原位收录：从 0 建 TEAM24 旋转执行器几何（圆柱相减、磁极盒镜像、线圈截面沿路径扫掠与圆柱求交、截面分割出端子）、arm_steel 非线性材料 20 点 B-H 曲线、675.5 A 激励、转矩与电感矩阵、矩阵分组功能的两种串并联算例、B_Vector / B_Mag 场图，到 angle 0～30° 参数化扫描与 L 曲线；界面术语保留英文，界面构成一律用列表说明，并附原文自身七处前后不一致的标注。

<!--more-->

这是 ANSYS 官方入门文档 *Getting Started with Maxwell: Designing a Rotational Actuator*（Release 2021 R2，2021 年 7 月，共 55 页）的**全文中文对照版**。

- 原文章节结构（1～7 章）、小节顺序、每个对话框的设置项、所有数值全部保留；
- **原文 16 幅插图全部收录**，编号 `图 1`～`图 16` 与原文出现顺序一致，插在对应步骤处；
- 菜单、对话框、字段名一律保留英文原名，方便对着英文界面操作；
- 原文的 `Note:` 提示保留为引用块——那些往往正是容易踩坑的地方；
- 原文的版权页、目录、索引（第 1–8 页、第 51–55 页）不含操作信息，未收录。

> 本篇是*瞬态问题*（*Getting Started with Maxwell: Transient Problem*）的前置篇：那篇的几何直接从这里保存的 `Rotational_actuator.aedt` 复制过去。

## 阅读约定

- 程序步骤用编号列表；单个项目符号表示只有一步。
- 粗体表示**键盘输入**、**屏幕提示/选项/对话框名称**、**菜单命令**（如 `Draw > Cylinder`），或**键帽**（如 `Enter`）。
- 斜体表示强调、出版物标题，或需要替换成实际值的占位符。
- `Ctrl+D` 这种加号表示同时按：先按住修饰键，再按最后那个键。
- 命令有三种入口：**Ribbon 功能区**、**菜单栏**、**右键快捷菜单**。
- 任何对话框按 `F1` 可打开对应的上下文帮助。

---

## 1 - Introduction（引言）

这本入门指南写给 Maxwell 新手，也写给想快速重新熟悉 Maxwell 的老用户。它带你一步步**创建、求解、分析一个旋转执行器的静磁问题**。

走完这本书，你会掌握这些操作：

- 画出几何模型；
- 修改模型的设计参数；
- 给设计参数赋变量；
- 指定设计的求解设置；
- 校验设计设置（validate）；
- 运行 Maxwell 仿真；
- 画磁通密度矢量图；
- 做参数化分析；
- 用保存下来的参数化场数据做动画。

### 1.1 Maxwell Solution Types（Maxwell 的求解类型）

Maxwell 是交互式软件包，用**有限元分析（FEA）**求解电磁场问题。它集成在 Ansys Electronics Desktop 的统一界面里，同时包含 2D 与 3D 求解器；本指南只讲 3D（2D 例子在另一本 2D Getting Started Guide 里）。

Maxwell 3D 支持以下六种独立求解类型：

- **Magnetostatic（静磁）**：由用户指定的直流电流密度分布、永磁体或外加磁场产生的**线性与非线性**三维磁场。材料可以是非线性、各向异性的。可另外计算转矩、力、自感与互感。**本篇就是这一类。**
- **Harmonic（谐波稳态）**：随时间正弦变化的稳态磁场，由用户指定的交流电流分布（同频、初相可不同）或外加磁场在实心大块导体中激起涡流；解中包含位移电流，可算近场电磁波辐射。
- **Transient（瞬态）**：由永磁体、导体、以及电压源/电流源驱动的绕组产生的时域磁场，源波形可任意，可含旋转或平移运动。
- **Electrostatic 3D（静电场）**：由用户指定的电压与电荷分布在非导电区产生的三维电场，可算转矩、力、电容。
- **Electric DC Conduction（直流传导）**：导体中由电压、电场、电流密度空间分布表征的三维场，可算功率损耗，还支持绝缘材料中场的可选仿真。
- **Transient 3D Electric（瞬态电场）**：由随时间变化的电压、电流、电荷分布产生的三维电场。

此外 Maxwell 还能与其他仿真器耦合：与 Workbench 耦合做热与应力分析，与 HFSS 耦合做铁氧体分析，与 Twin Builder 耦合做有限元/电路协同仿真。

### 1.2 The Maxwell Desktop（Maxwell 桌面）

下图标出了 Maxwell 桌面各个区域：

![图 1　Maxwell 桌面（Ansys Electronics Desktop）的分区](/images/posts/pics/fig01-maxwell-desktop.png)

原文只交代了“下图显示桌面的不同部分”，按界面惯例分区为：

- **Project Manager**（项目管理器，也就是 project tree，左上）：工程与设计树；
- **Properties**（属性窗，左下）：选中对象的属性表；
- **3D Modeler window**（建模窗口，右侧）：几何与场图显示区，底部是坐标输入条；
- **Message Manager / Progress**（消息与进度窗，底部）；
- **Ribbon**（顶部分页功能区）与 **menu bar**（功能区上方菜单栏）；
- **toolbar**（工具栏）。

### 1.3 General Procedure for Setting Up Maxwell Designs（建 Maxwell 设计的通用流程）

1. 双击桌面图标打开 **Ansys Electronics Desktop**；也可从 `Start > Programs > Ansys EM Suite [version] > Ansys Electronics Desktop [version]` 启动。
2. 添加一个 **Maxwell 3D** 设计并保存新工程。
3. 画出模型几何。
4. （可选）修改设计参数。
5. 给设计参数赋变量。
6. 赋激励与边界条件。
7. 指定求解设置。
8. 运行 Maxwell 仿真。
9. 做后处理绘图。
10. 做参数化分析。
11. 做参数化结果的场动画。

### 1.4 About the Example Design（示例设计说明）

本指南的算例是 **TEAM Workshop Problem 24** 旋转执行器设计的延伸。几何如下：

![图 2　TEAM24 旋转执行器剖面与主要尺寸（mm）](/images/posts/pics/fig02-team24-geometry.png)

- 外部是铁磁非线性**外电枢**，上面套着两个线圈（图中黄色矩形）；
- 内部由同一种非线性材料制成，可绕轴旋转；
- 内外两部分**同轴**。

图上的标注（mm）：`27.8`（极靴宽）、`25.4`（内磁极齿高）、`21.4`（极靴径向厚）、`12.7`（内磁极宽），以及 `Φ166.2`、`Φ50.8`、`Φ102.1`、`Φ107.5` 四个直径，轴向（转子与定子）深度 `25.4`。要和第 3 章的输入值对齐看：`Outer_arm` 半径 104.5（Φ209）、内孔 83.1（Φ166.2），所以图上 `Φ166.2` 指的是外电枢**减掉内孔后**的那一圈内壁，不是外圆（见附录 C 第 2 条）。

场分布会让磁通密度集中在两个钢电枢**间距最小**的区域，预期的**边缘效应**会进一步加剧集中。本例要计算：作用在内电枢上的**转矩**，以及两线圈的**磁链**（进而得到自感与互感）。结果与对应的有限元代码见 *IEEE Transactions on Magnetics*, Vol 38, No. 2, March 2002, pp 609-612。

---

## 2 - Setting Up the Design（建立设计）

本章任务：

- 打开并保存新工程；
- 往工程里插入新的 Maxwell 设计；
- 为工程选求解类型；
- 设定绘图单位。

### 2.1 Open Maxwell and Save a New Project（打开并保存新工程）

**工程**是一个或多个设计的集合，保存在单个 `*.aedt` 文件里。启动时自动新建一个工程。

1. 双击桌面 **Ansys Electronics Desktop** 图标启动软件。
   - 也可从 `Start > Programs > Ansys EM Suite [version] > Ansys Electronics Desktop [version]` 启动。
2. 点 `Project > Insert Maxwell 3D Design`。新设计出现在工程树里，默认名 `Maxwell3DDesign1`，Modeler 窗口在 Project Manager 右侧。
3. 点 `File > Save As`，弹出 `Save As` 对话框。
4. 定位并选中要保存工程的文件夹。
5. 在 `File name` 框输入 `Rotational_actuator`，点 `Save`。工程以 `Rotational_actuator.aedt` 保存到指定文件夹。
6. 重命名设计：
   1. 右键 `Maxwell3DDesign1`，弹出快捷菜单；
   2. 选 `Rename`，设计名变成高亮可编辑；
   3. 输入 `Rotational_actuator` 后按 `Enter`（原文写作 "Typea Rotational_actuator"，是 `Type` 与冠词 `a` 连排的排版错误）。

工程与设计现在同名：

![图 3　插入设计后的工程树（工程与设计同名 Rotational_actuator）](/images/posts/pics/fig03-project-tree-new-design.png)

### 2.2 Specify a Solution Type（指定求解类型）

本设计选 **Magnetostatic**。

1. 点 `Maxwell3D > Solution Type`，弹出 `Solution Type` 对话框。
2. 选 `Magnetostatic` 单选按钮。
3. 点 `OK`。

### 2.3 Set the Drawing Units（设置绘图单位）

1. 点 `Modeler > Units`，弹出 `Set Model Units` 对话框。
2. 在 `Select units` 下拉菜单选 `mm`。
3. 点 `OK`。

---

## 3 - Creating the Geometric Model（创建几何模型）

本章任务：

- 设定绘图平面与移动模式；
- 用**相减**与**合并**做出执行器的外电枢；
- 做出内电枢；
- 做线圈；
- 做线圈端子；
- 做背景（region）对象；
- 旋转内电枢，完成几何。

### 3.1 Set the Drawing Plane and Movement Mode（设置绘图平面与移动模式）

动手之前，确认 `XY` 绘图平面、`3D` 移动模式——这两项都在 `Model` 功能区的下拉里。

- 绘图平面：在 `Model` 功能区的 `Drawing plane` 下拉里选 `XY`。
- 移动模式：在 `Movement mode` 下拉里选 `3D`。

这两项在 `Model` 功能区的 `Grid` 组里，就是下面这一对下拉（上：绘图平面 `XY`；下：移动模式 `3D`）：

![图 4　Model 功能区 Grid 组：Drawing plane 选 XY、Movement mode 选 3D](/images/posts/pics/fig04-model-ribbon-drawing-plane.png)

### 3.2 Create the Outer Armature Object（创建外电枢）

外电枢由两个圆柱相减得到（一个给外径、一个给内径），然后再往上加磁极。

#### 3.2.1 Draw the Outer Cylinder（画外圆柱）

1. 点 `Draw > Cylinder`。光标变成小方块，进入绘图模式。
2. 在 `(0,0,0)`（坐标系原点）点一下选圆柱中心，按 `Tab` 跳到屏幕底部状态栏的手动输入区。
3. 状态栏提示 `Radius of the cylinder`。在 `dX` 框输入半径 `104.5`，并确认 `dY`、`dZ` 为 0，按 `Enter`。
4. 状态栏提示圆柱高度。在 `dZ` 框输入 `25.4`，按 `Enter`。圆柱生成，`Properties` 窗口出现默认属性。

   > 也可以配置用户选项，改用弹出的 `Properties` 窗口。

5. 在 `Attribute` 选项卡里把 `Name`（当前是 `Cylinder1`）改成 `Outer_arm`。
6. 把圆柱颜色改成红色：
   1. 在 `Color` 行点 `Edit` 按钮，弹出 `Color palette`；
   2. 从 `Basic colors` 组里选任意红色，点 `OK` 回到 `Properties`。
7. 把透明度设为 `0.6`：
   1. 点 `Transparent` 属性对应的按钮，弹出 `Set Transparency`；
   2. 文本框输入 `0.6`，点 `OK`。
8. （可选）点 `Command` 选项卡查看/编辑几何数据——本例不需要改。

   > 双击 History Tree 里的 `CreateCylinder` 条目也能打开 `Command` 选项卡。

9. （可选，用弹出式 `Properties` 时）点 `OK` 关闭窗口。一个名为 `Outer_arm` 的圆柱就画好了：

![图 5　画出并染成红色、透明度 0.6 的 Outer_arm 圆柱](/images/posts/pics/fig05-outer-arm-cylinder.png)

#### 3.2.2 View the Entire Cylinder（看全整个圆柱）

模型缩放到合适大小更好画：

- 点 `View > Fit All > All Views`，或按快捷键 `Ctrl+D`。

#### 3.2.3 Draw the Inner Cylinder（画内圆柱）

这个圆柱代表外电枢的内孔。

1. 点 `Draw > Cylinder`。
2. 在 `(0,0,0)` 点一下定中心，按 `Tab` 到状态栏输入区。
3. 在 `dX` 框输入半径 `83.1`，按 `Enter`。

   > `Tab` 键可在各输入框之间跳（X→Y→Z，dX→dY→dZ）。

4. 在 `dZ` 框输入高度 `25.4`，按 `Enter`。出现 `Properties` 窗口。
5. 点 `Attribute` 选项卡。
6. 把 `Name` 改成 `Cylinder_tool`。
7. 改完点 `OK`，`Properties` 关闭。

#### 3.2.4 Subtract the Cylinders（两圆柱相减）

从 `Outer_arm` 里减掉 `Cylinder_tool`：

1. 在 History Tree 里选 `Outer_arm`，按住 `Ctrl` 再选 `Cylinder_tool`。

   > **先选的对象进 `Blank Parts`，后选的进 `Tool Parts`。** 布尔运算里 tool part 会被去掉（除非克隆），最终对象沿用 Blank Part 的名字与属性。

2. 点 `Modeler > Boolean > Subtract`，弹出 `Subtract` 对话框。
3. 必要时用箭头把 `Outer_arm` 移到 `Blank Parts`、`Cylinder_tool` 移到 `Tool Parts`。
4. 点 `OK`。

#### 3.2.5 Add the Poles to the Outer Armature（给外电枢加磁极）

思路：画一个盒子 → 移到磁极位置 → 用 `Mirror` 复制出第二个 → 三个对象 unite → 再用一个新建圆柱减出曲面边缘。

1. 点 `Draw > Box`。
2. 在底部 `X, Y, Z` 框输入盒子位置 `(-13.9, 0, 0)`，按 `Enter`。
3. 在 `dX, dY, dZ` 框输入盒子尺寸 `(27.8, -40, 25.4)`，按 `Enter`。出现 `Properties` 窗口。
4. 点 `OK`。得到名为 `Box1` 的盒子。

**把盒子移到磁极位置：**

1. 在 History Tree 里选 `Box1`。
2. 点 `Edit > Arrange > Move`。
3. 在 `(X, Y, Z)` 框输入移动矢量的原点 `(0, 0, 0)`，按 `Enter`。
4. 在 `(dX, dY, dZ)` 框输入移动矢量的目标点 `(0, -45, 0)`，按 `Enter`。

**用镜像复制出另一个磁极盒：**

1. 在 History Tree 里选 `Box1`。
2. 点 `Edit > Duplicate > Mirror`。
3. 在 `(X, Y, Z)` 框输入镜像面上锚点的坐标 `(0, 0, 0)`，按 `Enter`。
4. 在 `(dX, dY, dZ)` 框输入镜像面法向量的目标点 `(0, 1, 0)`，按 `Enter`。

得到第二个盒子 `Box1_1`。

**三者合并：**

1. 在 History Tree 里选 `Outer_arm`，按住 `Ctrl` 再选 `Box1`、`Box1_1`。
2. 点 `Modeler > Boolean > Unite`。第一个选中的是 `Outer_arm`，所以结果对象也叫 `Outer_arm`。

#### 3.2.6 Finalize the Outer Armature Magnetic Pole Faces（修出磁极面）

1. 建一个中心 `(0, 0, 0)`、半径 `53.75`、高度 `25.4` 的圆柱：
   1. 点 `Draw > Cylinder`；
   2. 在 `(0,0,0)` 点一下定中心，`Tab` 到输入区；
   3. `dX` 输入 `53.75`，按 `Enter`；
   4. `dZ` 输入 `25.4`，按 `Enter`。`Properties` 里出现新圆柱 `cylinder1`。
2. 下一节还要用类似的圆柱，所以先复制一份备用：
   1. 选中 `cylinder1`；
   2. 点 `Edit > Copy` 把对象复制到剪贴板；
   3. 点 `Edit > Paste`，在 History Tree 里得到名为 `cylinder2` 的副本，位置与原对象重合。
3. 从 `Outer_arm` 里减掉 `cylinder1`，得到磁极的曲面边缘：
   1. 选 `Outer_arm`，按住 `Ctrl` 再选 `cylinder1`；
   2. 点 `Modeler > Boolean > Subtract`，弹出 `Subtract` 对话框；

      > 任何对话框在屏幕上时按 `F1`，会打开该对话框对应的上下文帮助页。

   3. 确认 `Outer_arm` 在 `Blank Parts`、`cylinder1` 在 `Tool Parts`；
   4. 点 `OK`。

   `Outer_arm` 看起来应当像下图：

   ![图 6　布尔相减之后的外电枢：一个环加两个磁极块](/images/posts/pics/fig06-outer-arm-subtracted.png)

4. 点 `File > Save` 保存到此为止的所有操作。

#### 3.2.7 Draw the Inner Armature Cylinders（画内电枢圆柱）

内电枢同样是「两个圆柱相减」的思路，但这里第二根圆柱直接用上一步复制下来的 `cylinder2` 改。

1. 建一个名为 `shaft` 的圆柱：中心 `(0,0,0)`，半径 `25.4 mm`，高度 `25.4 mm`。
   1. 点 `Draw > Cylinder`；
   2. 在 `(0,0,0)` 点一下，`Tab` 到状态栏输入区；
   3. `dX` 输入 `25.4`，按 `Enter`；
   4. `dZ` 输入 `25.4`，按 `Enter`，出现 `Properties`；
   5. 点 `Attribute` 选项卡；
   6. `Name` 改成 `shaft`；
   7. 点 `OK`。
2. 改 `cylinder2` 的属性，把它当作内电枢的外径——这样就不必再画一个新对象：
   1. 在 History Tree 里点 `cylinder2` 下的 `CreateCylinder` 命令；
   2. 在 `Properties` 里选 `Command` 选项卡；
   3. 选中 `Radius` 对应的、值为 `53.75` 的输入框，它变成高亮可编辑；
   4. 改成 `38.1`，按 `Enter`，建模窗里 `cylinder2` 的半径随之变化；
   5. 在 History Tree 里选 `cylinder2`，`Properties` 里出现 `Attribute` 选项卡；
   6. 在 `Name` 对应的值框里把 `cylinder2` 改成 `Inner_arm`，按 `Enter`；
   7. 从 `Inner_arm` 里减掉 `shaft`；
   8. 选 `Inner_arm`，按住 `Ctrl` 再选 `shaft`；
   9. 点菜单栏 `Modeler > Boolean > Subtract`，弹出 `Subtract` 对话框；
   10. 确认 `Inner_arm` 在 `Blank Parts`、`shaft` 在 `Tool Parts`；
   11. 点 `OK`。

   这时模型的全貌大致如下（外环、内电枢、中间的轴孔都已就位）：

   ![图 7　内外电枢同时存在的完整视图](/images/posts/pics/fig07-inner-cylinder-copied.png)

#### 3.2.8 Add the Poles to the Inner Armature（给内电枢加磁极）

同样是：画盒 → 移到位置 → 镜像复制 → unite → 与一个圆柱求交。

1. 点 `Draw > Box`。
2. 在 `X, Y, Z` 框输入位置 `(-12.7, 0, 0)`，按 `Enter`。
3. 在 `dX, dY, dZ` 框输入尺寸 `(25.4, -20, 25.4)`，按 `Enter`。出现 `Properties`。
4. 点 `OK`。得到 `Box2`。

**移动：**

1. 在 History Tree 里选 `Box2`。
2. 点 `Edit > Arrange > Move`。
3. `(X, Y, Z)` 输入 `(0, 0, 0)`，按 `Enter`。
4. `(dX, dY, dZ)` 输入 `(0, -35, 0)`，按 `Enter`。出现 `Properties`。
5. 点 `OK`。

**镜像复制：**

1. 在 History Tree 里选 `Box2`。
2. 点 `Edit > Duplicate > Mirror`。
3. `(X, Y, Z)` 输入 `(0, 0, 0)`，按 `Enter`。
4. `(dX, dY, dZ)` 输入 `(0, 1, 0)`，按 `Enter`。出现 `Properties`。
5. 点 `OK`。得到 `Box2_1`。

**合并：**

1. 在 History Tree 里选 `Inner_arm`，按住 `Ctrl` 再选 `Box2`、`Box2_1`。
2. 点 `Modeler > Boolean > Unite`。第一个选中的是 `Inner_arm`，所以结果对象仍叫 `Inner_arm`（名字可在 `Properties` 的 `Attribute` 选项卡里改）。

#### 3.2.9 Finalize the Inner Armature Magnetic Pole Faces（修出内磁极面）

1. 建一个中心 `(0, 0, 0)`、半径 `51.05`、高度 `25.4` 的圆柱：
   1. 点 `Draw > Cylinder`；
   2. 在 `(0,0,0)` 点一下定中心；
   3. `dX` 输入 `51.05`，按 `Enter`；
   4. `dZ` 输入 `25.4`，按 `Enter`。出现 `Properties`；
   5. 点 `Attribute` 选项卡；
   6. `Name` 改成 `finalpole2`；
   7. 点 `OK`。
2. 把 `Inner_arm` 与新圆柱 `finalpole2` **求交**：
   1. 在 History Tree 里选 `Inner_arm`，按住 `Ctrl` 再选 `finalpole2`；
   2. 点 `Modeler > Boolean > Intersect`。

   最终两个电枢应当像这样：

   ![图 8　最终的两个电枢：外环带两极靴，内星形带两齿](/images/posts/pics/fig08-final-armatures.png)

3. 点 `File > Save` 保存。

### 3.3 Create the Coils（创建线圈）

思路是四步：先建一个新坐标系（`RelativeCS1`），使新坐标系的 XY 面成为模型的**中分面**；再画线圈截面并沿路径**扫掠**成三维线圈；然后与一个圆柱**求交**倒圆外角；最后镜像出第二个线圈。

#### 3.3.1 Create the New Coordinate System（建新坐标系）

1. 点 `Modeler > Coordinate System > Create > Relative CS > Offset`。
2. 按 `Tab` 切到状态栏输入区，在 `(X, Y, Z)` 框输入新原点 `(0, 0, 12.7)`，按 `Enter`。新坐标系建好，名 `RelativeCS1`。

#### 3.3.2 Set the Drawing Plane to ZX（绘图平面切到 ZX）

- 在 `Draw` 功能区的 `Drawing plane` 下拉里选 `ZX`。

#### 3.3.3 Draw the Sweep Path（画扫掠路径）

1. 点 `Draw > Rectangle`。
2. `Tab` 到输入区，在 `(X, Y, Z)` 输入矩形位置 `(-17, 0, -15.5)`，按 `Enter`。
3. 在 `(dX, dY, dZ)` 输入矩形尺寸 `(34, 0, 31)`，按 `Enter`。出现 `Properties`。
4. 点 `Attribute` 选项卡。
5. `Name` 改成 `path`。
6. 点 `OK`。得到名为 `path` 的矩形。
7. 把面「揭」出来：
   1. 点 `Edit > Selection Mode > Faces`，在建模窗里点一下 `path` 选中它；
   2. 点 `Modeler > Surface > Uncover Faces`。

#### 3.3.4 Set the Drawing Plane to YZ（绘图平面切到 YZ）

- 在 `Draw` 功能区的 `Drawing plane` 下拉里选 `YZ`。

#### 3.3.5 Draw the Cross-Section of the Coil（画线圈截面）

1. 点 `Draw > Rectangle`。
2. 在 `(X, Y, Z)` 输入位置 `(0, 0, 15.5)`，按 `Enter`。
3. 在 `(dX, dY, dZ)` 输入尺寸 `(0, 17, 24)`，按 `Enter`。出现 `Properties`。
4. 点 `Attribute` 选项卡。
5. `Name` 改成 `coil1`。
6. 点 `OK`。

#### 3.3.6 Sweep the Cross-Section Along the Path（沿路径扫掠）

1. 在 History Tree 里选 `path`，按住 `Ctrl` 再选 `coil1`。
2. 点 `Draw > Sweep > Along Path`，弹出 `Sweep along path` 对话框。
3. 点 `OK` 接受默认值。出现 `Properties`。
4. 点 `OK` 生成线圈。线圈沿用截面的名字 `coil1`。

#### 3.3.7 Set the Drawing Plane Back to ZX（切回 ZX）

- 在 `Draw` 功能区的 `Drawing plane` 下拉里选 `ZX`。

#### 3.3.8 Intersect the Coil Shape with a Cylinder（与圆柱求交倒圆角）

最终线圈外角是圆的。在新坐标系 `RelativeCS1` 下：

1. 建一个位于原点、半径（`dZ`）`43 mm`、高度（`dY`）`17 mm` 的圆柱：
   1. 点 `Draw > Cylinder`；
   2. 在 `(0,0,0)` 点一下定中心；
   3. 在 `dZ` 框输入半径 `43`，按 `Enter`；
   4. 在 `dY` 框输入高度 `17`，按 `Enter`。出现 `Properties`；
   5. 点 `Attribute` 选项卡；
   6. `Name` 改成 `round`；
   7. 点 `OK`。
2. 把线圈与新圆柱求交：
   1. 在 History Tree 里选 `coil1`，按住 `Ctrl` 再选 `round`；
   2. 点 `Modeler > Boolean > Intersect`。结果对象名仍是 `coil1`。

#### 3.3.9 Move the Coil into the Final Position（把线圈移到最终位置）

1. 在 History Tree 里选 `coil1`。
2. 点 `Edit > Arrange > Move`。
3. 在 `(X, Y, Z)` 输入新位置原点 `(0, 0, 0)`，按 `Enter`。
4. 在 `(dX, dY, dZ)` 输入目标点 `(0, 54.5, 0)`，按 `Enter`。出现 `Properties`。
5. 点 `OK`。

#### 3.3.10 Create a Mirror Duplicate of the Coil（镜像出第二个线圈）

1. 在 History Tree 里选 `coil1`。
2. 点 `Edit > Duplicate > Mirror`。
3. 在 `(X, Y, Z)` 输入镜像面锚点 `(0, 0, 0)`，按 `Enter`。
4. 在 `(dX, dY, dZ)` 输入法向量目标点 `(0, 1, 0)`，按 `Enter`。出现 `Properties`。
5. 点 `OK`。得到第二个线圈 `coil1_1`。

#### 3.3.11 Create the Coil Terminals（做线圈端子）

1. 在 History Tree 里选 `coil1`，按住 `Ctrl` 再选 `coil1_1`。
2. 点 `Modeler > Surface > Section`。
3. `Section Plane` 选 `XY`。
4. 点 `OK`。
5. 点 `Modeler > Boolean > Separate Bodies`。这一步把 XY 面切出的互相连在一起的面片分开——每个线圈被切出两个端子，一共四个对象，自动命名为：
   - `Coil1_Section1`
   - `Coil1_Section1_Separate1`
   - `Coil1_1_Section1`
   - `Coil1_1_Section1_Separate1`
6. 删掉多余的两个端子：
   1. 在 History Tree 里选 `Coil1_Section1_Separate1`，按住 `Ctrl` 再选 `Coil1_1_Section1_Separate1`；
   2. 按 `Delete`。
7. 在 History Tree 的 `Sheets` 下双击 `Coil1_Section1`，出现 `Properties`。
8. 把 `Coil1_Section1` 改名为 `Section1`，点 `OK`。
9. 重复第 8 步，把 `Coil1_1_Section1` 改名为 `Section2`。

   > 原文第 9 步写作 "Repeat steps 8 and 9"，但改名只涉及第 8 步，见附录 C 第 3 条。

### 3.4 Create the Background (Region)（创建背景区域）

背景区域盒：原点 `(-250, -250, -250)`，尺寸 `(500, 500, 500)`。

1. 点 `Draw > Box`。
2. 在底部 `X, Y, Z` 框输入位置 `(-250, -250, -250)`，按 `Enter`。
3. 在 `dX, dY, dZ` 框输入尺寸 `(500, 500, 500)`，按 `Enter`。出现 `Properties`。
4. 点 `Attribute` 选项卡。
5. 把 `Name`（当前是 `Box3`）改成 `bgnd`。
6. 透明度设为 `0.9`：
   1. 点 `Transparent` 属性对应的按钮，弹出 `Set Transparency`；
   2. 文本框输入 `0.9`，点 `OK`。
7. 点 `OK`。名为 `bgnd` 的盒子就画好了。

   > 也可以用 `Draw > Region` 命令直接生成背景对象。

8. 按 `Ctrl-D` 把图形缩放到窗口内。

### 3.5 Finalize the Geometry（完成几何：转动内电枢并引入 angle 变量）

1. 在 History Tree 里选 `Inner_arm`。
2. 点 `Edit > Arrange > Rotate`，弹出 `Rotate` 对话框。
3. `Axis` 选 `Z` 单选按钮。
4. 往后想：我们要在整个电枢角度范围内评估这台器件。所以在值框里输入 `angle`，再点 `OK`。
5. 弹出 `Add Variable` 对话框，用来给这个变量赋值：

   ![图 9　Add Variable：Name = angle、Unit Type = Angle、Unit = deg、Value = 29](/images/posts/pics/fig09-add-variable-angle.png)

   原文只交代了三件事：`Unit Type` 设为 `Angle`、`Unit` 设为 `deg`、`Value` 填 `29`。截图里还能看到名称 `angle` 与 `Local Variable` 的归属选项。

6. 点 `OK`。最终几何大致如下（含 `bgnd` 半透明区域盒）：

   ![图 10　最终几何：两电枢 + 两线圈 + 半透明背景盒 bgnd](/images/posts/pics/fig10-final-geometry-region.png)

   > 大多数数值输入框都允许填变量名，用于参数化或优化。

7. 点 `File > Save` 保存最终模型，再进入材料定义。

---

## 4 - Defining Material Properties（定义材料属性）

本章任务：

- 定义材料属性；
- 赋激励；
- 建立转矩与电感参数计算；
- 建立矩阵。

### 4.1 Define Material Properties（定义材料属性）

画几何时会自动赋默认材料（所有对象默认 `vacuum`，画的时候就能改）。本例是几何全部建完之后**统一**赋材料。

#### 4.1.1 Define the Nonlinear Material for the Two Armatures（定义两个电枢的非线性材料）

1. 在 History Tree 里双击 `Outer_arm`，出现 `Properties`。
2. 在 `Material` 行的 `Value` 列点一下，出现下拉列表。
3. 选 `Edit...`，弹出 `Select Definition`。
4. 在 `Materials` 选项卡点 `Add Material`，弹出 `View / Edit Material`。
5. 在 `Material Name` 框输入 `arm_steel`。
6. 在 `Properties of the Material` 区做两件事：
   1. `Relative Permeability` 行的 `Type` 列，下拉选 `Nonlinear`；
   2. `Relative Permeability` 行的 `Value` 列点 `B-H Curve` 按钮，弹出 `BH Curve`。默认只有 10 行可填，本例需要 20 行。

      ![图 11　arm_steel 的 BH Curve 对话框：20 行数据 + 右侧 B-H 曲线](/images/posts/pics/fig11-bh-curve_01.png)

7. 在 `Coordinates` 区把表格追加到 20 行：
   - 点 `Append Rows` 按钮；
   - 在 `Number of rows` 文本框输入 `10`，点 `OK`；
   - `BH Curve` 重新出现，表里已有 20 行。
8. 按下面 20 个点填 `H`（A/m）与 `B`（T）：

   - 0 / 0
   - 4000 / 1.413
   - 8010 / 1.594
   - 16010 / 1.751
   - 24020 / 1.839
   - 32030 / 1.896
   - 40030 / 1.936
   - 48040 / 1.967
   - 64050 / 2.008
   - 80070 / 2.042
   - 96080 / 2.073
   - 112100 / 2.101
   - 128110 / 2.127
   - 144120 / 2.151
   - 176150 / 2.197
   - 208180 / 2.24
   - 272230 / 2.325
   - 304260 / 2.37
   - 336290 / 2.42
   - 396000 / 2.5

   > 在 `Coordinates` 区录数据时，可以用 `Tab` 键顺序跳到下一个输入位。

9. 点 `OK`，`BH Curve` 关闭，回到 `View / Edit Material`。
10. 在 `Bulk Conductivity` 行的 `Value` 列输入 `2e6`。
11. 点 `Validate Material`。材料合法时出现绿色对勾。
12. 点 `OK` 关闭 `View / Edit Material`，回到 `Select Definition`。
13. 点 `OK` 关闭 `Select Definition`，回到 `Properties`。
14. 点 `OK` 关闭 `Properties`。

#### 4.1.2 Assign Material Properties（给其余对象赋材料）

1. 在 History Tree 里双击 `Inner_arm`，出现 `Properties`。
2. 在 `Material` 行的 `Value` 列点一下，出现可用材料下拉列表。
3. 选 `arm_steel`。
4. 点 `OK` 关闭 `Properties`。
5. 重复第 1～4 步，给 `coil1` 赋 `copper`。
6. 重复第 1～4 步，给 `coil1_1` 赋 `copper`。
7. 背景对象 `bgnd` 的材料**保持默认不变**。

### 4.2 Assign Excitations（赋激励）

要给两个线圈端面定义电流激励。

1. 在 History Tree 里选 `Section1` 与 `Section2`。
2. 点菜单 `Maxwell3D > Excitations > Assign > Current`，弹出 `Current Excitation` 对话框。

   > 也可以用右键快捷菜单：在工程树里右键 `Excitations`，快捷菜单选 `Assign > Current`。

3. 在 `Value` 文本框输入 `675.5`，单位选 `A`。
4. `Type` 选 `Stranded`。
5. 点 `OK`。

区域盒（背景）的所有面默认已赋**磁通量切向**边界条件，所以本问题**不需要**再加边界条件。

### 4.3 Set Up Parameter Calculations（建立参数计算）

本例要算**转矩**与**电感矩阵**。

#### 4.3.1 Set Up the Torque Calculation（转矩）

1. 在 History Tree 里点 `Inner_arm` 选中它。
2. 在工程树里右键 `Parameters` 行，弹出快捷菜单。
3. 选 `Assign > Torque`，弹出 `Torque` 对话框。
4. `Type` 保持 `Virtual`。
5. 在 `Axis` 下拉选 `Global:Z`。
6. 轴方向选 `Positive` 单选按钮。
7. 点 `OK`。

#### 4.3.2 Set Up the Inductance Matrix Calculation（电感矩阵）

1. 在工程树里右键 `Parameters`，弹出快捷菜单。
2. 选 `Assign > Matrix`，弹出 `Matrix` 对话框。
3. 点 `Setup` 选项卡。
4. 对 `coil1` 与 `coil1_1` 都选 `Include`——这样自感与互感都会算。
5. 点 `OK`。

#### 4.3.3 Exploring the Matrix Setup Grouping Functionality（矩阵分组功能）

矩阵设置在 `Post Processing` 选项卡上还有一个**分组**功能：

![图 12　Matrix 对话框的 Post Processing 页：Entry / Turns / Group / Branches](/images/posts/pics/fig12-matrix-post-processing.png)

也就是说，除了逐个矩阵元素算电感，Maxwell 还能做分组计算。原文只交代了操作流程；截图里可见的列有 `Entry`（`Current_1`、`Current_2`）、`Turns`（都填 `1`），以及 `Group`、`Branches`。

做分组计算：

1. 选中矩阵项，填上对应的**匝数**。
2. 选中要参与分组的所有矩阵项，点 `Group` 按钮。
3. 指定**支路数（number of branches）**。

分组功能给出的连接方式有三种情况：

- 支路数 = 1：**串联**；
- 支路数 = 线圈（矩阵项）总数：**并联**；
- 支路数为其它值：**串并联（series/parallel）**。

**例 1（串并联）**：4 个线圈，每个 18 匝，4 个全选中分组，支路数设 2。此时 4 个线圈各取 9 匝（18/2 支路 = 9）串起来再并联，同一批线圈剩下的 9 匝也同样串联。

**例 2（串并联）**：5 个线圈，每个 15 匝，支路数设 3。等效的串并联是：从 5 个线圈各取前 5 匝串成一组，再各取接下来 5 匝串成第二组，最后各取剩下 5 匝串成第三组，然后把 3 个子组并联。

> 要让串并联这种分组对应到一个**物理上说得通**的情形，匝数必须是支路数的整数倍。

---

## 5 - Setting Up and Running the Analysis（建立并运行求解）

本章任务：

- 建立求解设置；
- 运行并求解。

### 5.1 Set Up the Analysis（建立求解设置）

1. 在工程树里右键 `Analysis`，弹出快捷菜单。
2. 选 `Add Solution Setup`，弹出 `Solve Setup` 对话框。
3. 点 `General` 选项卡。
4. 接受默认值（`Maximum number of passes` = 10，`Percent Error` = 1）。这两个设置的含义是：求解器边算边做自适应网格细分，最多做 10 轮，用来逐步提高解的精度。
5. 点 `OK`。

### 5.2 Run the Analysis（运行求解）

1. 在工程树里右键 `Analysis`，弹出快捷菜单。
2. 选 `Analyze All`。
3. 想看求解进度：
   1. 右键 `Analysis` 下的 `Setup1`，选 `Convergence`；
   2. 确认选中 `Convergence` 选项卡；
   3. 选表格或图形格式，用来显示能量、有限元个数、转矩等信息的收敛过程；
   4. 点 `OK`。
4. 求解完成后（多数机器 3～5 分钟），看 `LastAdaptive` 那一行的转矩值，**应当在 −0.173 N·m 左右**。

---

## 6 - Post Processing the Results（结果后处理）

本章任务：

- 画磁通密度**矢量**图；
- 画磁通密度**幅值**图。

### 6.1 Plot the Magnetic Flux Density Vector（画磁通密度矢量）

flux density 矢量画在器件的**中垂对称面**上。这个绘图面来自此前建的相对坐标系 `RelativeCS1`。

#### 6.1.1 Create an Object List（建对象列表）

只希望在两个电枢上显示结果，所以先把这两个对象做成列表。

1. 选中 `Outer_arm` 与 `Inner_arm`。
2. 点 `Modeler > List > Create > Object List`。`ObjectList1` 出现在 History Tree 的 `Lists` 下。

#### 6.1.2 Plot the Quantity（画这个物理量）

1. 点 `View > Render > Wire Frame`，把模型里对象都改成线框显示。
2. 在 History Tree 里选 `Planes` 下的 `RelativeCS1:XY` 平面——这就是要画图的平面。
3. 在工程树里右键 `Field Overlays`，选 `Fields > B > B_Vector`，弹出 `Create Field Plot`。
4. 确认 `Quantity` 列表里选的是 `B_Vector`。
5. 在 `In Volume` 列表里选 `Objectlist1`。
6. 点 `Done`。
7. 点 `Maxwell3D > Fields > Modify Plot Attributes`，弹出 `Select Plot Folder`。
8. 在列表里选 `B`，点 `OK`，出现可改绘图属性的对话框。
9. 点 `Scale` 选项卡。
10. 选 `Use Limits` 单选按钮。
11. `Min` 框输入 `2.1338E-006`，`Max` 框输入 `7.5E-001`。

    > 原文这里写的是 `Use Limits` 单选按钮，本节其余对话框也同样按单选按钮处理。

12. 点 `Plots` 选项卡。
13. 在 `Vector Plot` 参数里把 `Spacing` 滑条拖到最左，并在 `min` 框输入 `4`。
14. 点 `Apply`，再点 `Close`。

图应当类似下图：

![图 13　两电枢中垂面上的 B_Vector：色标 2.1338e-6 ～ 7.5e-1 T](/images/posts/pics/fig13-bvector-plot.png)

### 6.2 Plot the Magnetic Flux Density Magnitude（画磁通密度幅值）

为避免与上一张图重叠，先在 `Field Overlays` 下右键上一张图（`B_Vector`）的名字，取消 `Plot Visibility`。

然后按上一张图的同样流程，在 `RelativeCS1` 的同一个 XY 面上画磁通密度幅值 `B_Mag`。

1. 图显示出来后，右键色标（color key），选 `Modify`。
2. 在 `Scale` 选项卡里把 `Number of divisions` 设为 `100`，图会更平滑。
3. 点 `Close`。

图应当类似下图：

![图 14　同一面上的 B_Mag：色标与 B_Vector 一致，但按幅值着色](/images/posts/pics/fig14-bmag-plot.png)

---

## 7 - Running a Parametric Analysis（做参数化分析）

本章任务：

- 做参数化分析；
- 生成分析报告；
- 关闭工程并退出 Maxwell。

### 7.1 Parameterization and Parametric Analysis（参数化与参数化分析）

把参数加进设置里，可以很容易地改已赋的值（做「如果……会怎样」式的分析），也可以搭起参数化分析批量跑。可参数化的量包括几何属性、材料属性、激励等。

本例把 `Inner_arm` 的**旋转角**定义成参数，然后在一个完整的角度范围内求两线圈的自感、互感以及转矩。这个旋转角在建几何时就已经写成变量了。

把 angle 变量定义为设计参数：

1. 在工程树里右键 `Optimetrics` 行，弹出快捷菜单。
2. 选 `Add > Parametric`。
3. 在 `Setup Sweep Analysis` 对话框里点 `Add`，往扫描里加变量。
4. 在下拉列表里选变量 `angle`。
5. 扫描类型选 `Linear Step`。
6. 起始值填 `0 deg`，终止值填 `30 deg`，步长填 `5 deg`（原文写作 "ans 5 deg"，`ans` 是 `and` 的笔误）。
7. 点 `Add` 按钮，再点 `OK`。
8. 选 `Calculations` 选项卡。
9. 点 `Setup Calculations` 按钮。
10. 在 `Add/Edit Calculation` 窗口里，`Report Type` 选 `Magnetostatic`，`Solution` 选 `Setup1:LastAdaptive`，`Parameter` 选 `None`。
11. 点 `Trace` 选项卡。
12. 在 `Category` 下依次选这些量：
    - 选 `Torque > Torque1.Torque`，点 `Add Calculation`；
    - 选 `L > Matrix1.L(Current_1, Current_1)`，点 `Add Calculation`；
    - 选 `L > Matrix1.L(Current_1, Current_2)`，点 `Add Calculation`；
    - 选 `L > Matrix1.L(Current_2, Current_2)`，点 `Add Calculation`。

    四项都加进列表后就是这样：

    ![图 15　Setup Sweep Analysis 的 Calculations 页：转矩 + 三个电感项](/images/posts/pics/fig15-sweep-calculations.png)

13. 点 `Done`。
14. 回到 `Setup Sweep Analysis` 窗口，选 `Options` 选项卡。
15. 勾选 `Save Fields And Mesh` 复选框——后面做场动画就靠它。
16. 完成后点 `OK`。

工程树 `Optimetrics` 下出现一个 `ParametricSetup1` 条目（原文写作 "A ParametricSetupn entry"，多了个 `n`）。

**开始参数化分析：**

1. 在工程树里右键 `ParametricSetup1` 行，弹出快捷菜单。
2. 选 `Analyze`。

> 因为要解多个几何问题，所需时间是上一章单个非参数化解的成倍增加。

### 7.2 Create a Parametric Analysis Report（生成参数化分析报告）

参数化分析完成后，生成报告：

1. 在工程树里右键 `Results` 行，弹出快捷菜单。
2. 选 `Create Magnetostatic Report > Rectangular Plot`。
3. 在 `New Report` 窗口里把 `Solution` 设为 `Setup1:LastAdaptive`，`Parameter` 设为 `None`。
4. 在 `Category` 下选 `L`，按住 `Ctrl` 同时选中 `Matrix1.L(Current_1,Current_1)`、`Matrix1.L(Current_1,Current_2)`、`Matrix1.L(Current_2,Current_2)`，点 `New Report`。
5. 完成后点 `Close`。

曲线如下（横轴 `angle` 0～30 deg，纵轴 L，单位 μH）：

![图 16　自感与互感随 angle 变化：L11 与 L22 几乎重合](/images/posts/pics/fig16-inductance-vs-angle.png)

`L11` 与 `L22` 两条曲线几乎重合——这是正常的，因为这两个电感本来就应当相同。

### 7.3 Create an Animation Using Saved Parametric Field Data（用保存的参数化场数据做动画）

用保存下来的数据可以做动画。

1. 在工程树的 `Field Overlays` 下选中要动画的场图（比如第 6 章建的 `B vector` 场图）。
2. 右键该图，选 `Animate`，弹出 `Setup Animation`。
3. 点 `Swept Variable` 选项卡。
4. 在 `Swept variable` 下拉里选想要的变量（本例是 `angle`）。
5. 在 `Select values` 区选要用的取值。
6. 点 `OK` 开始动画。出现 `Animation` 播放面板，可暂停等操作。
7. 点 `Close` 停止动画显示。

> 在 `Animation` 播放面板里点 `Export`，可把动画导出成 `.gif` 或 `.avi` 文件。

> Maxwell 还能利用局域网内多台计算机的计算资源。使用 `Distributed Processing` 选项（需单独授权），可以在多台指定的局域网机器上**并行求解**参数化设计。细节请联系客户经理。

### 7.4 Close the Project and Exit Electronics Desktop（关闭工程并退出）

恭喜，你已经完成 *Getting Started with Maxwell: Designing a Rotational Actuator*。可以关掉工程、退出软件了。

1. 点 `File > Save` 保存工程。
2. 点 `File > Close`。
3. 点 `File > Exit` 退出 Electronics Desktop。

---

## 附录 A：界面术语对照

- `Solution Type`：求解类型 → `Magnetostatic`
- `Set Model Units`：模型单位 → `mm`
- `Drawing plane`：绘图平面 → `XY` / `ZX` / `YZ`
- `Movement mode`：移动模式 → `3D`
- `Draw > Cylinder` / `Box` / `Rectangle`：圆柱 / 盒 / 矩形
- `Tab` 键：跳到状态栏的手动输入区，并在各输入框间顺序切换
- `View > Fit All > All Views`（`Ctrl+D`）：全视图缩放
- `Modeler > Boolean > Subtract / Unite / Intersect / Separate Bodies`：布尔运算四件套
- `Blank Parts` / `Tool Parts`：被保留体 / 被减掉体
- `Edit > Arrange > Move / Rotate`：平移 / 旋转
- `Edit > Duplicate > Mirror`：镜像复制（锚点 + 法向量两点定义镜面）
- `Modeler > Surface > Uncover Faces`：把实体面「揭」成 sheet
- `Modeler > Surface > Section`：用平面切出截面（`Section Plane` = `XY`）
- `Draw > Sweep > Along Path`：截面沿路径扫掠
- `Modeler > Coordinate System > Create > Relative CS > Offset`：偏移相对坐标系 → `RelativeCS1`（原点 0,0,12.7）
- `Modeler > List > Create > Object List`：对象列表 → `ObjectList1`
- `View/Edit Material`：材料编辑 → `arm_steel`
- `Relative Permeability > Nonlinear > B-H Curve`：非线性磁导率
- `Append Rows`：给 B-H 表追加行
- `Bulk Conductivity`：体电导率 → `2e6` S/m
- `Validate Material`：校验材料
- `Current Excitation`：电流激励 → `675.5` A，`Stranded`
- `Parameters > Assign > Torque`：转矩参数，`Type` = `Virtual`，`Axis` = `Global:Z`
- `Parameters > Assign > Matrix`：电感矩阵，`Setup` 页选 `Include`
- `Post Processing`（Matrix 对话框）：分组页，`Turns` / `Group` / `Branches`
- `Add Solution Setup`：解设置 → `Maximum number of passes` = 10，`Percent Error` = 1
- `Analyze All`：求解全部
- `Convergence`：收敛信息窗（表格或图形）
- `Modify Plot Attributes > Scale > Use Limits`：手动设色标上下限
- `Plots > Vector Plot > Spacing`：矢量箭头密度
- `Number of divisions`：色标分档数
- `Add Variable`：变量赋值对话框（`Unit Type` = `Angle`，`Unit` = `deg`）
- `Optimetrics > Add > Parametric`：参数化扫描 → `ParametricSetup1`
- `Linear Step`：线性步长扫描
- `Setup Calculations`：配置要记录的计算量
- `Save Fields And Mesh`：保存场与网格（做动画的前提）
- `Animate > Swept Variable`：按变量做场动画，可 `Export` 成 `.gif` / `.avi`
- `Distributed Processing`：分布式并行求解（单独授权）

## 附录 B：结果对照

- 几何：外电枢 r=104.5 / 内孔 83.1 / 极面圆柱 53.75，均高 25.4 mm
- 内电枢：`Inner_arm` r=38.1、`shaft` r=25.4、终形 `finalpole2` r=51.05
- 线圈：截面 17 × 24 mm，扫掠路径 34 × 31 mm，倒圆圆柱 r=43、高 17 mm
- 背景盒：500 × 500 × 500 mm，透明 0.9
- 材料：`arm_steel`（20 点 B-H，电导率 2e6）、`copper`（两线圈）、`vacuum`（背景）
- 激励：675.5 A，`Stranded`，加在 `Section1` + `Section2`
- 求解：最多 10 轮自适应，误差 1%，耗时 3～5 分钟
- 转矩：约 −0.173 N·m
- 场图色标：2.1338e-6 ～ 7.5e-1 T；矢量 `Spacing` min = 4；`B_Mag` 色标 100 档
- 参数化：`angle` 0～30 deg，步长 5 deg，共 7 个变体；记录 4 个计算量

## 附录 C：原文自身的不一致（已逐处标注）

1. **`Typea Rotational_actuator`**：2.1 第 6 步把 `Type` 和冠词 `a` 连排在一起了。
2. **图 2 的直径标注**：图上 `Φ166.2` 与第 3 章的输入半径对不齐——`Outer_arm` 半径 104.5 对应 Φ209、内孔 83.1 对应 Φ166.2，图上标的是内孔那一圈。算尺寸要对着第 3 章的输入值，别只按标注读数。
3. **`Repeat steps 8 and 9`**：3.3.11 第 9 步要求重复第 8、9 步，但改名只有第 8 步一步，指代自身错位。
4. **`ans 5 deg`**：7.1 第 6 步的 `ans` 应为 `and`。
5. **`A ParametricSetupn entry`**：7.1 末句多了一个 `n`。
6. **两个例子的标题与页码**：4.3.3 的 `Example 1` 与 `Example 2` 在目录里都标成 `Series/Parallel 4-6`，正文里两者确实都是串并联，但目录没有区分的页码。
7. **`In this chapter you will complete the following task:`**：第 6 章用单数 `task`，却列了两项任务。

## 附录 D：容易踩的坑

1. **先选后选搞反**：`Subtract` 里先选的进 `Blank Parts`（保留），后选的进 `Tool Parts`（被减掉）。选错顺序，结果就是「留下了一个孔、减掉了主体」。
2. **忘了 `Uncover Faces`**：`path` 还是实体时没法当扫掠路径，`Draw > Sweep > Along Path` 根本不可用。
3. **扫掠前没切绘图平面**：路径在 `ZX` 面、截面在 `YZ` 面，两个平面搞混，扫出来的形状是扭的。
4. **`round` 圆柱的半径填在 `dZ` 框**：在 `RelativeCS1` 下圆柱轴线沿 Y，半径进 `dZ`、高度进 `dY`，与全局坐标系下的习惯相反。
5. **B-H 只追加了 9 行**：本例需要 20 行，`Append Rows` 填 `10`；少一行，最后一个点 `396000 / 2.5` 就录不进去。
6. **`Bulk Conductivity` 漏填**：静磁解本身不受影响，但转去瞬态篇算涡流时，电导率为 0 的对象不会有涡流。
7. **线圈端子没删多余面片**：`Separate Bodies` 出来 4 个 sheet，不删掉两个 `_Separate1`，赋 `Current` 时会多出莫名其妙的端子。
8. **`angle` 写成了数字**：3.5 步在旋转值框里必须输入变量名 `angle`，填 `29` 就只是转了一个固定角度，后面 `Optimetrics` 里根本没有变量可选。
9. **参数化没勾 `Save Fields And Mesh`**：7.3 的场动画做不了，`Animate` 里没有可扫的取值。
10. **报告里 `Parameter` 没设 `None`**：设成别的参数时，曲线会按参数分组，看到的不是一条干净的 L-angle 曲线。

---

原文：*Getting Started with Maxwell: Designing a Rotational Actuator*, Release 2021 R2, ANSYS, Inc. © 1986–2021。本文为学习用途的中文整理，15 幅界面截图均取自原文，版权归 ANSYS, Inc. 所有。
