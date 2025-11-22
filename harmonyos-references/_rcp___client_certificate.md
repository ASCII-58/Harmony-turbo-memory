---
title: Rcp_ClientCertificate-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___client_certificate
generated: '2025-10-18 11:45:20'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

发送到远程服务器的客户端证书，远程服务器将使用它来验证客户端的标识。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char \* [content](_rcp___client_certificate.md#aa6630a26570a25349dab3e9280f782b9) | 客户端证书内容。它应采用“PEM”、“DER”或“P12”格式。 |
| char \* [filePath](_rcp___client_certificate.md#a8d7f4b03387823946edd84952772998b) | 客户端证书的路径。文件的格式应为“PEM”、“DER”或“P12”格式。 |
| char \* [key](_rcp___client_certificate.md#ac6d5c955c1cfeefc9a70cf45131ad25f) | 客户端证书私钥的文件名。 |
| char \* [keyPassword](_rcp___client_certificate.md#a05de541cd1c59f9f0bd1305ebc11a56a) | 客户端证书私钥的密码。 |
| [Rcp_CertType](remote-communication-overview.md#ga4f79c1d41b9c586d99f1c22ed81b9aee) [type](_rcp___client_certificate.md#a50eedad042bd9de8ef3c5dad02af78af) | 客户端证书类型。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### content

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ClientCertificate::content
```

**描述**

客户端证书内容。它应采用“PEM”、“DER”或“P12”格式。

### filePath

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ClientCertificate::filePath
```

**描述**

客户端证书的路径。文件的格式应为“PEM”、“DER”或“P12”格式。

### key

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ClientCertificate::key
```

**描述**

客户端证书私钥的文件名。

### keyPassword

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_ClientCertificate::keyPassword
```

**描述**

客户端证书私钥的密码。

### type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```rust
1. Rcp_CertType Rcp_ClientCertificate::type
```

**描述**

客户端证书类型。
