---
title: FileShare_PolicyInfo-结构体-C API-Core File Kit（文件基础服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-fileshare-fileshare-policyinfo
generated: '2025-10-18 10:42:44'
---

## 概述

支持设备PhonePC/2in1TabletTV

需要授予或使能权限URI的策略信息。

**起始版本：** 12

**相关模块：** [fileShare](capi-fileshare.md)

**所在头文件：** [oh_file_share.h](capi-oh-file-share-h.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| char \*uri | 需要授予或使能权限的URI。 |
| unsigned int length | URI的字节长度。 |
| unsigned int operationMode | 授予或使能权限的URI访问模式。  示例：FileShare_OperationMode.READ_MODE 、 FileShare_OperationMode.WRITE_MODE  或者 FileShare_OperationMode.READ_MODE|FileShare_OperationMode.WRITE_MODE。 |
