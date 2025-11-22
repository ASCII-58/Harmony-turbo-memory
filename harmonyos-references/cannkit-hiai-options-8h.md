---
title: hiai_options.h-头文件-头文件和结构体-C API-CANN Kit（CANN 服务）-AI - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cannkit-hiai-options-8h
generated: '2025-10-18 19:02:01'
---

## 概述

支持设备PhonePC/2in1TabletTV

选项参数的接口。

支持设置动态shape、变更模型shape、设置数据排列格式、算子融合策略、量化配置、算子级调优、模型级调优、辅助调优、带宽模式等参数配置。

**库：** libhiai_foundation.so

**系统能力：** SystemCapability.AI.HiAIFoundation

**起始版本：** 4.1.0(11)

**相关模块：**[CANN](cannkit.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 枚举

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [HiAI_FormatMode](cannkit.md#hiai_formatmode) {  HIAI_FORMAT_MODE_NCHW = 0,  HIAI_FORMAT_MODE_ORIGIN = 1  } | 模型编译时数据的排列格式。 |
| [HiAI_DynamicShapeStatus](cannkit.md#hiai_dynamicshapestatus) {  HIAI_DYNAMIC_SHAPE_DISABLED = 0,  HIAI_DYNAMIC_SHAPE_ENABLED = 1  } | 是否使能编译前可变shape。 |
| [HiAI_DynamicShapeCacheMode](cannkit.md#hiai_dynamicshapecachemode) {  HIAI_DYNAMIC_SHAPE_CACHE_BUILT_MODEL = 0,  HIAI_DYNAMIC_SHAPE_CACHE_LOADED_MODEL = 1  } | 编译前可变shape支持的模式。 |
| [HiAI_ExecuteDevice](cannkit.md#hiai_executedevice) {  HIAI_EXECUTE_DEVICE_NPU = 0,  HIAI_EXECUTE_DEVICE_CPU = 1,  HIAI_EXECUTE_DEVICE_GPU = 2  } | 模型运行时支持的设备类型。 |
| [HiAI_FallbackMode](cannkit.md#hiai_fallbackmode) {  HIAI_FALLBACK_ENABLED = 0,  HIAI_FALLBACK_DISABLED = 1  } | 指定的硬件设备无法编译模型时，是否允许CANN Kit选择其他硬件设备，例如CPU。 |
| [HiAI_DeviceMemoryReusePlan](cannkit.md#hiai_devicememoryreuseplan) {  HIAI_DEVICE_MEMORY_REUSE_PLAN_UNSET = 0,  HIAI_DEVICE_MEMORY_REUSE_PLAN_LOW = 1,  HIAI_DEVICE_MEMORY_REUSE_PLAN_HIGH = 2  } | 设备内存复用配置选项。 |
| [HiAI_TuningStrategy](cannkit.md#hiai_tuningstrategy) {  HIAI_TUNING_STRATEGY_OFF = 0,  HIAI_TUNING_STRATEGY_ON_DEVICE_TUNING = 1,  HIAI_TUNING_STRATEGY_ON_DEVICE_PREPROCESS_TUNING = 2,  HIAI_TUNING_STRATEGY_ON_CLOUD_TUNING = 3  } | 模型优化策略配置选项。 |
| [HiAI_TuningMode](cannkit.md#hiai_tuningmode) {  HIAI_TUNING_MODE_UNSET = 0,  HIAI_TUNING_MODE_AUTO = 1,  HIAI_TUNING_MODE_HETER = 2  } | 辅助调优模式。 |
| [HiAI_BandMode](cannkit.md#hiai_bandmode) {  HIAI_BANDMODE_UNSET = 0,  HIAI_BANDMODE_LOW = 1,  HIAI_BANDMODE_NORMAL = 2,  HIAI_BANDMODE_HIGH = 3  } | 定义硬件之间带宽模式。 |
| [HiAI_OmType](cannkit.md#hiai_omtype) {  HIAI_OM_TYPE_OFF = 0,  HIAI_OM_TYPE_PROFILING = 1,  HIAI_OM_TYPE_DUMP = 2  } | 维测类型定义。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetInputTensorShapes](cannkit.md#hms_hiaioptions_setinputtensorshapes) (OH_NNCompilation \*compilation, NN_TensorDesc \*inputTensorDescs[], size_t shapeCount) | 编译时更新模型输入shape。 |
| size_t [HMS_HiAIOptions_GetInputTensorShapeSize](cannkit.md#hms_hiaioptions_getinputtensorshapesize) (const OH_NNCompilation \*compilation) | 查询选项参数中shape描述的个数。 |
| NN_TensorDesc \* [HMS_HiAIOptions_GetInputTensorShape](cannkit.md#hms_hiaioptions_getinputtensorshape) (const OH_NNCompilation \*compilation, size_t index) | 查询选项参数中指定索引的shape描述。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetFormatMode](cannkit.md#hms_hiaioptions_setformatmode) (OH_NNCompilation \*compilation, [HiAI_FormatMode](cannkit.md#hiai_formatmode) formatMode) | 设置模型编译时的数据排列格式。 |
| [HiAI_FormatMode](cannkit.md#hiai_formatmode) [HMS_HiAIOptions_GetFormatMode](cannkit.md#hms_hiaioptions_getformatmode) (const OH_NNCompilation \*compilation) | 查询模型编译参数中的数据排列格式。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetDynamicShapeStatus](cannkit.md#hms_hiaioptions_setdynamicshapestatus) (OH_NNCompilation \*compilation, [HiAI_DynamicShapeStatus](cannkit.md#hiai_dynamicshapestatus) status) | 设置编译前可变shape配置中的EnableMode参数。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetDynamicShapeMaxCache](cannkit.md#hms_hiaioptions_setdynamicshapemaxcache) (OH_NNCompilation \*compilation, size_t maxCacheCount) | 设置编译前可变shape配置中的最大缓存编译后模型数量。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetDynamicShapeCacheMode](cannkit.md#hms_hiaioptions_setdynamicshapecachemode) (OH_NNCompilation \*compilation, [HiAI_DynamicShapeCacheMode](cannkit.md#hiai_dynamicshapecachemode) mode) | 设置编译前可变shape配置中的缓存模式参数。 |
| [HiAI_DynamicShapeStatus](cannkit.md#hiai_dynamicshapestatus) [HMS_HiAIOptions_GetDynamicShapeStatus](cannkit.md#hms_hiaioptions_getdynamicshapestatus) (const OH_NNCompilation \*compilation) | 查询编译前可变shape配置中的状态参数。 |
| size_t [HMS_HiAIOptions_GetDynamicShapeMaxCache](cannkit.md#hms_hiaioptions_getdynamicshapemaxcache) (const OH_NNCompilation \*compilation) | 查询编译前可变shape配置中的最大缓存数量。 |
| [HiAI_DynamicShapeCacheMode](cannkit.md#hiai_dynamicshapecachemode) [HMS_HiAIOptions_GetDynamicShapeCacheMode](cannkit.md#hms_hiaioptions_getdynamicshapecachemode) (const OH_NNCompilation \*compilation) | 查询编译前可变shape配置中的cacheMode参数。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetOperatorDeviceOrder](cannkit.md#hms_hiaioptions_setoperatordeviceorder) (OH_NNCompilation \*compilation, const char \*operatorName, [HiAI_ExecuteDevice](cannkit.md#hiai_executedevice) \*executeDevices, size_t deviceCount) | 设置算子级调优配置中算子执行设备列表。 |
| size_t [HMS_HiAIOptions_GetOperatorDeviceCount](cannkit.md#hms_hiaioptions_getoperatordevicecount) (const OH_NNCompilation \*compilation, const char \*operatorName) | 查询算子级调优配置中指定算子的执行设备个数。 |
| [HiAI_ExecuteDevice](cannkit.md#hiai_executedevice) \* [HMS_HiAIOptions_GetOperatorDeviceOrder](cannkit.md#hms_hiaioptions_getoperatordeviceorder) (const OH_NNCompilation \*compilation, const char \*operatorName) | 查询算子级调优配置中指定算子的执行设备列表。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetModelDeviceOrder](cannkit.md#hms_hiaioptions_setmodeldeviceorder) (OH_NNCompilation \*compilation, [HiAI_ExecuteDevice](cannkit.md#hiai_executedevice) \*executeDevices, size_t deviceCount) | 设置模型级调优配置中模型执行设备列表。 |
| size_t [HMS_HiAIOptions_GetModelDeviceCount](cannkit.md#hms_hiaioptions_getmodeldevicecount) (const OH_NNCompilation \*compilation) | 查询模型级调优配置中模型的执行设备个数。 |
| [HiAI_ExecuteDevice](cannkit.md#hiai_executedevice) \* [HMS_HiAIOptions_GetModelDeviceOrder](cannkit.md#hms_hiaioptions_getmodeldeviceorder) (const OH_NNCompilation \*compilation) | 查询模型级调优配置中模型的执行设备列表。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetFallbackMode](cannkit.md#hms_hiaioptions_setfallbackmode) (OH_NNCompilation \*compilation, [HiAI_FallbackMode](cannkit.md#hiai_fallbackmode) fallbackMode) | 设置调优配置中的回滚模式。 |
| [HiAI_FallbackMode](cannkit.md#hiai_fallbackmode) [HMS_HiAIOptions_GetFallbackMode](cannkit.md#hms_hiaioptions_getfallbackmode) (const OH_NNCompilation \*compilation) | 查询调优配置中的回滚模式。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetDeviceMemoryReusePlan](cannkit.md#hms_hiaioptions_setdevicememoryreuseplan) (OH_NNCompilation \*compilation, [HiAI_DeviceMemoryReusePlan](cannkit.md#hiai_devicememoryreuseplan) deviceMemoryReusePlan) | 设置调优配置中的设备内存复用参数。 |
| [HiAI_DeviceMemoryReusePlan](cannkit.md#hiai_devicememoryreuseplan) [HMS_HiAIOptions_GetDeviceMemoryReusePlan](cannkit.md#hms_hiaioptions_getdevicememoryreuseplan) (const OH_NNCompilation \*compilation) | 查询调优配置中的设备内存复用参数。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetTuningStrategy](cannkit.md#hms_hiaioptions_settuningstrategy) (OH_NNCompilation \*compilation, [HiAI_TuningStrategy](cannkit.md#hiai_tuningstrategy) tuningStrategy) | 设置模型编译时的模型优化策略。 |
| [HiAI_TuningStrategy](cannkit.md#hiai_tuningstrategy) [HMS_HiAIOptions_GetTuningStrategy](cannkit.md#hms_hiaioptions_gettuningstrategy) (const OH_NNCompilation \*compilation) | 查询模型优化策略。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetQuantConfig](cannkit.md#hms_hiaioptions_setquantconfig) (OH_NNCompilation \*compilation, void \*data, size_t size) | 设置模型编译时量化配置。 |
| void \* [HMS_HiAIOptions_GetQuantConfigData](cannkit.md#hms_hiaioptions_getquantconfigdata) (const OH_NNCompilation \*compilation) | 查询量化配置的数据地址。 |
| size_t [HMS_HiAIOptions_GetQuantConfigSize](cannkit.md#hms_hiaioptions_getquantconfigsize) (const OH_NNCompilation \*compilation) | 查询量化配置的数据大小。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetTuningMode](cannkit.md#hms_hiaioptions_settuningmode) (OH_NNCompilation \*compilation, [HiAI_TuningMode](cannkit.md#hiai_tuningmode) tuningMode) | 选择辅助调优模式。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetTuningCacheDir](cannkit.md#hms_hiaioptions_settuningcachedir) (OH_NNCompilation \*compilation, const char \*cacheDir) | 设置辅助调优的缓存目录。 |
| [HiAI_TuningMode](cannkit.md#hiai_tuningmode) [HMS_HiAIOptions_GetTuningMode](cannkit.md#hms_hiaioptions_gettuningmode) (const OH_NNCompilation \*compilation) | 查询辅助调优模式。 |
| const char \* [HMS_HiAIOptions_GetTuningCacheDir](cannkit.md#hms_hiaioptions_gettuningcachedir) (const OH_NNCompilation \*compilation) | 查询辅助调优的缓存目录。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetBandMode](cannkit.md#hms_hiaioptions_setbandmode) (OH_NNCompilation \*compilation, [HiAI_BandMode](cannkit.md#hiai_bandmode) bandMode) | 设置NPU与周边硬件IO资源的带宽模式。 |
| [HiAI_BandMode](cannkit.md#hiai_bandmode) [HMS_HiAIOptions_GetBandMode](cannkit.md#hms_hiaioptions_getbandmode) (const OH_NNCompilation \*compilation) | 查询带宽模式。 |
| OH_NN_ReturnCode [HMS_HiAIOptions_SetOmOptions](cannkit.md#hms_hiaioptions_setomoptions)(OH_NNCompilation \*compilation, [HiAI_OmType](cannkit.md#hiai_omtype) type, const char \*outputDir) | 设置模型加载时的维测选项信息。 |
