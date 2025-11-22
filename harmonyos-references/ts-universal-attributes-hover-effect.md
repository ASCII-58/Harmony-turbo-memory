---
title: 悬浮态效果-交互属性-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-hover-effect
generated: '2025-10-18 04:55:29'
---

设置组件的鼠标悬浮态显示效果。

说明

从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## hoverEffect

支持设备PhonePC/2in1TabletTVWearable

hoverEffect(value: HoverEffect): T

设置组件的鼠标悬浮态显示效果。当未设置hoverEffect时，组件默认鼠标悬浮态效果为HoverEffect.Auto。对于应用了悬浮态效果的组件，当鼠标悬浮于组件上并按下时，悬浮态效果会消失；当鼠标松开时，悬浮态效果会恢复。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [HoverEffect](ts-appendix-enums.md#hovereffect8) | 是 | 设置当前组件悬浮态下的悬浮效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例通过hoverEffect设置组件的鼠标悬浮态显示效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct HoverExample {
5. @State isHoverVal: boolean = false

7. build() {
8. Column({ space: 5 }) {
9. Column({ space: 5 }) {
10. Text('Scale').fontSize(20).fontColor(Color.Gray).width('90%').position({ x: 0, y: 80 })
11. Column()
12. .width('80%').height(200).backgroundColor(Color.Gray)
13. .position({ x: 40, y: 120 })
14. .hoverEffect(HoverEffect.Scale)
15. .onHover((isHover?: boolean) => {
16. console.info('Scale isHover: ' + isHover as string)
17. this.isHoverVal = isHover as boolean
18. })

20. Text('Board').fontSize(20).fontColor(Color.Gray).width('90%').position({ x: 0, y: 380 })
21. Column()
22. .width('80%').height(200).backgroundColor(Color.Yellow)
23. .hoverEffect(HoverEffect.Highlight)
24. .position({ x: 40, y: 420 })
25. .onHover((isHover?: boolean) => {
26. console.info('Highlight isHover: ' +isHover as string)
27. this.isHoverVal = isHover as boolean
28. })
29. }
30. .hoverEffect(HoverEffect.None)
31. .width('100%').height('100%').border({ width: 1 })
32. .onHover((isHover?: boolean) => {
33. console.info('HoverEffect.None')
34. this.isHoverVal = isHover as boolean
35. })
36. }
37. }
38. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163901.00148527699910872201174065749388:50001231000000:2800:E72210D74E8BC0C64535E5DF0F2FBA473F14C9DA50D24A0621B62987E629B74E.gif)
