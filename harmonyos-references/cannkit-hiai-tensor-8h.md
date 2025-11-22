---
title: hiai_tensor.h-头文件-头文件和结构体-C API-CANN Kit（CANN 服务）-AI - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cannkit-hiai-tensor-8h
generated: '2025-10-18 19:02:04'
---

## 概述

支持设备PhonePC/2in1TabletTV

模型推理时使用的输入输出内存相关的辅助接口。

通过以下接口，可以关联AippParam到tensor中，也可计算图片格式需要申请的tensor内存大小。

**库：** libhiai_foundation.so

**系统能力：** SystemCapability.AI.HiAIFoundation

**起始版本：** 4.1.0(11)

**相关模块：**[CANN](cannkit.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| size_t [HMS_HiAITensor_GetSizeWithImageFormat](cannkit.md#hms_hiaitensor_getsizewithimageformat) (NN_TensorDesc \*desc, [HiAI_ImageFormat](cannkit.md#hiai_imageformat) format) | 根据NN_TensorDesc和HiAI_ImageFormat计算申请tensor的大小。 |
| OH_NN_ReturnCode [HMS_HiAITensor_SetAippParams](cannkit.md#hms_hiaitensor_setaippparams) (NN_Tensor \*tensor, [HiAI_AippParam](cannkit.md#hiai_aippparam) \*aippParams[], size_t aippNum) | 给NN_Tensor设置AippParams。 |
