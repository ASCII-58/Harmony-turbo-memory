---
title: FIDO2_TokenBinding-结构体-头文件和结构体-C API-Online Authentication Kit（在线认证服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___token_binding
generated: '2025-10-18 11:19:07'
---

## 概述

支持设备PhonePC/2in1Tablet

Token binding协议，用于客户端与依赖方通信。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [FIDO2_TokenBindingStatus](passkey.md#ga3a0c5c93081cd75c8ecd7a1efac8252e) [status](_f_i_d_o2___token_binding.md#a0e1fafe7c82fb1abd4fab1dcf6f047a0) | 客户端的绑定状态。 |
| char \* [id](_f_i_d_o2___token_binding.md#a2991164fd206d98a42ce81e23040623f) | 令牌绑定标识符。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### id

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* FIDO2_TokenBinding::id
```

**描述**

令牌绑定标识符。

### status

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_TokenBindingStatus FIDO2_TokenBinding::status
```

**描述**

客户端的绑定状态。
