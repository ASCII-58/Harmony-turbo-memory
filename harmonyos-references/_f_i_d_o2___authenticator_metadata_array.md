---
title: FIDO2_AuthenticatorMetadataArray-结构体-头文件和结构体-C API-Online Authentication Kit（在线认证服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___authenticator_metadata_array
generated: '2025-10-18 11:17:00'
---

## 概述

支持设备PhonePC/2in1Tablet

描述支持的认证器数组。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| uint32_t [number](_f_i_d_o2___authenticator_metadata_array.md#a7c651eca3b7f544a7b233fcb23ab8717) | 认证器数目。 |
| [FIDO2_AuthenticatorMetadata](_f_i_d_o2___authenticator_metadata.md) \* [authenticators](_f_i_d_o2___authenticator_metadata_array.md#a25670f7508e2a20f0c72519db28c5c59) | 认证器支持的扩展。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### authenticators

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AuthenticatorMetadata* FIDO2_AuthenticatorMetadataArray::authenticators
```

**描述**

认证器支持的扩展。

### number

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t FIDO2_AuthenticatorMetadataArray::number
```

**描述**

认证器数目。
