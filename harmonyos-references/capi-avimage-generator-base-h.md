---
title: avimage_generator_base.h-头文件-C API-Media Kit（媒体服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-avimage-generator-base-h
generated: '2025-10-18 13:25:56'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义AVImageGenerator的枚举。

**引用文件：** <multimedia/player_framework/avimage_generator_base.h>

**库：** libavimage_generator.so

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 18

**相关模块：** [AVImageGenerator](capi-avimagegenerator.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_AVImageGenerator_QueryOptions](capi-avimage-generator-base-h.md#oh_avimagegenerator_queryoptions) | OH_AVImageGenerator_QueryOptions | 指定时间点与视频帧对应关系的枚举类型。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### OH_AVImageGenerator_QueryOptions

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum OH_AVImageGenerator_QueryOptions
```

**描述**

指定时间点与视频帧对应关系的枚举类型。

**系统能力：** SystemCapability.Multimedia.Media.AVImageGenerator

**起始版本：** 18

| 枚举项 | 描述 |
| --- | --- |
| OH_AVIMAGE_GENERATOR_QUERY_NEXT_SYNC = 0 | 此选项用于选取传入时间点或之后的关键帧。 |
| OH_AVIMAGE_GENERATOR_QUERY_PREVIOUS_SYNC = 1 | 此选项用于选取传入时间点或之前的关键帧。 |
| OH_AVIMAGE_GENERATOR_QUERY_CLOSEST_SYNC = 2 | 此选项用于选取离传入时间点最近的关键帧。 |
| OH_AVIMAGE_GENERATOR_QUERY_CLOSEST = 3 | 此选项用于选取离传入时间点最近的帧，该帧不一定是关键帧。 |
