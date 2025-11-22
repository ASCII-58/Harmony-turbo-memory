---
title: oh_fileio.h-头文件-C API-Core File Kit（文件基础服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-fileio-h
generated: '2025-10-18 10:42:09'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

fileio模块接口定义，使用fileio提供的native接口，进行文件基础操作。

**引用文件：** <filemanagement/fileio/oh_fileio.h>

**库：** libohfileio.so

**系统能力：** SystemCapability.FileManagement.File.FileIO

**起始版本：** 12

**相关模块：** [FileIO](capi-fileio.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [FileIO_FileLocation](capi-oh-fileio-h.md#fileio_filelocation) | FileIO_FileLocation | 文件存储位置枚举值。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [FileManagement_ErrCode OH_FileIO_GetFileLocation(char \*uri, int uriLength, FileIO_FileLocation \*location)](capi-oh-fileio-h.md#oh_fileio_getfilelocation) | 获取文件存储位置。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### FileIO_FileLocation

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum FileIO_FileLocation
```

**描述**

文件存储位置枚举值。

**起始版本：** 12

| 枚举项 | 描述 |
| --- | --- |
| LOCAL = 1 | 文件存储于本地。 |
| CLOUD = 2 | 文件存储于云侧。 |
| LOCAL_AND_CLOUD = 3 | 文件存储于本地及云侧。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_FileIO_GetFileLocation()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. FileManagement_ErrCode OH_FileIO_GetFileLocation(char *uri, int uriLength, FileIO_FileLocation *location)
```

**描述**

获取文件存储位置。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| char \*uri | 指向入参uri的指针。 |
| int uriLength | 入参uri字符串的长度。 |
| [FileIO_FileLocation](capi-oh-fileio-h.md#fileio_filelocation) \*location | 输出文件存储位置的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [FileManagement_ErrCode](capi-error-code-h.md#filemanagement_errcode) | 返回FileManageMent模块错误码[FileManagement_ErrCode](capi-error-code-h.md#filemanagement_errcode)。 |
