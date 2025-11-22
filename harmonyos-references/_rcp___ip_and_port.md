---
title: Rcp_IpAndPort-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___ip_and_port
generated: '2025-10-18 11:47:39'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

该接口用在[Rcp_DnsServers](_rcp___dns_servers.md)中，表示一个DNS服务器的地址和端口。

**起始版本：** 5.0.0(12)

**相关模块：**[RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char [ip](_rcp___ip_and_port.md#ab94eb927a982d2e062cbb4266d1f5425) [[RCP_IP_MAX_LEN](remote-communication-overview.md#gaedd78171e1671e9ec89b59ecf6e96730)] | IPv4或IPv6地址。 |
| uint16_t [port](_rcp___ip_and_port.md#acde1a98de31e0b6bcc636efd60bda511) | 表示端口。取值范围：[0, 65535]。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### ip

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cangjie
1. char Rcp_IpAndPort::ip[RCP_IP_MAX_LEN]
```

**描述**

IPv4或IPv6地址。

### port

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. uint16_t Rcp_IpAndPort::port
```

**描述**

表示端口。取值范围：[0, 65535]。
