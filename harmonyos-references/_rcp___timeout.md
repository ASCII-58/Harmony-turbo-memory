---
title: Rcp_Timeout-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___timeout
generated: '2025-10-18 11:50:15'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

请求的超时配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| uint32_t [connectMs](_rcp___timeout.md#a6fcc6e8da38cfb218ef9e534f30da218) | 连接超时时间。默认值为60000毫秒。 |
| uint32_t [transferMs](_rcp___timeout.md#a096659a22ca66915119001cf5f76f3d9) | 传输超时时间。默认值为60000毫秒。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### connectMs

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t Rcp_Timeout::connectMs
```

**描述**

连接超时时间。默认值为60000毫秒。

### transferMs

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t Rcp_Timeout::transferMs
```

**描述**

传输超时时间。默认值为60000毫秒。
