---
title: Rcp_FormFieldValue-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___form_field_value
generated: '2025-10-18 11:47:00'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

简单表单数据字段值，参见[Rcp_Form](remote-communication-overview.md#ga40787f67faf4ea7111e4cda03f3f16be)和[Rcp_MultipartFormFieldValue](_rcp___multipart_form_field_value.md)。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_FormValueType](remote-communication-overview.md#ga9d851389347a39bd4bb849ac31cfa478) [type](_rcp___form_field_value.md#aa2f5ee901ec18d3a45a3a4b32ce648a0) | 表示union中使用的数据类型。 |
| union { | union结构。 |
| uint8_t [varBool](_rcp___form_field_value.md#adfd646a1efd2853ce64eee38cc1f2cc2) | bool类型。 |
| int32_t [varInt32](_rcp___form_field_value.md#ad63df8004b42c748ea9e43e33dc63f6d) | int32类型。 |
| int64_t [varInt64](_rcp___form_field_value.md#a5392f4cacec7a90c59c5e857f022da4b) | int64类型。 |
| double [varDouble](_rcp___form_field_value.md#ae1dd3fa224b13f7a3daefddffda41721) | double类型。 |
| [Rcp_Buffer](_rcp___buffer.md) [varStr](_rcp___form_field_value.md#a0e38aaf495895692510bc46b36acf4ad) | string类型。 |
| } **data** | data中使用的数据由type进行区分。 |
| struct [Rcp_FormFieldValue](_rcp___form_field_value.md) \* [next](_rcp___form_field_value.md#a3ceed646c6f06c8249ff962782da0068) | 指向下一个[Rcp_FormFieldValue](_rcp___form_field_value.md)。链式存储。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_FormFieldValue* Rcp_FormFieldValue::next
```

**描述**

指向下一个[Rcp_FormFieldValue](_rcp___form_field_value.md)。链式存储。

### type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```rust
1. Rcp_FormValueType Rcp_FormFieldValue::type
```

**描述**

表示union中使用的数据类型。

### varBool

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint8_t Rcp_FormFieldValue::varBool
```

**描述**

bool。

### varDouble

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Rcp_FormFieldValue::varDouble
```

**描述**

double。

### varInt32

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t Rcp_FormFieldValue::varInt32
```

**描述**

int32。

### varInt64

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t Rcp_FormFieldValue::varInt64
```

**描述**

int64。

### varStr

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Buffer Rcp_FormFieldValue::varStr
```

**描述**

string。
