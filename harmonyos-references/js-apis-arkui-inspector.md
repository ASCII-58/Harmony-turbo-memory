---
title: '@ohos.arkui.inspector (布局回调)-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-inspector
generated: '2025-10-18 03:37:49'
---
提供注册组件布局和组件绘制送显完成回调通知的能力。

说明

本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { inspector } from '@kit.ArkUI';
```

## inspector.createComponentObserver(deprecated)

支持设备PhonePC/2in1TabletTVWearable

createComponentObserver(id: string): ComponentObserver

绑定指定组件，返回对应的监听句柄。

说明

- 从API version 18开始废弃，建议使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getUIInspector](arkts-apis-uicontext-uicontext.md#getuiinspector)方法获取[UIInspector](arkts-apis-uicontext-uiinspector.md)实例，再通过此实例调用替代方法[createComponentObserver](arkts-apis-uicontext-uiinspector.md#createcomponentobserver)。
- 从API version 10开始，可以通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getUIInspector](arkts-apis-uicontext-uicontext.md#getuiinspector)方法获取当前UI上下文关联的[UIInspector](arkts-apis-uicontext-uiinspector.md)对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型   | 必填 | 说明                                                                                                                                 |
| ------ | ------ | ---- | ------------------------------------------------------------------------------------------------------------------------------------ |
| id     | string | 是   | 指定组件id，该id通过通用属性[id](ts-universal-attributes-component-id.md#id)或者[key](ts-universal-attributes-component-id.md#key12)设置。 |

**返回值：**

| 类型                                                           | 说明                                               |
| -------------------------------------------------------------- | -------------------------------------------------- |
| [ComponentObserver](js-apis-arkui-inspector.md#componentobserver) | 组件回调事件监听句柄，用于注册和取消注册监听回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let listener:inspector.ComponentObserver = inspector.createComponentObserver('COMPONENT_ID');
//监听id为COMPONENT_ID的组件回调事件
```

## ComponentObserver

支持设备PhonePC/2in1TabletTVWearable

组件布局和组件绘制送显完成回调的句柄，包含了申请句柄时的首次查询结果。

### on('layout')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'layout', callback: () => void): void

通过句柄向对应的查询条件注册回调，当组件布局完成时会触发该回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名   | 类型       | 必填 | 说明                                             |
| -------- | ---------- | ---- | ------------------------------------------------ |
| type     | string     | 是   | 必须填写字符串'layout'。  layout: 组件布局完成。 |
| callback | () => void | 是   | 监听layout的回调。                               |

### off('layout')

支持设备PhonePC/2in1TabletTVWearable

off(type: 'layout', callback?: () => void): void

通过句柄向对应的查询条件取消注册回调，当组件布局完成时不再触发指定的回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名   | 类型       | 必填 | 说明                                                                                                                                                                               |
| -------- | ---------- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type     | string     | 是   | 必须填写字符串'layout'。  layout: 组件布局完成。                                                                                                                                   |
| callback | () => void | 否   | 需要取消注册的回调，如果参数缺省则取消注册该句柄下所有的回调。callback需要和[on(&#39;layout&#39;)](js-apis-arkui-inspector.md#onlayout)方法中的callback为相同对象时才能取消回调成功。 |

### on('draw')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'draw', callback: () => void): void

通过句柄向对应的查询条件注册回调，当组件绘制送显完成时会触发该回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名   | 类型       | 必填 | 说明                                             |
| -------- | ---------- | ---- | ------------------------------------------------ |
| type     | string     | 是   | 必须填写字符串'draw'。  draw: 组件绘制送显完成。 |
| callback | () => void | 是   | 监听draw的回调。                                 |

### off('draw')

支持设备PhonePC/2in1TabletTVWearable

off(type: 'draw', callback?: () => void): void

通过句柄向对应的查询条件取消注册回调，当组件绘制送显完成时不再触发指定的回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名   | 类型       | 必填 | 说明                                                                                                                                                                           |
| -------- | ---------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| type     | string     | 是   | 必须填写字符串'draw'。  draw: 组件绘制送显完成。                                                                                                                               |
| callback | () => void | 否   | 需要取消注册的回调，如果参数缺省则取消注册该句柄下所有的回调。callback需要和[on(&#39;draw&#39;)](js-apis-arkui-inspector.md#ondraw)方法中的callback为相同对象时才能取消回调成功。 |

### on('drawChildren')20+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'drawChildren', callback: Callback`<void>`): void

通过[ComponentObserver](js-apis-arkui-inspector.md#componentobserver)注册drawChildren事件回调方法，当组件的子组件绘制送显完成时会触发该回调方法。如果组件树中存在多个drawChildren事件回调，只会触发在最顶层的drawChildren事件回调。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名   | 类型               | 必填 | 说明                                                               |
| -------- | ------------------ | ---- | ------------------------------------------------------------------ |
| type     | string             | 是   | 必须填写字符串'drawChildren'。  drawChildren: 子组件绘制送显完成。 |
| callback | Callback`<void>` | 是   | 监听drawChildren的回调。                                           |

### off('drawChildren')20+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'drawChildren', callback?: Callback`<void>`): void

通过句柄向对应的查询条件取消注册回调，当组件绘制送显完成时不再触发指定的回调。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名   | 类型               | 必填 | 说明                                                                                                                                                                                                |
| -------- | ------------------ | ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| type     | string             | 是   | 必须填写字符串'drawChildren'。  drawChildren: 子组件绘制送显完成。                                                                                                                                  |
| callback | Callback`<void>` | 否   | 需要取消注册的回调，如果参数缺省则取消注册该句柄下所有的回调。callback需要和[on(&#39;drawChildren&#39;)20+](js-apis-arkui-inspector.md#ondrawchildren20)方法中的callback为相同对象时才能取消回调成功。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

以下示例展示了inspector注册组件布局和组件绘制送显完成回调通知能力的基本用法。

收起

自动换行

深色代码主题

复制

```typescript
1. import { inspector } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct ImageExample {
6. build() {
7. Column() {
8. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Start }) {
9. Row({ space: 5 }) {
10. Image($r('app.media.startIcon'))
11. .width(110)
12. .height(110)
13. .border({ width: 1 })
14. .id('IMAGE_ID')
15. }
16. }
17. }.height(320).width(360).padding({ right: 10, top: 10 })
18. }

20. listener: inspector.ComponentObserver = this.getUIContext().getUIInspector().createComponentObserver('IMAGE_ID')

22. aboutToAppear() {
23. let onLayoutComplete: () => void = (): void => {
24. // 根据需要补充实现代码
25. }
26. let onDrawComplete: () => void = (): void => {
27. // 根据需要补充实现代码
28. }
29. let onDrawChildrenComplete: () => void = (): void => {
30. // 根据需要补充实现代码
31. }
32. // 绑定当前js实例
33. let FuncLayout = onLayoutComplete
34. let FuncDraw = onDrawComplete
35. let FuncDrawChildren = onDrawChildrenComplete
36. let OffFuncLayout = onLayoutComplete
37. let OffFuncDraw = onDrawComplete
38. let OffFuncDrawChildren = onDrawChildrenComplete

40. this.listener.on('layout', FuncLayout)
41. this.listener.on('draw', FuncDraw)
42. this.listener.on('drawChildren', FuncDrawChildren)

44. // 通过句柄向对应的查询条件取消注册回调，由开发者自行决定在何时调用
45. // this.listener.off('layout', OffFuncLayout)
46. // this.listener.off('draw', OffFuncDraw)
47. // this.listener.off('drawChildren', OffFuncDrawChildren)
48. }
49. }
```
