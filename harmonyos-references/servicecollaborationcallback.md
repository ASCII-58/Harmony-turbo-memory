---
title: ServiceCollaborationCallback-结构体-头文件和结构体-C API-Service Collaboration Kit（协同服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/servicecollaborationcallback
generated: '2025-10-18 11:53:00'
---

## 概述

支持设备PhonePC/2in1TabletTV

传给[HMS_ServiceCollaboration_StartCollaboration](servicecollaboration-capi-module.md#section4531193410296)的回调方法。

**起始版本：** 5.0.0(12)

**相关模块：** [ServiceCollaboration](servicecollaboration-capi-module.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| int32_t(\* [OnEvent](servicecollaborationcallback.md#aafe5f2728b365097fc4b13a249581b6c) )([ServiceCollaborationEventCode](servicecollaboration-capi-module.md#section967514377563) code, uint32_t extraCode) | 在跨设备互通服务状态变化时被调用。 |
| int32_t(\* [OnDataCallback](servicecollaborationcallback.md#aee0a1469ca582efe5b81d1cc198f308d) )([ServiceCollaborationEventCode](servicecollaboration-capi-module.md#section967514377563) code, [ServiceCollaborationDataType](servicecollaboration-capi-module.md#section1467523718564) dataType, uint32_t dataSize, char \*data) | 在跨设备互通服务数据返回时被调用。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### OnDataCallback

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. int32_t(* ServiceCollaborationCallback::OnDataCallback) (ServiceCollaborationEventCode code, ServiceCollaborationDataType dataType, uint32_t dataSize, char *data)
```

**描述**

在跨设备互通服务数据返回时被调用。

**参数：**

| 名称 | 描述 |
| --- | --- |
| [ServiceCollaborationEventCode](servicecollaboration-capi-module.md#section967514377563) code | 错误码。 |
| [ServiceCollaborationDataType](servicecollaboration-capi-module.md#section1467523718564) dataType | 回传数据类型。 |
| uint32_t dataSize | 数据大小，单位是字节。 |
| char \*data | 数据。 |

### OnEvent

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. int32_t(* ServiceCollaborationCallback::OnEvent) (ServiceCollaborationEventCode code, uint32_t extraCode)
```

**描述**

在跨设备互通服务状态变化时被调用。

**参数：**

| 名称 | 描述 |
| --- | --- |
| [ServiceCollaborationEventCode](servicecollaboration-capi-module.md#section967514377563) code | 错误码。 |
| uint32_t extraCode | 拓展状态码，携带错误码未提供的额外信息。 |
