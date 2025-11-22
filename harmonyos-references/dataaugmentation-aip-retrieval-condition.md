---
title: aip_retrieval_condition.h-头文件和结构体-C API-Data Augmentation Kit（数据增强服务）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/dataaugmentation-aip-retrieval-condition
generated: '2025-10-18 10:44:30'
---

## 概述

支持设备PhonePC/2in1Tablet

提供与检索条件相关的接口。

**库：** libnative_aip_retrieval_ndk.so

**系统能力：** SystemCapability.DataAugmentation.Retrieval

**起始版本：** 6.0.0(20)

**相关模块：** [Retrieval](dataaugmentation-capi-retrieval.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 类型定义

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| typedef struct [OH_Retrieval_Condition](dataaugmentation-capi-retrieval.md#gab273fa3774c357b746a8b1f3d223022e) [OH_Retrieval_Condition](dataaugmentation-capi-retrieval.md#gab273fa3774c357b746a8b1f3d223022e) | 定义检索条件，可包含多个子检索条件等。 |
| typedef struct [OH_Retrieval_SubCondition](dataaugmentation-capi-retrieval.md#gabf02dc24d39de7926dd144966984b06a) [OH_Retrieval_SubCondition](dataaugmentation-capi-retrieval.md#gabf02dc24d39de7926dd144966984b06a) | 定义子检索条件，可以是向量检索。 |

### 函数

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [OH_Retrieval_Condition](dataaugmentation-capi-retrieval.md#gab273fa3774c357b746a8b1f3d223022e) \* [OH_Retrieval_CreateCondition](dataaugmentation-capi-retrieval.md#gaf596f89029870da548ab24229ab117d8) () | 创建检索条件，作为检索接口的入参。 |
| int [OH_Retrieval_DestroyCondition](dataaugmentation-capi-retrieval.md#ga494ae3c2094d8c7d7886df7323e07a31) ([OH_Retrieval_Condition](dataaugmentation-capi-retrieval.md#gab273fa3774c357b746a8b1f3d223022e) \*condition) | 销毁通过[OH_Retrieval_CreateCondition](dataaugmentation-capi-retrieval.md#gaf596f89029870da548ab24229ab117d8)获得的检索条件。 |
| int [OH_Retrieval_DestroySubCondition](dataaugmentation-capi-retrieval.md#ga9801829d9219eff29dcc372301c3eec4) ([OH_Retrieval_SubCondition](dataaugmentation-capi-retrieval.md#gabf02dc24d39de7926dd144966984b06a) \*condition) | 销毁通过[OH_Retrieval_SubCondition](dataaugmentation-capi-retrieval.md#gabf02dc24d39de7926dd144966984b06a)创建的条件。 |
| int [OH_Retrieval_AddSubCondition](dataaugmentation-capi-retrieval.md#ga2a1a77b04c4876fb8f6836fb7c85a3fd) ([OH_Retrieval_Condition](dataaugmentation-capi-retrieval.md#gab273fa3774c357b746a8b1f3d223022e) \*condition, [OH_Retrieval_SubCondition](dataaugmentation-capi-retrieval.md#gabf02dc24d39de7926dd144966984b06a) \*subCondition) | 在检索条件中，增加子检索条件。 |
