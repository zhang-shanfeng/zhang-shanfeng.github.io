---
title: 'Maxwell 求解类型对话框翻译'
date: '2026-12-07T23:52:17+08:00'
draft: false
lastmod: '2026-12-07T23:52:17+08:00'

categories: ["Maxwell"]
tags: []

cover: "/images/posts/IMG_0408.JPEG"

showtoc: true
comments: true
math: false
---

`Ansys Electronics Desktop 2021 R2` 软件 Maxwell 求解类型对话框翻译。

<!--more-->

![Maxwell 求解类型对话框翻译](/images/posts/maxwell_solutioni_type.png)

## 对话框完整翻译

**Solution Type: Solenoid – Solenoid**
求解类型：螺线管-螺线管

**Geometry Mode:** 几何模式
- Cartesian, XY：笛卡尔坐标系（XY平面，平面平行场）
- Cylindrical about Z：Z轴柱坐标系（轴对称，RZ模型，螺线管最常用）

**Magnetic 磁场求解类型**
- Magnetostatic：静磁场（静磁，直流稳态磁场，无涡流）
- Eddy Current：涡流场（时谐/交流涡流，频域）
- Transient：瞬态磁场（时域瞬态电磁）

**Electric 电场求解类型**
- Electrostatic：静电场
- AC Conduction：交流传导场
- DC Conduction：直流传导场

**OK：确定 Cancel：取消**

> 补充说明：
> `Cylindrical about Z` = 绕Z轴轴对称，做线圈、螺线管仿真时这个选项最常用；
> `Magnetostatic（静磁）` 适合恒定直流线圈磁场计算，就是图里当前选中项。
