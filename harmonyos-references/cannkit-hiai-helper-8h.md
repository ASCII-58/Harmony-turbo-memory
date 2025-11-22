---
title: hiai_helper.h-头文件-头文件和结构体-C API-CANN Kit（CANN 服务）-AI - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cannkit-hiai-helper-8h
generated: '2025-10-18 19:01:34'
---

## 概述

支持设备PhonePC/2in1TabletTV

查询CANN Kit版本以及检查模型支持情况的接口。

**库：** libhiai_foundation.so

**系统能力：** SystemCapability.AI.HiAIFoundation

**起始版本：** 4.1.0(11)

**相关模块：**[CANN](cannkit.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 枚举

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [HiAI_Compatibility](cannkit.md#hiai_compatibility) {  HIAI_COMPATIBILITY_COMPATIBLE = 0,  HIAI_COMPATIBILITY_INCOMPATIBLE = 1  } | 编译后模型兼容性结果。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| const char \* [HMS_HiAI_GetVersion](cannkit.md#hms_hiai_getversion) (void) | 获取CANN Kit版本号。 |
| [HiAI_Compatibility](cannkit.md#hiai_compatibility) [HMS_HiAICompatibility_CheckFromFile](cannkit.md#hms_hiaicompatibility_checkfromfile) (const char \*file) | 查询编译后储存在文件中的模型的兼容性。 若发生不兼容情况，建议重新编译模型。 |
| [HiAI_Compatibility](cannkit.md#hiai_compatibility) [HMS_HiAICompatibility_CheckFromBuffer](cannkit.md#hms_hiaicompatibility_checkfrombuffer) (const void \*data, size_t size) | 查询编译后储存在内存中的模型的兼容性。 若发生不兼容情况，建议重新编译模型。 |
