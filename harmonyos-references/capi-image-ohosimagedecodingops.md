---
title: OhosImageDecodingOps-结构体-C API-Image Kit（图片处理服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-image-ohosimagedecodingops
generated: '2025-10-18 13:20:04'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义图像源解码选项。此选项给[OH_ImageSource_CreatePixelMap](capi-image-source-mdk-h.md#oh_imagesource_createpixelmap)和[OH_ImageSource_CreatePixelMapList](capi-image-source-mdk-h.md#oh_imagesource_createpixelmaplist)接口使用。

**起始版本：** 10

**相关模块：** [Image](capi-image.md)

**所在头文件：** [image_source_mdk.h](capi-image-source-mdk-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| int8_t editable | 定义输出的像素位图是否可编辑。 |
| int32_t pixelFormat | 定义输出的像素格式。 |
| int32_t fitDensity | 定义解码目标的像素密度。 |
| uint32_t index | 定义ImageSource解码序号。 |
| uint32_t sampleSize | 定义解码样本大小选项。 |
| uint32_t rotate | 定义解码旋转选项。 |
| struct [OhosImageSize](capi-image-ohosimagesize.md) size | 定义解码目标像素宽高的大小。 |
| struct [OhosImageRegion](capi-image-ohosimageregion.md) region | 定义ImageSource解码的像素范围。 |
