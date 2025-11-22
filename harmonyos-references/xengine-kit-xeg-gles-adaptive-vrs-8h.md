---
title: xeg_gles_adaptive_vrs.h-头文件-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-gles-adaptive-vrs-8h
generated: '2025-10-18 16:24:35'
---

## 概述

支持设备PhonePC/2in1TabletTV

XEngine VRS特性接口。使用此头文件的接口前需要通过[HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0)接口查询[XEG_ADAPTIVE_VRS_EXTENSION_NAME](xengine-kit-xengine.md#ga4a9a55586368519629571dd2ba204a95)扩展可用。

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
| [XEG_ADAPTIVE_VRS_INPUT_SIZE](xengine-kit-xengine.md#ga6a7b49b0c0d6c24f7dd72b5fb6eb6f2d) 0x1U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的INPUT_SIZE参数，表示上一帧渲染管线最终渲染的图像宽度和高度。 |
| [XEG_ADAPTIVE_VRS_INPUT_REGION](xengine-kit-xengine.md#gab55ae6ab39bdbc7996c3418d8191b766) 0x2U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的INPUT_REGION参数，表示上一帧渲染管线最终渲染的图像区域。 |
| [XEG_ADAPTIVE_VRS_TEXEL_SIZE](xengine-kit-xengine.md#ga79873145c47e76660e46c5fe514bf7b7) 0x3U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的TEXEL_SIZE参数。 |
| [XEG_ADAPTIVE_VRS_ERROR_SENSITIVITY](xengine-kit-xengine.md#gaa5cb2a36860eae7194d20924d8b434e3) 0x4U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的ERROR_SENSITIVITY参数，表示控制生成着色率图像的阈值。该值越大，平均着色率越小，即性能会越好但画质会劣化。建议取值范围为[0, 1]。 |
| [XEG_ADAPTIVE_VRS_FLIP](xengine-kit-xengine.md#ga981b969c3fe1c6673570413201b0b5a9) 0x5U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的FLIP参数，该参数用于控制是否执行图像上下翻转。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_ADAPTIVEVRSPARAMETER](xengine-kit-xengine.md#ga8a157c8ddeb8bf036484ef45e05a6515)) (GLenum pname, GLvoid \*param) | 设置自适应VRS输入参数的函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_DISPATCHADAPTIVEVRS](xengine-kit-xengine.md#gab4f6f200a24b8d78145b302014ab5783)) (GLfloat \*reprojectionMatrix, GLuint inputColorImage, GLuint inputDepthImage, GLuint shadingRateImage) | 计算着色率图像的函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_APPLYADAPTIVEVRS](xengine-kit-xengine.md#ga6b9e3b54909d88958d788563c17b5576)) (GLuint shadingRateImage) | 将着色率图像应用到渲染目标中的函数指针定义。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| GL_APICALL void GL_APIENTRY [HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b) (GLenum pname, GLvoid \*param) | 设置自适应VRS的参数。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_DispatchAdaptiveVRS](xengine-kit-xengine.md#ga952c594c8e0bdfff0994206e0c21d825) (GLfloat \*reprojectionMatrix, GLuint inputColorImage, GLuint inputDepthImage, GLuint shadingRateImage) | 计算着色率图像。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_ApplyAdaptiveVRS](xengine-kit-xengine.md#ga4964ed03c504b2800fc73e8bad919a66) (GLuint shadingRateImage) | 将着色率图像应用到渲染目标中。 |
