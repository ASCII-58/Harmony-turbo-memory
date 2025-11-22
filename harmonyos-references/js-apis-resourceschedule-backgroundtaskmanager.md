---
title: '@ohos.resourceschedule.backgroundTaskManager (后台任务管理)-ArkTS API-Background
  Tasks Kit（后台任务开发服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-resourceschedule-backgroundtaskmanager
generated: '2025-10-18 10:35:55'
---

本模块提供申请后台任务的接口。当应用退至后台时，开发者可以通过本模块接口为应用申请短时、长时任务，避免应用进程被终止或挂起。开发指导请参考[长时任务开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/continuous-task)、[短时任务开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/transient-task)。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { backgroundTaskManager }
from '@kit.BackgroundTasksKit';
```

## backgroundTaskManager.requestSuspendDelay

支持设备PhonePC/2in1TabletTVWearable

requestSuspendDelay(reason: string, callback: Callback<void>): DelaySuspendInfo

申请短时任务。

说明

短时任务的申请和使用过程中的约束与限制请参考[指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/transient-task#约束与限制)。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| reason | string | 是 | 申请短时任务的原因。 |
| callback | Callback<void> | 是 | 短时任务即将超时的回调函数，一般在超时前6秒，通过此回调通知应用。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| [DelaySuspendInfo](js-apis-resourceschedule-backgroundtaskmanager.md#delaysuspendinfo) | 返回短时任务信息。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9900001 | Caller information verification failed for a transient task. |
| 9900002 | Transient task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';

4. let myReason = 'test requestSuspendDelay';
5. try {
6. let delayInfo = backgroundTaskManager.requestSuspendDelay(myReason, () => {
7. // 回调函数。应用申请的短时任务即将超时，通过此函数回调应用，执行一些清理和标注工作，并取消短时任务
8. // 此处回调与应用的业务功能不耦合，短时任务申请成功后，正常执行应用本身的业务
9. console.info("Request suspension delay will time out.");
10. })
11. let id = delayInfo.requestId;
12. let time = delayInfo.actualDelayTime;
13. console.info("The requestId is: " + id);
14. console.info("The actualDelayTime is: " + time);
15. } catch (error) {
16. console.error(`requestSuspendDelay failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
17. }
```

## backgroundTaskManager.getRemainingDelayTime

支持设备PhonePC/2in1TabletTVWearable

getRemainingDelayTime(requestId: number, callback: AsyncCallback<number>): void

获取本次短时任务的剩余时间，使用callback异步回调。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| requestId | number | 是 | 短时任务的请求ID。通过申请短时任务[requestSuspendDelay](js-apis-resourceschedule-backgroundtaskmanager.md#backgroundtaskmanagerrequestsuspenddelay)接口获取。 |
| callback | AsyncCallback<number> | 是 | 回调函数，返回本次短时任务的剩余时间，单位：ms。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter verification failed. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9900001 | Caller information verification failed for a transient task. |
| 9900002 | Transient task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';

4. let id = 1;
5. backgroundTaskManager.getRemainingDelayTime(id, (error: BusinessError, res: number) => {
6. if(error) {
7. console.error(`callback => Operation getRemainingDelayTime failed. code is ${error.code} message is ${error.message}`);
8. } else {
9. console.info('callback => Operation getRemainingDelayTime succeeded. Data: ' + JSON.stringify(res));
10. }
11. })
```

## backgroundTaskManager.getRemainingDelayTime

支持设备PhonePC/2in1TabletTVWearable

getRemainingDelayTime(requestId: number): Promise<number>

获取本次短时任务的剩余时间，使用promise异步回调。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| requestId | number | 是 | 短时任务的请求ID。通过申请短时任务[requestSuspendDelay](js-apis-resourceschedule-backgroundtaskmanager.md#backgroundtaskmanagerrequestsuspenddelay)接口获取。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象，返回本次短时任务的剩余时间，单位：ms。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter verification failed. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9900001 | Caller information verification failed for a transient task. |
| 9900002 | Transient task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';

4. let id = 1;
5. backgroundTaskManager.getRemainingDelayTime(id).then((res: number) => {
6. console.info('promise => Operation getRemainingDelayTime succeeded. Data: ' + JSON.stringify(res));
7. }).catch((error: BusinessError) => {
8. console.error(`promise => Operation getRemainingDelayTime failed. code is ${error.code} message is ${error.message}`);
9. })
```

## backgroundTaskManager.cancelSuspendDelay

支持设备PhonePC/2in1TabletTVWearable

cancelSuspendDelay(requestId: number): void

取消短时任务。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| requestId | number | 是 | 短时任务的请求ID。通过申请短时任务[requestSuspendDelay](js-apis-resourceschedule-backgroundtaskmanager.md#backgroundtaskmanagerrequestsuspenddelay)接口获取。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter verification failed. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9900001 | Caller information verification failed for a transient task. |
| 9900002 | Transient task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';

4. let id = 1;
5. try {
6. backgroundTaskManager.cancelSuspendDelay(id);
7. } catch (error) {
8. console.error(`cancelSuspendDelay failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
9. }
```

## backgroundTaskManager.getTransientTaskInfo20+

支持设备PhonePC/2in1TabletTVWearable

getTransientTaskInfo(): Promise<TransientTaskInfo>

获取所有短时任务信息，如当日剩余总配额等，使用Promise异步回调。

**系统能力**: SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[TransientTaskInfo](js-apis-resourceschedule-backgroundtaskmanager.md#transienttaskinfo20)> | Promise对象，返回所有短时任务信息。 |

**错误码**：

以下错误码的详细介绍请参见[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 9900001 | Caller information verification failed for a transient task. |
| 9900003 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9900004 | System service operation failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. backgroundTaskManager.getTransientTaskInfo().then((res: backgroundTaskManager.TransientTaskInfo) => {
6. console.info(`Operation getTransientTaskInfo succeeded. data: ` + JSON.stringify(res));
7. }).catch((error : BusinessError) => {
8. console.error(`Operation getTransientTaskInfo failed. code is ${error.code} message is ${error.message}`);
9. });
10. } catch (error) {
11. console.error(`Operation getTransientTaskInfo failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
12. }
```

## backgroundTaskManager.startBackgroundRunning

支持设备PhonePC/2in1TabletTVWearable

startBackgroundRunning(context: Context, bgMode: BackgroundMode, wantAgent: WantAgent, callback: AsyncCallback<void>): void

申请长时任务，支持申请一种类型，使用callback异步回调。长时任务申请成功后，会有通知栏消息，没有提示音。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | Context | 是 | 应用运行的上下文。  FA模型的应用Context定义见[Context](js-apis-inner-app-context.md)。  Stage模型的应用Context定义见[Context](js-apis-inner-application-context.md)。 |
| bgMode | [BackgroundMode](js-apis-resourceschedule-backgroundtaskmanager.md#backgroundmode) | 是 | 长时任务类型。 |
| wantAgent | [WantAgent](js-apis-app-ability-wantagent.md) | 是 | 通知参数，用于指定点击长时任务通知后跳转的界面。 |
| callback | AsyncCallback<void> | 是 | 回调函数，申请长时任务成功时，err为undefined，否则为错误对象。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 202 | Not System App. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter verification failed. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9800005 | Continuous task verification failed. |
| 9800006 | Notification verification failed for a continuous task. |
| 9800007 | Continuous task storage failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
4. import { wantAgent, WantAgent } from '@kit.AbilityKit';
5. // 在元服务中，请删除WantAgent导入

7. function callback(error: BusinessError, data: void) {
8. if (error) {
9. console.error(`Operation startBackgroundRunning failed. code is ${error.code} message is ${error.message}`);
10. } else {
11. console.info("Operation startBackgroundRunning succeeded");
12. }
13. }

15. export default class EntryAbility extends UIAbility {
16. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
17. let wantAgentInfo: wantAgent.WantAgentInfo = {
18. // 点击通知后，将要执行的动作列表
19. wants: [
20. {
21. bundleName: "com.example.myapplication",
22. abilityName: "EntryAbility"
23. }
24. ],
25. // 点击通知后，动作类型
26. actionType: wantAgent.OperationType.START_ABILITY,
27. // 使用者自定义的一个私有值
28. requestCode: 0,
29. // 点击通知后，动作执行属性
30. wantAgentFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
31. };

33. try {
34. // 通过wantAgent模块下getWantAgent方法获取WantAgent对象
35. // 在元服务中，请使用wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: object) => {替换下面一行代码
36. wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: WantAgent) => {
37. try {
38. backgroundTaskManager.startBackgroundRunning(this.context,
39. backgroundTaskManager.BackgroundMode.AUDIO_PLAYBACK, wantAgentObj, callback)
40. } catch (error) {
41. console.error(`Operation startBackgroundRunning failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
42. }
43. });
44. } catch (error) {
45. console.error(`Operation getWantAgent failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
46. }
47. }
48. };
```

## backgroundTaskManager.startBackgroundRunning

支持设备PhonePC/2in1TabletTVWearable

startBackgroundRunning(context: Context, bgMode: BackgroundMode, wantAgent: WantAgent): Promise<void>

申请长时任务，支持申请一种类型，使用promise异步回调。长时任务申请成功后，会有通知栏消息，没有提示音。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | Context | 是 | 应用运行的上下文。  FA模型的应用Context定义见[Context](js-apis-inner-app-context.md)。  Stage模型的应用Context定义见[Context](js-apis-inner-application-context.md)。 |
| bgMode | [BackgroundMode](js-apis-resourceschedule-backgroundtaskmanager.md#backgroundmode) | 是 | 长时任务类型。 |
| wantAgent | [WantAgent](js-apis-app-ability-wantagent.md) | 是 | 通知参数，用于指定点击长时任务通知后跳转的界面。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 202 | Not System App. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter verification failed. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9800005 | Continuous task verification failed. |
| 9800006 | Notification verification failed for a continuous task. |
| 9800007 | Continuous task storage failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
4. import { wantAgent, WantAgent } from '@kit.AbilityKit';
5. // 在元服务中，请删除WantAgent导入

7. export default class EntryAbility extends UIAbility {
8. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
9. let wantAgentInfo: wantAgent.WantAgentInfo = {
10. // 点击通知后，将要执行的动作列表
11. wants: [
12. {
13. bundleName: "com.example.myapplication",
14. abilityName: "EntryAbility"
15. }
16. ],
17. // 点击通知后，动作类型
18. actionType: wantAgent.OperationType.START_ABILITY,
19. // 使用者自定义的一个私有值
20. requestCode: 0,
21. // 点击通知后，动作执行属性
22. wantAgentFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
23. };

25. try {
26. // 通过wantAgent模块下getWantAgent方法获取WantAgent对象
27. // 在元服务中，请使用wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: object) => {替换下面一行代码
28. wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: WantAgent) => {
29. try {
30. backgroundTaskManager.startBackgroundRunning(this.context,
31. backgroundTaskManager.BackgroundMode.AUDIO_PLAYBACK, wantAgentObj).then(() => {
32. console.info("Operation startBackgroundRunning succeeded");
33. }).catch((error: BusinessError) => {
34. console.error(`Operation startBackgroundRunning failed. code is ${error.code} message is ${error.message}`);
35. });
36. } catch (error) {
37. console.error(`Operation startBackgroundRunning failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
38. }
39. });
40. } catch (error) {
41. console.error(`Operation getWantAgent failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
42. }
43. }
44. };
```

## backgroundTaskManager.stopBackgroundRunning

支持设备PhonePC/2in1TabletTVWearable

stopBackgroundRunning(context: Context, callback: AsyncCallback<void>): void

取消长时任务，使用callback异步回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | Context | 是 | 应用运行的上下文。  FA模型的应用Context定义见[Context](js-apis-inner-app-context.md)。  Stage模型的应用Context定义见[Context](js-apis-inner-application-context.md)。 |
| callback | AsyncCallback<void> | 是 | 回调函数，取消长时任务成功时，err为undefined，否则为错误对象。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9800005 | Continuous task verification failed. |
| 9800006 | Notification verification failed for a continuous task. |
| 9800007 | Continuous task storage failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. function callback(error: BusinessError, data: void) {
6. if (error) {
7. console.error(`Operation stopBackgroundRunning failed. code is ${error.code} message is ${error.message}`);
8. } else {
9. console.info("Operation stopBackgroundRunning succeeded");
10. }
11. }

13. export default class EntryAbility extends UIAbility {
14. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
15. try {
16. backgroundTaskManager.stopBackgroundRunning(this.context, callback);
17. } catch (error) {
18. console.error(`Operation stopBackgroundRunning failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
19. }
20. }
21. };
```

## backgroundTaskManager.stopBackgroundRunning

支持设备PhonePC/2in1TabletTVWearable

stopBackgroundRunning(context: Context): Promise<void>

取消长时任务，使用promise异步回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | Context | 是 | 应用运行的上下文。  FA模型的应用Context定义见[Context](js-apis-inner-app-context.md)。  Stage模型的应用Context定义见[Context](js-apis-inner-application-context.md)。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9800005 | Continuous task verification failed. |
| 9800006 | Notification verification failed for a continuous task. |
| 9800007 | Continuous task storage failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. export default class EntryAbility extends UIAbility {
6. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
7. try {
8. backgroundTaskManager.stopBackgroundRunning(this.context).then(() => {
9. console.info("Operation stopBackgroundRunning succeeded");
10. }).catch((error: BusinessError) => {
11. console.error(`Operation stopBackgroundRunning failed. code is ${error.code} message is ${error.message}`);
12. });
13. } catch (error) {
14. console.error(`Operation stopBackgroundRunning failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
15. }
16. }
17. };
```

## backgroundTaskManager.startBackgroundRunning12+

支持设备PhonePC/2in1TabletTVWearable

startBackgroundRunning(context: Context, bgModes: string[], wantAgent: WantAgent): Promise<ContinuousTaskNotification>

申请长时任务，支持申请多种类型，使用promise异步回调。长时任务申请成功后，会有通知栏消息，没有提示音。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](js-apis-inner-application-context.md) | 是 | 应用运行的上下文。 |
| bgModes | string[] | 是 | 长时任务类型，取值范围请参考长时任务类型中的[配置项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/continuous-task#使用场景)。  **说明：** 支持传入一个或多个类型。 |
| wantAgent | [WantAgent](js-apis-app-ability-wantagent.md) | 是 | 通知参数，用于指定点击长时任务通知后跳转的界面。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<ContinuousTaskNotification> | Promise对象，返回[ContinuousTaskNotification](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustasknotification12)类型对象。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter verification failed. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9800005 | Continuous task verification failed. |
| 9800006 | Notification verification failed for a continuous task. |
| 9800007 | Continuous task storage failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { notificationManager } from '@kit.NotificationKit';
5. import { wantAgent, WantAgent } from '@kit.AbilityKit';
6. // 在元服务中，请删除WantAgent导入

8. export default class EntryAbility extends UIAbility {
9. id: number = 0; // 保存通知id

11. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
12. let wantAgentInfo: wantAgent.WantAgentInfo = {
13. // 点击通知后，将要执行的动作列表
14. wants: [
15. {
16. bundleName: "com.example.myapplication",
17. abilityName: "EntryAbility"
18. }
19. ],
20. // 点击通知后，动作类型
21. actionType: wantAgent.OperationType.START_ABILITY,
22. // 使用者自定义的一个私有值
23. requestCode: 0,
24. // 点击通知后，动作执行属性
25. wantAgentFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
26. };

28. try {
29. // 通过wantAgent模块下getWantAgent方法获取WantAgent对象
30. // 在元服务中，请使用wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: object) => {替换下面一行代码
31. wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: WantAgent) => {
32. try {
33. let list: Array<string> = ["dataTransfer"];
34. // 在元服务中，let list: Array<string> = ["audioPlayback"];
35. backgroundTaskManager.startBackgroundRunning(this.context, list, wantAgentObj).then((res: backgroundTaskManager.ContinuousTaskNotification) => {
36. console.info("Operation startBackgroundRunning succeeded");
37. // 对于上传下载类的长时任务，应用可以使用res中返回的notificationId来更新通知，比如发送带进度条的模板通知
38. this.id = res.notificationId;
39. }).catch((error: BusinessError) => {
40. console.error(`Operation startBackgroundRunning failed. code is ${error.code} message is ${error.message}`);
41. });
42. } catch (error) {
43. console.error(`Operation startBackgroundRunning failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
44. }
45. });
46. } catch (error) {
47. console.error(`Operation getWantAgent failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
48. }
49. }

51. // 应用更新进度
52. updateProcess(process: number) {
53. // 定义通知类型，更新进度时的通知类型必须为实况窗
54. let downLoadTemplate: notificationManager.NotificationTemplate = {
55. name: 'downloadTemplate', // 当前只支持downloadTemplate，保持不变
56. data: {
57. title: '文件下载：music.mp4', // 必填
58. fileName: 'senTemplate', // 必填
59. progressValue: process, // 应用更新进度值，自定义
60. }
61. };
62. let request: notificationManager.NotificationRequest = {
63. content: {
64. // 系统实况类型，保持不变
65. notificationContentType: notificationManager.ContentType.NOTIFICATION_CONTENT_SYSTEM_LIVE_VIEW,
66. systemLiveView: {
67. typeCode: 8, // 上传下载类型需要填写 8，当前仅支持此类型。保持不变
68. title: "test", // 应用自定义
69. text: "test", // 应用自定义
70. }
71. },
72. id: this.id, // 必须是申请长时任务返回的id，否则应用更新通知失败
73. notificationSlotType: notificationManager.SlotType.LIVE_VIEW, // 实况窗类型，保持不变
74. template: downLoadTemplate // 应用需要设置的模版名称
75. };

77. try {
78. notificationManager.publish(request).then(() => {
79. console.info("publish success, id= " + this.id);
80. }).catch((err: BusinessError) => {
81. console.error(`publish fail: ${JSON.stringify(err)}`);
82. });
83. } catch (err) {
84. console.error(`publish fail: ${JSON.stringify(err)}`);
85. }
86. }
87. };
```

## backgroundTaskManager.updateBackgroundRunning12+

支持设备PhonePC/2in1TabletTVWearable

updateBackgroundRunning(context: Context, bgModes: string[]): Promise<ContinuousTaskNotification>

更新长时任务类型，使用promise异步回调。长时任务更新成功后，会有通知栏消息，没有提示音。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](js-apis-inner-application-context.md) | 是 | 应用运行的上下文。 |
| bgModes | string[] | 是 | 更新后的长时任务类型，取值范围请参考长时任务类型中的[配置项](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/continuous-task#使用场景)。  **说明：** 支持传入一个或多个类型。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<ContinuousTaskNotification> | Promise对象，返回[ContinuousTaskNotification](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustasknotification12)类型对象。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameters types; 3. Parameter verification failed. |
| 9800001 | Memory operation failed. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800003 | Internal transaction failed. |
| 9800004 | System service operation failed. |
| 9800005 | Continuous task verification failed. |
| 9800006 | Notification verification failed for a continuous task. |
| 9800007 | Continuous task storage failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. export default class EntryAbility extends UIAbility {
6. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
7. try {
8. // 必须先执行startBackgroundRunning，才能调用updateBackgroundRunning，这里假设已经申请过
9. let list: Array<string> = ["audioPlayback"];
10. backgroundTaskManager.updateBackgroundRunning(this.context, list).then(() => {
11. console.info("Operation updateBackgroundRunning succeeded");
12. }).catch((error: BusinessError) => {
13. console.error(`Operation updateBackgroundRunning failed. code is ${error.code} message is ${error.message}`);
14. });
15. } catch (error) {
16. console.error(`Operation updateBackgroundRunning failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
17. }
18. }
19. };
```

## backgroundTaskManager.getAllContinuousTasks20+

支持设备PhonePC/2in1TabletTVWearable

getAllContinuousTasks(context: Context): Promise<ContinuousTaskInfo[]>

获取所有长时任务信息，如长时任务Id、长时任务类型等，使用Promise异步回调。

**需要权限**: ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力**: SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](js-apis-inner-application-context.md) | 是 | 应用运行的上下文。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[ContinuousTaskInfo](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustaskinfo20)[]> | Promise对象，返回所有长时任务信息。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800004 | System service operation failed. |
| 9800005 | Continuous task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. export default class EntryAbility extends UIAbility {
6. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
7. try {
8. // 如果当前没有申请长时任务，则获取到一个空数组
9. backgroundTaskManager.getAllContinuousTasks(this.context).then((res: backgroundTaskManager.ContinuousTaskInfo[]) => {
10. console.info(`Operation getAllContinuousTasks succeeded. data: ` + JSON.stringify(res));
11. }).catch((error: BusinessError) => {
12. console.error(`Operation getAllContinuousTasks failed. code is ${error.code} message is ${error.message}`);
13. });
14. } catch (error) {
15. console.error(`Operation getAllContinuousTasks failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
16. }
17. }
18. };
```

## backgroundTaskManager.getAllContinuousTasks20+

支持设备PhonePC/2in1TabletTVWearable

getAllContinuousTasks(context: Context, includeSuspended: boolean): Promise<ContinuousTaskInfo[]>

获取所有长时任务信息，如长时任务Id、长时任务类型等。可选择是否获取暂停的长时任务信息，使用Promise异步回调。

**需要权限**: ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力**: SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [Context](js-apis-inner-application-context.md) | 是 | 应用运行的上下文。 |
| includeSuspended | boolean | 是 | 是否获取暂停的长时任务信息， true表示获取， false表示不获取。 |

**返回值**：

| 类型 | 说明 |
| --- | --- |
| Promise<[ContinuousTaskInfo](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustaskinfo20)[]> | Promise对象，返回所有长时任务信息。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 9800002 | Failed to write data into parcel. Possible reasons: 1. Invalid parameters; 2. Failed to apply for memory. |
| 9800004 | System service operation failed. |
| 9800005 | Continuous task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```typescript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. export default class EntryAbility extends UIAbility {
6. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
7. try {
8. // 如果当前没有申请长时任务，则获取到一个空数组
9. backgroundTaskManager.getAllContinuousTasks(this.context, false).then((res: backgroundTaskManager.ContinuousTaskInfo[]) => {
10. console.info(`Operation getAllContinuousTasks succeeded. data: ` + JSON.stringify(res));
11. }).catch((error: BusinessError) => {
12. console.error(`Operation getAllContinuousTasks failed. code is ${error.code} message is ${error.message}`);
13. });
14. } catch (error) {
15. console.error(`Operation getAllContinuousTasks failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
16. }
17. }
18. };
```

## backgroundTaskManager.on('continuousTaskCancel')15+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'continuousTaskCancel', callback: Callback<ContinuousTaskCancelInfo>): void

注册长时任务取消的监听，使用callback异步回调。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消长时任务，固定取值为'continuousTaskCancel'。 |
| callback | Callback<[ContinuousTaskCancelInfo](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustaskcancelinfo15)> | 是 | 回调函数，返回长时任务取消原因等信息。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible cause: 1. Callback parameter error; 2. Register a exist callback type; 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. function callback(info: backgroundTaskManager.ContinuousTaskCancelInfo) {
6. console.info('continuousTaskCancel callback id ' + info.id);
7. console.info('continuousTaskCancel callback reason ' + info.reason);
8. }

10. export default class EntryAbility extends UIAbility {
11. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
12. try {
13. backgroundTaskManager.on("continuousTaskCancel", callback);
14. } catch (error) {
15. console.error(`Operation onContinuousTaskCancel failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
16. }
17. }
18. };
```

## backgroundTaskManager.off('continuousTaskCancel')15+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'continuousTaskCancel', callback?: Callback<ContinuousTaskCancelInfo>): void

解除长时任务取消的监听，使用callback异步回调。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 取消长时任务，固定取值为'continuousTaskCancel'。 |
| callback | Callback<[ContinuousTaskCancelInfo](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustaskcancelinfo15)> | 否 | 需要取消监听的回调函数，未传入则取消所有注册回调。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible cause: 1. Callback parameter error; 2. Unregister type has not register; 3. Parameter verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. function callback(info: backgroundTaskManager.ContinuousTaskCancelInfo) {
6. console.info('continuousTaskCancel callback id ' + info.id);
7. console.info('continuousTaskCancel callback reason ' + info.reason);
8. }

10. export default class EntryAbility extends UIAbility {
11. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
12. try {
13. backgroundTaskManager.off("continuousTaskCancel", callback);
14. } catch (error) {
15. console.error(`Operation onContinuousTaskCancel failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
16. }
17. }
18. };
```

## backgroundTaskManager.on('continuousTaskSuspend')20+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'continuousTaskSuspend', callback: Callback<ContinuousTaskSuspendInfo>): void

注册长时任务暂停的监听，使用callback异步回调。注册该回调后，如果系统首次检测到应用未执行相应的业务，不会直接取消长时任务，而是将长时任务标记为暂停状态，如果连续检测失败，仍会取消长时任务。

长时任务处于暂停状态时，应用退后台会被挂起，回前台自动激活。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，固定取值为'continuousTaskSuspend'，表示长时任务暂停。 |
| callback | Callback<[ContinuousTaskSuspendInfo](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustasksuspendinfo20)> | 是 | 回调函数，返回长时任务暂停原因等信息。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 9800005 | Continuous task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. function callback(info: backgroundTaskManager.ContinuousTaskSuspendInfo) {
6. console.info('continuousTaskSuspend callback continuousTaskId: ' + info.continuousTaskId);
7. console.info('continuousTaskSuspend callback suspendState: ' + info.suspendState);
8. console.info('continuousTaskSuspend callback suspendReason: ' + info.suspendReason);
9. }

11. export default class EntryAbility extends UIAbility {
12. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
13. try {
14. backgroundTaskManager.on("continuousTaskSuspend", callback);
15. } catch (error) {
16. console.error(`Operation onContinuousTaskSuspend failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
17. }
18. }
19. };
```

## backgroundTaskManager.off('continuousTaskSuspend')20+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'continuousTaskSuspend', callback?: Callback<ContinuousTaskSuspendInfo>): void

取消长时任务暂停的监听，使用callback异步回调。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，固定取值为'continuousTaskSuspend'，表示长时任务暂停。 |
| callback | Callback<[ContinuousTaskSuspendInfo](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustasksuspendinfo20)> | 否 | 需要取消监听的回调函数，未传入则取消所有注册的暂停回调。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 9800005 | Continuous task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. function callback(info: backgroundTaskManager.ContinuousTaskSuspendInfo) {
6. console.info('continuousTaskSuspend callback continuousTaskId: ' + info.continuousTaskId);
7. console.info('continuousTaskSuspend callback suspendState: ' + info.suspendState);
8. console.info('continuousTaskSuspend callback suspendReason: ' + info.suspendReason);
9. }

11. export default class EntryAbility extends UIAbility {
12. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
13. try {
14. backgroundTaskManager.off("continuousTaskSuspend", callback);
15. } catch (error) {
16. console.error(`Operation offContinuousTaskSuspend failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
17. }
18. }
19. };
```

## backgroundTaskManager.on('continuousTaskActive')20+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'continuousTaskActive', callback: Callback<ContinuousTaskActiveInfo>): void

注册长时任务激活的监听，使用callback异步回调。应用回前台激活暂停的长时任务。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，固定取值为'continuousTaskActive'，表示长时任务激活。 |
| callback | Callback<[ContinuousTaskActiveInfo](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustaskactiveinfo20)> | 是 | 回调函数，返回长时任务激活相关信息。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 9800005 | Continuous task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. function callback(info: backgroundTaskManager.ContinuousTaskActiveInfo) {
6. console.info('continuousTaskActive callback id: ' + info.id);
7. }

9. export default class EntryAbility extends UIAbility {
10. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
11. try {
12. backgroundTaskManager.on("continuousTaskActive", callback);
13. } catch (error) {
14. console.error(`Operation onContinuousTaskActive failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
15. }
16. }
17. };
```

## backgroundTaskManager.off('continuousTaskActive')20+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'continuousTaskActive', callback?: Callback<ContinuousTaskActiveInfo>): void

取消长时任务激活的监听，使用callback异步回调。

**需要权限:** ohos.permission.KEEP_BACKGROUND_RUNNING

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 事件回调类型，固定取值为'continuousTaskActive'，表示长时任务激活。 |
| callback | Callback<[ContinuousTaskActiveInfo](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustaskactiveinfo20)> | 否 | 需要取消监听的回调函数，未传入则取消所有注册的激活回调。 |

**错误码**：

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[backgroundTaskManager错误码](errorcode-backgroundtaskmgr.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 9800005 | Continuous task verification failed. |

**示例**：

收起

自动换行

深色代码主题

复制

```javascript
1. import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';

5. function callback(info: backgroundTaskManager.ContinuousTaskActiveInfo) {
6. console.info('continuousTaskActive callback id: ' + info.id);
7. }

9. export default class EntryAbility extends UIAbility {
10. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
11. try {
12. backgroundTaskManager.off("continuousTaskActive", callback);
13. } catch (error) {
14. console.error(`Operation offContinuousTaskActive failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
15. }
16. }
17. };
```

## DelaySuspendInfo

支持设备PhonePC/2in1TabletTVWearable

短时任务信息。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| requestId | number | 否 | 否 | 短时任务的请求ID。 |
| actualDelayTime | number | 否 | 否 | 应用实际申请的短时任务时间，单位：ms。  **说明** ：申请时间最长为3分钟，[低电量](js-apis-battery-info.md)时最长为1分钟。 |

## TransientTaskInfo20+

支持设备PhonePC/2in1TabletTVWearable

所有短时任务信息。

**系统能力**: SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| remainingQuota | number | 否 | 否 | 应用当日所剩余总配额，单位：ms。 |
| transientTasks | [DelaySuspendInfo](js-apis-resourceschedule-backgroundtaskmanager.md#delaysuspendinfo)[] | 否 | 否 | 当前已申请的所有短时任务信息。 |

## BackgroundMode

支持设备PhonePC/2in1TabletTVWearable

长时任务类型。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DATA_TRANSFER | 1 | 数据传输。  **说明：** 在数据传输时，应用需要更新进度，如果进度长时间（超过10分钟）未更新，数据传输的长时任务会被取消。  更新进度的通知类型必须为实况窗，具体实现可参考[startBackgroundRunning()](js-apis-resourceschedule-backgroundtaskmanager.md#backgroundtaskmanagerstartbackgroundrunning12)中的示例。 |
| AUDIO_PLAYBACK | 2 | 音视频播放。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。  **说明：** 从API version 20开始，申请AUDIO_PLAYBACK类型长时任务但不接入AVSession，申请长时任务成功后会在通知栏显示通知。  接入AVSession后，后台任务模块不会发送通知栏通知，由AVSession发送通知。  对于API version 19及之前的版本，后台任务模块不会在通知栏显示通知。 |
| AUDIO_RECORDING | 3 | 录制。 |
| LOCATION | 4 | 定位导航。 |
| BLUETOOTH_INTERACTION | 5 | 蓝牙相关业务。 |
| MULTI_DEVICE_CONNECTION | 6 | 多设备互联。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| VOIP13+ | 8 | 音视频通话。 |
| TASK_KEEPING | 9 | 计算任务（仅对2in1设备开放）。 |

## ContinuousTaskNotification12+

支持设备PhonePC/2in1TabletTVWearable

长时任务通知信息。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| slotType | [notificationManager.SlotType](js-apis-notificationmanager.md#slottype) | 否 | 否 | 长时任务通知的渠道类型。  **说明：** 长时任务申请或更新成功后不支持提示音。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| contentType | [notificationManager.ContentType](js-apis-notificationmanager.md#contenttype) | 否 | 否 | 长时任务通知的内容类型。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| notificationId | number | 否 | 否 | 长时任务通知 Id。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| continuousTaskId15+ | number | 否 | 是 | 长时任务 Id。 |

## ContinuousTaskCancelInfo15+

支持设备PhonePC/2in1TabletTVWearable

长时任务取消信息。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| reason | [ContinuousTaskCancelReason](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustaskcancelreason15) | 否 | 否 | 长时任务取消原因。 |
| id | number | 否 | 否 | 被取消的长时任务 Id。 |

## ContinuousTaskCancelReason15+

支持设备PhonePC/2in1TabletTVWearable

长时任务取消原因。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 值 | 说明 |
| --- | --- | --- |
| USER_CANCEL | 1 | 用户取消。 |
| SYSTEM_CANCEL | 2 | 系统取消。 |
| USER_CANCEL_REMOVE_NOTIFICATION | 3 | 用户移除通知。预留接口，暂未启用。 |
| SYSTEM_CANCEL_DATA_TRANSFER_LOW_SPEED | 4 | 申请DATA_TRANSFER类型长时任务，但是数据传输速率低。预留接口，暂未启用。 |
| SYSTEM_CANCEL_AUDIO_PLAYBACK_NOT_USE_AVSESSION | 5 | 申请AUDIO_PLAYBACK类型长时任务，但是未接入[AVSession](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/avsession-overview)。预留接口，暂未启用。 |
| SYSTEM_CANCEL_AUDIO_PLAYBACK_NOT_RUNNING | 6 | 申请AUDIO_PLAYBACK类型长时任务，但是未播放音视频。预留接口，暂未启用。 |
| SYSTEM_CANCEL_AUDIO_RECORDING_NOT_RUNNING | 7 | 申请AUDIO_RECORDING类型长时任务，但是未录制。预留接口，暂未启用。 |
| SYSTEM_CANCEL_NOT_USE_LOCATION | 8 | 申请LOCATION类型长时任务，但是未使用定位导航。预留接口，暂未启用。 |
| SYSTEM_CANCEL_NOT_USE_BLUETOOTH | 9 | 申请BLUETOOTH_INTERACTION类型长时任务，但是未使用蓝牙相关业务。预留接口，暂未启用。 |
| SYSTEM_CANCEL_NOT_USE_MULTI_DEVICE | 10 | 申请MULTI_DEVICE_CONNECTION类型长时任务，但是未使用多设备互联。预留接口，暂未启用。 |
| SYSTEM_CANCEL_USE_ILLEGALLY | 11 | 使用非法类型的长时任务，如申请AUDIO_PLAYBACK类型长时任务，但是使用音视频播放及定位导航业务。预留接口，暂未启用。 |

## BackgroundSubMode16+

支持设备PhonePC/2in1TabletTVWearable

长时任务子类型。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CAR_KEY | 1 | 车钥匙。  **说明：** 只有申请BLUETOOTH_INTERACTION类型的长时任务，车钥匙子类型才能生效。 |

## BackgroundModeType16+

支持设备PhonePC/2in1TabletTVWearable

长时任务类型类别。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SUB_MODE | 'subMode' | 子类型。 |

## ContinuousTaskSuspendInfo20+

支持设备PhonePC/2in1TabletTVWearable

长时任务暂停信息。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| continuousTaskId | number | 否 | 否 | 被暂停的长时任务 Id。 |
| suspendState | boolean | 否 | 否 | 长时任务状态，false表示激活，true表示暂停。 |
| suspendReason | [ContinuousTaskSuspendReason](js-apis-resourceschedule-backgroundtaskmanager.md#continuoustasksuspendreason20) | 否 | 否 | 长时任务暂停原因。 |

## ContinuousTaskSuspendReason20+

支持设备PhonePC/2in1TabletTVWearable

长时任务暂停原因。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SYSTEM_SUSPEND_DATA_TRANSFER_LOW_SPEED | 4 | 申请DATA_TRANSFER类型长时任务，但是数据传输速率低。 |
| SYSTEM_SUSPEND_AUDIO_PLAYBACK_NOT_USE_AVSESSION | 5 | 申请AUDIO_PLAYBACK类型长时任务，但是未接入[AVSession](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/avsession-overview)。 |
| SYSTEM_SUSPEND_AUDIO_PLAYBACK_NOT_RUNNING | 6 | 申请AUDIO_PLAYBACK类型长时任务，但是未播放音视频。 |
| SYSTEM_SUSPEND_AUDIO_RECORDING_NOT_RUNNING | 7 | 申请AUDIO_RECORDING类型长时任务，但是未录制。 |
| SYSTEM_SUSPEND_LOCATION_NOT_USED | 8 | 申请LOCATION类型长时任务，但是未使用定位导航。 |
| SYSTEM_SUSPEND_BLUETOOTH_NOT_USED | 9 | 申请BLUETOOTH_INTERACTION类型长时任务，但是未使用蓝牙相关业务。 |
| SYSTEM_SUSPEND_MULTI_DEVICE_NOT_USED | 10 | 申请MULTI_DEVICE_CONNECTION类型长时任务，但是未使用多设备互联。 |
| SYSTEM_SUSPEND_USED_ILLEGALLY | 11 | 使用非法类型的长时任务，如申请AUDIO_PLAYBACK类型长时任务，但是使用音视频播放及定位导航业务。预留接口，暂未启用。 |
| SYSTEM_SUSPEND_SYSTEM_LOAD_WARNING | 12 | 系统高负载暂停长时任务。预留接口，暂未启用。 |

## ContinuousTaskActiveInfo20+

支持设备PhonePC/2in1TabletTVWearable

长时任务激活信息。

**系统能力:** SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| id | number | 否 | 否 | 被激活的长时任务 Id。 |

## ContinuousTaskInfo20+

支持设备PhonePC/2in1TabletTVWearable

长时任务信息。

**系统能力**: SystemCapability.ResourceSchedule.BackgroundTaskManager.ContinuousTask

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| abilityName | string | 否 | 否 | UIAbility名称。 |
| uid | number | 否 | 否 | 应用的UID。 |
| pid | number | 否 | 否 | 应用进程的PID。 |
| isFromWebView | boolean | 否 | 否 | 是否通过Webview方式申请，即通过系统代理应用申请长时任务。true表示通过Webview方式申请，false表示不通过Webview方式申请。 |
| [backgroundModes](js-apis-resourceschedule-backgroundtaskmanager.md#backgroundmode) | string[] | 否 | 否 | 长时任务类型。 |
| [backgroundSubModes](js-apis-resourceschedule-backgroundtaskmanager.md#backgroundsubmode16) | string[] | 否 | 否 | 长时任务子类型。 |
| notificationId | number | 否 | 否 | 通知 Id。 |
| continuousTaskId | number | 否 | 否 | 长时任务Id。 |
| abilityId | number | 否 | 否 | UIAbility Id。 |
| wantAgentBundleName | string | 否 | 否 | [WantAgent](js-apis-app-ability-wantagent.md) 配置的包名。WantAgent为通知参数，用于指定点击长时任务通知后跳转的界面，在申请长时任务时作为参数传入。 |
| wantAgentAbilityName | string | 否 | 否 | [WantAgent](js-apis-app-ability-wantagent.md) 配置的ability名称。WantAgent为通知参数，用于指定点击长时任务通知后跳转的界面，在申请长时任务时作为参数传入。 |
| suspendState | boolean | 否 | 否 | 申请的长时任务是否处于暂停状态。true表示处于暂停状态，false表示处于激活状态。 |
