---
title: JSVM_PropertyHandlerConfigurationStruct-结构体-C API-公共基础能力 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-jsvm-jsvm-propertyhandlerconfigurationstruct
generated: '2025-10-18 19:10:14'
---

## 概述

支持设备PhonePC/2in1TabletWearable

当执行对象的getter、setter、deleter和enumerator操作时，该结构体中对应的函数回调将会触发。

**起始版本：** 12

**相关模块：** [JSVM](capi-jsvm.md)

**所在头文件：** [jsvm_types.h](capi-jsvm-types-h.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 成员变量

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| [JSVM_Value](capi-jsvm-jsvm-value--8h.md) namedPropertyData | 命名属性回调使用的数据。 |
| [JSVM_Value](capi-jsvm-jsvm-value--8h.md) indexedPropertyData | 索引属性回调使用的数据。 |

### 成员函数

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| [JSVM_Value (JSVM_CDECL\* genericNamedPropertyGetterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value thisArg,JSVM_Value namedPropertyData)](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md#genericnamedpropertygettercallback) | 通过获取实例对象的命名属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericNamedPropertySetterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value property,JSVM_Value thisArg,JSVM_Value namedPropertyData)](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md#genericnamedpropertysettercallback) | 通过设置实例对象的命名属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericNamedPropertyDeleterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value thisArg,JSVM_Value namedPropertyData)](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md#genericnamedpropertydeletercallback) | 通过删除实例对象的命名属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericNamedPropertyEnumeratorCallback)(JSVM_Env env,JSVM_Value thisArg,JSVM_Value namedPropertyData)](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md#genericnamedpropertyenumeratorcallback) | 通过获取对象上的所有命名属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericIndexedPropertyGetterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value thisArg,JSVM_Value indexedPropertyData)](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md#genericindexedpropertygettercallback) | 通过获取实例对象的索引属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericIndexedPropertySetterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value property,JSVM_Value thisArg,JSVM_Value indexedPropertyData)](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md#genericindexedpropertysettercallback) | 通过设置实例对象的索引属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericIndexedPropertyDeleterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value thisArg,JSVM_Value indexedPropertyData)](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md#genericindexedpropertydeletercallback) | 通过删除实例对象的索引属性而触发的回调函数。 |
| [JSVM_Value (JSVM_CDECL\* genericIndexedPropertyEnumeratorCallback)(JSVM_Env env,JSVM_Value thisArg,JSVM_Value indexedPropertyData)](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md#genericindexedpropertyenumeratorcallback) | 通过获取对象上的所有索引属性而触发的回调函数。 |

## 成员函数说明

支持设备PhonePC/2in1TabletWearable

### genericNamedPropertyGetterCallback()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. JSVM_Value (JSVM_CDECL* genericNamedPropertyGetterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value thisArg,JSVM_Value namedPropertyData)
```

**描述**

通过获取实例对象的命名属性而触发的回调函数。

### genericNamedPropertySetterCallback()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. JSVM_Value (JSVM_CDECL* genericNamedPropertySetterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value property,JSVM_Value thisArg,JSVM_Value namedPropertyData)
```

**描述**

通过设置实例对象的命名属性而触发的回调函数。

### genericNamedPropertyDeleterCallback()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. JSVM_Value (JSVM_CDECL* genericNamedPropertyDeleterCallback)(JSVM_Env env,JSVM_Value name,JSVM_Value thisArg,JSVM_Value namedPropertyData)
```

**描述**

通过删除实例对象的命名属性而触发的回调函数。

### genericNamedPropertyEnumeratorCallback()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. JSVM_Value (JSVM_CDECL* genericNamedPropertyEnumeratorCallback)(JSVM_Env env,JSVM_Value thisArg,JSVM_Value namedPropertyData)
```

**描述**

通过获取对象上的所有命名属性而触发的回调函数。

### genericIndexedPropertyGetterCallback()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. JSVM_Value (JSVM_CDECL* genericIndexedPropertyGetterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value thisArg,JSVM_Value indexedPropertyData)
```

**描述**

通过获取实例对象的索引属性而触发的回调函数。

### genericIndexedPropertySetterCallback()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. JSVM_Value (JSVM_CDECL* genericIndexedPropertySetterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value property,JSVM_Value thisArg,JSVM_Value indexedPropertyData)
```

**描述**

通过设置实例对象的索引属性而触发的回调函数。

### genericIndexedPropertyDeleterCallback()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. JSVM_Value (JSVM_CDECL* genericIndexedPropertyDeleterCallback)(JSVM_Env env,JSVM_Value index,JSVM_Value thisArg,JSVM_Value indexedPropertyData)
```

**描述**

通过删除实例对象的索引属性而触发的回调函数。

### genericIndexedPropertyEnumeratorCallback()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. JSVM_Value (JSVM_CDECL* genericIndexedPropertyEnumeratorCallback)(JSVM_Env env,JSVM_Value thisArg,JSVM_Value indexedPropertyData)
```

**描述**

通过获取对象上的所有索引属性而触发的回调函数。
