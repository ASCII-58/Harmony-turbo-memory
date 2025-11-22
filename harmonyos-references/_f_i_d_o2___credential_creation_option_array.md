---
title: FIDO2_CredentialCreationOptionArray-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___credential_creation_option_array
generated: '2025-10-18 11:17:34'
---

## 概述

支持设备PhonePC/2in1Tablet

认证凭据的附加参数数组。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| uint32_t [pubKeyCredParamNum](_f_i_d_o2___credential_creation_option_array.md#a06e70ab9f71fb6291e9b3df957a2ae17) | PubKeyCredParam参数数目。 |
| [FIDO2_PublicKeyCredentialParameters](_f_i_d_o2___public_key_credential_parameters.md) \* [pubKeyCredParams](_f_i_d_o2___credential_creation_option_array.md#ab17a90ca7b76e6bca3cde9e18ce1f774) | 认证凭据的附加参数。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### pubKeyCredParamNum

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t FIDO2_CredentialCreationOptionArray::pubKeyCredParamNum
```

**描述**

PubKeyCredParam参数数目。

### pubKeyCredParams

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialParameters* FIDO2_CredentialCreationOptionArray::pubKeyCredParams
```

**描述**

认证凭据的附加参数。
