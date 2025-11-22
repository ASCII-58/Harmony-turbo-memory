---
title: oh_environment.h-头文件-C API-Core File Kit（文件基础服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-environment-h
generated: '2025-10-18 10:42:01'
---

## 概述

支持设备PC/2in1TV

environment模块接口定义，使用environment提供的native接口，获取公共文件根目录的沙箱路径。

**引用文件：** <filemanagement/environment/oh_environment.h>

**库：** libohenvironment.so

**系统能力：** SystemCapability.FileManagement.File.Environment.FolderObtain

**起始版本：** 12

**相关模块：** [Environment](capi-environment.md)

## 汇总

支持设备PC/2in1TV

### 函数

支持设备PC/2in1TV

| 名称 | 描述 |
| --- | --- |
| [FileManagement_ErrCode OH_Environment_GetUserDownloadDir(char \*\*result)](capi-oh-environment-h.md#oh_environment_getuserdownloaddir) | 获取Download根目录沙箱路径。 |
| [FileManagement_ErrCode OH_Environment_GetUserDesktopDir(char \*\*result)](capi-oh-environment-h.md#oh_environment_getuserdesktopdir) | 获取Desktop根目录沙箱路径。 |
| [FileManagement_ErrCode OH_Environment_GetUserDocumentDir(char \*\*result)](capi-oh-environment-h.md#oh_environment_getuserdocumentdir) | 获取Document根目录沙箱路径。 |

## 函数说明

支持设备PC/2in1TV

### OH_Environment_GetUserDownloadDir()

支持设备PC/2in1TV

收起

自动换行

深色代码主题

复制

```java
1. FileManagement_ErrCode OH_Environment_GetUserDownloadDir(char **result)
```

**描述**

获取Download根目录沙箱路径。

**需要权限：** ohos.permission.READ_WRITE_DOWNLOAD_DIRECTORY。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| char \*\*result | Download根目录路径指针。请引用头文件malloc.h并使用free()进行资源释放。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [FileManagement_ErrCode](capi-error-code-h.md#filemanagement_errcode) | 返回FileManagement模块错误码[FileManagement_ErrCode](capi-error-code-h.md#filemanagement_errcode)。 |

### OH_Environment_GetUserDesktopDir()

支持设备PC/2in1TV

收起

自动换行

深色代码主题

复制

```java
1. FileManagement_ErrCode OH_Environment_GetUserDesktopDir(char **result)
```

**描述**

获取Desktop根目录沙箱路径。

**需要权限：** ohos.permission.READ_WRITE_DESKTOP_DIRECTORY。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| char \*\*result | Desktop根目录路径指针。请引用头文件malloc.h并使用free()进行资源释放。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [FileManagement_ErrCode](capi-error-code-h.md#filemanagement_errcode) | 返回FileManagement模块错误码[FileManagement_ErrCode](capi-error-code-h.md#filemanagement_errcode)。 |

### OH_Environment_GetUserDocumentDir()

支持设备PC/2in1TV

收起

自动换行

深色代码主题

复制

```java
1. FileManagement_ErrCode OH_Environment_GetUserDocumentDir(char **result)
```

**描述**

获取Document根目录沙箱路径。

**需要权限：** ohos.permission.READ_WRITE_DOCUMENTS_DIRECTORY

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| char \*\*result | Document根目录路径指针。请引用头文件malloc.h并使用free()进行资源释放。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [FileManagement_ErrCode](capi-error-code-h.md#filemanagement_errcode) | 返回FileManagement模块错误码[FileManagement_ErrCode](capi-error-code-h.md#filemanagement_errcode)。 |
