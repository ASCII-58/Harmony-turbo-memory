---
title: DRM_Statistics-结构体-C API-DRM Kit（数字版权保护服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drm-drm-statistics
generated: '2025-10-18 13:08:38'
---

## 概述

支持设备PhonePC/2in1TabletWearable

MediaKeySystem的度量信息。

**起始版本：** 11

**相关模块：** [Drm](capi-drm.md)

**所在头文件：** [native_drm_common.h](capi-native-drm-common-h.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 成员变量

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| uint32_t statisticsCount | 度量计数。 |
| char statisticsName[MAX_STATISTICS_COUNT][MAX_STATISTICS_NAME_LEN] | 度量信息名称集合。 |
| char statisticsDescription[MAX_STATISTICS_COUNT][MAX_STATISTICS_BUFFER_LEN] | 度量信息描述集合。 |
