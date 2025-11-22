---
title: ddk_types.h-头文件-C API-Driver Development Kit（驱动开发服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-ddk-types-h
generated: '2025-10-18 12:19:19'
---

## 概述

支持设备PC/2in1

提供基础DDK接口所使用的Base DDK类型，宏定义，枚举值和数据结构。

**引用文件：** <ddk/ddk_types.h>

**库：** libddk_base.z.so

**系统能力：** SystemCapability.Driver.DDK.Extension

**起始版本：** 12

**相关模块：** [BaseDdk](capi-baseddk.md)

## 汇总

支持设备PC/2in1

### 结构体

支持设备PC/2in1

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [DDK_Ashmem](capi-baseddk-ddk-ashmem.md) | DDK_Ashmem | 定义通过接口**OH_DDK_CreateAshmem**创建的共享内存，共享内存的缓冲区提供更好的性能。 |

### 枚举

支持设备PC/2in1

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [DDK_RetCode](capi-ddk-types-h.md#ddk_retcode) | DDK_RetCode | 枚举基本DDK中使用的错误代码。 |

## 枚举类型说明

支持设备PC/2in1

### DDK_RetCode

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```cpp
1. enum DDK_RetCode
```

**描述**

枚举基本DDK中使用的错误代码。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| DDK_SUCCESS = 0 | 操作成功 |
| DDK_FAILURE = 28600001 | 操作失败 |
| DDK_INVALID_PARAMETER = 28600002 | 无效参数 |
| DDK_INVALID_OPERATION = 28600003 | 无效操作 |
| DDK_NULL_PTR = 28600004 | 空指针异常 |
