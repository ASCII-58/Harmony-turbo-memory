---
title: JSVM_CallbackStruct-结构体-C API-公共基础能力 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-jsvm-jsvm-callbackstruct
generated: '2025-10-18 19:09:42'
---

## 概述

支持设备PhonePC/2in1TabletWearable

用户提供的Native回调函数的指针和数据，这些函数通过JSVM-API接口暴露给JavaScript。

**起始版本：** 11

**相关模块：** [JSVM](capi-jsvm.md)

**所在头文件：** [jsvm_types.h](capi-jsvm-types-h.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 成员变量

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| void\* data | 用户提供的Native回调函数的数据。 |

### 成员函数

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| [JSVM_Value(JSVM_CDECL\* callback)(JSVM_Env env,JSVM_CallbackInfo info)](capi-jsvm-jsvm-callbackstruct.md#callback) | 用户提供的Native回调函数的指针。 |

## 成员函数说明

支持设备PhonePC/2in1TabletWearable

### callback()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. JSVM_Value(JSVM_CDECL* callback)(JSVM_Env env,JSVM_CallbackInfo info)
```

**描述**

用户提供的Native回调函数的指针。
