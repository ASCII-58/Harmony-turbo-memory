---
title: HiAI_SingleOpExecutorFusedConvolutionActivationParam-结构体-头文件和结构体-C API-CANN
  Kit（CANN 服务）-AI - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cannkit-sopexec-fusedconv-actparam
generated: '2025-10-18 19:02:07'
---

## 概述

支持设备PhonePC/2in1TabletTV

[HMS_HiAISingleOpExecutor_CreateFusedConvolutionActivation](cannkit.md#hms_hiaisingleopexecutor_createfusedconvolutionactivation)输入参数。

**起始版本：** 5.0.0(12)

**相关模块：**[CANN](cannkit.md)

**所在头文件：**[hiai_single_op.h](cannkit-hiai-single-op-8h.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [HiAI_SingleOpOptions](cannkit.md#hiai_singleopoptions) \* [options](cannkit-sopexec-fusedconv-actparam.md#options) | 指向[HiAI_SingleOpOptions](cannkit.md#hiai_singleopoptions)对象的指针。该值不能为空指针，否则接口调用失败。 |
| [HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor) \* [convOpDesc](cannkit-sopexec-fusedconv-actparam.md#convopdesc) | 指卷积算子对应的[HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor)对象的指针。该值不能为空指针，否则接口调用失败。 |
| [HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor) \* [actOpDesc](cannkit-sopexec-fusedconv-actparam.md#actopdesc) | 指向激活算子对应的[HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor)对象的指针。该值不能为空指针，否则接口调用失败。 |
| [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \* [input](cannkit-sopexec-fusedconv-actparam.md#input) | 指向输入Tensor描述的指针。该值不能为空指针，否则接口调用失败。 |
| [HiAI_SingleOpTensorDesc](cannkit.md#hiai_singleoptensordesc) \* [output](cannkit-sopexec-fusedconv-actparam.md#output) | 指向输出Tensor描述的指针。该值不能为空指针，否则接口调用失败。 |
| [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \* [filter](cannkit-sopexec-fusedconv-actparam.md#filter) | 指向卷积核Tensor的指针。该值不能为空指针，否则接口调用失败。 |
| [HiAI_SingleOpTensor](cannkit.md#hiai_singleoptensor) \* [bias](cannkit-sopexec-fusedconv-actparam.md#bias) | 指向偏置Tensor的指针。如果卷积没有偏置，则该值可以是空指针。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### actOpDesc

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. HiAI_SingleOpDescriptor* HiAI_SingleOpExecutorFusedConvolutionActivationParam::actOpDesc
```

**描述**

指向激活算子对应的[HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor)对象的指针。该值不能为空指针，否则接口调用失败。

### bias

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. HiAI_SingleOpTensor* HiAI_SingleOpExecutorFusedConvolutionActivationParam::bias
```

**描述**

指向偏置Tensor的指针。如果卷积没有偏置，则该值可以是空指针。

### convOpDesc

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. HiAI_SingleOpDescriptor* HiAI_SingleOpExecutorFusedConvolutionActivationParam::convOpDesc
```

**描述**

指卷积算子对应的[HiAI_SingleOpDescriptor](cannkit.md#hiai_singleopdescriptor)对象的指针。该值不能为空指针，否则接口调用失败。

### filter

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. HiAI_SingleOpTensor* HiAI_SingleOpExecutorFusedConvolutionActivationParam::filter
```

**描述**

指向卷积核Tensor的指针。该值不能为空指针，否则接口调用失败。

### input

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. HiAI_SingleOpTensorDesc* HiAI_SingleOpExecutorFusedConvolutionActivationParam::input
```

**描述**

指向输入Tensor描述的指针。该值不能为空指针，否则接口调用失败。

### options

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. HiAI_SingleOpOptions* HiAI_SingleOpExecutorFusedConvolutionActivationParam::options
```

**描述**

指向[HiAI_SingleOpOptions](cannkit.md#hiai_singleopoptions)对象的指针。该值不能为空指针，否则接口调用失败。

### output

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. HiAI_SingleOpTensorDesc* HiAI_SingleOpExecutorFusedConvolutionActivationParam::output
```

**描述**

指向输出Tensor描述的指针。该值不能为空指针，否则接口调用失败。
