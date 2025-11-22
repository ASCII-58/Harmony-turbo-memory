---
title: XEG_AdaptiveVRSDescription-结构体-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-adaptivevrsdescription
generated: '2025-10-18 16:29:59'
---

## 概述

支持设备PhonePC/2in1TabletTV

此结构体描述下发绘制着色率纹理命令需要的参数信息，每一帧都需要进行更新。

**起始版本：** 5.0.0(12)

**相关模块：** [XEngine](xengine-kit-xengine.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| float \* [reprojectionMatrix](xengine-kit-xeg-adaptivevrsdescription.md#a537725ba4bb2248834c1cd29bde217b2) | 参数可选，参数非空时画质更优。此参数为重投影矩阵的指针，计算公式为：（上一帧投影矩阵\*上一帧的观察矩阵）\*（（当前帧的投影矩阵\*当前帧的观察矩阵）的逆矩阵），矩阵必须是4\*4列主序的矩阵。 |
| [VkImageView](https://registry.khronos.org/vulkan/specs/latest/man/html/VkImageView.html) [inputColorImage](xengine-kit-xeg-adaptivevrsdescription.md#ad41c5d856a665d159b4db9f35d97203a) | 上一帧渲染管线最终渲染结果颜色附件的VkImageView。 |
| [VkImageView](https://registry.khronos.org/vulkan/specs/latest/man/html/VkImageView.html) [inputDepthImage](xengine-kit-xeg-adaptivevrsdescription.md#a3268bd48401224f11b6b92fc7852f6ba) | 当前帧渲染管线深度附件的VkImageView。 |
| [VkImageView](https://registry.khronos.org/vulkan/specs/latest/man/html/VkImageView.html) [outputShadingRateImage](xengine-kit-xeg-adaptivevrsdescription.md#a14d0ab14eba286ac621ffff024362910) | 准备生成着色率图信息的VkImageView，此VkImageView需要用户创建并输入。 |

说明

对创建VkImageView的VkImage对象有以下约束：

imageType = VK_IMAGE_TYPE_2D, extent.depth = 1, mipLevels = 1, arrayLayers = 1。

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### inputColorImage

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkImageView XEG_AdaptiveVRSDescription::inputColorImage
```

**描述**

上一帧渲染管线最终渲染结果颜色附件的VkImageView。

### inputDepthImage

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkImageView XEG_AdaptiveVRSDescription::inputDepthImage
```

**描述**

当前帧渲染管线深度附件的VkImageView。

### outputShadingRateImage

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkImageView XEG_AdaptiveVRSDescription::outputShadingRateImage
```

**描述**

准备生成着色率图信息的VkImageView，此VkImageView需要用户创建并输入。

### reprojectionMatrix

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. float* XEG_AdaptiveVRSDescription::reprojectionMatrix
```

**描述**

参数可选，参数非空时画质更优。此参数为重投影矩阵的指针，计算公式为：（上一帧投影矩阵\*上一帧的观察矩阵）\*（（当前帧的投影矩阵\*当前帧的观察矩阵）的逆矩阵），矩阵必须是4\*4列主序的矩阵。
