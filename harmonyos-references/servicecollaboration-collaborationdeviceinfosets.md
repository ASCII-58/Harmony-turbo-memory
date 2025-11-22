---
title: ServiceCollaboration_CollaborationDeviceInfoSets-结构体-头文件和结构体-C API-Service
  Collaboration Kit（协同服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/servicecollaboration-collaborationdeviceinfosets
generated: '2025-10-18 11:52:31'
---

## 概述

支持设备PhonePC/2in1TabletTV

通过[HMS_ServiceCollaboration_GetCollaborationDeviceInfos](servicecollaboration-capi-module.md#gaeffea1546cbe64aeba533e5b72bca7ba)获取的对端设备信息对象集合。

**起始版本：** 5.0.0(12)

**相关模块：** [ServiceCollaboration](servicecollaboration-capi-module.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| uint32_t [size](servicecollaboration-collaborationdeviceinfosets.md#a8ea9582b40bfefeeb0694afa2d98dafb) | 对端设备信息对象集合的大小。 |
| [ServiceCollaboration_CollaborationDeviceInfo](servicecollaboration-collaborationdeviceinfo.md) \* [deviceInfoSets](servicecollaboration-collaborationdeviceinfosets.md#a9d06809b163953413c2cc34b86a186ec) | 对端设备信息对象集合。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### deviceInfoSets

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. ServiceCollaboration_CollaborationDeviceInfo* ServiceCollaboration_CollaborationDeviceInfoSets::deviceInfoSets
```

**描述**

对端设备信息对象集合。

### size

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t ServiceCollaboration_CollaborationDeviceInfoSets::size
```

**描述**

对端设备信息对象集合的大小。
