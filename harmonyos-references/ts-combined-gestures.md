---
title: 组合手势-手势处理-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-combined-gestures
generated: '2025-10-18 05:16:13'
---

手势识别组合，即两种及以上手势组合为复合手势，支持顺序识别、并发识别和互斥识别。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 接口

支持设备PhonePC/2in1TabletTVWearable

GestureGroup(mode: GestureMode, ...gesture: GestureType[])

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mode | [GestureMode](ts-combined-gestures.md#gesturemode枚举说明) | 是 | 设置组合手势识别模式。  默认值：GestureMode.Sequence |
| gesture | [GestureType](ts-gesture-common.md#gesturetype11-1)[] | 否 | 设置一个或者多个基础手势类型时，这些手势会被识别为组合手势。若此参数不填则组合手势识别功能不生效。  **说明：**  当需要为一个组件同时添加单击和双击手势时，可在组合手势中添加两个[TapGesture](ts-basic-gestures-tapgesture.md)，需要双击手势在前，单击手势在后，否则不生效。 |

## GestureMode枚举说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Sequence | - | 顺序识别，根据注册顺序依次进行手势识别，直到所有手势识别成功。如果任一手势识别失败，则后续手势识别均无法完成。  在顺序识别手势组中，仅最后一个手势能响应onActionEnd事件。 |
| Parallel | - | 并发识别，注册的手势同时识别，直到所有手势识别结束，手势识别互相不影响。 |
| Exclusive | - | 互斥识别，注册的手势同时识别，若有一个手势识别成功，则结束手势识别，其他手势识别均失败。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### onCancel

支持设备PhonePC/2in1TabletTVWearable

onCancel(event: () => void)

手势识别成功，接收到触摸取消事件，触发回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | () => void | 是 | 手势事件回调函数。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例通过配置GestureGroup，实现了长按和拖动的组合手势顺序识别功能。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct GestureGroupExample {
5. @State count: number = 0;
6. @State offsetX: number = 0;
7. @State offsetY: number = 0;
8. @State positionX: number = 0;
9. @State positionY: number = 0;
10. @State borderStyles: BorderStyle = BorderStyle.Solid;

12. build() {
13. Column() {
14. Text('sequence gesture\n' + 'LongPress onAction:' + this.count + '\nPanGesture offset:\nX: ' + this.offsetX + '\n' + 'Y: ' + this.offsetY)
15. .fontSize(15)
16. }
17. .translate({ x: this.offsetX, y: this.offsetY, z: 0 })
18. .height(150)
19. .width(200)
20. .padding(20)
21. .margin(20)
22. .border({ width: 3, style: this.borderStyles })
23. .gesture(
24. // 以下组合手势为顺序识别，当长按手势事件未正常触发时则不会触发滑动手势事件
25. GestureGroup(GestureMode.Sequence,
26. LongPressGesture({ repeat: true })
27. .onAction((event?: GestureEvent) => {
28. if (event && event.repeat) {
29. this.count++
30. }
31. console.info('LongPress onAction')
32. }),
33. PanGesture()
34. .onActionStart(() => {
35. this.borderStyles = BorderStyle.Dashed
36. console.info('pan start')
37. })
38. .onActionUpdate((event?: GestureEvent) => {
39. if (event) {
40. this.offsetX = this.positionX + event.offsetX
41. this.offsetY = this.positionY + event.offsetY
42. }
43. console.info('pan update')
44. })
45. .onActionEnd(() => {
46. this.positionX = this.offsetX
47. this.positionY = this.offsetY
48. this.borderStyles = BorderStyle.Solid
49. console.info('pan end')
50. })
51. )
52. .onCancel(() => {
53. console.info('sequence gesture canceled')
54. })
55. )
56. }
57. }
```

示意图：

按顺序首先触发长按事件：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163515.37562857511959687823822583179362:50001231000000:2800:B6A8A40C959E60981212B5C5C3374B500B68B0E4A213AF6D545DE3EF9468F2E0.png)

按顺序首先触发长按事件，长按事件识别结束之后，触发拖动事件，向右下方拖动：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163515.11610119234340408924279962148958:50001231000000:2800:769C977F7C79EE04977283A36FA109BD04008CB092F750F2D5DCC9D04325419F.png)
