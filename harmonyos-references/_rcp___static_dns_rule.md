---
title: Rcp_StaticDnsRule-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___static_dns_rule
generated: '2025-10-18 11:49:42'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

静态DNS规则。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_StaticDnsRuleItem](_rcp___static_dns_rule_item.md) [staticDnsRule](_rcp___static_dns_rule.md#a614d54045bd4f35aa4b35206a5d16709) | 单个静态DNS规则。 |
| struct [Rcp_StaticDnsRule](_rcp___static_dns_rule.md) \* [next](_rcp___static_dns_rule.md#a892fbba45d597be89398929e8936b027) | 链式存储。指向下一个[Rcp_StaticDnsRule](_rcp___static_dns_rule.md)的指针。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_StaticDnsRule* Rcp_StaticDnsRule::next
```

**描述**

链式存储。指向下一个[Rcp_StaticDnsRule](_rcp___static_dns_rule.md)的指针。

### staticDnsRule

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_StaticDnsRuleItem Rcp_StaticDnsRule::staticDnsRule
```

**描述**

单个静态DNS规则。
