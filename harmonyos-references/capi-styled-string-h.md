---
title: styled_string.h-头文件-C API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-styled-string-h
generated: '2025-10-18 09:13:19'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

在Native侧定义ArkUIText组件的文本样式。

**引用文件：** <arkui/styled_string.h>

**库：** libace_ndk.z.so

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**起始版本：** 12

**相关模块：** [ArkUI_NativeModule](capi-arkui-nativemodule.md)

**相关示例：**[StyledStringSample](https://gitee.com/harmonyos_samples/guide-snippets/tree/master/ArkUIKit/StyledStringSample)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [ArkUI_StyledString](capi-arkui-nativemodule-arkui-styledstring.md) | ArkUI_StyledString | 定义文本组件支持的格式化字符串数据对象。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [ArkUI_StyledString\* OH_ArkUI_StyledString_Create(OH_Drawing_TypographyStyle\* style, OH_Drawing_FontCollection\* collection)](capi-styled-string-h.md#oh_arkui_styledstring_create) | 创建指向ArkUI_StyledString对象的指针。 |
| [void OH_ArkUI_StyledString_Destroy(ArkUI_StyledString\* handle)](capi-styled-string-h.md#oh_arkui_styledstring_destroy) | 释放被ArkUI_StyledString对象占据的内存。 |
| [void OH_ArkUI_StyledString_PushTextStyle(ArkUI_StyledString\* handle, OH_Drawing_TextStyle\* style)](capi-styled-string-h.md#oh_arkui_styledstring_pushtextstyle) | 将新的排版风格设置到当前格式化字符串样式栈顶。 |
| [void OH_ArkUI_StyledString_AddText(ArkUI_StyledString\* handle, const char\* content)](capi-styled-string-h.md#oh_arkui_styledstring_addtext) | 基于当前格式化字符串样式设置对应的文本内容。 |
| [void OH_ArkUI_StyledString_PopTextStyle(ArkUI_StyledString\* handle)](capi-styled-string-h.md#oh_arkui_styledstring_poptextstyle) | 将当前格式化字符串对象中栈顶样式出栈。 |
| [OH_Drawing_Typography\* OH_ArkUI_StyledString_CreateTypography(ArkUI_StyledString\* handle)](capi-styled-string-h.md#oh_arkui_styledstring_createtypography) | 基于格式字符串对象创建指向OH_Drawing_Typography对象的指针，用于提前进行文本测算排版。 |
| [void OH_ArkUI_StyledString_AddPlaceholder(ArkUI_StyledString\* handle, OH_Drawing_PlaceholderSpan\* placeholder)](capi-styled-string-h.md#oh_arkui_styledstring_addplaceholder) | 设置占位符。 |
| [ArkUI_StyledString_Descriptor\* OH_ArkUI_StyledString_Descriptor_Create(void)](capi-styled-string-h.md#oh_arkui_styledstring_descriptor_create) | 创建属性字符串数据对象。 |
| [void OH_ArkUI_StyledString_Descriptor_Destroy(ArkUI_StyledString_Descriptor\* descriptor)](capi-styled-string-h.md#oh_arkui_styledstring_descriptor_destroy) | 释放被ArkUI_StyledString_Descriptor对象占据的内存。 |
| [int32_t OH_ArkUI_UnmarshallStyledStringDescriptor(uint8_t\* buffer, size_t bufferSize, ArkUI_StyledString_Descriptor\* descriptor)](capi-styled-string-h.md#oh_arkui_unmarshallstyledstringdescriptor) | 将包含属性字符串信息的字节数组反序列化为属性字符串。 |
| [int32_t OH_ArkUI_MarshallStyledStringDescriptor(uint8_t\* buffer, size_t bufferSize, ArkUI_StyledString_Descriptor\* descriptor, size_t\* resultSize)](capi-styled-string-h.md#oh_arkui_marshallstyledstringdescriptor) | 将属性字符串信息序列化为字节数组。 |
| [const char\* OH_ArkUI_ConvertToHtml(ArkUI_StyledString_Descriptor\* descriptor)](capi-styled-string-h.md#oh_arkui_converttohtml) | 将属性字符串信息转化成html。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_ArkUI_StyledString_Create()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. ArkUI_StyledString* OH_ArkUI_StyledString_Create(OH_Drawing_TypographyStyle* style, OH_Drawing_FontCollection* collection)
```

**描述：**

创建指向ArkUI_StyledString对象的指针。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Drawing_TypographyStyle](capi-drawing-oh-drawing-typographystyle.md)\* style | 指向OH_Drawing_TypographyStyle的指针，由[OH_Drawing_CreateTypographyStyle](capi-drawing-text-typography-h.md#oh_drawing_createtypographystyle)获取。 |
| [OH_Drawing_FontCollection](capi-drawing-oh-drawing-fontcollection.md)\* collection | 指向OH_Drawing_FontCollection的指针，由[OH_Drawing_CreateFontCollection](capi-drawing-font-collection-h.md)获取。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [ArkUI_StyledString](capi-arkui-nativemodule-arkui-styledstring.md)\* | 创建指向ArkUI_StyledString对象的指针。如果对象返回空指针，表示创建失败，失败的原因是地址空间已满，或者是style，collection参数异常如空指针。 |

### OH_ArkUI_StyledString_Destroy()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_ArkUI_StyledString_Destroy(ArkUI_StyledString* handle)
```

**描述：**

释放被ArkUI_StyledString对象占据的内存。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkUI_StyledString](capi-arkui-nativemodule-arkui-styledstring.md)\* handle | 指向ArkUI_StyledString对象的指针。 |

### OH_ArkUI_StyledString_PushTextStyle()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_ArkUI_StyledString_PushTextStyle(ArkUI_StyledString* handle, OH_Drawing_TextStyle* style)
```

**描述：**

将新的排版风格设置到当前格式化字符串样式栈顶。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkUI_StyledString](capi-arkui-nativemodule-arkui-styledstring.md)\* handle | 指向ArkUI_StyledString对象的指针。 |
| [OH_Drawing_TextStyle](capi-drawing-oh-drawing-textstyle.md)\* style | 指向OH_Drawing_TextStyle对象的指针。 |

### OH_ArkUI_StyledString_AddText()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void OH_ArkUI_StyledString_AddText(ArkUI_StyledString* handle, const char* content)
```

**描述：**

基于当前格式化字符串样式设置对应的文本内容。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkUI_StyledString](capi-arkui-nativemodule-arkui-styledstring.md)\* handle | 指向ArkUI_StyledString对象的指针。 |
| const char\* content | 指向文本内容的指针。 |

### OH_ArkUI_StyledString_PopTextStyle()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_ArkUI_StyledString_PopTextStyle(ArkUI_StyledString* handle)
```

**描述：**

将当前格式化字符串对象中栈顶样式出栈。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkUI_StyledString](capi-arkui-nativemodule-arkui-styledstring.md)\* handle | 指向ArkUI_StyledString对象的指针。 |

### OH_ArkUI_StyledString_CreateTypography()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. OH_Drawing_Typography* OH_ArkUI_StyledString_CreateTypography(ArkUI_StyledString* handle)
```

**描述：**

基于格式字符串对象创建指向OH_Drawing_Typography对象的指针，用于提前进行文本测算排版。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkUI_StyledString](capi-arkui-nativemodule-arkui-styledstring.md)\* handle | 指向ArkUI_StyledString对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OH_Drawing_Typography](capi-drawing-oh-drawing-typography.md)\* | 指向OH_Drawing_Typography对象的指针。如果对象返回空指针，表示创建失败，失败的原因可能是handle参数异常如空指针。 |

### OH_ArkUI_StyledString_AddPlaceholder()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_ArkUI_StyledString_AddPlaceholder(ArkUI_StyledString* handle, OH_Drawing_PlaceholderSpan* placeholder)
```

**描述：**

设置占位符。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkUI_StyledString](capi-arkui-nativemodule-arkui-styledstring.md)\* handle | 指向ArkUI_StyledString对象的指针。 |
| [OH_Drawing_PlaceholderSpan](capi-drawing-oh-drawing-placeholderspan.md)\* placeholder | 指向OH_Drawing_PlaceholderSpan对象的指针。 |

### OH_ArkUI_StyledString_Descriptor_Create()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. ArkUI_StyledString_Descriptor* OH_ArkUI_StyledString_Descriptor_Create(void)
```

**描述：**

创建属性字符串数据对象。

**起始版本：** 14

**返回：**

| 类型 | 说明 |
| --- | --- |
| [ArkUI_StyledString_Descriptor](i-arkui-nativemodule-arkui-styledstring-descriptor.md)\* | 指向ArkUI_StyledString_Descriptor对象的指针。 |

### OH_ArkUI_StyledString_Descriptor_Destroy()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_ArkUI_StyledString_Descriptor_Destroy(ArkUI_StyledString_Descriptor* descriptor)
```

**描述：**

释放被ArkUI_StyledString_Descriptor对象占据的内存。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkUI_StyledString_Descriptor](i-arkui-nativemodule-arkui-styledstring-descriptor.md)\* descriptor | 指向ArkUI_StyledString_Descriptor对象的指针。 |

### OH_ArkUI_UnmarshallStyledStringDescriptor()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_ArkUI_UnmarshallStyledStringDescriptor(uint8_t* buffer, size_t bufferSize, ArkUI_StyledString_Descriptor* descriptor)
```

**描述：**

将包含属性字符串信息的字节数组反序列化为属性字符串。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| uint8_t\* buffer | 待反序列化的字节数组。 |
| size_t bufferSize | 字节数组长度。 |
| [ArkUI_StyledString_Descriptor](i-arkui-nativemodule-arkui-styledstring-descriptor.md)\* descriptor | 指向ArkUI_StyledString_Descriptor对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int32_t | 错误码。  [ARKUI_ERROR_CODE_NO_ERROR](capi-native-type-h.md#arkui_errorcode) 成功。  [ARKUI_ERROR_CODE_PARAM_INVALID](capi-native-type-h.md#arkui_errorcode) 函数参数异常。 |

### OH_ArkUI_MarshallStyledStringDescriptor()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_ArkUI_MarshallStyledStringDescriptor(uint8_t* buffer, size_t bufferSize, ArkUI_StyledString_Descriptor* descriptor, size_t* resultSize)
```

**描述：**

将属性字符串信息序列化为字节数组。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| uint8_t\* buffer | 字节数组，用于存储属性字符串序列化后的数据。 |
| size_t bufferSize | 字节数组长度。 |
| [ArkUI_StyledString_Descriptor](i-arkui-nativemodule-arkui-styledstring-descriptor.md)\* descriptor | 指向ArkUI_StyledString_Descriptor对象的指针。 |
| size_t\* resultSize | 属性字符串转换后的字节数组实际长度。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int32_t | 错误码。  [ARKUI_ERROR_CODE_NO_ERROR](capi-native-type-h.md#arkui_errorcode) 成功。  [ARKUI_ERROR_CODE_PARAM_INVALID](capi-native-type-h.md#arkui_errorcode) 函数参数异常。  [ARKUI_ERROR_CODE_INVALID_STYLED_STRING](capi-native-type-h.md#arkui_errorcode) 无效的属性字符串。 |

### OH_ArkUI_ConvertToHtml()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. const char* OH_ArkUI_ConvertToHtml(ArkUI_StyledString_Descriptor* descriptor)
```

**描述：**

将属性字符串信息转化成html。

**起始版本：** 14

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [ArkUI_StyledString_Descriptor](i-arkui-nativemodule-arkui-styledstring-descriptor.md)\* descriptor | 指向ArkUI_StyledString_Descriptor对象的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char\* | html。该指针由内部管理，在OH_ArkUI_StyledString_Descriptor_Destroy()时释放。 |
