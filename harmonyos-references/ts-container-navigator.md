---
title: Navigator-已停止维护的组件与接口-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-navigator
generated: '2025-10-18 07:21:27'
---

路由容器组件，提供路由跳转能力。

说明

从API version 13开始，该组件不再维护，推荐使用组件[Navigation](ts-basic-components-navigation.md)进行页面路由。

该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

可以包含子组件。

## 接口

支持设备PhonePC/2in1TabletTVWearable

Navigator(value?: {target: string, type?: NavigationType})

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| target | string | 是 | 指定跳转目标页面的路径。 |
| type | [NavigationType](ts-container-navigator.md#navigationtype枚举说明) | 否 | 指定路由方式。  默认值：NavigationType.Push |

## NavigationType枚举说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Push | 1 | 跳转到应用内的指定页面。 |
| Replace | 2 | 用应用内的某个页面替换当前页面，并销毁被替换的页面。 |
| Back | 3 | 返回到指定的页面。指定的页面不存在栈中时不响应。未传入指定的页面时返回上一页。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

### active

支持设备PhonePC/2in1TabletTVWearable

active(value: boolean)

设置当前路由组件是否处于激活状态，处于激活状态时，会生效相应的路由操作。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 路由组件是否处于激活状态。设置为true时，组件处于激活态。设置为false时，组件不处于激活态。 |

### params

支持设备PhonePC/2in1TabletTVWearable

params(value: object)

设置跳转时传递到目标页面的数据。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | object | 是 | 跳转时要同时传递到目标页面的数据，可在目标页面使用[router.getParams()](js-apis-router.md#routergetparamsdeprecated)获得。 |

### target

支持设备PhonePC/2in1TabletTVWearable

target(value: string)

设置跳转目标页面的路径。目标页面需加入main_pages.json文件中。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | string | 是 | 转目标页面的路径。 |

### type

支持设备PhonePC/2in1TabletTVWearable

type(value: NavigationType)

设置路由跳转方式。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [NavigationType](ts-container-navigator.md#navigationtype枚举说明) | 是 | 路由跳转方式。  默认值：NavigationType.Push |

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. // Navigator.ets
2. @Entry
3. @Component
4. struct NavigatorExample {
5. @State active: boolean = false
6. @State name: NameObject = { name: 'news' }

8. build() {
9. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Start, justifyContent: FlexAlign.SpaceBetween }) {
10. Navigator({ target: 'pages/container/navigator/Detail', type: NavigationType.Push }) {
11. Text('Go to ' + this.name.name + ' page')
12. .width('100%').textAlign(TextAlign.Center)
13. }.params(new TextObject(this.name)) // 传参数到Detail页面

15. Navigator() {
16. Text('Back to previous page').width('100%').textAlign(TextAlign.Center)
17. }.active(this.active)
18. .onClick(() => {
19. this.active = true
20. })
21. }.height(150).width(350).padding(35)
22. }
23. }

25. interface NameObject {
26. name: string;
27. }

29. class TextObject {
30. text: NameObject;

32. constructor(text: NameObject) {
33. this.text = text;
34. }
35. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. // Detail.ets
2. @Entry
3. @Component
4. struct DetailExample {
5. // 接收Navigator.ets的传参
6. params: Record<string, NameObject> = this.getUIContext().getRouter().getParams() as Record<string, NameObject>
7. @State name: NameObject = this.params.text

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Start, justifyContent: FlexAlign.SpaceBetween }) {
11. Navigator({ target: 'pages/container/navigator/Back', type: NavigationType.Push }) {
12. Text('Go to back page').width('100%').height(20)
13. }

15. Text('This is ' + this.name.name + ' page')
16. .width('100%').textAlign(TextAlign.Center)
17. }
18. .width('100%').height(200).padding({ left: 35, right: 35, top: 35 })
19. }
20. }

22. interface NameObject {
23. name: string;
24. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. // Back.ets
2. @Entry
3. @Component
4. struct BackExample {
5. build() {
6. Column() {
7. Navigator({ target: 'pages/container/navigator/Navigator', type: NavigationType.Back }) {
8. Text('Return to Navigator Page').width('100%').textAlign(TextAlign.Center)
9. }
10. }.width('100%').height(200).padding({ left: 35, right: 35, top: 35 })
11. }
12. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163551.35755979787444372082015991343870:50001231000000:2800:0D48C5B34B2C166C740461FA894ACDDDBDC398C0BABDED999A940F1F7CBC6F69.gif)
