---
title: native_averrors.h-头文件-C API-AVCodec Kit（音视频编解码服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/native__averrors_8h
generated: '2025-10-18 12:49:41'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

媒体系统错误码。

**库：** libnative_media_core.so

**引用文件：** <multimedia/player_framework/native_averrors.h>

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 9

**相关模块：**[Core](_core.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 类型定义

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| typedef enum [OH_AVErrCode](_core.md#oh_averrcode-1) [OH_AVErrCode](_core.md#oh_averrcode) | 媒体系统错误码。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_AVErrCode](_core.md#oh_averrcode-1) {  AV_ERR_OK = 0,  AV_ERR_NO_MEMORY = 1,  AV_ERR_OPERATE_NOT_PERMIT = 2,  AV_ERR_INVALID_VAL = 3,  AV_ERR_IO = 4,  AV_ERR_TIMEOUT = 5,  AV_ERR_UNKNOWN = 6,  AV_ERR_SERVICE_DIED = 7,  AV_ERR_INVALID_STATE = 8,  AV_ERR_UNSUPPORT = 9,  AV_ERR_UNSUPPORTED_FORMAT = 11,  AV_ERR_EXTEND_START = 100,  AV_ERR_DRM_BASE = 200,  AV_ERR_DRM_DECRYPT_FAILED = 201,  AV_ERR_VIDEO_BASE = 300,  AV_ERR_VIDEO_UNSUPPORTED_COLOR_SPACE_CONVERSION = 301,  AV_ERR_IO_CANNOT_FIND_HOST = 5411001,  AV_ERR_IO_CONNECTION_TIMEOUT = 5411002,  AV_ERR_IO_NETWORK_ABNORMAL = 5411003,  AV_ERR_IO_NETWORK_UNAVAILABLE = 5411004,  AV_ERR_IO_NO_PERMISSION = 5411005,  AV_ERR_IO_NETWORK_ACCESS_DENIED = 5411006,  AV_ERR_IO_RESOURCE_NOT_FOUND = 5411007,  AV_ERR_IO_SSL_CLIENT_CERT_NEEDED = 5411008,  AV_ERR_IO_SSL_CONNECT_FAIL = 5411009,  AV_ERR_IO_SSL_SERVER_CERT_UNTRUSTED = 5411010,  AV_ERR_IO_UNSUPPORTED_REQUEST = 5411011,  AV_ERR_STREAM_CHANGED = 5410005,  AV_ERR_TRY_AGAIN_LATER = 5410006  } | 媒体系统错误码。 |
