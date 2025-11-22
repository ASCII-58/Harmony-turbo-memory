---
title: NetConn_ConnectionProperties-结构体-C API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-netconnection-netconn-connectionproperties
generated: '2025-10-18 11:35:59'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

网络连接信息。

**起始版本：** 11

**相关模块：** [NetConnection](capi-netconnection.md)

**所在头文件：** [net_connection_type.h](capi-net-connection-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char ifaceName[[NETCONN_MAX_STR_LEN]](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-connection-type-h#宏定义) | 网络接口的名称。 |
| char domain[[NETCONN_MAX_STR_LEN]](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-connection-type-h#宏定义) | 网络连接的域名信息。 |
| char tcpBufferSizes[[NETCONN_MAX_STR_LEN]](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-connection-type-h#宏定义) | TCP缓冲区大小。 |
| uint16_t mtu | MTU。 |
| [NetConn_NetAddr](capi-netconnection-netconn-netaddr.md) netAddrList[[NETCONN_MAX_ADDR_SIZE]](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-connection-type-h#宏定义) | 地址列表。 |
| int32_t netAddrListSize | 地址列表的实际size。 |
| [NetConn_NetAddr](capi-netconnection-netconn-netaddr.md) dnsList[[NETCONN_MAX_ADDR_SIZE]](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-connection-type-h#宏定义) | DNS列表。 |
| int32_t dnsListSize | DNS列表的实际size。 |
| [NetConn_Route](capi-netconnection-netconn-route.md) routeList[[NETCONN_MAX_ROUTE_SIZE]](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-connection-type-h#宏定义) | 路由列表。 |
| int32_t routeListSize | 路由列表的实际大小。 |
| [NetConn_HttpProxy](capi-netconnection-netconn-httpproxy.md) httpProxy | HTTP代理信息。 |
