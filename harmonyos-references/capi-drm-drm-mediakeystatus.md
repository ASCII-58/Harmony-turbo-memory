---
title: DRM_MediaKeyStatus-结构体-C API-DRM Kit（数字版权保护服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drm-drm-mediakeystatus
generated: '2025-10-18 13:08:59'
---

## 概述

支持设备PhonePC/2in1TabletWearable

媒体密钥状态。

**起始版本：** 11

**相关模块：** [Drm](capi-drm.md)

**所在头文件：** [native_drm_common.h](capi-native-drm-common-h.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 成员变量

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| uint32_t statusCount | 状态计数。 |
| char statusName[MAX_MEDIA_KEY_STATUS_COUNT][MAX_MEDIA_KEY_STATUS_NAME_LEN] | 状态名数组。 |
| char statusValue[MAX_MEDIA_KEY_STATUS_COUNT][MAX_MEDIA_KEY_STATUS_VALUE_LEN] | 状态值数组。 |
