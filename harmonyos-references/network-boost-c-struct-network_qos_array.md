---
title: NetworkBoost_NetworkQosArray-结构体-头文件和结构体-C API-Network Boost Kit（网络加速服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-struct-network_qos_array
generated: '2025-10-18 11:43:33'
---

## 概述

支持设备PhonePC/2in1Tablet

网络质量变化的详细信息。

**起始版本：** 5.1.0(18)

**相关模块：** [NetworkBoost](network-boost-c-overview.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| uint32_t [pathNum](network-boost-c-struct-network_qos_array.md#a7881dde170513e4e1eb2f6030d224837) | 网络质量信息中的路径数量，取值范围 [1, 4]。 |
| [NetworkBoost_NetworkQos](network-boost-c-struct-network_qos.md) [networkQos](network-boost-c-struct-network_qos_array.md#a85ba381b3f959459d2a832ab2b5e13ff) [[NETBOOST_MAX_PATH_NUM](network-boost-c-overview.md#ga7668e89aac2dea1d584a9ccacea33614)] | 多条路径的网络质量信息，每一项为一条路径的网络质量信息，取值范围 [0, pathNum-1]。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### networkQos

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cangjie
1. NetworkBoost_NetworkQos NetworkBoost_NetworkQosArray::networkQos[NETBOOST_MAX_PATH_NUM]
```

**描述**

多条路径的网络质量信息，每一项为一条路径的网络质量信息，取值范围 [0, pathNum-1]。

### pathNum

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t NetworkBoost_NetworkQosArray::pathNum
```

**描述**

网络质量信息中的路径数量，取值范围 [1, 4]。
