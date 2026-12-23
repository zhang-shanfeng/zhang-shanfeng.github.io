---
title: 'ADC 按键电路分享'
date: '2026-12-04T14:08:27+08:00'
draft: false
categories: ['嵌入式']
tags: ["ADC按键"]
cover: "/images/posts/adc_button.png"
showtoc: true
comments: true
math: true
---

分享一个ADC按键电路。

<!--more-->

![adc_button](/images/posts/adc_button.png)

这是一个典型的**电阻分压键盘（Resistor Ladder）**：上拉电阻 \(R_{117}=10\text{k}\Omega\) 接 3.3V，按下按键后与下接电阻分压。

ESP32-S3 的 ADC 默认为 **12位（0~4095）**，衰减设为默认的 12dB（`ADC_11db` / `ADC_ATTEN_DB_12`），满量程按 3.3V 估算：
\[
\text{ADC理论值} \approx \frac{V_{\text{out}}}{3.3\text{V}} \times 4095 = \frac{R_{\text{下}}}{10\text{k}\Omega + R_{\text{下}}} \times 4095
\]

### 📊 各按键对应的 ADC 理论值

| 按键 | 串联电阻 | 分压电压 (图注) | 理论 ADC 值 (0~4095) |
| :--- | :--- | :--- | :--- |
| **无按键** | 断开 | 3.300V | **4095**（约满量程） |
| **SW8** | 2.2kΩ | 0.595V | **738** |
| **SW9** | 3.3kΩ | 0.819V | **1016** |
| **SW10** | 4.7kΩ | 1.055V | **1309** |
| **SW11** | 6.8kΩ | 1.336V | **1657 ~ 1658** |
| **SW12** | 10kΩ | 1.650V | **2048** |
| **SW13** | 15kΩ | 1.980V | **2457** |
| **SW14** | 22kΩ | 2.269V | **2815** |
| **SW15** | 33kΩ | 2.533V | **3143** |

> 相邻按键之间的 ADC 差值大约在 270~350 左右，间隔比较均匀。

### ⚠️ ESP32-S3 实际使用注意点

1. **实际值会有偏差，必须实测标定**
   ESP32-S3 的 ADC 存在非线性、零点偏移和参考电压误差，且电阻有公差。实际用 `analogRead()` 读出来的值可能整体偏高或偏低几十到一两百。建议先烧录一个简单读取程序：
   ```cpp
   #include <Arduino.h>
   void setup() { Serial.begin(115200); }
   void loop() {
       Serial.println(analogRead(MCU_IO_PIN));
       delay(200);
   }
   ```
   依次按下每个键记录实际稳定值。

2. **引脚必须用 ADC1**
   ESP32-S3 的 ADC2（GPIO11~20）在开启 Wi-Fi 时会受影响甚至不可用。请确认原理图中的 `MCU_IO` 接在 **ADC1（GPIO1~GPIO10）** 上。

3. **空载 3.3V 在临界值**
   `analogRead()` 在 12dB 衰减下，超过约 3.1V~3.3V 会接近 4095 饱和，空载读 4095 是正常的。SW15 的 2.533V 还在安全线性区附近，问题不大。

### 🧩 给 AceButton `LadderButtonConfig` 配阈值

AceButton 的 LadderButtonConfig 的 LEVELS 数组并不是传“分界阈值/中点”，而是传每个状态对应的“预期 ADC 值”，库内部是找最接近的值（最近邻匹配）来决定 virtualPin 的。

按理论值取中点的参考数组（升序）：
```cpp
static const uint16_t LEVELS[] = {
    669,  // virtualPin 0: SW8  (2.2K)
    936,  // virtualPin 1: SW9  (3.3K)
    1215, // virtualPin 2: SW10 (4.7K)
    1568, // virtualPin 3: SW11 (6.8K)
    1935, // virtualPin 4: SW12 (10K)
    2335, // virtualPin 5: SW13 (15K)
    2676, // virtualPin 6: SW14 (22K)
    3030, // virtualPin 7: SW15 (33K)
    4095  // virtualPin 8: 空闲状态（无按键）
};
```
> 这个数组**只能作为初始参考**，实际请按你板子测出来的 ADC 值重新算中点再填入。否则电阻公差或 ESP32 ADC 偏移可能导致误触发或串键。
