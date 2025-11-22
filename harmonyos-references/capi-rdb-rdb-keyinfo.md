---
title: Rdb_KeyInfo-结构体-C API-ArkData（方舟数据管理）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-rdb-rdb-keyinfo
generated: '2025-10-18 02:35:25'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

描述发生变化的行的主键或者行号。

**起始版本：** 11

**相关模块：** [RDB](capi-rdb.md)

**所在头文件：** [relational_store.h](capi-relational-store-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| int count | 表示发生变化的主键或者行号的数量。 |
| int type | 表示主键的类型[OH_ColumnType](capi-oh-data-value-h.md#oh_columntype)。 |
| [Rdb_KeyData](capi-rdb-rdb-keydata.md)\* data | 存放变化的具体数据 |
