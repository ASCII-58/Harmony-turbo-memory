---
title: '@ohos.app.ability.PhotoEditorExtensionAbility (支持图片编辑能力的ExtensionAbility组件)-Stage模型能力的接口-ArkTS
  API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-photoeditorextensionability
generated: '2025-10-18 00:24:03'
---

PhotoEditorExtensionAbility继承自[ExtensionAbility](js-apis-app-ability-extensionability.md)，开发者可通过PhotoEditorExtensionAbility实现图片编辑扩展页面。应用通过[startAbilityByType](js-apis-inner-application-uiabilitycontext.md#startability)拉起图片编辑类应用扩展面板后，由用户在面板上选择实现了PhotoEditorExtensionAbility的图片编辑扩展页面并拉起该页面。

说明

本模块首批接口从API version 12 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在Stage模型下使用。

## 实现效果

支持设备PhonePC/2in1TabletTVWearable

下图为通过PhotoEditorExtensionAbility实现的图片编辑扩展页面示意图，页面的布局与功能可以根据实际需要开发。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163751.79546939636278104058540132109417:50001231000000:2800:9B5AD95DDD2DDA97C0D521BAB473D4153F785D8383965AFAFC93771F97109465.png)

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { PhotoEditorExtensionAbility }
from '@kit.AbilityKit';
```

## PhotoEditorExtensionAbility

支持设备PhonePC/2in1TabletTVWearable

### 属性

支持设备PhonePC/2in1TabletTV

**系统能力：** SystemCapability.Ability.AppExtension.PhotoEditorExtension

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| context | [PhotoEditorExtensionContext](js-apis-app-ability-photoeditorextensioncontext.md) | 否 | 否 | PhotoEditorExtensionAbility的上下文，提供保存图片能力。 |

### onCreate

支持设备PhonePC/2in1TabletTV

onCreate(): void

当PhotoEditorExtensionAbility创建时，系统会触发该回调，开发者可以在该回调内执行初始化业务逻辑操作。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Ability.AppExtension.PhotoEditorExtension

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';

3. const TAG: string = '[testTag] ExamplePhotoEditorAbility';

5. export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
6. onCreate() {
7. console.info(TAG, `onCreate`);
8. }
9. }
```

### onStartContentEditing

支持设备PhonePC/2in1TabletTV

onStartContentEditing(uri: string, want: Want, session: UIExtensionContentSession): void

当实现PhotoEditorExtensionAbility的图片编辑扩展界面内容对象创建时，系统会触发该回调，开发者可以在该回调内执行读取原始图片、加载页面等操作。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Ability.AppExtension.PhotoEditorExtension

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uri | string | 是 | 待编辑的原始图片[uri](js-apis-file-fileuri.md)，格式为file://<bundleName>/<sandboxPath>。 |
| want | [Want](js-apis-app-ability-want.md) | 是 | 当前PhotoEditorExtensionAbility的Want类型信息，包括ability名称、bundle名称等。 |
| session | [UIExtensionContentSession](js-apis-app-ability-uiextensioncontentsession.md) | 是 | PhotoEditorExtensionAbility界面内容相关信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { PhotoEditorExtensionAbility, Want, UIExtensionContentSession } from '@kit.AbilityKit';

3. const TAG: string = '[testTag] ExamplePhotoEditorAbility';

5. export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
6. onStartContentEditing(uri: string, want: Want, session: UIExtensionContentSession) {
7. console.info(TAG, `onStartContentEditing want: ${JSON.stringify(want)}, uri: ${uri}`);
8. }
9. }
```

### onForeground

支持设备PhonePC/2in1TabletTVWearable

onForeground(): void

当PhotoEditorExtensionAbility从后台转到前台时，系统会触发该回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Ability.AbilityRuntime.AbilityCore

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';

3. const TAG: string = '[testTag] ExamplePhotoEditorAbility';

5. export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
6. onForeground() {
7. console.info(TAG, `onForeground`);
8. }
9. }
```

### onBackground

支持设备PhonePC/2in1TabletTVWearable

onBackground(): void

当PhotoEditorExtensionAbility从前台转到后台时，系统会触发该回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Ability.AbilityRuntime.AbilityCore

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';

3. const TAG: string = '[testTag] ExamplePhotoEditorAbility';

5. export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
6. onBackground() {
7. console.info(TAG, `onBackground`);
8. }
9. }
```

### onDestroy

支持设备PhonePC/2in1TabletTV

onDestroy(): void | Promise<void>

当PhotoEditorExtensionAbility被销毁时，系统会触发该回调。开发者可以在该生命周期中执行资源清理等相关操作。使用同步回调或Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Ability.AppExtension.PhotoEditorExtension

**返回值：**

| 类型 | 说明 |
| --- | --- |
| void | Promise<void> | 无返回结果或者无返回结果的Promise对象。 |

**示例：**

- 同步回调示例如下：

  收起

  自动换行

  深色代码主题

  复制

  ```typescript
  1. import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';

  3. const TAG: string = '[testTag] ExamplePhotoEditorAbility';

  5. export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
  6. onDestroy() {
  7. console.info(TAG, `onDestroy`);
  8. // 调用同步函数...
  9. }
  10. }
  ```
- Promise异步回调示例如下：

  收起

  自动换行

  深色代码主题

  复制

  ```typescript
  1. import { PhotoEditorExtensionAbility } from '@kit.AbilityKit';

  3. const TAG: string = '[testTag] ExamplePhotoEditorAbility';

  5. export default class ExamplePhotoEditorAbility extends PhotoEditorExtensionAbility {
  6. async onDestroy() {
  7. console.info(TAG, `onDestroy`);
  8. // 调用异步函数...
  9. }
  10. }
  ```
