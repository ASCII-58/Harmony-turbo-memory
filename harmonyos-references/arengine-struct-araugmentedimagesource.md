---
title: AREngine_ARAugmentedImageSource-结构体-头文件和结构体-C API-AR Engine（AR引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arengine-struct-araugmentedimagesource
generated: '2025-10-18 14:00:58'
---

## 概述

支持设备PhoneTablet

图像数据。

**起始版本：** 5.1.0(18)

**相关模块：** [AR Engine](arengine-capi-arengine.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| const char \*[imageName](arengine-struct-araugmentedimagesource.md#a8fd160424c15bc17d2860f26b1f67d3f) | 图像名，不允许为空，255个字符以内，超过255个的字符将会被丢弃。 |
| const uint8_t \*[imageData](arengine-struct-araugmentedimagesource.md#a60bbc989bbfdd3ea9f45d9eafe7e8e35) | 灰度图像元素数组地址。 |
| int32_t [pixelWidth](arengine-struct-araugmentedimagesource.md#section144101439164014) | 图像像素宽度。 |
| int32_t [pixelHeight](arengine-struct-araugmentedimagesource.md#section1841210401406) | 图像像素高度。 |
| int32_t [stride](arengine-struct-araugmentedimagesource.md#section116614412407) | 图像步幅。 |
| float [realWidthInMeters](arengine-struct-araugmentedimagesource.md#section556412567413) | 图像中对象的实际物理宽度。无限制，默认值为A4纸张尺寸。 |

## 结构体成员变量说明

支持设备PhoneTablet

### imageName

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. const char* AREngine_ARAugmentedImageSource::imageName
```

**描述**

图像名，不允许为空，255个字符以内，超过255个的字符将会被丢弃。

### imageData

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. const uint8_t* AREngine_ARAugmentedImageSource::imageData
```

**描述**

灰度图像元素数组地址。

### pixelWidth

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARAugmentedImageSource::pixelWidth
```

**描述**

图像像素宽度。

### pixelHeight

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARAugmentedImageSource::pixelHeight
```

**描述**

图像像素高度。

### stride

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARAugmentedImageSource::stride
```

**描述**

图像步幅。

### realWidthInMeters

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float AREngine_ARAugmentedImageSource::realWidthInMeters
```

**描述**

图像中对象的实际物理宽度。无限制，默认值为A4纸张尺寸。
