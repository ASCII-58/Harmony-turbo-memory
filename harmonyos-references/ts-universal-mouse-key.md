---
title: 鼠标事件-基础输入事件-通用事件-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-mouse-key
generated: '2025-10-18 04:22:12'
---

在鼠标的单个动作触发多个事件时，事件的顺序是固定的，鼠标事件默认透传。

说明

- 从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 目前仅支持通过外接鼠标触发。

## onMouse

支持设备PhonePC/2in1TabletTVWearable

onMouse(event: (event: MouseEvent) => void): T

当前组件被鼠标按键点击时或者鼠标在组件上悬浮移动时，触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | (event: [MouseEvent](ts-universal-mouse-key.md#mouseevent对象说明)) => void | 是 | 返回触发事件时的时间戳、鼠标按键、动作、鼠标位置在整个屏幕上的坐标和相对于当前组件的坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## MouseEvent对象说明

支持设备PhonePC/2in1TabletTVWearable

继承于[BaseEvent](ts-gesture-customize-judge.md#baseevent8)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x | number | 否 | 否 | 鼠标位置相对于当前组件左上角的x轴坐标。  单位：vp  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| y | number | 否 | 否 | 鼠标位置相对于当前组件左上角的y轴坐标。  单位：vp  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| button | [MouseButton](ts-appendix-enums.md#mousebutton8) | 否 | 否 | 鼠标按键。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| action | [MouseAction](ts-appendix-enums.md#mouseaction8) | 否 | 否 | 鼠标动作。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| stopPropagation | () => void | 否 | 否 | 阻塞[事件冒泡](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-basic-principles#事件冒泡)。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| windowX10+ | number | 否 | 否 | 鼠标位置相对于应用窗口左上角的x轴坐标。  单位：vp  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| windowY10+ | number | 否 | 否 | 鼠标位置相对于应用窗口左上角的y轴坐标。  单位：vp  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| displayX10+ | number | 否 | 否 | 鼠标位置相对于应用屏幕左上角的x轴坐标。  单位：vp  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| displayY10+ | number | 否 | 否 | 鼠标位置相对于应用屏幕左上角的y轴坐标。  单位：vp  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| screenX(deprecated) | number | 否 | 否 | 鼠标位置相对于应用窗口左上角的x轴坐标。  单位：vp  从API version 10开始不再维护，建议使用windowX代替。 |
| screenY(deprecated) | number | 否 | 否 | 鼠标位置相对于应用窗口左上角的y轴坐标。  单位：vp  从API version 10开始不再维护，建议使用windowY代替。 |
| rawDeltaX15+ | number | 否 | 是 | 相对于先前上报的鼠标指针位置的X轴偏移量。当鼠标指针处于屏幕边缘时，该值可能小于两次上报的X坐标之差。  单位：vp  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| rawDeltaY15+ | number | 否 | 是 | 相对于先前上报的鼠标指针位置的Y轴偏移量。  单位：vp  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| pressedButtons15+ | MouseButton[] | 否 | 是 | 所有鼠标上按着的按钮集合。  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| globalDisplayX20+ | number | 否 | 是 | 鼠标位置相对于全局屏幕的左上角的X坐标。  单位：vp  取值范围：[0, +∞)  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| globalDisplayY20+ | number | 否 | 是 | 鼠标位置相对于全局屏幕的左上角的Y坐标。  单位：vp  取值范围：[0, +∞)  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例通过按钮设置了鼠标事件，通过鼠标点击按钮可以触发onMouse事件，获取鼠标事件相关参数。

鼠标滚轮的处理请参考[轴事件示例](ts-universal-events-axis.md#示例)。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct MouseEventExample {
5. @State hoverText: string = 'no hover';
6. @State mouseText: string = '';
7. @State action: string = '';
8. @State mouseBtn: string = '';
9. @State color: Color = Color.Blue;

11. build() {
12. Column({ space: 20 }) {
13. Button(this.hoverText)
14. .width(180).height(80)
15. .backgroundColor(this.color)
16. .onHover((isHover: boolean, event: HoverEvent) => {
17. // 通过onHover事件动态修改按钮在是否有鼠标悬浮时的文本内容与背景颜色
18. if (isHover) {
19. this.hoverText = 'hover';
20. this.color = Color.Pink;
21. } else {
22. this.hoverText = 'no hover';
23. this.color = Color.Blue;
24. }
25. })
26. Button('onMouse')
27. .width(180).height(80)
28. .onMouse((event: MouseEvent): void => {
29. if (event) {
30. switch (event.button) {
31. case MouseButton.None:
32. this.mouseBtn = 'None';
33. break;
34. case MouseButton.Left:
35. this.mouseBtn = 'Left';
36. break;
37. case MouseButton.Right:
38. this.mouseBtn = 'Right';
39. break;
40. case MouseButton.Back:
41. this.mouseBtn = 'Back';
42. break;
43. case MouseButton.Forward:
44. this.mouseBtn = 'Forward';
45. break;
46. case MouseButton.Middle:
47. this.mouseBtn = 'Middle';
48. break;
49. }
50. switch (event.action) {
51. case MouseAction.Hover:
52. this.action = 'Hover';
53. break;
54. case MouseAction.Press:
55. this.action = 'Press';
56. break;
57. case MouseAction.Move:
58. this.action = 'Move';
59. break;
60. case MouseAction.Release:
61. this.action = 'Release';
62. break;
63. }
64. this.mouseText = 'onMouse:\nButton = ' + this.mouseBtn +
65. '\nAction = ' + this.action + '\nXY=(' + event.x + ',' + event.y + ')' +
66. '\nwindowXY=(' + event.windowX + ',' + event.windowY + ')' +
67. '\ntargetDisplayId = ' + event.targetDisplayId +
68. '\nrawDeltaX = ' + event.rawDeltaX +
69. '\nrawDeltaY = ' + event.rawDeltaY +
70. '\nlength = ' + event.pressedButtons?.length;
71. }
72. })
73. Text(this.mouseText)
74. }.padding({ top: 30 }).width('100%')
75. }
76. }
```

示意图：

鼠标点击时：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163812.89943547156044251663962379986185:50001231000000:2800:D23BBA39A5A577F0209D64F90FBCFE3E6C5888D51124A52F94437E957EED86F4.gif)
