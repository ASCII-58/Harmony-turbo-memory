---
title: Image_Region-结构体-C API-Image Kit（图片处理服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-image-nativemodule-image-region
generated: '2025-10-18 13:17:04'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

待解码的图像源区域结构体。

**起始版本：** 12

**相关模块：** [Image_NativeModule](capi-image-nativemodule.md)

**所在头文件：** [image_common.h](capi-image-common-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| uint32_t x | 区域横坐标，不能大于原图的宽度。 |
| uint32_t y | 区域纵坐标，不能大于原图的高度。 |
| uint32_t width | 输出图片的宽，单位：像素。 |
| uint32_t height | 输出图片的高，单位：像素。 |
