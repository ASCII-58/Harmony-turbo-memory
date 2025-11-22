---
title: abr_gles.h-头文件-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/abr__gles_8h
generated: '2025-10-18 16:05:41'
---

## 概述

支持设备PhoneTablet

声明OpenGL ES图形API平台的ABR接口。

**库：** libabr.so

**系统能力：** SystemCapability.GraphicsGame.RenderAccelerate

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 函数

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_MarkFrameBuffer_GLES](_graphics_accelerate.md#ga821fb33620312d3adba51d30254c1ef0)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context) | 标记ABR进行自适应渲染处理的GLES Buffer，需要在GLES Buffer开始渲染前调用此接口。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_GetScaledTexture_GLES](_graphics_accelerate.md#section791920394423)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context, uint32_t originTexture, uint32_t\* scaledTexture) | 根据原始GLES纹理获取ABR渲染后的GLES纹理。 |
