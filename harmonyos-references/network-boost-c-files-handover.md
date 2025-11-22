---
title: network_boost_handover.h-头文件-头文件和结构体-C API-Network Boost Kit（网络加速服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-files-handover
generated: '2025-10-18 11:42:28'
---

## 概述

支持设备PhonePC/2in1Tablet

声明用于连接迁移模块的API。提供基本的函数、结构体和const定义。

**库：** libnetwork_boost.so

**系统能力：** SystemCapability.Communication.NetworkBoost.Core

**起始版本：** 5.1.0(18)

**相关模块：** [NetworkBoost](network-boost-c-overview.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 结构体

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| struct [NetworkBoost_DataSpeedAction](network-boost-c-struct-data_speed_action.md) | 发包建议。 |
| struct [NetworkBoost_NetHandle](network-boost-c-struct-net_handle.md) | 数据网络的句柄。 |
| struct [NetworkBoost_HandoverStart](network-boost-c-struct-handover_start.md) | 连接迁移开始信息。 |
| struct [NetworkBoost_HandoverComplete](network-boost-c-struct-handover_complete.md) | 连接迁移完成信息。 |
| struct [HMS_NetworkBoost_HandoverCallback](network-boost-c-struct-handover_callback.md) | 回调函数，返回连接迁移开始和完成的详细信息。 |

### 类型定义

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| typedef enum [NetworkBoost_DataSpeedSimpleAction](network-boost-c-overview.md#gae2c308911ff3569b20102600d64d460a) [NetworkBoost_DataSpeedSimpleAction](network-boost-c-overview.md#gac06c759288ec3617480002297aa11dab) | 应用发包策略的简单建议。 |
| typedef enum [NetworkBoost_ErrorResult](network-boost-c-overview.md#ga98419dae6f140b89cac79821f9cbbc9d) [NetworkBoost_ErrorResult](network-boost-c-overview.md#ga6946f85cae25ae0ebfd5bbee9579cd08) | 表示连接迁移结果枚举。 |
| typedef enum [NetworkBoost_ReEstAction](network-boost-c-overview.md#ga99d4ae084f2d5e3744231152e58e51aa) [NetworkBoost_ReEstAction](network-boost-c-overview.md#gab5ab8d4dfd6770df9ddf344440fe39c9) | 表示重建枚举。 |
| typedef struct [NetworkBoost_DataSpeedAction](network-boost-c-struct-data_speed_action.md) [NetworkBoost_DataSpeedAction](network-boost-c-overview.md#ga98032d55873b9c438e4fe7a4393b6ebb) | 发包速率建议。 |
| typedef struct [NetworkBoost_NetHandle](network-boost-c-struct-net_handle.md) [NetworkBoost_NetHandle](network-boost-c-overview.md#ga83a1277967e95e2965b6f8dbee5945cc) | 数据网络的句柄。 |
| typedef struct [NetworkBoost_HandoverStart](network-boost-c-struct-handover_start.md) [NetworkBoost_HandoverStart](network-boost-c-overview.md#gae5e48d9919724eba0c72d4e320122ca6) | 连接迁移开始信息。 |
| typedef struct [NetworkBoost_HandoverComplete](network-boost-c-struct-handover_complete.md) [NetworkBoost_HandoverComplete](network-boost-c-overview.md#ga9490335b78db33fe8effe0674036146f) | 连接迁移完成信息。 |
| typedef enum [NetworkBoost_HandoverMode](network-boost-c-overview.md#ga7911fd83a6c8af864d1c87e67d5b0cb1) [NetworkBoost_HandoverMode](network-boost-c-overview.md#gaf4d63e47ed8a29ad3bd4104669d80755) | 连接迁移模式枚举。 |
| typedef void(\* [HMS_NetworkBoost_OnHandoverStart](network-boost-c-overview.md#gaeb846c7c42199e314b95770657ed583d)) ([NetworkBoost_HandoverStart](network-boost-c-struct-handover_start.md) \*handoverStart) | 连接迁移开始的回调原型。 |
| typedef void(\* [HMS_NetworkBoost_OnHandoverComplete](network-boost-c-overview.md#ga799fbecb09ede04fec174737425082f6)) ([NetworkBoost_HandoverComplete](network-boost-c-struct-handover_complete.md) \*handoverComplete) | 连接迁移结束的回调原型。 |
| typedef struct [HMS_NetworkBoost_HandoverCallback](network-boost-c-struct-handover_callback.md) [HMS_NetworkBoost_HandoverCallback](network-boost-c-overview.md#ga8ce6f265f4275452f332441338e3035c) | 回调函数，返回连接迁移开始和完成的详细信息。 |

### 枚举

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [NetworkBoost_DataSpeedSimpleAction](network-boost-c-overview.md#gae2c308911ff3569b20102600d64d460a) { NB_SIMPLEACTION_SUSPEND_DATA = 1, NB_SIMPLEACTION_DECREASE_DATA = 2, NB_SIMPLEACTION_INCREASE_DATA = 3, NB_SIMPLEACTION_KEEP_DATA = 4 } | 应用发包策略的简单建议。 |
| [NetworkBoost_ErrorResult](network-boost-c-overview.md#ga98419dae6f140b89cac79821f9cbbc9d) { NB_ERROR_NONE = 0, NB_ERROR_HANDOVER_TIMEOUT = 1, NB_ERROR_NEW_PATH_ACTIVATION_FAILED = 2, NB_ERROR_ABORT = 3 } | 连接迁移结果枚举。 |
| [NetworkBoost_ReEstAction](network-boost-c-overview.md#ga99d4ae084f2d5e3744231152e58e51aa) {  NB_REEST_DEFAULT = 0, NB_REEST_QUERY_DNS = 1, NB_REEST_CHANGE_REMOTE_IP = 2, NB_REEST_CHANGE_IP_VERSION = 3,  NB_NO_EST = 4  } | 重建枚举。 |
| [NetworkBoost_HandoverMode](network-boost-c-overview.md#ga7911fd83a6c8af864d1c87e67d5b0cb1) { NB_MODE_DELEGATION = 0, NB_MODE_DISCRETION = 1 } | 连接迁移模式枚举。 |

### 函数

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| int32_t [HMS_NetworkBoost_RegisterHandoverChangeCallback](network-boost-c-overview.md#gac3d95b4bf5c8cbec5ca862130d441fce) ([HMS_NetworkBoost_HandoverCallback](network-boost-c-struct-handover_callback.md) \*callback, uint32_t \*callbackId) | 注册连接迁移回调。 |
| int32_t [HMS_NetworkBoost_UnregisterHandoverChangeCallback](network-boost-c-overview.md#gaca0ae3e209bc314e808d808786d76eae) (uint32_t callbackId) | 取消注册连接迁移回调。 |
| int32_t [HMS_NetworkBoost_SetHandoverMode](network-boost-c-overview.md#ga1f03a8af2bbf9de6af215df385498a7a) ([NetworkBoost_HandoverMode](network-boost-c-overview.md#ga7911fd83a6c8af864d1c87e67d5b0cb1) mode) | 应用可通过该接口变更连接迁移模式，包括委托模式(由系统发起连接迁移)，和自主模式(由应用发起连接迁移)，默认为委托模式。设置失败，接口会抛出异常。 |
