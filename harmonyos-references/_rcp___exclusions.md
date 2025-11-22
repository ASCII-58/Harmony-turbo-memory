---
title: Rcp_Exclusions-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___exclusions
generated: '2025-10-18 11:46:56'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

代理配置中用于过滤不使用代理的urls。

如果[Rcp_Request.url](_rcp___request.md#a39a1cc0a1ad666d8d9ad40eec4b52de7)匹配[Rcp_Exclusions](_rcp___exclusions.md)规则，则[Rcp_Request](_rcp___request.md)不会使用代理。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_ExclusionsValueType](remote-communication-overview.md#ga1f5ed8748d80bca8e803ea26d63d1ecf) [type](_rcp___exclusions.md#adea8e4bddc87a6c451c94abbec909fbe) | 表示union中使用的数据类型。 |
| union { | union结构。 |
| [Rcp_Urls](_rcp___urls.md) \* [urls](_rcp___exclusions.md#abd535558039767647290d03621389486) | Urls。链式存储url。 |
| [Rcp_ExclusionFunction](remote-communication-overview.md#gac6517b72e4a8c0feaf864f3669d2c127) [exclusionFunction](_rcp___exclusions.md#ad99a237a7685adc45de3d3a728112922) | 回调函数。通过回调函数过滤url。 |
| } **data** | data中使用的数据由type进行区分。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### exclusionFunction

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_ExclusionFunction Rcp_Exclusions::exclusionFunction
```

**描述**

通过回调过滤。

### type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```rust
1. Rcp_ExclusionsValueType Rcp_Exclusions::type
```

**描述**

表示union中使用的数据类型。

### urls

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Urls* Rcp_Exclusions::urls
```

**描述**

Urls。
