---
title: want.h-头文件-C API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-want-h
generated: '2025-10-18 01:39:36'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

Want是对象间信息传递的载体，可以用于应用组件间的信息传递。 Want的使用场景之一是作为startAbility的参数，其包含了指定的启动目标，以及启动时需携带的相关数据，如bundleName和abilityName字段分别指明目标Ability所在应用的Bundle名称以及对应包内的Ability名称。当Ability A需要启动Ability B并传入一些数据时，可使用Want作为载体将这些数据传递给Ability B。

**引用文件：** <AbilityKit/ability_base/want.h>

**库：** libability_base_want.so

**系统能力：** SystemCapability.Ability.AbilityBase

**起始版本：** 15

**相关模块：** [AbilityBase](capi-abilitybase.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [AbilityBase_Element](capi-abilitybase-element.md) | AbilityBase_Element | 声明Want中Element结构体。 |
| [AbilityBase_Want](capi-abilitybase-want.md) | AbilityBase_Want | 声明Want数据结构。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [AbilityBase_Want\* OH_AbilityBase_CreateWant(AbilityBase_Element element)](capi-want-h.md#oh_abilitybase_createwant) | 创建Want。 |
| [AbilityBase_ErrorCode OH_AbilityBase_DestroyWant(AbilityBase_Want\* want)](capi-want-h.md#oh_abilitybase_destroywant) | 销毁Want。销毁后的Want不可使用，否则会导致未定义行为。 |
| [AbilityBase_ErrorCode OH_AbilityBase_SetWantElement(AbilityBase_Want\* want, AbilityBase_Element element)](capi-want-h.md#oh_abilitybase_setwantelement) | 设置Want中由bundleName、moduleName与abilityName组成的Element结构体。 |
| [AbilityBase_ErrorCode OH_AbilityBase_GetWantElement(AbilityBase_Want\* want, AbilityBase_Element\* element)](capi-want-h.md#oh_abilitybase_getwantelement) | 获取Want中由bundleName、moduleName与abilityName组成的Element结构体。 |
| [AbilityBase_ErrorCode OH_AbilityBase_SetWantCharParam(AbilityBase_Want\* want, const char\* key, const char\* value)](capi-want-h.md#oh_abilitybase_setwantcharparam) | 设置Want Param参数。 |
| [AbilityBase_ErrorCode OH_AbilityBase_GetWantCharParam(AbilityBase_Want\* want, const char\* key,char\* value, size_t valueSize)](capi-want-h.md#oh_abilitybase_getwantcharparam) | 获取Want Param参数。 |
| [AbilityBase_ErrorCode OH_AbilityBase_AddWantFd(AbilityBase_Want\* want, const char\* key, int32_t fd)](capi-want-h.md#oh_abilitybase_addwantfd) | 添加Want文件描述符。 |
| [AbilityBase_ErrorCode OH_AbilityBase_GetWantFd(AbilityBase_Want\* want, const char\* key, int32_t\* fd)](capi-want-h.md#oh_abilitybase_getwantfd) | 获取Want文件描述符。 |
| [AbilityBase_ErrorCode OH_AbilityBase_SetWantUri(AbilityBase_Want\* want, const char\* uri)](capi-want-h.md#oh_abilitybase_setwanturi) | 设置Want中URI字符串。 |
| [AbilityBase_ErrorCode OH_AbilityBase_GetWantUri(AbilityBase_Want\* want, char\* uri, size_t uriSize)](capi-want-h.md#oh_abilitybase_getwanturi) | 获取Want中URI字符串。URI可参考[Want中uri描述](js-apis-app-ability-want.md)。 |
| [AbilityBase_ErrorCode OH_AbilityBase_SetWantInt32Param(AbilityBase_Want\* want, const char\* key, int32_t value)](capi-want-h.md#oh_abilitybase_setwantint32param) | 设置Want中int32_t类型的值。 |
| [AbilityBase_ErrorCode OH_AbilityBase_GetWantInt32Param(AbilityBase_Want\* want, const char\* key, int32_t\* value)](capi-want-h.md#oh_abilitybase_getwantint32param) | 获取Want中int32_t类型的值。 |
| [AbilityBase_ErrorCode OH_AbilityBase_SetWantBoolParam(AbilityBase_Want\* want, const char\* key, bool value)](capi-want-h.md#oh_abilitybase_setwantboolparam) | 设置Want中bool类型的值。 |
| [AbilityBase_ErrorCode OH_AbilityBase_GetWantBoolParam(AbilityBase_Want\* want, const char\* key, bool\* value)](capi-want-h.md#oh_abilitybase_getwantboolparam) | 获取Want中bool类型的值。 |
| [AbilityBase_ErrorCode OH_AbilityBase_SetWantDoubleParam(AbilityBase_Want\* want, const char\* key, double value)](capi-want-h.md#oh_abilitybase_setwantdoubleparam) | 设置Want中double类型的值。 |
| [AbilityBase_ErrorCode OH_AbilityBase_GetWantDoubleParam(AbilityBase_Want\* want, const char\* key, double\* value)](capi-want-h.md#oh_abilitybase_getwantdoubleparam) | 获取Want中double类型的值。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_AbilityBase_CreateWant()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. AbilityBase_Want* OH_AbilityBase_CreateWant(AbilityBase_Element element)
```

**描述**

创建Want。

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Element](capi-abilitybase-element.md) element | Element数据结构。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* | 返回want数据结构。 |

### OH_AbilityBase_DestroyWant()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. AbilityBase_ErrorCode OH_AbilityBase_DestroyWant(AbilityBase_Want* want)
```

**描述**

销毁Want。销毁后的Want不可使用，否则会导致未定义行为。

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 销毁want成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - element参数无效。 |

### OH_AbilityBase_SetWantElement()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. AbilityBase_ErrorCode OH_AbilityBase_SetWantElement(AbilityBase_Want* want, AbilityBase_Element element)
```

**描述**

设置Want中由bundleName、moduleName与abilityName组成的Element结构体。

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| [AbilityBase_Element](capi-abilitybase-element.md) element | Element结构体。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 设置element成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空，element参数无效。 |

### OH_AbilityBase_GetWantElement()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. AbilityBase_ErrorCode OH_AbilityBase_GetWantElement(AbilityBase_Want* want, AbilityBase_Element* element)
```

**描述**

获取Want中由bundleName、moduleName与abilityName组成的Element结构体。

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| [AbilityBase_Element](capi-abilitybase-element.md)\* element | Element结构体。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 获取element成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空，element参数无效。 |

### OH_AbilityBase_SetWantCharParam()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```vbnet
1. AbilityBase_ErrorCode OH_AbilityBase_SetWantCharParam(AbilityBase_Want* want, const char* key, const char* value)
```

**描述**

设置Want Param参数，Param可参考[Want中的parameters参数](js-apis-inner-ability-want.md)。

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中字符串参数索引。 |
| const char\* value | Want中字符串。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 设置param成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_GetWantCharParam()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. AbilityBase_ErrorCode OH_AbilityBase_GetWantCharParam(AbilityBase_Want* want, const char* key,char* value, size_t valueSize)
```

**描述**

获取[OH_AbilityBase_SetWantCharParam](capi-want-h.md#oh_abilitybase_setwantcharparam)方法设置的Want Param参数。

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中字符串参数索引。 |
| char\* value | Want中字符串。 |
| size_t valueSize | value字符串长度。如果valueSize小于实际需要获取的value长度，则会报[ABILITY_BASE_ERROR_CODE_PARAM_INVALID](capi-ability-base-common-h.md#abilitybase_errorcode)错误。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 获取param成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_AddWantFd()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. AbilityBase_ErrorCode OH_AbilityBase_AddWantFd(AbilityBase_Want* want, const char* key, int32_t fd)
```

**描述**

添加Want文件描述符，文件描述符可通过[fs.open](js-apis-file-fs.md#fsopen)获取。

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中字符串参数索引。 |
| int32_t fd | 文件描述符，可通过[fs.open](js-apis-file-fs.md#fsopen)获取。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 添加want文件描述符成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_GetWantFd()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. AbilityBase_ErrorCode OH_AbilityBase_GetWantFd(AbilityBase_Want* want, const char* key, int32_t* fd)
```

**描述**

获取Want文件描述符。

**起始版本：** 15

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中字符串参数索引。 |
| int32_t\* fd | 文件描述符。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 获取want文件描述符成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_SetWantUri()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. AbilityBase_ErrorCode OH_AbilityBase_SetWantUri(AbilityBase_Want* want, const char* uri)
```

**描述**

设置Want中URI字符串，URI可参考[Want中URI描述](js-apis-app-ability-want.md)。

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* uri | 表示URI。如果在Want中指定了URI，则Want将匹配指定的URI信息。URI可参考[Want中URI描述](js-apis-app-ability-want.md)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 设置want中uri字符串成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_GetWantUri()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. AbilityBase_ErrorCode OH_AbilityBase_GetWantUri(AbilityBase_Want* want, char* uri, size_t uriSize)
```

**描述**

获取Want中URI字符串。URI可参考[Want中URI描述](js-apis-app-ability-want.md)。

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| char\* uri | 表示URI。如果在Want中指定了URI，则Want将匹配指定的URI信息。URI可参考[Want中URI描述](js-apis-app-ability-want.md)。 |
| size_t uriSize | URI字符串长度。如果uriSize小于实际需要获取的URI长度，则会报[ABILITY_BASE_ERROR_CODE_PARAM_INVALID](capi-ability-base-common-h.md#abilitybase_errorcode)错误。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 获取want中URI字符串成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_SetWantInt32Param()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. AbilityBase_ErrorCode OH_AbilityBase_SetWantInt32Param(AbilityBase_Want* want, const char* key, int32_t value)
```

**描述**

设置Want中int32_t类型的值。

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中int32_t类型值的参数索引。 |
| int32_t value | Want中int32_t类型的值。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 设置want中int32_t类型的值成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_GetWantInt32Param()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. AbilityBase_ErrorCode OH_AbilityBase_GetWantInt32Param(AbilityBase_Want* want, const char* key, int32_t* value)
```

**描述**

获取Want中int32_t类型的值。

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中int32_t类型值的参数索引。 |
| int32_t\* value | Want中int32_t类型的值。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 获取want中int32_t类型的值成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_SetWantBoolParam()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. AbilityBase_ErrorCode OH_AbilityBase_SetWantBoolParam(AbilityBase_Want* want, const char* key, bool value)
```

**描述**

设置Want中bool类型的值。

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中bool类型值的参数索引。 |
| bool value | Want中bool类型的值。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 设置want中bool类型的值成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_GetWantBoolParam()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. AbilityBase_ErrorCode OH_AbilityBase_GetWantBoolParam(AbilityBase_Want* want, const char* key, bool* value)
```

**描述**

获取Want中bool类型的值。

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中bool类型值的参数索引。 |
| bool\* value | Want中bool类型的值。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 获取want中bool类型的值成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_SetWantDoubleParam()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```vbnet
1. AbilityBase_ErrorCode OH_AbilityBase_SetWantDoubleParam(AbilityBase_Want* want, const char* key, double value)
```

**描述**

设置Want中double类型的值。

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中double类型值的参数索引。 |
| double value | Want中double类型的值。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 设置want中double类型的值成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |

### OH_AbilityBase_GetWantDoubleParam()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```vbnet
1. AbilityBase_ErrorCode OH_AbilityBase_GetWantDoubleParam(AbilityBase_Want* want, const char* key, double* value)
```

**描述**

获取Want中double类型的值。

**起始版本：** 17

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [AbilityBase_Want](capi-abilitybase-want.md)\* want | Want指针。 |
| const char\* key | Want中double类型值的参数索引。 |
| double\* value | Want中double类型的值。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [AbilityBase_ErrorCode](capi-ability-base-common-h.md#abilitybase_errorcode) | 返回执行结果。  ABILITY_BASE_ERROR_CODE_NO_ERROR - 获取want中double类型的值成功。  ABILITY_BASE_ERROR_CODE_PARAM_INVALID - want为空或非法入参。 |
