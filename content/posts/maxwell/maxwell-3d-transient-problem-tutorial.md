---
title: 'ANSYS Maxwell 3D 瞬态问题入门（全文中文对照教程）'
date: '2026-12-08T12:13:47+08:00'
draft: false
lastmod: '2026-12-08T12:13:47+08:00'

categories: [Maxwell]
tags: ["ANSYS Maxwell", "瞬态场", "外部电路", "涡流效应", "集肤效应", "运动带 band", "旋转执行器", "教程"]
slug: "maxwell-3d-transient-problem-tutorial"
cover: "/images/posts/pics/fig15-bvector-scaled.png"
nolastmod: true
showtoc: true
comments: true
math: true
---

这是 ANSYS 官方入门文档 *Getting Started with Maxwell: Transient Problem*（Release 2021 R2，2021 年 7 月，共 51 页）的**全文中文对照版**。

<!--more-->

- 原文章节结构（1～8 章）、小节顺序、每个对话框的设置项、所有数值全部保留；
- **原文 22 幅插图全部收录**，编号 `图 1`～`图 22` 与原文出现顺序一致，插在对应步骤处；
- 菜单、对话框、字段名一律保留英文原名，方便对着英文界面操作；
- 原文的 `Note:` 提示保留为引用块——那些往往正是容易踩坑的地方；
- 原文的版权页、目录、索引（第 1–6 页、第 47–51 页）不含操作信息，未收录。

## 阅读约定

- 程序步骤用编号列表；单个项目符号表示只有一步。
- 粗体表示**键盘输入**、**屏幕提示/选项/对话框名称**、**菜单命令**（如 `Draw > Cylinder`），或**键帽**（如 `Enter`）。
- 斜体表示强调、出版物标题，或需要替换成实际值的占位符。
- `Ctrl+D` 这种加号表示同时按：先按住修饰键，再按最后那个键。
- 原文命令有三种入口：**Ribbon 功能区**、**菜单栏**、**右键快捷菜单**。`Draw > Line` 指功能区 `Draw` 选项卡下的 `Line`；`On the File menu, click ...` 指菜单栏；`Right-click and select ...` 指选中对象后右键。
- 任何对话框按 `F1` 可打开对应的上下文帮助。

---

## 1 - Introduction（引言）

这本入门指南写给两类人：刚接触 Maxwell 的新手，以及想快速重新熟悉 Maxwell 功能的老用户。它带你一步步求解一个**带运动的旋转执行器瞬态问题**，并分析结果。

走完这本书，你会掌握这些操作：

- 修改模型的设计参数；
- 给设计参数赋变量；
- 指定设计的求解设置；
- 校验设计设置（validate）；
- 运行 Maxwell 仿真；
- 画磁通密度矢量图；
- 把运动（motion）加入仿真。

> 注意：本指南假定你已经做完静磁篇 *Getting Started with Maxwell: Designing a Rotational Actuator*。没做过的话，可以直接用示例目录里的工程，但**强烈建议**先完整做一遍静磁篇。

### 1.1 Maxwell Solution Types（Maxwell 的求解类型）

Maxwell 是交互式软件包，用**有限元分析（FEA）**求解电磁场问题。它集成在 Ansys Electronics Desktop 的统一界面里，内含一套 2D 求解器和一套 3D 求解器；本指南只讲 3D（2D 例子在另一本 2D Getting Started Guide 里）。

Maxwell 3D 支持以下六种独立求解类型：

- **Magnetostatic（静磁）**：由用户指定的直流电流密度分布、永磁体或外加磁场产生的**线性与非线性**三维磁场。材料可以是非线性、各向异性的。可另外计算转矩、力、自感与互感。
- **Harmonic（谐波稳态）**：随时间正弦变化的稳态磁场，由以下原因在实心大块导体中激起涡流——用户指定的交流电流分布（频率相同、初相可不同），或外加磁场。这种解还包含位移电流，可算近场电磁波辐射。
- **Transient（瞬态）**：由永磁体、导体、以及**电压源/电流源驱动**的绕组产生的时域磁场，源的时间波形可以任意。仿真中可以包含旋转或平移运动效应。**本文就是这一类。**
- **Electrostatic 3D（静电场）**：由用户指定的电压与电荷分布在非导电区产生的三维电场。可另外计算转矩、力、电容。
- **Electric DC Conduction（直流传导）**：导体中由电压、电场、电流密度的空间分布表征的三维场，可计算功率损耗；还支持对绝缘材料中场的可选仿真。
- **Transient 3D Electric（瞬态电场）**：由随时间变化的电压、电流、电荷分布产生的三维电场，所有源都是时间的任意函数。

此外 Maxwell 还能与其他仿真器耦合以扩展能力：与 Workbench 耦合做热与应力分析，与 HFSS 耦合做铁氧体分析，与 Twin Builder 耦合做「有限元 + 电路」协同仿真。

### 1.2 The Maxwell Desktop（Maxwell 桌面）

下图标出了 Maxwell 桌面各个区域：

![图 1　Maxwell 桌面（Ansys Electronics Desktop）的分区](/images/posts/pics/fig01-maxwell-desktop-tr.png)

原文只交代了“下图显示桌面的不同部分”，按界面惯例分区为：

- **Project Manager**（项目管理器，左上）：工程与设计树；
- **Properties**（属性窗，左下）：选中对象的属性表；
- **3D Modeler window**（建模窗口，右侧）：几何与场图显示区，下方是坐标输入框；
- **Message Manager / Progress**（消息与进度窗，底部）：求解状态与提示；
- **Ribbon**（顶部的功能区分页）；
- **menu bar**（功能区上方的菜单栏：`File`、`Edit`、`View`、`Project` 等）；
- **toolbar**（工具栏）。

### 1.3 General Procedure for Setting Up Maxwell Designs（建立 Maxwell 设计的通用流程）

建 Maxwell 设计不要求固定顺序，但对新手推荐下面这个顺序：

1. 双击桌面图标打开 **Ansys Electronics Desktop**；也可从 Windows 任务栏点 `Start > Programs > Ansys EM Suite [version] > Ansys Electronics Desktop [version]`。
2. 添加一个 **Maxwell 3D** 设计并保存新工程。
3. 画出模型的几何。
4. （可选）修改模型的设计参数。
5. 给设计参数赋变量。
6. 赋激励与边界条件。
7. 指定求解设置。
8. 运行 Maxwell 仿真。
9. 做后处理绘图。
10. 做参数化分析。
11. 做参数化结果的场动画。
12. 在瞬态设计里加入运动。

### 1.4 About the Example Design（示例设计说明）

本指南的算例是 **TEAM Workshop Problem 24** 旋转执行器设计的延伸。几何如下：

![图 2　旋转执行器剖面：外圈红色为外电枢，内圈蓝色为内电枢，黄色为两线圈](/images/posts/pics/fig02-actuator-cross-section.png)

- 外部是一个铁磁非线性**外电枢（armature）**，上面套着两个线圈；
- 内部由同一种非线性材料制成，可绕轴旋转；
- 内外两部分**同轴**。

场分布会让磁通密度集中在两个钢电枢**间距最小**的区域；预期的**边缘效应（edge effect）**会进一步加剧这种集中。

本例要计算：作用在内电枢上的**转矩**，以及两线圈的**磁链**。仿真结果展示的是一个包含**大运动效应**的三维电磁瞬态问题：

- 转子与定子都是**实心铁磁钢**，因此涡流效应显著；
- 定子与转子钢都考虑非线性 B-H 曲线；
- 解中包含了估算的转子机械惯量。

结果与对应的有限元代码可参见 *IEEE Transactions on Magnetics*, Vol 38, No. 2, March 2002, pp 609-612。

---

## 2 - Setting Up the Design（建立设计）

本章要完成：

- 打开并保存一个新工程；
- 往工程里插入一个新的 Maxwell 设计；
- 为工程选一个求解类型；
- 设定设计的绘图单位。

### 2.1 Open and Save a New Project（打开并保存新工程）

**工程（project）**是一个或多个设计的集合，保存在单个 `*.aedt` 文件里。启动 Ansys Electronics Desktop 时会自动新建一个工程。

1. 双击桌面上的 **Ansys Electronics Desktop** 图标启动软件。
   - 也可以从 Windows 点 `Start > Programs > Ansys EM Suite [version] > Ansys Electronics Desktop [version]`。
2. 点 `Project > Insert Maxwell 3D Design`。新设计出现在工程树里，默认名 `Maxwell3DDesign1`，Modeler 窗口出现在 Project Manager 右侧：

   ![图 3　插入设计后的工程树（Transient 设计已改名为 Rotational_Act_TR）](/images/posts/pics/fig03-project-tree-transient.png)

3. 点 `File > Save As`，弹出 `Save As` 对话框。
4. 定位并选中要保存工程的文件夹。
5. 在 `File name` 框里输入 `Rotational_Act_TR`，点 `Save`。工程就以该名保存到指定文件夹。

   > 原文此处写“工程保存为 `Rotational_Act_TR.mxwl`”。实际上 Maxwell 工程的后缀是 `.aedt`，`*.mxwl` 是更早版本 Maxwell 的工程格式，见附录 C 第 1 条。

6. 重命名设计：
   1. 右键 `Maxwell3DDesign1`，弹出快捷菜单；
   2. 选 `Rename`，设计名变成高亮可编辑状态；
   3. 输入 `Rotational_Act_TR` 后按 `Enter`。工程与设计现在同名。

### 2.2 Specify a Solution Type（指定求解类型）

本设计要选 **Transient**。

1. 点 `Maxwell3D > Solution Type`，弹出 `Solution Type` 对话框。
2. 选 `Transient` 单选按钮。
3. 点 `OK`。

### 2.3 Set the Drawing Units（设置绘图单位）

1. 点 `Modeler > Units`，弹出 `Set Model Units` 对话框。
2. 在 `Select units` 下拉菜单里选 `mm`。
3. 点 `OK`。

---

## 3 - Importing the Geometric Model（导入几何模型）

本章要做的事：打开静磁篇的入门工程，把**对象定义与材料属性**复制、粘贴到 `Rotational_Act_TR` 瞬态工程里。

如果你还没做完静磁篇 *Getting Started with Maxwell: Designing a Rotational Actuator*，强烈建议先做，以掌握建模与赋材料的基本原理；也可以直接用示例目录里的工程。

本章任务：

- 打开静磁入门示例；
- 把几何与材料复制粘贴到当前工程。

### 3.1 Open the Magnetostatic Project（打开静磁工程）

本工程用的几何与材料，与静磁篇 `Rotational_Actuator` 工程完全一致。

1. 点 `File > Open Examples`，Windows 文件浏览器会打开到随软件安装的 `Examples` 文件夹。
2. 找到 `Maxwell\Actuators` 文件夹，里面有静磁篇的 `Rotational_actuator.aedt`。
3. 选中 `Rotational_actuator.aedt`，点 `Open`。工程被打开，列在 Project Manager 窗口里：

   ![图 4　Project Manager 里同时存在瞬态工程与刚打开的 Rotational_actuator](/images/posts/pics/fig04-open-example-project.png)

### 3.2 Copy and Paste Objects between Projects（跨工程复制粘贴对象）

能把对象连同其材料赋值一起复制粘贴，是 Electronics Desktop 里很省时间的实用功能。复制的前提是**所有对象都被选中**。

1. 让 `Rotational_actuator` 工程显示在建模窗口里，在建模窗内点一下，然后点 `Edit > Select All`——它会选中所有对象，不论当前是否可见。History Tree 展开并高亮设计里的全部对象。
2. 点 `Edit > Copy`，把对象与材料定义复制到剪贴板。
3. 在 Project Manager 里点 `Rotational_Act_TR(Transient)` 设计，把建模窗口切换到瞬态工程。
4. 点 `Edit > Paste`，把所有对象与材料定义粘进瞬态工程。
5. 点 `View > Fit All > All Views` 把对象缩放到合适大小；也可用快捷键 `Ctrl-D`。
6. 在 Project Manager 里选中静磁工程 `Rotational_Actuator`，点 `File > Close`。
7. 点 `File > Save` 保存模型，再进入下一章。

屏幕应当与下图类似：

![图 5　粘贴完成后的瞬态工程：几何、变量表（angle = 29deg）与下方信息窗](/images/posts/pics/fig05-pasted-model.png)

> 注意：图 5 左下的 `Variables` 表里已经有 `angle = 29deg`，那是静磁篇末做参数化时留下的设计变量，随几何一起被粘了过来。本文的瞬态分析不使用它。

---

## 4 - Defining the Design Properties（定义设计属性）

瞬态问题要用**脉冲激励**驱动线圈。为此需要：给线圈赋**外部电流绕组（external current winding）**激励，并用 **Maxwell Circuit Editor** 搭一个含脉冲源的外部驱动电路；同时让软件计算实心金属对象中的**涡流**。

本章任务：

- 核对材料属性；
- 赋激励；
- 为电流绕组设置外部电路；
- 设置网格操作；
- 指定涡流效应。

### 4.1 Verify Material Properties（核对材料属性）

复制几何对象时，材料属性会自动一起过来。可以在 `Properties` 窗口的 `Attribute` 选项卡里查看。

1. 按下图展开 History Tree：

   ![图 6　展开后的 History Tree：两种材料下的对象、Sheets（Section1/Section2）与 band](/images/posts/pics/fig06-history-tree-expanded.png)

2. 在 History Tree 里双击 `Outer_arm` 对象，出现 `Properties` 窗口。
3. 在 `Material` 行的 `Value` 列点标着 `arm_steel` 的按钮，再点 `Edit`，出现 `Select Definition` 对话框。
4. 点 `View/Edit Material` 按钮，出现 `View/Edit Material` 对话框。
5. 在 `Relative Permeability` 行点 `B-H Curve` 按钮，弹出 `BH Curve` 对话框：

   ![图 7　arm_steel 的 BH Curve 对话框：左侧 H-B 数据表，右侧曲线](/images/posts/pics/fig07-bh-curve.png)

6. 点 `Cancel` 关闭 `BH Curve`。
7. 继续逐个关闭对话框，直到回到建模窗口。

这张对话框里的 20 个点就是静磁篇录入的同一条曲线（`H` 单位 `A_per_meter`，`B` 单位 `tesla`）：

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

### 4.2 Assign Excitations（赋激励）

两个线圈端面需要被定义并赋成激励。

#### 4.2.1 Define the Currents（定义电流）

1. 在 History Tree 的 `Sheets` 下选中 `Section1` 与 `Section2`。
2. 点 `Maxwell3D > Excitations > Assign > Coil Terminal`，弹出 `Coil Terminal Excitation` 对话框。
3. 在 `Number of Conductors` 框里输入 `350`。
4. 点 `OK`。

> 原文这句写作 "Type 350 n the Number of Conductors box"，`n` 是 `in` 的漏字。

#### 4.2.2 Add a Winding（添加绕组）

1. 点 `Maxwell3D > Excitations > Add Winding`，弹出 `Winding` 对话框。
2. 在 `Name` 框里输入 `currentwinding`（默认是 `Winding1`）。
3. 把 `Type` 设为 `External`。
4. 选 `Stranded` 单选按钮。
5. `Initial Current` 保持默认值 `0`。

   > 我们用外部电路给线圈供电。这个例子也可以用电压型激励。

6. 点 `OK`。

#### 4.2.3 Add a Winding Terminal（添加绕组端子）

1. 在工程树 `Excitations` 下右键 `currentwinding`，弹出快捷菜单。
2. 选 `Add Terminals`，弹出 `Add Terminals` 对话框。
3. 在列表里选 `CoilTerminal_1`，按住 `Shift` 再选 `CoilTerminal_2`。
4. 点 `OK`。

工程树里，两个端子被移到绕组下面：

![图 8　两个 CoilTerminal 已挂在 currentwinding 之下，右侧 Properties 显示 Type=External、Initial Current=0A](/images/posts/pics/fig08-winding-terminals.png)

### 4.3 Boundary Conditions（边界条件）

区域盒 `bgnd` 默认已在所有面上赋了**磁通量切向（magnetic flux tangent）**边界条件。因此本问题**不需要**再加任何边界条件。

### 4.4 Set Up the External Circuit（搭建外部电路）

本设计的绕组驱动电路由**电压源 + 电阻 + 绕组**串联组成，完成后大致如下：

![图 9　目标电路：左侧 currentwinding，上端串 R3 = 3.09 ohm，右侧 VPulse（0V → 5.97V），下端接地](/images/posts/pics/fig09-circuit-schematic.png)

#### 4.4.1 Add the Circuit Elements（放置电路元件）

1. 点 `Project > Insert Maxwell Circuit Design`，Maxwell Circuit Editor 打开并带一张默认电路图幅：

   ![图 10　Maxwell Circuit Editor：空白图幅与右侧 Component Libraries](/images/posts/pics/fig10-circuit-editor-new.png)

2. 点 `Component libraries` 窗口里的 `Components` 选项卡。
3. 放置绕组元件：
   1. 在元件库树里，`Maxwell Circuit Elements/Dedicated Elements` 下选 `Winding`；
   2. 在图上点住并拖动，把 `Winding` 放到图幅上；
   3. 在 Schematic 窗口里右键，选 `Finish` 退出放置模式；
   4. 双击 Schematic 里的元件可看属性，出现 `Properties` 窗口；
   5. 把 `Name` 改成 `currentwinding`——**必须与 Maxwell 设计里定义绕组时用的名字一致**；
   6. 点 `OK`；
   7. 点 `Draw > Rotate`，把绕组转成竖直方向。
4. 放置电阻：
   1. 在元件库树 `Passive Elements` 下选 `Res:Resistor`；
   2. 把电阻拖到图幅上；
   3. 右键选 `Finish` 退出放置模式；
   4. 双击电阻符号，把电阻值 `R` 改成 `3.09`，`Unit` 保持 `ohm`，点 `OK`。
5. 放置电压脉冲源：
   1. 在元件库树 `Sources` 下选 `VPulse`（Pulse Voltage Source）；
   2. 拖到图幅上，右键选 `Finish`；
   3. 双击源符号，按下表填写源参数：
      - `V1 = 0`：初始电压
      - `V2 = 5.97`：峰值电压
      - `Td = 0`：初始延迟时间
      - `Tr = 0.001`：上升时间
      - `Tf = 0.001`：下降时间
      - `Pw = 1`：脉冲宽度
      - `Period = 2`：周期
   4. 其余字段保持默认，点 `OK`。

#### 4.4.2 Connect the Circuit Elements in Series（把元件串成回路）

1. 在 Maxwell Circuit Editor 里点 `Draw > Wire`。
2. 点住电感（绕组）的一个端子，拉线到电阻的一个端子：

   ![图 11　第一段导线：绕组上端接到电阻左端](/images/posts/pics/fig11-wire-first-connection.png)

3. 重复操作，直到形成一个闭合回路。
4. 完成后放接地符号：
   1. 点 `Draw > Ground`；
   2. 在图幅上放置 `Ground` 符号，右键选 `Finish`。

   ![图 12　回路闭合并加了接地符号](/images/posts/pics/fig12-circuit-closed-ground.png)

> 注意：对电流绕组来说，**“带点”的端子为正**；电流从带点端子流向不带点端子时为正。按图中这样接线，第 6 章 `Current vs Time` 图里得到的是**负电流**。把绕组方向反过来，问题本身不变，只是那张图会显示正电流。

> 另注：图 12 是接线完成时的样子，绕组标签仍显示默认名（`WindingName` 一类）；把 `Name` 改成 `currentwinding` 后的成品就是图 9 的样子。原文这两张截图的元件命名先后并不一致，见附录 C 第 4 条。

#### 4.4.3 Export the Netlist（导出网表）

1. 在 Maxwell Circuit Editor 里点 `Maxwell Circuit > Export Netlist`，出现 `Netlist Export` 对话框。
2. 选好外部电路文件的保存文件夹。
3. 在 `File name` 框里输入 `trans_circ`。
4. 点 `Save`。对话框关闭，回到 Circuit Editor。

#### 4.4.4 Save the Maxwell Circuit Design（保存电路设计）

1. 在工程树里右键这个电路设计，选 `Rename`，把名字改成 `ExternalCircuit`。
2. 点 `File > Save` 保存工程与新的电路设计。

#### 4.4.5 Assign the External Circuit（把外部电路指给设计）

1. 点 `Maxwell3D > Excitations > External Circuit > Edit External Circuit`，弹出 `Edit External Circuit` 对话框。
2. 点 `Import Circuit Netlist`，出现 `Select File` 对话框。
3. 在 `Files of type` 下拉里选 `Maxwell Circuit Netlist Files (*.sph)`。
4. 浏览到保存电路的位置，选 `trans_circ.sph`，点 `Open` 导入。
5. 点 `OK` 关闭 `Edit External Circuit`。

### 4.5 Set Up Mesh Operations（设置网格操作）

本例是**实心导体中的瞬态磁场**，会产生涡流。要拿到合理精度，这些对象里的网格必须更细，因为**集肤效应是准确瞬态解的一部分**。

给 `Outer_arm` 与 `Inner_arm` 加密网格：

1. 在 History Tree 里选 `Outer_arm`，按住 `Ctrl` 再选 `Inner_arm`。
2. 点 `Maxwell3D > Mesh > Assign Mesh Operation > Inside Selection > Length Based`，弹出 `Element Length Based Refinement` 对话框。
3. 在 `Maximum Length of Elements` 框输入 `10`，单位选 `mm`。
4. `Restrict the Number of Elements` 复选框**不勾**。
5. 点 `OK`。

这个操作会在瞬态求解**开始前**（运行时）细化网格。这套网格会用于**所有时间步**，所以网格密度要对整段瞬态过程的场行为都合适——不能只按初始时刻定。

### 4.6 Specify the Eddy Effect Calculation（指定涡流效应计算）

电导率不为零的对象里才能算涡流。

1. 点 `Maxwell3D > Excitations > Set Eddy Effects`，弹出 `Set Eddy Effect` 对话框。
2. 勾选 `Inner_arm` 与 `Outer_arm` 两个对象。
3. 点 `OK`。

### 4.7 Specifying Torque Calculation（指定转矩计算）

1. 在 History Tree 里点 `Inner_arm` 选中它。
2. 在工程树里右键 `Parameters` 行，弹出快捷菜单。
3. 选 `Assign > Torque`，弹出 `Torque` 对话框。
4. 在 `Axis` 下拉里选 `Global:Z`。
5. 轴方向选 `Positive` 单选按钮。
6. 点 `OK`。

---

## 5 - Setting Up and Running the Analysis（建立并运行求解）

本章任务：

- 建立求解设置；
- 运行并求解。

### 5.1 Set Up the Analysis（建立求解设置）

1. 在工程树里右键 `Analysis`，弹出快捷菜单。
2. 选 `Add Solution Setup`，弹出 `Solve Setup` 对话框。
3. 点 `General` 选项卡。
4. 在 `Stop time` 框输入 `0.04`，单位选 `s`。
5. 在 `Time step` 框输入 `0.005`，单位选 `s`。
6. 想在求解过程中保存场：
   1. 点 `Save Fields` 选项卡；
   2. `Type` 下拉选 `Linear Step`，指定扫描类型；
   3. `Start` 输入 `0.0`；
   4. `Stop` 输入 `0.04`；
   5. `Step Size` 输入 `0.005`；
   6. 点 `Add to List`。
7. 点 `OK`。
8. 点 `File > Save` 保存模型，再运行求解。

### 5.2 Run the Analysis（运行求解）

在 Project Manager 里右键 `Analysis`，快捷菜单选 `Analyze`。求解耗时取决于机器速度、内存，以及是否有别的程序在抢资源；进度在 `Progress` 条里显示。

---

## 6 - Post Processing the Results（结果后处理）

本章任务：

- 画磁通密度矢量图；
- 画电流密度分布；
- 画转矩随时间变化；
- 画电流随时间变化。

### 6.1 Plot the Magnetic Flux Density Vector（画磁通密度矢量）

flux density 矢量画在器件的**中垂对称面**上。这个绘图面来自此前建的相对坐标系 `RelativeCS1`。

#### 6.1.1 Create an Object List（建对象列表）

只想在两个电枢上显示结果，所以先把这两个对象做成一个列表。

1. 选中 `Outer_arm` 与 `Inner_arm`。
2. 点 `Modeler > List > Create > Object List`。选中对象的列表 `Objectlist1` 出现在 History Tree 的 `Lists` 下。

#### 6.1.2 Plot the Quantity（画这个物理量）

1. 把 `Outer_arm` 与 `Inner_arm` 的显示方式都改成线框：点 `View > Render > Wire Frame`。
2. 在 History Tree 的 `Planes` 下选 `RelativeCS1:XY` 平面。
3. 在工程树里右键 `Field Overlays`，选 `Fields > B > B_Vector`，弹出 `Create Field Plot` 对话框。
4. 确认 `Quantity` 列表里选的是 `B_Vector`。
5. 在 `In Volume` 列表里选 `Objectlist1`。
6. 点 `Done`。

`B_Vector` 图如下。**0 s 时矢量值全为零**，因为绕组设置里用的脉冲源初始电压是 0：

![图 13　0 s 时刻的 B_Vector：色标三档都是 0.0000e+000](/images/posts/pics/fig13-bvector-0s.png)

#### 6.1.3 Set the Solution Context（切换解的时间上下文）

1. 点 `View > Set Solution Context`，或双击建模窗里的时间显示。弹出 `Set View Context` 对话框。
2. `Solution Name` 下拉选 `Setup1`。
3. 把 `Time` 下拉设为 `0.04s`。
4. 点 `OK`。图会自动更新到新时刻：

![图 14　切到 0.04 s 后的 B_Vector：色标上限 5.4404e-001 T](/images/posts/pics/fig14-bvector-004s.png)

#### 6.1.4 Adjust the Plot Parameters（调整绘图参数）

1. 点 `Maxwell3D > Fields > Modify Plot Attributes`，弹出 `Select Plot Folder` 对话框。
2. 在列表里选 `B`，点 `OK`，出现可改绘图属性的对话框。

   > 也可以右键任意已显示图图的图例（legend），快捷菜单里可隐藏或修改该图。

3. 点 `Scale` 选项卡。
4. 勾选 `Use Limits` 复选框。
5. `Min` 框输入 `2.0E-006`，`Max` 框输入 `7.5E-001`。
6. 点 `Plots` 选项卡（原文写作 "Click to Plots tab"，`to` 是多余的字）。
7. 在 `Vector Plot` 区把 `Min` 设为 `1`、`Max` 设为 `5`。
8. 点 `Apply`，再点 `Close`。图应当类似下图：

![图 15　统一色标（2.0e-6 ～ 7.5e-1 T）并降低矢量密度后的 B_Vector](/images/posts/pics/fig15-bvector-scaled.png)

9. 在 Project Manager 里右键 `B_Vector1`，快捷菜单选 `Plot Visibility` 把这张图关掉。
10. 把 `Solution Context` 调回 `0s`。

### 6.2 Plot the Current Density Distribution（画电流密度分布）

在同一个 `RelativeCS1:XY` 平面上画电流密度：

1. 选中该平面，在建模窗里右键，弹出快捷菜单。
2. 选 `Fields > J > Mag_J`，弹出 `Create Field Plot` 对话框。
3. `In Volume` 列表选 `Outer_arm`。
4. 点 `Done` 出图。
5. 把 `Solution Context` 设成 `0.04s`。

场只部分穿透定子，电流密度的瞬态分布显示出明显的**集肤效应**：

![图 16　0.04 s 时 Outer_arm 上的 Mag_J（A/m²）：电流挤在表层](/images/posts/pics/fig16-current-density.png)

### 6.3 Plot Torque and Current（画转矩与电流）

瞬态分析的一个重要能力是**把全局量画成时间的函数**。这类量包括电流与电压、功率损耗、转矩/力、绕组磁链、感应电压。

#### 6.3.1 Create a Torque vs. Time Plot（转矩-时间曲线）

1. 右键工程树里的 `Results`，选 `Create Transient Report > Rectangular Plot`，弹出 `Traces` 对话框。
2. `Solution` 下拉选解设置（`Setup1`）。
3. `Category` 列表选 `Torque`。
4. 点 `New Report` 按钮。
5. 点 `Close` 关闭对话框。

得到的曲线（横轴 0～40 ms，纵轴为 `Torque1.Torque`，单位 mNewtonMeter）：

![图 17　转矩随时间：从 0 单调下降到约 −140 mN·m](/images/posts/pics/fig17-torque-time.png)

#### 6.3.2 Create a Current vs. Time Plot（电流-时间曲线）

1. 右键工程树里的 `Results`，选 `Create Transient Report > Rectangular Plot`，弹出 `Traces` 对话框。
2. `Solution` 下拉选 `Setup1`。
3. `Category` 列表选 `Winding`。
4. `Quantity` 列表选 `Current`。
5. 点 `New Report` 按钮。
6. 点 `Close` 关闭对话框（原文写作 "Click Close to display the dismiss the dialog"，句子是乱的）。

曲线如下，注意**电流是负的**（约 −1.6 A 收尾），原因见 4.4.2 的 `Note`：

![图 18　绕组电流随时间：0 → −1.6 A，指数式下降](/images/posts/pics/fig18-current-time.png)

#### 6.3.3 Close the Plot（关闭图窗）

- 点图窗右上角的 `X`。

> 关掉图窗后图并没有丢，它仍列在工程树的 `Results` 下，随时可以再打开。

---

## 7 - Including Motion in the Simulation（把运动加入仿真）

要让 `Inner_arm` 的运动参与计算，必须用一个**网格带（mesh band）**把该对象与模型其余部分隔开。为此要在 `Inner_arm` 与 `Outer_arm` 之间加两个对象。

一般规则：**任何运动对象都必须用网格带与静止模型隔开。** 详见帮助主题 *Maxwell 3D Technical Notes: Meshing and Band Setting Recommendations for 3D Transient Applications with Motion*。

本章任务：

- 给仿真加入大运动；
- 求解带运动的瞬态问题；
- 后处理瞬态结果；
- 关闭工程并退出 Maxwell。

### 7.1 Add Motion to the Design（给设计加运动）

加运动之前，先把**“不带运动”**的设计存好并做一个副本。

1. 点 `File > Save` 保存设计。
2. 在工程树里右键工程下的 `Rotational_Act_TR` 设计，选 `Copy`。
3. 在工程树里右键工程名（同样叫 `Rotational_Act_TR`），选 `Paste`。同一个工程下出现第二份同样的设计，默认名 `Rotational_Act_TR1`。
4. 双击 `Rotational_Act_TR1`，使其成为当前活动设计。

### 7.2 Add a Band Object to the Design（给设计加 band 对象）

band 对象是一个**正多面体（regular polyhedron）**，摆放时要把它内部所有旋转对象都包住。

1. 把工作坐标系设为 `CS1`：点 `Modeler > Coordinate System > Set Working CS`，选 `RelativeCS1`，点 `Select`。
2. 绕 Z 轴建一个名为 `band` 的正多面体：
   1. 点 `Draw > Regular Polyhedron`；
   2. 在 `(X, Y, Z)` 框里输入原点 `(0, 0, -121)`，按 `Enter`；
   3. 在 `(dX, dY, dZ)` 框里输入半径 `(52.5, 0, 0)`，按 `Enter`；
   4. 在 `(dX, dY, dZ)` 框里输入高度 `(0, 0, 242)`，按 `Enter`；弹出 `Segment number` 对话框；
   5. 在 `Number of segments` 文本框输入 `24`；
   6. 点 `OK`，出现 `Properties` 窗口；
   7. 点 `Attribute` 选项卡；
   8. 把 `Name` 改成 `band`；
   9. 确认 `band` 的材料是 `vacuum`（应当是默认值）；
   10. 点 `OK`。一个名为 `band` 的多面体画好了。
3. 建一个名为 `air_rotor` 的圆柱：
   1. 点 `Draw > Cylinder`，光标变成小方块，进入绘图模式；
   2. 在屏幕底部 `(X, Y, Z)` 框输入柱底面中心 `(0,0,-120)`，按 `Enter`；
   3. 在底部 `dX` 框输入半径 `51.05`，按 `Enter`；
   4. 在底部 `dZ` 框输入高度 `240`，按 `Enter`；出现 `Properties` 窗口；
   5. 点 `Attribute` 选项卡；
   6. 把 `Name` 改成 `air_rotor`；
   7. 确认材料是 `vacuum`（默认值）；
   8. 点 `OK`。圆柱 `air_rotor` 画好了。

### 7.3 Assign Motion to the Band Object（给 band 赋运动）

band 对象的圆周落在内电枢与外电枢之间，其内部包住 `air_rotor` 与 `Inner_arm`。

1. 在 History Tree 里选 `band`。
2. 在工程树 `Rotational_Act_TR1` 下右键 `Model`，选 `Motion Setup > Assign Band`，弹出 `Motion Setup` 对话框。
3. 点 `Type` 选项卡。
4. `Motion Type` 选 `Rotation`。
5. `Rotation Axis` 设为 `Global:Z`，并选 `negative` 单选按钮。
6. 点 `Mechanical` 选项卡。
7. 勾选 `Consider Mechanical Transient` 复选框。
8. `Moment of Inertia` 框输入 `0.0024`，`Damping` 框输入 `0.015`。
9. 点 `OK`。

### 7.4 Apply Meshing to the Band Object（给 band 施加网格）

1. 在 History Tree 里选中 `band` 对象。
2. 点 `Maxwell3D > Mesh > Assign Mesh Operation > Inside Selection > Length Based`，弹出 `Element Length Based Refinement` 对话框。
3. `Maximum Length of Elements` 框输入 `20`，单位选 `mm`。
4. 点 `OK`。
5. 初始化问题：在工程树里右键 `Setup1`，选 `Revert to Initial Mesh`。

现在可以带大运动开始求解了。

### 7.5 Set Up the Transient Analysis（建立第二个瞬态求解）

1. 在工程树里右键 `Analysis`，弹出快捷菜单。
2. 选 `Add Solution Setup`，弹出 `Solve Setup` 对话框。
3. 点 `General` 选项卡。
4. `Stop time` 框输入 `0.9`，单位 `s`。
5. `Time step` 框输入 `0.005`，单位 `s`。
6. 加扫描：
   1. 点 `Save Fields` 选项卡；
   2. `Type` 下拉选 `Linear Step`；
   3. `Start` 输入 `0.0`；
   4. `Stop` 输入 `0.9`；
   5. `Step Size` 输入 `0.005`；
   6. 点 `Add to List`。
7. 点 `OK`。

### 7.6 Run the Transient Analysis（运行瞬态求解）

在工程树 `Analysis` 下右键 `Setup2`，选 `Analyze`。

### 7.7 Post Process the Transient Results（后处理瞬态结果）

对瞬态解，多了若干**机械量**（可画成时间的二维曲线），这些是加运动之前没有的。为设为 `Transient` 的解建报告时，这些新量可以作为 trace 加进来。

#### 7.7.1 Create a Position vs. Time Plot（位置-时间曲线）

1. 右键工程树 `Results`，选 `Create Transient Report > Rectangular Plot`，弹出 `Traces` 对话框。
2. `Solution` 下拉选 `Setup2`。
3. `Category` 列表选 `Position`。
4. 点 `New Report`。
5. 点 `Close` 关闭对话框。

转子位置（度）随时间：先冲到约 42°，经阻尼振荡后稳定在 31° 左右。

![图 19　Moving1.Position 随时间（0～900 ms）](/images/posts/pics/fig19-position-time.png)

#### 7.7.2 Current vs. Time Plot with Motion（带运动的电流-时间曲线）

1. 右键 `Results`，选 `Create Transient Report > Rectangular Plot`。
2. `Solution` 选 `Setup2`。
3. `Category` 选 `Winding`。
4. `Quantity` 选 `Current`。
5. 点 `New Report`。
6. 点 `Close`。

带运动时电流先快速跌到约 −1.75 A，随后在 −1.9 A 附近小幅波动：

![图 20　带运动的绕组电流（XY Plot 4）](/images/posts/pics/fig20-current-motion.png)

#### 7.7.3 Torque vs. Time Plot with Motion（带运动的转矩-时间曲线）

1. 右键 `Results`，选 `Create Report > Transient > Rectangular Plot`。弹出 `Traces` 对话框。
2. `Solution` 选 `Setup2`。
3. `Category` 选 `Torque`。
4. `Quantity` 选 `Moving1.Torque`。
5. 点 `New Report`。

得到的 `Moving1.Torque` 是**振荡衰减**的，峰谷约 ±140 mN·m：

![图 21　Moving1.Torque 随时间（XY Plot 5）](/images/posts/pics/fig21-torque-motion.png)

6. 点 `Close` 关闭对话框。

#### 7.7.4 Create a Power Loss vs. Time Plot（涡流损耗-时间曲线）

画 `Inner_Arm` 与 `Outer_Arm` 中涡流功率损耗随时间的变化：

1. 右键 `Results`，选 `Create Transient Report > Rectangular Plot`。
2. `Solution` 选 `Setup2`。
3. `Category` 选 `Loss`。
4. `Quantity` 选 `Solid Loss`。
5. 点 `New Report`。
6. 点 `Close`。

损耗在最初几十毫秒内冲到约 190 mW，随后迅速衰减到接近 0——这与图 16 里“电流被挤到表层、随后趋于稳态”的判断一致：

![图 22　SolidLoss 随时间（XY Plot 6）](/images/posts/pics/fig22-solid-loss.png)

---

## 8 - Close the Project and Exit Electronics Desktop（关闭工程并退出）

恭喜，你已经走完 *Getting Started with Maxwell: Transient Problem*。可以关掉工程、退出 Ansys Electronics Desktop 了。

1. 点 `File > Save` 保存工程。
2. 点 `File > Close`。
3. 点 `File > Exit` 退出 Electronics Desktop。

---

## 附录 A：界面术语对照

- `Solution Type`：求解类型 → `Transient`
- `Set Model Units`：模型单位 → `mm`
- `File > Open Examples`：打开随装示例工程
- `Edit > Select All` / `Copy` / `Paste`：跨工程复制几何与材料
- `View > Fit All > All Views`（`Ctrl-D`）：全视图缩放
- `View/Edit Material`：材料属性编辑
- `Relative Permeability > B-H Curve`：非线性磁导率（B-H 曲线）
- `Coil Terminal`：线圈端面激励，`Number of Conductors` = 350
- `Add Winding`：添加绕组，`Type` = `External`，`Stranded`
- `Add Terminals`：把 `CoilTerminal_1/2` 挂到绕组下
- `Maxwell Circuit Design`：Maxwell 电路设计（`ExternalCircuit`）
- `VPulse`：脉冲电压源；`V1/V2/Td/Tr/Tf/Pw/Period`
- `Draw > Wire` / `Draw > Ground`：连线 / 接地符号
- `Export Netlist`：导出 `.sph` 网表
- `Edit External Circuit`：把网表导入 Maxwell 设计
- `Assign Mesh Operation > Inside Selection > Length Based`：按最大单元长度加密
- `Set Eddy Effects`：指定哪些对象算涡流
- `Parameters > Assign > Torque`：转矩参数，`Axis` = `Global:Z`
- `Add Solution Setup`：添加解设置（`Setup1` / `Setup2`）
- `Stop time` / `Time step`：终止时间 / 时间步
- `Save Fields > Linear Step + Add to List`：按等步长保存场
- `Set Solution Context`：切换后处理所用的时间片
- `Modify Plot Attributes > Scale > Use Limits`：手动设色标上下限
- `Plot Visibility`：临时隐藏/显示场图
- `Create Transient Report > Rectangular Plot`：瞬态报告
- `Regular Polyhedron`：正多面体（band 用，`Number of segments` = 24）
- `Motion Setup > Assign Band`：给 band 赋运动
- `Consider Mechanical Transient`：计入机械瞬态（转动惯量 + 阻尼）
- `Revert to Initial Mesh`：回到初始网格
- `Moving1.Torque` / `Moving1.Position`：带运动后的机械量

## 附录 B：结果对照

- 求解时长：0.04 s，步长 0.005 s（`Setup1`）；带运动 0.9 s，步长 0.005 s（`Setup2`）
- 电枢网格：最大单元 10 mm；band 网格：20 mm
- 线圈：350 匝（`Number of Conductors`），外部电路 3.09 Ω + 0～5.97 V 脉冲
- 0 s 时 `B_Vector` 全为 0；0.04 s 时色标上限约 0.544 T（未限幅）
- 统一色标后范围：2.0e-6 ～ 7.5e-1 T；矢量密度 `Min = 1`、`Max = 5`
- 无运动时：转矩 0 → 约 −140 mN·m，电流 0 → 约 −1.6 A
- 有运动时：位置稳定在约 31°，电流约 −1.9 A，转矩振荡约 ±140 mN·m，起始涡流损耗约 190 mW
- 转动惯量 0.0024，阻尼 0.015（单位见对话框）

## 附录 C：原文自身的不一致（已逐处标注）

1. **工程后缀**：正文说保存为 `Rotational_Act_TR.mxwl`；Maxwell 工程实际是 `.aedt`。
2. **引言口径**：1-1 段说本指南“求解一个带运动的旋转执行器**静磁**问题”，而全书通篇是 **Transient**（1-1 段上一句也写着“带运动”）。
3. **`Number of Conductors` 那句**：原文 "Type 350 n the Number of Conductors box"，漏了 `i`。
4. **电路截图里的元件名**：4.4.1 要求把绕组改名为 `currentwinding`，但 4.4.2 完成图（图 12）里的标签仍是默认名；只有 4.4 开头那张成品图（图 9）显示 `currentwinding`。
5. **`Click to Plots tab`**：6.1.4 第 6 步多了个 `to`。
6. **`Click Close to display the dismiss the dialog`**：6.3.2 第 6 步句子残缺，本意是“点 `Close` 关掉对话框”。
7. **图的标题**：图 17、图 18 的表头是 `Rotational_actuatorTR`，与工程名 `Rotational_Act_TR` 不一致；图 19 的表头是 `Rotational_actuatorTR1_motion1`；而图 20～22 又写成 `Rotational_Act_TR1`。同一份工程，四种写法。
8. **`Setup1` 的 `Revert to Initial Mesh`**：7.4 在 `Setup1`（无运动、已求解完）上做，而新加的 `Setup2` 才是要带运动求解的——这一步的意图是“回到初始网格再重新剖分”，按原文操作即可。

## 附录 D：容易踩的坑

1. **忘记先做静磁篇**：本章几何是从 `Rotational_actuator.aedt` 复制来的，工程不存在就无从粘贴。
2. **电路里绕组没改名**：`Winding` 元件名必须与 Maxwell 绕组名 `currentwinding` 完全一致，否则网表导入后激励找不到对象。
3. **网表没重新导出**：改了电路不重导 `.sph`，Maxwell 用的是旧电路，结果会“莫名不变”。
4. **只设 `Stop time` 没设 `Save Fields`**：场图只有一个时刻（其实是没有可切的时间片），第 6 章的时间对比做不了。
5. **网格按 10 mm 却忘了 band 的 20 mm**：band 网格过粗会让运动界面插值失真，转矩曲线出现虚假抖动。
6. **`Restrict the Number of Elements` 勾上**：单元数被限制后加密不生效，集肤层分辨不出来。
7. **涡流对象漏勾**：不勾 `Set Eddy Effects`，`Solid Loss` 近乎为零，图 22 画出来是一条平线。
8. **运动方向搞反**：`Rotation Axis` 的 `negative` 与转矩符号是配套的；换成正向，位置曲线会朝负角度跑。
9. **忘了 `Revert to Initial Mesh`**：带运动重解时仍沿用求解完的网格，band 内外网格不匹配，容易报网格错误。
10. **在 `Setup1` 上画带运动的结果**：`Setup2` 才是含运动的解，报告里 `Solution` 下拉要选对，否则 `Position` 之类根本不出现在 `Category` 里。

---

原文：*Getting Started with Maxwell: Transient Problem*, Release 2021 R2, ANSYS, Inc. © 1986–2021。本文为学习用途的中文整理，22 幅界面截图均取自原文，版权归 ANSYS, Inc. 所有。
