---
title: DRM_MediaKeySystemInfo-结构体-C API-DRM Kit（数字版权保护服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drm-drm-mediakeysysteminfo
generated: '2025-10-18 13:09:12'
---

## 概述

支持设备PhonePC/2in1TabletWearable

加密媒体内容的DRM信息。

**起始版本：** 11

**相关模块：** [Drm](capi-drm.md)

**所在头文件：** [native_drm_common.h](capi-native-drm-common-h.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 成员变量

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| uint32_t psshCount | PSSH计数。 |
| [DRM_PsshInfo](capi-drm-drm-psshinfo.md) psshInfo[MAX_PSSH_INFO_COUNT] | PSSH信息。 |
