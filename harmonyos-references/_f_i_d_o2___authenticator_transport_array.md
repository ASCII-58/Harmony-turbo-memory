---
title: FIDO2_AuthenticatorTransportArray-结构体-头文件和结构体-C API-Online Authentication Kit（在线认证服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___authenticator_transport_array
generated: '2025-10-18 11:17:17'
---

## 概述

支持设备PhonePC/2in1Tablet

认证器传输方式数组。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| uint32_t [transportNum](_f_i_d_o2___authenticator_transport_array.md#acd67a9c618c8f8c40d3cebcdc21922d1) | 传输方式数量。 |
| [FIDO2_AuthenticatorTransport](passkey.md#ga02592e5b749c266e7297333afce03cec) \* [transports](_f_i_d_o2___authenticator_transport_array.md#aa3c4f2f321d482ae32dc3b795ecc2c65) | 定义身份认证器访问类型（USB、NFC、蓝牙）。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### transportNum

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t FIDO2_AuthenticatorTransportArray::transportNum
```

**描述**

传输方式数量。

### transports

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_AuthenticatorTransport* FIDO2_AuthenticatorTransportArray::transports
```

**描述**

定义身份认证器访问类型（USB、NFC、蓝牙）。
