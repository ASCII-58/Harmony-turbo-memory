---
title: FIDO2_PublicKeyCredentialDescriptorArray-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_credential_descriptor_array
generated: '2025-10-18 11:18:22'
---

## 概述

支持设备PhonePC/2in1Tablet

PublicKey凭证描述符数组。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| uint32_t [allowCredentiallNum](_f_i_d_o2___public_key_credential_descriptor_array.md#a1085b6c76d592a26a86e2502d44312e3) | 允许凭证数目。 |
| [FIDO2_PublicKeyCredentialDescriptor](_f_i_d_o2___public_key_credential_descriptor.md) \* [allowCredentials](_f_i_d_o2___public_key_credential_descriptor_array.md#aaccb43d445bbaacfabcd5d9a37152c3f) | 认证凭据的附加参数列表。默认值为[]。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### allowCredentiallNum

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t FIDO2_PublicKeyCredentialDescriptorArray::allowCredentiallNum
```

**描述**

允许凭证数目。

### allowCredentials

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialDescriptor* FIDO2_PublicKeyCredentialDescriptorArray::allowCredentials
```

**描述**

认证凭据的附加参数列表。默认值为[]。
