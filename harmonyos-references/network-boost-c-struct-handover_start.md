---
title: NetworkBoost_HandoverStart-结构体-头文件和结构体-C API-Network Boost Kit（网络加速服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-struct-handover_start
generated: '2025-10-18 11:43:04'
---

## 概述

支持设备PhonePC/2in1Tablet

连接迁移开始信息。

**起始版本：** 5.1.0(18)

**相关模块：** [NetworkBoost](network-boost-c-overview.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| uint32_t [expires](network-boost-c-struct-handover_start.md#a405fb82f10e067f1dacd91e1eac02725) | 连接迁移全流程的超时时间，单位为秒，取值为任意正整数或者0。 |
| [NetworkBoost_DataSpeedAction](network-boost-c-struct-data_speed_action.md) [dataSpeedAction](network-boost-c-struct-handover_start.md#a9ef2e94bd85d1dbe00f1a0021c4fc7b5) | 老链路的发包建议。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### dataSpeedAction

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_DataSpeedAction NetworkBoost_HandoverStart::dataSpeedAction
```

**描述**

老链路的发包建议。

### expires

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t NetworkBoost_HandoverStart::expires
```

**描述**

连接迁移全流程的超时时间，单位为秒，取值为任意正整数或者0。
