---
title: Rcp_ServerAuthentication-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___server_authentication
generated: '2025-10-18 11:49:13'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

服务器身份验证。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_Credential](_rcp___credential.md) [credential](_rcp___server_authentication.md#a01fbe231a7a2302e66e9582d617ef73b) | 服务器的凭据。 |
| [Rcp_AuthenticationType](remote-communication-overview.md#gaa1b9ec2bd61b2c95492f45eb0a447bff) [authenticationType](_rcp___server_authentication.md#accd28314a33f1ded057b40e33322292a) | 服务器的身份验证类型。如果未设置，请与服务器协商。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### authenticationType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_AuthenticationType Rcp_ServerAuthentication::authenticationType
```

**描述**

服务器的身份验证类型。如果未设置，请与服务器协商。

### credential

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Credential Rcp_ServerAuthentication::credential
```

**描述**

服务器的凭据。
