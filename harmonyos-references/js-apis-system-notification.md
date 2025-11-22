---
title: '@system.notification (通知消息)-已停止维护的接口-ArkTS API-Notification Kit（用户通知服务）-应用服务
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-system-notification
generated: '2025-10-18 18:31:18'
---

说明

- 从API Version 7 开始，该接口不再维护，推荐使用新接口[@ohos.notification](js-apis-notification.md)。
- 本模块首批接口从API version 3开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import notification from '@system.notification';
```

## ActionResult

支持设备PhonePC/2in1TabletWearable

**系统能力**：SystemCapability.Notification.Notification

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bundleName | string | 是 | 单击通知后要重定向到的应用程序的Bundle名。 |
| abilityName | string | 是 | 单击通知后要重定向到的应用程序的Ability名称。 |
| uri | string | 否 | 要重定向到的页面的uri。 |

## ShowNotificationOptions

支持设备PhonePC/2in1TabletWearable

**系统能力**：SystemCapability.Notification.Notification

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| contentTitle | string | 否 | 通知标题。 |
| contentText | string | 否 | 通知内容。 |
| clickAction(deprecated) | [ActionResult](js-apis-system-notification.md#actionresult) | 否 | 通知被点击后触发的行为。  从API version 7开始不再维护。 |

## notification.show

支持设备PhonePC/2in1TabletWearable

show(options?: ShowNotificationOptions): void

显示通知。

**系统能力：** SystemCapability.Notification.Notification

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | ShowNotificationOptions | 否 | 通知标题。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let notificationObj: notification = {
2. show() {
3. notification.show({
4. contentTitle: 'title info',
5. contentText: 'text',
6. clickAction: {
7. bundleName: 'com.example.testapp',
8. abilityName: 'notificationDemo',
9. uri: '/path/to/notification'
10. }
11. });
12. }
13. }
```
