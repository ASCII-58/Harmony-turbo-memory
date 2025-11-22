---
title: FIDO2_PublicKeyCredentialUserEntity-结构体-头文件和结构体-C API-Online Authentication
  Kit（在线认证服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_credential_user_entity
generated: '2025-10-18 11:18:56'
---

## 概述

支持设备PhonePC/2in1Tablet

创建新凭据时用户的属性。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [Uint8Buff](_uint8_buff.md) [id](_f_i_d_o2___public_key_credential_user_entity.md#a89acdc47998ced27b3e55b7f99c90797) | 凭据的标识符。 |
| char \* [displayName](_f_i_d_o2___public_key_credential_user_entity.md#af3d18ba7f46b81ffe1d54660c0cfe4be) | 前台显示的用户名。 |
| char \* [name](_f_i_d_o2___public_key_credential_user_entity.md#ae25422337bd8154afbfc7272698f3978) | 用户名。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### displayName

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* FIDO2_PublicKeyCredentialUserEntity::displayName
```

**描述**

前台显示的用户名。

### id

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```bash
1. Uint8Buff FIDO2_PublicKeyCredentialUserEntity::id
```

**描述**

凭据的标识符。

### name

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* FIDO2_PublicKeyCredentialUserEntity::name
```

**描述**

用户名。
