---
title: EmbeddedComponent-渲染绘制-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-embedded-component
generated: '2025-10-18 06:24:06'
---

EmbeddedComponent用于支持在当前页面嵌入本应用内其他[EmbeddedUIExtensionAbility](js-apis-app-ability-embeddeduiextensionability.md)提供的UI。EmbeddedUIExtensionAbility在独立进程中运行，完成页面布局和渲染。

通常用于有进程隔离诉求的模块化开发场景。

说明

该组件从API Version 12开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 使用约束

支持设备PhonePC/2in1TabletTVWearable

EmbeddedComponent仅支持在拥有多进程权限的设备上使用。

EmbeddedComponent只能在UIAbility中使用，且被拉起的EmbeddedUIExtensionAbility需与UIAbility属于同一应用。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 接口

支持设备PhonePC/2in1TabletTVWearable

EmbeddedComponent(loader: Want, type: EmbeddedType)

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| loader | [Want](js-apis-app-ability-want.md) | 是 | 要加载的EmbeddedUIExtensionAbility。 |
| type | [EmbeddedType](ts-appendix-enums.md#embeddedtype12) | 是 | 提供方的类型。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

支持[通用属性](ts-component-general-attributes.md)。

说明

EmbeddedComponent组件宽高默认值和最小值均为10vp, 不支持如下与宽高相关的属性："constraintSize"、"aspectRatio"、"layoutWeight"、"flexBasis"、"flexGrow"和"flexShrink"。

## 事件

支持设备PhonePC/2in1TabletTVWearable

与屏幕坐标相关的事件信息会基于EmbeddedComponent的位置宽高进行坐标转换后传递给被拉起的EmbeddedUIExtensionAbility处理。

不支持[点击](ts-universal-events-click.md)等通用事件。仅支持以下事件：

### onTerminated

支持设备PhonePC/2in1TabletTVWearable

onTerminated(callback: Callback<TerminationInfo>)

被拉起的EmbeddedUIExtensionAbility通过调用terminateSelfWithResult或者terminateSelf正常退出时，触发本回调函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](js-apis-base.md#callback)<[TerminationInfo](ts-container-embedded-component.md#terminationinfo)> | 是 | 回调函数，入参用于接收EmbeddedUIExtensionAbility的返回结果，类型为[TerminationInfo](ts-container-embedded-component.md#terminationinfo)。 |

说明

- 若EmbeddedUIExtensionAbility通过调用terminateSelfWithResult退出，其携带的信息会传给回调函数的入参；
- 若EmbeddedUIExtensionAbility通过调用terminateSelf退出，上述回调函数的入参中，"code"取默认值"0"，"want"为"undefined"。

### onError

支持设备PhonePC/2in1TabletTVWearable

onError(callback: ErrorCallback)

被拉起的EmbeddedUIExtensionAbility在运行过程中发生异常时触发本回调。可通过回调参数中的code、name和message获取错误信息并做处理，业务错误码详细介绍请参见[UIExtension错误码](errorcode-uiextension.md)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [ErrorCallback](js-apis-base.md#errorcallback) | 是 | 回调函数，入参用于接收异常信息，类型为[BusinessError](js-apis-base.md#businesserror)，可通过参数中的code、name和message获取错误信息并做处理。 |

说明

如下情形会触发本回调：

- 通知提供方拉起EmbeddedUIExtensionAbility失败。
- 通知提供方EmbeddedUIExtensionAbility切后台失败。
- 通知提供方销毁EmbeddedUIExtensionAbility失败。
- 提供方EmbeddedUIExtensionAbility异常退出。
- 在EmbeddedUIExtensionAbility中嵌套使用EmbeddedComponent。

## TerminationInfo

支持设备PhonePC/2in1TabletTVWearable

用于表示被拉起的EmbeddedUIExtensionAbility的返回结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| code | number | 否 | 否 | 被拉起EmbeddedUIExtensionAbility退出时返回的结果码，返回的结果码由terminateSelfWithResult或者terminateSelf被调用时传入的数据决定。 |
| want | [Want](js-apis-app-ability-want.md) | 否 | 是 | 被拉起EmbeddedUIExtensionAbility退出时返回的数据。 |

## 示例（加载EmbeddedComponent）

支持设备PhonePC/2in1TabletTVWearable

本示例展示EmbeddedComponent组件和EmbeddedUIExtensionAbility的基础使用方式，示例应用的bundleName为"com.example.embeddeddemo", 同应用下被拉起的EmbeddedUIExtensionAbility为"ExampleEmbeddedAbility"。本示例仅支持在拥有多进程权限的设备上运行，如2in1。

- 示例应用中的EntryAbility(UIAbility)加载首页文件ets/pages/Index.ets，其中内容如下：

  收起

  自动换行

  深色代码主题

  复制

  ```typescript
  1. import { Want } from '@kit.AbilityKit';

  3. @Entry
  4. @Component
  5. struct Index {
  6. @State message: string = 'Message: ';
  7. private want: Want = {
  8. bundleName: "com.example.embeddeddemo",
  9. abilityName: "ExampleEmbeddedAbility",
  10. };

  12. build() {
  13. Row() {
  14. Column() {
  15. Text(this.message).fontSize(30)
  16. EmbeddedComponent(this.want, EmbeddedType.EMBEDDED_UI_EXTENSION)
  17. .width('100%')
  18. .height('90%')
  19. .onTerminated((info) => {
  20. // 点击extension页面内的terminateSelfWithResult按钮后触发onTerminated回调，文本框显示如下信息
  21. this.message = 'Termination: code = ' + info.code + ', want = ' + JSON.stringify(info.want);
  22. })
  23. .onError((error) => {
  24. // 失败或异常触发onError回调，文本框显示如下报错内容
  25. this.message = 'Error: code = ' + error.code;
  26. })
  27. }
  28. .width('100%')
  29. }
  30. .height('100%')
  31. }
  32. }
  ```
- EmbeddedComponent拉起的ExampleEmbeddedAbility(EmbeddedUIExtensionAbility)在ets/extensionAbility/ExampleEmbeddedAbility.ets文件中实现，内容如下：

  收起

  自动换行

  深色代码主题

  复制

  ```typescript
  1. import { EmbeddedUIExtensionAbility, UIExtensionContentSession, Want } from '@kit.AbilityKit';

  3. const TAG: string = '[ExampleEmbeddedAbility]';

  5. export default class ExampleEmbeddedAbility extends EmbeddedUIExtensionAbility {
  6. onCreate() {
  7. console.info(TAG, `onCreate`);
  8. }

  10. onForeground() {
  11. console.info(TAG, `onForeground`);
  12. }

  14. onBackground() {
  15. console.info(TAG, `onBackground`);
  16. }

  18. onDestroy() {
  19. console.info(TAG, `onDestroy`);
  20. }

  22. onSessionCreate(want: Want, session: UIExtensionContentSession) {
  23. console.info(TAG, `onSessionCreate, want: ${JSON.stringify(want)}`);
  24. let param: Record<string, UIExtensionContentSession> = {
  25. 'session': session
  26. };
  27. let storage: LocalStorage = new LocalStorage(param);
  28. // 加载pages/extension.ets页面内容
  29. session.loadContent('pages/extension', storage);
  30. }

  32. onSessionDestroy(session: UIExtensionContentSession) {
  33. console.info(TAG, `onSessionDestroy`);
  34. }
  35. }
  ```
- ExampleEmbeddedAbility(EmbeddedUIExtensionAbility)的入口页面文件ets/pages/extension.ets内容如下，同时需要在resources/base/profile/main_pages.json文件中配置该页面路径：

  收起

  自动换行

  深色代码主题

  复制

  ```typescript
  1. import { UIExtensionContentSession } from '@kit.AbilityKit';

  3. let storage = new LocalStorage();

  5. @Entry(storage)
  6. @Component
  7. struct Extension {
  8. @State message: string = 'EmbeddedUIExtensionAbility Index';
  9. private session: UIExtensionContentSession | undefined = storage.get<UIExtensionContentSession>('session');

  11. build() {
  12. Column() {
  13. Text(this.message)
  14. .fontSize(20)
  15. .fontWeight(FontWeight.Bold)
  16. Button("terminateSelfWithResult").fontSize(20).onClick(() => {
  17. // 点击按钮后调用terminateSelfWithResult退出
  18. this.session?.terminateSelfWithResult({
  19. resultCode: 1,
  20. want: {
  21. bundleName: "com.example.embeddeddemo",
  22. abilityName: "ExampleEmbeddedAbility",
  23. }
  24. });
  25. })
  26. }.width('100%').height('100%')
  27. }
  28. }
  ```
- 在module.json5配置文件的"extensionAbilities"标签下增加ExampleEmbeddedAbility配置，其type类型为embeddedUI，具体内容如下：

  收起

  自动换行

  深色代码主题

  复制

  ```json
  1. {
  2. "name": "ExampleEmbeddedAbility",
  3. "srcEntry": "./ets/extensionAbility/ExampleEmbeddedAbility.ets",
  4. "type": "embeddedUI"
  5. }
  ```
