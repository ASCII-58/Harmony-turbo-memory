---
title: 无障碍悬浮事件-无障碍相关-通用事件-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-accessibility-hover-event
generated: '2025-10-18 04:30:55'
---

在开启无障碍模式后，Touch事件会转换为无障碍悬浮事件。

说明

- 从API version 12开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 目前仅支持通过开启无障碍模式触发。

## onAccessibilityHover

支持设备PhonePC/2in1TabletTVWearable

onAccessibilityHover(callback: AccessibilityCallback): T

开启无障碍模式后，单指触摸绑定该回调的组件时触发该回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [AccessibilityCallback](ts-universal-accessibility-hover-event.md#accessibilitycallback) | 是 | 提供开启无障碍模式后的无障碍悬浮回调事件，当开启无障碍模式后，单指触摸绑定该回调的组件时触发该回调。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## AccessibilityCallback

支持设备PhonePC/2in1TabletTVWearable

type AccessibilityCallback = (isHover: boolean, event: AccessibilityHoverEvent) => void

提供开启无障碍模式后的无障碍悬浮回调事件类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isHover | boolean | 是 | 表示开启无障碍模式后，手指在组件上触发由Touch事件转换成的无障碍悬浮事件，手指进入时为true，退出时为false。 |
| event | [AccessibilityHoverEvent](ts-universal-accessibility-hover-event.md#accessibilityhoverevent对象说明) | 是 | 获得AccessibilityHoverEvent对象。 |

## AccessibilityHoverEvent对象说明

支持设备PhonePC/2in1TabletTVWearable

继承于[BaseEvent](ts-gesture-customize-judge.md#baseevent8)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | [AccessibilityHoverType](ts-appendix-enums.md#accessibilityhovertype12) | 否 | 否 | 无障碍悬浮动作。 |
| x | number | 否 | 否 | 手指位置相对于当前组件左上角的x轴坐标。  单位：vp |
| y | number | 否 | 否 | 手指位置相对于当前组件左上角的y轴坐标。  单位：vp |
| windowX | number | 否 | 否 | 手指位置相对于应用窗口左上角的x轴坐标。  单位：vp |
| windowY | number | 否 | 否 | 手指位置相对于应用窗口左上角的y轴坐标。  单位：vp |
| displayX | number | 否 | 否 | 手指位置相对于应用屏幕左上角的x轴坐标。  单位：vp |
| displayY | number | 否 | 否 | 手指位置相对于应用屏幕左上角的y轴坐标。  单位：vp |
| globalDisplayX20+ | number | 否 | 是 | 手指位置相对于全局屏幕的左上角的X坐标。  单位：vp  取值范围：[0, +∞)  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| globalDisplayY20+ | number | 否 | 是 | 手指位置相对于全局屏幕的左上角的Y坐标。  单位：vp  取值范围：[0, +∞)  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## onAccessibilityHoverTransparent20+

支持设备PhonePC/2in1TabletTVWearable

onAccessibilityHoverTransparent(callback: AccessibilityTransparentCallback): T

当前触摸位置处于注册了回调接口的组件区域，但未能响应无障碍悬浮事件。仅支持手指触摸。不支持如下组件在触摸位置中的场景，包括[UIExtension](js-apis-arkui-uiextension.md)、[Web](arkts-basic-components-web.md)、[XComponent](ts-basic-components-xcomponent.md)与第三方UI框架对接。在上述场景下，该回调接口无法生效。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [AccessibilityTransparentCallback](ts-universal-accessibility-hover-event.md#accessibilitytransparentcallback20) | 是 | 提供开启无障碍模式后未能响应的用户输入的触摸事件，当开启无障碍模式后，单指触摸未能响应无障碍悬浮事件位置时触发该回调。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## AccessibilityTransparentCallback20+

支持设备PhonePC/2in1TabletTVWearable

type AccessibilityTransparentCallback = (event: TouchEvent) => void

提供开启无障碍模式后未能响应的用户输入的触摸事件。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [TouchEvent](ts-universal-events-touch.md#touchevent对象说明) | 是 | 原始touch事件。  **说明：** TouchEvent对象的触摸事件的类型[TouchType](ts-appendix-enums.md#touchtype)为四种无障碍悬浮事件类型中的一种，四种无障碍悬浮事件类型为HOVER_ENTER、HOVER_MOVE、HOVER_EXIT和HOVER_CANCEL。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1 (使用onAccessibilityHover事件)

该示例主要演示通过使用onAccessibilityHover事件，对无障碍模式下的按钮进行设置。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct OnAccessibilityHoverEventExample {
5. @State hoverText: string = 'no hover';
6. @State color: Color = Color.Blue;

8. build() {
9. Column({ space: 20 }) {
10. Button(this.hoverText)
11. .width(180).height(80)
12. .backgroundColor(this.color)
13. .onAccessibilityHover((isHover: boolean, event: AccessibilityHoverEvent) => {
14. // 通过onAccessibilityHover事件动态修改按钮在是否有鼠标悬浮时的文本内容与背景颜色
15. if (isHover) {
16. this.hoverText = 'hover';
17. this.color = Color.Pink;
18. } else {
19. this.hoverText = 'no hover';
20. this.color = Color.Blue;
21. }
22. })
23. }.padding({ top: 30 }).width('100%')
24. }
25. }
```

### 示例2 (捕获无法无障碍聚焦的组件的触摸事件)

该示例代码会在无障碍模式下捕获无法无障碍聚焦的组件的触摸事件，并将事件信息显示在组件下方的文本中。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct TestExample {
4. @State text: string = '';
5. @State eventType: string = '';

7. build() {
8. Column({ space: 50 }) {
9. Column() {
10. Button("Test Button")
11. .accessibilityLevel("no")
12. }.margin({ top: 20 })

14. Text(this.text)
15. }
16. .width('100%')
17. .height('100%')
18. .onAccessibilityHoverTransparent((event?: TouchEvent) => {
19. if (event) {
20. if (event.type === TouchType.HOVER_ENTER) {
21. this.eventType = 'HOVER_ENTER';
22. }
23. if (event.type === TouchType.HOVER_MOVE) {
24. this.eventType = 'HOVER_MOVE';
25. }
26. if (event.type === TouchType.HOVER_EXIT) {
27. this.eventType = 'HOVER_EXIT';
28. }
29. if (event.type === TouchType.HOVER_CANCEL) {
30. this.eventType = 'HOVER_CANCEL';
31. }
32. this.text = 'TouchType:' + this.eventType + '\nDistance between touch point and touch element:\nx: '
33. + event.touches[0].x + '\n' + 'y: ' + event.touches[0].y + '\nComponent globalPos:('
34. + event.target.area.globalPosition.x + ',' + event.target.area.globalPosition.y + ')\nwidth:'
35. + event.target.area.width + '\nheight:' + event.target.area.height;
36. }
37. })
38. }
39. }
```
