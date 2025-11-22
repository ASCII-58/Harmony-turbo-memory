---
title: XEG_AdaptiveVRSCreateInfo-结构体-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-adaptivevrscreateinfo
generated: '2025-10-18 16:29:27'
---

## 概述

支持设备PhonePC/2in1TabletTV

此结构体描述创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的参数信息，当结构体中的信息变化时，需要创建新的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。

**起始版本：** 5.0.0(12)

**相关模块：** [XEngine](xengine-kit-xengine.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [VkExtent2D](https://registry.khronos.org/vulkan/specs/latest/man/html/VkExtent2D.html) [inputSize](xengine-kit-xeg-adaptivevrscreateinfo.md#a756640a2683460490154f34c0b4f4a93) | 上一帧渲染管线最终渲染的图像尺寸。 |
| [VkRect2D](https://registry.khronos.org/vulkan/specs/latest/man/html/VkRect2D.html) [inputRegion](xengine-kit-xeg-adaptivevrscreateinfo.md#a41dd084a3a1ed0dd50cd190b79aebeab) | 上一帧渲染管线最终渲染的图像区域。此参数存在两个结构体：VkOffset2D offset和VkExtent2D extent。其中offset为渲染图像区域的左上角点的x与y值，extent为渲染图像区域的宽与高。 |
| int32_t [adaptiveTileSize](xengine-kit-xeg-adaptivevrscreateinfo.md#a57f4098902a22e7a4ec977fe15cc62b4) | 自适应VRS的渲染的分片大小，分片大的情况下性能会更好，但是画质会劣化。当前XEngine Adaptive VRS支持16和8两种规格。 |
| float [errorSensitivity](xengine-kit-xeg-adaptivevrscreateinfo.md#aaefc5489d2a2272c6fae17f4a889e578) | 控制最终生成着色率纹理结果的阈值。该值越大，平均着色率越小，即性能更好但画质会劣化。取值范围为[0, 1]。 |
| bool [flip](xengine-kit-xeg-adaptivevrscreateinfo.md#a21a5d3ede43b80aa8210b31a6591553d) | 是否执行图像上下翻转。true表示进行图像上下翻转，false表示不进行图像上下翻转。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### adaptiveTileSize

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t XEG_AdaptiveVRSCreateInfo::adaptiveTileSize
```

**描述**

自适应VRS的渲染的分片大小，分片大的情况下性能会更好，但是画质会劣化。当前XEngine Adaptive VRS支持16和8两种规格。

### errorSensitivity

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. float XEG_AdaptiveVRSCreateInfo::errorSensitivity
```

**描述**

控制最终生成着色率纹理结果的阈值。该值越大，平均着色率越小，即性能更好但画质会劣化。取值范围为[0, 1]。

### flip

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. bool XEG_AdaptiveVRSCreateInfo::flip
```

**描述**

是否执行图像上下翻转。true表示进行图像上下翻转，false表示不进行图像上下翻转。

### inputRegion

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkRect2D XEG_AdaptiveVRSCreateInfo::inputRegion
```

**描述**

上一帧渲染管线最终渲染的图像区域。此参数存在两个结构体：VkOffset2D offset和VkExtent2D extent。其中offset为渲染图像区域的左上角点的x与y值，extent为渲染图像区域的宽与高。

### inputSize

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkExtent2D XEG_AdaptiveVRSCreateInfo::inputSize
```

**描述**

上一帧渲染管线最终渲染的图像尺寸。
