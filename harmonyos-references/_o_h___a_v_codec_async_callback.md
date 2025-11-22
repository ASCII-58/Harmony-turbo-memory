---
title: OH_AVCodecAsyncCallback-结构体-C API-AVCodec Kit（音视频编解码服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_o_h___a_v_codec_async_callback
generated: '2025-10-18 12:50:32'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

OH_AVCodec中所有异步回调函数指针的集合。将该结构体的实例注册到OH_AVCodec实例中，并处理回调上报的信息，以保证OH_AVCodec的正常运行。

**系统能力：** SystemCapability.Multimedia.Media.CodecBase

**相关模块：**[CodecBase](_codec_base.md)

**所在头文件：**[native_avcodec_base.h](native__avcodec__base_8h.md)

**起始版本：** 9

**废弃版本：** 11

**替代接口：**[OH_AVCodecCallback](_o_h___a_v_codec_callback.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_AVCodecOnError](_codec_base.md#oh_avcodeconerror) [onError](_o_h___a_v_codec_async_callback.md#onerror) | 监控编解码器操作错误。 |
| [OH_AVCodecOnStreamChanged](_codec_base.md#oh_avcodeconstreamchanged) [onStreamChanged](_o_h___a_v_codec_async_callback.md#onstreamchanged) | 监控编解码器流变化。 |
| [OH_AVCodecOnNeedInputData](_codec_base.md#oh_avcodeconneedinputdata) [onNeedInputData](_o_h___a_v_codec_async_callback.md#onneedinputdata) | 监控编解码器需要输入数据。 |
| [OH_AVCodecOnNewOutputData](_codec_base.md#oh_avcodeconnewoutputdata) [onNewOutputData](_o_h___a_v_codec_async_callback.md#onnewoutputdata) | 监控编解码器已生成输出数据。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### onError

支持设备PhonePC/2in1TabletTVWearable

**描述**

监控编解码器操作错误。

**起始版本：** 9

### onNeedInputData

支持设备PhonePC/2in1TabletTVWearable

**描述**

监控编解码器需要输入数据。

**起始版本：** 9

### onNewOutputData

支持设备PhonePC/2in1TabletTVWearable

**描述**

监控编解码器已生成输出数据。

**起始版本：** 9

### onStreamChanged

支持设备PhonePC/2in1TabletTVWearable

**描述**

监控编解码器流变化。

**起始版本：** 9
