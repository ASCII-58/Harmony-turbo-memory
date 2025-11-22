---
title: OH_Huks_Param-结构体-C API-Universal Keystore Kit（密钥管理服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hukstypeapi-oh-huks-param
generated: '2025-10-18 11:21:56'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义参数集中的参数结构体类型。

**起始版本：** 9

**相关模块：** [HuksTypeApi](capi-hukstypeapi.md)

**所在头文件：** [native_huks_type.h](capi-native-huks-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| uint32_t tag | 标签值。 |
| union {  bool boolParam  int32_t int32Param  uint32_t uint32Param  uint64_t uint64Param  [struct OH_Huks_Blob](capi-hukstypeapi-oh-huks-blob.md) blob  } | boolParam：bool型参数。  int32Param：int32_t型参数。  uint32Param：uint32_t型参数。  uint64Param：uint64_t型参数。  blob：OH_Huks_Blob型参数。 |
