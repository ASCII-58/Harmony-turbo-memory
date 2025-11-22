---
title: Location_BasicInfo-结构体-C API-Location Kit（位置服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_location___basic_info
generated: '2025-10-18 18:13:17'
---

## 概述

支持设备PhonePC/2in1TabletWearable

定义位置基本信息的结构体。

**起始版本：** 13

**相关模块：**[Location](_location.md)

**所在头文件：**[oh_location_type.h](oh__location__type_8h.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 成员变量

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| double [latitude](_location___basic_info.md#latitude) | 表示纬度信息，正值表示北纬，负值表示南纬。取值范围为-90到90。仅支持WGS84坐标系。 |
| double [longitude](_location___basic_info.md#longitude) | 表示经度信息，正值表示东经，负值表示西经。取值范围为-180到180。仅支持WGS84坐标系。 |
| double [altitude](_location___basic_info.md#altitude) | 表示高度信息，单位米。 |
| double [accuracy](_location___basic_info.md#accuracy) | 表示精度信息，单位米。 |
| double [speed](_location___basic_info.md#speed) | 表示速度信息，单位米每秒。 |
| double [direction](_location___basic_info.md#direction) | 表示航向信息。单位是“度”，取值范围为0到360。 |
| int64_t [timeForFix](_location___basic_info.md#timeforfix) | 表示位置时间戳，UTC格式。 |
| int64_t [timeSinceBoot](_location___basic_info.md#timesinceboot) | 表示获取位置的时间戳。  值为从最近一次开机到获取位置所经过的时间，即每次重启会重置该时间计算。  单位为纳秒。 |
| double [altitudeAccuracy](_location___basic_info.md#altitudeaccuracy) | 表示高度信息的精度，单位米。 |
| double [speedAccuracy](_location___basic_info.md#speedaccuracy) | 表示速度信息的精度，单位米每秒。 |
| double [directionAccuracy](_location___basic_info.md#directionaccuracy) | 表示航向信息的精度。单位是“度”，取值范围为0到360。 |
| int64_t [uncertaintyOfTimeSinceBoot](_location___basic_info.md#uncertaintyoftimesinceboot) | 表示位置时间戳（timeSinceBoot）的不确定度。单位为纳秒。 |
| [Location_SourceType](_location.md#location_sourcetype) [locationSourceType](_location___basic_info.md#locationsourcetype) | 表示定位结果的来源。  详细定义请参考[Location_SourceType](_location.md#location_sourcetype)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletWearable

### accuracy

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Location_BasicInfo::accuracy
```

**描述**

表示精度信息，单位米。

### altitude

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Location_BasicInfo::altitude
```

**描述**

表示高度信息，单位米。

### altitudeAccuracy

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Location_BasicInfo::altitudeAccuracy
```

**描述**

表示高度信息的精度，单位米。

### direction

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Location_BasicInfo::direction
```

**描述**

表示航向信息。单位是“度”，取值范围为0到360。

### directionAccuracy

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Location_BasicInfo::directionAccuracy
```

**描述**

表示航向信息的精度。单位是“度”，取值范围为0到360。

### latitude

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Location_BasicInfo::latitude
```

**描述**

表示纬度信息，正值表示北纬，负值表示南纬。取值范围为-90到90。仅支持WGS84坐标系。

### locationSourceType

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Location_SourceType Location_BasicInfo::locationSourceType
```

**描述**

表示定位结果的来源。 详细定义请参考[Location_SourceType](_location.md#location_sourcetype)。

### longitude

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Location_BasicInfo::longitude
```

**描述**

表示经度信息，正值表示东经，负值表示西经。取值范围为-180到180。仅支持WGS84坐标系。

### speed

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Location_BasicInfo::speed
```

**描述**

表示速度信息，单位米每秒。

### speedAccuracy

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. double Location_BasicInfo::speedAccuracy
```

**描述**

表示速度信息的精度，单位米每秒。

### timeForFix

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t Location_BasicInfo::timeForFix
```

**描述**

表示位置时间戳，UTC格式。

### timeSinceBoot

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t Location_BasicInfo::timeSinceBoot
```

**描述**

表示位置时间戳，开机时间格式。

### uncertaintyOfTimeSinceBoot

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int64_t Location_BasicInfo::uncertaintyOfTimeSinceBoot
```

**描述**

表示位置时间戳的不确定度。
