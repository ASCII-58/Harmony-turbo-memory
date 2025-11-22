---
title: Http_CustomProxy-结构体-C API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-netstack-http-customproxy
generated: '2025-10-18 11:38:33'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

用户自定义代理配置。

**起始版本：** 20

**相关模块：** [netstack](capi-netstack.md)

**所在头文件：** [net_http_type.h](capi-net-http-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const char \*host | 代理服务器主机名， 如果没有显式设置端口，端口将默认为1080。 |
| int32_t port | 主机端口。取值范围[0, 65535]。 |
| const char \*exclusionLists | 不使用代理的主机名列表，主机名支持域名、IP地址以及通配符形式。 |
