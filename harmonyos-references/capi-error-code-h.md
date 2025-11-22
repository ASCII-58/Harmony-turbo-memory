---
title: error_code.h-头文件-C API-Core File Kit（文件基础服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-error-code-h
generated: '2025-10-18 10:42:02'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

提供文件管理模块的错误码定义。

**引用文件：** <filemanagement/fileio/error_code.h>

**库：** NA

**系统能力：** SystemCapability.FileManagement.File.FileIO

**起始版本：** 12

**相关模块：** [FileIO](capi-fileio.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [FileManagement_ErrCode](capi-error-code-h.md#filemanagement_errcode) | FileManagement_ErrCode | 文件管理模块错误码。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### FileManagement_ErrCode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum FileManagement_ErrCode
```

**描述**

文件管理模块错误码。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| ERR_OK = 0 | 接口调用成功。 |
| ERR_PERMISSION_ERROR = 201 | 接口权限校验失败。 |
| ERR_INVALID_PARAMETER = 401 | 无效入参。 |
| ERR_DEVICE_NOT_SUPPORTED = 801 | 当前设备不支持此接口。 |
| ERR_EPERM = 13900001 | 操作不被允许。 |
| ERR_ENOENT = 13900002 | 不存在此文件或文件夹。 |
| ERR_ENOMEM = 13900011 | 内存溢出。 |
| ERR_UNKNOWN = 13900042 | 内部未知错误。 |
