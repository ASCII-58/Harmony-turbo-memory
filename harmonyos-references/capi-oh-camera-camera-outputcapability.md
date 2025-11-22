---
title: Camera_OutputCapability-结构体-C API-Camera Kit（相机服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-camera-camera-outputcapability
generated: '2025-10-18 13:02:26'
---

## 概述

支持设备PhonePC/2in1TabletTV

相机输出能力。

**起始版本：** 11

**相关模块：** [OH_Camera](capi-oh-camera.md)

**所在头文件：** [camera.h](capi-camera-h.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [Camera_Profile](capi-oh-camera-camera-profile.md)\*\* previewProfiles | 预览配置文件列表。 |
| uint32_t previewProfilesSize | 预览配置文件列表的大小。 |
| [Camera_Profile](capi-oh-camera-camera-profile.md)\*\* photoProfiles | 拍照配置文件列表。  配置文件中的size设置的是相机分辨率宽高，非实际出图宽高。 |
| uint32_t photoProfilesSize | 拍照配置文件列表的大小。 |
| [Camera_VideoProfile](capi-oh-camera-camera-videoprofile.md)\*\* videoProfiles | 录像配置文件列表。 |
| uint32_t videoProfilesSize | 录像配置文件列表的大小。 |
| [Camera_MetadataObjectType](capi-camera-h.md#camera_metadataobjecttype)\*\* supportedMetadataObjectTypes | 元数据对象类型列表。 |
| uint32_t metadataProfilesSize | 元数据对象类型列表的大小。 |
