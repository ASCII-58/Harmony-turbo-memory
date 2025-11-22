---
title: OH_AVCodecCallback-结构体-C API-AVCodec Kit（音视频编解码服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_o_h___a_v_codec_callback
generated: '2025-10-18 12:50:46'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

OH_AVCodec中所有异步回调函数指针的集合。将该结构体的实例注册到OH_AVCodec实例中，并处理回调上报的信息，以保证OH_AVCodec的正常运行。

使用指导请参见[视频编码](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/video-encoding)中的“Surface模式步骤-4或Buffer模式步骤-3”。

**系统能力：** SystemCapability.Multimedia.Media.CodecBase

**起始版本：** 11

**相关模块：**[CodecBase](_codec_base.md)

**所在头文件：**[native_avcodec_base.h](native__avcodec__base_8h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_AVCodecOnError](_codec_base.md#oh_avcodeconerror) [onError](_o_h___a_v_codec_callback.md#onerror) | 监控编解码器操作错误。 |
| [OH_AVCodecOnStreamChanged](_codec_base.md#oh_avcodeconstreamchanged) [onStreamChanged](_o_h___a_v_codec_callback.md#onstreamchanged) | 监控编解码器流变化。 |
| [OH_AVCodecOnNeedInputBuffer](_codec_base.md#oh_avcodeconneedinputbuffer) [onNeedInputBuffer](_o_h___a_v_codec_callback.md#onneedinputbuffer) | 监控编解码器需要输入数据。 |
| [OH_AVCodecOnNewOutputBuffer](_codec_base.md#oh_avcodeconnewoutputbuffer) [onNewOutputBuffer](_o_h___a_v_codec_callback.md#onnewoutputbuffer) | 监控编解码器已生成输出数据。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### onError

支持设备PhonePC/2in1TabletTVWearable

**描述**

监控编解码器操作错误。

**起始版本：** 11

### onNeedInputBuffer

支持设备PhonePC/2in1TabletTVWearable

**描述**

监控编解码器需要输入数据。

**起始版本：** 11

### onNewOutputBuffer

支持设备PhonePC/2in1TabletTVWearable

**描述**

监控编解码器已生成输出数据。

**起始版本：** 11

### onStreamChanged

支持设备PhonePC/2in1TabletTVWearable

**描述**

监控编解码器流变化。

**起始版本：** 11
