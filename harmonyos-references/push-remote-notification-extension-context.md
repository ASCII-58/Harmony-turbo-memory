---
title: RemoteNotificationExtensionContext（通知扩展Context）-ArkTS API-Push Kit（推送服务）-应用服务
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-remote-notification-extension-context
generated: '2025-10-18 18:56:32'
---

RemoteNotificationExtensionContext是[RemoteNotificationExtensionAbility](push-remote-notification-extension-ability.md)的上下文环境，继承自[ExtensionContext](js-apis-inner-application-extensioncontext.md)。

**模型约束：**属性仅可在Stage模型下使用。

**系统能力：**SystemCapability.Push.PushService

**起始版本：**4.1.0(11)

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { RemoteNotificationExtensionContext }
from '@kit.PushKit';
```

## RemoteNotificationExtensionContext

支持设备PhonePC/2in1TabletTVWearable

**模型约束：**属性仅可在Stage模型下使用。

**系统能力：**SystemCapability.Push.PushService

**设备行为差异**：对于5.1.0(18)以前版本，该属性在Phone、Tablet、PC/2in1中可正常使用，在其他设备类型中无效果。对于5.1.0(18)及之后版本，该属性在Phone、Tablet、PC/2in1、Wearable中可正常使用，在其他设备类型中无效果。

**起始版本：**4.1.0(11)

本类继承自[ExtensionContext](js-apis-inner-application-extensioncontext.md)，未新增内容。
