---
title: FIDO2_PublicKeyCredentialHintArray-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_credential_hint_array
generated: '2025-10-18 11:18:34'
---

## 概述

支持设备PhonePC/2in1Tablet

认证方式指示数组。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| uint32_t [hintNum](_f_i_d_o2___public_key_credential_hint_array.md#a246f153f4da878f2cafe8c8c6cb13b50) | 认证方式指示数目。 |
| [FIDO2_PublicKeyCredentialHint](passkey.md#gab7b1367ea48debe767ae103f8ac9e96c) \* [hints](_f_i_d_o2___public_key_credential_hint_array.md#afab2c10a892afca1908947135f8b6fd6) | 认证方式指示列表。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### hintNum

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t FIDO2_PublicKeyCredentialHintArray::hintNum
```

**描述**

认证方式指示数目。

### hints

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_PublicKeyCredentialHint* FIDO2_PublicKeyCredentialHintArray::hints
```

**描述**

认证方式指示列表。
