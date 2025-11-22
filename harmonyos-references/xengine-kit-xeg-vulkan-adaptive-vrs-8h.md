---
title: xeg_vulkan_adaptive_vrs.h-头文件-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-vulkan-adaptive-vrs-8h
generated: '2025-10-18 16:26:45'
---

## 概述

支持设备PhonePC/2in1TabletTV

XEngine Adaptive VRS特性Vulkan接口。使用此头文件的接口前需要通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询[XEG_ADAPTIVE_VRS_EXTENSION_NAME](xengine-kit-xengine.md#ga4a9a55586368519629571dd2ba204a95)扩展可用。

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
| struct [XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md) | 此结构体描述创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的参数信息，当结构体中的信息变化时，需要创建新的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
| struct [XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md) | 此结构体描述下发绘制着色率纹理命令需要的参数信息，每一帧都需要进行更新。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| VK_DEFINE_HANDLE([XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)) | [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)的句柄。 |
| typedef struct [XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md) [XEG_AdaptiveVRSCreateInfo](xengine-kit-xengine.md#ga5c671e7b02a416aaf8c9d711ede85e9e) | 此结构体描述创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的参数信息，当结构体中的信息变化时，需要创建新的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
| typedef struct [XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md) [XEG_AdaptiveVRSDescription](xengine-kit-xengine.md#ga5b7c059ca3bc9ffa53680fcacf5df21b) | 此结构体描述下发绘制着色率纹理命令需要的参数信息，每一帧都需要进行更新。 |
| typedef VkResult(VKAPI_PTR \* [PFN_HMS_XEG_CreateAdaptiveVRS](xengine-kit-xengine.md#ga0af0e51bcbe8807a7abc86030e813a53)) (VkDevice device, const [XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md) \*pXegAdaptiveVRSCreateInfo, [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) \*pXegAdaptiveVRS) | 创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的函数指针定义。 |
| typedef void(VKAPI_PTR \* [PFN_HMS_XEG_CmdDispatchAdaptiveVRS](xengine-kit-xengine.md#gad98fcfad391939cec719deb4d0b17b4b)) (VkCommandBuffer commandBuffer, [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) xegAdaptiveVRS, [XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md) \*pXegAdaptiveVRSDescription) | 执行计算自适应可变着色率命令的函数指针定义。 |
| typedef void(VKAPI_PTR \* [PFN_HMS_XEG_DestroyAdaptiveVRS](xengine-kit-xengine.md#ga190cee3f43d0373f007159844476dbc6)) ([XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) xegAdaptiveVRS) | 销毁[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的函数指针定义。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| VKAPI_ATTR VkResult VKAPI_CALL [HMS_XEG_CreateAdaptiveVRS](xengine-kit-xengine.md#ga0800207cf28ce27dbf7d1d1261c08188) (VkDevice device, [XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md) \*pXegAdaptiveVRSCreateInfo, [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) \*pXegAdaptiveVRS) | 创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_CmdDispatchAdaptiveVRS](xengine-kit-xengine.md#ga5c5833ba829376453278b32fd0659a9f) (VkCommandBuffer commandBuffer, [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) xegAdaptiveVRS, [XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md) \*pXegAdaptiveVRSDescription) | 执行计算自适应可变着色率命令。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_DestroyAdaptiveVRS](xengine-kit-xengine.md#ga87a2e1f8f1f5e2ddfa6946437928959b) ([XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) xegAdaptiveVRS) | 销毁[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
