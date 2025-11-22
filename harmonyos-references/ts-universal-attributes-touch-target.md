---
title: 触摸热区设置-触摸交互控制-交互属性-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-touch-target
generated: '2025-10-18 04:56:34'
---

设置组件的响应热区。在ArkUI开发框架中，处理触屏事件和鼠标事件时，会在事件触发前进行按压点与组件响应热区的[触摸测试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-basic-principles#触摸测试)，以收集需响应事件的组件。基于测试结果，框架会分发相应的事件。影响[点击事件](ts-universal-events-click.md)、[触摸事件](ts-universal-events-touch.md)、[拖拽事件](ts-universal-events-drag-drop.md)、[鼠标事件](ts-universal-mouse-key.md)、[轴事件](ts-universal-events-axis.md)、[悬浮事件](ts-universal-events-hover.md)、[无障碍悬浮事件](ts-universal-accessibility-hover-event.md)和[手势事件](ts-gesture-settings.md)的分发。

说明

从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## responseRegion

支持设备PhonePC/2in1TabletTVWearable

responseRegion(value: Array<Rectangle> | Rectangle): T

设置一个或多个触摸热区。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | Array<[Rectangle](ts-universal-attributes-touch-target.md#rectangle对象说明)> | [Rectangle](ts-universal-attributes-touch-target.md#rectangle对象说明) | 是 | 触摸热区，包括位置和大小。  默认触摸热区为整个组件，默认值：  {  x：0,  y：0,  width：'100%',  height：'100%'  } |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## mouseResponseRegion10+

支持设备PhonePC/2in1TabletTVWearable

mouseResponseRegion(value: Array<Rectangle> | Rectangle): T

设置一个或多个鼠标触摸热区。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | Array<[Rectangle](ts-universal-attributes-touch-target.md#rectangle对象说明)> | [Rectangle](ts-universal-attributes-touch-target.md#rectangle对象说明) | 是 | 鼠标触摸热区，包括位置和大小。  默认触摸热区为整个组件，默认值：  {  x：0,  y：0,  width：'100%',  height：'100%'  } |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## Rectangle对象说明

支持设备PhonePC/2in1TabletTVWearable

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| x | [Length](ts-types.md#length) | 否 | 是 | 触摸点相对于组件左上角的x轴坐标。  默认值：0vp |
| y | [Length](ts-types.md#length) | 否 | 是 | 触摸点相对于组件左上角的y轴坐标。  默认值：0vp |
| width | [Length](ts-types.md#length) | 否 | 是 | 触摸热区的宽度。  默认值：'100%' |
| height | [Length](ts-types.md#length) | 否 | 是 | 触摸热区的高度。  默认值：'100%' |

说明

x和y可以设置正负值百分比。当x设置为'100%'时表示热区往右偏移组件本身宽度大小，当x设置为'-100%'时表示热区往左偏移组件本身宽度大小。当y设置为'100%'时表示热区往下偏移组件本身高度大小，当y设置为'-100%'时表示热区往上偏移组件本身高度大小。

width和height只能设置正值百分比。width：'100%'表示热区宽度设置为该组件本身的宽度。比如组件本身宽度是100vp，那么'100%'表示热区宽度也为100vp。height：'100%'表示热区高度设置为该组件本身的高度。

百分比相对于组件自身宽高进行计算。

当父组件设置[clip](ts-universal-attributes-sharp-clipping.md#clip12)(true)时，子组件的响应会受到父组件触摸热区的影响，不在父组件触摸热区内的子组件无法响应手势和事件。

width和height不支持calc()的动态计算。

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例通过responseRegion设置按钮的触摸热区以响应点击事件。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TouchTargetExample {
5. @State text: string = "";

7. build() {
8. Column({ space: 20 }) {
9. Text("{x:0,y:0,width:'50%',height:'100%'}")
10. // 热区宽度为按钮的一半，点击右侧无响应
11. Button("button1")
12. .responseRegion({ x: 0, y: 0, width: '50%', height: '100%' })
13. .onClick(() => {
14. this.text = 'button1 clicked'
15. })

17. // 为一个组件添加多个热区
18. Text("[{x:'100%',y:0,width:'50%',height:'100%'}," +
19. "\n{ x: 0, y: 0, width: '50%', height: '100%' }]")
20. Button("button2")
21. .responseRegion([
22. { x: '100%', y: 0, width: '50%', height: '100%' }, // 第一个热区宽度为按钮的一半，点击按钮右侧宽度一半区域，点击事件生效
23. { x: 0, y: 0, width: '50%', height: '100%' } // 第二个热区宽度为按钮的一半，点击button2左半边，点击事件生效
24. ])
25. .onClick(() => {
26. this.text = 'button2 clicked'
27. })
28. // 热区大小为整个按钮，且下移一个按钮高度，点击button3下方按钮大小区域，点击事件生效
29. Text("{x:0,y:'100%',width:'100%',height:'100%'}")
30. Button("button3")
31. .responseRegion({ x: 0, y: '100%', width: '100%', height: '100%' })
32. .onClick(() => {
33. this.text = 'button3 clicked'
34. })

36. Text(this.text).margin({ top: 50 })
37. }.width('100%').margin({ top: 10 })
38. }
39. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163935.33884274830556758221385376447639:50001231000000:2800:1B843EFE6C9BD869040525075C3D4E099CC7A963093C43CFF813B70C87D505BF.gif)
