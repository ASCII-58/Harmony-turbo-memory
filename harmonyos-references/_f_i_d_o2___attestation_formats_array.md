---
title: FIDO2_AttestationFormatsArray-结构体-头文件和结构体-C API-Online Authentication Kit（在线认证服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___attestation_formats_array
generated: '2025-10-18 11:16:31'
---

## 概述

支持设备PhonePC/2in1Tablet

依赖方的数组可以使用此成员指定一个关于认证方使用的证明语句格式的首选项。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| uint32_t [attestationFormatsNum](_f_i_d_o2___attestation_formats_array.md#a9a5c37c7c8d200a5172cea8211abf188) | PubKeyCredParam个数。 |
| char \*\* [attestationFormats](_f_i_d_o2___attestation_formats_array.md#a892d146b5f52e312bafa619a6eb792fc) | 认证凭据的附加参数列表。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### attestationFormats

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. char** FIDO2_AttestationFormatsArray::attestationFormats
```

**描述**

认证凭据的附加参数列表。

### attestationFormatsNum

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t FIDO2_AttestationFormatsArray::attestationFormatsNum
```

**描述**

认证凭据的附加参数列表长度。
