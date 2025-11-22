---
title: NetworkBoost_NetworkScene-结构体-头文件和结构体-C API-Network Boost Kit（网络加速服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-struct-network_scene
generated: '2025-10-18 11:43:35'
---

## 概述

支持设备PhonePC/2in1Tablet

网络场景状态变更回调信息。

**起始版本：** 5.1.0(18)

**相关模块：** [NetworkBoost](network-boost-c-overview.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [NetworkBoost_PathType](network-boost-c-overview.md#gae8474ae83c3add50ac3fa7702c089ea8) [pathType](network-boost-c-struct-network_scene.md#a8482eea8e053e7c87827791ec8475667) | 表明相应的数据路径上的网络场景信息。 |
| [NetworkBoost_Scene](network-boost-c-overview.md#ga972c3eb36772eb1affb0cd551429547b) [scene](network-boost-c-struct-network_scene.md#aca04921adb354e932a568fd7e25bee8a) | 网络场景类型。 |
| [NetworkBoost_RecommendedAction](network-boost-c-overview.md#ga42f25be03d340c17630c3a0f9cd0d123) [recommendedAction](network-boost-c-struct-network_scene.md#af04cbbf4bd58912d326fe1ce9dd29996) | 建议的数传策略。 |
| [NetworkBoost_WeakSignalPrediction](network-boost-c-struct-weak_signal_prediction.md) [weakSignalPrediction](network-boost-c-struct-network_scene.md#a2c20aff105c80187547bb03e7503e404) | 弱信号预测相关信息。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### pathType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_PathType NetworkBoost_NetworkScene::pathType
```

**描述**

表明相应的数据路径上的网络场景信息。

### recommendedAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_RecommendedAction NetworkBoost_NetworkScene::recommendedAction
```

**描述**

建议的数传策略。

### scene

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_Scene NetworkBoost_NetworkScene::scene
```

**描述**

网络场景类型。

### weakSignalPrediction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_WeakSignalPrediction NetworkBoost_NetworkScene::weakSignalPrediction
```

**描述**

弱信号预测相关信息。
