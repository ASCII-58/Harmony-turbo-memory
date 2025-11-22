---
title: notification.h-头文件-C API-Notification Kit（用户通知服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-notification-h
generated: '2025-10-18 18:34:00'
---

## 概述

支持设备PhonePC/2in1TabletWearable

定义通知服务API接口。

**引用文件：** <NotificationKit/notification.h>

**库：** libohnotification.so

**系统能力：** SystemCapability.Notification.Notification

**起始版本：** 13

**相关模块：** [NOTIFICATION](capi-notification.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 函数

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| [bool OH_Notification_IsNotificationEnabled(void)](capi-notification-h.md#oh_notification_isnotificationenabled) | 查询当前应用通知使能状态。 |

## 函数说明

支持设备PhonePC/2in1TabletWearable

### OH_Notification_IsNotificationEnabled()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool OH_Notification_IsNotificationEnabled(void)
```

**描述**

查询当前应用通知使能状态。

**起始版本：** 13

**返回：**

| 类型 | 说明 |
| --- | --- |
| bool | true - 表示当前应用已使能通知。  false - 表示当前应用未使能通知。 |
