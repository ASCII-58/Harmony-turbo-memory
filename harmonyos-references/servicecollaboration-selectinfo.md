---
title: ServiceCollaboration_SelectInfo-结构体-头文件和结构体-C API-Service Collaboration Kit（协同服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/servicecollaboration-selectinfo
generated: '2025-10-18 11:52:37'
---

## 概述

支持设备PhonePC/2in1TabletTV

使用[HMS_ServiceCollaboration_StartCollaboration](servicecollaboration-capi-module.md#section4531193410296)触发跨设备互通时，被选择的设备信息。

**起始版本：** 5.0.0(12)

**相关模块：** [ServiceCollaboration](servicecollaboration-capi-module.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [ServiceCollaborationFilterType](servicecollaboration-capi-module.md#section16675437105618) [serviceFilterType](servicecollaboration-selectinfo.md#a9154e00b7840c2e739599ebfce7c5deb) | 开发者期望的设备能力类型。 |
| char [deviceNetworkId](servicecollaboration-selectinfo.md#a8829d22e5d51fc0814cc3e1f5d814679) [[COLLABORATIONDEVICEINFO_DEVICENETWORKID_MAXLENGTH](servicecollaboration-capi-module.md#ga22d10f5d68c518533857b4a3e5947647)] | 被选择的设备network Id。 |
| uint32_t [maxSize](servicecollaboration-selectinfo.md#a8aa0e58e2736c50b8c9957c7b14c7cd3) | 能被选中的最大图片数量。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### deviceNetworkId

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cangjie
1. char ServiceCollaboration_SelectInfo::deviceNetworkId[COLLABORATIONDEVICEINFO_DEVICENETWORKID_MAXLENGTH]
```

**描述**

被选择的设备network Id。

### maxSize

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t ServiceCollaboration_SelectInfo::maxSize
```

**描述**

能被选中的最大图片数量。

### serviceFilterType

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. ServiceCollaborationFilterType ServiceCollaboration_SelectInfo::serviceFilterType
```

**描述**

开发者期望的设备能力类型。
