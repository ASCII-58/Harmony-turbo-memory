---
title: HandWrite_HistoricalPoint-结构体-头文件和结构体-C API-Pen Kit（手写笔服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pen-handwrite-struct-historicalpoint
generated: '2025-10-18 12:28:34'
---

## 概述

支持设备PhonePC/2in1Tablet

定义历史触摸点信息的结构体。

**系统能力：**SystemCapability.Stylus.HandWrite

**起始版本：**6.0.0(20)

**相关模块：**[HandWrite](pen-handwrite-c.md)

**所在头文件：**[native_handwrite_api.h](pen-handwrite-headerfile-declare.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| float [x](pen-handwrite-struct-historicalpoint.md#section20387061661) | 历史触摸点的X坐标，相对于被触摸元素左边缘，单位：像素。 |
| float [y](pen-handwrite-struct-historicalpoint.md#section72219335715) | 历史触摸点的Y坐标，相对于被触摸元素上边缘，单位：像素。 |
| int64_t [timeStamp](pen-handwrite-struct-historicalpoint.md#section12061557279) | 当前历史触摸点的时间戳，单位：ns。 |
| float [force](pen-handwrite-struct-historicalpoint.md#section3181185590) | 当前历史触摸点的压力值。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### x

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. float HandWrite_HistoricalPoint::x
```

**描述**

历史触摸点的X坐标，相对于被触摸元素左边缘。

### y

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. float HandWrite_HistoricalPoint::y
```

**描述**

历史触摸点的Y坐标，相对于被触摸元素上边缘。

### timeStamp

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t HandWrite_HistoricalPoint::timeStamp
```

**描述**

当前历史触摸点的时间戳，单位为ns。

### force

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. float HandWrite_HistoricalPoint::force
```

**描述**

当前历史触摸点的压力值。
