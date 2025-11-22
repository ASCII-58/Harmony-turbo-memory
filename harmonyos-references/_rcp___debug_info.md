---
title: Rcp_DebugInfo-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___debug_info
generated: '2025-10-18 11:45:59'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

描述存储在[Rcp_Response](_rcp___response.md)中的调试信息的结构。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_DebugEvent](remote-communication-overview.md#gadff9eaa1b517bf01defd1273b2eeddbc) [type](_rcp___debug_info.md#ab4ef1c46103e7faf4c65c188300c5c91) | 调试事件类型。 |
| [Rcp_Buffer](_rcp___buffer.md) [data](_rcp___debug_info.md#aece86864dfc23ae47580444af9fcdb3c) | 调试信息。 |
| struct [Rcp_DebugInfo](_rcp___debug_info.md) \* [next](_rcp___debug_info.md#ab51a791fac9a703013aa3b931dacdcdb) | 链式存储。指向下一个[Rcp_DebugInfo](_rcp___debug_info.md)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### data

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Buffer Rcp_DebugInfo::data
```

**描述**

调试信息。

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_DebugInfo* Rcp_DebugInfo::next
```

**描述**

链式存储。指向下一个[Rcp_DebugInfo](_rcp___debug_info.md)。

### type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```rust
1. Rcp_DebugEvent Rcp_DebugInfo::type
```

**描述**

调试事件类型。
