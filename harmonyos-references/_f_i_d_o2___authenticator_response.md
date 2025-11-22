---
title: FIDO2_AuthenticatorResponse-结构体-头文件和结构体-C API-Online Authentication Kit（在线认证服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___authenticator_response
generated: '2025-10-18 11:17:01'
---

## 概述

支持设备PhonePC/2in1Tablet

定义获取认证器断言响应的结构体。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [Uint8Buff](_uint8_buff.md) [authenticatorData](_f_i_d_o2___authenticator_response.md#a4885e9778d931bf68044939fe6a9b895) | 身份认证器数据。 |
| [Uint8Buff](_uint8_buff.md) [signature](_f_i_d_o2___authenticator_response.md#ad51a95561a84021c8bb2bd5070ca07ec) | 签名。 |
| [Uint8Buff](_uint8_buff.md) [userHandle](_f_i_d_o2___authenticator_response.md#a09d4f78982031d057d0235ca225a137e) | 用户句柄（用户ID）。可选。 |
| [Uint8Buff](_uint8_buff.md) [clientDataJson](_f_i_d_o2___authenticator_response.md#aa98421c9febb5f460cbe4c9b9420cc69) | 获取客户端数据，表示WebAuthn依赖方和客户端的上下文绑定，包含类型、挑战值及源等数据。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### authenticatorData

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_AuthenticatorResponse::authenticatorData
```

**描述**

身份认证器数据。

### clientDataJson

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_AuthenticatorResponse::clientDataJson
```

**描述**

获取客户端数据，表示WebAuthn依赖方和客户端的上下文绑定，包含类型、挑战值及源等数据。

### signature

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_AuthenticatorResponse::signature
```

**描述**

签名。

### userHandle

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Uint8Buff FIDO2_AuthenticatorResponse::userHandle
```

**描述**

用户句柄。可选。
