---
title: drawing_filter.h-头文件-C API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-filter-h
generated: '2025-10-18 14:35:31'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

声明与绘图模块中的滤波器对象相关的函数。

**引用文件：** <native_drawing/drawing_filter.h>

**库：** libnative_drawing.so

**起始版本：** 11

**相关模块：** [Drawing](capi-drawing.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_Drawing_Filter\* OH_Drawing_FilterCreate(void)](capi-drawing-filter-h.md#oh_drawing_filtercreate) | 创建一个滤波器对象。 |
| [void OH_Drawing_FilterSetImageFilter(OH_Drawing_Filter\* filter, OH_Drawing_ImageFilter\* imageFilter)](capi-drawing-filter-h.md#oh_drawing_filtersetimagefilter) | 为滤波器对象设置图像滤波器对象。  本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。  filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。 |
| [void OH_Drawing_FilterSetMaskFilter(OH_Drawing_Filter\* filter, OH_Drawing_MaskFilter\* maskFilter)](capi-drawing-filter-h.md#oh_drawing_filtersetmaskfilter) | 为滤波器对象设置蒙版滤波器对象。  本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。  filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。 |
| [void OH_Drawing_FilterSetColorFilter(OH_Drawing_Filter\* filter, OH_Drawing_ColorFilter\* colorFilter)](capi-drawing-filter-h.md#oh_drawing_filtersetcolorfilter) | 为滤波器对象设置颜色滤波器对象。  本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。  filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。 |
| [void OH_Drawing_FilterGetColorFilter(OH_Drawing_Filter\* filter, OH_Drawing_ColorFilter\* colorFilter)](capi-drawing-filter-h.md#oh_drawing_filtergetcolorfilter) | 从滤波器对象获取颜色滤波器对象。  本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。  filter、colorFilter任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。 |
| [void OH_Drawing_FilterDestroy(OH_Drawing_Filter\* filter)](capi-drawing-filter-h.md#oh_drawing_filterdestroy) | 销毁滤波器对象，并收回该对象占用的内存。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_Drawing_FilterCreate()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. OH_Drawing_Filter* OH_Drawing_FilterCreate(void)
```

**描述**

创建一个滤波器对象。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* | 返回创建的滤波器对象的指针。 |

### OH_Drawing_FilterSetImageFilter()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Drawing_FilterSetImageFilter(OH_Drawing_Filter* filter, OH_Drawing_ImageFilter* imageFilter)
```

**描述**

为滤波器对象设置图像滤波器对象。

本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。

filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |
| [OH_Drawing_ImageFilter](capi-drawing-oh-drawing-imagefilter.md)\* imageFilter | 指示指向图像滤波器[OH_Drawing_ImageFilter](capi-drawing-oh-drawing-imagefilter.md)对象的指针，为NULL表示清空滤波器对象中的图像滤波器效果。 |

### OH_Drawing_FilterSetMaskFilter()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Drawing_FilterSetMaskFilter(OH_Drawing_Filter* filter, OH_Drawing_MaskFilter* maskFilter)
```

**描述**

为滤波器对象设置蒙版滤波器对象。

本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。

filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |
| [OH_Drawing_MaskFilter](capi-drawing-oh-drawing-maskfilter.md)\* maskFilter | 指示指向蒙版滤波器对象[OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)的指针，为NULL表示清空滤波器对象中的蒙版滤波器效果。 |

### OH_Drawing_FilterSetColorFilter()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Drawing_FilterSetColorFilter(OH_Drawing_Filter* filter, OH_Drawing_ColorFilter* colorFilter)
```

**描述**

为滤波器对象设置颜色滤波器对象。

本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。

filter为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |
| [OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)\* colorFilter | 指示指向颜色滤波器对象[OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)的指针，为NULL表示清空滤波器对象中的颜色滤波器效果。 |

### OH_Drawing_FilterGetColorFilter()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Drawing_FilterGetColorFilter(OH_Drawing_Filter* filter, OH_Drawing_ColorFilter* colorFilter)
```

**描述**

从滤波器对象获取颜色滤波器对象。

本接口会产生错误码，可以通过[OH_Drawing_ErrorCodeGet](capi-drawing-error-code-h.md#oh_drawing_errorcodeget)查看错误码的取值。

filter、colorFilter任意一个为NULL时返回OH_DRAWING_ERROR_INVALID_PARAMETER。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |
| [OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)\* colorFilter | 指示指向颜色滤波器对象[OH_Drawing_ColorFilter](capi-drawing-oh-drawing-colorfilter.md)的指针。 |

### OH_Drawing_FilterDestroy()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Drawing_FilterDestroy(OH_Drawing_Filter* filter)
```

**描述**

销毁滤波器对象，并收回该对象占用的内存。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)\* filter | 指示指向滤波器对象[OH_Drawing_Filter](capi-drawing-oh-drawing-filter.md)的指针。 |
