---
title: Print_PrintAttributes-结构体-C API-Basic Services Kit（基础服务）-基础功能-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_print___print_attributes
generated: '2025-10-18 12:03:14'
---

## 概述

支持设备PhonePC/2in1Tablet

打印属性结构体。

**起始版本：** 13

**相关模块：**[OH_Print](_o_h___print.md)

**所在头文件：**[ohprint.h](ohprint_8h.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 成员变量

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [Print_Range](_print___range.md) [pageRange](_print___print_attributes.md#pagerange) | 打印范围。 |
| [Print_PageSize](_print___page_size.md) [pageSize](_print___print_attributes.md#pagesize) | 打印尺寸。 |
| [Print_Margin](_print___margin.md) [pageMargin](_print___print_attributes.md#pagemargin) | 打印边距。 |
| uint32_t [copyNumber](_print___print_attributes.md#copynumber) | 打印份数。 |
| uint32_t [duplexMode](_print___print_attributes.md#duplexmode) | 单双面。 |
| uint32_t [colorMode](_print___print_attributes.md#colormode) | 彩色。 |
| bool [isSequential](_print___print_attributes.md#issequential) | 顺序打印。 |
| bool [isLandscape](_print___print_attributes.md#islandscape) | 横纵向。 |
| bool [hasOption](_print___print_attributes.md#hasoption) | 打印选项标识位。 |
| char [options](_print___print_attributes.md#options) [256] | 打印选项。 |

## 结构体成员变量说明

支持设备PhonePC/2in1Tablet

### colorMode

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t Print_PrintAttributes::colorMode
```

**描述**

彩色。

### copyNumber

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t Print_PrintAttributes::copyNumber
```

**描述**

打印份数。

### duplexMode

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t Print_PrintAttributes::duplexMode
```

**描述**

单双面。

### hasOption

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool Print_PrintAttributes::hasOption
```

**描述**

打印选项标识位。

### isLandscape

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool Print_PrintAttributes::isLandscape
```

**描述**

横纵向。

### isSequential

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool Print_PrintAttributes::isSequential
```

**描述**

顺序打印。

### options

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. char Print_PrintAttributes::options[256]
```

**描述**

打印选项。

### pageMargin

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Print_Margin Print_PrintAttributes::pageMargin
```

**描述**

打印边距。

### pageRange

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Print_Range Print_PrintAttributes::pageRange
```

**描述**

打印范围。

### pageSize

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```cpp
1. Print_PageSize Print_PrintAttributes::pageSize
```

**描述**

打印尺寸。
