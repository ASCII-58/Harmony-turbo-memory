---
title: FIDO2_PublicKeyAssertionCredential-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_assertion_credential
generated: '2025-10-18 11:18:01'
---

## 概述

支持设备PhonePC/2in1Tablet

定义获取认证结果结构体。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [Uint8Buff](_uint8_buff.md) [rawId](_f_i_d_o2___public_key_assertion_credential.md#a8adf6d21e094b1cf4b0a1e751014f2a3) | 原始凭据标识符。 |
| const char \* [id](_f_i_d_o2___public_key_assertion_credential.md#ad4fcc71b65296eec9da4fe4d759b1103) | 凭据的标识符。对于每种类型的凭据，标识符的要求都是不同的。 |
| const char \* [type](_f_i_d_o2___public_key_assertion_credential.md#a0bc28b95c86cbecf8818b9d12918ca44) | 该属性以JSON字符串形式，返回对象的接口对象的插槽的值。该插槽用于指定此对象所表示的凭据类型。 |
| [FIDO2_AuthenticatorResponse](_f_i_d_o2___authenticator_response.md) [response](_f_i_d_o2___public_key_assertion_credential.md#a219c84e621a4f6039bbdfa774d33439b) | 认证器断言响应。 |
| [FIDO2_AuthenticatorAttachment](passkey.md#gaa6aa2fca2e7690e98f6d1d273324e471) [authenticatorAttachment](_f_i_d_o2___public_key_assertion_credential.md#ac29d396433f47c6230ccca4fd046dfa1) | 认证器信息（平台、漫游）。默认值为FIDO2_PLATFORM。可选。 |
| [AuthenticationExtensionsClientOutputs](_authentication_extensions_client_outputs.md) [clientExtensionResults](_f_i_d_o2___public_key_assertion_credential.md#a62824d1fe883644cda1960e011fede7c) | 客户端扩展结果。当前版本不支持扩展，因此占位符始终为NULL，必须将clientExtensionResults键对应的值解析为{}。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### authenticatorAttachment

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AuthenticatorAttachment FIDO2_PublicKeyAssertionCredential::authenticatorAttachment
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
1. AuthenticationExtensionsClientOutputs FIDO2_PublicKeyAssertionCredential::clientExtensionResults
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
1. const char* FIDO2_PublicKeyAssertionCredential::id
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
1. Uint8Buff FIDO2_PublicKeyAssertionCredential::rawId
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
1. FIDO2_AuthenticatorResponse FIDO2_PublicKeyAssertionCredential::response
```

**描述**

认证器断言响应。

### type

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```rust
1. const char* FIDO2_PublicKeyAssertionCredential::type
```

**描述**

该属性以JSON字符串形式返回对象的接口对象的插槽的值，该插槽指定此对象所表示的凭据类型。
