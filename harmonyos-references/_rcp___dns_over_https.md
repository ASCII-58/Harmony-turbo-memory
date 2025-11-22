---
title: Rcp_DnsOverHttps-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___dns_over_https
generated: '2025-10-18 11:46:23'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

HTTPS上的DNS配置如果设置，则首选由DOH dns服务器解析的地址。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const char \* [url](_rcp___dns_over_https.md#a0fc9b58ce0b550bc7dc5b5b1bbacb69d) | DOH服务器的URL。 |
| bool [skipCertificatesValidation](_rcp___dns_over_https.md#acb53e2ac8bdc62816a7046c8d40d6173) | 判断是否跳过证书验证。默认值为false。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### skipCertificatesValidation

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_DnsOverHttps::skipCertificatesValidation
```

**描述**

判断是否跳过证书验证。默认值为false。

### url

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char* Rcp_DnsOverHttps::url
```

**描述**

DOH服务器的URL。
