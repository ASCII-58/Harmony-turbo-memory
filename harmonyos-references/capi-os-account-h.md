---
title: os_account.h-头文件-C API-Basic Services Kit（基础服务）-基础功能-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-os-account-h
generated: '2025-10-18 12:02:31'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

声明访问和管理系统帐号信息的API。

**库：** libos_account_ndk.so

**引用文件：** <BasicServicesKit/os_account.h>

**系统能力：** SystemCapability.Account.OsAccount

**起始版本：** 12

**相关模块：** [OsAccount](capi-osaccount.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OsAccount_ErrCode OH_OsAccount_GetName(char \*buffer, size_t buffer_size)](capi-os-account-h.md#oh_osaccount_getname) | 获取调用方进程所属的系统帐号的名称。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_OsAccount_GetName()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. OsAccount_ErrCode OH_OsAccount_GetName(char *buffer, size_t buffer_size)
```

**描述**

获取调用方进程所属的系统帐号的名称。

**系统能力：** SystemCapability.Account.OsAccount

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| char \*buffer | 名称字符数组，其应具有能够存放名称（最大长度为LOGIN_NAME_MAX）和结束字符（'\0'）的空间。 |
| size_t buffer_size | 名称字符数组的大小。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [OsAccount_ErrCode](capi-os-account-common-h.md#osaccount_errcode) | OS_ACCOUNT_ERR_OK：表示成功。  OS_ACCOUNT_ERR_INTERNAL_ERROR：表示内部错误。  OS_ACCOUNT_ERR_INVALID_PARAMETER：表示buffer为NULL指针，或名称（不包括结束字符'\0'）的长度大于等于buffer_size。 |
