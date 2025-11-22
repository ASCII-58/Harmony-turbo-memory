---
title: Rcp_ContentOrPathOrCallback-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___content_or_path_or_callback
generated: '2025-10-18 11:45:50'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

[Rcp_FormFieldFileValue](_rcp___form_field_file_value.md)中使用的简单表单数据字段值。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_ContentOrPathOrCallbackType](remote-communication-overview.md#gaa5a592f4e68a1dd43f5f41e95199a5e4) [type](_rcp___content_or_path_or_callback.md#ab083ea1a78b6bb4d37728fdb63258ac9) | 表示union中使用的数据类型。 |
| union { | union结构。data中使用的数据由type进行区分。 |
| [Rcp_Buffer](_rcp___buffer.md) [content](_rcp___content_or_path_or_callback.md#a9a98334505537018eec3356254ef6340) | content: 文本数据。 |
| char [path](_rcp___content_or_path_or_callback.md#a3c4cb1ec63c7e30ef25f3e8c04007639) [[RCP_MAX_PATH_LEN](remote-communication-overview.md#ga3dac667ae8b6fa64f2fede1e77804e12)] | path: 文件路径。 |
| [Rcp_GetDataCallback](remote-communication-overview.md#gac0ac73f33252239ff47a648fe3aa6bd5) [callback](_rcp___content_or_path_or_callback.md#a307b3cb12a976b3e3555b20dc0f5d0bd) | callback: 获取数据的回调函数。 |
| } **data** | data中使用的数据由type进行区分。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### callback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_GetDataCallback Rcp_ContentOrPathOrCallback::callback
```

**描述**

获取数据的回调。

### content

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Buffer Rcp_ContentOrPathOrCallback::content
```

**描述**

文本数据。

### path

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cangjie
1. char Rcp_ContentOrPathOrCallback::path[RCP_MAX_PATH_LEN]
```

**描述**

文件路径。

### type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```rust
1. Rcp_ContentOrPathOrCallbackType Rcp_ContentOrPathOrCallback::type
```

**描述**

union中使用的数据类型。
