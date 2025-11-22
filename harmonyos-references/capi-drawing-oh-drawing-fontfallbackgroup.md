---
title: OH_Drawing_FontFallbackGroup-结构体-C API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-oh-drawing-fontfallbackgroup
generated: '2025-10-18 15:08:25'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

备用字体集信息结构体。

**起始版本：** 12

**相关模块：** [Drawing](capi-drawing.md)

**所在头文件：** [drawing_text_typography.h](capi-drawing-text-typography-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char\* groupName | 备用字体集所对应的字体集名称，如果值为空，表示可以使用备用字体集列表集所有的字体。 |
| size_t fallbackInfoSize | 备用字体集数量。 |
| [OH_Drawing_FontFallbackInfo](capi-drawing-oh-drawing-fontfallbackinfo.md)\* fallbackInfoSet | 备用字体字体集列表。 |
