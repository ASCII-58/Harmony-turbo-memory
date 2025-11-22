---
title: Rcp_Configuration-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___configuration
generated: '2025-10-18 11:45:25'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

请求配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_TransferConfiguration](_rcp___transfer_configuration.md) [transferConfiguration](_rcp___configuration.md#a014070587666903f817328ffdf30852f) | 传输配置。 |
| [Rcp_TracingConfiguration](_rcp___tracing_configuration.md) [tracingConfiguration](_rcp___configuration.md#a279392dde3cda75cc585210dc5ec49c5) | 请求追踪配置。 |
| [Rcp_ProxyConfiguration](_rcp___proxy_configuration.md) [proxyConfiguration](_rcp___configuration.md#a7280355a1d2c319acb1f37e544249d9e) | 代理配置。 |
| [Rcp_DnsConfiguration](_rcp___dns_configuration.md) [dnsConfiguration](_rcp___configuration.md#a71f41dfa2cd2c2e6269c7640b83f6b40) | DNS配置。 |
| [Rcp_SecurityConfiguration](_rcp___security_configuration.md) [securityConfiguration](_rcp___configuration.md#a304a69af4432db3b5f38d24b7a9b3f92) | 安全配置。 |
| void \* [configurationPrivate](_rcp___configuration.md#aee2bffb54b1f4ec71c2816b85f838238) | 可扩展字段。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### configurationPrivate

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* Rcp_Configuration::configurationPrivate
```

**描述**

可扩展字段。

### dnsConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_DnsConfiguration Rcp_Configuration::dnsConfiguration
```

**描述**

DNS配置。

### proxyConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_ProxyConfiguration Rcp_Configuration::proxyConfiguration
```

**描述**

代理配置。

### securityConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_SecurityConfiguration Rcp_Configuration::securityConfiguration
```

**描述**

安全配置。

### tracingConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_TracingConfiguration Rcp_Configuration::tracingConfiguration
```

**描述**

请求追踪配置。

### transferConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_TransferConfiguration Rcp_Configuration::transferConfiguration
```

**描述**

传输配置。
