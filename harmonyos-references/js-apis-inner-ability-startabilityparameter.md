---
title: StartAbilityParameter-ability-FA模型能力的接口-ArkTS API-Ability Kit（程序框架服务）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-ability-startabilityparameter
generated: '2025-10-18 00:35:06'
---

定义启动Ability参数，可以作为入参，调用[startAbility](js-apis-ability-featureability.md#featureabilitystartability)启动指定的Ability。

说明

本接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

此接口仅可在FA模型下使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import ability from '@ohos.ability.ability';
```

## 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力**：SystemCapability.Ability.AbilityRuntime.FAModel

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| want | [Want](js-apis-app-ability-want.md) | 否 | 否 | 启动Ability的want信息。 |
| abilityStartSetting | { [key: string]: any } | 否 | 是 | 启动Ability的特殊属性，当开发者启动Ability时，该属性可以作为调用中的输入参数传递。 |
| abilityStartSettings11+ | Record<string, Object> | 否 | 是 | 启动Ability的特殊属性，当开发者启动Ability时，该属性可以作为调用中的输入参数传递。推荐使用该属性替代abilityStartSetting，设置该属性后，abilityStartSetting不再生效。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import ability from '@ohos.ability.ability';
2. import featureAbility from '@ohos.ability.featureAbility';
3. import Want from '@ohos.app.ability.Want';

5. let want: Want = {
6. bundleName: 'com.example.abilityStartSettingApp2',
7. abilityName: 'com.example.abilityStartSettingApp.EntryAbility',
8. };

10. let startAbilityParameter: ability.StartAbilityParameter = {
11. want : want,
12. abilityStartSettings : {
13. abilityBounds : [100,200,300,400],
14. windowMode :
15. featureAbility.AbilityWindowConfiguration.WINDOW_MODE_UNDEFINED,
16. displayId : 1,
17. }
18. };

20. try {
21. featureAbility.startAbility(startAbilityParameter, (error, data) => {
22. if (error && error.code !== 0) {
23. console.error(`startAbility fail, error: ${JSON.stringify(error)}`);
24. } else {
25. console.log(`startAbility success, data: ${JSON.stringify(data)}`);
26. }
27. });
28. } catch(error) {
29. console.error(`startAbility error: ${JSON.stringify(error)}`);
30. }
```
