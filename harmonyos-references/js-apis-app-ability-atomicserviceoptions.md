---
title: '@ohos.app.ability.AtomicServiceOptions (openAtomicService可选参数)-Stage模型能力的接口-ArkTS
  API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-atomicserviceoptions
generated: '2025-10-18 00:13:36'
---

AtomicServiceOptions可以作为[openAtomicService()](js-apis-inner-application-uiabilitycontext.md#openatomicservice12)的入参，用于携带参数。继承于[StartOptions](js-apis-app-ability-startoptions.md)。

说明

本模块首批接口从API version 12 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在Stage模型下使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { AtomicServiceOptions }
from '@kit.AbilityKit';
```

## AtomicServiceOptions

支持设备PhonePC/2in1TabletTVWearable

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| [flags](js-apis-app-ability-wantconstant.md#flags) | number | 否 | 是 | 系统处理该次启动的方式。  例如通过wantConstant.Flags.FLAG_INSTALL_ON_DEMAND表示使用免安装能力。 |
| parameters | Record<string, Object> | 否 | 是 | 表示额外参数描述。具体描述参考[Want](js-apis-app-ability-want.md)中parameters字段描述。 |
| completionHandlerForAtomicService20+ | [CompletionHandlerForAtomicService](apis-app-ability-completionhandlerforatomicservice.md) | 否 | 是 | 打开元服务结果的操作类，用于接收打开元服务的结果。  **元服务API**：从API version 20开始，该接口支持在元服务中使用。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIAbility, AtomicServiceOptions, common, wantConstant, CompletionHandlerForAtomicService } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { FailureCode } from '@ohos.app.ability.CompletionHandlerForAtomicService';
4. import { hilog } from '@kit.PerformanceAnalysisKit';

6. export default class EntryAbility extends UIAbility {
7. onForeground() {
8. let completionHandler: CompletionHandlerForAtomicService = {
9. onAtomicServiceRequestSuccess(appId: string) {
10. hilog.info(0x0000, 'testTag', `appId:${appId}`);
11. },
12. onAtomicServiceRequestFailure(appId: string, failureCode: FailureCode, failureMessage: string) {
13. hilog.info(0x0000, 'testTag', `appId:${appId}, failureCode:${failureCode}, failureMessage:${failureMessage}`);
14. }
15. };

17. let options: AtomicServiceOptions = {
18. flags: wantConstant.Flags.FLAG_INSTALL_ON_DEMAND,
19. parameters: {
20. 'demo.result': 123456
21. },
22. completionHandlerForAtomicService: completionHandler
23. };

25. try {
26. let appId: string = '6918661953712445909'; // 根据实际appId修改此值
27. this.context.openAtomicService(appId, options)
28. .then((result: common.AbilityResult) => {
29. // 执行正常业务
30. console.info('openAtomicService succeed');
31. })
32. .catch((err: BusinessError) => {
33. // 处理业务逻辑错误
34. console.error(`openAtomicService failed, code is ${err.code}, message is ${err.message}`);
35. });
36. } catch (err) {
37. // 处理入参错误异常
38. let code = (err as BusinessError).code;
39. let message = (err as BusinessError).message;
40. console.error(`openAtomicService failed, code is ${code}, message is ${message}`);
41. }
42. }
43. }
```
