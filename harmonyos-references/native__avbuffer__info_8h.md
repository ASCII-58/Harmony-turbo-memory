---
title: native_avbuffer_info.h-头文件-C API-AVCodec Kit（音视频编解码服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/native__avbuffer__info_8h
generated: '2025-10-18 12:48:52'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

声明了媒体数据结构AVBuffer属性的定义。

**库：** libnative_media_core.so

**引用文件：** <multimedia/player_framework/native_avbuffer_info.h>

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 9

**相关模块：**[Core](_core.md)

**相关示例：**[AVCodec](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/BasicFeature/Media/AVCodec)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| struct [OH_AVCodecBufferAttr](_o_h___a_v_codec_buffer_attr.md) | 定义OH_AVCodec的缓冲区描述信息。 |

### 类型定义

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| typedef enum [OH_AVCodecBufferFlags](_core.md#oh_avcodecbufferflags) [OH_AVCodecBufferFlags](_core.md#oh_avcodecbufferflags) | 枚举OH_AVCodec缓冲区标记的类别。 |
| typedef struct [OH_AVCodecBufferAttr](_o_h___a_v_codec_buffer_attr.md) [OH_AVCodecBufferAttr](_core.md#oh_avcodecbufferattr) | 定义OH_AVCodec的缓冲区描述信息。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_AVCodecBufferFlags](_core.md#oh_avcodecbufferflags-1) {  AVCODEC_BUFFER_FLAGS_NONE = 0,  AVCODEC_BUFFER_FLAGS_EOS = 1 << 0, AVCODEC_BUFFER_FLAGS_SYNC_FRAME = 1 << 1, AVCODEC_BUFFER_FLAGS_INCOMPLETE_FRAME = 1 << 2,  AVCODEC_BUFFER_FLAGS_CODEC_DATA = 1 << 3,  AVCODEC_BUFFER_FLAGS_DISCARD = 1 << 4,  AVCODEC_BUFFER_FLAGS_DISPOSABLE = 1 << 5  } | 枚举OH_AVCodec缓冲区标记的类别。 |
