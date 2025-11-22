---
title: Http_Request-结构体-C API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-netstack-http-request
generated: '2025-10-18 11:39:06'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

HTTP请求结构体。

**起始版本：** 20

**相关模块：** [netstack](capi-netstack.md)

**所在头文件：** [net_http_type.h](capi-net-http-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| uint32_t requestId | HTTP请求的Id。 |
| char \*url | HTTP请求的URL。 |
| [Http_RequestOptions](capi-netstack-http-requestoptions.md) \*options | HTTP请求配置，指向Http_RequestOptions的指针，参考[Http_RequestOptions](capi-netstack-http-requestoptions.md)。 |
