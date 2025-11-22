---
title: HiAISingleOpDescriptor_ConvolutionParam-结构体-头文件和结构体-C API-CANN Kit（CANN 服务）-AI
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cannkit-sopdesc-convparam
generated: '2025-10-18 19:02:06'
---

## 概述

支持设备PhonePC/2in1TabletTV

[HMS_HiAISingleOpDescriptor_CreateConvolution](cannkit.md#hms_hiaisingleopdescriptor_createconvolution)输入参数。

**起始版本：** 5.0.0(12)

**相关模块：**[CANN](cannkit.md)

**所在头文件：**[hiai_single_op.h](cannkit-hiai-single-op-8h.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [HiAI_SingleOpConvMode](cannkit.md#hiai_singleopconvmode) [convMode](cannkit-sopdesc-convparam.md#convmode) | 卷积模式。 |
| int64_t [strides](cannkit-sopdesc-convparam.md#strides) [2] | 卷积核在高度和宽度上的移动步幅，是一个长度为2的int数组[strideHeight, strideWidth]。 |
| int64_t [dilations](cannkit-sopdesc-convparam.md#dilations) [2] | 卷积核在高度和宽度上的扩张率，是一个长度为2的int数组[dilationHeight, dilationWidth]。 |
| int64_t [pads](cannkit-sopdesc-convparam.md#pads) [4] | 各个轴起始和末尾的填充长度，是一个长度为4的int数组[h_begin, h_end, w_begin, w_end]。该值仅在**padMode**为**HIAI_SINGLEOP_PAD_MODE_SPECIFIC**时生效。 |
| int64_t [groups](cannkit-sopdesc-convparam.md#groups) | 输入通道被划分成的组数。若**convMode**为**HIAI_SINGLEOP_CONV_MODE_DEPTHWISE**，**groups**不生效。 |
| [HiAI_SingleOpPadMode](cannkit.md#hiai_singleoppadmode) [padMode](cannkit-sopdesc-convparam.md#padmode) | 输入的填充方式。对于**HIAI_SINGLEOP_CONV_MODE_CONVOLUTION**和**HIAI_SINGLEOP_CONV_MODE_DEPTHWISE**， 支持**0** (SPECIFIC)，**1** (SAME)，**2** (SAME_UPPER)，**3** (SAME_LOWER)和**4** (VALID)。对于 **HIAI_SINGLEOP_CONV_MODE_TRANSPOSE**, 支持**0** (SPECIFIC)，**1** (SAME)和**4** (VALID)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### convMode

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. HiAI_SingleOpConvMode HiAISingleOpDescriptor_ConvolutionParam::convMode
```

**描述**

卷积模式。

### dilations

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t HiAISingleOpDescriptor_ConvolutionParam::dilations[2]
```

**描述**

卷积核在高度和宽度上的扩张率，是一个长度为2的int数组[dilationHeight, dilationWidth]。

### groups

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t HiAISingleOpDescriptor_ConvolutionParam::groups
```

**描述**

输入通道被划分成的组数。若**convMode**为**HIAI_SINGLEOP_CONV_MODE_DEPTHWISE**，**groups**不生效。

### padMode

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. HiAI_SingleOpPadMode HiAISingleOpDescriptor_ConvolutionParam::padMode
```

**描述**

输入的填充方式。对于**HIAI_SINGLEOP_CONV_MODE_CONVOLUTION**和**HIAI_SINGLEOP_CONV_MODE_DEPTHWISE**， 支持**0** (SPECIFIC)，**1** (SAME)，**2** (SAME_UPPER)，**3** (SAME_LOWER)和**4** (VALID)。对于 **HIAI_SINGLEOP_CONV_MODE_TRANSPOSE**, 支持**0** (SPECIFIC)，**1** (SAME)和**4** (VALID)。

### pads

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t HiAISingleOpDescriptor_ConvolutionParam::pads[4]
```

**描述**

各个轴起始和末尾的填充长度，是一个长度为4的int数组[h_begin, h_end, w_begin, w_end]。该值仅在**padMode**为**HIAI_SINGLEOP_PAD_MODE_SPECIFIC**时生效。

### strides

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t HiAISingleOpDescriptor_ConvolutionParam::strides[2]
```

**描述**

卷积核在高度和宽度上的移动步幅，是一个长度为2的int数组[strideHeight, strideWidth]。
