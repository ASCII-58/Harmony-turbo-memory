---
title: Rcp_SecurityConfiguration-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___security_configuration
generated: '2025-10-18 11:49:12'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

请求的安全配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_RemoteValidationType](remote-communication-overview.md#gaf9356aea6a8c2e447efe3cf7fa889b87) [remoteValidationType](_rcp___security_configuration.md#a2b5f2905c3e2f904ec9b2820ae39f367) | 远端认证方法类型。 |
| [Rcp_CertificateAuthority](_rcp___certificate_authority.md) [certificateAuthority](_rcp___security_configuration.md#a341651044da2a76bbb5eb9126b49b709) | 用于验证远程服务器标识的证书颁发机构（CA）。默认值为“system”，如果未设置此字段，将使用system CA验证远程服务器的标识。 |
| [Rcp_ClientCertificate](_rcp___client_certificate.md) [certificate](_rcp___security_configuration.md#aed7e691dbb64dcfbd4935eced4099de6) | 发送到远程服务器的客户端证书，远程服务器将使用它来验证客户端的标识。 |
| [Rcp_ServerAuthentication](_rcp___server_authentication.md) [serverAuthentication](_rcp___security_configuration.md#a9e6d74aa37d2118852bf780075d466c0) | 服务器身份验证设置。默认情况下不进行身份验证。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### certificate

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_ClientCertificate Rcp_SecurityConfiguration::certificate
```

**描述**

发送到远程服务器的客户端证书，远程服务器将使用它来验证客户端的标识。

### certificateAuthority

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_CertificateAuthority Rcp_SecurityConfiguration::certificateAuthority
```

**描述**

用于验证远程服务器标识的证书颁发机构（CA）。默认值为“system”，如果未设置此字段，将使用system CA验证远程服务器的标识。

### remoteValidationType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_RemoteValidationType Rcp_SecurityConfiguration::remoteValidationType
```

**描述**

远端认证方法类型。

### serverAuthentication

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_ServerAuthentication Rcp_SecurityConfiguration::serverAuthentication
```

**描述**

服务器身份验证设置。默认情况下不进行身份验证。
