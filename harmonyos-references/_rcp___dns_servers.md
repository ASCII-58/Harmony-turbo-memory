---
title: Rcp_DnsServers-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___dns_servers
generated: '2025-10-18 11:46:27'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

DNS服务器。[Rcp_DnsConfiguration.dnsRules](_rcp___dns_configuration.md#ab09aacb68c682d9beea100cae481eaa4)中的类型之一。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_IpAndPort](_rcp___ip_and_port.md) [ipAndPort](_rcp___dns_servers.md#a4cd8b8fb177386081b28758bb0b2f97c) | IP和端口。 |
| struct [Rcp_DnsServers](_rcp___dns_servers.md) \* [next](_rcp___dns_servers.md#a89103c531bba6cd8cf60fd5d30dba8ef) | 链式存储。指向下一个[Rcp_DnsServers](_rcp___dns_servers.md)的指针。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### ipAndPort

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_IpAndPort Rcp_DnsServers::ipAndPort
```

**描述**

IP和端口。

### next

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. struct Rcp_DnsServers* Rcp_DnsServers::next
```

**描述**

链式存储。指向下一个[Rcp_DnsServers](_rcp___dns_servers.md)的指针。
