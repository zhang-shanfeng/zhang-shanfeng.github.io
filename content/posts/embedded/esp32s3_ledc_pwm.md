---
title: 'ESP32S3 LEDC PWM 实验代码分享'
date: '2026-12-04T14:14:35+08:00'
draft: false
lastmod: '2026-12-04T14:14:35+08:00'

categories: ['electronics']
tags: ["ESP32", "PWM"]

cover: "/images/posts/ledc_pwm_lvgl.jpg"

showtoc: true
comments: true

keywords: ["ESP32", "PWM"]
---

分享一个经过自己测试的 ESP32S3 的 LEDC PWM 实验代码。

<!--more-->

下面是自己写的初始化配置以及封装好的占空比设置函数：

```c
// file: ledc_pwm.c
#include "ledc_pwm.h"

#include "driver/ledc.h"

void ledc_pwm_init(void)
{
    /* 1. 配置 LEDC 定时器 */
    ledc_timer_config_t ledc_timer_cfg = {
        .speed_mode = LEDC_LOW_SPEED_MODE,     // ESP32-S3 必须用低速模式
        .timer_num = LEDC_TIMER_0,             // 选用定时器0
        .duty_resolution = LEDC_TIMER_12_BIT,  // 占空比分辨率12位 (0~4095)
        .freq_hz = 10000,                      // PWM 频率 10 kHz
        .clk_cfg = LEDC_AUTO_CLK,              // 自动选择时钟源（推荐）
        .deconfigure = false,                  // 正常配置，非反初始化
    };
    ledc_timer_config(&ledc_timer_cfg);

    /* 2. 通道配置 */
    ledc_channel_config_t ledc_channel = {
        .gpio_num = LED_PWM_PIN,                       // 输出引脚
        .speed_mode = LEDC_LOW_SPEED_MODE,             // ESP32-S3 仅支持低速模式
        .channel = LEDC_CHANNEL_0,                     // 选用通道 0
        .timer_sel = LEDC_TIMER_0,                     // 绑定之前配置的定时器 0
        .duty = 0,                                     // 初始占空比（0 表示最暗/灭）
        .hpoint = 0,                                   // 默认 0 即可
        .sleep_mode = LEDC_SLEEP_MODE_NO_ALIVE_NO_PD,  // 休眠行为，默认即可
        .flags =
            {
                .output_invert = 0,  // 不反相输出
            },
    };

    ledc_channel_config(&ledc_channel);
}

void ledc_pwm_set_duty(uint32_t duty)
{
    ledc_set_duty(LEDC_LOW_SPEED_MODE, LEDC_CHANNEL_0, duty);
    ledc_update_duty(LEDC_LOW_SPEED_MODE, LEDC_CHANNEL_0);
}
```

头文件：

```c
// file: ledc_pwm.h
#pragma once

#include <stdint.h>
#define LED_PWM_PIN 1

void ledc_pwm_init(void);
void ledc_pwm_set_duty(uint32_t duty);
```

lvgl ui代码：

```c
#include "page_pwm.h"

#include "color.h"
#include "ledc_pwm.h"

static void slider_event_cb(lv_event_t *e)
{
    lv_obj_t *slider = lv_event_get_target(e);
    int percent = lv_slider_get_value(slider);
    lv_obj_t *slider_label = lv_obj_get_child_by_type(slider, 0, &lv_label_class);
    // 换算并设置LEDC占空比
    uint32_t duty = (4095 * percent) / 100;
    ledc_pwm_set_duty(duty);
    lv_label_set_text_fmt(slider_label, "%d", percent);
}

void build_page_pwm(lv_obj_t *page, lv_group_t *group)
{
    lv_obj_set_style_bg_color(page, lv_color_hex(BODY_BG_COLOR), 0);
    lv_obj_set_style_bg_opa(page, LV_OPA_COVER, 0);

    lv_obj_t *cont = lv_obj_create(page);
    lv_obj_remove_style_all(cont);
    lv_obj_set_style_bg_opa(cont, LV_OPA_0, 0);
    lv_obj_set_size(cont, lv_pct(100), lv_pct(100));
    lv_obj_set_style_pad_ver(cont, 8, LV_STATE_DEFAULT);
    lv_obj_set_style_pad_hor(cont, 8, LV_STATE_DEFAULT);
    lv_obj_set_flex_flow(cont, LV_FLEX_COLUMN);
    lv_obj_set_flex_align(cont, LV_FLEX_ALIGN_START, LV_FLEX_ALIGN_CENTER, LV_FLEX_ALIGN_CENTER);

    lv_obj_t *slider = lv_slider_create(cont);
    lv_obj_set_size(slider, lv_pct(90), 20);
    lv_slider_set_range(slider, 0, 100);
    lv_slider_set_value(slider, 50, LV_ANIM_OFF);  // 初始50%
    lv_obj_add_event_cb(slider, slider_event_cb, LV_EVENT_VALUE_CHANGED, NULL);

    lv_obj_t *slider_label = lv_label_create(slider);

    lv_obj_set_style_text_color(slider_label, lv_color_white(), 0);
    lv_obj_set_align(slider_label, LV_ALIGN_CENTER);
    lv_label_set_text_fmt(slider_label, "%ld", lv_slider_get_value(slider));

    /* 将控件加入组 */
    lv_group_add_obj(group, slider);
}
```

![ledc_pwm_lvgl](/images/posts/ledc_pwm_lvgl.jpg)
