---
title: XEG_TemporalUpscaleDescription-结构体-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-temporalupscaledescription
generated: '2025-10-18 16:32:41'
---

## 概述

支持设备PhonePC/2in1TabletTV

此结构体描述下发时域AI超分渲染命令时的输入信息。

**起始版本：** 5.0.0(12)

**相关模块：** [XEngine](xengine-kit-xengine.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [VkImageView](https://registry.khronos.org/vulkan/specs/latest/man/html/VkImageView.html) [inputImage](xengine-kit-xeg-temporalupscaledescription.md#a1757bfc7b0a9569c7f88f3da7a841daa) | 输入图像。 |
| [VkImageView](https://registry.khronos.org/vulkan/specs/latest/man/html/VkImageView.html) [depthImage](xengine-kit-xeg-temporalupscaledescription.md#a9834da40a0a6b65f8f27557d4318b491) | 深度图像。 |
| [VkImageView](https://registry.khronos.org/vulkan/specs/latest/man/html/VkImageView.html) [motionVectorImage](xengine-kit-xeg-temporalupscaledescription.md#a8f616414170aa478c2f18fd5a36dbf2f) | 运动矢量图像。运动矢量的计算方式为当前渲染像素的NDC坐标的XY值减去上一帧的NDC坐标的XY值。图像格式需要是VK_FORMAT_R16G16_SFLOAT或更高精度。 |
| [VkImageView](https://registry.khronos.org/vulkan/specs/latest/man/html/VkImageView.html) [dynamicMaskImage](xengine-kit-xeg-temporalupscaledescription.md#a07d6d8ddeb26e97424624968b17efa77) | 物体的动态遮罩图像，格式需要是VK_FORMAT_R8_UNORM或其兼容格式。R通道的合法值为0.0，0.2或1.0，其中0.0表示静态物体，0.2表示运动物体如人物，1.0表示特效或半透明物体。 |
| [VkImageView](https://registry.khronos.org/vulkan/specs/latest/man/html/VkImageView.html) [outputImage](xengine-kit-xeg-temporalupscaledescription.md#a9ac11c403306d61ee8bd65e5befba5ea) | 输出图像。 |
| float [jitterX](xengine-kit-xeg-temporalupscaledescription.md#a2f6e66ece349efc7400727fd67b2e63d) | 相机在X方向上的抖动。 |
| float [jitterY](xengine-kit-xeg-temporalupscaledescription.md#a69b1550d794aef8107519d801df38b63) | 相机在Y方向上的抖动。 |
| bool [resetHistory](xengine-kit-xeg-temporalupscaledescription.md#a1e680537165de659c61f3e6428e09820) | 是否重置历史帧数据，true表示重置，false表示不重置。在历史帧未使用超分，当前帧开始使用超分的情况下建议设置为true。 |
| float [steadyLevel](xengine-kit-xeg-temporalupscaledescription.md#aa8f75b3f51e924e0ddd0157846771e3b) | 画面偏向当前帧（鬼影少但可能存在闪烁）还是历史帧（鬼影多但是更稳定）的平衡程度。取值范围为[0.0, 1.0]，值越大越偏向历史帧。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### depthImage

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkImageView XEG_TemporalUpscaleDescription::depthImage
```

**描述**

深度图像。

### dynamicMaskImage

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkImageView XEG_TemporalUpscaleDescription::dynamicMaskImage
```

**描述**

物体的动态遮罩图像，格式需要是VK_FORMAT_R8_UNORM或其兼容格式。R通道的合法值为0.0，0.2或1.0，其中0.0表示静态物体，0.2表示运动物体如人物，1.0表示特效或半透明物体。

### inputImage

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkImageView XEG_TemporalUpscaleDescription::inputImage
```

**描述**

输入图像。

### jitterX

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. float XEG_TemporalUpscaleDescription::jitterX
```

**描述**

相机在X方向上的抖动。

### jitterY

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. float XEG_TemporalUpscaleDescription::jitterY
```

**描述**

相机在Y方向上的抖动。

### motionVectorImage

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkImageView XEG_TemporalUpscaleDescription::motionVectorImage
```

**描述**

运动矢量图像。运动矢量的计算方式为当前渲染像素的NDC坐标的XY值减去上一帧的NDC坐标的XY值。图像格式需要是VK_FORMAT_R16G16_SFLOAT或更高精度。

### outputImage

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkImageView XEG_TemporalUpscaleDescription::outputImage
```

**描述**

输出图像。

### resetHistory

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. bool XEG_TemporalUpscaleDescription::resetHistory
```

**描述**

是否重置历史帧数据，true表示重置，false表示不重置。在历史帧未使用超分，当前帧开始使用超分的情况下建议设置为true。

### steadyLevel

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. float XEG_TemporalUpscaleDescription::steadyLevel
```

**描述**

画面偏向当前帧（鬼影少但可能存在闪烁）还是历史帧（鬼影多但是更稳定）的平衡程度。取值范围为[0.0, 1.0]，值越大越偏向历史帧。
