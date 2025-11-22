---
title: ability_access_control.h-头文件-C API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-ability-access-control-h
generated: '2025-10-18 01:35:13'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

声明管理进程访问控制的接口。

**库：** ability_access_control.so

**引用文件：** <accesstoken/ability_access_control.h>

**系统能力：** SystemCapability.Security.AccessToken

**起始版本：** 12

**相关模块：** [AbilityAccessControl](capi-abilityaccesscontrol.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [bool OH_AT_CheckSelfPermission(const char \*permission)](capi-ability-access-control-h.md#oh_at_checkselfpermission) | 校验应用是否被授予指定的权限。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_AT_CheckSelfPermission()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool OH_AT_CheckSelfPermission(const char *permission)
```

**描述**

校验应用是否被授予指定的权限。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| const char \*permission | 需要校验的权限名称，合法的权限名取值可在应用权限列表中查询。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| bool | true：应用已经被授予该权限。  false：应用未被授予该权限。 |
