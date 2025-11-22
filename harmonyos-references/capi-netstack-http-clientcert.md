---
title: Http_ClientCert-结构体-C API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-netstack-http-clientcert
generated: '2025-10-18 11:38:13'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

发送到服务端的客户端证书配置，服务端将通过客户端证书校验客户端身份。

**起始版本：** 20

**相关模块：** [netstack](capi-netstack.md)

**所在头文件：** [net_http_type.h](capi-net-http-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char \*certPath | 证书路径。 |
| [Http_CertType](capi-net-http-type-h.md#http_certtype) type | 证书类型，默认是PEM，参考[Http_CertType](capi-net-http-type-h.md#http_certtype)。 |
| char \*keyPath | 证书密钥的路径。 |
| char \*keyPassword | 证书密钥的密码。 |
