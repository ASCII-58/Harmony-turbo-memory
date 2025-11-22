---
title: raw_dir.h-头文件-C API-Localization Kit（本地化开发服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-raw-dir-h
generated: '2025-10-18 10:55:36'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

提供rawfile目录相关功能。功能包括遍历和关闭rawfile目录。

**引用文件：** <rawfile/raw_dir.h>

**库：** librawfile.z.so

**系统能力：** SystemCapability.Global.ResourceManager

**起始版本：** 8

**相关模块：** [rawfile](capi-rawfile.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [RawDir](capi-rawfile-rawdir.md) | RawDir | 提供对rawfile目录的访问。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [const char \*OH_ResourceManager_GetRawFileName(RawDir \*rawDir, int index)](capi-raw-dir-h.md#oh_resourcemanager_getrawfilename) | 通过索引获取rawfile文件名称。可以使用此方法遍历rawfile目录。 |
| [int OH_ResourceManager_GetRawFileCount(RawDir \*rawDir)](capi-raw-dir-h.md#oh_resourcemanager_getrawfilecount) | 获取[RawDir](capi-rawfile-rawdir.md)中的rawfile数量。通过此方法可以获取[OH_ResourceManager_GetRawFileName](capi-raw-dir-h.md#oh_resourcemanager_getrawfilename)中可用的索引。 |
| [void OH_ResourceManager_CloseRawDir(RawDir \*rawDir)](capi-raw-dir-h.md#oh_resourcemanager_closerawdir) | 关闭已打开的[RawDir](capi-rawfile-rawdir.md)并释放所有相关联资源。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_ResourceManager_GetRawFileName()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char *OH_ResourceManager_GetRawFileName(RawDir *rawDir, int index)
```

**描述**

通过索引获取rawfile文件名称。可以使用此方法遍历rawfile目录。

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [RawDir](capi-rawfile-rawdir.md) \*rawDir | 表示指向[RawDir](capi-rawfile-rawdir.md)的指针。 |
| int index | 表示文件在[RawDir](capi-rawfile-rawdir.md)中的索引位置。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| const char \* | 通过索引返回文件名称，此返回值可以作为[OH_ResourceManager_OpenRawFile](capi-raw-file-manager-h.md#oh_resourcemanager_openrawfile)的输入参数。  如果遍历完所有文件仍未找到，则返回NULL。 |

**参考：**

[OH_ResourceManager_OpenRawFile](capi-raw-file-manager-h.md#oh_resourcemanager_openrawfile)

### OH_ResourceManager_GetRawFileCount()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. int OH_ResourceManager_GetRawFileCount(RawDir *rawDir)
```

**描述**

获取[RawDir](capi-rawfile-rawdir.md)中的rawfile数量。通过此方法可以获取[OH_ResourceManager_GetRawFileName](capi-raw-dir-h.md#oh_resourcemanager_getrawfilename)中可用的索引。

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [RawDir](capi-rawfile-rawdir.md) \*rawDir | 表示指向[RawDir](capi-rawfile-rawdir.md)的指针。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| int | 返回rawDir下的文件个数。如果rawDir为空时返回0。 |

**参考：**

[OH_ResourceManager_GetRawFileName](capi-raw-dir-h.md#oh_resourcemanager_getrawfilename)

### OH_ResourceManager_CloseRawDir()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. void OH_ResourceManager_CloseRawDir(RawDir *rawDir)
```

**描述**

关闭已打开的[RawDir](capi-rawfile-rawdir.md)并释放所有相关联资源。

**起始版本：** 8

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [RawDir](capi-rawfile-rawdir.md) \*rawDir | 表示指向[RawDir](capi-rawfile-rawdir.md)的指针。 |

**参考：**

[OH_ResourceManager_OpenRawDir](capi-raw-file-manager-h.md#oh_resourcemanager_openrawdir)
