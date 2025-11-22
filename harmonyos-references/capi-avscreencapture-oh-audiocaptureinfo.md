---
title: OH_AudioCaptureInfo-结构体-C API-Media Kit（媒体服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-avscreencapture-oh-audiocaptureinfo
generated: '2025-10-18 13:28:45'
---

## 概述

支持设备PhonePC/2in1TabletTV

音频采样信息。

当audioSampleRate和audioChannels同时为0时，忽略该类型音频相关参数，不录制该类型音频数据。

**起始版本：** 10

**相关模块：** [AVScreenCapture](capi-avscreencapture.md)

**所在头文件：** [native_avscreen_capture_base.h](capi-native-avscreen-capture-base-h.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| int32_t audioSampleRate | 音频采样率，支持列表请查阅Audio Kit的[AudioSamplingRate](arkts-apis-audio-e.md#audiosamplingrate8)。 |
| int32_t audioChannels | 音频声道数。 |
| [OH_AudioCaptureSourceType](capi-native-avscreen-capture-base-h.md#oh_audiocapturesourcetype) audioSource | 音频源。 |
