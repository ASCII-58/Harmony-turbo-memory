---
title: '@ohos.app.ability.OpenLinkOptions (openLink的可选参数)-Stage模型能力的接口-ArkTS API-Ability
  Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-openlinkoptions
generated: '2025-10-18 00:24:36'
---

OpenLinkOptions可以作为[openLink()](js-apis-inner-application-uiabilitycontext.md#openlink12)的入参，用于标识是否仅打开AppLinking和传递键值对可选参数。

说明

- 本模块首批接口从API version 12 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本模块接口仅可在Stage模型下使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { OpenLinkOptions }
from '@kit.AbilityKit';
```

## OpenLinkOptions

支持设备PhonePC/2in1TabletTVWearable

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| appLinkingOnly | boolean | 否 | 是 | 表示是否必须以[AppLinking](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startup)的方式启动UIAbility。  - 取值为true时，如果不存在与AppLinking相匹配的UIAbility，直接返回。  - 取值为false时，如果不存在与AppLinking相匹配的UIAbility，AppLinking会退化为[DeepLinking](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-linking-startup)。默认值为false。  aa命令隐式拉起Ability时可以通过设置"--pb appLinkingOnly true/false"以AppLinking的方式进行启动。 |
| parameters | Record<string, Object> | 否 | 是 | 表示WantParams参数。  **说明**：具体使用规则请参考[want](js-apis-app-ability-want.md)中的parameters属性。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common, OpenLinkOptions, wantConstant } from '@kit.AbilityKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. const DOMAIN = 0xeeee;
6. const TAG: string = '[openLinkDemo]';

8. @Entry
9. @Component
10. struct Index {
11. @State message: string = 'I am caller';

13. build() {
14. Row() {
15. Column() {
16. Text(this.message)
17. .fontSize(50)
18. .fontWeight(FontWeight.Bold)
19. Button('start browser', { type: ButtonType.Capsule, stateEffect: true })
20. .width('87%')
21. .height('5%')
22. .margin({ bottom: '12vp' })
23. .onClick(() => {
24. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
25. let link: string = 'https://www.example.com';
26. let openLinkOptions: OpenLinkOptions = {
27. appLinkingOnly: true,
28. parameters: {
29. [wantConstant.Params.CONTENT_TITLE_KEY]: 'contentTitle',
30. keyString: 'str',
31. keyNumber: 200,
32. keyBool: false,
33. keyObj: {
34. keyObjKey: 'objValue',
35. }
36. }
37. };
38. try {
39. context.openLink(
40. link,
41. openLinkOptions,
42. (err, result) => {
43. hilog.error(DOMAIN, TAG, `openLink callback error.code: ${JSON.stringify(err)}`);
44. hilog.info(DOMAIN, TAG, `openLink callback result: ${JSON.stringify(result.resultCode)}`);
45. hilog.info(DOMAIN, TAG, `openLink callback result data: ${JSON.stringify(result.want)}`);
46. }
47. ).then(() => {
48. hilog.info(DOMAIN, TAG, `open link success.`);
49. }).catch((err: BusinessError) => {
50. hilog.error(DOMAIN, TAG, `open link failed, errCode: ${JSON.stringify(err.code)}`);
51. });
52. }
53. catch (e) {
54. hilog.error(DOMAIN, TAG, `open link failed, errCode: ${JSON.stringify(e.code)}`);
55. }
56. })
57. }
58. .width('100%')
59. }
60. .height('100%')
61. }
62. }
```
