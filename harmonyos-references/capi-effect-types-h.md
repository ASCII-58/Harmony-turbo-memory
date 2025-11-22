---
title: effect_types.h-头文件-C API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-effect-types-h
generated: '2025-10-18 14:54:26'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

声明滤镜效果的数据类型。

**引用文件：** <native_effect/effect_types.h>

**库：** libnative_effect.so

**系统能力：** SystemCapability.Multimedia.Image.Core

**起始版本：** 12

**相关模块：** [effectKit](capi-effectkit.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_Filter_ColorMatrix](capi-effectkit-oh-filter-colormatrix.md) | - | 定义一个用来创建滤镜效果的矩阵。 |
| [OH_Filter](capi-effectkit-oh-filter.md) | OH_Filter | 滤镜结构体，用来生成滤镜位图。 |
| [OH_PixelmapNative](capi-drawing-oh-pixelmapnative.md) | OH_PixelmapNative | 定义一个位图。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [EffectErrorCode](capi-effect-types-h.md#effecterrorcode) | EffectErrorCode | 定义滤镜效果的状态码。 |
| [EffectTileMode](capi-effect-types-h.md#effecttilemode) | EffectTileMode | 定义着色器效果平铺模式的枚举。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### EffectErrorCode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum EffectErrorCode
```

**描述**

定义滤镜效果的状态码。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| EFFECT_SUCCESS = 0 | 成功。 |
| EFFECT_BAD_PARAMETER = 401 | 无效的参数。 |
| EFFECT_UNSUPPORTED_OPERATION = 7600201 | 不支持的操作。 |
| EFFECT_UNKNOWN_ERROR = 7600901 | 未知错误。 |

### EffectTileMode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum EffectTileMode
```

**描述**

定义着色器效果平铺模式的枚举。

**起始版本：** 14

| 枚举项 | 描述 |
| --- | --- |
| CLAMP = 0 | 如果着色器效果超出其原始边界，剩余区域使用着色器的边缘颜色填充。 |
| REPEAT | 在水平和垂直方向上重复着色器效果。 |
| MIRROR | 在水平和垂直方向上重复着色器效果，交替镜像图像，以便相邻图像始终接合。 |
| DECAL | 仅在其原始边界内渲染着色器效果。 |
