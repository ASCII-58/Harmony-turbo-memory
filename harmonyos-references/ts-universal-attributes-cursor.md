---
title: 鼠标光标控制-交互属性-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-cursor
generated: '2025-10-18 04:58:12'
---

控制鼠标光标的显示样式。

说明

从API version 11开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## cursorControl

支持设备PhonePC/2in1TabletTVWearable

### setCursor

支持设备PhonePC/2in1TabletTVWearable

setCursor(value: PointerStyle): void

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

方法语句中可使用的全局接口，调用该接口可更改当前的鼠标光标样式。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [PointerStyle](ts-universal-attributes-cursor.md#pointerstyle11) | 是 | 设置的鼠标样式。 |

### restoreDefault

支持设备PhonePC/2in1TabletTVWearable

restoreDefault(): void

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

方法语句中可使用的全局接口，调用此接口可将鼠标光标恢复成默认箭头样式。

## PointerStyle11+

支持设备PhonePC/2in1TabletTVWearable

type PointerStyle = pointer.PointerStyle

光标样式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [pointer.PointerStyle](js-apis-pointer.md#pointerstyle) | 光标样式。 |

说明

直接使用cursorControl可能导致[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface)的问题，建议使用getUIContext()获取[UIContext](arkts-apis-uicontext-uicontext.md)实例，并使用[getCursorController](arkts-apis-uicontext-uicontext.md#getcursorcontroller12)获取绑定实例的cursorControl。

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例通过setCursor实现了鼠标光标样式的更改。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { pointer } from '@kit.InputKit';

4. @Entry
5. @Component
6. struct CursorControlExample {
7. @State text: string = '';
8. controller: TextInputController = new TextInputController()

10. build() {
11. Column() {
12. Row().height(200).width(200).backgroundColor(Color.Green).position({x: 150 ,y:70})
13. .onHover((flag) => {
14. if (flag) {
15. // 建议使用this.getUIContext().getCursorController().setCursor()
16. cursorControl.setCursor(pointer.PointerStyle.EAST)
17. } else {
18. // 建议使用this.getUIContext().getCursorController().restoreDefault()
19. cursorControl.restoreDefault()
20. }
21. })
22. Row().height(200).width(200).backgroundColor(Color.Blue).position({x: 220 ,y:120})
23. .onHover((flag) => {
24. if (flag) {
25. // 建议使用this.getUIContext().getCursorController().setCursor()
26. cursorControl.setCursor(pointer.PointerStyle.WEST)
27. } else {
28. // 建议使用this.getUIContext().getCursorController().restoreDefault()
29. cursorControl.restoreDefault()
30. }
31. })
32. }.width('100%')
33. }
34. }
```

示意图：

当鼠标悬浮在蓝色区域时，显示：向西箭头光标样式。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163911.73205146300871903499200801342851:50001231000000:2800:9491E91EDA26C7B90DDBE3C450870236D4F1A3FCC10E4CBE8F823D19979523C4.jpg)

当鼠标悬浮在绿色区域时，显示：向东箭头光标样式。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163911.58129843216783964486875883982028:50001231000000:2800:24FA76625263E1DC340BD045C9080DEF478520C596532827CB4567FB92D18085.jpg)
