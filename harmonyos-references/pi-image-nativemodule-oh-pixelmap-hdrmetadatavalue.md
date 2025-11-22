---
title: OH_Pixelmap_HdrMetadataValue-结构体-C API-Image Kit（图片处理服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pi-image-nativemodule-oh-pixelmap-hdrmetadatavalue
generated: '2025-10-18 13:16:37'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

Pixelmap使用的HDR元数据值，和OH_Pixelmap_HdrMetadataKey关键字相对应。用于[OH_PixelmapNative_SetMetadata](capi-pixelmap-native-h.md#oh_pixelmapnative_setmetadata)及[OH_PixelmapNative_GetMetadata](capi-pixelmap-native-h.md#oh_pixelmapnative_getmetadata)，有相应[OH_Pixelmap_HdrMetadataKey](capi-pixelmap-native-h.md#oh_pixelmap_hdrmetadatakey)关键字作为入参时，设置或获取到本结构体中相对应的元数据类型的值。

**起始版本：** 12

**相关模块：** [Image_NativeModule](capi-image-nativemodule.md)

**所在头文件：** [pixelmap_native.h](capi-pixelmap-native-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_Pixelmap_HdrMetadataType](capi-pixelmap-native-h.md#oh_pixelmap_hdrmetadatatype) type | HDR_METADATA_TYPE关键字对应的具体值。 |
| [OH_Pixelmap_HdrStaticMetadata](i-image-nativemodule-oh-pixelmap-hdrstaticmetadata.md) staticMetadata | HDR_STATIC_METADATA关键字对应的具体值。 |
| [OH_Pixelmap_HdrDynamicMetadata](-image-nativemodule-oh-pixelmap-hdrdynamicmetadata.md) dynamicMetadata | HDR_DYNAMIC_METADATA关键字对应的具体值。 |
| [OH_Pixelmap_HdrGainmapMetadata](-image-nativemodule-oh-pixelmap-hdrgainmapmetadata.md) gainmapMetadata | HDR_GAINMAP_METADATA关键字对应的具体值。 |
