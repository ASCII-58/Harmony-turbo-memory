---
title: FIDO2_PublicKeyCredentialDescriptor-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_credential_descriptor
generated: '2025-10-18 11:18:10'
---

## 概述

支持设备PhonePC/2in1Tablet

用于注册或认证凭据的参数。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [FIDO2_PublicKeyCredentialType](passkey.md#gaa46edbba8f1162737d26681080eea727) [type](_f_i_d_o2___public_key_credential_descriptor.md#af26b9b07b0b456f01d527439dab91bc7) | 凭证类型。 |
| [Uint8Buff](_uint8_buff.md) [id](_f_i_d_o2___public_key_credential_descriptor.md#a1667f2884a9b3fbc969a80196510fe24) | 凭据标识符。 |
| [FIDO2_AuthenticatorTransportArray](_f_i_d_o2___authenticator_transport_array.md) [transports](_f_i_d_o2___public_key_credential_descriptor.md#a97de56cc6859f743b46c399502460d34) | 定义身份认证器访问类型（USB、NFC、蓝牙）。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### id

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```bash
1. Uint8Buff FIDO2_PublicKeyCredentialDescriptor::id
```

**描述**

凭据标识符。

### transports

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AuthenticatorTransportArray FIDO2_PublicKeyCredentialDescriptor::transports
```

**描述**

定义身份认证器访问类型（USB、NFC、蓝牙）。

### type

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```rust
1. FIDO2_PublicKeyCredentialType FIDO2_PublicKeyCredentialDescriptor::type
```

**描述**

凭证类型。
