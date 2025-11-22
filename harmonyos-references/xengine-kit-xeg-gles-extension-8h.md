---
title: xeg_gles_extension.h-头文件-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-gles-extension-8h
generated: '2025-10-18 16:25:08'
---

## 概述

支持设备PhonePC/2in1TabletTV

XEngine扩展特性查询接口（GLES）。

**库：** libxengine.so

**系统能力：** SystemCapability.Graphic.XEngine

**起始版本：** 5.0.0(12)

**相关模块：** [XEngine](xengine-kit-xengine.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 宏定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [XEG_EXTENSIONS](xengine-kit-xengine.md#gadbf5680b08f4d6b9705e5f9d7b87c9b1) 0x01U | 作为[HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0)接口的入参，以获取XEngine支持的GLES扩展特性。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| typedef const GLubyte \*(GL_APIENTRYP [PFN_HMS_XEG_GETSTRING](xengine-kit-xengine.md#ga7c33a2c7b100e182feba76e53005a917)) (GLenum name) | XEngine GLES扩展特性查询接口函数指针定义。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| const GLubyte \* [HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0) (GLenum name) | XEngine GLES扩展特性查询接口。 |
