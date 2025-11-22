---
title: Rcp_FormFieldFileValue-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___form_field_file_value
generated: '2025-10-18 11:46:56'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

表单字段文件值。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char [contentType](_rcp___form_field_file_value.md#a392fa25d67da5371742d2e837b582660) [[RCP_MAX_CONTENT_TYPE_LEN](remote-communication-overview.md#ga994193494eac9591a85c49f1e3200930)] | 多部分表单数据内容类型。 |
| char [remoteFileName](_rcp___form_field_file_value.md#ac5dc6ae6cece1f6b6ecbab3f2fa65153) [[RCP_MAX_FILENAME_LEN](remote-communication-overview.md#gaef0f15d9c2cacf9df70ba148cfff171b)] | 多部分表单数据远程文件名。 |
| [Rcp_ContentOrPathOrCallback](_rcp___content_or_path_or_callback.md) [contentOrPathOrCb](_rcp___form_field_file_value.md#ae23c275b9e2f237b5e4492f998a7e7e4) | 多部分表单数据内容。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### contentOrPathOrCb

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_ContentOrPathOrCallback Rcp_FormFieldFileValue::contentOrPathOrCb
```

**描述**

多部分表单数据内容。

### contentType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cangjie
1. char Rcp_FormFieldFileValue::contentType[RCP_MAX_CONTENT_TYPE_LEN]
```

**描述**

多部分表单数据内容类型。

### remoteFileName

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cangjie
1. char Rcp_FormFieldFileValue::remoteFileName[RCP_MAX_FILENAME_LEN]
```

**描述**

多部分表单数据远程文件名。
