---
title: OhosImageReceiverInfo-结构体-C API-Image Kit（图片处理服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-image-ohosimagereceiverinfo
generated: '2025-10-18 13:19:31'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义ImageReceiver的相关信息。

**起始版本：** 10

**相关模块：** [Image](capi-image.md)

**所在头文件：** [image_receiver_mdk.h](capi-image-receiver-mdk-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| int32_t width | 消费端接收图片时的默认图像宽度，用pixels表示。 |
| int32_t height | 消费端接收图片时的默认图像高度，用pixels表示。 |
| int32_t format | 通过接收器创建图像格式OHOS_IMAGE_FORMAT_JPEG。 |
| int32_t capacity | 图片缓存数量的最大值。该参数仅作为期望值，实际capacity由设备硬件决定。 |
