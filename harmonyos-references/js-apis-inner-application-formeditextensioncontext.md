---
title: FormEditExtensionContext-application-ArkTS API-Form Kit（卡片开发服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-formeditextensioncontext
generated: '2025-10-18 10:46:09'
---

FormEditExtensionContext是[FormEditExtensionAbility](js-apis-app-form-formeditextensionability.md)的上下文，继承自[UIExtensionContext](js-apis-inner-application-uiextensioncontext.md)。

说明

本模块首批接口从API version 18开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在Stage模型下使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { FormEditExtensionAbility }
from '@kit.FormKit';
```

## FormEditExtensionContext

支持设备PhonePC/2in1TabletTVWearable

FormEditExtensionContext提供允许访问特定于FormEditExtensionAbility资源的能力。

### startSecondPage

支持设备PhonePC/2in1TabletTVWearable

startSecondPage(want: Want): Promise<[AbilityResult](js-apis-inner-ability-abilityresult.md)>

拉起需要被编辑的卡片提供方页面。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Ability.Form

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| want | [Want](js-apis-app-ability-want.md) | 是 | 第三方应用需要被桌面拉起的编辑页面信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[AbilityResult](js-apis-inner-ability-abilityresult.md)> | Promise对象，返回AbilityResult。 |

**错误码：**

以下错误码的详细介绍请参见[卡片错误码](errorcode-form.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 202 | The application is not a system application. |
| 16500050 | An IPC connection error happened. |
| 16501000 | An internal functional error occurred. |
| 16500100 | Failed to obtain the configuration information. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { FormEditExtensionAbility } from '@kit.FormKit'
2. import { Want,UIExtensionContentSession } from '@kit.AbilityKit';

4. const TAG: string = '[testTag] ExampleFormEditExtensionAbility'
5. export default class ExampleFormEditAbility extends FormEditExtensionAbility {
6. abilityName: string = 'FormEditSecPageAbility'
7. onSessionCreate(want: Want, session: UIExtensionContentSession) {
8. try {
9. this.context.startSecondPage({
10. bundleName: 'com.example.formEditDemo',
11. parameters: {
12. "secPageAbilityName": this.abilityName
13. }

15. }).then(data => {
16. console.log(TAG, `startSecondPage result want: ${JSON.stringify(data)}`)
17. });
18. } catch (e) {
19. console.error(TAG, `startSecondPage failed:${e}`)
20. return
21. }
22. }
23. }
```
