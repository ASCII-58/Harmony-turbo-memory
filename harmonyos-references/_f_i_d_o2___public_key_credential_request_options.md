---
title: FIDO2_PublicKeyCredentialRequestOptions-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_credential_request_options
generated: '2025-10-18 11:18:40'
---

## 概述

支持设备PhonePC/2in1Tablet

定义通行密钥认证请求参数。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [Uint8Buff](_uint8_buff.md) [challenge](_f_i_d_o2___public_key_credential_request_options.md#a1e9595b070a8f14c84584caac9fe4b12) | 获取挑战值。 |
| uint32_t [timeout](_f_i_d_o2___public_key_credential_request_options.md#af40a180a55e9ec9ccdbdfbc0663fa6a0) | 认证操作最长时间，单位为毫秒。默认为300000（5分钟）。可选。 |
| char \* [rpId](_f_i_d_o2___public_key_credential_request_options.md#af1e1f8a828c88c2baace9cc97e13253d) | 依赖方标识（如域名等）。默认空。可选。 |
| [FIDO2_PublicKeyCredentialDescriptorArray](_f_i_d_o2___public_key_credential_descriptor_array.md) [allowCredentials](_f_i_d_o2___public_key_credential_request_options.md#a8b1b230c4537756fdedfa3d3011efa7f) | 认证凭据的附加参数列表。默认空列表。可选。 |
| [FIDO2_UserVerificationRequirement](passkey.md#ga632b7b26c16a519650398ccfc3515f7a) [userVerification](_f_i_d_o2___public_key_credential_request_options.md#a56ab962fc3732a25608cb0be55b1bc03) | 用户认证需求枚举。默认值为preferred。可选。 |
| [FIDO2_PublicKeyCredentialHintArray](_f_i_d_o2___public_key_credential_hint_array.md) [hints](_f_i_d_o2___public_key_credential_request_options.md#a5397cbbb234b741cbc00b288b289a3a0) | 认证方式指示。默认值为[]。可选。 |
| char \* [extensions](_f_i_d_o2___public_key_credential_request_options.md#ad9695387a2b91111848f47232235e2d3) | 扩展名必须是表示Map<string, Object> object的JSON字符串。默认空。可选。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### allowCredentials

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialDescriptorArray FIDO2_PublicKeyCredentialRequestOptions::allowCredentials
```

**描述**

认证凭据的附加参数列表。可选。

### challenge

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_PublicKeyCredentialRequestOptions::challenge
```

**描述**

获取挑战值。

### extensions

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* FIDO2_PublicKeyCredentialRequestOptions::extensions
```

**描述**

扩展名必须是表示Map<string, Object> object的JSON字符串。可选。

### hints

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialHintArray FIDO2_PublicKeyCredentialRequestOptions::hints
```

**描述**

认证方式指示。默认值为[]。可选。

### rpId

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* FIDO2_PublicKeyCredentialRequestOptions::rpId
```

**描述**

依赖方标识。可选。

### timeout

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t FIDO2_PublicKeyCredentialRequestOptions::timeout
```

**描述**

认证操作最长时间，单位为毫秒。可选。

### userVerification

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_UserVerificationRequirement FIDO2_PublicKeyCredentialRequestOptions::userVerification
```

**描述**

用户认证需求枚举。默认值为preferred。可选。
