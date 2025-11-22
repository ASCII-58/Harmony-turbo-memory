---
title: oh_predicates.h-头文件-C API-ArkData（方舟数据管理）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-predicates-h
generated: '2025-10-18 02:23:56'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

表示关系型数据库（RDB）的谓词。

**引用文件：** <database/rdb/oh_predicates.h>

**库：** libnative_rdb_ndk.z.so

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 10

**相关模块：** [RDB](capi-rdb.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_Predicates](capi-rdb-oh-predicates.md) | OH_Predicates | 表示谓词。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_OrderType](capi-oh-predicates-h.md#oh_ordertype) | OH_OrderType | 排序方式。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [int OH_Predicates_NotLike(OH_Predicates \*predicates, const char \*field, const char \*pattern)](capi-oh-predicates-h.md#oh_predicates_notlike) | 设置OH_Predicates以匹配数据类型为字符串且值不类似于指定值的字段。  此方法类似于SQL语句中的“Not like”。 |
| [int OH_Predicates_Glob(OH_Predicates \*predicates, const char \*field, const char \*pattern)](capi-oh-predicates-h.md#oh_predicates_glob) | 设置OH_Predicates以匹配指定字段（数据类型为字符串）且值包含通配符的字段。  与like方法不同，此方法的输入参数区分大小写。 |
| [int OH_Predicates_NotGlob(OH_Predicates \*predicates, const char \*field, const char \*pattern)](capi-oh-predicates-h.md#oh_predicates_notglob) | 设置OH_Predicates以不匹配指定字段（数据类型为字符串）且值包含通配符的字段。  与Not Like方法不同，此方法的输入参数区分大小写。 |
| [int OH_Predicates_Having(OH_Predicates \*predicates, const char \*conditions, const OH_Data_Values \*values)](capi-oh-predicates-h.md#oh_predicates_having) | 设置OH_Predicates以指定条件来过滤分组结果，这些结果将出现在最终结果中。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### OH_OrderType

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum OH_OrderType
```

**描述**

排序方式。

**起始版本：** 10

| 枚举项 | 描述 |
| --- | --- |
| ASC = 0 | 升序排列。 |
| DESC = 1 | 降序排列。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_Predicates_NotLike()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_Predicates_NotLike(OH_Predicates *predicates, const char *field, const char *pattern)
```

**描述**

设置OH_Predicates以匹配数据类型为字符串且值不类似于指定值的字段。

此方法类似于SQL语句中的“Not like”。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | 表示指向[OH_Predicates](capi-rdb-oh-predicates.md)实例的指针。 |
| const char \*field | 表示数据库表中的列名。 |
| const char \*pattern | 表示谓词不匹配的模式。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行结果。  如果执行成功，返回RDB_OK。  如果输入参数无效，返回RDB_E_INVALID_ARGS。 |

### OH_Predicates_Glob()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_Predicates_Glob(OH_Predicates *predicates, const char *field, const char *pattern)
```

**描述**

设置OH_Predicates以匹配指定字段（数据类型为字符串）且值包含通配符的字段。

与like方法不同，此方法的输入参数区分大小写。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | 表示指向[OH_Predicates](capi-rdb-oh-predicates.md)实例的指针。 |
| const char \*field | 表示数据库表中的列名。 |
| const char \*pattern | 表示谓词匹配的样式。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行结果。  如果执行成功，返回RDB_OK。  如果输入参数无效，返回RDB_E_INVALID_ARGS。 |

### OH_Predicates_NotGlob()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_Predicates_NotGlob(OH_Predicates *predicates, const char *field, const char *pattern)
```

**描述**

设置OH_Predicates以不匹配指定字段（数据类型为字符串）且值包含通配符的字段。

与Not Like方法不同，此方法的输入参数区分大小写。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | 表示指向[OH_Predicates](capi-rdb-oh-predicates.md)实例的指针。 |
| const char \*field | 表示数据库表中的列名。 |
| const char \*pattern | 表示谓词不匹配的样式。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回执行结果。  如果执行成功，返回RDB_OK。  如果输入参数无效，返回RDB_E_INVALID_ARGS。 |

### OH_Predicates_Having()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int OH_Predicates_Having(OH_Predicates *predicates, const char *conditions, const OH_Data_Values *values)
```

**描述**

设置OH_Predicates以指定条件来过滤分组结果，这些结果将出现在最终结果中。

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_Predicates](capi-rdb-oh-predicates.md) \*predicates | 表示指向[OH_Predicates](capi-rdb-oh-predicates.md)实例的指针。 |
| const char \*conditions | 表示having子句中的过滤条件。 |
| const [OH_Data_Values](capi-rdb-oh-data-values.md) \*values | 表示指向[OH_Data_Values](capi-rdb-oh-data-values.md)实例的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回错误码。  如果执行成功，返回RDB_OK。  如果输入参数无效，返回RDB_E_INVALID_ARGS。 |
