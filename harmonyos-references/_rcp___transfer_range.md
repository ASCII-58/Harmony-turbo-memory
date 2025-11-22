---
title: Rcp_TransferRange-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___transfer_range
generated: '2025-10-18 11:50:24'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

HTTP传输范围。该设置将转换为HTTP Range标头。具有范围标头的HTTP请求要求服务器仅发送回HTTP响应的一部分。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| int64_t [from](_rcp___transfer_range.md#af569131d87ba26f923c8238301005f41) | 传输起始位置。 |
| bool [hasZeroFrom](_rcp___transfer_range.md#a49db62d8a3538c872e7d7d73e7c05650) | 是否从零开始。 |
| int64_t [to](_rcp___transfer_range.md#a55a005ae0190dd50949f9d313fb04582) | 传输结束位置。 |
| bool [hasZeroTo](_rcp___transfer_range.md#a47278ecdc6e3e7248f928aab592ad83b) | 是否以零结束。 |
| struct [Rcp_TransferRange](_rcp___transfer_range.md) \* [next](_rcp___transfer_range.md#ac3942a3eb8fdcfe06fca9d0fd6ae141e) | 链式存储。指向下一个[Rcp_TransferRange](_rcp___transfer_range.md)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### from

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t Rcp_TransferRange::from
```

**描述**

传输起始位置。

### hasZeroFrom

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_TransferRange::hasZeroFrom
```

**描述**

是否从零开始。

### hasZeroTo

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_TransferRange::hasZeroTo
```

**描述**

是否以零结束。

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_TransferRange* Rcp_TransferRange::next
```

**描述**

链式存储。指向下一个[Rcp_TransferRange](_rcp___transfer_range.md)。

### to

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t Rcp_TransferRange::to
```

**描述**

传输结束位置。
