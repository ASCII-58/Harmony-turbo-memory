---
title: ServiceCollaboration_CollaborationDeviceInfo-结构体-头文件和结构体-C API-Service Collaboration
  Kit（协同服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/servicecollaboration-collaborationdeviceinfo
generated: '2025-10-18 11:52:31'
---

## 概述

支持设备PhonePC/2in1TabletTV

跨设备互通获取的设备信息对象，包含设备的基本信息和能力类型。

**起始版本：** 5.0.0(12)

**相关模块：** [ServiceCollaboration](servicecollaboration-capi-module.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| uint32_t [deviceType](servicecollaboration-collaborationdeviceinfo.md#a17cfb1e778b48e1ab1086c3db5730247) | 对端设备类型。只有手机或者平板。手机设备类型的值为0x14，平板设备类型的值为0x17。 |
| char [deviceNetworkId](servicecollaboration-collaborationdeviceinfo.md#ac029c525120d06c49e2870b2558a4713) [[COLLABORATIONDEVICEINFO_DEVICENETWORKID_MAXLENGTH](servicecollaboration-capi-module.md#ga22d10f5d68c518533857b4a3e5947647)] | 对端设备network Id。 |
| char [deviceName](servicecollaboration-collaborationdeviceinfo.md#a0e045f8cff3ce1255996f3fce3e39809) [[COLLABORATIONDEVICEINFO_DEVICENAME_MAXLENGTH](servicecollaboration-capi-module.md#section115253318501)] | 对端设备名。 |
| uint32_t [filterNum](servicecollaboration-collaborationdeviceinfo.md#a52bb822ea7f7a30c9396b0db636ed182) | 对端设备支持的能力类型列表的大小。 |
| [ServiceCollaborationFilterType](servicecollaboration-capi-module.md#section16675437105618) \* [serviceFilterTypes](servicecollaboration-collaborationdeviceinfo.md#a02e04d9d0416ecd2c34fde480f4b5a69) | 对端设备支持的能力类型列表。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### deviceName

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cangjie
1. char ServiceCollaboration_CollaborationDeviceInfo::deviceName[COLLABORATIONDEVICEINFO_DEVICENAME_MAXLENGTH]
```

**描述**

对端设备名。

### deviceNetworkId

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cangjie
1. char ServiceCollaboration_CollaborationDeviceInfo::deviceNetworkId[COLLABORATIONDEVICEINFO_DEVICENETWORKID_MAXLENGTH]
```

**描述**

对端设备network Id。

### deviceType

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t ServiceCollaboration_CollaborationDeviceInfo::deviceType
```

**描述**

对端设备类型。只有手机或者平板。手机设备类型的值为0x14，平板设备类型的值为0x17。

### filterNum

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t ServiceCollaboration_CollaborationDeviceInfo::filterNum
```

**描述**

对端设备支持的能力类型列表的大小。

### serviceFilterTypes

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. ServiceCollaborationFilterType* ServiceCollaboration_CollaborationDeviceInfo::serviceFilterTypes
```

**描述**

对端设备支持的能力类型列表。
