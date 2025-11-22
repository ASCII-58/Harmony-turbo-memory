---
title: FIDO2_PublicKeyAttestationCredential-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_attestation_credential
generated: '2025-10-18 11:18:06'
---

## 概述

支持设备PhonePC/2in1Tablet

定义获取注册结果结构体。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [Uint8Buff](_uint8_buff.md) [rawId](_f_i_d_o2___public_key_attestation_credential.md#abc90a2b565a8e48d6d965ccc27c32445) | 原始凭据标识符。 |
| [FIDO2_AuthenticatorAttestationResponse](_f_i_d_o2___authenticator_attestation_response.md) [response](_f_i_d_o2___public_key_attestation_credential.md#ad1c1c4fd329dc63e5332d26dc404b405) | 认证器证明响应。 |
| [FIDO2_AuthenticatorAttachment](passkey.md#gaa6aa2fca2e7690e98f6d1d273324e471) [authenticatorAttachment](_f_i_d_o2___public_key_attestation_credential.md#ae15ff75bfa90c5c79c8ddbe3cf464366) | 认证器信息（平台、漫游）。默认值为FIDO2_PLATFORM。可选。 |
| const char \* [id](_f_i_d_o2___public_key_attestation_credential.md#afa23550117d766125eca72390af0632e) | 凭据的标识符。对于每种类型的凭据，标识符的要求都是不同的。 |
| const char \* [type](_f_i_d_o2___public_key_attestation_credential.md#a180d55f4eff94208c319c1b5f3d40e20) | 此属性返回对象的接口对象的槽的值，它指定此对象所代表的凭据类型。 |
| [AuthenticationExtensionsClientOutputs](_authentication_extensions_client_outputs.md) [clientExtensionResults](_f_i_d_o2___public_key_attestation_credential.md#aef514f978325f0a09305b10353f8ec3c) | 客户端扩展结果。当前版本不支持扩展，因此占位符始终为NULL，必须将clientExtensionResults键对应的值解析为{}。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### authenticatorAttachment

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AuthenticatorAttachment FIDO2_PublicKeyAttestationCredential::authenticatorAttachment
```

**描述**

认证器信息（平台、漫游）。可选。

### clientExtensionResults

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. AuthenticationExtensionsClientOutputs FIDO2_PublicKeyAttestationCredential::clientExtensionResults
```

**描述**

客户端扩展结果。当前版本不支持扩展，因此占位符始终为NULL，必须将clientExtensionResults键对应的值解析为{}。

### id

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. const char* FIDO2_PublicKeyAttestationCredential::id
```

**描述**

凭据的标识符。对于每种类型的凭据，标识符的要求都是不同的。

### rawId

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_PublicKeyAttestationCredential::rawId
```

**描述**

原始凭据标识符。

### response

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AuthenticatorAttestationResponse FIDO2_PublicKeyAttestationCredential::response
```

**描述**

认证器证明响应。

### type

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```rust
1. const char* FIDO2_PublicKeyAttestationCredential::type
```

**描述**

此属性返回对象的接口对象的槽的值，它指定此对象所代表的凭据类型。
