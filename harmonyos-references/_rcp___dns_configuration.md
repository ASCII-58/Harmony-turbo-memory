---
title: Rcp_DnsConfiguration-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___dns_configuration
generated: '2025-10-18 11:46:23'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

DNS解析配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_DnsRule](_rcp___dns_rule.md) \* [dnsRules](_rcp___dns_configuration.md#ab09aacb68c682d9beea100cae481eaa4) | DNS规则配置。 |
| [Rcp_DnsOverHttps](_rcp___dns_over_https.md) [dnsOverHttps](_rcp___dns_configuration.md#a7e3122dc7ea963e7864d4ff6c3f66f0f) | DOH配置。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### dnsOverHttps

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_DnsOverHttps Rcp_DnsConfiguration::dnsOverHttps
```

**描述**

DOH配置。

### dnsRules

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_DnsRule* Rcp_DnsConfiguration::dnsRules
```

**描述**

DNS规则配置。

[Rcp_DnsServers](_rcp___dns_servers.md): 表示优先使用指定的dns服务器解析主机名。

[Rcp_StaticDnsRule](_rcp___static_dns_rule.md): 表示如果主机名匹配，则优先使用指定的地址。

[Rcp_DynamicDnsRuleFunction](remote-communication-overview.md#gad0ace0c83dd20972b34ff1538700eab3): 表示优先使用函数中返回的地址。
