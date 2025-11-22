---
title: NotificationActionButton-notification-ArkTS API-Notification Kit（用户通知服务）-应用服务
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/s-apis-inner-notification-notificationactionbutton
generated: '2025-10-18 18:25:53'
---

描述通知中显示的操作按钮。

说明

本模块首批接口从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## NotificationActionButton

支持设备PhonePC/2in1TabletWearable

**系统能力：** SystemCapability.Notification.Notification

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| title | string | 否 | 否 | 按钮标题。字符串长度不超过200字节，超出部分会被截断；也不可为空字符串。 |
| wantAgent | [WantAgent](js-apis-app-ability-wantagent.md) | 否 | 否 | 点击按钮时触发的WantAgent。 |
| extras | { [key: string]: any } | 否 | 是 | 按钮扩展信息。预留能力，暂未支持。 |
| userInput8+ | [NotificationUserInput](js-apis-inner-notification-notificationuserinput.md) | 否 | 是 | 用户输入对象实例。表示用户输入时的标识。 |
