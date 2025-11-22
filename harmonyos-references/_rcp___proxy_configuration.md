---
title: Rcp_ProxyConfiguration-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___proxy_configuration
generated: '2025-10-18 11:48:35'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

代理配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_ProxyType](remote-communication-overview.md#gacfad61d189683cbc02c969a63e246ca1) [proxyType](_rcp___proxy_configuration.md#a70883d9a11b3be0fbe4321f3c43d400b) | 区分请求使用的代理类型。 |
| [Rcp_WebProxy](_rcp___web_proxy.md) [customProxy](_rcp___proxy_configuration.md#a01dc17cde923a3499c90dd116ad68468) | 自定义代理配置，参见[Rcp_WebProxy](_rcp___web_proxy.md)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### customProxy

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_WebProxy Rcp_ProxyConfiguration::customProxy
```

**描述**

自定义代理配置，参见[Rcp_WebProxy](_rcp___web_proxy.md)。

### proxyType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_ProxyType Rcp_ProxyConfiguration::proxyType
```

**描述**

区分请求使用的代理类型。
