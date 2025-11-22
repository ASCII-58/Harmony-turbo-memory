---
title: xeg_vulkan_spatial_upscale.h-头文件-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-vulkan-spatial-upscale-8h
generated: '2025-10-18 16:27:50'
---

## 概述

支持设备PhonePC/2in1TabletTV

XEngine空域GPU超分特性Vulkan接口。使用此头文件的接口前需要通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询[XEG_SPATIAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#ga099f74840b53904e849c9f308551d8f1)扩展可用。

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
| struct [XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md) | 此结构体描述创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的信息，当结构体中的信息变化时，需要创建新的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
| struct [XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md) | 此结构体描述下发空域GPU超分渲染命令时需要的图像信息。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| VK_DEFINE_HANDLE([XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)) | [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)的句柄。 |
| typedef struct [XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md) [XEG_SpatialUpscaleCreateInfo](xengine-kit-xengine.md#gaeca313bf2e5dbf76bdfbbb9ccb5efc66) | 此结构体描述创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的信息，当结构体中的信息变化时，需要创建新的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
| typedef struct [XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md) [XEG_SpatialUpscaleDescription](xengine-kit-xengine.md#gab2a8601ca02fc5ed9d19661ecf98a94e) | 此结构体描述下发空域GPU超分渲染命令时需要的图像信息。 |
| typedef VkResult(VKAPI_PTR \* [PFN_HMS_XEG_CreateSpatialUpscale](xengine-kit-xengine.md#gacba80040fe429786d13d3292c1c0ea0a)) (VkDevice device, const [XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md) \*pXegSpatialUpscaleCreateInfo, [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) \*pXegSpatialUpscale) | 创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的函数指针定义。 |
| typedef void(VKAPI_PTR \* [PFN_HMS_XEG_CmdRenderSpatialUpscale](xengine-kit-xengine.md#ga9ce4847119ca2fa1c248d2dd6163fe35)) (VkCommandBuffer commandBuffer, [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) xegSpatialUpscale, [XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md) \*pXegSpatialUpscaleDescription) | 执行空域GPU超分渲染命令的函数指针定义。 |
| typedef void(VKAPI_PTR \* [PFN_HMS_XEG_DestroySpatialUpscale](xengine-kit-xengine.md#ga48cf56c384e3156ad9d8fadca0803787)) ([XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) xegSpatialUpscale) | 销毁[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的函数指针定义。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| VKAPI_ATTR VkResult VKAPI_CALL [HMS_XEG_CreateSpatialUpscale](xengine-kit-xengine.md#ga03421cce35434f34cdc76b9e0cb2074f) (VkDevice device, const [XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md) \*pXegSpatialUpscaleCreateInfo, [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) \*pXegSpatialUpscale) | 创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_CmdRenderSpatialUpscale](xengine-kit-xengine.md#ga67248485ae1ecf219ebc26aca21705a9) (VkCommandBuffer commandBuffer, [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) xegSpatialUpscale, [XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md) \*pXegSpatialUpscaleDescription) | 执行空域GPU超分渲染命令。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_DestroySpatialUpscale](xengine-kit-xengine.md#gac90c6d38f405348615c76df9c0e5c341) ([XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) xegSpatialUpscale) | 销毁[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
