---
title: OH_AVDataSource-结构体-C API-AVCodec Kit（音视频编解码服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_o_h___a_v_data_source
generated: '2025-10-18 12:50:48'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

用户自定义数据源。

**系统能力：** SystemCapability.Multimedia.Media.CodecBase

**起始版本：** 12

**相关模块：**[CodecBase](_codec_base.md)

**所在头文件：**[native_avcodec_base.h](native__avcodec__base_8h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| int64_t [size](_o_h___a_v_data_source.md#size) | 数据源的总大小。 |
| [OH_AVDataSourceReadAt](_codec_base.md#oh_avdatasourcereadat) [readAt](_o_h___a_v_data_source.md#readat) | 数据源的数据回调。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### readAt

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. OH_AVDataSourceReadAt OH_AVDataSource::readAt
```

**描述**

数据源的数据回调。

**系统能力：** SystemCapability.Multimedia.Media.CodecBase

**起始版本：** 12

### size

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t OH_AVDataSource::size
```

**描述**

数据源的总大小。

**系统能力：** SystemCapability.Multimedia.Media.CodecBase

**起始版本：** 12
