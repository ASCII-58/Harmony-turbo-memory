---
title: hiai_aipp_param.h-头文件-头文件和结构体-C API-CANN Kit（CANN 服务）-AI - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cannkit-hiai-aipp-param-8h
generated: '2025-10-18 19:01:34'
---

## 概述

支持设备PhonePC/2in1TabletTV

模型推理时动态AIPP对象创建，参数设置和查询的接口。

**库：** libhiai_foundation.so

**系统能力：** SystemCapability.AI.HiAIFoundation

**起始版本：** 4.1.0(11)

**相关模块：**[CANN](cannkit.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| typedef struct [HiAI_AippParam](cannkit.md#hiai_aippparam) [HiAI_AippParam](cannkit.md#hiai_aippparam) | AIPP参数对象。 |

### 枚举

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [HiAI_ImageFormat](cannkit.md#hiai_imageformat) {  HIAI_YUV420SP_U8 = 0,  HIAI_XRGB8888_U8 = 1,  HIAI_YUV400_U8 = 2,  HIAI_ARGB8888_U8 = 3,  HIAI_YUYV_U8 = 4,  HIAI_YUV422SP_U8 = 5,  HIAI_AYUV444_U8 = 6,  HIAI_RGB888_U8 = 7,  HIAI_BGR888_U8 = 8,  HIAI_YUV444SP_U8 = 9,  HIAI_YVU444SP_U8 = 10,  HIAI_IMAGE_FORMAT_INVALID = 255  } | CANN Kit推理支持的输入和输出Tensor的图片格式的枚举。 |
| [HiAI_ImageColorSpace](cannkit.md#hiai_imagecolorspace) {  HIAI_JPEG = 0,  HIAI_BT_601_NARROW = 1,  HIAI_BT_601_FULL = 2,  HIAI_BT_709_NARROW = 3,  HIAI_IMAGE_COLOR_SPACE_INVALID = 4  } | 图像色域空间类型。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [HiAI_AippParam](cannkit.md#hiai_aippparam) \* [HMS_HiAIAippParam_Create](cannkit.md#hms_hiaiaippparam_create) (uint32_t batchNum) | 根据batchNum创建动态AippParam对象。 |
| void \* [HMS_HiAIAippParam_GetData](cannkit.md#hms_hiaiaippparam_getdata) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam) | 获取AippParam申请的内存地址。 |
| uint32_t [HMS_HiAIAippParam_GetDataSize](cannkit.md#hms_hiaiaippparam_getdatasize) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam) | 获取AippParam申请的内存大小。 |
| int [HMS_HiAIAippParam_GetInputIndex](cannkit.md#hms_hiaiaippparam_getinputindex) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam) | 查询AippParam对象所在输入的索引。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetInputIndex](cannkit.md#hms_hiaiaippparam_setinputindex) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t inputIndex) | 设置AippParam在输入上的索引。 |
| int [HMS_HiAIAippParam_GetInputAippIndex](cannkit.md#hms_hiaiaippparam_getinputaippindex) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam) | 查询AippParam对象在该输入的多个输出分支上的索引。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetInputAippIndex](cannkit.md#hms_hiaiaippparam_setinputaippindex) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t inputAippIndex) | 设置AippParam对象作用于该输入的多个输出分支上的索引。 |
| void [HMS_HiAIAippParam_Destroy](cannkit.md#hms_hiaiaippparam_destroy) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*\*aippParam) | 释放AippParam对象。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetInputFormat](cannkit.md#hms_hiaiaippparam_setinputformat) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, [HiAI_ImageFormat](cannkit.md#hiai_imageformat) inputFormat) | 设置AippParam对象的输入图像格式。 |
| [HiAI_ImageFormat](cannkit.md#hiai_imageformat) [HMS_HiAIAippParam_GetInputFormat](cannkit.md#hms_hiaiaippparam_getinputformat) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam) | 查询AippParam对象的输入图像格式。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetInputShape](cannkit.md#hms_hiaiaippparam_setinputshape) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t srcImageW, uint32_t srcImageH) | 设置AippParam对象的输入图像宽高。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetInputShape](cannkit.md#hms_hiaiaippparam_getinputshape) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t \*srcImageW, uint32_t \*srcImageH) | 查询AippParam对象的输入图像宽高。 |
| uint32_t [HMS_HiAIAippParam_GetBatchCount](cannkit.md#hms_hiaiaippparam_getbatchcount) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam) | 查询AippParam对象的图像数量。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetCscConfig](cannkit.md#hms_hiaiaippparam_setcscconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, [HiAI_ImageFormat](cannkit.md#hiai_imageformat) inputFormat, [HiAI_ImageFormat](cannkit.md#hiai_imageformat) outputFormat, [HiAI_ImageColorSpace](cannkit.md#hiai_imagecolorspace) space) | 设置AippParam对象的CSC色域转换参数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetCscConfig](cannkit.md#hms_hiaiaippparam_getcscconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, [HiAI_ImageFormat](cannkit.md#hiai_imageformat) \*inputFormat, [HiAI_ImageFormat](cannkit.md#hiai_imageformat) \*outputFormat, [HiAI_ImageColorSpace](cannkit.md#hiai_imagecolorspace) \*space) | 查询AippParam对象的CSC色域转换相关参数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetChannelSwapConfig](cannkit.md#hms_hiaiaippparam_setchannelswapconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, bool rbuvSwapSwitch, bool axSwapSwitch) | 设置AippParam对象的ChannelSwap通道交换参数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetChannelSwapConfig](cannkit.md#hms_hiaiaippparam_getchannelswapconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, bool \*rbuvSwapSwitch, bool \*axSwapSwitch) | 查询AippParam对象的ChannelSwap通道交换参数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetSingleBatchMultiCrop](cannkit.md#hms_hiaiaippparam_setsinglebatchmulticrop) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, bool singleBatchMultiCrop) | 设置AippParam对象的SingleBatchMultiCrop标识。 |
| bool [HMS_HiAIAippParam_GetSingleBatchMultiCrop](cannkit.md#hms_hiaiaippparam_getsinglebatchmulticrop) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam) | 查询AippParam对象的SingleBatchMultiCrop标识。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetCropConfig](cannkit.md#hms_hiaiaippparam_setcropconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t startPosW, uint32_t startPosH, uint32_t croppedW, uint32_t croppedH) | 设置AippParam对象的裁剪参数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetCropConfig](cannkit.md#hms_hiaiaippparam_getcropconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t \*startPosW, uint32_t \*startPosH, uint32_t \*croppedW, uint32_t \*croppedH) | 查询AippParam对象的裁剪参数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetResizeConfig](cannkit.md#hms_hiaiaippparam_setresizeconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t resizedW, uint32_t resizedH) | 设置AippParam对象的图像缩放参数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetResizeConfig](cannkit.md#hms_hiaiaippparam_getresizeconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t \*resizedW, uint32_t \*resizedH) | 查询AippParam对象的图像缩放参数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetPadConfig](cannkit.md#hms_hiaiaippparam_setpadconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t leftPadSize, uint32_t rightPadSize, uint32_t topPadSize, uint32_t bottomPadSize) | 设置AippParam对象的输入图像的填充像素数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetPadConfig](cannkit.md#hms_hiaiaippparam_getpadconfig) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t \*leftPadSize, uint32_t \*rightPadSize, uint32_t \*topPadSize, uint32_t \*bottomPadSize) | 查询AippParam对象的输入图像的填充像素数。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetChannelPadding](cannkit.md#hms_hiaiaippparam_setchannelpadding) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t paddingValues[], uint32_t channelCount) | 设置AippParam对象的通道padding填充值。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetChannelPadding](cannkit.md#hms_hiaiaippparam_getchannelpadding) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t paddingValues[], uint32_t channelCount) | 查询AippParam对象的通道padding填充值。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetRotationAngle](cannkit.md#hms_hiaiaippparam_setrotationangle) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, float rotationAngle) | 设置AippParam对象的旋转角度。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetRotationAngle](cannkit.md#hms_hiaiaippparam_getrotationangle) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, float \*rotationAngle) | 查询AippParam对象的图像旋转角度。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetDtcMeanPixel](cannkit.md#hms_hiaiaippparam_setdtcmeanpixel) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t meanPixel[], uint32_t channelCount) | 设置AippParam对象的数据类型转换通道像素平均值。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetDtcMeanPixel](cannkit.md#hms_hiaiaippparam_getdtcmeanpixel) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, uint32_t meanPixel[], uint32_t channelCount) | 查询AippParam对象的数据类型转换通道像素平均值。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetDtcMinPixel](cannkit.md#hms_hiaiaippparam_setdtcminpixel) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, float minPixel[], uint32_t channelCount) | 设置AippParam对象的数据类型转换通道像素最小值。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetDtcMinPixel](cannkit.md#hms_hiaiaippparam_getdtcminpixel) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, float minPixel[], uint32_t channelCount) | 查询AippParam对象的数据类型转换通道像素最小值。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_SetDtcVarReciPixel](cannkit.md#hms_hiaiaippparam_setdtcvarrecipixel) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, float varReciPixel[], uint32_t channelCount) | 设置AippParam对象的数据类型转换通道像素方差。 |
| OH_NN_ReturnCode [HMS_HiAIAippParam_GetDtcVarReciPixel](cannkit.md#hms_hiaiaippparam_getdtcvarrecipixel) ([HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParam, uint32_t batchIndex, float varReciPixel[], uint32_t channelCount) | 查询AippParam对象的数据类型转换通道像素方差。 |
