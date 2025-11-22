---
title: FIDO2_AuthenticatorAttestationResponse-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___authenticator_attestation_response
generated: '2025-10-18 11:16:44'
---

## 概述

支持设备PhonePC/2in1Tablet

认证器声明响应。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [Uint8Buff](_uint8_buff.md) [attestationObject](_f_i_d_o2___authenticator_attestation_response.md#a3e876d044501dcc3fb3f0433d7c2766b) | 声明对象。 |
| [Uint8Buff](_uint8_buff.md) [clientDataJson](_f_i_d_o2___authenticator_attestation_response.md#ab0b05a7e50e252583481e8b47404bd00) | 获取客户端数据，表示WebAuthn依赖方和客户端的上下文绑定，包含类型、挑战值及源等数据。 |
| [Uint8Buff](_uint8_buff.md) [publicKey](_f_i_d_o2___authenticator_attestation_response.md#a9479186904add89fc9a5cac11b4b64cd) | publicKey凭证请求的选项，字节流。 |
| [Uint8Buff](_uint8_buff.md) [authenticatorData](_f_i_d_o2___authenticator_attestation_response.md#ab9d09b1672f4690d8246200e8ce0d2ab) | 认证器数据，字节流。 |
| [FIDO2_Algorithm](passkey.md#ga27cd96fc7f972c4cd8cfe4d92737920a) [publicKeyAlgorithm](_f_i_d_o2___authenticator_attestation_response.md#a283dce979858a43e0185bb17d8e4ab32) | 密码算法。 |
| [FIDO2_AuthenticatorTransportArray](_f_i_d_o2___authenticator_transport_array.md) [transports](_f_i_d_o2___authenticator_attestation_response.md#a152f995f69179b1067d32cd2cabfadde) | 定义身份认证器访问类型（USB、NFC、蓝牙）。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### attestationObject

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_AuthenticatorAttestationResponse::attestationObject
```

**描述**

声明对象。

### authenticatorData

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_AuthenticatorAttestationResponse::authenticatorData
```

**描述**

认证器数据，字节流。

### clientDataJson

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_AuthenticatorAttestationResponse::clientDataJson
```

**描述**

获取客户端数据，表示WebAuthn依赖方和客户端的上下文绑定，包含类型、挑战值及源等数据。

### publicKey

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_AuthenticatorAttestationResponse::publicKey
```

**描述**

publicKey凭证请求的选项，字节流。

### publicKeyAlgorithm

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_Algorithm FIDO2_AuthenticatorAttestationResponse::publicKeyAlgorithm
```

**描述**

密码算法。

### transports

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AuthenticatorTransportArray FIDO2_AuthenticatorAttestationResponse::transports
```

**描述**

定义身份认证器访问类型（USB、NFC、蓝牙）。
