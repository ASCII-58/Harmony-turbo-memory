---
title: NetworkBoost_DataSpeedAction-结构体-头文件和结构体-C API-Network Boost Kit（网络加速服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-struct-data_speed_action
generated: '2025-10-18 11:42:59'
---

## 概述

支持设备PhonePC/2in1Tablet

发包速率建议。

**起始版本：** 5.1.0(18)

**相关模块：** [NetworkBoost](network-boost-c-overview.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [NetworkBoost_DataSpeedSimpleAction](network-boost-c-overview.md#gae2c308911ff3569b20102600d64d460a) [dataSpeedSimpleAction](network-boost-c-struct-data_speed_action.md#a353fd22525c6131a7023e32793279ba1) | 应用发包策略的简单建议。 |
| uint64_t [linkUpBandwidth](network-boost-c-struct-data_speed_action.md#adc2fd85ca090dafbf77344ffe9b0b190) | 上行带宽。 |
| uint64_t [linkDownBandwidth](network-boost-c-struct-data_speed_action.md#a8043821dc58bdee4d152e3d1c4d463e9) | 下行带宽。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### dataSpeedSimpleAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_DataSpeedSimpleAction NetworkBoost_DataSpeedAction::dataSpeedSimpleAction
```

**描述**

应用发包策略的简单建议。

### linkDownBandwidth

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint64_t NetworkBoost_DataSpeedAction::linkDownBandwidth
```

**描述**

下行带宽。

### linkUpBandwidth

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint64_t NetworkBoost_DataSpeedAction::linkUpBandwidth
```

**描述**

上行带宽。
