---
title: OH_AVCodecBufferAttr-结构体-C API-AVCodec Kit（音视频编解码服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_o_h___a_v_codec_buffer_attr
generated: '2025-10-18 12:50:33'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义OH_AVCodec的缓冲区描述信息。

**系统能力：** SystemCapability.Multimedia.Media.Core

**起始版本：** 9

**相关模块：**[Core](_core.md)

**所在头文件：**[native_avbuffer_info.h](native__avbuffer__info_8h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| int64_t [pts](_o_h___a_v_codec_buffer_attr.md#pts) | 此缓冲区的显示时间戳（以微秒为单位）。 |
| int32_t [size](_o_h___a_v_codec_buffer_attr.md#size) | 缓冲区中包含的数据的大小（以字节为单位）。 |
| int32_t [offset](_o_h___a_v_codec_buffer_attr.md#offset) | 此缓冲区中有效数据的起始偏移量。 |
| uint32_t [flags](_o_h___a_v_codec_buffer_attr.md#flags) | 此缓冲区具有的标志，请参阅[OH_AVCodecBufferFlags](_core.md#oh_avcodecbufferflags)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### flags

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t OH_AVCodecBufferAttr::flags
```

**描述**

此缓冲区具有的标志，请参阅[OH_AVCodecBufferFlags](_core.md#oh_avcodecbufferflags)。

### offset

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_AVCodecBufferAttr::offset
```

**描述**

此缓冲区中有效数据的起始偏移量。

### pts

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t OH_AVCodecBufferAttr::pts
```

**描述**

此缓冲区的显示时间戳（以微秒为单位）。

### size

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_AVCodecBufferAttr::size
```

**描述**

缓冲区中包含的数据的大小（以字节为单位）。
