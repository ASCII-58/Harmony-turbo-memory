---
title: XEG_SpatialUpscaleCreateInfo-结构体-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-spatialupscalecreateinfo
generated: '2025-10-18 16:31:04'
---

## 概述

支持设备PhonePC/2in1TabletTV

此结构体描述创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的信息，当结构体中的信息变化时，需要创建新的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。

**起始版本：** 5.0.0(12)

**相关模块：** [XEngine](xengine-kit-xengine.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [VkExtent2D](https://registry.khronos.org/vulkan/specs/latest/man/html/VkExtent2D.html) [inputSize](xengine-kit-xeg-spatialupscalecreateinfo.md#a70490297b0e42e98d9de7d7e7cd397db) | 超分输入图像的尺寸，必须与超分输入图像的VkimageView的尺寸一致，否则会导致未定义问题，如超分失败、程序崩溃等。 |
| [VkRect2D](https://registry.khronos.org/vulkan/specs/latest/man/html/VkRect2D.html) [inputRegion](xengine-kit-xeg-spatialupscalecreateinfo.md#a477b5ce2a32972e807bf57f38298c01f) | 超分输入图像的采样区域，图像超分区域参数必须大于0且小于等于图像尺寸，否则会导致渲染失败或者渲染效果不合预期，此参数存在两个结构体：VkOffset2D offset和VkExtent2D extent。其中offset为图像区域的左上角点的x与y值，extent为图像区域的宽与高。 |
| [VkExtent2D](https://registry.khronos.org/vulkan/specs/latest/man/html/VkExtent2D.html) [outputSize](xengine-kit-xeg-spatialupscalecreateinfo.md#aaa718f537d99ac75488f07d08364aafa) | 超分输出图像的尺寸，必须与超分结果VkimageView的尺寸一致，否则会导致未定义问题，如超分失败、程序崩溃等。 |
| [VkRect2D](https://registry.khronos.org/vulkan/specs/latest/man/html/VkRect2D.html) [outputRegion](xengine-kit-xeg-spatialupscalecreateinfo.md#aa0540a4ed6859e3fbb53e7a3c6f281a6) | 超分输出图像的绘制区域，图像超分区域参数必须大于0且小于等于图像尺寸，否则会导致渲染失败或者渲染效果不合预期，此参数存在两个结构体：VkOffset2D offset和VkExtent2D extent。其中offset为图像区域的左上角点的x与y值，extent为图像区域的宽与高。 |
| [VkFormat](https://registry.khronos.org/vulkan/specs/latest/man/html/VkFormat.html) [format](xengine-kit-xeg-spatialupscalecreateinfo.md#a0f684584b692113c6e0f25be8110f8fe) | 超分输入图像的格式。 |
| float [sharpness](xengine-kit-xeg-spatialupscalecreateinfo.md#a8ea7b3aa1db9d40a3e74f419498767cc) | 超分的锐化参数，建议取值范围为[0, 1]，不同风格图像锐化值需要调整，否则会导致过度锐化现象，如出现大量噪点。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### format

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkFormat XEG_SpatialUpscaleCreateInfo::format
```

**描述**

超分输入图像的格式。

### inputRegion

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkRect2D XEG_SpatialUpscaleCreateInfo::inputRegion
```

**描述**

超分输入图像的采样区域，图像超分区域参数必须大于0且小于等于图像尺寸，否则会导致渲染失败或者渲染效果不合预期，此参数存在两个结构体：VkOffset2D offset和VkExtent2D extent。其中offset为图像区域的左上角点的x与y值，extent为图像区域的宽与高。

### inputSize

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkExtent2D XEG_SpatialUpscaleCreateInfo::inputSize
```

**描述**

超分输入图像的尺寸，必须与超分输入图像的VkimageView的尺寸一致，否则会导致未定义问题，如超分失败、程序崩溃等。

### outputRegion

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkRect2D XEG_SpatialUpscaleCreateInfo::outputRegion
```

**描述**

超分输出图像的绘制区域，图像超分区域参数必须大于0且小于等于图像尺寸，否则会导致渲染失败或者渲染效果不合预期，此参数存在两个结构体：VkOffset2D offset和VkExtent2D extent。其中offset为图像区域的左上角点的x与y值，extent为图像区域的宽与高。

### outputSize

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VkExtent2D XEG_SpatialUpscaleCreateInfo::outputSize
```

**描述**

超分输出图像的尺寸，必须与超分结果VkimageView的尺寸一致，否则会导致未定义问题，如超分失败、程序崩溃等。

### sharpness

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. float XEG_SpatialUpscaleCreateInfo::sharpness
```

**描述**

超分的锐化参数，建议取值范围为[0, 1]，不同风格图像锐化值需要调整，否则会导致过度锐化现象，如出现大量噪点。
