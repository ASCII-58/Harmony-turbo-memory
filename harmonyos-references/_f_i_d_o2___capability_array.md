---
title: FIDO2_CapabilityArray-结构体-头文件和结构体-C API-Online Authentication Kit（在线认证服务）-安全-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___capability_array
generated: '2025-10-18 11:17:33'
---
## 概述

支持设备PhonePC/2in1Tablet

描述能力数组。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2](passkey.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称                                                                                                                                                                                                                                                     | 描述         |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| uint32_t[number](_f_i_d_o2___capability_array.md#a76a1441a6186306388f5008c4e6a3c1c)                                                                                                          | 能力的数量。 |
| [FIDO2_Capability](_f_i_d_o2___capability.md) \* [capability](_f_i_d_o2___capability_array.md#ab0bdcdf4d5eb6f72906334316629193c) | 能力的数组。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### capability

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. FIDO2_Capability* FIDO2_CapabilityArray::capability
```

  **描述**

能力数组。

### number

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t FIDO2_CapabilityArray::number
```

**描述**

能力数组长度。
