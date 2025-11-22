---
title: OH_AVRecorder_Config-结构体-C API-Media Kit（媒体服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-avrecorder-oh-avrecorder-config
generated: '2025-10-18 13:28:22'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

提供媒体AVRecorder的配置定义。

**起始版本：** 18

**相关模块：** [AVRecorder](capi-avrecorder.md)

**所在头文件：** [avrecorder_base.h](capi-avrecorder-base-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_AVRecorder_AudioSourceType](capi-avrecorder-base-h.md#oh_avrecorder_audiosourcetype) audioSourceType | 录制音频源类型。 |
| [OH_AVRecorder_VideoSourceType](capi-avrecorder-base-h.md#oh_avrecorder_videosourcetype) videoSourceType | 录制视频源类型。 |
| [OH_AVRecorder_Profile](capi-avrecorder-oh-avrecorder-profile.md) profile | 包含音频和视频编码配置。 |
| char\* url | 定义文件URL，格式为fd://xx。 |
| [OH_AVRecorder_FileGenerationMode](capi-avrecorder-base-h.md#oh_avrecorder_filegenerationmode) fileGenerationMode | 指定录制输出文件的生成模式。 |
| [OH_AVRecorder_Metadata](capi-avrecorder-oh-avrecorder-metadata.md) metadata | 包含录制媒体的附加元数据。 |
| int32_t maxDuration | 指定录制的最大时长。 |
