---
title: WebSocket_Header-结构体-C API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-netstack-websocket-header
generated: '2025-10-18 11:37:40'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

websocket客户端增加header头的链表节点。

**起始版本：** 11

**相关模块：** [netstack](capi-netstack.md)

**所在头文件：** [net_websocket_type.h](capi-net-websocket-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const char \*fieldName | Header头的字段名。 |
| const char \*fieldValue | Header头的字段内容。 |
| struct [WebSocket_Header](capi-netstack-websocket-header.md) \*next | header头链表的next指针。 |
