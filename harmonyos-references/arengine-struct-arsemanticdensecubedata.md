---
title: AREngine_ARSemanticDenseCubeData-结构体-头文件和结构体-C API-AR Engine（AR引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arengine-struct-arsemanticdensecubedata
generated: '2025-10-18 14:02:35'
---

## 概述

支持设备PhoneTablet

高精几何重建对象的立方体数据。

作为[HMS_AREngine_ARSemanticDense_AcquireCubeData](arengine-capi-arengine.md#section7554459949)接口输入。

**起始版本：** 6.0.0(20)

**相关模块：** [AR Engine](arengine-capi-arengine.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| int32_t [id](arengine-struct-arsemanticdensecubedata.md#a8fd160424c15bc17d2860f26b1f67d3f) | 当前立方体的ID。 |
| int32_t [vertexSize](arengine-struct-arsemanticdensecubedata.md#a60bbc989bbfdd3ea9f45d9eafe7e8e35) | 当前立方体的顶点大小。 |
| float\* [vertexData](arengine-struct-arsemanticdensecubedata.md#section3737714246) | 当前立方体的顶点数据。  对应立方体的8个顶点。索引从立方体后表面开始，按逆时针方向排列。 |
| float [confidence](arengine-struct-arsemanticdensecubedata.md#section139458299242) | 当前立方体的置信度。 |
| AREngine_ARSemanticPlaneLabel [label](arengine-struct-arsemanticdensecubedata.md#section86565446916) | 当前立方体的语义标签。  参见[AREngine_ARSemanticPlaneLabel](arengine-capi-arengine.md#gafbb6b69fefdc417ba6437ce2fe587cb1)。 |

## 结构体成员变量说明

支持设备PhoneTablet

### id

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARSemanticDenseCubeData::id
```

**描述**

当前立方体的ID。

### vertexSize

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t AREngine_ARSemanticDenseCubeData::vertexSize
```

**描述**

当前立方体的顶点大小。

### vertexData

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float* AREngine_ARSemanticDenseCubeData::vertexData
```

**描述**

当前立方体的顶点数据。

### confidence

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float AREngine_ARSemanticDenseCubeData::confidence
```

**描述**

当前立方体的置信度。

### label

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float AREngine_ARSemanticDenseCubeData::label
```

**描述**

当前立方体的语义标签。
