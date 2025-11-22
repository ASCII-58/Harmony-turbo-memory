---
title: '@ohos.WorkSchedulerExtensionAbility (延迟任务调度回调)-ArkTS API-Background Tasks
  Kit（后台任务开发服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-workschedulerextensionability
generated: '2025-10-18 10:35:55'
---

本模块提供延迟任务回调能力。开发者可重写模块接口，在延迟任务触发时，系统可通过本模块接口回调应用，在回调里处理任务逻辑。

说明

- 本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本模块接口仅可在Stage模型下使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { WorkSchedulerExtensionAbility }
from '@kit.BackgroundTasksKit';
```

## WorkSchedulerExtensionContext10+

支持设备PhonePC/2in1TabletTVWearable

type WorkSchedulerExtensionContext = _WorkSchedulerExtensionContext

**系统能力：** SystemCapability.ResourceSchedule.WorkScheduler

| 类型 | 说明 |
| --- | --- |
| [_WorkSchedulerExtensionContext](is-inner-application-workschedulerextensioncontext.md) | WorkSchedulerExtension的上下文环境。 |

## WorkSchedulerExtensionAbility

支持设备PhonePC/2in1TabletTVWearable

### 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ResourceSchedule.WorkScheduler

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| context10+ | [WorkSchedulerExtensionContext](is-inner-application-workschedulerextensioncontext.md) | 否 | 否 | WorkSchedulerExtension的上下文环境，继承自ExtensionContext。 |

### onWorkStart

支持设备PhonePC/2in1TabletTVWearable

onWorkStart(work: workScheduler.WorkInfo): void

开始延迟任务调度回调。

**系统能力：** SystemCapability.ResourceSchedule.WorkScheduler

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| work | [workScheduler.WorkInfo](js-apis-resourceschedule-workscheduler.md#workinfo) | 是 | 要添加到执行队列的任务。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { workScheduler } from '@kit.BackgroundTasksKit';
2. import { WorkSchedulerExtensionAbility } from '@kit.BackgroundTasksKit';

4. export default class MyWorkSchedulerExtensionAbility extends WorkSchedulerExtensionAbility {
5. onWorkStart(workInfo: workScheduler.WorkInfo) {
6. console.info(`MyWorkSchedulerExtensionAbility onWorkStart, workId: ${workInfo.workId},
7. bundleName: ${workInfo.bundleName}, abilityName: ${workInfo.abilityName}.`);
8. }
9. }
```

### onWorkStop

支持设备PhonePC/2in1TabletTVWearable

onWorkStop(work: workScheduler.WorkInfo): void

结束延迟任务调度回调。当延迟任务2分钟超时或应用调用[stopWork](js-apis-resourceschedule-workscheduler.md#workschedulerstopwork)接口取消任务时，触发该回调。

**系统能力：** SystemCapability.ResourceSchedule.WorkScheduler

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| work | [workScheduler.WorkInfo](js-apis-resourceschedule-workscheduler.md#workinfo) | 是 | 执行队列中要结束回调的任务。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { workScheduler } from '@kit.BackgroundTasksKit';
2. import { WorkSchedulerExtensionAbility } from '@kit.BackgroundTasksKit';

4. export default class MyWorkSchedulerExtensionAbility extends WorkSchedulerExtensionAbility {
5. onWorkStop(workInfo: workScheduler.WorkInfo) {
6. console.info(`MyWorkSchedulerExtensionAbility onWorkStop, workId: ${workInfo.workId},
7. bundleName: ${workInfo.bundleName}, abilityName: ${workInfo.abilityName}.`);
8. }
9. }
```
