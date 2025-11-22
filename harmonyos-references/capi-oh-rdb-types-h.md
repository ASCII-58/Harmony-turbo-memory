---
title: oh_rdb_types.h-头文件-C API-ArkData（方舟数据管理）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-rdb-types-h
generated: '2025-10-18 02:25:34'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

提供与数据值相关的类型定义。

**引用文件：** <database/rdb/oh_rdb_types.h>

**库：** libnative_rdb_ndk.z.so

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 18

**相关模块：** [RDB](capi-rdb.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [Rdb_ConflictResolution](capi-oh-rdb-types-h.md#rdb_conflictresolution) | Rdb_ConflictResolution | 表示冲突解决策略的枚举。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### Rdb_ConflictResolution

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Rdb_ConflictResolution
```

**描述**

表示冲突解决策略的枚举。

**起始版本：** 18

| 枚举项 | 描述 |
| --- | --- |
| RDB_CONFLICT_NONE = 1 | 发生冲突时不执行任何操作。 |
| RDB_CONFLICT_ROLLBACK | 发生冲突时抛错误码，同时回滚本次事务。 |
| RDB_CONFLICT_ABORT | 发生冲突时抛错误码，同时回滚本次修改。 |
| RDB_CONFLICT_FAIL | 发生冲突时抛错误码，不回滚冲突前的修改同时终止本次修改。 |
| RDB_CONFLICT_IGNORE | 发生冲突时忽略冲突的数据，继续执行后续修改。 |
| RDB_CONFLICT_REPLACE | 发生冲突时，尝试删除后插入，如果还是冲突则等同于RDB_CONFLICT_ABORT。 |
