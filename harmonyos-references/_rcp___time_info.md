---
title: Rcp_TimeInfo-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___time_info
generated: '2025-10-18 11:50:14'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

响应计时信息。

它将在[Rcp_Response.timeInfo](_rcp___response.md#a57d437be63e686ada47b96b3126067d8)中被收集，[Rcp_TracingConfiguration.collectTimeInfo](_rcp___tracing_configuration.md#aded07a3d27e7524e18362082264b9b94)决定是否收集它。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| double [totalTime](_rcp___time_info.md#a61266aa883f6f7715bc5380c43c6ab28) | HTTP传输（包括名称解析、TCP连接等）的总时间（毫秒）。 |
| double [nameLookUpTime](_rcp___time_info.md#a61499e9621bab228bb6860af13090b68) | 从开始到解析远程主机名所用的时间（以毫秒为单位）。 |
| double [connectTime](_rcp___time_info.md#a00f71c3e61958a61c5a95763460d53e9) | 从开始到完成与远程主机（或代理）的连接的时间（以毫秒为单位）。 |
| double [preTransferTime](_rcp___time_info.md#ae1e72d2680d8edd395b1a80de8d24a39) | 从开始到传输即将开始所花费的时间（以毫秒为单位）。 |
| double [fileTime](_rcp___time_info.md#aa2ace0fbac885a58100761269720d213) | 从远程文件的上次修改时间开始的时间（以毫秒为单位）。 |
| double [startTransferTime](_rcp___time_info.md#ad2373fa86954f501efb5492858ca17f7) | 从开始到接收到第一个字节所花费的时间（以毫秒为单位）。 |
| double [redirectTime](_rcp___time_info.md#a6050b0abb52990b0a0d01b49335a0d53) | 所有重定向步骤（包括名称查找、连接等）所用的时间（毫秒）。 |
| double [tlsHandshakeTime](_rcp___time_info.md#ad4ecb9c4812a3f06edad569022a06ec1) | 从开始到完成与远程主机（或代理）的TLS握手的时间（以毫秒为单位）。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### connectTime

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Rcp_TimeInfo::connectTime
```

**描述**

从开始到完成与远程主机（或代理）的连接时间（以毫秒为单位）。

### fileTime

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Rcp_TimeInfo::fileTime
```

**描述**

从远程文件的上次修改时间开始的时间（以毫秒为单位）。

### nameLookUpTime

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Rcp_TimeInfo::nameLookUpTime
```

**描述**

从开始到解析远程主机名所用的时间（以毫秒为单位）。

### preTransferTime

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Rcp_TimeInfo::preTransferTime
```

**描述**

从开始到传输即将开始所花费的时间（以毫秒为单位）。

### redirectTime

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Rcp_TimeInfo::redirectTime
```

**描述**

所有重定向步骤（包括名称查找、连接等）所用的时间（毫秒）。

### startTransferTime

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Rcp_TimeInfo::startTransferTime
```

**描述**

从开始到接收到第一个字节所花费的时间（以毫秒为单位）。

### tlsHandshakeTime

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Rcp_TimeInfo::tlsHandshakeTime
```

**描述**

从开始到完成与远程主机（或代理）的TLS握手的时间（以毫秒为单位）。

### totalTime

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Rcp_TimeInfo::totalTime
```

**描述**

HTTP传输（包括名称解析、TCP连接等）的总时间（毫秒）。
