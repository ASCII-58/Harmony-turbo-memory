---
title: 挂载卸载事件-组件变化事件-通用事件-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-show-hide
generated: '2025-10-18 04:32:01'
---

挂载卸载事件指组件从组件树上挂载、卸载时触发的事件。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## onAttach12+

支持设备PhonePC/2in1TabletTVWearable

onAttach(callback: Callback<void>): T

组件挂载到组件树时触发此回调。

说明

回调在组件布局渲染前调用。

不允许在回调中对组件树进行变更，例如启动动画或使用if-else变更组件树结构。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<void> | 是 | onAttach事件的回调函数，表示组件已经挂载至组件树。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onDetach12+

支持设备PhonePC/2in1TabletTVWearable

onDetach(callback: Callback<void>): T

组件从组件树卸载时触发此回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<void> | 是 | onDetach事件的回调函数，表示组件已经从组件树卸载。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onAppear

支持设备PhonePC/2in1TabletTVWearable

onAppear(event: () => void): T

组件挂载显示后触发此回调。

说明

回调的调用时机有可能发生在组件布局渲染后。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | () => void | 是 | onAppear事件的回调函数，表示组件已挂载显示。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onDisAppear

支持设备PhonePC/2in1TabletTVWearable

onDisAppear(event: () => void): T

组件从组件树卸载消失时触发此回调。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | () => void | 是 | onDisAppear事件的回调函数，表示组件已卸载消失。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例通过按钮控制组件的挂载和卸载，触发onAttach和onDetach事件。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { promptAction } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct AppearExample {
7. @State isShow: boolean = true;
8. @State changeAppear: string = '点我卸载挂载组件';
9. private myText: string = 'Text for onAppear';

11. build() {
12. Column() {
13. Button(this.changeAppear)
14. .onClick(() => {
15. this.isShow = !this.isShow
16. }).margin(15)
17. if (this.isShow) {
18. Text(this.myText).fontSize(26).fontWeight(FontWeight.Bold)
19. .onAttach(() => {
20. this.getUIContext().getPromptAction().showToast({
21. message: 'The text is shown',
22. duration: 2000,
23. bottom: 500
24. })
25. })
26. .onDetach(() => {
27. this.getUIContext().getPromptAction().showToast({
28. message: 'The text is hidden',
29. duration: 2000,
30. bottom: 500
31. })
32. })
33. }
34. }.padding(30).width('100%')
35. }
36. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163802.05676597011510276348607185067131:50001231000000:2800:AC7E8D3373FE9FCA9375D9C0928612FE49F65273CFBEC7B15227EB0DBFD4F2EE.gif)
