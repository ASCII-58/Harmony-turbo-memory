---
title: drawing_font_collection.h-头文件-C API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-drawing-font-collection-h
generated: '2025-10-18 14:36:36'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义绘制模块中与字体集合相关的函数。

**引用文件：** <native_drawing/drawing_font_collection.h>

**库：** libnative_drawing.so

**起始版本：** 8

**相关模块：** [Drawing](capi-drawing.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_Drawing_FontCollection\* OH_Drawing_CreateFontCollection(void)](capi-drawing-font-collection-h.md#oh_drawing_createfontcollection) | 创建字体集对象[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)。 |
| [void OH_Drawing_DestroyFontCollection(OH_Drawing_FontCollection\* fontCollection)](capi-drawing-font-collection-h.md#oh_drawing_destroyfontcollection) | 释放被字体集对象占据的内存。 |
| [void OH_Drawing_DisableFontCollectionFallback(OH_Drawing_FontCollection\* fontCollection)](capi-drawing-font-collection-h.md#oh_drawing_disablefontcollectionfallback) | 禁用系统字体。 |
| [void OH_Drawing_DisableFontCollectionSystemFont(OH_Drawing_FontCollection\* fontCollection)](capi-drawing-font-collection-h.md#oh_drawing_disablefontcollectionsystemfont) | 禁用系统字体。 |
| [OH_Drawing_FontCollection\* OH_Drawing_CreateSharedFontCollection(void)](capi-drawing-font-collection-h.md#oh_drawing_createsharedfontcollection) | 创建可共享的字体集对象[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)。 |
| [void OH_Drawing_ClearFontCaches(OH_Drawing_FontCollection\* fontCollection)](capi-drawing-font-collection-h.md#oh_drawing_clearfontcaches) | 清理字体排版缓存（字体排版缓存本身设有内存上限和清理机制，所占内存有限，如无内存要求，不建议清理）。 |
| [OH_Drawing_FontCollection\* OH_Drawing_GetFontCollectionGlobalInstance(void)](capi-drawing-font-collection-h.md#oh_drawing_getfontcollectionglobalinstance) | 获取全局字体集对象[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)，可感知主题字信息，禁止释放该对象。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_Drawing_CreateFontCollection()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. OH_Drawing_FontCollection* OH_Drawing_CreateFontCollection(void)
```

**描述**

创建字体集对象[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 8

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)\* | 指向创建的字体集对象的指针。该函数创建的字体集指针对象OH_Drawing_FontCollection只能被一个[OH_Drawing_TypographyCreate](capi-drawing-oh-drawing-typographycreate.md)对象使用，无法被多个OH_Drawing_TypographyCreate对象共享使用。如需在多个OH_Drawing_TypographyCreate对象间共享同一个OH_Drawing_FontCollection，请使用[OH_Drawing_CreateSharedFontCollection](capi-drawing-font-collection-h.md#oh_drawing_createsharedfontcollection)函数创建OH_Drawing_FontCollection对象。 |

### OH_Drawing_DestroyFontCollection()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Drawing_DestroyFontCollection(OH_Drawing_FontCollection* fontCollection)
```

**描述**

释放被字体集对象占据的内存。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)\* fontCollection | 指向字体集对象的指针。 |

### OH_Drawing_DisableFontCollectionFallback()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Drawing_DisableFontCollectionFallback(OH_Drawing_FontCollection* fontCollection)
```

**描述**

禁用系统字体。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)\* fontCollection | 指向字体集对象[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)的指针。 |

### OH_Drawing_DisableFontCollectionSystemFont()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Drawing_DisableFontCollectionSystemFont(OH_Drawing_FontCollection* fontCollection)
```

**描述**

禁用系统字体。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)\* fontCollection | 指向字体集对象[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)的指针。 |

### OH_Drawing_CreateSharedFontCollection()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. OH_Drawing_FontCollection* OH_Drawing_CreateSharedFontCollection(void)
```

**描述**

创建可共享的字体集对象[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)\* | 指向创建的字体集对象的指针。 |

### OH_Drawing_ClearFontCaches()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_Drawing_ClearFontCaches(OH_Drawing_FontCollection* fontCollection)
```

**描述**

清理字体排版缓存（字体排版缓存本身设有内存上限和清理机制，所占内存有限，如无内存要求，不建议清理）。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)\* fontCollection | 指向字体集对象[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)的指针。 |

### OH_Drawing_GetFontCollectionGlobalInstance()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. OH_Drawing_FontCollection* OH_Drawing_GetFontCollectionGlobalInstance(void)
```

**描述**

获取全局字体集对象[OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)，可感知主题字信息，禁止释放该对象。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeDrawing

**起始版本：** 14

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)\* | 指向全局字体集对象的指针。 |
