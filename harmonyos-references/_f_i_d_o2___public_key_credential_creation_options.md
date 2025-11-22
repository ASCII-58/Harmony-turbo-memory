---
title: FIDO2_PublicKeyCredentialCreationOptions-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_credential_creation_options
generated: '2025-10-18 11:18:07'
---

## 概述

支持设备PhonePC/2in1Tablet

创建新的认证凭据的选项。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [FIDO2_PublicKeyCredentialRpEntity](_f_i_d_o2___public_key_credential_rp_entity.md) [rp](_f_i_d_o2___public_key_credential_creation_options.md#a73116b439c5f43f84087e894ed664ad1) | 创建新凭据时的依赖方属性。 |
| [FIDO2_PublicKeyCredentialUserEntity](_f_i_d_o2___public_key_credential_user_entity.md) [user](_f_i_d_o2___public_key_credential_creation_options.md#a92cb44322ca7e1007c8736632cd0964b) | 创建新凭据时用户的属性。 |
| [Uint8Buff](_uint8_buff.md) [challenge](_f_i_d_o2___public_key_credential_creation_options.md#aeba2a19abf19398c6d4292e3f144ab94) | 挑战值。 |
| [FIDO2_CredentialCreationOptionArray](_f_i_d_o2___credential_creation_option_array.md) [pubKeyCredParams](_f_i_d_o2___public_key_credential_creation_options.md#aee42ffb77c2581dcc04b49fd0fcc8f41) | 认证凭据的附加参数数组。 |
| uint32_t [timeout](_f_i_d_o2___public_key_credential_creation_options.md#afc2e551c307244eb5ac213e0cad9e2ac) | 注册操作最长时间，单位为毫秒。默认为300000（5分钟）。可选。 |
| [FIDO2_PublicKeyCredentialDescriptorArray](_f_i_d_o2___public_key_credential_descriptor_array.md) [excludeCredentials](_f_i_d_o2___public_key_credential_creation_options.md#ae5ada7403f89bbe3d9e1c8e09c6c8a5e) | FIDO服务器已注册的凭据列表。默认值为[]。可选。 |
| [FIDO2_AuthenticatorSelectionCriteria](_f_i_d_o2___authenticator_selection_criteria.md) [authenticatorSelection](_f_i_d_o2___public_key_credential_creation_options.md#a7eef9101b8235fc4ef31e22cb7f43af9) | 身份认证器相关配置项。 |
| [FIDO2_PublicKeyCredentialHintArray](_f_i_d_o2___public_key_credential_hint_array.md) [hints](_f_i_d_o2___public_key_credential_creation_options.md#a5ca0d3727ad8d0b262af8592b2a5bbbb) | 认证方式指示。默认值为[]。可选。 |
| [FIDO2_AttestationConveyancePreference](passkey.md#ga1e33947b822678781f03c849ade9f45f) [attestation](_f_i_d_o2___public_key_credential_creation_options.md#a7f6d16e60e5fc64bb54a3299a975e539) | 凭据传递首选项。默认值为none，可选。 |
| [FIDO2_AttestationFormatsArray](_f_i_d_o2___attestation_formats_array.md) [attestationFormats](_f_i_d_o2___public_key_credential_creation_options.md#a94e9ebb712dd404ac3807bc52549d6dd) | 依赖方可以使用此选项指定有关认证方使用的证明声明格式的偏好。默认值为[]。 |
| char \* [extensions](_f_i_d_o2___public_key_credential_creation_options.md#acbb159628fcd36243f29b10d4d04449d) | 扩展名必须是表示Map<string, Object>对象的JSON字符串。默认空。可选。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### attestation

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AttestationConveyancePreference FIDO2_PublicKeyCredentialCreationOptions::attestation
```

**描述**

凭据传递首选项。默认值为none，可选。

### attestationFormats

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AttestationFormatsArray FIDO2_PublicKeyCredentialCreationOptions::attestationFormats
```

**描述**

依赖方可以使用此选项指定有关认证方使用的证明声明格式的偏好。默认值为[]。

### authenticatorSelection

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AuthenticatorSelectionCriteria FIDO2_PublicKeyCredentialCreationOptions::authenticatorSelection
```

**描述**

身份认证器相关配置项。

### challenge

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_PublicKeyCredentialCreationOptions::challenge
```

**描述**

挑战。

### excludeCredentials

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialDescriptorArray FIDO2_PublicKeyCredentialCreationOptions::excludeCredentials
```

**描述**

FIDO服务器已注册的凭据列表。默认值为[]。可选。

### extensions

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* FIDO2_PublicKeyCredentialCreationOptions::extensions
```

**描述**

扩展名必须是表示Map<string, Object>对象的JSON字符串。可选。

### hints

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialHintArray FIDO2_PublicKeyCredentialCreationOptions::hints
```

**描述**

认证方式指示。默认值为[]。可选。

### pubKeyCredParams

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_CredentialCreationOptionArray FIDO2_PublicKeyCredentialCreationOptions::pubKeyCredParams
```

**描述**

认证凭据的附加参数数组。

### rp

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialRpEntity FIDO2_PublicKeyCredentialCreationOptions::rp
```

**描述**

创建新凭据时的依赖方属性。

### timeout

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t FIDO2_PublicKeyCredentialCreationOptions::timeout
```

**描述**

注册操作最长时间，单位为毫秒。可选。

### user

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialUserEntity FIDO2_PublicKeyCredentialCreationOptions::user
```

**描述**

创建新凭据时用户的属性。
