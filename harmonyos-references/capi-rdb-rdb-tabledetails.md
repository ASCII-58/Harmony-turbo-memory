---
title: Rdb_TableDetails-结构体-C API-ArkData（方舟数据管理）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-rdb-rdb-tabledetails
generated: '2025-10-18 02:38:42'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

描述数据库表执行端云同步任务上传和下载的统计信息。

**起始版本：** 11

**相关模块：** [RDB](capi-rdb.md)

**所在头文件：** [relational_store.h](capi-relational-store-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const char\* table | 数据库表名。 |
| [Rdb_Statistic](capi-rdb-rdb-statistic.md) upload | 表示数据库表中端云同步上传过程的统计信息。 |
| [Rdb_Statistic](capi-rdb-rdb-statistic.md) download | 表示数据库表中端云同步下载过程的统计信息。 |
