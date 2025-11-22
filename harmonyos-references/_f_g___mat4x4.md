---
title: FG_Mat4x4-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___mat4x4
generated: '2025-10-18 16:14:20'
---

## 概述

支持设备PhoneTablet

此结构体描述列主序4x4矩阵。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| float [data](_f_g___mat4x4.md#ae6eb736bcf3778d67c854993b9349915) [16U] | 4x4列主序矩阵元素值组成的一维数组：  收起  自动换行  深色代码主题  复制  ```kotlin 1. | a11 a12 a13 a14 | 2. A  = | a21 a22 a23 a24 | 3. | a31 a32 a33 a34 | 4. | a41 a42 a43 a44 | 5. data[16] = {a11, a21, a31, a41, a12, a22, a32, a42, a13, a23, a33, a43, a14, a24, a34, a44} ``` |

## 结构体成员变量说明

支持设备PhoneTablet

### data

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cangjie
1. float FG_Mat4x4::data[16U]
```

**描述**

4x4列主序矩阵元素值组成的一维数组：

收起

自动换行

深色代码主题

复制

```kotlin
1. | a11 a12 a13 a14 |
2. A  = | a21 a22 a23 a24 |
3. | a31 a32 a33 a34 |
4. | a41 a42 a43 a44 |
5. data[16] = {a11, a21, a31, a41, a12, a22, a32, a42, a13, a23, a33, a43, a14, a24, a34, a44}
```
