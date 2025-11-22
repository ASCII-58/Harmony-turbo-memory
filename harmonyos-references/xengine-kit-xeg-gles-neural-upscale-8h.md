---
title: xeg_gles_neural_upscale.h-头文件-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-gles-neural-upscale-8h
generated: '2025-10-18 16:25:40'
---

## 概述

支持设备PhonePC/2in1TabletTV

XEngine空域AI超分特性接口，推荐超分倍率为[1.0, 1.5]。使用此头文件中的接口前需要通过[HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0)接口查询[XEG_NEURAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#gabfb0310a26f6ad57006c4fb74eb7e226)扩展可用。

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
| [XEG_NEURAL_UPSCALE_SCISSOR](xengine-kit-xengine.md#ga7c8053d0e95459262ccb5a0ffb67cc0c) 0x1U | 用于通过[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)接口设置超分的裁剪窗口参数，裁剪窗口用于确定对输入图像采样的区域。 |
| [XEG_NEURAL_UPSCALE_SHARPNESS](xengine-kit-xengine.md#ga0263214ebc53cbafc62ba5e88cfa6f2c) 0x2U | 用于通过[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)接口设置超分的锐化度参数，锐化度的建议取值范围为[0, 1]。 |
| [XEG_NEURAL_UPSCALE_INPUT_HANDLE](xengine-kit-xengine.md#ga372cad7d79e51c577c61803f0a6d1e3d) 0x4U | 用于通过[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)接口设置与超分输入纹理关联的OH_NativeBuffer handle。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_NEURALUPSCALEPARAMETER](xengine-kit-xengine.md#gaea4f8d10889bdcd980ed038168423e45)) (GLenum pname, GLvoid \*param) | 设置空域AI超分输入参数的函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_RENDERNEURALUPSCALE](xengine-kit-xengine.md#ga5e69048faefaea35ae94e7d409f56a9e)) (GLuint inputTexture) | 执行空域AI超分渲染命令的函数指针定义。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| GL_APICALL void GL_APIENTRY [HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03) (GLenum pname, GLvoid \*param) | 设置空域AI超分输入参数。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_RenderNeuralUpscale](xengine-kit-xengine.md#ga4116ee476cb0e0c3a3897f89d9c48d09) (GLuint inputTexture) | 执行空域AI超分渲染命令。 |
