---
title: '@ohos.app.ability.InsightIntentContext (意图执行上下文)-Stage模型能力的接口-ArkTS API-Ability
  Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-insightintentcontext
generated: '2025-10-18 00:21:52'
---

本模块提供意图执行上下文，是[意图执行基类](js-apis-app-ability-insightintentexecutor.md)和[@InsightIntentEntry的意图执行基类](js-apis-app-ability-insightintententryexecutor.md)的属性，为意图执行提供基础能力，例如启动本应用内的[UIAbility组件](js-apis-app-ability-uiability.md)。

说明

本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在Stage模型下使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { InsightIntentContext }
from '@kit.AbilityKit';
```

## InsightIntentContext.startAbility

支持设备PhonePC/2in1TabletTVWearable

startAbility(want: Want, callback: AsyncCallback<void>): void

启动UIAbility组件，仅支持启动本应用内的UIAbility组件。使用callback异步回调。

**模型约束**：此接口仅可在Stage模型下使用。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](js-apis-app-ability-want.md) | 是 | 启动UIAbility组件的want信息。 |
| callback | AsyncCallback<void> | 是 | 回调函数。当接口调用成功，err为undefined，否则为错误对象。 |

**错误码：**

以下错误码详细介绍请参考[通用错误码](errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 16000001 | The specified ability does not exist. |
| 16000004 | Cannot start an invisible component. |
| 16000005 | The specified process does not have the permission. |
| 16000006 | Cross-user operations are not allowed. |
| 16000008 | The crowdtesting application expires. |
| 16000009 | An ability cannot be started or stopped in Wukong mode. |
| 16000011 | The context does not exist. |
| 16000012 | The application is controlled. |
| 16000013 | The application is controlled by EDM. |
| 16000050 | Internal error. |
| 16000053 | The ability is not on the top of the UI. |
| 16000055 | Installation-free timed out. |
| 16000061 | Operation not supported. |
| 16200001 | The caller has been released. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { InsightIntentExecutor, insightIntent, Want } from '@kit.AbilityKit';
2. import { window } from '@kit.ArkUI';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. export default class IntentExecutorImpl extends InsightIntentExecutor {
6. onExecuteInUIAbilityForegroundMode(name: string, param: Record<string, Object>,
7. pageLoader: window.WindowStage): insightIntent.ExecuteResult {
8. let want: Want = {
9. bundleName: 'com.ohos.intentExecuteDemo',
10. moduleName: 'entry',
11. abilityName: 'AnotherAbility',
12. };

14. try {
15. this.context.startAbility(want, (error) => {
16. if (error) {
17. hilog.error(0x0000, 'testTag', 'Start ability failed with %{public}s', JSON.stringify(error));
18. } else {
19. hilog.info(0x0000, 'testTag', '%{public}s', 'Start ability succeed');
20. }
21. })
22. } catch (error) {
23. hilog.error(0x0000, 'testTag', 'Start ability error caught %{public}s', JSON.stringify(error));
24. }

26. let result: insightIntent.ExecuteResult = {
27. code: 0,
28. result: {
29. message: 'Execute insight intent succeed.',
30. }
31. };
32. return result;
33. }
34. }
```

## InsightIntentContext.startAbility

支持设备PhonePC/2in1TabletTVWearable

startAbility(want: Want): Promise<void>

启动UIAbility组件，仅支持启动本应用内的UIAbility组件。使用Promise异步回调。

**模型约束**：此接口仅可在Stage模型下使用。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](js-apis-app-ability-want.md) | 是 | 启动UIAbility组件的want信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码详细介绍请参考[通用错误码](errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 16000001 | The specified ability does not exist. |
| 16000004 | Cannot start an invisible component. |
| 16000005 | The specified process does not have the permission. |
| 16000006 | Cross-user operations are not allowed. |
| 16000008 | The crowdtesting application expires. |
| 16000009 | An ability cannot be started or stopped in Wukong mode. |
| 16000011 | The context does not exist. |
| 16000012 | The application is controlled. |
| 16000013 | The application is controlled by EDM. |
| 16000050 | Internal error. |
| 16000053 | The ability is not on the top of the UI. |
| 16000055 | Installation-free timed out. |
| 16000061 | Operation not supported. |
| 16200001 | The caller has been released. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { InsightIntentExecutor, insightIntent, Want } from '@kit.AbilityKit';
2. import { window } from '@kit.ArkUI';
3. import { hilog } from '@kit.PerformanceAnalysisKit';

5. export default class IntentExecutorImpl extends InsightIntentExecutor {
6. async onExecuteInUIAbilityForegroundMode(name: string, param: Record<string, Object>,
7. pageLoader: window.WindowStage): Promise<insightIntent.ExecuteResult> {
8. let want: Want = {
9. bundleName: 'com.ohos.intentExecuteDemo',
10. moduleName: 'entry',
11. abilityName: 'AnotherAbility',
12. };

14. try {
15. await this.context.startAbility(want);
16. hilog.info(0x0000, 'testTag', '%{public}s', 'Start ability finished');
17. } catch (error) {
18. hilog.error(0x0000, 'testTag', 'Start ability error caught %{public}s', JSON.stringify(error));
19. }

21. let result: insightIntent.ExecuteResult = {
22. code: 0,
23. result: {
24. message: 'Execute insight intent succeed.',
25. }
26. };
27. return result;
28. }
29. }
```
