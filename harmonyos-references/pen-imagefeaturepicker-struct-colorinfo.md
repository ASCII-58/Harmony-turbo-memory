---
title: HMS_GCP_PickedColorInfo-结构体-头文件和结构体-C API-Pen Kit（手写笔服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pen-imagefeaturepicker-struct-colorinfo
generated: '2025-10-18 12:28:32'
---

## 概述

支持设备PhonePC/2in1Tablet

定义取色颜色信息的结构体。

**系统能力：** SystemCapability.Stylus.ColorPicker

**起始版本：** 5.0.0(12)

**相关模块：** [GlobalColorPicker](pen-imagefeaturepicker-c.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [HMS_GCP_Color](pen-imagefeaturepicker-struct-color.md) color | 提取的颜色值。 |
| [HMS_GCP_ColorSpace](pen-imagefeaturepicker-c.md#gafad683a86359c6a71ae84f54338e9e28) colorSpace | 颜色所属的颜色空间。 |
| int64_t [timestamp](pen-imagefeaturepicker-struct-colorinfo.md#af1b1674d2f73f350bb47d0f9d97a3664) | 提取颜色的时间戳。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### color

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. HMS_GCP_Color HMS_GCP_PickedColorInfo::color
```

**描述**

提取的颜色值。

### colorSpace

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. HMS_GCP_ColorSpace HMS_GCP_PickedColorInfo::colorSpace
```

**描述**

颜色所属的颜色空间。

### timestamp

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t HMS_GCP_PickedColorInfo::timestamp
```

**描述**

提取颜色的时间戳。
