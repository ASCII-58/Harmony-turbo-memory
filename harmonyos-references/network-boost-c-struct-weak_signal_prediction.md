---
title: NetworkBoost_WeakSignalPrediction-结构体-头文件和结构体-C API-Network Boost Kit（网络加速服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-struct-weak_signal_prediction
generated: '2025-10-18 11:43:38'
---

## 概述

支持设备PhonePC/2in1Tablet

弱信号预测相关信息。

**起始版本：** 5.1.0(18)

**相关模块：** [NetworkBoost](network-boost-c-overview.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| bool [isLastPredictionValid](network-boost-c-struct-weak_signal_prediction.md#aaba94cd96106bc8e7f5474642c0d7fda) | 最近一次的弱信号预测是否有效，true表示最近一次的弱信号预测依旧有效，false表示最近一次的弱信号预测失效，此时startTime和duration参数忽略。 |
| uint32_t [startTime](network-boost-c-struct-weak_signal_prediction.md#a63b7e6caf5bb45d7950a9c098093c7d5) | 预计多长时间进入弱信号（单位：秒），取值范围为0和任意正数。 |
| uint32_t [duration](network-boost-c-struct-weak_signal_prediction.md#a5186381056b65766101e954ae175c8a1) | 预计在弱信号区域停留时长（单位：秒），取任意正数。取值0，此次预测结果无效。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### duration

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t NetworkBoost_WeakSignalPrediction::duration
```

**描述**

预计在弱信号区域停留时长（单位：秒），取任意正数。取值0，此次预测结果无效。

### isLastPredictionValid

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool NetworkBoost_WeakSignalPrediction::isLastPredictionValid
```

**描述**

最近一次的弱信号预测是否有效，true表示最近一次的弱信号预测依旧有效，false表示最近一次的弱信号预测失效，此时startTime和duration参数忽略。

### startTime

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t NetworkBoost_WeakSignalPrediction::startTime
```

**描述**

预计多长时间进入弱信号（单位：秒），取值范围为0和任意正数。
