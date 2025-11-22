---
title: NotificationFlags-notification-ArkTS API-Notification Kit（用户通知服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-notification-notificationflags
generated: '2025-10-18 18:27:31'
---

描述通知标志的实例。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

**系统能力**：SystemCapability.Notification.Notification

## 属性

支持设备PhonePC/2in1TabletWearable

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| soundEnabled | [NotificationFlagStatus](js-apis-inner-notification-notificationflags.md#notificationflagstatus11) | 是 | 是 | 是否启用声音提示。 |
| vibrationEnabled | [NotificationFlagStatus](js-apis-inner-notification-notificationflags.md#notificationflagstatus11) | 是 | 是 | 是否启用振动提醒功能。 |

## NotificationFlagStatus11+

支持设备PhonePC/2in1TabletWearable

描述通知标志状态。

**系统能力**：SystemCapability.Notification.Notification

| 名称 | 值 | 说明 |
| --- | --- | --- |
| TYPE_NONE | 0 | 默认标志，效果等同于打开。 |
| TYPE_OPEN | 1 | 通知标志打开。 |
| TYPE_CLOSE | 2 | 通知标志关闭。 |
