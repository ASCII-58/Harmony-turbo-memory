---
title: oh_preferences_err_code.h-头文件-C API-ArkData（方舟数据管理）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-preferences-err-code-h
generated: '2025-10-18 02:19:33'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

声明首选项模块统一使用的错误码信息。

**引用文件：** <database/preferences/oh_preferences_err_code.h>

**库：** libohpreferences.so

**系统能力：** SystemCapability.DistributedDataManager.Preferences.Core

**起始版本：** 13

**相关模块：** [Preferences](capi-preferences.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_Preferences_ErrCode](capi-oh-preferences-err-code-h.md#oh_preferences_errcode) | OH_Preferences_ErrCode | 错误码信息。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### OH_Preferences_ErrCode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum OH_Preferences_ErrCode
```

**描述**

错误码信息。

**起始版本：** 13

| 枚举项 | 描述 |
| --- | --- |
| PREFERENCES_OK = 0 | 操作执行成功。 |
| PREFERENCES_ERROR_INVALID_PARAM = 401 | 参数不合法。 |
| PREFERENCES_ERROR_NOT_SUPPORTED = 801 | 系统能力不支持。 |
| PREFERENCES_ERROR_BASE = 15500000 | 基准错误码。 |
| PREFERENCES_ERROR_DELETE_FILE = 15500010 | 删除文件失败。 |
| PREFERENCES_ERROR_STORAGE = 15500011 | 存储异常。 |
| PREFERENCES_ERROR_MALLOC = 15500012 | 申请内存失败。 |
| PREFERENCES_ERROR_KEY_NOT_FOUND = 15500013 | Key不存在。 |
| PREFERENCES_ERROR_GET_DATAOBSMGRCLIENT = 15500019 | 获取数据变更订阅服务失败。 |
