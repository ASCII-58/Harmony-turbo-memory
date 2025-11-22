---
title: ContainerSpan-文本与输入-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-containerspan
generated: '2025-10-18 05:54:02'
---

[Text](ts-basic-components-text.md)组件的子组件，用于统一管理多个[Span](ts-basic-components-span.md)、[ImageSpan](ts-basic-components-imagespan.md)的背景色及圆角弧度。

说明

该组件从API version 11开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

可以包含[Span](ts-basic-components-span.md)、[ImageSpan](ts-basic-components-imagespan.md) 子组件。

## 接口

支持设备PhonePC/2in1TabletTVWearable

ContainerSpan()

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## 属性

支持设备PhonePC/2in1TabletTVWearable

仅支持以下属性：

### textBackgroundStyle

支持设备PhonePC/2in1TabletTVWearable

textBackgroundStyle(style: TextBackgroundStyle)

设置文本背景样式。子组件在不设置该属性时，将继承此属性值。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [TextBackgroundStyle](ts-basic-components-span.md#textbackgroundstyle11对象说明) | 是 | 文本背景样式。  默认值：  {  color: Color.Transparent,  radius: 0  } |

### attributeModifier12+

支持设备PhonePC/2in1TabletTVWearable

attributeModifier(modifier: AttributeModifier<ContainerSpanAttribute>)

设置组件的动态属性。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| modifier | [AttributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifiert)<ContainerSpanAttribute> | 是 | 动态设置组件的属性。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

不支持[通用事件](ts-component-general-events.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置背景样式）

从API version 11开始，该示例通过[textBackgroundStyle](ts-basic-components-containerspan.md#textbackgroundstyle)属性展示了文本设置背景样式的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Component
3. @Entry
4. struct Index {
5. build() {
6. Column() {
7. Text() {
8. ContainerSpan() {
9. // $r('app.media.app_icon')需要替换为开发者所需的图像资源文件。
10. ImageSpan($r('app.media.app_icon'))
11. .width('40vp')
12. .height('40vp')
13. .verticalAlign(ImageSpanAlignment.CENTER)
14. Span('   Hello World !   ').fontSize('16fp').fontColor(Color.White)
15. }.textBackgroundStyle({ color: "#7F007DFF", radius: "12vp" })
16. }
17. }.width('100%').alignItems(HorizontalAlign.Center)
18. }
19. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163638.32085538086001971784421466922794:50001231000000:2800:A0C084EA4BC072050197A2CC7533CBAC32D97B0FF0B6E62725F4D1B89401341B.png)

### 示例2（通过attributeModifier设置背景样式）

从API version 12开始，该示例通过[attributeModifier](ts-basic-components-containerspan.md#attributemodifier12)属性展示了文本设置背景样式的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. import { ContainerSpanModifier } from '@ohos.arkui.modifier';

3. class MyContainerSpanModifier extends ContainerSpanModifier {
4. applyNormalAttribute(instance: ContainerSpanAttribute): void {
5. super.applyNormalAttribute?.(instance);
6. this.textBackgroundStyle({ color: "#7F007DFF", radius: "12vp" });
7. }
8. }

10. @Entry
11. @Component
12. struct ContainerSpanModifierExample {
13. @State containerSpanModifier: ContainerSpanModifier = new MyContainerSpanModifier();

15. build() {
16. Column() {
17. Text() {
18. ContainerSpan() {
19. // $r('app.media.app_icon')需要替换为开发者所需的图像资源文件。
20. ImageSpan($r('app.media.app_icon'))
21. .width('40vp')
22. .height('40vp')
23. .verticalAlign(ImageSpanAlignment.CENTER)
24. Span(' I\'m ContainerSpan attributeModifier ').fontSize('16fp').fontColor(Color.White)
25. }.attributeModifier(this.containerSpanModifier as MyContainerSpanModifier)
26. }
27. }.width('100%').alignItems(HorizontalAlign.Center)
28. }
29. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163638.57491946602782178655214674786075:50001231000000:2800:C1411AA7A0E971ED8A3A9A5A804AB830E5B760188093E74C6FE5552C220A7611.png)
