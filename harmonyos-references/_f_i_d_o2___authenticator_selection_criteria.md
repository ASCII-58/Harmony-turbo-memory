---
title: FIDO2_AuthenticatorSelectionCriteria-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___authenticator_selection_criteria
generated: '2025-10-18 11:17:04'
---

## 概述

支持设备PhonePC/2in1Tablet

由webAuthn依赖方指定，与认证器有关。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [FIDO2_AuthenticatorAttachment](passkey.md#gaa6aa2fca2e7690e98f6d1d273324e471) [authenticatorAttachment](_f_i_d_o2___authenticator_selection_criteria.md#a5a16c0b91ed4c2391957997fb3e88ef9) | 认证器信息（平台、漫游）。默认值为FIDO2_PLATFORM。可选。 |
| const char \* [residentKey](_f_i_d_o2___authenticator_selection_criteria.md#a589e6893a729673451d1f96de44a5512) | 常驻键。默认空。可选。 |
| bool [requireResidentKey](_f_i_d_o2___authenticator_selection_criteria.md#ad6ce444067958a3a44143642bc091404) | 是否需要常驻键，true代表需要常驻键，false代表不需要。默认值为false。可选。 |
| [FIDO2_UserVerificationRequirement](passkey.md#ga632b7b26c16a519650398ccfc3515f7a) [userVerification](_f_i_d_o2___authenticator_selection_criteria.md#a0344ec93a5f4544e6bbc0a2d496c867f) | 用户认证需求枚举。默认值为preferred。可选。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### authenticatorAttachment

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AuthenticatorAttachment FIDO2_AuthenticatorSelectionCriteria::authenticatorAttachment
```

**描述**

认证器信息（平台、漫游）。可选。

### requireResidentKey

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool FIDO2_AuthenticatorSelectionCriteria::requireResidentKey
```

**描述**

是否需要常驻键，true代表需要常驻键，false代表不需要。默认值为false。可选。

### residentKey

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. const char* FIDO2_AuthenticatorSelectionCriteria::residentKey
```

**描述**

常驻键。可选。

### userVerification

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_UserVerificationRequirement FIDO2_AuthenticatorSelectionCriteria::userVerification
```

**描述**

用户认证需求枚举。默认值为preferred。可选。
