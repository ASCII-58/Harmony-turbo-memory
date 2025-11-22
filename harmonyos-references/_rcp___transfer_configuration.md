---
title: Rcp_TransferConfiguration-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___transfer_configuration
generated: '2025-10-18 11:50:19'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

传输配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| bool [autoRedirect](_rcp___transfer_configuration.md#a80c7d591979b9538f847a9d4bd2109a1) | 是否自动遵循HTTP重定向响应。默认为True。 |
| [Rcp_Timeout](_rcp___timeout.md) [timeout](_rcp___transfer_configuration.md#a9ffa3456e4f7e056eb93887091b7fb04) | 超时配置。如果未设置此选项，将应用默认超时。 |
| bool [assumesHTTP3Capable](_rcp___transfer_configuration.md#ae5f8dd2f74c11b558e0aa6761feefbed) | 是否假定目标服务器支持HTTP/3。默认值为false。 |
| [Rcp_PathPreference](remote-communication-overview.md#ga9498d24addbd529f258fd6faacfd9c67) [pathPreference](_rcp___transfer_configuration.md#a169a9f44d629000efe1e54ea953efcf1) | 请求路径首选项。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### assumesHTTP3Capable

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_TransferConfiguration::assumesHTTP3Capable
```

**描述**

是否假定目标服务器支持HTTP/3。默认值为false。

### autoRedirect

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_TransferConfiguration::autoRedirect
```

**描述**

是否自动遵循HTTP重定向响应。默认为True。

### pathPreference

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_PathPreference Rcp_TransferConfiguration::pathPreference
```

**描述**

请求路径首选项。

### timeout

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```bash
1. Rcp_Timeout Rcp_TransferConfiguration::timeout
```

**描述**

超时配置。如果未设置此选项，将应用默认超时。
