---
title: Rcp_DnsRule-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___dns_rule
generated: '2025-10-18 11:46:27'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

DNS规则配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_DnsRuleType](remote-communication-overview.md#ga995c92778c5b31c9b4b586c737cfdd3c) [type](_rcp___dns_rule.md#aaeb277a1dfd6466a972da818b6967203) | 表示union中使用的数据类型。 |
| union { | union结构。data中使用的数据由type进行区分。 |
| [Rcp_DnsServers](_rcp___dns_servers.md) \* [dnsServers](_rcp___dns_rule.md#a652a56e711427feec1cc98d291958d8e) | dnsServers：DNS服务器。 |
| [Rcp_StaticDnsRule](_rcp___static_dns_rule.md) \* [staticDnsRule](_rcp___dns_rule.md#a3a84de8e04f9875303db8047fe7461c5) | staticDnsRule：静态DNS规则。 |
| [Rcp_DynamicDnsRuleFunction](remote-communication-overview.md#gad0ace0c83dd20972b34ff1538700eab3) [dynamicDnsRule](_rcp___dns_rule.md#a6609c6f2fb05f16974b745b6738d1448) | dynamicDnsRule：动态DNS规则。 |
| } **data** | data中使用的数据由type进行区分。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### dnsServers

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_DnsServers* Rcp_DnsRule::dnsServers
```

**描述**

DNS服务器。

### dynamicDnsRule

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_DynamicDnsRuleFunction Rcp_DnsRule::dynamicDnsRule
```

**描述**

动态DNS规则。

### staticDnsRule

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_StaticDnsRule* Rcp_DnsRule::staticDnsRule
```

**描述**

静态DNS规则。

### type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```rust
1. Rcp_DnsRuleType Rcp_DnsRule::type
```

**描述**

表示union中使用的数据类型。
