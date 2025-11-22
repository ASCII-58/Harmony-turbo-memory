---
title: NetworkBoost_NetworkQos-结构体-头文件和结构体-C API-Network Boost Kit（网络加速服务）-网络-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/network-boost-c-struct-network_qos
generated: '2025-10-18 11:43:13'
---

## 概述

支持设备PhonePC/2in1Tablet

网络质量回调信息。

**起始版本：** 5.1.0(18)

**相关模块：** [NetworkBoost](network-boost-c-overview.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [NetworkBoost_PathType](network-boost-c-overview.md#gae8474ae83c3add50ac3fa7702c089ea8) [pathType](network-boost-c-struct-network_qos.md#aa2c0dbab80006b4f907cc4ed6ba1069e) | 相应的数据路径上的网络质量信息。 |
| uint64_t [linkUpBandwidth](network-boost-c-struct-network_qos.md#aa52e26c49ee8385d48729c92944aa76e) | 上行带宽信息，单位为bps。 |
| uint64_t [linkDownBandwidth](network-boost-c-struct-network_qos.md#ad718456602334a20ef9a527cf32f736e) | 下行带宽信息，单位为bps。 |
| uint64_t [linkUpRate](network-boost-c-struct-network_qos.md#adea87b33659ab8d87566b97d9f4afdc8) | 上行速率，单位为bps。 |
| uint64_t [linkDownRate](network-boost-c-struct-network_qos.md#ad607a0c7adddc87641499a1c21501e9a) | 下行速率，单位为bps。 |
| uint32_t [rttMs](network-boost-c-struct-network_qos.md#a77a16170d4a0ab235de7c0ca59db88dc) | RTT时延，单位为毫秒，取值范围是任意正数。 |
| uint32_t [linkUpBufferDelayMs](network-boost-c-struct-network_qos.md#a13c017d5d078e43588c9be922c6b39dd) | 上行发送空口缓冲时延，单位为毫秒，取值范围是任意正数。 |
| uint32_t [linkUpBufferCongestionPercent](network-boost-c-struct-network_qos.md#aa5d0ece94735554c3c0c8296a6e4d1d1) | 上行发送空口缓冲时延占总缓冲时间的比例，取值范围[0, 100]。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### linkDownBandwidth

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint64_t NetworkBoost_NetworkQos::linkDownBandwidth
```

**描述**

下行带宽信息，单位为bps。

### linkDownRate

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint64_t NetworkBoost_NetworkQos::linkDownRate
```

**描述**

下行速率，单位为bps。

### linkUpBandwidth

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint64_t NetworkBoost_NetworkQos::linkUpBandwidth
```

**描述**

上行带宽信息，单位为bps。

### linkUpBufferCongestionPercent

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t NetworkBoost_NetworkQos::linkUpBufferCongestionPercent
```

**描述**

上行发送空口缓冲时延占总缓冲时间的比例，取值范围[0, 100]。

### linkUpBufferDelayMs

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t NetworkBoost_NetworkQos::linkUpBufferDelayMs
```

**描述**

上行发送空口缓冲时延（单位ms），取值范围是任意正数。

### linkUpRate

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint64_t NetworkBoost_NetworkQos::linkUpRate
```

**描述**

上行速率，单位为bps。

### pathType

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. NetworkBoost_PathType NetworkBoost_NetworkQos::pathType
```

**描述**

相应的数据路径上的网络质量信息。

### rttMs

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t NetworkBoost_NetworkQos::rttMs
```

**描述**

RTT时延（单位ms），取值范围是任意正数。
