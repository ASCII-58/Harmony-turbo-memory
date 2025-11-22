---
title: Camera_ConcurrentInfo-结构体-C API-Camera Kit（相机服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-camera-camera-concurrentinfo
generated: '2025-10-18 13:04:07'
---

## 概述

支持设备PhonePC/2in1TabletTV

相机并发能力信息。

**起始版本：** 18

**相关模块：** [OH_Camera](capi-oh-camera.md)

**所在头文件：** [camera.h](capi-camera-h.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [Camera_Device](capi-oh-camera-camera-device.md) camera | 相机实例。 |
| [Camera_ConcurrentType](capi-camera-h.md#camera_concurrenttype) type | 相机并发状态。 |
| [Camera_SceneMode](capi-camera-h.md#camera_scenemode)\* sceneModes | 相机并发支持的模式。 |
| [Camera_OutputCapability](capi-oh-camera-camera-outputcapability.md)\* outputCapabilities | 相机输出能力集。 |
| uint32_t modeAndCapabilitySize | 相机输出能力集大小。 |
