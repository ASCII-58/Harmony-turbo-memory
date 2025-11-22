---
title: NetworkBoost-模块-C API-Network Boost Kit（网络加速服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-overview
generated: '2025-10-18 11:41:57'
---

## 概述

支持设备PhonePC/2in1Tablet

提供网络质量与网络连接迁移相关接口。

- 网络质量模块提供网络质量实时评估、网络场景识别以及弱信号预测等能力，以便应用针对弱网等环境下实现网络自适应，包括缓存、码率、帧率、分辨率等策略的调整。应用也可以通过网络质量中的应用传输体验反馈接口，触发系统进行网络加速。
- 连接迁移模块提供网络连接迁移能力，以便在弱网环境下，系统发起多网迁移（Wi-Fi<->蜂窝，主卡<->副卡等）的过程中，给应用提供连接迁移开始和完成通知，应用根据连接迁移通知的建议进行重建，快速恢复业务，给用户带来平滑、高速、低时延的上网体验。

**起始版本：** 5.1.0(18)

## 汇总

支持设备PhonePC/2in1Tablet

### 文件

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [network_boost_handover.h](network-boost-c-files-handover.md) | 声明用于连接迁移的API。提供基本的函数，结构体和const定义。 |
| [network_boost_quality.h](network-boost-c-files-quality.md) | 声明用于网络质量的API。提供基本的函数，结构体和const定义。 |

### 结构体

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| struct [NetworkBoost_DataSpeedAction](network-boost-c-struct-data_speed_action.md) | 发包速率建议。 |
| struct [NetworkBoost_NetHandle](network-boost-c-struct-net_handle.md) | NetHandle信息。 |
| struct [NetworkBoost_HandoverStart](network-boost-c-struct-handover_start.md) | 连接迁移开始信息。 |
| struct [NetworkBoost_HandoverComplete](network-boost-c-struct-handover_complete.md) | 连接迁移完成信息。 |
| struct [HMS_NetworkBoost_HandoverCallback](network-boost-c-struct-handover_callback.md) | 连接迁移回调信息。 |
| struct [NetworkBoost_NetworkQos](network-boost-c-struct-network_qos.md) | 单条路径的网络质量回调信息。 |
| struct [NetworkBoost_NetworkQosArray](network-boost-c-struct-network_qos_array.md) | 多条路径的网络质量回调信息。 |
| struct [NetworkBoost_WeakSignalPrediction](network-boost-c-struct-weak_signal_prediction.md) | 弱信号预测相关信息。 |
| struct [NetworkBoost_NetworkScene](network-boost-c-struct-network_scene.md) | 网络场景状态变更回调信息。 |

### 宏定义

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [NETBOOST_MAX_PATH_NUM](network-boost-c-overview.md#ga7668e89aac2dea1d584a9ccacea33614) 4 | 网络质量变化信息的最大路径数量。 |
| [NB_BPS](network-boost-c-overview.md#gabdf273f7096ba64be754f03a0da421f1) 1 | 1bps |
| [NB_KBPS](network-boost-c-overview.md#gab99b17bff7ea6a679f99ac7cdd1b3700) 1000 | 1kbps |
| [NB_MBPS](network-boost-c-overview.md#gafd7fe5b6bd12a15f1eafab390bd8a8bd) 1000000 | 1mbps |
| [NB_GBPS](network-boost-c-overview.md#ga1e4efaf6c147fb7cfbd8f72083be3f82) 1000000000 | 1gbps |
| [NB_TBPS](network-boost-c-overview.md#gade9c8363d332d7740b454e2920315ac5) 1000000000000 | 1tbps，请使用uint64_t类型来避免溢出。 |

### 类型定义

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| typedef enum [NetworkBoost_DataSpeedSimpleAction](network-boost-c-overview.md#gae2c308911ff3569b20102600d64d460a) [NetworkBoost_DataSpeedSimpleAction](network-boost-c-overview.md#gac06c759288ec3617480002297aa11dab) | 应用发包策略的建议。 |
| typedef enum [NetworkBoost_ErrorResult](network-boost-c-overview.md#ga98419dae6f140b89cac79821f9cbbc9d) [NetworkBoost_ErrorResult](network-boost-c-overview.md#ga6946f85cae25ae0ebfd5bbee9579cd08) | 连接迁移结果枚举。 |
| typedef enum [NetworkBoost_ReEstAction](network-boost-c-overview.md#ga99d4ae084f2d5e3744231152e58e51aa) [NetworkBoost_ReEstAction](network-boost-c-overview.md#gab5ab8d4dfd6770df9ddf344440fe39c9) | 重建枚举。 |
| typedef struct [NetworkBoost_DataSpeedAction](network-boost-c-struct-data_speed_action.md) [NetworkBoost_DataSpeedAction](network-boost-c-overview.md#ga98032d55873b9c438e4fe7a4393b6ebb) | 发包速率建议。 |
| typedef struct [NetworkBoost_NetHandle](network-boost-c-struct-net_handle.md) [NetworkBoost_NetHandle](network-boost-c-overview.md#ga83a1277967e95e2965b6f8dbee5945cc) | NetHandle信息。 |
| typedef struct [NetworkBoost_HandoverStart](network-boost-c-struct-handover_start.md) [NetworkBoost_HandoverStart](network-boost-c-overview.md#gae5e48d9919724eba0c72d4e320122ca6) | 连接迁移开始信息。 |
| typedef struct [NetworkBoost_HandoverComplete](network-boost-c-struct-handover_complete.md) [NetworkBoost_HandoverComplete](network-boost-c-overview.md#ga9490335b78db33fe8effe0674036146f) | 连接迁移完成信息。 |
| typedef enum [NetworkBoost_HandoverMode](network-boost-c-overview.md#ga7911fd83a6c8af864d1c87e67d5b0cb1) [NetworkBoost_HandoverMode](network-boost-c-overview.md#gaf4d63e47ed8a29ad3bd4104669d80755) | 连接迁移模式枚举。 |
| typedef void(\* [HMS_NetworkBoost_OnHandoverStart](network-boost-c-overview.md#gaeb846c7c42199e314b95770657ed583d)) ([NetworkBoost_HandoverStart](network-boost-c-struct-handover_start.md) \*handoverStart) | 连接迁移开始的回调函数原型。 |
| typedef void(\* [HMS_NetworkBoost_OnHandoverComplete](network-boost-c-overview.md#ga799fbecb09ede04fec174737425082f6)) ([NetworkBoost_HandoverComplete](network-boost-c-struct-handover_complete.md) \*handoverComplete) | 连接迁移结束的回调函数原型。 |
| typedef struct [HMS_NetworkBoost_HandoverCallback](network-boost-c-struct-handover_callback.md) [HMS_NetworkBoost_HandoverCallback](network-boost-c-overview.md#ga8ce6f265f4275452f332441338e3035c) | 连接迁移回调注册函数的参数，包含连接迁移开始和完成的回调函数。 |
| typedef enum [NetworkBoost_RecommendedAction](network-boost-c-overview.md#ga42f25be03d340c17630c3a0f9cd0d123) [NetworkBoost_RecommendedAction](network-boost-c-overview.md#ga3543e6660b965ebc071fd13d359d6a39) | 应用数传策略建议。 |
| typedef enum [NetworkBoost_PathType](network-boost-c-overview.md#gae8474ae83c3add50ac3fa7702c089ea8) [NetworkBoost_PathType](network-boost-c-overview.md#ga45748b2a298346cbea2f1cbe573ffe72) | 数据路径类型，枚举值。 |
| typedef enum [NetworkBoost_Scene](network-boost-c-overview.md#ga972c3eb36772eb1affb0cd551429547b) [NetworkBoost_Scene](network-boost-c-overview.md#ga551f8ada8a742207e5eba134765d2a0f) | 网络场景类型。 |
| typedef enum [NetworkBoost_ServiceType](network-boost-c-overview.md#ga5b192f3d72de3ac083df4cf36cbc318f) [NetworkBoost_ServiceType](network-boost-c-overview.md#gaabe242932bb115198d2f27c0deedb0f5) | 应用业务类型。 |
| typedef enum [NetworkBoost_QoeType](network-boost-c-overview.md#ga539adc59ea2ca1c7498eac3a59bc62be) [NetworkBoost_QoeType](network-boost-c-overview.md#ga152febbb6bccad7017f37457e433ba6e) | 应用体验类型。 |
| typedef struct [NetworkBoost_NetworkQos](network-boost-c-struct-network_qos.md) [NetworkBoost_NetworkQos](network-boost-c-overview.md#ga950f78df8282426c91728728c8ca9e8e) | 单条路径的网络质量回调信息。 |
| typedef struct [NetworkBoost_NetworkQosArray](network-boost-c-struct-network_qos_array.md) [NetworkBoost_NetworkQosArray](network-boost-c-overview.md#gac61cbd4df3cf59284dcbdc5860e6ef9b) | 多条路径的网络质量回调信息。 |
| typedef struct [NetworkBoost_WeakSignalPrediction](network-boost-c-struct-weak_signal_prediction.md) [NetworkBoost_WeakSignalPrediction](network-boost-c-overview.md#ga2d2d1a19e06dd2746d18eb9eaa8ae8af) | 弱信号预测相关信息。 |
| typedef struct [NetworkBoost_NetworkScene](network-boost-c-struct-network_scene.md) [NetworkBoost_NetworkScene](network-boost-c-overview.md#ga133be4442e775aa5b062a29f6de9bfe0) | 网络场景状态变更回调信息。 |
| typedef void(\* [HMS_NetworkBoost_NetQosChange](network-boost-c-overview.md#ga51a4f0de15c82e94eceafdc8444dd51a)) ([NetworkBoost_NetworkQosArray](network-boost-c-struct-network_qos_array.md) \*networkQosArray) | 网络质量变更回调函数原型。 |
| typedef void(\* [HMS_NetworkBoost_NetSceneChange](network-boost-c-overview.md#gab00c153ac0c6faf6066cd013ac1d97d4)) ([NetworkBoost_NetworkScene](network-boost-c-struct-network_scene.md) \*networkScene) | 网络场景状态变更回调函数原型。 |

### 枚举

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [NetworkBoost_DataSpeedSimpleAction](network-boost-c-overview.md#gae2c308911ff3569b20102600d64d460a) { NB_SIMPLEACTION_SUSPEND_DATA = 1, NB_SIMPLEACTION_DECREASE_DATA = 2, NB_SIMPLEACTION_INCREASE_DATA = 3, NB_SIMPLEACTION_KEEP_DATA = 4 } | 应用发包策略的建议。 |
| [NetworkBoost_ErrorResult](network-boost-c-overview.md#ga98419dae6f140b89cac79821f9cbbc9d) { NB_ERROR_NONE = 0, NB_ERROR_HANDOVER_TIMEOUT = 1, NB_ERROR_NEW_PATH_ACTIVATION_FAILED = 2, NB_ERROR_ABORT = 3 } | 连接迁移结果枚举。 |
| [NetworkBoost_ReEstAction](network-boost-c-overview.md#ga99d4ae084f2d5e3744231152e58e51aa) {  NB_REEST_DEFAULT = 0, NB_REEST_QUERY_DNS = 1, NB_REEST_CHANGE_REMOTE_IP = 2, NB_REEST_CHANGE_IP_VERSION = 3,  NB_NO_EST = 4  } | 重建枚举。 |
| [NetworkBoost_HandoverMode](network-boost-c-overview.md#ga7911fd83a6c8af864d1c87e67d5b0cb1) { NB_MODE_DELEGATION = 0, NB_MODE_DISCRETION = 1 } | 连接迁移模式枚举。 |
| [NetworkBoost_RecommendedAction](network-boost-c-overview.md#ga42f25be03d340c17630c3a0f9cd0d123) {  NB_ACTION_DO_CACHING = 0, NB_ACTION_SUSPEND_DATA = 1, NB_ACTION_DECREASE_DATA = 2, NB_ACTION_INCREASE_DATA = 3,  NB_ACTION_KEEP_DATA = 4  } | 应用数传策略建议。 |
| [NetworkBoost_PathType](network-boost-c-overview.md#gae8474ae83c3add50ac3fa7702c089ea8) { NB_PATH_CELLULAR_PRIMARY = 0, NB_PATH_CELLULAR_SECONDARY = 1, NB_PATH_WIFI_PRIMARY = 2, NB_PATH_WIFI_SECONDARY = 3 } | 数据路径类型，枚举值。 |
| [NetworkBoost_Scene](network-boost-c-overview.md#ga972c3eb36772eb1affb0cd551429547b) { NB_SCENE_NORMAL = 0, NB_SCENE_CONGESTION = 1, NB_SCENE_FREQUENT_HANDOVER = 2, NB_SCENE_WEAK_SIGNAL = 3 } | 网络场景类型。 |
| [NetworkBoost_ServiceType](network-boost-c-overview.md#ga5b192f3d72de3ac083df4cf36cbc318f) {  NB_SERVICE_DEFAULT = 0, NB_SERVICE_BACKGROUND = 1, NB_SERVICE_REAL_TIME_VOICE = 2, NB_SERVICE_REAL_TIME_VIDEO = 3,  NB_SERVICE_CALL_SIGNALING = 4, NB_SERVICE_REAL_TIME_GAME = 5, NB_SERVICE_NORMAL_GAME = 6, NB_SERVICE_SHORT_VIDEO = 7,  NB_SERVICE_LONG_VIDEO = 8, NB_SERVICE_LIVE_STREAMING_ANCHOR = 9, NB_SERVICE_LIVE_STREAMING_WATCHER = 10, NB_SERVICE_DOWNLOAD = 11,  NB_SERVICE_UPLOAD = 12, NB_SERVICE_BROWSER = 13  } | 应用业务类型。 |
| [NetworkBoost_QoeType](network-boost-c-overview.md#ga539adc59ea2ca1c7498eac3a59bc62be) {  NB_QOE_GOOD = 0, NB_QOE_BAD_UNKNOWN = 1, NB_QOE_BAD_SERVER_ERROR = 2, NB_QOE_BAD_NO_DATA = 3,  NB_QOE_BAD_PACKET_LOST = 4, NB_QOE_BAD_PACKET_OUT_OF_ORDER = 5, NB_QOE_BAD_HIGH_JITTER = 6, NB_QOE_BAD_HIGH_LATENCY = 7  } | 应用体验类型。 |

### 函数

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| int32_t [HMS_NetworkBoost_RegisterHandoverChangeCallback](network-boost-c-overview.md#gac3d95b4bf5c8cbec5ca862130d441fce) ([HMS_NetworkBoost_HandoverCallback](network-boost-c-struct-handover_callback.md) \*callback, uint32_t \*callbackId) | 注册连接迁移回调。 |
| int32_t [HMS_NetworkBoost_UnregisterHandoverChangeCallback](network-boost-c-overview.md#gaca0ae3e209bc314e808d808786d76eae) (uint32_t callbackId) | 取消注册连接迁移回调。 |
| int32_t [HMS_NetworkBoost_SetHandoverMode](network-boost-c-overview.md#ga1f03a8af2bbf9de6af215df385498a7a) ([NetworkBoost_HandoverMode](network-boost-c-overview.md#ga7911fd83a6c8af864d1c87e67d5b0cb1) mode) | 应用可通过该接口变更连接迁移模式，包括委托模式(由系统发起连接迁移)，和自主模式(由应用发起连接迁移)，默认为委托模式。 |
| int32_t [HMS_NetworkBoost_RegisterNetQosCallback](network-boost-c-overview.md#ga72cac93efbd98d448ae2d3dc7d3b3dfe) ([HMS_NetworkBoost_NetQosChange](network-boost-c-overview.md#ga51a4f0de15c82e94eceafdc8444dd51a) callback, uint32_t \*callbackId) | 注册网络质量变化回调。 |
| int32_t [HMS_NetworkBoost_UnregisterNetQosCallback](network-boost-c-overview.md#gae435e58413bd125a9bca06aed0b6ebfe) (uint32_t callbackId) | 取消注册网络质量变化回调。 |
| int32_t [HMS_NetworkBoost_RegisterNetSceneCallback](network-boost-c-overview.md#ga13b998a6c6fca1a4b84dd77f547f20ea) ([HMS_NetworkBoost_NetSceneChange](network-boost-c-overview.md#gab00c153ac0c6faf6066cd013ac1d97d4) callback, uint32_t \*callbackId) | 注册网络场景变化回调。 |
| int32_t [HMS_NetworkBoost_UnregisterNetSceneCallback](network-boost-c-overview.md#gad7e9989cb65b01ba52e0b8427fa3e113) (uint32_t callbackId) | 取消注册网络场景变化回调。 |
| int32_t [HMS_NetworkBoost_ReportQoe](network-boost-c-overview.md#ga2d62d2b3ec0536118a28175d53e0f363) ([NetworkBoost_ServiceType](network-boost-c-overview.md#ga5b192f3d72de3ac083df4cf36cbc318f) serviceType, [NetworkBoost_QoeType](network-boost-c-overview.md#ga539adc59ea2ca1c7498eac3a59bc62be) qoeType) | 应用传输体验反馈。 |

## 宏定义说明

支持设备PhonePC/2in1Tablet

### NB_BPS

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. #define NB_BPS   1
```

**描述**

1bps

**起始版本：** 5.1.0(18)

### NB_GBPS

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. #define NB_GBPS   1000000000
```

**描述**

1gbps

**起始版本：** 5.1.0(18)

### NB_KBPS

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. #define NB_KBPS   1000
```

**描述**

1kbps

**起始版本：** 5.1.0(18)

### NB_MBPS

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. #define NB_MBPS   1000000
```

**描述**

1mbps

**起始版本：** 5.1.0(18)

### NB_TBPS

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. #define NB_TBPS   1000000000000
```

**描述**

1tbps。请使用uint64_t类型来避免溢出。

**起始版本：** 5.1.0(18)

### NETBOOST_MAX_PATH_NUM

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. #define NETBOOST_MAX_PATH_NUM   4
```

**描述**

网络质量变化的详细信息数组的最大长度值。

**起始版本：** 5.1.0(18)

## 类型定义说明

支持设备PhonePC/2in1Tablet

### HMS_NetworkBoost_HandoverCallback

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct HMS_NetworkBoost_HandoverCallback HMS_NetworkBoost_HandoverCallback
```

**描述**

连接迁移回调信息。回调中的每个方法都不能为空。

**起始版本：** 5.1.0(18)

### HMS_NetworkBoost_NetQosChange

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```scss
1. typedef void(* HMS_NetworkBoost_NetQosChange) (NetworkBoost_NetworkQosArray *networkQosArray)
```

**描述**

回调函数，返回网络质量变化的详细信息。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| networkQosArray | 网络质量变化的详细信息 |

### HMS_NetworkBoost_NetSceneChange

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```scss
1. typedef void(* HMS_NetworkBoost_NetSceneChange) (NetworkBoost_NetworkScene *networkScene)
```

**描述**

回调函数，返回网络场景变化的详细信息。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| networkScene | 网络场景变化的详细信息 |

### HMS_NetworkBoost_OnHandoverComplete

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```scss
1. typedef void(* HMS_NetworkBoost_OnHandoverComplete) (NetworkBoost_HandoverComplete *handoverComplete)
```

**描述**

回调函数，返回连接迁移完成变化的详细信息。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| handoverComplete | 连接迁移完成的详细信息 |

### HMS_NetworkBoost_OnHandoverStart

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```scss
1. typedef void(* HMS_NetworkBoost_OnHandoverStart) (NetworkBoost_HandoverStart *handoverStart)
```

**描述**

回调函数，返回连接迁移开始的详细信息。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| handoverStart | 连接迁移开始的详细信息 |

### NetworkBoost_DataSpeedAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct NetworkBoost_DataSpeedAction NetworkBoost_DataSpeedAction
```

**描述**

发包速率建议。

**起始版本：** 5.1.0(18)

### NetworkBoost_DataSpeedSimpleAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum NetworkBoost_DataSpeedSimpleAction NetworkBoost_DataSpeedSimpleAction
```

**描述**

应用发包策略的建议。

**起始版本：** 5.1.0(18)

### NetworkBoost_ErrorResult

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum NetworkBoost_ErrorResult NetworkBoost_ErrorResult
```

**描述**

连接迁移结果。

**起始版本：** 5.1.0(18)

### NetworkBoost_HandoverComplete

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct NetworkBoost_HandoverComplete NetworkBoost_HandoverComplete
```

**描述**

连接迁移完成信息。

**起始版本：** 5.1.0(18)

### NetworkBoost_HandoverMode

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum NetworkBoost_HandoverMode NetworkBoost_HandoverMode
```

**描述**

连接迁移模式。

**起始版本：** 5.1.0(18)

### NetworkBoost_HandoverStart

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct NetworkBoost_HandoverStart NetworkBoost_HandoverStart
```

**描述**

连接迁移开始信息。

**起始版本：** 5.1.0(18)

### NetworkBoost_NetHandle

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct NetworkBoost_NetHandle NetworkBoost_NetHandle
```

**描述**

数据网络的句柄。

**起始版本：** 5.1.0(18)

### NetworkBoost_NetworkQos

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct NetworkBoost_NetworkQos NetworkBoost_NetworkQos
```

**描述**

单条路径的网络质量回调信息。

**起始版本：** 5.1.0(18)

### NetworkBoost_NetworkQosArray

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct NetworkBoost_NetworkQosArray NetworkBoost_NetworkQosArray
```

**描述**

多条路径的网络质量回调信息。

**起始版本：** 5.1.0(18)

### NetworkBoost_NetworkScene

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct NetworkBoost_NetworkScene NetworkBoost_NetworkScene
```

**描述**

网络场景状态变更回调信息。

**起始版本：** 5.1.0(18)

### NetworkBoost_PathType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum NetworkBoost_PathType NetworkBoost_PathType
```

**描述**

路径类型。

**起始版本：** 5.1.0(18)

### NetworkBoost_QoeType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum NetworkBoost_QoeType NetworkBoost_QoeType
```

**描述**

应用体验类型。

**起始版本：** 5.1.0(18)

### NetworkBoost_RecommendedAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum NetworkBoost_RecommendedAction NetworkBoost_RecommendedAction
```

**描述**

建议的数传策略。

**起始版本：** 5.1.0(18)

### NetworkBoost_ReEstAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum NetworkBoost_ReEstAction NetworkBoost_ReEstAction
```

**描述**

路径重建类型。

**起始版本：** 5.1.0(18)

### NetworkBoost_Scene

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum NetworkBoost_Scene NetworkBoost_Scene
```

**描述**

网络场景类型。

**起始版本：** 5.1.0(18)

### NetworkBoost_ServiceType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum NetworkBoost_ServiceType NetworkBoost_ServiceType
```

**描述**

应用业务类型。

**起始版本：** 5.1.0(18)

### NetworkBoost_WeakSignalPrediction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct NetworkBoost_WeakSignalPrediction NetworkBoost_WeakSignalPrediction
```

**描述**

弱信号预测相关信息。

**起始版本：** 5.1.0(18)

## 枚举类型说明

支持设备PhonePC/2in1Tablet

### NetworkBoost_DataSpeedSimpleAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetworkBoost_DataSpeedSimpleAction
```

**描述**

应用发包策略的建议。

**起始版本：** 5.1.0(18)

| 枚举值 | 描述 |
| --- | --- |
| NB_SIMPLEACTION_SUSPEND_DATA | 停止发包。 |
| NB_SIMPLEACTION_DECREASE_DATA | 降低发包速率。 |
| NB_SIMPLEACTION_INCREASE_DATA | 增加发包速率。 |
| NB_SIMPLEACTION_KEEP_DATA | 保持当前发包速率。 |

### NetworkBoost_ErrorResult

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetworkBoost_ErrorResult
```

**描述**

连接迁移结果枚举。

**起始版本：** 5.1.0(18)

| 枚举值 | 描述 |
| --- | --- |
| NB_ERROR_NONE | 连接迁移成功。 |
| NB_ERROR_HANDOVER_TIMEOUT | 连接迁移超时。 |
| NB_ERROR_NEW_PATH_ACTIVATION_FAILED | 连接迁移时新链路激活失败。 |
| NB_ERROR_ABORT | 连接迁移被取消。 |

### NetworkBoost_HandoverMode

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetworkBoost_HandoverMode
```

**描述**

连接迁移模式枚举。

**起始版本：** 5.1.0(18)

| 枚举值 | 描述 |
| --- | --- |
| NB_MODE_DELEGATION | 委托模式，表示由系统发起连接迁移。默认为该模式。 |
| NB_MODE_DISCRETION | 自主模式，表示由应用发起连接迁移。应用可以通过该接口禁止系统发起连接迁移。在某些场景下，比如该应用切换到后台时，依旧有可能由系统触发切换。 |

### NetworkBoost_PathType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetworkBoost_PathType
```

**描述**

数据路径类型。

**起始版本：** 5.1.0(18)

| 枚举值 | 描述 |
| --- | --- |
| NB_PATH_CELLULAR_PRIMARY | 蜂窝主卡。 |
| NB_PATH_CELLULAR_SECONDARY | 蜂窝副卡。 |
| NB_PATH_WIFI_PRIMARY | 主Wi-Fi。 |
| NB_PATH_WIFI_SECONDARY | 辅Wi-Fi。 |

### NetworkBoost_QoeType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetworkBoost_QoeType
```

**描述**

应用体验类型。

**起始版本：** 5.1.0(18)

| 枚举值 | 描述 |
| --- | --- |
| NB_QOE_GOOD | 体验良好。 |
| NB_QOE_BAD_UNKNOWN | 体验差：未知原因。 |
| NB_QOE_BAD_SERVER_ERROR | 体验差：服务器异常。 |
| NB_QOE_BAD_NO_DATA | 体验差：无数据。 |
| NB_QOE_BAD_PACKET_LOST | 体验差：丢包。 |
| NB_QOE_BAD_PACKET_OUT_OF_ORDER | 体验差：乱序。 |
| NB_QOE_BAD_HIGH_JITTER | 体验差：高抖动。 |
| NB_QOE_BAD_HIGH_LATENCY | 体验差：高时延。 |

### NetworkBoost_RecommendedAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetworkBoost_RecommendedAction
```

**描述**

应用数传策略建议。

**起始版本：** 5.1.0(18)

| 枚举值 | 描述 |
| --- | --- |
| NB_ACTION_DO_CACHING | 做缓存动作。 |
| NB_ACTION_SUSPEND_DATA | 停止发包。 |
| NB_ACTION_DECREASE_DATA | 降低发包速率。 |
| NB_ACTION_INCREASE_DATA | 增加发包速率。 |
| NB_ACTION_KEEP_DATA | 保持当前发包速率。 |

### NetworkBoost_ReEstAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetworkBoost_ReEstAction
```

**描述**

重建枚举。

**起始版本：** 5.1.0(18)

| 枚举值 | 描述 |
| --- | --- |
| NB_REEST_DEFAULT | 应用需要使用同样的远端IP，进行重建链路。 |
| NB_REEST_QUERY_DNS | 数据链路类型发生变化，比如Wi-Fi <-> CELL，或者是数据链路所在的运营商信息等变化。 |
| NB_REEST_CHANGE_REMOTE_IP | 应用需要使用不同的远端IP进行重建。 |
| NB_REEST_CHANGE_IP_VERSION | 应用需要修改IP类型进行重建，比如IPV4 <-> IPV6。 |
| NB_NO_EST | 应用应该在老链路进行立即重试，再次发起网络资源请求和交互，无需重建链路。 |

### NetworkBoost_Scene

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetworkBoost_Scene
```

**描述**

网络场景类型。

**起始版本：** 5.1.0(18)

| 枚举值 | 描述 |
| --- | --- |
| NB_SCENE_NORMAL | 正常场景。 |
| NB_SCENE_CONGESTION | 拥塞场景。 |
| NB_SCENE_FREQUENT_HANDOVER | 小区切换频繁场景。 |
| NB_SCENE_WEAK_SIGNAL | 弱信号场景。 |

### NetworkBoost_ServiceType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. enum NetworkBoost_ServiceType
```

**描述**

应用业务类型。

**起始版本：** 5.1.0(18)

| 枚举值 | 描述 |
| --- | --- |
| NB_SERVICE_DEFAULT | 默认服务类型。 |
| NB_SERVICE_BACKGROUND | 后台类型。 |
| NB_SERVICE_REAL_TIME_VOICE | 实时语音类型。 |
| NB_SERVICE_REAL_TIME_VIDEO | 实时视频类型。 |
| NB_SERVICE_CALL_SIGNALING | 语音信令类型。 |
| NB_SERVICE_REAL_TIME_GAME | 实时游戏类型。 |
| NB_SERVICE_NORMAL_GAME | 普通游戏类型。 |
| NB_SERVICE_SHORT_VIDEO | 短视频类型。 |
| NB_SERVICE_LONG_VIDEO | 长视频类型。 |
| NB_SERVICE_LIVE_STREAMING_ANCHOR | 直播主播类型。 |
| NB_SERVICE_LIVE_STREAMING_WATCHER | 直播观看类型。 |
| NB_SERVICE_DOWNLOAD | 下载类型。 |
| NB_SERVICE_UPLOAD | 上传类型。 |
| NB_SERVICE_BROWSER | 浏览页面类型。 |

## 函数说明

### HMS_NetworkBoost_RegisterHandoverChangeCallback()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t HMS_NetworkBoost_RegisterHandoverChangeCallback (HMS_NetworkBoost_HandoverCallback * callback, uint32_t * callbackId )
```

**描述**

注册连接迁移信息回调。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| callback | 连接迁移回调函数。 |
| callbackId | 回调函数的ID，由系统分配，用于取消注册回调。 |

**返回：**

0 - 成功。

201 - 权限不足。

401 - 参数错误。

801 - 系统能力不支持。

62100001 - 内部错误。

62100002 - 系统服务操作失败。

62100003 - 注册请求达到上限。

**权限：**

ohos.permission.GET_NETWORK_INFO

### HMS_NetworkBoost_RegisterNetQosCallback()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t HMS_NetworkBoost_RegisterNetQosCallback (HMS_NetworkBoost_NetQosChange callback, uint32_t * callbackId )
```

**描述**

注册网络质量信息回调。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| callback | 网络质量回调函数。 |
| callbackId | 回调函数的ID，由系统分配，用于取消注册回调。 |

**返回：**

0 - 成功。

201 - 权限不足。

401 - 参数错误。

801 - 系统能力不支持。

62100001 - 内部错误。

62100002 - 系统服务操作失败。

62100003 - 注册请求达到上限。

**权限：**

ohos.permission.GET_NETWORK_INFO

### HMS_NetworkBoost_RegisterNetSceneCallback()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t HMS_NetworkBoost_RegisterNetSceneCallback (HMS_NetworkBoost_NetSceneChange callback, uint32_t * callbackId )
```

**描述**

注册网络场景变化回调。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| callback | 网络场景变化回调函数。 |
| callbackId | 回调函数的ID，由系统分配，用于取消注册回调。 |

**返回：**

0 - 成功。

201 - 权限不足。

401 - 参数错误。

801 - 系统能力不支持。

62100001 - 内部错误。

62100002 - 系统服务操作失败。

62100003 - 注册请求达到上限。

**权限：**

ohos.permission.GET_NETWORK_INFO

### HMS_NetworkBoost_ReportQoe()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t HMS_NetworkBoost_ReportQoe (NetworkBoost_ServiceType serviceType, NetworkBoost_QoeType qoeType )
```

**描述**

应用传输体验反馈。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| serviceType | 应用的业务类型。 |
| qoeType | 应用的网络体验类型。 |

**返回：**

0 - 成功。

201 - 权限不足。

401 - 参数错误。

801 - 系统能力不支持。

62100001 - 内部错误。

62100002 - 系统服务操作失败。

**权限：**

ohos.permission.GET_NETWORK_INFO

### HMS_NetworkBoost_SetHandoverMode()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t HMS_NetworkBoost_SetHandoverMode (NetworkBoost_HandoverMode mode)
```

**描述**

变更连接迁移模式。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| mode | 连接迁移模式。 |

**返回：**

0 - 成功。

201 - 权限不足。

401 - 参数错误。

801 - 系统能力不支持。

62100001 - 内部错误。

62100002 - 系统服务操作失败。

**权限：**

ohos.permission.GET_NETWORK_INFO

### HMS_NetworkBoost_UnregisterHandoverChangeCallback()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t HMS_NetworkBoost_UnregisterHandoverChangeCallback (uint32_t callbackId)
```

**描述**

取消注册连接迁移信息回调。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| callbackId | 回调的ID，在注册回调函数时由系统分配。 |

**返回：**

0 - 成功。

201 - 权限不足。

401 - 参数错误。

801 - 系统能力不支持。

62100001 - 内部错误。

62100002 - 系统服务操作失败。

**权限：**

ohos.permission.GET_NETWORK_INFO

### HMS_NetworkBoost_UnregisterNetQosCallback()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t HMS_NetworkBoost_UnregisterNetQosCallback (uint32_t callbackId)
```

**描述**

取消注册网络质量信息回调。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| callbackId | 回调的ID，在注册回调函数时由系统分配。 |

**返回：**

0 - 成功。

201 - 权限不足。

401 - 参数错误。

801 - 系统能力不支持。

62100001 - 内部错误。

62100002 - 系统服务操作失败。

**权限：**

ohos.permission.GET_NETWORK_INFO

### HMS_NetworkBoost_UnregisterNetSceneCallback()

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t HMS_NetworkBoost_UnregisterNetSceneCallback (uint32_t callbackId)
```

**描述**

取消注册网络场景变化回调。

**起始版本：** 5.1.0(18)

**参数:**

| 名称 | 描述 |
| --- | --- |
| callbackId | 回调的ID，在注册回调函数时由系统分配。 |

**返回：**

0 - 成功。

201 - 权限不足。

401 - 参数错误。

801 - 系统能力不支持。

62100001 - 内部错误。

62100002 - 系统服务操作失败。

**权限：**

ohos.permission.GET_NETWORK_INFO
