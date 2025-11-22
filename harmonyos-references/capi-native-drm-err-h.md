---
title: native_drm_err.h-头文件-C API-DRM Kit（数字版权保护服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-native-drm-err-h
generated: '2025-10-18 13:08:02'
---

## 概述

支持设备PhonePC/2in1TabletWearable

定义DRM错误码。

**引用文件：** <multimedia/drm_framework/native_drm_err.h>

**库：** libnative_drm.so

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

**相关模块：** [Drm](capi-drm.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 枚举

支持设备PhonePC/2in1TabletWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [Drm_ErrCode](capi-native-drm-err-h.md#drm_errcode) | Drm_ErrCode | DRM错误码。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletWearable

### Drm_ErrCode

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Drm_ErrCode
```

**描述**

DRM错误码。

**系统能力：** SystemCapability.Multimedia.Drm.Core

**起始版本：** 11

| 枚举项 | 描述 |
| --- | --- |
| DRM_ERR_OK = 0 | 操作成功完成。 |
| DRM_CAPI_ERR_BASE = 24700500 | 基础错误。 |
| DRM_ERR_NO_MEMORY = DRM_CAPI_ERR_BASE + 1 | 内存不足。 |
| DRM_ERR_OPERATION_NOT_PERMITTED = DRM_CAPI_ERR_BASE + 2 | 不支持的操作。 |
| DRM_ERR_INVALID_VAL = DRM_CAPI_ERR_BASE + 3 | 无效参数。 |
| DRM_ERR_IO = DRM_CAPI_ERR_BASE + 4 | IO错误。 |
| DRM_ERR_TIMEOUT = DRM_CAPI_ERR_BASE + 5 | 网络超时。 |
| DRM_ERR_UNKNOWN = DRM_CAPI_ERR_BASE + 6 | 未知错误。 |
| DRM_ERR_SERVICE_DIED = DRM_CAPI_ERR_BASE + 7 | drm服务死亡。 |
| DRM_ERR_INVALID_STATE = DRM_CAPI_ERR_BASE + 8 | 无效的操作状态。 |
| DRM_ERR_UNSUPPORTED = DRM_CAPI_ERR_BASE + 9 | 不支持的操作。 |
| DRM_ERR_MAX_SYSTEM_NUM_REACHED = DRM_CAPI_ERR_BASE + 10 | MediaKeySystem最大实例数。 |
| DRM_ERR_MAX_SESSION_NUM_REACHED = DRM_CAPI_ERR_BASE + 11 | MediaKeySession最大实例数。 |
| DRM_ERR_EXTEND_START = DRM_CAPI_ERR_BASE + 100 | 扩展错误。 |
