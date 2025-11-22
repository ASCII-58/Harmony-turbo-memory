---
title: XEngine-模块-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xengine
generated: '2025-10-18 16:22:26'
---

## 概述

支持设备PhonePC/2in1TabletTV

提供XEngine图形相关能力接口。

**系统能力：** SystemCapability.Graphic.XEngine

**起始版本：** 5.0.0(12)

## 汇总

支持设备PhonePC/2in1TabletTV

### 文件

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [xeg_extension_defs.h](xengine-kit-xeg-extension-defs-8h.md) | 提供XEngine扩展特性宏定义信息。 |
| [xeg_gles_adaptive_vrs.h](xengine-kit-xeg-gles-adaptive-vrs-8h.md) | XEngine VRS特性接口。使用此头文件的接口前需要通过[HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0)接口查询[XEG_ADAPTIVE_VRS_EXTENSION_NAME](xengine-kit-xengine.md#ga4a9a55586368519629571dd2ba204a95)扩展可用。 |
| [xeg_gles_extension.h](xengine-kit-xeg-gles-extension-8h.md) | XEngine扩展特性查询接口（GLES）。 |
| [xeg_gles_neural_upscale.h](xengine-kit-xeg-gles-neural-upscale-8h.md) | XEngine空域AI超分特性接口，推荐超分倍率为[1.0, 1.5]。使用此头文件中的接口前需要通过[HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0)接口查询[XEG_NEURAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#gabfb0310a26f6ad57006c4fb74eb7e226)扩展可用。 |
| [xeg_gles_spatial_upscale.h](xengine-kit-xeg-gles-spatial-upscale-8h.md) | XEngine空域GPU超分特性GLES接口。使用此头文件的接口前需要通过[HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0)接口查询[XEG_SPATIAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#ga099f74840b53904e849c9f308551d8f1)扩展可用。 |
| [xeg_vulkan_adaptive_vrs.h](xengine-kit-xeg-vulkan-adaptive-vrs-8h.md) | XEngine Adaptive VRS特性Vulkan接口。使用此头文件的接口前需要通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询[XEG_ADAPTIVE_VRS_EXTENSION_NAME](xengine-kit-xengine.md#ga4a9a55586368519629571dd2ba204a95)扩展可用。 |
| [xeg_vulkan_extension.h](xengine-kit-xeg-vulkan-extension-8h.md) | XEngine扩展特性查询接口（Vulkan）。 |
| [xeg_vulkan_spatial_upscale.h](xengine-kit-xeg-vulkan-spatial-upscale-8h.md) | XEngine空域GPU超分特性Vulkan接口。使用此头文件的接口前需要通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询[XEG_SPATIAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#ga099f74840b53904e849c9f308551d8f1)扩展可用。 |
| [xeg_vulkan_temporal_upscale.h](xengine-kit-xeg-vulkan-temporal-upscale-8h.md) | XEngine时域AI超分特性接口，推荐超分倍率为[1.25, 2.0]。使用此头文件中的接口前需要通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询[XEG_TEMPORAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#gaa19b427b3716d24b5f92be5be2aa3d9a)扩展可用。 |

### 结构体

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| struct [XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md) | 此结构体描述创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的参数信息，当结构体中的信息变化时，需要创建新的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
| struct [XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md) | 此结构体描述下发绘制着色率纹理命令需要的参数信息，每一帧都需要进行更新。 |
| struct [XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md) | 此结构体描述通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询到的XEngine扩展特性集合。 |
| struct [XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md) | 此结构体描述创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的信息，当结构体中的信息变化时，需要创建新的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
| struct [XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md) | 此结构体描述下发空域GPU超分渲染命令时需要的图像信息。 |
| struct [XEG_TemporalUpscaleCreateInfo](xengine-kit-xeg-temporalupscalecreateinfo.md) | 此结构体描述创建[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象的信息。当结构体中的信息变化时，需要创建新的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |
| struct [XEG_TemporalUpscaleDescription](xengine-kit-xeg-temporalupscaledescription.md) | 此结构体描述下发时域AI超分渲染命令时的输入信息。 |

### 宏定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [XEG_spatial_upscale](xengine-kit-xengine.md#gaa1c698db8097f2396cc8b090c7aa6dc3) 1 | XEngine空域GPU超分扩展特性宏定义。 |
| [XEG_SPATIAL_UPSCALE_VERSION](xengine-kit-xengine.md#ga658ea16c3fe8dde3a76a1f2a021920f7) 1 | XEngine空域GPU超分扩展特性版本号。 |
| [XEG_SPATIAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#ga099f74840b53904e849c9f308551d8f1) "XEG_spatial_upscale" | XEngine空域GPU超分扩展特性名称。 |
| [XEG_neural_upscale](xengine-kit-xengine.md#ga509d546afbe070d8f6ea8f8cbecb329b) 1 | XEngine空域AI超分扩展特性宏定义。 |
| [XEG_NEURAL_UPSCALE_VERSION](xengine-kit-xengine.md#ga6df16da3463374f347126ec29628e88b) 1 | XEngine空域AI超分扩展特性版本号。 |
| [XEG_NEURAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#gabfb0310a26f6ad57006c4fb74eb7e226) "XEG_neural_upscale" | XEngine空域AI超分扩展特性名称。 |
| [XEG_temporal_upscale](xengine-kit-xengine.md#ga6709b8da01f41c392d44f5df6e053f5a) 1 | XEngine时域AI超分扩展特性宏定义。 |
| [XEG_TEMPORAL_UPSCALE_VERSION](xengine-kit-xengine.md#ga582101be5d34aecdc4e74f6bb35e5483) 1 | XEngine时域AI超分扩展特性版本号。 |
| [XEG_TEMPORAL_UPSCALE_EXTENSION_NAME](xengine-kit-xengine.md#gaa19b427b3716d24b5f92be5be2aa3d9a) "XEG_temporal_upscale" | XEngine时域AI超分扩展特性名称。 |
| [XEG_adaptive_vrs](xengine-kit-xengine.md#ga309f39e03827124c72ea19f397b3d6c1) 1 | XEngine自适应VRS扩展特性宏定义。 |
| [XEG_ADAPTIVE_VRS_VERSION](xengine-kit-xengine.md#ga0120ced06dd8116dc2c4a7fc671ff1dd) 1 | XEngine自适应VRS扩展特性版本号。 |
| [XEG_ADAPTIVE_VRS_EXTENSION_NAME](xengine-kit-xengine.md#ga4a9a55586368519629571dd2ba204a95) "XEG_adaptive_vrs" | XEngine自适应VRS扩展特性名称。 |
| [XEG_ADAPTIVE_VRS_INPUT_SIZE](xengine-kit-xengine.md#ga6a7b49b0c0d6c24f7dd72b5fb6eb6f2d) 0x1U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的INPUT_SIZE参数，表示上一帧渲染管线最终渲染的图像宽度和高度。 |
| [XEG_ADAPTIVE_VRS_INPUT_REGION](xengine-kit-xengine.md#gab55ae6ab39bdbc7996c3418d8191b766) 0x2U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的INPUT_REGION参数，表示上一帧渲染管线最终渲染的图像区域。 |
| [XEG_ADAPTIVE_VRS_TEXEL_SIZE](xengine-kit-xengine.md#ga79873145c47e76660e46c5fe514bf7b7) 0x3U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的TEXEL_SIZE参数。 |
| [XEG_ADAPTIVE_VRS_ERROR_SENSITIVITY](xengine-kit-xengine.md#gaa5cb2a36860eae7194d20924d8b434e3) 0x4U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的ERROR_SENSITIVITY参数，表示控制生成着色率图像的阈值。该值越大，平均着色率越小，即性能会越好但画质会劣化。建议取值范围为[0, 1]。 |
| [XEG_ADAPTIVE_VRS_FLIP](xengine-kit-xengine.md#ga981b969c3fe1c6673570413201b0b5a9) 0x5U | 用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的FLIP参数，该参数用于控制是否执行图像上下翻转。 |
| [XEG_EXTENSIONS](xengine-kit-xengine.md#gadbf5680b08f4d6b9705e5f9d7b87c9b1) 0x01U | 作为[HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0)接口的入参，以获取XEngine支持的GLES扩展特性。 |
| [XEG_NEURAL_UPSCALE_SCISSOR](xengine-kit-xengine.md#ga7c8053d0e95459262ccb5a0ffb67cc0c) 0x1U | 用于通过[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)接口设置超分的裁剪窗口参数，裁剪窗口用于确定对输入图像采样的区域。 |
| [XEG_NEURAL_UPSCALE_SHARPNESS](xengine-kit-xengine.md#ga0263214ebc53cbafc62ba5e88cfa6f2c) 0x2U | 用于通过[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)接口设置超分的锐化度参数，锐化度的建议取值范围为[0, 1]。 |
| [XEG_NEURAL_UPSCALE_INPUT_HANDLE](xengine-kit-xengine.md#ga372cad7d79e51c577c61803f0a6d1e3d) 0x4U | 用于通过[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)接口设置与超分输入纹理关联的OH_NativeBuffer handle。 |
| [XEG_SPATIAL_UPSCALE_SCISSOR](xengine-kit-xengine.md#gaf68f7ddccf7eb4c3ad8427015eaa88f8) 0x1U | 用于设置[HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c)接口的SCISSOR参数。 |
| [XEG_SPATIAL_UPSCALE_SHARPNESS](xengine-kit-xengine.md#gabda47733d483bd79f46918587558013f) 0x2U | 用于设置[HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c)接口的SHARPNESS参数。 |
| [XEG_MAX_EXTENSION_NAME_SIZE](xengine-kit-xengine.md#gabc896838b26b1004aa4b3d929cdcee0d) 256 | XEngine扩展特性名称支持的最大长度。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_ADAPTIVEVRSPARAMETER](xengine-kit-xengine.md#ga8a157c8ddeb8bf036484ef45e05a6515)) (GLenum pname, GLvoid \*param) | 设置自适应VRS输入参数的函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_DISPATCHADAPTIVEVRS](xengine-kit-xengine.md#gab4f6f200a24b8d78145b302014ab5783)) (GLfloat \*reprojectionMatrix, GLuint inputColorImage, GLuint inputDepthImage, GLuint shadingRateImage) | 计算着色率图像的函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_APPLYADAPTIVEVRS](xengine-kit-xengine.md#ga6b9e3b54909d88958d788563c17b5576)) (GLuint shadingRateImage) | 将着色率图像应用到渲染目标中的函数指针定义。 |
| typedef const GLubyte \*(GL_APIENTRYP [PFN_HMS_XEG_GETSTRING](xengine-kit-xengine.md#ga7c33a2c7b100e182feba76e53005a917)) (GLenum name) | XEngine GLES扩展特性查询接口函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_NEURALUPSCALEPARAMETER](xengine-kit-xengine.md#gaea4f8d10889bdcd980ed038168423e45)) (GLenum pname, GLvoid \*param) | 设置空域AI超分输入参数的函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_RENDERNEURALUPSCALE](xengine-kit-xengine.md#ga5e69048faefaea35ae94e7d409f56a9e)) (GLuint inputTexture) | 执行空域AI超分渲染命令的函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_SPATIALUPSCALEPARAMETER](xengine-kit-xengine.md#ga34e4331bef37fdda8dbf90ea25ea9330)) (GLenum pname, GLvoid \*param) | 设置空域GPU超分输入参数的函数指针定义。 |
| typedef void(GL_APIENTRYP [PFN_HMS_XEG_RENDERSPATIALUPSCALE](xengine-kit-xengine.md#gad50153d61557a18705c1e7a515e91c75)) (GLuint inputTexture) | 执行空域GPU超分渲染命令的函数指针定义。 |
| VK_DEFINE_HANDLE([XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)) | [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)的句柄。 |
| typedef struct [XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md) [XEG_AdaptiveVRSCreateInfo](xengine-kit-xengine.md#ga5c671e7b02a416aaf8c9d711ede85e9e) | 此结构体描述创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的参数信息，当结构体中的信息变化时，需要创建新的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
| typedef struct [XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md) [XEG_AdaptiveVRSDescription](xengine-kit-xengine.md#ga5b7c059ca3bc9ffa53680fcacf5df21b) | 此结构体描述下发绘制着色率纹理命令需要的参数信息，每一帧都需要进行更新。 |
| typedef VkResult(VKAPI_PTR \* [PFN_HMS_XEG_CreateAdaptiveVRS](xengine-kit-xengine.md#ga0af0e51bcbe8807a7abc86030e813a53)) (VkDevice device, const [XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md) \*pXegAdaptiveVRSCreateInfo, [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) \*pXegAdaptiveVRS) | 创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的函数指针定义。 |
| typedef void(VKAPI_PTR \* [PFN_HMS_XEG_CmdDispatchAdaptiveVRS](xengine-kit-xengine.md#gad98fcfad391939cec719deb4d0b17b4b)) (VkCommandBuffer commandBuffer, [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) xegAdaptiveVRS, [XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md) \*pXegAdaptiveVRSDescription) | 执行计算自适应可变着色率命令的函数指针定义。 |
| typedef void(VKAPI_PTR \* [PFN_HMS_XEG_DestroyAdaptiveVRS](xengine-kit-xengine.md#ga190cee3f43d0373f007159844476dbc6)) ([XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) xegAdaptiveVRS) | 销毁[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的函数指针定义。 |
| typedef struct [XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md) [XEG_ExtensionProperties](xengine-kit-xengine.md#ga87c97f55e1d47f775f94effa08150382) | 此结构体描述通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询到的XEngine扩展特性集合。 |
| typedef VkResult(VKAPI_PTR \* [PFN_HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#gaa7a2093bddb0610ae0fef0380e1f8528)) (VkPhysicalDevice physicalDevice, uint32_t \*pPropertyCount, [XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md) \*pProperties) | XEngine Vulkan扩展特性查询接口函数指针定义。 |
| VK_DEFINE_HANDLE([XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)) | [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)的句柄。 |
| typedef struct [XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md) [XEG_SpatialUpscaleCreateInfo](xengine-kit-xengine.md#gaeca313bf2e5dbf76bdfbbb9ccb5efc66) | 此结构体描述创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的信息，当结构体中的信息变化时，需要创建新的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
| typedef struct [XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md) [XEG_SpatialUpscaleDescription](xengine-kit-xengine.md#gab2a8601ca02fc5ed9d19661ecf98a94e) | 此结构体描述下发空域GPU超分渲染命令时需要的图像信息。 |
| typedef VkResult(VKAPI_PTR \* [PFN_HMS_XEG_CreateSpatialUpscale](xengine-kit-xengine.md#gacba80040fe429786d13d3292c1c0ea0a)) (VkDevice device, const [XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md) \*pXegSpatialUpscaleCreateInfo, [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) \*pXegSpatialUpscale) | 创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的函数指针定义。 |
| typedef void(VKAPI_PTR \* [PFN_HMS_XEG_CmdRenderSpatialUpscale](xengine-kit-xengine.md#ga9ce4847119ca2fa1c248d2dd6163fe35)) (VkCommandBuffer commandBuffer, [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) xegSpatialUpscale, [XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md) \*pXegSpatialUpscaleDescription) | 执行空域GPU超分渲染命令的函数指针定义。 |
| typedef void(VKAPI_PTR \* [PFN_HMS_XEG_DestroySpatialUpscale](xengine-kit-xengine.md#ga48cf56c384e3156ad9d8fadca0803787)) ([XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) xegSpatialUpscale) | 销毁[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的函数指针定义。 |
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
| GL_APICALL void GL_APIENTRY [HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b) (GLenum pname, GLvoid \*param) | 设置自适应VRS的参数。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_DispatchAdaptiveVRS](xengine-kit-xengine.md#ga952c594c8e0bdfff0994206e0c21d825) (GLfloat \*reprojectionMatrix, GLuint inputColorImage, GLuint inputDepthImage, GLuint shadingRateImage) | 计算着色率图像。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_ApplyAdaptiveVRS](xengine-kit-xengine.md#ga4964ed03c504b2800fc73e8bad919a66) (GLuint shadingRateImage) | 将着色率图像应用到渲染目标中。 |
| const GLubyte \* [HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0) (GLenum name) | XEngine GLES扩展特性查询接口。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03) (GLenum pname, GLvoid \*param) | 设置空域AI超分输入参数。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_RenderNeuralUpscale](xengine-kit-xengine.md#ga4116ee476cb0e0c3a3897f89d9c48d09) (GLuint inputTexture) | 执行空域AI超分渲染命令。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c) (GLenum pname, GLvoid \*param) | 设置空域GPU超分输入参数。 |
| GL_APICALL void GL_APIENTRY [HMS_XEG_RenderSpatialUpscale](xengine-kit-xengine.md#gaa50410e3dd512d991236be5d77627508) (GLuint inputTexture) | 执行空域GPU超分渲染命令。 |
| VKAPI_ATTR VkResult VKAPI_CALL [HMS_XEG_CreateAdaptiveVRS](xengine-kit-xengine.md#ga0800207cf28ce27dbf7d1d1261c08188) (VkDevice device, [XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md) \*pXegAdaptiveVRSCreateInfo, [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) \*pXegAdaptiveVRS) | 创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_CmdDispatchAdaptiveVRS](xengine-kit-xengine.md#ga5c5833ba829376453278b32fd0659a9f) (VkCommandBuffer commandBuffer, [XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) xegAdaptiveVRS, [XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md) \*pXegAdaptiveVRSDescription) | 执行计算自适应可变着色率命令。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_DestroyAdaptiveVRS](xengine-kit-xengine.md#ga87a2e1f8f1f5e2ddfa6946437928959b) ([XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3) xegAdaptiveVRS) | 销毁[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
| VKAPI_ATTR VkResult VKAPI_CALL [HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3) (VkPhysicalDevice physicalDevice, uint32_t \*pPropertyCount, [XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md) \*pProperties) | XEngine Vulkan扩展特性查询接口。 |
| VKAPI_ATTR VkResult VKAPI_CALL [HMS_XEG_CreateSpatialUpscale](xengine-kit-xengine.md#ga03421cce35434f34cdc76b9e0cb2074f) (VkDevice device, const [XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md) \*pXegSpatialUpscaleCreateInfo, [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) \*pXegSpatialUpscale) | 创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_CmdRenderSpatialUpscale](xengine-kit-xengine.md#ga67248485ae1ecf219ebc26aca21705a9) (VkCommandBuffer commandBuffer, [XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) xegSpatialUpscale, [XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md) \*pXegSpatialUpscaleDescription) | 执行空域GPU超分渲染命令。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_DestroySpatialUpscale](xengine-kit-xengine.md#gac90c6d38f405348615c76df9c0e5c341) ([XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad) xegSpatialUpscale) | 销毁[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
| VKAPI_ATTR VkResult VKAPI_CALL [HMS_XEG_CreateTemporalUpscale](xengine-kit-xengine.md#gaabc22178ef18b1a2e1d56074328eb398) (VkDevice device, [XEG_TemporalUpscaleCreateInfo](xengine-kit-xeg-temporalupscalecreateinfo.md) \*pTemporalUpscaleInfo, [XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db) \*pTemporalUpscale) | 创建[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_CmdRenderTemporalUpscale](xengine-kit-xengine.md#gab17d5b6bc07ed933f5ef0e951b4b6d9f) (VkCommandBuffer commandBuffer, [XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db) temporalUpscale, [XEG_TemporalUpscaleDescription](xengine-kit-xeg-temporalupscaledescription.md) \*pDescription) | 执行时域AI超分渲染命令。 |
| VKAPI_ATTR void VKAPI_CALL [HMS_XEG_DestroyTemporalUpscale](xengine-kit-xengine.md#gae66c277da73be92ad06ebba62b97490b) ([XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db) temporalUpscale) | 销毁[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |

## 宏定义说明

支持设备PhonePC/2in1TabletTV

### XEG_adaptive_vrs

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_adaptive_vrs   1
```

**描述**

XEngine自适应VRS扩展特性宏定义。

**起始版本：** 5.0.0(12)

### XEG_ADAPTIVE_VRS_ERROR_SENSITIVITY

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_ADAPTIVE_VRS_ERROR_SENSITIVITY   0x4U
```

**描述**

用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的ERROR_SENSITIVITY参数，表示控制生成着色率图像的阈值。该值越大，平均着色率越小，即性能会越好但画质会劣化。建议取值范围为[0, 1]。

使用此宏定义时通过[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口设置ERROR_SENSITIVITY参数，向接口传递的param必须是GLfloat指针，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。 可选参数，默认为0.5。

**起始版本：** 5.0.0(12)

### XEG_ADAPTIVE_VRS_EXTENSION_NAME

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_ADAPTIVE_VRS_EXTENSION_NAME   "XEG_adaptive_vrs"
```

**描述**

XEngine自适应VRS扩展特性名称。

**起始版本：** 5.0.0(12)

### XEG_ADAPTIVE_VRS_FLIP

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_ADAPTIVE_VRS_FLIP   0x5U
```

**描述**

用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的FLIP参数，该参数用于控制是否执行图像上下翻转。

使用此宏定义时通过[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口设置FLIP参数，向接口传递的param必须是GLboolean指针，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。 可选参数，默认为false。true表示执行翻转，false表示不执行翻转。

**起始版本：** 5.0.0(12)

### XEG_ADAPTIVE_VRS_INPUT_REGION

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_ADAPTIVE_VRS_INPUT_REGION   0x2U
```

**描述**

用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的INPUT_REGION参数，表示上一帧渲染管线最终渲染的图像区域。

使用此宏定义时通过[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口设置INPUT_REGION参数，向接口传递的param必须是长度为4的GLuint类型数组，依次为渲染图像区域的左下角坐标和图像宽高，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。 可选参数，默认为[0, 0, INPUT_SIZE[0], INPUT_SIZE[1]]。

**起始版本：** 5.0.0(12)

### XEG_ADAPTIVE_VRS_INPUT_SIZE

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_ADAPTIVE_VRS_INPUT_SIZE   0x1U
```

**描述**

用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的INPUT_SIZE参数，表示上一帧渲染管线最终渲染的图像宽度和高度。

使用此宏定义时通过[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口设置INPUT_SIZE参数，向接口传递的param必须是长度为2的GLsizei类型数组，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。 必填参数，且需要保证和[HMS_XEG_DispatchAdaptiveVRS](xengine-kit-xengine.md#ga952c594c8e0bdfff0994206e0c21d825)的inputColorImage宽高相同。

**起始版本：** 5.0.0(12)

### XEG_ADAPTIVE_VRS_TEXEL_SIZE

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_ADAPTIVE_VRS_TEXEL_SIZE   0x3U
```

**描述**

用于设置[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口的TEXEL_SIZE参数。

使用此宏定义时通过[HMS_XEG_AdaptiveVRSParameter](xengine-kit-xengine.md#ga878f849c0f748225f068606bfb10659b)接口设置TEXEL_SIZE参数，向接口传递的param必须是长度为2的GLsizei类型数组，依次为TEXEL_WIDTH和TEXEL_HEIGHT，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。 可选参数，默认为[8, 8]，支持[8, 8]和[16, 16]。

**起始版本：** 5.0.0(12)

### XEG_ADAPTIVE_VRS_VERSION

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_ADAPTIVE_VRS_VERSION   1
```

**描述**

XEngine自适应VRS扩展特性版本号。

**起始版本：** 5.0.0(12)

### XEG_EXTENSIONS

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_EXTENSIONS   0x01U
```

**描述**

作为[HMS_XEG_GetString](xengine-kit-xengine.md#ga76f9695fa41c6664e949cdba586699c0)接口的入参，以获取XEngine支持的GLES扩展特性。

**起始版本：** 5.0.0(12)

### XEG_MAX_EXTENSION_NAME_SIZE

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_MAX_EXTENSION_NAME_SIZE   256
```

**描述**

XEngine扩展特性名称支持的最大长度。

**起始版本：** 5.0.0(12)

### XEG_neural_upscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_neural_upscale   1
```

**描述**

XEngine空域AI超分扩展特性宏定义。

**起始版本：** 5.0.0(12)

### XEG_NEURAL_UPSCALE_EXTENSION_NAME

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_NEURAL_UPSCALE_EXTENSION_NAME   "XEG_neural_upscale"
```

**描述**

XEngine空域AI超分扩展特性名称。

**起始版本：** 5.0.0(12)

### XEG_NEURAL_UPSCALE_INPUT_HANDLE

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_NEURAL_UPSCALE_INPUT_HANDLE   0x4U
```

**描述**

用于通过[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)接口设置与超分输入纹理关联的OH_NativeBuffer handle。

使用此宏定义设置超分输入参数时，向接口传递的param值必须是与向[HMS_XEG_RenderNeuralUpscale](xengine-kit-xengine.md#ga4116ee476cb0e0c3a3897f89d9c48d09)接口传递的inputTexture纹理参数对应的合法的OH_NativeBuffer handle，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。 必选参数。

**起始版本：** 5.0.0(12)

### XEG_NEURAL_UPSCALE_SCISSOR

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_NEURAL_UPSCALE_SCISSOR   0x1U
```

**描述**

用于通过[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)接口设置超分的裁剪窗口参数，裁剪窗口用于确定对输入图像采样的区域。

使用此宏定义设置裁剪窗口参数时，向接口传递的param值必须是长度为4的无符号整数数组，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。数组中的值依次为：x, y, width, height，其中x、y确定裁剪窗口的左下角，width、height分别确定裁剪窗口的宽和高。 可选参数，不设置裁剪窗口参数时的默认值为(0, 0, 输入纹理的宽, 输入纹理的高)。

**起始版本：** 5.0.0(12)

### XEG_NEURAL_UPSCALE_SHARPNESS

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_NEURAL_UPSCALE_SHARPNESS   0x2U
```

**描述**

用于通过[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)接口设置超分的锐化度参数，锐化度的建议取值范围为[0, 1]。

使用此宏定义设置超分的锐化度参数时，向接口传递的param值必须是指向一个float值的合法指针，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。 可选参数，不设置锐化度参数时的默认值为0.2。

**起始版本：** 5.0.0(12)

### XEG_NEURAL_UPSCALE_VERSION

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_NEURAL_UPSCALE_VERSION   1
```

**描述**

XEngine空域AI超分扩展特性版本号。

**起始版本：** 5.0.0(12)

### XEG_spatial_upscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_spatial_upscale   1
```

**描述**

XEngine空域GPU超分扩展特性宏定义。

**起始版本：** 5.0.0(12)

### XEG_SPATIAL_UPSCALE_EXTENSION_NAME

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_SPATIAL_UPSCALE_EXTENSION_NAME   "XEG_spatial_upscale"
```

**描述**

XEngine空域GPU超分扩展特性名称。

**起始版本：** 5.0.0(12)

### XEG_SPATIAL_UPSCALE_SCISSOR

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_SPATIAL_UPSCALE_SCISSOR   0x1U
```

**描述**

用于设置[HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c)接口的SCISSOR参数。

使用此宏定义时通过[HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c)接口设置SCISSOR参数，向接口传递的param值必须是指向长度为4的无符号整数数组的指针，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。 SCISSOR四个值依次为裁剪窗口的左下角点的x与y的值和裁剪窗口的宽高。

**起始版本：** 5.0.0(12)

### XEG_SPATIAL_UPSCALE_SHARPNESS

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_SPATIAL_UPSCALE_SHARPNESS   0x2U
```

**描述**

用于设置[HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c)接口的SHARPNESS参数。

使用此宏定义时通过[HMS_XEG_SpatialUpscaleParameter](xengine-kit-xengine.md#ga2417b2947eed13e6b7529e3ae78c495c)接口设置SHARPNESS参数，向接口传递的param值必须是指向float类型的指针。SHARPNESS参数建议取值范围为[0, 1]，否则将产生未定义行为，如渲染效果不正确或者程序崩溃。 SHARPNESS参数越大锐化效果越强，不同风格图像锐化值需要调整，否则会导致过度锐化现象，如出现大量噪点。

**起始版本：** 5.0.0(12)

### XEG_SPATIAL_UPSCALE_VERSION

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_SPATIAL_UPSCALE_VERSION   1
```

**描述**

XEngine空域GPU超分扩展特性版本号。

**起始版本：** 5.0.0(12)

### XEG_temporal_upscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_temporal_upscale   1
```

**描述**

XEngine时域AI超分扩展特性宏定义。

**起始版本：** 5.0.0(12)

### XEG_TEMPORAL_UPSCALE_EXTENSION_NAME

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_TEMPORAL_UPSCALE_EXTENSION_NAME   "XEG_temporal_upscale"
```

**描述**

XEngine时域AI超分扩展特性名称。

**起始版本：** 5.0.0(12)

### XEG_TEMPORAL_UPSCALE_VERSION

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. #define XEG_TEMPORAL_UPSCALE_VERSION   1
```

**描述**

XEngine时域AI超分扩展特性版本号。

**起始版本：** 5.0.0(12)

## 类型定义说明

支持设备PhonePC/2in1TabletTV

### PFN_HMS_XEG_ADAPTIVEVRSPARAMETER

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(GL_APIENTRYP PFN_HMS_XEG_ADAPTIVEVRSPARAMETER) (GLenum pname, GLvoid *param)
```

**描述**

设置自适应VRS输入参数的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| pname | 输入参数的枚举名，取值范围是[XEG_ADAPTIVE_VRS_INPUT_SIZE](xengine-kit-xengine.md#ga6a7b49b0c0d6c24f7dd72b5fb6eb6f2d)、[XEG_ADAPTIVE_VRS_INPUT_REGION](xengine-kit-xengine.md#gab55ae6ab39bdbc7996c3418d8191b766)、[XEG_ADAPTIVE_VRS_TEXEL_SIZE](xengine-kit-xengine.md#ga79873145c47e76660e46c5fe514bf7b7)、[XEG_ADAPTIVE_VRS_ERROR_SENSITIVITY](xengine-kit-xengine.md#gaa5cb2a36860eae7194d20924d8b434e3)、[XEG_ADAPTIVE_VRS_FLIP](xengine-kit-xengine.md#ga981b969c3fe1c6673570413201b0b5a9)。 |
| param | 输入参数值，取值详见输入参数枚举名的说明。 |

### PFN_HMS_XEG_APPLYADAPTIVEVRS

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(GL_APIENTRYP PFN_HMS_XEG_APPLYADAPTIVEVRS) (GLuint shadingRateImage)
```

**描述**

将着色率图像应用到渲染目标中的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| shadingRateImage | 计算得到的着色率图像，传入0表示关闭自适应VRS。 |

### PFN_HMS_XEG_CmdDispatchAdaptiveVRS

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(VKAPI_PTR * PFN_HMS_XEG_CmdDispatchAdaptiveVRS) (VkCommandBuffer commandBuffer, XEG_AdaptiveVRS xegAdaptiveVRS, XEG_AdaptiveVRSDescription *pXegAdaptiveVRSDescription)
```

**描述**

执行计算自适应可变着色率命令的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| commandBuffer | 当前记录命令的VkCommandBuffer，此VkCommandBuffer必须被提交到vkQueueSubmit，否则无法执行。 |
| xegAdaptiveVRS | 已创建的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
| pXegAdaptiveVRSDescription | 下发命令的参数结构体[XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md)的指针，不允许为空。 |

### PFN_HMS_XEG_CmdRenderSpatialUpscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(VKAPI_PTR * PFN_HMS_XEG_CmdRenderSpatialUpscale) (VkCommandBuffer commandBuffer, XEG_SpatialUpscale xegSpatialUpscale, XEG_SpatialUpscaleDescription *pXegSpatialUpscaleDescription)
```

**描述**

执行空域GPU超分渲染命令的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| commandBuffer | 当前记录命令的VkCommandBuffer，此VkCommandBuffer必须被提交到vkQueueSubmit，否则无法执行超分。 |
| xegSpatialUpscale | 已创建的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
| pXegSpatialUpscaleDescription | 渲染命令的参数结构体[XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md)的指针，不允许为空。 |

### PFN_HMS_XEG_CmdRenderTemporalUpscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(VKAPI_ATTR * PFN_HMS_XEG_CmdRenderTemporalUpscale) (VkCommandBuffer commandBuffer, XEG_TemporalUpscale temporalUpscale, XEG_TemporalUpscaleDescription *pDescription)
```

**描述**

执行时域AI超分渲染命令的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| commandBuffer | Vulkan命令缓冲对象，需要是Primary类型。 |
| temporalUpscale | 已创建的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |
| pDescription | 超分渲染输入信息结构体[XEG_TemporalUpscaleDescription](xengine-kit-xeg-temporalupscaledescription.md)的指针，不允许为空。 |

### PFN_HMS_XEG_CreateAdaptiveVRS

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef VkResult(VKAPI_PTR * PFN_HMS_XEG_CreateAdaptiveVRS) (VkDevice device, const XEG_AdaptiveVRSCreateInfo *pXegAdaptiveVRSCreateInfo, XEG_AdaptiveVRS *pXegAdaptiveVRS)
```

**描述**

创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| device | 必须是当前使用的VkDevice。 |
| pXegAdaptiveVRSCreateInfo | 结构体[XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md)的指针，不允许为空。 |
| pXegAdaptiveVRS | 指向句柄的指针，创建的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)在此句柄中返回。 |

**返回：**

返回一个VkResult类型的错误码，返回值为VK_SUCCESS表示执行成功。

### PFN_HMS_XEG_CreateSpatialUpscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef VkResult(VKAPI_PTR * PFN_HMS_XEG_CreateSpatialUpscale) (VkDevice device, const XEG_SpatialUpscaleCreateInfo *pXegSpatialUpscaleCreateInfo, XEG_SpatialUpscale *pXegSpatialUpscale)
```

**描述**

创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| device | 必须是当前使用的VkDevice。 |
| pXegSpatialUpscaleCreateInfo | 结构体[XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md)的指针，不允许为空。 |
| pXegSpatialUpscale | 指向句柄的指针，创建的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)在此句柄中返回。 |

**返回：**

返回一个VkResult类型的错误码，返回值为VK_SUCCESS表示执行成功。

### PFN_HMS_XEG_CreateTemporalUpscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef VkResult(VKAPI_ATTR * PFN_HMS_XEG_CreateTemporalUpscale) (VkDevice device, XEG_TemporalUpscaleCreateInfo *pTemporalUpscaleInfo, XEG_TemporalUpscale *pTemporalUpscale)
```

**描述**

创建[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| device | 必须是当前使用的VkDevice。 |
| pTemporalUpscaleInfo | 超分实例句柄创建信息结构体[XEG_TemporalUpscaleCreateInfo](xengine-kit-xeg-temporalupscalecreateinfo.md)的指针，不允许为空。 |
| pTemporalUpscale | 指向句柄的指针，创建的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)在此句柄中返回。 |

**返回：**

返回一个VkResult类型的错误码，返回值为VK_SUCCESS表示执行成功。

### PFN_HMS_XEG_DestroyAdaptiveVRS

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(VKAPI_PTR * PFN_HMS_XEG_DestroyAdaptiveVRS) (XEG_AdaptiveVRS xegAdaptiveVRS)
```

**描述**

销毁[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| xegAdaptiveVRS | 已创建的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |

### PFN_HMS_XEG_DestroySpatialUpscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(VKAPI_PTR * PFN_HMS_XEG_DestroySpatialUpscale) (XEG_SpatialUpscale xegSpatialUpscale)
```

**描述**

销毁[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| xegSpatialUpscale | 已创建的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |

### PFN_HMS_XEG_DestroyTemporalUpscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(VKAPI_ATTR * PFN_HMS_XEG_DestroyTemporalUpscale) (XEG_TemporalUpscale temporalUpscale)
```

**描述**

销毁[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| temporalUpscale | 需要销毁的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |

### PFN_HMS_XEG_DISPATCHADAPTIVEVRS

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(GL_APIENTRYP PFN_HMS_XEG_DISPATCHADAPTIVEVRS) (GLfloat *reprojectionMatrix, GLuint inputColorImage, GLuint inputDepthImage, GLuint shadingRateImage)
```

**描述**

计算着色率图像的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| reprojectionMatrix | 当前帧和上一帧进行计算的结果矩阵的指针，计算公式为：（上一帧投影矩阵\* 上一帧的观察矩阵）\* （（当前帧的投影矩阵\* 当前帧的观察矩阵）的逆矩阵），矩阵必须是4\*4列主序的矩阵。可选参数，非空时画质较优。 |
| inputColorImage | 上一帧渲染管线最终渲染结果颜色附件纹理ID。 |
| inputDepthImage | 当前帧渲染管线最终渲染结果深度附件纹理ID。 |
| shadingRateImage | 用于生成着色率图信息的纹理ID，需用户创建并输入。 |

说明

纹理类型需要是GL_TEXTURE_2D且mipLevels为1。

### PFN_HMS_XEG_EnumerateDeviceExtensionProperties

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef VkResult(VKAPI_PTR * PFN_HMS_XEG_EnumerateDeviceExtensionProperties) (VkPhysicalDevice physicalDevice, uint32_t *pPropertyCount, XEG_ExtensionProperties *pProperties)
```

**描述**

XEngine Vulkan扩展特性查询接口函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| physicalDevice | 当前使用的Vulkan物理设备。 |
| pPropertyCount | 查询或传入扩展特性的数量，当**pProperties**为nullptr时返回当前支持的XEngine扩展特性数量。 当传入的**propertyCount**大于或等于真实支持的XEngine扩展特性数量时，通过**pProperties**返回查询信息，返回结果为VK_SUCCESS。 当传入的**propertyCount**小于真实支持的XEngine扩展特性数量时，通过**pProperties**返回查询信息，但返回结果为VK_INCOMPLETE。 |
| pProperties | 查询到的XEngine扩展特性，通过结构体[XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md)指针返回。 |

**返回：**

返回VkResult类型错误码，查询成功时返回值为VK_SUCCESS。 当**pProperties**不为nullptr且传入的**propertyCount**小于实际支持的XEngine扩展特性数量时返回值为VK_INCOMPLETE，表示查询特性不完整。

### PFN_HMS_XEG_GETSTRING

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef const GLubyte*(GL_APIENTRYP PFN_HMS_XEG_GETSTRING) (GLenum name)
```

**描述**

XEngine GLES扩展特性查询接口函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| name | 输入参数的枚举名，取值范围为[XEG_EXTENSIONS](xengine-kit-xengine.md#gadbf5680b08f4d6b9705e5f9d7b87c9b1)。 |

**返回：**

当参数为[XEG_EXTENSIONS](xengine-kit-xengine.md#gadbf5680b08f4d6b9705e5f9d7b87c9b1)时，返回XEngine支持的空格分隔的扩展列表，注意扩展名不包含空格字符。查询结果异常则返回空。

### PFN_HMS_XEG_NEURALUPSCALEPARAMETER

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(GL_APIENTRYP PFN_HMS_XEG_NEURALUPSCALEPARAMETER) (GLenum pname, GLvoid *param)
```

**描述**

设置空域AI超分输入参数的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| pname | 输入参数的枚举名，取值范围为[XEG_NEURAL_UPSCALE_SCISSOR](xengine-kit-xengine.md#ga7c8053d0e95459262ccb5a0ffb67cc0c)、[XEG_NEURAL_UPSCALE_SHARPNESS](xengine-kit-xengine.md#ga0263214ebc53cbafc62ba5e88cfa6f2c)、[XEG_NEURAL_UPSCALE_INPUT_HANDLE](xengine-kit-xengine.md#ga372cad7d79e51c577c61803f0a6d1e3d)。 |
| param | 输入参数的值，取值详见输入参数枚举名的说明。 |

### PFN_HMS_XEG_RENDERNEURALUPSCALE

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(GL_APIENTRYP PFN_HMS_XEG_RENDERNEURALUPSCALE) (GLuint inputTexture)
```

**描述**

执行空域AI超分渲染命令的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| inputTexture | 超分输入纹理。输入纹理是GL_TEXTURE_2D类型且mipLevels为1，纹理的宽度取值范围是[448, 1728]，否则可能会引起AI推理结果错误。此输入纹理必须是由OH_NativeBuffer创建的，并需要在调用此接口前将OH_NativeBuffer对应的handle设置为超分的输入参数，详见接口[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)。 |

### PFN_HMS_XEG_RENDERSPATIALUPSCALE

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(GL_APIENTRYP PFN_HMS_XEG_RENDERSPATIALUPSCALE) (GLuint inputTexture)
```

**描述**

执行空域GPU超分渲染命令的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| inputTexture | 指定输入纹理，输入纹理是GL_TEXTURE_2D类型且mipLevels为1。此纹理必须在调用此接口前创建好，否则会导致渲染失败，如黑屏问题。 |

### PFN_HMS_XEG_SPATIALUPSCALEPARAMETER

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void(GL_APIENTRYP PFN_HMS_XEG_SPATIALUPSCALEPARAMETER) (GLenum pname, GLvoid *param)
```

**描述**

设置空域GPU超分输入参数的函数指针定义。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| pname | 输入参数的枚举名，取值范围为[XEG_SPATIAL_UPSCALE_SCISSOR](xengine-kit-xengine.md#gaf68f7ddccf7eb4c3ad8427015eaa88f8)、[XEG_SPATIAL_UPSCALE_SHARPNESS](xengine-kit-xengine.md#gabda47733d483bd79f46918587558013f)。 |
| param | 输入参数值，取值详见输入参数枚举名的说明。 |

### XEG_AdaptiveVRS

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VK_DEFINE_HANDLE(XEG_AdaptiveVRS)
```

**描述**

[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)的句柄。

**起始版本：** 5.0.0(12)

### XEG_AdaptiveVRSCreateInfo

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct XEG_AdaptiveVRSCreateInfo XEG_AdaptiveVRSCreateInfo
```

**描述**

此结构体描述创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象的参数信息，当结构体中的信息变化时，需要创建新的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。

**起始版本：** 5.0.0(12)

### XEG_AdaptiveVRSDescription

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct XEG_AdaptiveVRSDescription XEG_AdaptiveVRSDescription
```

**描述**

此结构体描述下发绘制着色率纹理命令需要的参数信息，每一帧都需要进行更新。

**起始版本：** 5.0.0(12)

### XEG_ExtensionProperties

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct XEG_ExtensionProperties XEG_ExtensionProperties
```

**描述**

此结构体描述通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询到的XEngine扩展特性集合。

**起始版本：** 5.0.0(12)

### XEG_SpatialUpscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VK_DEFINE_HANDLE(XEG_SpatialUpscale)
```

**描述**

[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)的句柄。

**起始版本：** 5.0.0(12)

### XEG_SpatialUpscaleCreateInfo

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct XEG_SpatialUpscaleCreateInfo XEG_SpatialUpscaleCreateInfo
```

**描述**

此结构体描述创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象的信息，当结构体中的信息变化时，需要创建新的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。

**起始版本：** 5.0.0(12)

### XEG_SpatialUpscaleDescription

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct XEG_SpatialUpscaleDescription XEG_SpatialUpscaleDescription
```

**描述**

此结构体描述下发空域GPU超分渲染命令时需要的图像信息。

**起始版本：** 5.0.0(12)

### XEG_TemporalUpscale

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VK_DEFINE_HANDLE(XEG_TemporalUpscale)
```

**描述**

[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)的句柄。

**起始版本：** 5.0.0(12)

### XEG_TemporalUpscaleCreateInfo

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct XEG_TemporalUpscaleCreateInfo XEG_TemporalUpscaleCreateInfo
```

**描述**

此结构体描述创建[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象的信息。当结构体中的信息变化时，需要创建新的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。

**起始版本：** 5.0.0(12)

### XEG_TemporalUpscaleDescription

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct XEG_TemporalUpscaleDescription XEG_TemporalUpscaleDescription
```

**描述**

此结构体描述下发时域AI超分渲染命令时的输入信息。

**起始版本：** 5.0.0(12)

## 函数说明

支持设备PhonePC/2in1TabletTV

### HMS_XEG_AdaptiveVRSParameter()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. GL_APICALL void GL_APIENTRY HMS_XEG_AdaptiveVRSParameter (GLenum pname, GLvoid * param)
```

**描述**

设置自适应VRS的参数。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| pname | 输入参数的枚举名，取值范围是[XEG_ADAPTIVE_VRS_INPUT_SIZE](xengine-kit-xengine.md#ga6a7b49b0c0d6c24f7dd72b5fb6eb6f2d)、[XEG_ADAPTIVE_VRS_INPUT_REGION](xengine-kit-xengine.md#gab55ae6ab39bdbc7996c3418d8191b766)、[XEG_ADAPTIVE_VRS_TEXEL_SIZE](xengine-kit-xengine.md#ga79873145c47e76660e46c5fe514bf7b7)、[XEG_ADAPTIVE_VRS_ERROR_SENSITIVITY](xengine-kit-xengine.md#gaa5cb2a36860eae7194d20924d8b434e3)、[XEG_ADAPTIVE_VRS_FLIP](xengine-kit-xengine.md#ga981b969c3fe1c6673570413201b0b5a9)。 |
| param | 输入参数值，取值详见输入参数枚举名的说明。 |

### HMS_XEG_ApplyAdaptiveVRS()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. GL_APICALL void GL_APIENTRY HMS_XEG_ApplyAdaptiveVRS (GLuint shadingRateImage)
```

**描述**

将着色率图像应用到渲染目标中。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| shadingRateImage | 计算得到的着色率图像，传入0表示关闭自适应VRS。 |

### HMS_XEG_CmdDispatchAdaptiveVRS()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR void VKAPI_CALL HMS_XEG_CmdDispatchAdaptiveVRS (VkCommandBuffer commandBuffer, XEG_AdaptiveVRS xegAdaptiveVRS, XEG_AdaptiveVRSDescription * pXegAdaptiveVRSDescription)
```

**描述**

执行计算自适应可变着色率命令。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| commandBuffer | 当前记录命令的VkCommandBuffer，此VkCommandBuffer必须被提交到vkQueueSubmit，否则无法执行。 |
| xegAdaptiveVRS | 已创建的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |
| pXegAdaptiveVRSDescription | 下发命令的参数结构体[XEG_AdaptiveVRSDescription](xengine-kit-xeg-adaptivevrsdescription.md)的指针，不允许为空。 |

### HMS_XEG_CmdRenderSpatialUpscale()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR void VKAPI_CALL HMS_XEG_CmdRenderSpatialUpscale (VkCommandBuffer commandBuffer, XEG_SpatialUpscale xegSpatialUpscale, XEG_SpatialUpscaleDescription * pXegSpatialUpscaleDescription)
```

**描述**

执行空域GPU超分渲染命令。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| commandBuffer | 当前记录命令的VkCommandBuffer，此VkCommandBuffer必须被提交到vkQueueSubmit，否则无法执行超分。 |
| xegSpatialUpscale | 已创建的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |
| pXegSpatialUpscaleDescription | 渲染命令的参数结构体[XEG_SpatialUpscaleDescription](xengine-kit-xeg-spatialupscaledescription.md)的指针，不允许为空。 |

### HMS_XEG_CmdRenderTemporalUpscale()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR void VKAPI_CALL HMS_XEG_CmdRenderTemporalUpscale (VkCommandBuffer commandBuffer, XEG_TemporalUpscale temporalUpscale, XEG_TemporalUpscaleDescription * pDescription)
```

**描述**

执行时域AI超分渲染命令。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| commandBuffer | Vulkan命令缓冲对象，需要是Primary类型。 |
| temporalUpscale | 已创建的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |
| pDescription | 超分渲染输入信息结构体[XEG_TemporalUpscaleDescription](xengine-kit-xeg-temporalupscaledescription.md)的指针，不允许为空。 |

### HMS_XEG_CreateAdaptiveVRS()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR VkResult VKAPI_CALL HMS_XEG_CreateAdaptiveVRS (VkDevice device, XEG_AdaptiveVRSCreateInfo * pXegAdaptiveVRSCreateInfo, XEG_AdaptiveVRS * pXegAdaptiveVRS)
```

**描述**

创建[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| device | 必须是当前使用的VkDevice。 |
| pXegAdaptiveVRSCreateInfo | 结构体[XEG_AdaptiveVRSCreateInfo](xengine-kit-xeg-adaptivevrscreateinfo.md)的指针，不允许为空。 |
| pXegAdaptiveVRS | 指向句柄的指针，创建的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)在此句柄中返回。 |

**返回：**

返回一个VkResult类型的错误码，返回值为VK_SUCCESS表示执行成功。

### HMS_XEG_CreateSpatialUpscale()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR VkResult VKAPI_CALL HMS_XEG_CreateSpatialUpscale (VkDevice device, const XEG_SpatialUpscaleCreateInfo * pXegSpatialUpscaleCreateInfo, XEG_SpatialUpscale * pXegSpatialUpscale)
```

**描述**

创建[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| device | 必须是当前使用的VkDevice。 |
| pXegSpatialUpscaleCreateInfo | 结构体[XEG_SpatialUpscaleCreateInfo](xengine-kit-xeg-spatialupscalecreateinfo.md)的指针，不允许为空。 |
| pXegSpatialUpscale | 指向句柄的指针，创建的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)在此句柄中返回。 |

**返回：**

返回一个VkResult类型的错误码，返回值为VK_SUCCESS表示执行成功。

### HMS_XEG_CreateTemporalUpscale()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR VkResult VKAPI_CALL HMS_XEG_CreateTemporalUpscale (VkDevice device, XEG_TemporalUpscaleCreateInfo * pTemporalUpscaleInfo, XEG_TemporalUpscale * pTemporalUpscale)
```

**描述**

创建[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| device | 必须是当前使用的VkDevice。 |
| pTemporalUpscaleInfo | 超分实例句柄创建信息结构体[XEG_TemporalUpscaleCreateInfo](xengine-kit-xeg-temporalupscalecreateinfo.md)的指针，不允许为空。 |
| pTemporalUpscale | 指向句柄的指针，创建的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)在此句柄中返回。 |

**返回：**

返回一个VkResult类型的错误码，返回值为VK_SUCCESS表示执行成功。

### HMS_XEG_DestroyAdaptiveVRS()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR void VKAPI_CALL HMS_XEG_DestroyAdaptiveVRS (XEG_AdaptiveVRS xegAdaptiveVRS)
```

**描述**

销毁[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| xegAdaptiveVRS | 已创建的[XEG_AdaptiveVRS](xengine-kit-xengine.md#gaf385d8438ae285689c33e3504da63be3)对象。 |

### HMS_XEG_DestroySpatialUpscale()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR void VKAPI_CALL HMS_XEG_DestroySpatialUpscale (XEG_SpatialUpscale xegSpatialUpscale)
```

**描述**

销毁[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| xegSpatialUpscale | 已创建的[XEG_SpatialUpscale](xengine-kit-xengine.md#ga5b547e232c531234377aa20ea14c71ad)对象。 |

### HMS_XEG_DestroyTemporalUpscale()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR void VKAPI_CALL HMS_XEG_DestroyTemporalUpscale (XEG_TemporalUpscale temporalUpscale)
```

**描述**

销毁[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| temporalUpscale | 需要销毁的[XEG_TemporalUpscale](xengine-kit-xengine.md#gaf2e957e49c5c01708f7e3546c62951db)对象。 |

### HMS_XEG_DispatchAdaptiveVRS()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. GL_APICALL void GL_APIENTRY HMS_XEG_DispatchAdaptiveVRS (GLfloat * reprojectionMatrix, GLuint inputColorImage, GLuint inputDepthImage, GLuint shadingRateImage)
```

**描述**

计算着色率图像。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| reprojectionMatrix | 当前帧和上一帧进行计算的结果矩阵的指针，计算公式为：（上一帧投影矩阵\* 上一帧的观察矩阵）\* （（当前帧的投影矩阵\* 当前帧的观察矩阵）的逆矩阵），矩阵必须是4\*4列主序的矩阵。可选参数，非空时画质较优。 |
| inputColorImage | 上一帧渲染管线最终渲染结果颜色附件纹理ID。 |
| inputDepthImage | 当前帧渲染管线最终渲染结果深度附件纹理ID。 |
| shadingRateImage | 用于生成着色率图信息的纹理ID，需用户创建并输入。 |

说明

纹理类型需要是GL_TEXTURE_2D且mipLevels为1。

### HMS_XEG_EnumerateDeviceExtensionProperties()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. VKAPI_ATTR VkResult VKAPI_CALL HMS_XEG_EnumerateDeviceExtensionProperties (VkPhysicalDevice physicalDevice, uint32_t * pPropertyCount, XEG_ExtensionProperties * pProperties)
```

**描述**

XEngine Vulkan扩展特性查询接口。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| physicalDevice | 当前使用的Vulkan物理设备。 |
| pPropertyCount | 查询或传入扩展特性的数量，当**pProperties**为nullptr时返回当前支持的XEngine扩展特性数量。 当传入的**propertyCount**大于或等于真实支持的XEngine扩展特性数量时，通过**pProperties**返回查询信息，返回结果为VK_SUCCESS。 当传入的**propertyCount**小于真实支持的XEngine扩展特性数量时，通过**pProperties**返回查询信息，但返回结果为VK_INCOMPLETE。 |
| pProperties | 查询到的XEngine扩展特性，通过结构体[XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md)指针返回。 |

**返回：**

返回VkResult类型错误码，查询成功时返回值为VK_SUCCESS。 当**pProperties**不为nullptr且传入的**propertyCount**小于实际支持的XEngine扩展特性数量时返回值为VK_INCOMPLETE，表示查询特性不完整。

### HMS_XEG_GetString()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. const GLubyte* HMS_XEG_GetString (GLenum name)
```

**描述**

XEngine GLES扩展特性查询接口。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| name | 输入参数的枚举名，取值范围为[XEG_EXTENSIONS](xengine-kit-xengine.md#gadbf5680b08f4d6b9705e5f9d7b87c9b1)。 |

**返回：**

当参数为[XEG_EXTENSIONS](xengine-kit-xengine.md#gadbf5680b08f4d6b9705e5f9d7b87c9b1)时，返回XEngine支持的空格分隔的扩展列表，注意扩展名不包含空格字符。查询结果异常则返回空。

### HMS_XEG_NeuralUpscaleParameter()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. GL_APICALL void GL_APIENTRY HMS_XEG_NeuralUpscaleParameter (GLenum pname, GLvoid * param)
```

**描述**

设置空域AI超分输入参数。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| pname | 输入参数的枚举名，取值范围为[XEG_NEURAL_UPSCALE_SCISSOR](xengine-kit-xengine.md#ga7c8053d0e95459262ccb5a0ffb67cc0c)、[XEG_NEURAL_UPSCALE_SHARPNESS](xengine-kit-xengine.md#ga0263214ebc53cbafc62ba5e88cfa6f2c)、[XEG_NEURAL_UPSCALE_INPUT_HANDLE](xengine-kit-xengine.md#ga372cad7d79e51c577c61803f0a6d1e3d)。 |
| param | 输入参数值，取值详见输入参数枚举名的说明。 |

### HMS_XEG_RenderNeuralUpscale()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. GL_APICALL void GL_APIENTRY HMS_XEG_RenderNeuralUpscale (GLuint inputTexture)
```

**描述**

执行空域AI超分渲染命令。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| inputTexture | 超分输入纹理。输入纹理是GL_TEXTURE_2D类型且mipLevels为1，纹理的宽度取值范围是[448, 1728]，否则可能会引起AI推理结果错误。此输入纹理必须是由OH_NativeBuffer创建的，并需要在调用此接口前将OH_NativeBuffer对应的handle设置为超分的输入参数，详见接口[HMS_XEG_NeuralUpscaleParameter](xengine-kit-xengine.md#ga2be7ef2eeb3593dacbee27a18b437f03)。 |

### HMS_XEG_RenderSpatialUpscale()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. GL_APICALL void GL_APIENTRY HMS_XEG_RenderSpatialUpscale (GLuint inputTexture)
```

**描述**

执行空域GPU超分渲染命令。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| inputTexture | 指定输入纹理，输入纹理是GL_TEXTURE_2D类型且mipLevels为1。此纹理必须在调用此接口前创建好，否则会导致渲染失败，如黑屏问题。 |

### HMS_XEG_SpatialUpscaleParameter()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. GL_APICALL void GL_APIENTRY HMS_XEG_SpatialUpscaleParameter (GLenum pname, GLvoid * param)
```

**描述**

设置空域GPU超分输入参数。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| pname | 输入参数的枚举名，取值范围为[XEG_SPATIAL_UPSCALE_SCISSOR](xengine-kit-xengine.md#gaf68f7ddccf7eb4c3ad8427015eaa88f8)、[XEG_SPATIAL_UPSCALE_SHARPNESS](xengine-kit-xengine.md#gabda47733d483bd79f46918587558013f)。 |
| param | 输入参数值，取值详见输入参数枚举名的说明。 |
