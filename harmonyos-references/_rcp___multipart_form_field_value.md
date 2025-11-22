---
title: Rcp_MultipartFormFieldValue-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___multipart_form_field_value
generated: '2025-10-18 11:48:02'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

多部分表单域值，在[Rcp_MultipartForm](remote-communication-overview.md#ga9f974771548d3ed2054aba0e7506fef9)中使用。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_MultipartValueType](remote-communication-overview.md#ga76d003b4f9a244c9d11def4128ceeda8) [type](_rcp___multipart_form_field_value.md#ae2593c817ecd64051feacb47ea40e647) | 表示union中使用的数据类型。 |
| union { | union结构。 |
| [Rcp_FormFieldValue](_rcp___form_field_value.md) [formValue](_rcp___multipart_form_field_value.md#a5fa2b6978205158b9df2f332b8de46ee) | 简单表单数据字段值。 |
| [Rcp_FormFieldFileValue](_rcp___form_field_file_value.md) [formFileValue](_rcp___multipart_form_field_value.md#ada1b5ea030493ddc6c0b77c0fd6314b7) | 简单表单数据字段文件值。 |
| } **data** | data中使用的数据由type进行区分。 |
| struct [Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md) \* [next](_rcp___multipart_form_field_value.md#abb8d932651a02819e0a94d6af317f845) | 指向下一个[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)。链式存储。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### formFileValue

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_FormFieldFileValue Rcp_MultipartFormFieldValue::formFileValue
```

**描述**

简单表单数据字段文件值。

### formValue

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_FormFieldValue Rcp_MultipartFormFieldValue::formValue
```

**描述**

简单表单数据字段值。

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_MultipartFormFieldValue* Rcp_MultipartFormFieldValue::next
```

**描述**

指向下一个[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)。链式存储。

### type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```rust
1. Rcp_MultipartValueType Rcp_MultipartFormFieldValue::type
```

**描述**

表示union中使用的数据类型。
