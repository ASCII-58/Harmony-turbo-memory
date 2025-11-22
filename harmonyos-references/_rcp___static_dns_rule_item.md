---
title: Rcp_StaticDnsRuleItem-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___static_dns_rule_item
generated: '2025-10-18 11:49:45'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

描述单个静态DNS规则。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char [host](_rcp___static_dns_rule_item.md#a1d3b3f7dce4d6bc4cca968d9c039d4f0) [[RCP_HOST_MAX_LEN](remote-communication-overview.md#gaf8dd4d8c5c99712c29f29211ad2a76ae)] | 主机名。 |
| uint16_t [port](_rcp___static_dns_rule_item.md#a1171cd3cf4b10f590075fc44b62a6329) | 端口号。范围： [0, 65535]。 |
| [Rcp_IpAddress](_rcp___ip_address.md) \* [ipAddresses](_rcp___static_dns_rule_item.md#a1e201db9dd01adb4c6790dea4fd8b572) | 表示[Rcp_StaticDnsRuleItem.host](_rcp___static_dns_rule_item.md#a1d3b3f7dce4d6bc4cca968d9c039d4f0)对应的IP地址。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### host

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cangjie
1. char Rcp_StaticDnsRuleItem::host[RCP_HOST_MAX_LEN]
```

**描述**

主机名。

### ipAddresses

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_IpAddress* Rcp_StaticDnsRuleItem::ipAddresses
```

**描述**

表示[Rcp_StaticDnsRuleItem.host](_rcp___static_dns_rule_item.md#a1d3b3f7dce4d6bc4cca968d9c039d4f0)对应的IP地址。

### port

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint16_t Rcp_StaticDnsRuleItem::port
```

**描述**

端口号。范围： [0, 65535]。
