---
title: 焦点事件-交互响应事件-通用事件-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-focus-event
generated: '2025-10-18 04:26:34'
---

焦点事件指页面焦点在可获焦组件间移动时触发的事件，组件可使用焦点事件来处理相关逻辑。

说明

- 从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 不支持嵌套滚动组件场景按键走焦。
- 存在默认交互逻辑的组件例如[Button](ts-basic-components-button.md)、[TextInput](ts-basic-components-textinput.md)等，默认即为可获焦，[Text](ts-basic-components-text.md)、[Image](ts-basic-components-image.md)等组件默认状态为不可获焦，不可获焦状态下，无法触发焦点事件，需要设置[focusable](ts-universal-attributes-focus.md#focusable)属性为true才可触发。
- 对于有获焦能力的容器组件，例如[Stack](ts-container-stack.md)、[Row](ts-container-row.md)等，若不存在可获焦子组件，该容器组件不可获焦。为其配置onClick或是单指单击的Tap手势，且不显式配置focusable属性，该组件会隐式地成为可获焦组件。
- 焦点开发及组件获焦能力参考[焦点开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event)。

## onFocus

支持设备PhonePC/2in1TabletTVWearable

onFocus(event: () => void): T

当前组件获取焦点时触发的回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | () => void | 是 | onFocus的回调函数，表示组件已获焦。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onBlur

支持设备PhonePC/2in1TabletTVWearable

onBlur(event:() => void): T

当前组件失去焦点时触发的回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | () => void | 是 | onBlur的回调函数，表示组件已失焦。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例展示了组件获焦和失焦的情况，按钮获焦和失焦时会改变按钮的颜色。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct FocusEventExample {
5. @State oneButtonColor: string = '#0066FF'
6. @State twoButtonColor: string = '#87CEFA'
7. @State threeButtonColor: string = '#90EE90'

9. build() {
10. Column({ space: 20 }) {
11. // 通过外接键盘的上下键可以让焦点在三个按钮间移动，按钮获焦时颜色变化，失焦时变回原背景色
12. Button('First Button')
13. .backgroundColor(this.oneButtonColor)
14. .width(260)
15. .height(70)
16. .fontColor(Color.Black)
17. .focusable(true)
18. .onFocus(() => {
19. this.oneButtonColor = '#FFFFFF'
20. })
21. .onBlur(() => {
22. this.oneButtonColor = '#0066FF'
23. })
24. Button('Second Button')
25. .backgroundColor(this.twoButtonColor)
26. .width(260)
27. .height(70)
28. .fontColor(Color.Black)
29. .focusable(true)
30. .onFocus(() => {
31. this.twoButtonColor = '#FFFFFF'
32. })
33. .onBlur(() => {
34. this.twoButtonColor = '#87CEFA'
35. })
36. Button('Third Button')
37. .backgroundColor(this.threeButtonColor)
38. .width(260)
39. .height(70)
40. .fontColor(Color.Black)
41. .focusable(true)
42. .onFocus(() => {
43. this.threeButtonColor = '#FFFFFF'
44. })
45. .onBlur(() => {
46. this.threeButtonColor = '#90EE90'
47. })
48. }.width('100%').margin({ top: 20 })
49. }
50. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163833.33623805514009531671414856664053:50001231000000:2800:13F3FACEEFF213482291F45D5F59A133391AD07513145359E10A7189DC724547.png)
