---
title: hiai_single_op.h-头文件-头文件和结构体-C API-CANN Kit（CANN 服务）-AI - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cannkit-hiai-single-op-8h
generated: '2025-10-18 19:02:01'
---

## 概述

支持设备PhonePC/2in1TabletTV

定义CANN Kit单算子接口，用于单算子的创建、计算以及Tensor和Buffer的管理。

**库：** libhiai_foundation.so

**系统能力：** SystemCapability.AI.HiAIFoundation

**起始版本：** 5.0.0(12)

**相关模块：**[CANN](cannkit.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 结构体

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| struct [HiAISingleOpDescriptor_ConvolutionParam](cannkit-sopdesc-convparam.md) | [HMS_HiAISingleOpDescriptor_CreateConvolution](cannkit.md#hms_hiaisingleopdescriptor_createconvolution)输入参数。 |
| struct [HiAI_SingleOpExecutorConvolutionParam](cannkit-sopexec-convparam.md) | [HMS_HiAISingleOpExecutor_CreateConvolution](cannkit.md#hms_hiaisingleopexecutor_createconvolution)输入参数。 |
| struct [HiAI_SingleOpExecutorFusedConvolutionActivationParam](cannkit-sopexec-fusedconv-actparam.md) | [HMS_HiAISingleOpExecutor_CreateFusedConvolutionActivation](cannkit.md#hms_hiaisingleopexecutor_createfusedconvolutionactivation)输入参数。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| typedef struct [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) | 单算子Tensor描述的句柄。 |
| typedef struct [HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer) [HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer) | 单算子Buffer句柄。 |
| typedef struct [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) | 单算子Tensor句柄。 |
| typedef struct [HiAI_SingleOpOptions](cannkit.md#hiai_singleopoptions) [HiAI_SingleOpOptions](cannkit.md#hiai_singleopoptions) | 单算子选项句柄。 |
| typedef struct [HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor) [HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor) | 单算子的算子描述句柄。 |
| typedef struct [HiAISingleOpDescriptor_ConvolutionParam](cannkit-sopdesc-convparam.md) | [HMS_HiAISingleOpDescriptor_CreateConvolution](cannkit.md#hms_hiaisingleopdescriptor_createconvolution)输入参数。 |
| typedef struct [HiAI_SingleOpExecutorConvolutionParam](cannkit-sopexec-convparam.md) | [HMS_HiAISingleOpExecutor_CreateConvolution](cannkit.md#hms_hiaisingleopexecutor_createconvolution)输入参数。 |
| typedef struct [HiAI_SingleOpExecutorFusedConvolutionActivationParam](cannkit-sopexec-fusedconv-actparam.md) | [HMS_HiAISingleOpExecutor_CreateFusedConvolutionActivation](cannkit.md#hms_hiaisingleopexecutor_createfusedconvolutionactivation)输入参数。 |
| typedef struct [HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor) [HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor) | 单算子执行器句柄。 |

### 枚举

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [HiAI_SingleOpDataType](cannkit.md#hiai_singleopdatatype) {  HIAI_SINGLEOP_DT_FLOAT = 0,  HIAI_SINGLEOP_DT_FLOAT16 = 1,  HIAI_SINGLEOP_DT_UNDEFINED = 17  } | 单算子张量数据类型枚举。 |
| [HiAI_SingleOpFormat](cannkit.md#hiai_singleopformat) {  HIAI_SINGLEOP_FORMAT_NCHW = 0,  HIAI_SINGLEOP_FORMAT_NHWC = 1,  HIAI_SINGLEOP_FORMAT_ND = 2,  HIAI_SINGLEOP_FORMAT_NC1HWC0 = 3,  HIAI_SINGLEOP_FORMAT_NC4HW4 = 28,  HIAI_SINGLEOP_FORMAT_NC8HW8 = 31,  HIAI_SINGLEOP_FORMAT_RESERVED = 255  } | 单算子张量排布格式枚举。 |
| [HiAI_SingleOpConvMode](cannkit.md#hiai_singleopconvmode) {  HIAI_SINGLEOP_CONV_MODE_COMMON = 0,  HIAI_SINGLEOP_CONV_MODE_TRANSPOSED = 1,  HIAI_SINGLEOP_CONV_MODE_DEPTHWISE = 2  } | 单算子卷积模式枚举。 |
| [HiAI_SingleOpPadMode](cannkit.md#hiai_singleoppadmode) {  HIAI_SINGLEOP_PAD_MODE_SPECIFIC = 0,  HIAI_SINGLEOP_PAD_MODE_SAME = 1,  HIAI_SINGLEOP_PAD_MODE_SAME_UPPER = 2,  HIAI_SINGLEOP_PAD_MODE_SAME_LOWER = 3,  HIAI_SINGLEOP_PAD_MODE_VALID = 4  } | 单算子填充模式枚举。 |
| [HiAI_SingleOpActivationType](cannkit.md#hiai_singleopactivationtype) {  HIAI_SINGLEOP_ACTIVATION_TYPE_RELU = 0,  HIAI_SINGLEOP_ACTIVATION_TYPE_RELU6 = 1  } | 单算子激活模式枚举。 |
| [HiAI_SingleOpSupportStatus](cannkit.md#hiai_singleopsupportstatus) {  HIAI_SINGLEOP_OPTIMIZED = 0,  HIAI_SINGLEOP_COMMON = 1,  HIAI_SINGLEOP_UNSUPPORTED = 2  } | 单算子支持状态枚举。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \* [HMS_HiAISingleOpTensorDesc_Create](cannkit.md#hms_hiaisingleoptensordesc_create) (const int64_t \*dims, size_t dimNum, [HiAI_SingleOpDataType](cannkit.md#hiai_singleopdatatype) dataType, [HiAI_SingleOpFormat](cannkit.md#hiai_singleopformat) format, bool isVirtual) | 创建[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)对象。 |
| size_t [HMS_HiAISingleOpTensorDesc_GetDimensionCount](cannkit.md#hms_hiaisingleoptensordesc_getdimensioncount) (const [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*tensorDesc) | 查询[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)的维度数量。 |
| int64_t [HMS_HiAISingleOpTensorDesc_GetDimension](cannkit.md#hms_hiaisingleoptensordesc_getdimension) (const [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*tensorDesc, size_t index) | 查询[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)指定索引的维度长度。 |
| [HiAI_SingleOpDataType](cannkit.md#hiai_singleopdatatype) [HMS_HiAISingleOpTensorDesc_GetDataType](cannkit.md#hms_hiaisingleoptensordesc_getdatatype) (const [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*tensorDesc) | 查询[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)的数据类型。 |
| [HiAI_SingleOpFormat](cannkit.md#hiai_singleopformat) [HMS_HiAISingleOpTensorDesc_GetFormat](cannkit.md#hms_hiaisingleoptensordesc_getformat) (const [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*tensorDesc) | 查询[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)的排布格式。 |
| bool [HMS_HiAISingleOpTensorDesc_IsVirtual](cannkit.md#hms_hiaisingleoptensordesc_isvirtual) (const [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*tensorDesc) | 查询[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)是否为虚拟张量。 |
| size_t [HMS_HiAISingleOpTensorDesc_GetByteSize](cannkit.md#hms_hiaisingleoptensordesc_getbytesize) (const [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*tensorDesc) | 查询基于[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)的维度和数据类型计算的数据占用字节数。 |
| void [HMS_HiAISingleOpTensorDesc_Destroy](cannkit.md#hms_hiaisingleoptensordesc_destroy) ([HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*\*tensorDesc) | 释放[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)对象。 |
| [HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer) \* [HMS_HiAISingleOpBuffer_Create](cannkit.md#hms_hiaisingleopbuffer_create) (size_t dataSize) | 按照指定的内存大小创建[HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer)对象。 |
| size_t [HMS_HiAISingleOpBuffer_GetSize](cannkit.md#hms_hiaisingleopbuffer_getsize) (const [HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer) \*buffer) | 查询[HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer)的字节大小。 |
| void \* [HMS_HiAISingleOpBuffer_GetData](cannkit.md#hms_hiaisingleopbuffer_getdata) (const [HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer) \*buffer) | 查询[HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer)的内存地址。 |
| OH_NN_ReturnCode [HMS_HiAISingleOpBuffer_Destroy](cannkit.md#hms_hiaisingleopbuffer_destroy) ([HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer) \*\*buffer) | 释放[HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer)对象。 |
| [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \* [HMS_HiAISingleOpTensor_CreateFromTensorDesc](cannkit.md#hms_hiaisingleoptensor_createfromtensordesc) (const [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*desc) | 根据[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)创建[HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor)对象。 |
| [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \* [HMS_HiAISingleOpTensor_CreateFromSingleOpBuffer](cannkit.md#hms_hiaisingleoptensor_createfromsingleopbuffer) (const [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*desc, void \*data, size_t dataSize) | 根据[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)、[HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer)的内存地址和数据大小创建[HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor)对象。 |
| [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \* [HMS_HiAISingleOpTensor_CreateFromConst](cannkit.md#hms_hiaisingleoptensor_createfromconst) (const [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*desc, void \*data, size_t dataSize) | 根据[HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc)、常量数据（如卷积权重、偏置等）的内存地址和数据大小创建[HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor)对象。 |
| [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \* [HMS_HiAISingleOpTensor_GetTensorDesc](cannkit.md#hms_hiaisingleoptensor_gettensordesc) (const [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \*tensor) | 获取[HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor)的Tensor描述。 |
| [HiAI_SingleOpBuffer](cannkit.md#hiai_singleopbuffer) \* [HMS_HiAISingleOpTensor_GetBuffer](cannkit.md#hms_hiaisingleoptensor_getbuffer) (const [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \*tensor) | 获取[HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor)的Buffer。 |
| OH_NN_ReturnCode [HMS_HiAISingleOpTensor_Destroy](cannkit.md#hms_hiaisingleoptensor_destroy) ([HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \*\*tensor) | 释放[HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor)对象。 |
| [HiAI_SingleOpOptions](cannkit.md#hiai_singleopoptions) \* [HMS_HiAISingleOpOptions_Create](cannkit.md#hms_hiaisingleopoptions_create) (void) | 创建[HiAI_SingleOpOptions](cannkit.md#hiai_singleopoptions)对象。 |
| void [HMS_HiAISingleOpOptions_Destroy](cannkit.md#hms_hiaisingleopoptions_destroy) ([HiAI_SingleOpOptions](cannkit.md#hiai_singleopoptions) \*\*options) | 释放[HiAI_SingleOpOptions](cannkit.md#hiai_singleopoptions)对象。 |
| [HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor) \* [HMS_HiAISingleOpDescriptor_CreateConvolution](cannkit.md#hms_hiaisingleopdescriptor_createconvolution) ([HiAISingleOpDescriptor_ConvolutionParam](cannkit-sopdesc-convparam.md) param) | 创建卷积类（普通卷积、转置卷积、深度卷积）的描述符对象。 |
| [HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor) \* [HMS_HiAISingleOpDescriptor_CreateActivation](cannkit.md#hms_hiaisingleopdescriptor_createactivation) ([HiAI_SingleOpActivationType](cannkit.md#hiai_singleopactivationtype) activationType, float coef) | 创建激活函数类的描述符对象。 |
| void [HMS_HiAISingleOpDescriptor_Destroy](cannkit.md#hms_hiaisingleopdescriptor_destroy) ([HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor) \*\*opDesc) | 释放[HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor)对象。 |
| [HiAI_SingleOpSupportStatus](cannkit.md#hiai_singleopsupportstatus) [HMS_HiAISingleOpExecutor_PreCheckConvolution](cannkit.md#hms_hiaisingleopexecutor_precheckconvolution) ([HiAI_SingleOpExecutorConvolutionParam](cannkit-sopexec-convparam.md) param) | 预查询卷积算子的支持状态。 |
| [HiAI_SingleOpSupportStatus](cannkit.md#hiai_singleopsupportstatus) [HMS_HiAISingleOpExecutor_PreCheckFusedConvolutionActivation](cannkit.md#hms_hiaisingleopexecutor_precheckfusedconvolutionactivation) ([HiAI_SingleOpExecutorFusedConvolutionActivationParam](cannkit-sopexec-fusedconv-actparam.md) param) | 预查询卷积和激活融合算子的支持状态。 |
| [HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor) \* [HMS_HiAISingleOpExecutor_CreateConvolution](cannkit.md#hms_hiaisingleopexecutor_createconvolution) ([HiAI_SingleOpExecutorConvolutionParam](cannkit-sopexec-convparam.md) param) | 创建卷积类算子对应的[HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor)对象。 |
| [HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor) \* [HMS_HiAISingleOpExecutor_CreateFusedConvolutionActivation](cannkit.md#hms_hiaisingleopexecutor_createfusedconvolutionactivation) ([HiAI_SingleOpExecutorFusedConvolutionActivationParam](cannkit-sopexec-fusedconv-actparam.md) param) | 创建卷积和激活融合算子对应的[HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor)对象。 |
| OH_NN_ReturnCode [HMS_HiAISingleOpExecutor_UpdateOutputTensorDesc](cannkit.md#hms_hiaisingleopexecutor_updateoutputtensordesc) (const [HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor) \*executor, uint32_t index, [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \*output) | 更新[HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor)的输出tensor描述。 |
| size_t [HMS_HiAISingleOpExecutor_GetWorkspaceSize](cannkit.md#hms_hiaisingleopexecutor_getworkspacesize) (const [HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor) \*executor) | 查询[HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor)所需的ION内存工作空间的字节大小。 |
| OH_NN_ReturnCode [HMS_HiAISingleOpExecutor_Init](cannkit.md#hms_hiaisingleopexecutor_init) ([HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor) \*executor, void \*workspace, size_t workspaceSize) | 加载[HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor)。 |
| OH_NN_ReturnCode [HMS_HiAISingleOpExecutor_Execute](cannkit.md#hms_hiaisingleopexecutor_execute) ([HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor) \*executor, [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \*input[], int32_t inputNum, [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \*output[], int32_t outputNum) | 执行同步运算推理。 |
| OH_NN_ReturnCode [HMS_HiAISingleOpExecutor_Destroy](cannkit.md#hms_hiaisingleopexecutor_destroy) ([HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor) \*\*executor) | 销毁[HiAI_SingleOpExecutor](cannkit.md#hiai_singleopexecutor)对象，释放执行器占用的内存。 |
