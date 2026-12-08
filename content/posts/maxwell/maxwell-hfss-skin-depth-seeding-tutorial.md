---
title: 'ANSYS Maxwell / HFSS 集肤深度网格加密（Skin Depth Seeding）原理与操作教程'
date: '2026-12-08T13:03:06+08:00'
draft: false
lastmod: '2026-12-08T13:03:06+08:00'

categories: [Maxwell]
tags: ["ANSYS Maxwell", "HFSS", "集肤深度", "Skin Depth Seeding", "分层单元", "网格剖分", "Clip Plane", "Mesh Feedback", "教程"]
slug: "maxwell-hfss-skin-depth-seeding-tutorial"
cover: "/images/posts/pics/fig29-95pct-perfect-layering.png"
covercaption: "95% 的三角形获得完美层化，边缘处较差"
nolastmod: true
showtoc: true
comments: true
math: false
---

ANSYS 官方 Getting Started 教程（Getting Started with Maxwell: Skin Depth Seeding，2021 R2，35 页）的全文中文对照版，51 张原版插图全部按原位收录：集肤深度加密与显式分层的取舍、分层单元（layered elements）的实现变化、曲面网格与 Surface Triangle Length 对层化成功率的作用、Calculate Skin Depth 与层数/单元数上限、Generate Mesh 与 Mesh Feedback 的成功率统计、Clip Plane 剖切看内部网格，以及用黄色警告三角形逐面定位问题的完整流程；界面术语保留英文，界面构成一律用列表说明，并附原文自身五处前后不一致的标注。

<!--more-->

这是 ANSYS 官方入门文档 *Getting Started with Maxwell: Skin Depth Seeding*（Release 2021 R2，2021 年 7 月，共 35 页）的**全文中文对照版**。

- 原文章节结构（2 章，含全部小节）、操作顺序、所有数值全部保留；
- **原文 51 幅插图全部收录**，编号 `图 1`～`图 51` 与原文出现顺序一致，插在对应位置；
- 菜单、对话框、字段名保留英文原名；
- 原文两张**以图片形式出现的表格**（图 5、图 30）除保留原图外，下面同时给出可检索的数值表；
- 原文的版权页、目录（第 1–6 页）不含正文信息，未收录。

> 这篇文档与具体模型无关，讲的是**方法**：什么时候该用集肤深度加密、参数怎么选、成功率怎么读。本文不讨论“什么用户该用它”（原文明确说明这一点不在讨论范围内）。

## 阅读约定

- 程序步骤用编号列表；单个项目符号表示只有一步。
- 粗体表示**键盘输入**、**屏幕提示/选项/对话框名称**、**菜单命令**（如 `Assign Mesh Operation > On Selection`）。
- 斜体表示强调与出版物标题。
- 公式用 `$...$` 与 `$$...$$` 书写。
- 命令有三种入口：**Ribbon 功能区**、**菜单栏**、**右键快捷菜单**。
- 任何对话框按 `F1` 可打开对应的上下文帮助。

---

## 1 - Introduction（引言）

这篇 Getting Started 指南讲的是在 Ansys Electronics Desktop 里怎么用 **Skin Depth Seeding**。

它回答两个问题：

- 什么是 Skin Depth seeding？
- 为什么要用 seeding？

它还覆盖这些主题：

- 集肤深度网格图的显示（mesh plot visualization）；
- 相比旧实现的改进；
- 用简单模型做试验；
- 如何选设置。

**不**讨论的是：用户什么时候该用 Skin Depth Seeding。

### 1.1 What Is Skin Depth Seeding?（什么是集肤深度加密）

Skin Depth seeding 是**使用 3D Modeler 的求解器**（包括 HFSS 与 Maxwell 3D）的一个网格操作特性。

- `Length Based` 网格操作：细化**指定的对象或面**；
- `Skin Depth Based` 网格细化：让你**计算或指定一个集肤深度**用于网格细化，并指定在这个集肤深度内要生成**多少层单元**。

入口在 `Mesh` 的右键菜单里：

![图 1　Mesh 右键菜单：Assign Mesh Operation > On Selection > Skin Depth Based](/images/posts/pics/fig01-assign-skin-depth-menu.png)

集肤深度是**所有层加起来的总深度**。`Skin Depth` 这个设置提供了一条捷径：不用真的建出每层的物理模型（伪 sheet 体），也能得到分层效果。建一个复杂的多层物理模型很麻烦，改错了也难查；而改集肤深度、面三角形边长、层数这三件事又简单又快，试错周期极短。用 Skin Depth 细化，模型本身要好调得多：

![图 2　Skin Depth Based Refinement 对话框：Skin Depth、Number of Layers、Surface Triangle Length、Number of Elements](/images/posts/pics/fig02-skin-depth-dialog.png)

举个例子：一个转子，画成**七个对象堆起来**的样子：

![图 3　由七个对象堆叠而成的转子（伪体分层法）](/images/posts/pics/fig03-rotor-seven-bodies.png)

在**单个对象**上做 Skin Depth 分层，解的精度可以与之相当甚至更好，而创建和调整要容易得多：

![图 4　同一个对象用集肤深度分层后的效果](/images/posts/pics/fig04-layered-on-single-body.png)

用 **Skin Depth Layering 法**试验各种堆叠方案，要做的只有三步：

- 回到初始网格（revert to initial mesh）；
- 改设置；
- 重新施加网格操作（apply mesh ops）。

用**伪体（pseudo body）法**试验同样的事，则要：

- 按不同厚度重新建模型；
- 重做整个初始网格；
- 有些高度上 Tau 网格器未必可用。

Skin Depth Layering 明显更快更省事。两种做法都要记住一点：**分层网格或伪体建模只是通往好解的手段，不是目的本身。** 对相关的设计使用分层单元，只是通往好解的一条路。

比如，某个伪模型设计有 **85K 个四面体（tets）**，下表给出 `Surface Triangle Length` 目标取不同值时的结果（原文此表是图片）：

![图 5　不同 Surface Triangle Length 目标下的层化成功率与单元数](/images/posts/pics/fig05-success-rate-table-a.png)

| Tri length target (mm) | Total skin depth (mm) | Number of layers | Mesh size element count | Perfect layering by tri count | Perfect layering by area |
| --- | --- | --- | --- | --- | --- |
| 15.0 | 6.3 | 6 | 63K | 43% | 65% |
| 10.0 | 6.3 | 6 | 68K | 95% | 94% |
| 8.0 | 6.3 | 6 | 76K | 96% | 93% |
| 6 | 6.3 | 6 | 97K | 97% | 94% |

层化报告会把**对角线翻转（diagonal shifting）算作失败**，哪怕层确实生成了：

![图 6　左：所尝试的层化；右：发生对角线翻转时，即使有层也算失败](/images/posts/pics/fig06-diagonal-shifting.png)

### 1.2 Why Use Seeding?（为什么要用 seeding）

一般原则：Ansys **推荐用自适应网格**。但有些情况下自适应求解根本做不了，Skin Depth Seeding 在这些情况下能帮上忙。另外，有些用户在自己搭分层结构来“逼”网格时，会主动要求用 Skin Depth Seeding——这会影响网格的健壮性。

在合适的项目里用 Skin Depth Seeding，是**更快拿到收敛解**的一条路。

下图是三种做法的对比曲线：

![图 7　Ohmic Loss vs number of passes：三条曲线的收敛过程对比](/images/posts/pics/fig07-ohmic-loss-vs-passes.png)

图例含义（原文按颜色说明）：

- **绿色** `NoSheetNoSeed`：不做 seeding、不加 sheet，原始模型纯自适应解；
- **红色** `SheetProj`：用 sheet 体分层的版本；
- **蓝色** `SeedProj`：新的 Skin Depth Seeding，不过取的是略早的结果；按原文说法，最新结果比蓝色这条好得多。

### 1.3 Skin Depth Seeding Implementation Change（实现方式的变化）

2018 年之前，Skin Depth Seeding 用的是**分层点（layered points）**；现在的实现用**分层单元（layered elements）**。

另外要区分三种网格操作：

- `On Selection > Length Based`：加密发生在**表面**；
- `Inside Selection > Length Based`：加密发生在**体的内部空间**；
- 这两种 `Length Based` 操作都**不涉及** Skin Depth seeding。

对比 `On Selection >` 与 `Inside Selection >` 两种 `Length Based` 操作的表面网格：

![图 8　同一对模型的表面网格：左侧 On Selection，右侧 Inside Selection](/images/posts/pics/fig08-on-vs-inside-surface-mesh.png)

表面网格看起来差不多，但用剖切面（clip plane）看内部，`Inside Selection` 的内部网格就完全不同了：

![图 9　剖切对比：On Selection（左）与 Inside Selection（右）的内部网格不同](/images/posts/pics/fig09-on-vs-inside-clip-interior.png)

### 1.4 Layered Elements Implementation（分层单元的实现）

与其他 EM 工具、其他物理场相比，Electronics Desktop **需要的层数更少**。与其他工具的区别在于，Electronics Desktop：

- 不只看分层单元；
- 还在意单元数量、内部有多少点/单元；
- 能把单元数控制得**极小**。

分层单元可以施加在实体**选定的面**上：单元沿面方向**拉伸**、沿法向**压缩**。

下图是本节的实例：剖切后可见四面体沿表面方向长约 2 mm，而沿法向只有零点零几毫米——第一层仅 **0.011 mm** 厚，第二层约 **0.023 mm**，第三层 **0.046 mm**：

![图 10　剖切看分层单元：沿面方向 2 mm，法向三层依次 0.011 / 0.023 / 0.046 mm](/images/posts/pics/fig10-layer-thickness-clip.png)

### 1.5 General Guidance for Skin Depth Based Refinement（通用建议）

想真正搞懂 Skin Depth 细化是怎么工作的，最好拿简单模型做实验，观察细化行为。可以在 scratch project 里单独测试带集肤深度加密的体。

尤其是含**真曲面**的模型（例如真正的圆柱），`Curved Surface Meshing` 设置对层化成功率影响很大。要改这个设置（以及其它设置），在 Project Manager 里右键 `Mesh`，选 `Initial Mesh Settings`：

![图 11　Initial Mesh Settings：Mesh Method 与 Curved Surface Meshing（Use Slider）](/images/posts/pics/fig11-initial-mesh-settings.png)

选一个**很粗**的初始网格，成功率会很低（60%）。网格细一点就容易到 80%，甚至冲到 95%。

例如下图是一个**多面体柱（faceted cylinder）**，一个面上显示三角形与线段；空心的三角形表示层化不完美，但成功率其实很好：

![图 12　多面体柱：成功率 86%（按计数 86%，按面积 86%）](/images/posts/pics/fig12-faceted-cylinder-success.png)

换成**真圆柱**、网格设置相似（`Curved Surface Meshing` 用中等分辨率），成功率就低了：

![图 13　真圆柱：成功率降到 55%（按计数）/ 49%（按面积）](/images/posts/pics/fig13-true-cylinder-success.png)

把滑条往右挪**两格**，对真圆柱成功率的改善比改 `Skin Depth Refinement` 更有效。这个例子里，总体成功率从 **55% 升到 81%**：

![图 14　滑条右移两格后：成功率 81%（按计数）/ 76%（按面积）](/images/posts/pics/fig14-true-cylinder-improved.png)

注意：不同层（本例是 0 到 4 层）的成功率是**不一样**的。

除了 `Initial Mesh Settings` 对话框里的选项，还可以用 `Skin Depth Based Refinement` 的设置把成功率调到能支撑一个好解的水平。入口是：右键 Project Manager 里的 `Mesh`，选 `Assign Mesh Operation > On Selection > Skin Depth Based`：

![图 15　同一族对话框的另一种参数组合：Skin Depth 0.02 mm、4 层、Surface Triangle Length 0.3 mm](/images/posts/pics/fig15-dialog-002-4-03.png)

降低 `Surface Triangle Length` 目标可以提高层化成功率——这里的“成功”指**一致的**分层。

要看 `Surface Triangle Length` 与**平均集肤深度**的**比值**。经验建议：

- 避免表面出现被拉伸的三角形；
- 让面内部有几个点；
- 测试一个较宽的比值范围：**2.5 到 800**；
- 比值设到 **100 或以上**，有助于拿到好的成功率；
- 超过 **800**，网格容差（mesh tolerance Quality）问题就会掺进来。

![图 16　Surface Triangle Length 取 0.18 mm 的实例](/images/posts/pics/fig16-surface-triangle-018.png)

记住：分层网格是**通往解的手段，不是终点**。分层单元只是拿到好解的一种方式。**永远要检查解的正确性与精度。**

### 1.6 Guidance for HFSS for Skin Depth Based Refinement（HFSS 的额外说明）

- 对导电材料，必须**启用 `Solve Inside`**，否则这个特性完全不起作用。
- 某些螺旋电感在启用 `Solve Inside` 后可能得到更好的 Q 值。
- 对于在导体内部求解的项目，可能只有**一部分模型**能从中受益。

### 1.7 User Inputs for Skin Depth Based Refinement（这个细化要填什么）

要让 Skin Depth Based 细化真正生效，选中 3D 对象的材料必须勾上 **`Solve Inside`** 属性：

![图 17　材料的 Solve Inside 复选框](/images/posts/pics/fig17-solve-inside.png)

操作路径：选中实体要施加细化的**面**，右键 Project Manager 里的 `Mesh`，选 `Assign Mesh Operation > On Selection > Skin Depth Based...`，弹出 `Skin Depth Based Refinement` 对话框（即图 2）。

`Skin Depth` 是**所有层加起来的总深度**：

![图 18　Skin Depth 字段（示例 0.08 mm）与 Calculate Skin Depth 按钮](/images/posts/pics/fig18-skin-depth-008.png)

> 层太薄会降低网格质量，或者不必要地生成一个非常大的网格。此外，在本操作及其**紧邻区域**内被细化的区域**不参与求解的自适应细化**——这也是要谨慎使用这个 seeding 操作的原因之一。

想按对象材料的**磁导率、电导率**以及**网格要细化的那个频率**自动算出集肤深度，点 `Calculate Skin Depth...`：

![图 19　Calculate Skin Depth：Relative Permeability 4000、Conductivity 1.03e7 mhos/m、Frequency 1 GHz](/images/posts/pics/fig19-calculate-skin-depth.png)

- `Relative Permeability` 与 `Conductivity` 的初值取自 Materials 库；
- 对 HFSS，`Frequency` 取自 `Solution Setup`。

> 这三个值都必须**非零**，这个功能才能算出结果。

点 `OK` 后 `Calculate Skin Depth` 对话框消失，算出的值出现在 `Skin Depth Based Refinement` 的 `Skin Depth` 字段里。

> 也可以不用计算，直接手填或改算出来的值。填完要检查这个值是否**装得进**对象的尺寸。

接下来指定 **`Number of Layers of Elements`**：

![图 20　Number of Layers of Elements（示例 3 层）](/images/posts/pics/fig20-layers-three.png)

层数可取 **2、3、4 或（最多）5 层**。第一层的厚度占集肤深度的：

$$\frac{1}{2^n-1} = 0.333,\ 0.143,\ 0.0667,\ 0.0322$$

对应 $n = 2,3,4,5$ 层（原文把分母写成 $2n-1$，与这四个数值对不上，见附录 C 第 1 条）。单元沿面方向拉伸、沿法向压缩。

可选地，在 `Surface Triangle Length` 文本框里给**表面网格的最大边长**：

![图 21　Surface Triangle Length（示例 0.1 mm）](/images/posts/pics/fig21-surface-triangle-01.png)

默认值是每个选中面的**包围盒最大边长的 20%**。求解器会把表面三角形网格（与表面相接的那些四面体的面）细化到边长小于等于这个值为止。

`Number of Elements` 区里：

![图 22　Number of Elements 区：Restrict the Number of Surface Elements 与 Maximum Number of Surface Elements](/images/posts/pics/fig22-number-of-elements.png)

- `Restrict Number of Surface Elements` 默认**不勾**。不勾时网格器能更有效地利用对称性；一旦限制表面单元数，对称性可能受影响。
- 但在某些情况下，限制表面单元数可以**防止细化失控**。
- 要限制细化时新增的单元数：先看 `Maximum Number of Surface Elements` 文本框里给出的**估计值**，再勾 `Restrict Number of Surface Elements` 把它启用，然后按需要调这个数。

> 在勾上 `Restrict Number of Surface Elements` 之前，`Maximum Number of Surface Elements` **改不动**，填的数对生成的网格**没有任何影响**。

网格生成时会用你指定的细化判据。这个操作大致相当于保存「一摞四面体薄片（slabs of tetrahedra）」，但**不保证**四面体不会穿过薄片交界面。用这个网格操作要谨慎：层太薄会降低网格质量，或不必要地生成很大的网格；而且在本操作及其紧邻区域内被细化的区域**不参与自适应细化**。

### 1.8 Generate Initial Mesh（只生成初始网格）

给模型定义好网格操作（`Initial Mesh Settings`、`Skin Depth Based` 或其它操作）之后，可以**只生成初始网格、不解算**。做法：右键 Project Manager 里的 `Analysis`，快捷菜单选 `Generate Mesh`：

![图 23　Analysis 右键菜单里的 Generate Mesh](/images/posts/pics/fig23-generate-mesh-menu.png)

生成网格后，可以叠加网格图、用 `Cut Plane` 特性检查网格的样子；也可以右键 `Analysis` 选 `View Mesh Feedback`，打开 `Model Analysis` 的 `Mesh Feedback` 选项卡，在那里评估网格是否成功、看有什么问题：

![图 24　Mesh Error Description：期望 41648 个三角形，实得 37292 个，按计数 90%、按面积 89%](/images/posts/pics/fig24-mesh-error-9090-a.png)

该选项卡上的 `Mesh Error Description` 框给出整体网格成功率的统计：**期望三角形数 vs 实得三角形数**，以及按**计数**和按**面积**统计的成功百分比。

---

## 2 - Skin Depth Mesh Plot Visualization（集肤深度网格图的显示）

Modeler 里有两种看网格的方式：

- **Mesh plots + Clip Planes**：网格图配合剖切面；
- **`Model Analysis` 窗口的 `Mesh Feedback` 选项卡**：还能给出统计数字。

生成网格后，可以画一张网格图，再用 `Clip Plane` 看内部网格特征。画网格图的入口是 `Field Overlays` 的右键菜单：

![图 25　Field Overlays 右键菜单：Fields > Plot Mesh...](/images/posts/pics/fig25-plot-mesh-menu.png)

如果你**没有**把端面选进分层，而端面与被选面成 **90°**，那么在表面网格图里也能看到一些层化痕迹。

有些情况下，表面网格的状态**并不代表**内部网格的质量。看这个例子：弯曲面上层化很好，但侧面因为**对角线翻转**而层化不完美：

![图 26　网格图与放大到单个面的效果](/images/posts/pics/fig26-mesh-plot-zoom.png)

从内部看层的分布，才能看出整体网格的质量：

![图 27　内部层化视图：整体网格的质量](/images/posts/pics/fig27-internal-layering.png)

下图是某个侧面特写，可以看到本例发生的对角线翻转：

![图 28　侧面特写：蓝色的对角线被翻转，层没有连成一致的一摞](/images/posts/pics/fig28-swapped-diagonal-closeup.png)

按这组设置，**95% 的面积**上各层网格是完全一致的：

![图 29　95% 的三角形获得完美层化，边缘附近较差](/images/posts/pics/fig29-95pct-perfect-layering.png)

图上标注的意思：实心三角形表示得到了完美层化，空心三角形表示想层化但没成；这里六层全画出来了。

改设置能提高成功率，但**100% 的成功率既不是好解的必要条件，也不总是好事**——那可能意味着一个非常大的网格和一次很吃力的仿真。注意本例中不同 `Surface Triangle Length` 下成功率不一样（原文此表是图片，与图 5 是同一张表）：

![图 30　不同 Surface Triangle Length 下的成功率（与图 5 同表）](/images/posts/pics/fig30-success-rate-table-b.png)

| Tri length target (mm) | Total skin depth (mm) | Number of layers | Mesh size element count | Perfect layering by tri count | Perfect layering by area |
| --- | --- | --- | --- | --- | --- |
| 15.0 | 6.3 | 6 | 63K | 43% | 65% |
| 10.0 | 6.3 | 6 | 68K | 95% | 94% |
| 8.0 | 6.3 | 6 | 76K | 96% | 93% |
| 6 | 6.3 | 6 | 97K | 97% | 94% |

成功率数字来自 `Model Analysis` 窗口的 `Mesh Error Description` 字段：

![图 31　Mesh Error Description：按计数 90%、按面积 89%](/images/posts/pics/fig31-mesh-error-9090-b.png)

### 2.1 Using a Clip Plane to View the Internal Mesh（用剖切面看内部网格）

看网格内部细节，可以用功能区 `View` 选项卡上的 `Clipping Planes` 特性，也可以用菜单 `View > Clipping > Clip Plane`：

![图 32　View 功能区上的 Clipping Planes 相关按钮，以及 Clip plane 对话框入口](/images/posts/pics/fig32-clip-plane-ribbon.png)

已经有解之后：

1. 选中模型的一个面。
2. 打开 `Clip Planes` 窗口，点 `Add > Use Selection`。窗口里出现一个已定义且已启用的剖切面，句柄显示为一个圆、中心球和方向锥：

   ![图 33　Clip Planes 窗口 + Add 下拉里的 Use selection，右侧是剖切后的模型](/images/posts/pics/fig33-clip-plane-use-selection.png)

句柄可能挡住你看内部网格。这时把剖切面移到物体侧面：

1. 点中心圆的边缘，直到出现**四个绿色方向箭头**：

   ![图 34　ClipPlane1 已勾 Enabled / Show Cap / Show Handle，右上可见句柄](/images/posts/pics/fig34-clip-plane-enabled.png)

   ![图 35　句柄特写：中心圆与四个绿色方向箭头](/images/posts/pics/fig35-clip-handle.png)

2. 点住句柄往右拖，直到它越过物体的表面：

   ![图 36　拖动句柄](/images/posts/pics/fig36-clip-handle-drag.png)

3. 要真正用这个句柄移动剖切面：把光标指到**内圆中心**，直到锥体变**黄**（光标不在中心时锥体不变色，内圆周围只会出现四个绿色方向箭头）：

   ![图 37　光标落在中心，锥体变黄](/images/posts/pics/fig37-clip-cone-yellow.png)

   从这里向右拖动剖切面，就能看到剖切面穿过物体、逐步露出内部网格的细节：

   ![图 38　剖切面移到物体侧面后，内部网格清晰可见](/images/posts/pics/fig38-clip-moved-aside.png)

剖切面视图很有揭示力，但不太好用；而且当平面在奇怪的位置切出**半个四面体**时，会把好网格显得很糟。另一种看网格数据的办法是用 `Model Analysis` 窗口。

### 2.2 Viewing Mesh Feedback to Critique the Internal Mesh（用 Mesh Feedback 评判内部网格）

看 mesh feedback 时**不要**同时打开网格图显示。跑完 `Analysis` 或点过 `Generate Mesh`（在 `Analysis` 快捷菜单里）之后，右键 Project Manager 里的 `Analysis`，选 `View Mesh Feedback` 打开 `Model Analysis` 窗口。如果生成网格时出过错，错误会列在这个窗口的 `Mesh Feedback` 选项卡下：

![图 39　Model Analysis：没有网格错误时，列表为空、描述框也为空](/images/posts/pics/fig39-model-analysis-empty.png)

在左侧面板选一行 `Mesh Error`，右侧面板就会填上对应的面、三角形与线段信息：

![图 40　选中 Face 行：右侧列出该体的面清单，描述框给出 90%/89%](/images/posts/pics/fig40-select-face-list.png)

![图 41　Mesh Error Description：期望 41648 个三角形 / 463.920922 mm²，实得 37292 个，按计数 90%、按面积 89%](/images/posts/pics/fig41-mesh-error-desc.png)

左侧的 **Row 0** 是「面」这一级——`Mesh Layering` 就赋在它上面。`Layer 1` 最靠近面，`Layer n` 最远。右侧初始显示的是一个**逗号分隔的面清单**，列出该体关联的所有面。

`Mesh Error Description` 框描述所选层的结果：先给 `Total Expected`（期望）与 `Total Found`（实得）的三角形数，再给**按计数**与**按面积**的成功百分比。左侧选哪一行，这个描述框就跟着变成哪一层的结果：

![图 42　选 Layer 4：N Layers = 4，期望 10412 个三角形 / 115.059677 mm²，实得 8098 个，78% / 78%](/images/posts/pics/fig42-layer4-78pct.png)

![图 43　选 Layer 1：同一 N Layers = 4，期望 10412 个 / 116.577228 mm²，实得 10243 个，98% / 98%](/images/posts/pics/fig43-layer1-98pct.png)

注意换行选择时，`Mesh Error Description` 里的 `Layer` 计数会跟着变。

### 2.3 Selecting and Viewing Specific Faces（选中并查看具体的面）

在 Mesh Error 面板里选中一层时，右侧面板里与该层相关的、**有网格错误的**面会以逗号分隔的清单被选中（高亮）。Modeler 窗口显示所有被选中的面：

![图 44　初始视图里的黄色警告，以及放大后看到的黄色警告三角形](/images/posts/pics/fig44-warning-triangles.png)

放大就能看到组成这些黄色区域的、一个个**黄色的 Mesh Warning 三角形**：

![图 45　选中一个面（洋红高亮），右侧模型里对应面同步高亮](/images/posts/pics/fig45-face-highlight.png)

Mesh Error 面板里接下来的行，按**体**或**面**列出该层的错误条目。如果模型的面太多、面板装不下，可以调整窗口大小或用滚动条。在 `Model Analysis` 里选中体或面所在的行，Modeler 窗口里对应的体或面也会被选中。`Hide All Other Objects` 与 `Auto zoom` 两个特性可按需开关：

![图 46　Hide All Other Objects 与 Auto zoom](/images/posts/pics/fig46-hide-auto-zoom.png)

### 2.4 Selecting Triangles for a Face（选中某个面的三角形）

在对应 `Face` 下面选中 `Triangles` 行，就会选中该面上的三角形。**有错误的三角形不会被染色**——记住：用集肤深度网格操作拿到好解，并不要求做到完美：

![图 47　选中 Triangles 行：该面的三角形在 Modeler 里显示出来](/images/posts/pics/fig47-select-triangles.png)

### 2.5 Selecting Segments for a Face（选中某个面的线段）

选中与该 `Face` 关联的 `Segments`，Modeler 窗口里就会显示对应的线段：

![图 48　选中 Segments 行：显示该面的线段](/images/posts/pics/fig48-select-segments.png)

### 2.6 Viewing Triangles and Segments at the Same Time（同时看三角形与线段）

用 `Shift` + 单击或 `Ctrl` + 单击，可以同时选中三角形行与线段行——这是信息量最大的显示方式。**层化不完美的三角形不会被染色**：

![图 49　三角形与线段同时选中](/images/posts/pics/fig49-triangles-and-segments.png)

可以用 `View` 功能区上的 `Zoom`、`Pan`、`Rotate` 命令凑近看具体区域：

![图 50　View 功能区：Zoom in/out、Pan、Rotate、Center、Axis cursor、Orient、Fit All、Fit Selected、Clipping Planes](/images/posts/pics/fig50-view-ribbon.png)

### 2.7 Changing Settings in Response to Success Rates and Visualization（按成功率与观察结果改设置）

看清结果之后，就可以改 `Initial Mesh Settings` 与 `Skin Depth Refinement` 的取值，把成功率调到合适的水平。然后右键 Project Manager 里的 `Analysis`，点 `Generate Mesh` 更新网格：

![图 51　改完设置后再次 Generate Mesh，然后看新设置对整体成功率的影响](/images/posts/pics/fig51-generate-mesh-again.png)

再观察、再评估改过的设置对整体网格成功率的影响。

---

## 附录 A：界面术语对照

- `Skin Depth Seeding`：集肤深度加密（按集肤深度分层布种）
- `Assign Mesh Operation > On Selection > Skin Depth Based`：面级集肤深度细化
- `Assign Mesh Operation > Inside Selection > Length Based`：体内按长度细化
- `Skin Depth Based Refinement`：集肤深度细化对话框
- `Skin Depth`：集肤深度（**所有层加起来的总深度**）
- `Calculate Skin Depth`：按 μr、σ、频率自动算集肤深度
- `Number of Layers of Elements`：分层单元数，2～5 层
- `Surface Triangle Length`：表面三角形最大边长（默认取包围盒最大边长的 20%）
- `Number of Elements`：单元数控制区
- `Restrict the Number of Surface Elements`：限制表面单元数（默认不勾）
- `Maximum Number of Surface Elements`：表面单元数上限（勾上限制项才生效）
- `Initial Mesh Settings`：初始网格设置（`Mesh Method`、`Curved Surface Meshing`）
- `Curved Surface Meshing`：曲面网格（`Use Slider` / `Manual Settings`）
- `Generate Mesh`：只生成初始网格，不解算
- `View Mesh Feedback`：打开 `Model Analysis` 的网格反馈页
- `Mesh Error Description`：期望/实得三角形数与成功率统计
- `Layer`：层号，`Layer 1` 最靠近面
- `Hide All Other Objects` / `Auto zoom`：隐藏其它对象 / 自动缩放
- `Triangles` / `Segments`：面上的三角形 / 线段
- `Plot Mesh`：画网格图（`Field Overlays` 右键）
- `Clip Planes` / `Clip Plane`：剖切面窗口 / 命令
- `Add > Use Selection`：按所选面添加剖切面
- `Show Cap` / `Show Handle` / `Flip` / `Enabled`：剖切面显示与翻转选项
- `Slabs of tetrahedra`：四面体薄片（分层单元的近似描述）
- `Diagonal shifting`：对角线翻转（层化报告中算失败）
- `Solve Inside`：在导体内部求解（HFSS 必开）

## 附录 B：结果对照

- 多面体柱（粗网格）：成功率约 60%；细化后易到 80%、最高 95%
- 示例多面体柱：86% / 86%（按计数 / 按面积）
- 真圆柱（中等曲面网格）：55% / 49%
- 滑条右移两格后：81% / 76%
- 层化实例：95% 面积上各层一致，边缘较差
- 层厚实例：2 mm 长、法向依次 0.011 / 0.023 / 0.046 mm
- 伪模型对比：85K tets；`Tri length` 15→6 mm 时 63K→97K 单元，成功率 43%→97%
- 另一组网格反馈：期望 41648 / 实得 37292，90% / 89%
- 同一模型分层：`Layer 1` 98% / 98%，`Layer 4` 78% / 78%（`N Layers` 都是 4）
- `Skin Depth` 与面三角形边长比值建议：2.5～800，≥100 较好，>800 会碰到网格容差问题

## 附录 C：原文自身的不一致（已逐处标注）

1. **第一层厚度的公式**：原文写 $1/(2n-1) = 0.333,\ 0.143,\ 0.0667,\ 0.0322$。按 $2n-1$ 算，$n=3$ 应为 0.2、$n=4$ 应为 0.143，与所列四个值对不上；四个值实际对应 $\frac{1}{2^n-1}$（$n=2,3,4,5$），即层厚按 1:2:4:8 递增。本文按 $2^n-1$ 书写。
2. **`Calculate Skindepth` 的拼写**：同一处对话框在不同段落里写成 `Calculate Skin Depth` 与 `Calculate Skindepth` 两种形式。
3. **成功率表的重复**：同一张表（`Tri length` 15/10/8/6）在第 1 章（图 5）与第 2 章（图 30）各出现一次，数值完全相同，原文未说明是重复还是两次独立试验。
4. **`90% / 89%` 的截图重复**：同一张 `Mesh Error Description` 截图（41648/37292）在图 24、图 31、图 41 出现三次，而正文在三处描述的是不同阶段的工作，容易被误读成三组独立结果。
5. **层数示例不统一**：正文说层数可选 2/3/4/5，图 29 的说明却是「六层全画出来了」（`Here all six layers are shown.`），与 5 层上限不符。

## 附录 D：容易踩的坑

1. **对导电材料没勾 `Solve Inside`**：Skin Depth 细化对这个对象**完全无效**，你会以为设置没生效。
2. **把 `Skin Depth` 当成“每层厚度”**：它是**所有层的总和**；想要每层更薄，要么减层数、要么减总深度。
3. **集肤深度大于对象厚度**：填的值装不进模型尺寸，层会挤在一起甚至生成失败，填完一定要对照尺寸检查。
4. **在 `Restrict the Number of Surface Elements` 没勾时调上限**：`Maximum Number of Surface Elements` 改不动、也不影响结果，白忙一场。
5. **指望自适应把层化误差救回来**：本操作及其紧邻区域**不参与**自适应细化，层化失败就是失败。
6. **只信表面网格**：表面看着很整齐，内部可能已经对角线翻转（图 28）；要剖切或用 Mesh Feedback 看内部。
7. **把 100% 当目标**：追求满成功率往往换来巨大网格和漫长仿真，90% 上下通常已经够用。
8. **真圆柱沿用平面模型的经验**：曲面网格设置对真圆柱影响极大，滑条挪两格比改 `Skin Depth` 更有效。
9. **比值取得太小或太大**：小于 100 成功率不稳，大于 800 会碰到网格容差问题，先从 100 起步试。
10. **看 Mesh Feedback 时还开着网格图**：网格图会盖住黄色警告三角形，看不清问题在哪。

---

原文：*Getting Started with Maxwell: Skin Depth Seeding*, Release 2021 R2, ANSYS, Inc. © 1986–2021。本文为学习用途的中文整理，51 幅界面截图均取自原文，版权归 ANSYS, Inc. 所有。
