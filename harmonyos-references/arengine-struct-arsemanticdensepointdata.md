---
title: AREngine_ARSemanticDensePointData-结构体-头文件和结构体-C API-AR Engine（AR引擎服务）-图形 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arengine-struct-arsemanticdensepointdata
generated: '2025-10-18 14:02:03'
---

## 概述

支持设备PhoneTablet

高精几何重建对象的稠密点云数据。

作为[HMS_AREngine_ARSemanticDense_AcquirePointData](arengine-capi-arengine.md#section288942515910)接口输入。

**起始版本：** 6.0.0(20)

**相关模块：** [AR Engine](arengine-capi-arengine.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| int32_t [id](arengine-struct-arsemanticdensepointdata.md#a8fd160424c15bc17d2860f26b1f67d3f) | 当前点的ID。 |
| float [x](arengine-struct-arsemanticdensepointdata.md#a60bbc989bbfdd3ea9f45d9eafe7e8e35) | 当前点的X坐标。 |
| float [y](arengine-struct-arsemanticdensepointdata.md#section3737714246) | 当前点的Y坐标。 |
| float [z](arengine-struct-arsemanticdensepointdata.md#section1948521711242) | 当前点的Z坐标。 |
| int32_t [r](arengine-struct-arsemanticdensepointdata.md#section168088181247) | 当前点的颜色，RGBA表示，这里是R的值。 |
| int32_t [g](arengine-struct-arsemanticdensepointdata.md#section13605141942412) | 当前点的颜色，RGBA表示，这里是G的值。 |
| int32_t [b](arengine-struct-arsemanticdensepointdata.md#section173378203245) | 当前点的颜色，RGBA表示，这里是B的值。 |
| int32_t [a](arengine-struct-arsemanticdensepointdata.md#section216215292248) | 当前点的颜色，RGBA表示，这里是A的值。 |
| float [confidence](arengine-struct-arsemanticdensepointdata.md#section139458299242) | 当前点的置信度。 |

## 结构体成员变量说明

支持设备PhoneTablet

### id

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARSemanticDensePointData::id
```

**描述**

当前点的ID。

### x

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float AREngine_ARSemanticDensePointData::x
```

**描述**

当前点的X坐标。

### y

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float AREngine_ARSemanticDensePointData::y
```

**描述**

当前点的Y坐标。

### z

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float AREngine_ARSemanticDensePointData::z
```

**描述**

当前点的Z坐标。

### r

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARSemanticDensePointData::r
```

**描述**

当前点的颜色，RGBA表示，这里是R的值。

### g

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARSemanticDensePointData::g
```

**描述**

当前点的颜色，RGBA表示，这里是G的值。

### b

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARSemanticDensePointData::b
```

**描述**

当前点的颜色，RGBA表示，这里是B的值。

### a

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARSemanticDensePointData::a
```

**描述**

当前点的颜色，RGBA表示，这里是A的值。

### confidence

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float AREngine_ARSemanticDensePointData::confidence
```

**描述**

当前点的置信度。
