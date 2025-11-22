---
title: WorkSchedulerExtensionContext-application-ArkTS API-Background Tasks Kit（后台任务开发服务）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/is-inner-application-workschedulerextensioncontext
generated: '2025-10-18 10:36:28'
---

WorkSchedulerExtensionContext是WorkSchedulerExtensionAbility的上下文环境，继承自[ExtensionContext](js-apis-inner-application-extensioncontext.md)。

WorkSchedulerExtensionContext可直接作为WorkSchedulerExtension的上下文环境，提供允许访问特定于WorkSchedulerExtensionAbility的资源的能力。

说明

本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在Stage模型下使用。

## 使用说明

支持设备PhonePC/2in1TabletTVWearable

通过WorkSchedulerExtensionAbility子类实例来获取。

收起

自动换行

深色代码主题

复制

```typescript
1. import { WorkSchedulerExtensionAbility, workScheduler } from '@kit.BackgroundTasksKit';

3. class MyWorkSchedulerExtensionAbility extends WorkSchedulerExtensionAbility {
4. onWorkStart(workInfo: workScheduler.WorkInfo) {
5. let WorkSchedulerExtensionContext = this.context; // 获取WorkSchedulerExtensionContext
6. }
7. }
```

## WorkSchedulerExtensionContext

支持设备PhonePC/2in1TabletTVWearable

WorkSchedulerExtensionContext是WorkSchedulerExtensionAbility的上下文环境。

**系统能力：** SystemCapability.ResourceSchedule.WorkScheduler

**模型约束：** 本模块接口仅可在Stage模型下使用。
