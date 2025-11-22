---
title: net_ssl_c_type.h-头文件-C API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-net-ssl-c-type-h
generated: '2025-10-18 11:34:40'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义SSL/TLS证书链校验模块的C接口需要的数据结构。

**引用文件：** <network/netstack/net_ssl/net_ssl_c_type.h>

**库：** libnet_ssl.so

**系统能力：** SystemCapability.Communication.NetStack

**起始版本：** 11

**相关模块：** [netstack](capi-netstack.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [NetStack_CertBlob](capi-netstack-netstack-certblob.md) | - | 证书数据结构体。 |
| [NetStack_CertificatePinning](capi-netstack-netstack-certificatepinning.md) | NetStack_CertificatePinning | 定义证书锁定信息。 |
| [NetStack_Certificates](capi-netstack-netstack-certificates.md) | NetStack_Certificates | 定义证书信息。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [NetStack_CertType](capi-net-ssl-c-type-h.md#netstack_certtype) | - | 证书类型枚举。 |
| [NetStack_CertificatePinningKind](capi-net-ssl-c-type-h.md#netstack_certificatepinningkind) | NetStack_CertificatePinningKind | 定义证书锁定类型枚举。 |
| [NetStack_HashAlgorithm](capi-net-ssl-c-type-h.md#netstack_hashalgorithm) | NetStack_HashAlgorithm | 定义哈希算法。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### NetStack_CertType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetStack_CertType
```

**描述**

证书类型枚举。

**起始版本：** 11

| 枚举项 | 描述 |
| --- | --- |
| NETSTACK_CERT_TYPE_PEM = 0 | PEM证书类型 |
| NETSTACK_CERT_TYPE_DER = 1 | DER证书类型 |
| NETSTACK_CERT_TYPE_INVALID | 错误证书类型 |

### NetStack_CertificatePinningKind

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetStack_CertificatePinningKind
```

**描述**

定义证书锁定类型枚举。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| PUBLIC_KEY | 公钥锁定类型 |

### NetStack_HashAlgorithm

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetStack_HashAlgorithm
```

**描述**

定义哈希算法。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| SHA_256 | Sha256 |
