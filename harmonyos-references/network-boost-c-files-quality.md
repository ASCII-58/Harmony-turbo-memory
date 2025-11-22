---
title: network_boost_quality.h-头文件-头文件和结构体-C API-Network Boost Kit（网络加速服务）-网络-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-files-quality
generated: '2025-10-18 11:42:30'
---

## 概述

支持设备PhonePC/2in1Tablet

声明用于网络质量模块的API。提供基本的函数、结构体和const定义。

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
| struct [NetworkBoost_NetworkQos](network-boost-c-struct-network_qos.md) | 网络质量回调信息。 |
| struct [NetworkBoost_NetworkQosArray](network-boost-c-struct-network_qos_array.md) | 网络质量变化的详细信息。 |
| struct [NetworkBoost_WeakSignalPrediction](network-boost-c-struct-weak_signal_prediction.md) | 弱信号预测相关信息。 |
| struct [NetworkBoost_NetworkScene](network-boost-c-struct-network_scene.md) | 网络场景状态变更回调信息。 |

### 宏定义

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [NETBOOST_MAX_PATH_NUM](network-boost-c-overview.md#ga7668e89aac2dea1d584a9ccacea33614) 4 | 网络质量变化的最大路径数量。 |
| [NB_BPS](network-boost-c-overview.md#gabdf273f7096ba64be754f03a0da421f1) 1 | 1bps |
| [NB_KBPS](network-boost-c-overview.md#gab99b17bff7ea6a679f99ac7cdd1b3700) 1000 | 1kbps |
| [NB_MBPS](network-boost-c-overview.md#gafd7fe5b6bd12a15f1eafab390bd8a8bd) 1000000 | 1mbps |
| [NB_GBPS](network-boost-c-overview.md#ga1e4efaf6c147fb7cfbd8f72083be3f82) 1000000000 | 1gbps |
| [NB_TBPS](network-boost-c-overview.md#gade9c8363d332d7740b454e2920315ac5) 1000000000000 | 1tbps，请使用uint64_t类型来避免溢出。 |

### 类型定义

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| typedef enum [NetworkBoost_RecommendedAction](network-boost-c-overview.md#ga42f25be03d340c17630c3a0f9cd0d123) [NetworkBoost_RecommendedAction](network-boost-c-overview.md#ga3543e6660b965ebc071fd13d359d6a39) | 应用数传策略建议。 |
| typedef enum [NetworkBoost_PathType](network-boost-c-overview.md#gae8474ae83c3add50ac3fa7702c089ea8) [NetworkBoost_PathType](network-boost-c-overview.md#ga45748b2a298346cbea2f1cbe573ffe72) | 数据路径类型，枚举值。 |
| typedef enum [NetworkBoost_Scene](network-boost-c-overview.md#ga972c3eb36772eb1affb0cd551429547b) [NetworkBoost_Scene](network-boost-c-overview.md#ga551f8ada8a742207e5eba134765d2a0f) | 网络场景类型。 |
| typedef enum [NetworkBoost_ServiceType](network-boost-c-overview.md#ga5b192f3d72de3ac083df4cf36cbc318f) [NetworkBoost_ServiceType](network-boost-c-overview.md#gaabe242932bb115198d2f27c0deedb0f5) | 应用业务类型。 |
| typedef enum [NetworkBoost_QoeType](network-boost-c-overview.md#ga539adc59ea2ca1c7498eac3a59bc62be) [NetworkBoost_QoeType](network-boost-c-overview.md#ga152febbb6bccad7017f37457e433ba6e) | 应用体验类型。 |
| typedef struct [NetworkBoost_NetworkQos](network-boost-c-struct-network_qos.md) [NetworkBoost_NetworkQos](network-boost-c-overview.md#ga950f78df8282426c91728728c8ca9e8e) | 网络质量回调信息。 |
| typedef struct [NetworkBoost_NetworkQosArray](network-boost-c-struct-network_qos_array.md) [NetworkBoost_NetworkQosArray](network-boost-c-overview.md#gac61cbd4df3cf59284dcbdc5860e6ef9b) | 网络质量变化的详细信息。 |
| typedef struct [NetworkBoost_WeakSignalPrediction](network-boost-c-struct-weak_signal_prediction.md) [NetworkBoost_WeakSignalPrediction](network-boost-c-overview.md#ga2d2d1a19e06dd2746d18eb9eaa8ae8af) | 弱信号预测相关信息。 |
| typedef struct [NetworkBoost_NetworkScene](network-boost-c-struct-network_scene.md) [NetworkBoost_NetworkScene](network-boost-c-overview.md#ga133be4442e775aa5b062a29f6de9bfe0) | 网络场景状态变更回调信息。 |
| typedef void(\* [HMS_NetworkBoost_NetQosChange](network-boost-c-overview.md#ga51a4f0de15c82e94eceafdc8444dd51a)) ([NetworkBoost_NetworkQosArray](network-boost-c-struct-network_qos_array.md) \*networkQosArray) | 网络质量变更回调。 |
| typedef void(\* [HMS_NetworkBoost_NetSceneChange](network-boost-c-overview.md#gab00c153ac0c6faf6066cd013ac1d97d4)) ([NetworkBoost_NetworkScene](network-boost-c-struct-network_scene.md) \*networkScene) | 网络场景状态变更回调。 |

### 枚举

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [NetworkBoost_RecommendedAction](network-boost-c-overview.md#ga42f25be03d340c17630c3a0f9cd0d123) {  NB_ACTION_DO_CACHING = 0, NB_ACTION_SUSPEND_DATA = 1, NB_ACTION_DECREASE_DATA = 2, NB_ACTION_INCREASE_DATA = 3,  NB_ACTION_KEEP_DATA = 4  } | 应用数传策略建议。 |
| [NetworkBoost_PathType](network-boost-c-overview.md#gae8474ae83c3add50ac3fa7702c089ea8) { NB_PATH_CELLULAR_PRIMARY = 0, NB_PATH_CELLULAR_SECONDARY = 1, NB_PATH_WIFI_PRIMARY = 2, NB_PATH_WIFI_SECONDARY = 3 } | 数据路径类型，枚举值。 |
| [NetworkBoost_Scene](network-boost-c-overview.md#ga972c3eb36772eb1affb0cd551429547b) { NB_SCENE_NORMAL = 0, NB_SCENE_CONGESTION = 1, NB_SCENE_FREQUENT_HANDOVER = 2, NB_SCENE_WEAK_SIGNAL = 3 } | 网络场景类型。 |
| [NetworkBoost_ServiceType](network-boost-c-overview.md#ga5b192f3d72de3ac083df4cf36cbc318f) {  NB_SERVICE_DEFAULT = 0, NB_SERVICE_BACKGROUND = 1, NB_SERVICE_REAL_TIME_VOICE = 2, NB_SERVICE_REAL_TIME_VIDEO = 3,  NB_SERVICE_CALL_SIGNALING = 4, NB_SERVICE_REAL_TIME_GAME = 5, NB_SERVICE_NORMAL_GAME = 6, NB_SERVICE_SHORT_VIDEO = 7,  NB_SERVICE_LONG_VIDEO = 8, NB_SERVICE_LIVE_STREAMING_ANCHOR = 9, NB_SERVICE_LIVE_STREAMING_WATCHER = 10, NB_SERVICE_DOWNLOAD = 11,  NB_SERVICE_UPLOAD = 12, NB_SERVICE_BROWSER = 13  } | 应用业务类型。 |
| [NetworkBoost_QoeType](network-boost-c-overview.md#ga539adc59ea2ca1c7498eac3a59bc62be) {  NB_QOE_GOOD = 0, NB_QOE_BAD_UNKNOWN = 1, NB_QOE_BAD_SERVER_ERROR = 2, NB_QOE_BAD_NO_DATA = 3,  NB_QOE_BAD_PACKET_LOST = 4, NB_QOE_BAD_PACKET_OUT_OF_ORDER = 5, NB_QOE_BAD_HIGH_JITTER = 6, NB_QOE_BAD_HIGH_LATENCY = 7  } | 应用体验类型。 |

### 函数

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| int32_t [HMS_NetworkBoost_RegisterNetQosCallback](network-boost-c-overview.md#ga72cac93efbd98d448ae2d3dc7d3b3dfe) ([HMS_NetworkBoost_NetQosChange](network-boost-c-overview.md#ga51a4f0de15c82e94eceafdc8444dd51a) callback, uint32_t \*callbackId) | 注册网络质量信息回调。 |
| int32_t [HMS_NetworkBoost_UnregisterNetQosCallback](network-boost-c-overview.md#gae435e58413bd125a9bca06aed0b6ebfe) (uint32_t callbackId) | 取消注册网络质量信息回调。 |
| int32_t [HMS_NetworkBoost_RegisterNetSceneCallback](network-boost-c-overview.md#ga13b998a6c6fca1a4b84dd77f547f20ea) ([HMS_NetworkBoost_NetSceneChange](network-boost-c-overview.md#gab00c153ac0c6faf6066cd013ac1d97d4) callback, uint32_t \*callbackId) | 注册网络场景变化信息回调。 |
| int32_t [HMS_NetworkBoost_UnregisterNetSceneCallback](network-boost-c-overview.md#gad7e9989cb65b01ba52e0b8427fa3e113) (uint32_t callbackId) | 取消注册网络场景变化信息回调。 |
| int32_t [HMS_NetworkBoost_ReportQoe](network-boost-c-overview.md#ga2d62d2b3ec0536118a28175d53e0f363) ([NetworkBoost_ServiceType](network-boost-c-overview.md#ga5b192f3d72de3ac083df4cf36cbc318f) serviceType, [NetworkBoost_QoeType](network-boost-c-overview.md#ga539adc59ea2ca1c7498eac3a59bc62be) qoeType) | 应用传输体验反馈。 |
