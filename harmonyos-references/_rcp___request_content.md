---
title: Rcp_RequestContent-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___request_content
generated: '2025-10-18 11:48:39'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

请求的内容。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_ContentType](remote-communication-overview.md#ga05daeab5ad8d265834b4a1b4e61cd8fa) [type](_rcp___request_content.md#a46cdb54d4c402f9eca88b46c3746f913) | 表示union中使用的数据类型。 |
| union { | union结构。data中使用的数据由type进行区分。 |
| [Rcp_Buffer](_rcp___buffer.md) [contentStr](_rcp___request_content.md#a81dfde6bdcabe53dd1ca25f85173d19a) | contentStr：文本。 |
| [Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be) \* [form](_rcp___request_content.md#a385cd35b8a47800f13a6ef5520842c58) | form：表单。 |
| [Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9) \* [multipartForm](_rcp___request_content.md#afb9b3ece4b637e347bafc3d98899ae45) | multipartForm：多部分表单。 |
| [Rcp_GetDataCallback](remote-communication-overview.md#gac0ac73f33252239ff47a648fe3aa6bd5) [getDataCallback](_rcp___request_content.md#a042146cb217fe387a22d8538de6b147c) | getDataCallback：使用回调函数获取数据。 |
| } **data** | data中使用的数据由type进行区分。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### contentStr

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Buffer Rcp_RequestContent::contentStr
```

**描述**

字符串内容。

### form

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Form* Rcp_RequestContent::form
```

**描述**

表单内容。

### getDataCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_GetDataCallback Rcp_RequestContent::getDataCallback
```

**描述**

回调函数。

### multipartForm

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_MultipartForm* Rcp_RequestContent::multipartForm
```

**描述**

多部分表单内容。

### type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```rust
1. Rcp_ContentType Rcp_RequestContent::type
```

**描述**

表示union中使用的数据类型。
