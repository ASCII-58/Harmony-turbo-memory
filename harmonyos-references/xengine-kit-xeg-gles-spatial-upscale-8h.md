---
title: xeg_gles_spatial_upscale.h-头文件-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-gles-spatial-upscale-8h
generated: '2025-10-18 16:26:13'
---

## 概述

支持设备PhonePC/2in1TabletTV

XEngine空域GPU超分特性GLES接口。使用此头文件的接口前需要通过[HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0)接口查询[XEG_SPATIAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#ga099f74840b53904e849c9f308551d8f1)扩展可用。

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
| [XEG_SPATIAL_UPSCALE_SCISSOR](xengine-kit-xengine.md#gaf68f7ddccf7eb4c3ad8427015eaa88f8) 0x1U | 用于设置[HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c)接口的SCISSOR参数。 |
| [XEG_SPATIAL_UPSCALE_SHARPNESS](xengine-kit-xengine.md#gabda47733d483bd79f46918587558013f) 0x2U | 用于设置[HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c)接口的SHARPNESS参数。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_SPATIALUPSCALEPARAMETER](xengine-kit-xengine.md#ga34e4331bef37fdda8dbf90ea25ea9330)) (GLenum pname, GLvoid \*param) | 设置空域GPU超分输入参数的函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_RENDERSPATIALUPSCALE](xengine-kit-xengine.md#gad50153d61557a18705c1e7a515e91c75)) (GLuint inputTexture) | 执行空域GPU超分渲染命令的函数指针定义。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| GL_APICALL void GL_APIENTRY [HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c) (GLenum pname, GLvoid \*param) | 设置空域GPU超分输入参数。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_RenderSpatialUpscale](xengine-kit-xengine.md#gaa50410e3dd512d991236be5d77627508) (GLuint inputTexture) | 执行空域GPU超分渲染命令。 |
