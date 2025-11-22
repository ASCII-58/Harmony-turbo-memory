---
title: FIDO2_AuthenticatorMetadata-结构体-头文件和结构体-C API-Online Authentication Kit（在线认证服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___authenticator_metadata
generated: '2025-10-18 11:16:55'
---

## 概述

支持设备PhonePC/2in1Tablet

认证器元数据。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [Uint8Buff](_uint8_buff.md) [aaguid](_f_i_d_o2___authenticator_metadata.md#a69443cd171e66c315384775a12ef5528) | 认证器的aaguid。 |
| [FIDO2_Uvm](passkey.md#ga60fda18b064802349b186de072b43e98) [uvm](_f_i_d_o2___authenticator_metadata.md#af352363afd660f220c988b515fd0bba5) | 支持的认证器类型。 |
| bool [isAvailable](_f_i_d_o2___authenticator_metadata.md#a9918ca9079143bbd93a5f977223a0421) | 认证器是否可用。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### aaguid

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_AuthenticatorMetadata::aaguid
```

**描述**

认证器的aaguid.

### isAvailable

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool FIDO2_AuthenticatorMetadata::isAvailable
```

**描述**

认证器是否可用。如果返回true，则表示认证器可用；返回false，表示认证器不可用。

### uvm

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_Uvm FIDO2_AuthenticatorMetadata::uvm
```

**描述**

支持的认证器类型。
