---
title: drawing_color.h-头文件-C API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-color-h
generated: '2025-10-18 14:33:22'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

文件中定义了与颜色相关的功能函数。

**引用文件：** <native_drawing/drawing_color.h>

**库：** libnative_drawing.so

**起始版本：** 8

**相关模块：** [Drawing](capi-drawing.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [uint32_t OH_Drawing_ColorSetArgb(uint32_t alpha, uint32_t red, uint32_t green, uint32_t blue)](capi-drawing-color-h.md#oh_drawing_colorsetargb) | 用于将4个变量（分别描述透明度、红色、绿色和蓝色）转化为一个描述颜色的32位（ARGB）变量。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_Drawing_ColorSetArgb()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t OH_Drawing_ColorSetArgb(uint32_t alpha, uint32_t red, uint32_t green, uint32_t blue)
```

**描述**

用于将4个变量（分别描述透明度、红色、绿色和蓝色）转化为一个描述颜色的32位（ARGB）变量。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| uint32_t alpha | 描述透明度的变量, 变量范围是0x00~0xFF。 |
| uint32_t red | 描述红色的变量, 变量范围是0x00~0xFF。 |
| uint32_t green | 描述绿色的变量, 变量范围是0x00~0xFF。 |
| uint32_t blue | 描述蓝色的变量, 变量范围是0x00~0xFF。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| uint32_t | 函数返回一个描述颜色的32位（ARGB）变量。 |
