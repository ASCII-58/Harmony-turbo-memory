---
title: 绑定手势方法-绑定手势-手势处理-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-gesture-settings
generated: '2025-10-18 05:10:46'
---

为组件绑定不同类型的手势事件，并设置事件的响应方法。

说明

从API Version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

可以通过gesture、priorityGesture和parallelGesture给组件绑定手势识别，手势识别成功后可以通过事件回调通知组件。可以通过[触摸热区](ts-universal-attributes-touch-target.md)指定可识别手势的区域。gesture、priorityGesture和parallelGesture当前不支持使用三目运算符（条件? 表达式1 : 表达式2）切换手势绑定。

## gesture

支持设备PhonePC/2in1TabletTVWearable

gesture(gesture: GestureType, mask?: GestureMask): T

绑定手势。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| gesture | [GestureType](ts-gesture-common.md#gesturetype11-1) | 是 | 绑定的手势类型。 |
| mask | [GestureMask](ts-gesture-common.md#gesturemask枚举说明) | 否 | 事件响应设置。  默认值：GestureMask.Normal |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## priorityGesture

支持设备PhonePC/2in1TabletTVWearable

priorityGesture(gesture: GestureType, mask?: GestureMask): T

绑定优先识别手势。

1. 默认情况下，子组件优先识别通过gesture绑定的手势，当父组件配置priorityGesture时，父组件优先识别priorityGesture绑定的手势。
2. 绑定长按手势时，设置触发长按的最短时间小的组件会优先响应，会忽略priorityGesture设置。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| gesture | [GestureType](ts-gesture-common.md#gesturetype11-1) | 是 | 绑定的手势对象。 |
| mask | [GestureMask](ts-gesture-common.md#gesturemask枚举说明) | 否 | 事件响应设置。  默认值：GestureMask.Normal |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## parallelGesture

支持设备PhonePC/2in1TabletTVWearable

parallelGesture(gesture: GestureType, mask?: GestureMask): T

绑定可与子组件手势同时触发的手势。手势事件为非冒泡事件。父组件设置parallelGesture时，父子组件相同的手势事件都可以触发，实现类似冒泡效果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| gesture | [GestureType](ts-gesture-common.md#gesturetype11-1) | 是 | 绑定的手势对象。 |
| mask | [GestureMask](ts-gesture-common.md#gesturemask枚举说明) | 否 | 事件响应设置。  默认值：GestureMask.Normal |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## SourceType枚举说明8+

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Unknown | - | 未知设备。 |
| Mouse | - | 鼠标。 |
| TouchScreen | - | 触摸屏。 |

## SourceTool枚举说明9+

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Unknown | - | 未知输入源。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Finger | - | 手指输入。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Pen | - | 手写笔输入。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| MOUSE12+ | - | 鼠标输入。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| TOUCHPAD12+ | - | 触控板输入。触控板单指输入被视为鼠标输入操作。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| JOYSTICK12+ | - | 手柄输入。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1(父组件优先识别手势和父子组件同时触发手势)

该示例通过配置priorityGesture和parallelGesture分别实现了父组件优先识别手势和父子组件同时触发手势。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct GestureSettingsExample {
5. @State priorityTestValue: string = ''
6. @State parallelTestValue: string = ''

8. build() {
9. Column() {
10. Column() {
11. Text('TapGesture:' + this.priorityTestValue).fontSize(28)
12. .gesture(
13. TapGesture()
14. .onAction((event: GestureEvent) => {
15. this.priorityTestValue += '\nText'
16. }))
17. }
18. .height(200)
19. .width(250)
20. .padding(20)
21. .margin(20)
22. .border({ width: 3 })
23. // 设置为priorityGesture时，点击文本会忽略Text组件的TapGesture手势事件，优先识别父组件Column的TapGesture手势事件
24. .priorityGesture(
25. TapGesture()
26. .onAction((event: GestureEvent) => {
27. this.priorityTestValue += '\nColumn'
28. }), GestureMask.IgnoreInternal)

30. Column() {
31. Text('TapGesture:' + this.parallelTestValue).fontSize(28)
32. .gesture(
33. TapGesture()
34. .onAction((event: GestureEvent) => {
35. this.parallelTestValue += '\nText'
36. }))
37. }
38. .height(200)
39. .width(250)
40. .padding(20)
41. .margin(20)
42. .border({ width: 3 })
43. // 设置为parallelGesture时，点击文本会同时触发子组件Text与父组件Column的TapGesture手势事件
44. .parallelGesture(
45. TapGesture()
46. .onAction((event: GestureEvent) => {
47. this.parallelTestValue += '\nColumn'
48. }), GestureMask.Normal)
49. }
50. }
51. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163806.72594475310176242228892996660602:50001231000000:2800:7DB385C794AE5D9A53E5C042C4D42F31320A6FD74F1B8A3C1CC4ACE6C036D63D.gif)

### 示例2（实时监测参与滑动手势的有效触点数量）

该示例通过配置fingerInfos实时监测参与滑动手势的有效触点数量

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component

5. struct PanGestureWithFingerCount {
6. @State offsetX: number = 0
7. @State offsetY: number = 0
8. @State positionX: number = 0
9. @State positionY: number = 0
10. @State fingerCount: number = 0  //用于记录参与手势的触点数量

12. private panOption: PanGestureOptions = new PanGestureOptions({
13. direction: PanDirection.All,
14. fingers: 1
15. })

17. build() {
18. Column() {
19. // 显示当前有效触点数量
20. Text(`触点数量: ${this.fingerCount}`)
21. .fontSize(20)
22. .margin(10)

24. Column() {
25. Text('PanGesture offset:\nX: ' + this.offsetX + '\n' + 'Y: ' + this.offsetY)
26. }
27. .height(200)
28. .width(300)
29. .padding(20)
30. .border({ width: 3 })
31. .margin(50)
32. .translate({ x: this.offsetX, y: this.offsetY, z: 0 })
33. .gesture(
34. PanGesture(this.panOption)
35. .onActionStart((event: GestureEvent) => {
36. console.info('Pan start')
37. this.fingerCount = event.fingerInfos?.length || 0  // 记录触点数量
38. })
39. .onActionUpdate((event: GestureEvent) => {
40. if (event) {
41. console.info('fingerInfos',JSON.stringify(event.fingerInfos))
42. this.offsetX = this.positionX + event.offsetX
43. this.offsetY = this.positionY + event.offsetY
44. this.fingerCount = event.fingerInfos?.length || 0  // 更新触点数量,记录下参与当前手势的有效触点的数量
45. }
46. })
47. .onActionEnd((event: GestureEvent) => {
48. this.positionX = this.offsetX
49. this.positionY = this.offsetY
50. this.fingerCount = 0  // 触点离开触摸区域后归零
51. console.info('Pan end')
52. })
53. .onActionCancel(() => {
54. this.fingerCount = 0  // 手势取消后归零
55. })
56. )

58. Button('切换为双指滑动')
59. .onClick(() => {
60. this.panOption.setFingers(2)
61. })
62. }
63. }
64. }
```
