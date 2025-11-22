---
title: 悬浮事件-交互响应事件-通用事件-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-hover
generated: '2025-10-18 04:27:07'
---

光标滑动或手写笔在屏幕上悬浮移动扫过组件时触发。

说明

- 从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 目前支持通过外接鼠标、手写笔以及触控板触发。

## onHover

支持设备PhonePC/2in1TabletTVWearable

onHover(event: (isHover: boolean, event: HoverEvent) => void): T

鼠标或手写笔进入或退出组件时，触发hover事件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | (isHover: boolean, event: [HoverEvent](ts-universal-events-hover.md#hoverevent10对象说明)) => void | 是 | 鼠标的状态信息。  event表示设置阻塞事件冒泡属性，并获取鼠标或手写笔悬浮的位置坐标，从API version 11开始支持。  isHover表示鼠标或手写笔是否悬浮在组件上，进入时为true， 离开时为false。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onHoverMove15+

支持设备PhonePC/2in1TabletTVWearable

onHoverMove(event: Callback<HoverEvent>): T

手写笔悬浮于组件上方时触发悬浮移动事件。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | Callback<[HoverEvent](ts-universal-events-hover.md#hoverevent10对象说明)> | 是 | 设置阻塞事件冒泡属性，并获取手写笔悬浮的位置坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## HoverEvent10+对象说明

支持设备PhonePC/2in1TabletTVWearable

继承于[BaseEvent](ts-gesture-customize-judge.md#baseevent8)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x15+ | number | 否 | 是 | 鼠标光标或手写笔位置相对于当前组件左上角的x轴坐标。  单位：vp  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| y15+ | number | 否 | 是 | 鼠标光标或手写笔位置相对于当前组件左上角的y轴坐标。  单位：vp  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| windowX15+ | number | 否 | 是 | 鼠标光标或手写笔位置相对于应用窗口左上角的x轴坐标。  单位：vp  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| windowY15+ | number | 否 | 是 | 鼠标光标或手写笔位置相对于应用窗口左上角的y轴坐标。  单位：vp  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| displayX15+ | number | 否 | 是 | 鼠标光标或手写笔位置相对于应用屏幕左上角的x轴坐标。  单位：vp  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| displayY15+ | number | 否 | 是 | 鼠标光标或手写笔位置相对于应用屏幕左上角的y轴坐标。  单位：vp  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| stopPropagation | () => void | 否 | 否 | 阻塞事件冒泡。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| globalDisplayX20+ | number | 否 | 是 | 鼠标光标或手写笔位置相对于全局屏幕的左上角的X坐标。  单位：vp  取值范围：[0, +∞)  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| globalDisplayY20+ | number | 否 | 是 | 鼠标光标或手写笔位置相对于全局屏幕的左上角的Y坐标。  单位：vp  取值范围：[0, +∞)  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（使用onHover）

该示例通过按钮设置了悬浮事件 onHover()，鼠标悬浮可触发onHover事件修改按钮颜色。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct HoverEventExample {
5. @State hoverText: string = 'no hover';
6. @State color: Color = Color.Blue;

8. build() {
9. Column({ space: 20 }) {
10. Button(this.hoverText, { type: ButtonType.Capsule })
11. .width(180).height(80)
12. .backgroundColor(this.color)
13. .onHover((isHover: boolean, event: HoverEvent) => {
14. // 通过onHover事件动态修改按钮在是否有鼠标或手写笔悬浮时的文本内容与背景颜色
15. // 通过event.sourceTool区分设备是鼠标还是手写笔
16. if (isHover) {
17. if (event.sourceTool == SourceTool.Pen) {
18. this.hoverText = 'pen hover';
19. this.color = Color.Pink;
20. } else if (event.sourceTool == SourceTool.MOUSE) {
21. this.hoverText = 'mouse hover';
22. this.color = Color.Red;
23. }
24. } else {
25. this.hoverText = 'no hover';
26. this.color = Color.Blue;
27. }
28. })
29. }.padding({ top: 30 }).width('100%')
30. }
31. }
```

示意图：

未悬浮时的文本内容与背景颜色：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163851.26546955457462277819276068756438:50001231000000:2800:D91A621B2EFFB1B187B6A021AEE7784B4F4C3D66C30E10683370109B9BA63911.png)

手写笔悬浮时改变文本内容与背景颜色：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163851.12440478173358267822988540271795:50001231000000:2800:5DD7D7BC542C63D58BD2AAE8E65B7B0941103B02E0B5D3C6BC9ED03CD484F5CE.png)

### 示例2（使用onHoverMove）

该示例设置了按钮的 onHoverMove() 事件。当手写笔悬浮在按钮时，UI界面会显示当前手写笔悬浮状的位置。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct OnHoverMoveEventExample {
5. @State hoverMoveText: string = '';

7. build() {
8. Column({ space: 20 }) {
9. Button('onHoverMove', { type: ButtonType.Capsule })
10. .width(180).height(80)
11. .onHoverMove((event: HoverEvent) => {
12. this.hoverMoveText = 'onHoverMove:\nXY = (' + event.x + ', ' + event.y + ')' +
13. '\nwindowXY = (' + event.windowX + ', ' + event.windowY + ')' +
14. '\ndisplayXY = (' + event.displayX + ', ' + event.displayY + ')';
15. })

17. Text(this.hoverMoveText)
18. }.padding({ top: 30 }).width('100%')
19. }
20. }
```

示意图：

手写悬浮在Button组件上时，UI不断刷新笔尖的位置信息：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163851.12294624503045937205273934842923:50001231000000:2800:3DB39AF3311C6DBF3986D2B11074245DA212547DC3052DCF40770C7DB0AF0277.png)
