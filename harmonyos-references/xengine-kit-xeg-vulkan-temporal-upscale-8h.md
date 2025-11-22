---
title: xeg_vulkan_temporal_upscale.h-头文件-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-vulkan-temporal-upscale-8h
generated: '2025-10-18 16:28:22'
---

## 概述

支持设备PhonePC/2in1TabletTV

XEngine时域AI超分特性接口，推荐超分倍率为[1.25, 2.0]。使用此头文件中的接口前需要通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询[XEG_TEMPORAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#gaa19b427b3716d24b5f92be5be2aa3d9a)扩展可用。

**库：** libxengine.so

**系统能力：** SystemCapability.Graphic.XEngine

**起始版本：** 5.0.0(12)

**相关模块：** [XEngine](xengine-kit-xengine.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 结构体

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| struct [XEG_TemporalUpscaleCreateInfo](xengine-kit-xeg-temporalupscalecreateinfo.md) | 此结构体描述创建[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象的信息。当结构体中的信息变化时，需要创建新的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |
| struct [XEG_TemporalUpscaleDescription](xengine-kit-xeg-temporalupscaledescription.md) | 此结构体描述下发时域AI超分渲染命令时的输入信息。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| VK_DEFINE_HANDLE([XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)) | [XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)的句柄。 |
| typedef struct [XEG_TemporalUpscaleCreateInfo](xengine-kit-xeg-temporalupscalecreateinfo.md) [XEG_TemporalUpscaleCreateInfo](xengine-kit-xengine.md#gae9a1d8977c8ea210921d02b4a860b083) | 此结构体描述创建[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象的信息。当结构体中的信息变化时，需要创建新的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |
| typedef struct [XEG_TemporalUpscaleDescription](xengine-kit-xeg-temporalupscaledescription.md) [XEG_TemporalUpscaleDescription](xengine-kit-xengine.md#gaf8cb64ce5a5db24be7e631678ac07ade) | 此结构体描述下发时域AI超分渲染命令时的输入信息。 |
| typedef VkResult(VKAPI_ATTR \* [PFN_HMS_XEG_CreateTemporalUpscale](xengine-kit-xengine.md#ga2faae137a4a33bf7ad83965fd7e6f58d)) (VkDevice device, [XEG_TemporalUpscaleCreateInfo](xengine-kit-xeg-temporalupscalecreateinfo.md) \*pTemporalUpscaleInfo, [XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db) \*pTemporalUpscale) | 创建[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象的函数指针定义。 |
| typedef void(VKAPI_ATTR \* [PFN_HMS_XEG_CmdRenderTemporalUpscale](xengine-kit-xengine.md#ga33195df772cdc8daaff15556dd2c9fdc)) (VkCommandBuffer commandBuffer, [XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db) temporalUpscale, [XEG_TemporalUpscaleDescription](xengine-kit-xeg-temporalupscaledescription.md) \*pDescription) | 执行时域AI超分渲染命令的函数指针定义。 |
| typedef void(VKAPI_ATTR \* [PFN_HMS_XEG_DestroyTemporalUpscale](xengine-kit-xengine.md#gaf6fe1ca73c691c6f5655cd28cb69ebc7)) ([XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db) temporalUpscale) | 销毁[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象的函数指针定义。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| VKAPI_ATTR VkResult VKAPI_CALL [HMS_XEG_CreateTemporalUpscale](xengine-kit-xengine.md#gaabc22178ef18b1a2e1d56074328eb398) (VkDevice device, [XEG_TemporalUpscaleCreateInfo](xengine-kit-xeg-temporalupscalecreateinfo.md) \*pTemporalUpscaleInfo, [XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db) \*pTemporalUpscale) | 创建[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_CmdRenderTemporalUpscale](xengine-kit-xengine.md#gab17d5b6bc07ed933f5ef0e951b4b6d9f) (VkCommandBuffer commandBuffer, [XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db) temporalUpscale, [XEG_TemporalUpscaleDescription](xengine-kit-xeg-temporalupscaledescription.md) \*pDescription) | 执行时域AI超分渲染命令。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_DestroyTemporalUpscale](xengine-kit-xengine.md#gae66c277da73be92ad06ebba62b97490b) ([XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db) temporalUpscale) | 销毁[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |
