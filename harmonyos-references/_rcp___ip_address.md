---
title: Rcp_IpAddress-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___ip_address
generated: '2025-10-18 11:47:33'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

指定静态DNS规则使用的IP地址组。用于[Rcp_StaticDnsRuleItem](_rcp___static_dns_rule_item.md)。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char [ipAddress](_rcp___ip_address.md#a3f54f15797c4c306245e1d5bb282f300) [[RCP_IP_MAX_LEN](remote-communication-overview.md#gaedd78171e1671e9ec89b59ecf6e96730)] | IP地址。 |
| struct [Rcp_IpAddress](_rcp___ip_address.md) \* [next](_rcp___ip_address.md#a73eede3d8fd7459aac9ef1d03512e276) | 链式存储。指向下一个[Rcp_IpAddress](_rcp___ip_address.md)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### ipAddress

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cangjie
1. char Rcp_IpAddress::ipAddress[RCP_IP_MAX_LEN]
```

**描述**

ip地址。

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_IpAddress* Rcp_IpAddress::next
```

**描述**

链式存储。指向下一个[Rcp_IpAddress](_rcp___ip_address.md)。
