---
title: Rcp_ConnectionConfiguration-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___connection_configuration
generated: '2025-10-18 11:45:50'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

连接配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| long [maxConnectionsPerHost](_rcp___connection_configuration.md#a5273114606602cb32197e705f42c0c25) | 每台主机的最大连接数。 |
| long [maxTotalConnections](_rcp___connection_configuration.md#af47d008692230fe5416caf4bde5223f6) | 最大总连接数。 |
| long [maxCacheConnections](_rcp___connection_configuration.md#ab1fe96a2cdfaf5451716b3efd60ea4fe) | 最大缓存连接数。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### maxCacheConnections

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. long Rcp_ConnectionConfiguration::maxCacheConnections
```

**描述**

最大缓存连接数。

### maxConnectionsPerHost

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. long Rcp_ConnectionConfiguration::maxConnectionsPerHost
```

**描述**

每台主机的最大连接数。

### maxTotalConnections

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. long Rcp_ConnectionConfiguration::maxTotalConnections
```

**描述**

最大总连接数。范围由long决定。
