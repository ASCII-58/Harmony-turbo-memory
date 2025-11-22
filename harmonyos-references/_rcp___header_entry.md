---
title: Rcp_HeaderEntry-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___header_entry
generated: '2025-10-18 11:47:00'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

请求或响应的标头的所有键值对。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char \* [key](_rcp___header_entry.md#a5fe5651c6fb34ca1c58f9ef27f8b3236) | 键。如果用户希望使用自定义的content-type覆盖系统原有的content-type，键必须使用小写的“content-type”。 |
| [Rcp_HeaderValue](_rcp___header_value.md) \* [value](_rcp___header_entry.md#a3535a6d660132530e59c62d651648455) | 值。 |
| struct [Rcp_HeaderEntry](_rcp___header_entry.md) \* [next](_rcp___header_entry.md#a9f821c0572ebb0e1ad391a13b6db3d4c) | 链式存储。指向下一个键值对[Rcp_HeaderEntry](_rcp___header_entry.md)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### key

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_HeaderEntry::key
```

**描述**

键。如果用户希望使用自定义的content-type覆盖系统原有的content-type，键必须使用小写的“content-type”。

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_HeaderEntry* Rcp_HeaderEntry::next
```

**描述**

链式存储。指向下一个键值对[Rcp_HeaderEntry](_rcp___header_entry.md)。

### value

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_HeaderValue* Rcp_HeaderEntry::value
```

**描述**

标头键值对的值。
