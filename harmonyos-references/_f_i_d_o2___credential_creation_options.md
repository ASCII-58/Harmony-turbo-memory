---
title: FIDO2_CredentialCreationOptions-结构体-头文件和结构体-C API-Online Authentication Kit（在线认证服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___credential_creation_options
generated: '2025-10-18 11:17:37'
---

## 概述

支持设备PhonePC/2in1Tablet

凭据请求的选项。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [FIDO2_CredentialMediationRequirement](passkey.md#ga16035d1941d25a1ea71203ad72809b93) [mediation](_f_i_d_o2___credential_creation_options.md#a1babc47c84516dac68c018057b33a23b) | 该操作是否需要用户参与。 |
| [FIDO2_PublicKeyCredentialCreationOptions](_f_i_d_o2___public_key_credential_creation_options.md) [publicKey](_f_i_d_o2___credential_creation_options.md#ab70a2bf85546ec37e7fb7ac0c9d82635) | publicKey凭证请求的选项。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### mediation

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_CredentialMediationRequirement FIDO2_CredentialCreationOptions::mediation
```

**描述**

操作是否需要用户参与。

### publicKey

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialCreationOptions FIDO2_CredentialCreationOptions::publicKey
```

**描述**

publicKey凭证请求的选项。
