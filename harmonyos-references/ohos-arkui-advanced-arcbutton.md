---
title: ArcButton-按钮与选择-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-arcbutton
generated: '2025-10-18 05:47:58'
---

弧形按钮组件用于圆形屏幕的穿戴设备。提供强调、普通、警告等样式按钮。

说明

该组件从API version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备Wearable

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. ArcButton,
3. ArcButtonOptions,
4. ArcButtonStatus,
5. ArcButtonStyleMode,
6. ArcButtonPosition,
7. }  from '@kit.ArkUI';
```

## 子组件

支持设备Wearable

无

## 属性

支持设备Wearable

不支持[通用属性](ts-component-general-attributes.md)

## 事件

支持设备Wearable

通用事件支持[点击事件](ts-universal-events-click.md)和[触摸事件](ts-universal-events-touch.md)。

## ArcButton

支持设备Wearable

ArcButton({ options: ArcButtonOptions })

创建ArcButton实例，入参是弧形按钮配置选项。

**装饰器类型：** @Component

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数**：

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| options | [ArcButtonOptions](ohos-arkui-advanced-arcbutton.md#arcbuttonoptions) | 是 | @Require | 定义ArcButton组件的文本、背景色、阴影等参数。 |

## ArcButtonOptions

支持设备Wearable

定义ArcButton的默认样式或自定义样式参数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| position | [ArcButtonPosition](ohos-arkui-advanced-arcbutton.md#arcbuttonposition) | 否 | 否 | 上下弧形按钮类型属性。  默认值：ArcButtonPosition.BOTTOM_EDGE |
| styleMode | [ArcButtonStyleMode](ohos-arkui-advanced-arcbutton.md#arcbuttonstylemode) | 否 | 否 | 弧形按钮样式模式。  默认值：ArcButtonStyleMode.EMPHASIZED_LIGHT |
| status | [ArcButtonStatus](ohos-arkui-advanced-arcbutton.md#arcbuttonstatus) | 否 | 否 | 弧形按钮状态。  默认值：ArcButtonStatus.NORMAL |
| label | [ResourceStr](ts-types.md#resourcestr) | 否 | 否 | 弧形按钮显示文本。 |
| backgroundBlurStyle | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | 否 | 弧形按钮背景模糊能力。  默认值：BlurStyle.NONE |
| backgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 否 | 弧形按钮背景颜色。  ArcButtonStyleMode需要设置为CUSTOM。  默认值：Color.Black |
| shadowColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 否 | 弧形按钮阴影颜色。  默认值：Color.Black |
| shadowEnabled | boolean | 否 | 否 | 弧形按钮阴影开关。  默认值：false  值为true时，显示阴影。值为false时，不显示阴影。 |
| fontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | 否 | 弧形按钮文本大小。  默认值：19fp |
| fontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 否 | 弧形按钮文本颜色。  ArcButtonStyleMode需要设置为CUSTOM。  默认值：Color.White |
| pressedFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 否 | 弧形按钮按下文本颜色。  ArcButtonStyleMode需要设置为CUSTOM。  默认值：Color.White |
| fontStyle | [FontStyle](ts-appendix-enums.md#fontstyle) | 否 | 否 | 弧形按钮文本样式。  默认值：FontStyle.Normal |
| fontFamily | string | [Resource](ts-types.md#resource) | 否 | 否 | 弧形按钮字体名。 |
| fontMargin | [LocalizedMargin](ts-types.md#localizedmargin12) | 否 | 否 | 弧形按钮文本边距。  默认值：{start:24vp, top: 10vp,end: 24vp, bottom:16vp } |
| onTouch | [Callback](ts-types.md#voidcallback12)< [TouchEvent](ts-universal-events-touch.md#touchevent对象说明)> | 否 | 是 | 弧形按钮手指触摸动作触发该回调。 |
| onClick | [Callback](ts-types.md#voidcallback12)<[ClickEvent](ts-universal-events-click.md#clickevent) > | 否 | 是 | 弧形按钮点击动作触发该回调。 |

### constructor

支持设备Wearable

constructor(options: CommonArcButtonOptions)

弧形按钮的构造器。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [CommonArcButtonOptions](ohos-arkui-advanced-arcbutton.md#commonarcbuttonoptions) | 是 | 定义ArcButton组件的文本、背景色、阴影等参数。 |

## CommonArcButtonOptions

支持设备Wearable

ArcButton的默认样式或自定义样式参数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| position | [ArcButtonPosition](ohos-arkui-advanced-arcbutton.md#arcbuttonposition) | 否 | 是 | 上下弧形按钮类型属性。  默认值：ArcButtonPosition.BOTTOM_EDGE |
| styleMode | [ArcButtonStyleMode](ohos-arkui-advanced-arcbutton.md#arcbuttonstylemode) | 否 | 是 | 弧形按钮样式模式。  默认值：ArcButtonStyleMode.EMPHASIZED_LIGHT |
| status | [ArcButtonStatus](ohos-arkui-advanced-arcbutton.md#arcbuttonstatus) | 否 | 是 | 弧形按钮状态。  默认值：ArcButtonStatus.NORMAL |
| label | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 弧形按钮显示文本。 |
| backgroundBlurStyle | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | 是 | 弧形按钮背景模糊能力。  默认值：BlurStyle.NONE |
| backgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 弧形按钮背景颜色。  ArcButtonStyleMode需要设置为CUSTOM。  默认值：Color.Black |
| shadowColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 弧形按钮阴影颜色。  默认值：Color.Black |
| shadowEnabled | boolean | 否 | 是 | 弧形按钮阴影开关。  默认值：false  值为true时，显示阴影。值为false时，不显示阴影。 |
| fontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | 是 | 弧形按钮文本大小。  默认值：19fp |
| fontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 弧形按钮文本颜色。  ArcButtonStyleMode需要设置为CUSTOM。  默认值：Color.White |
| pressedFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 弧形按钮按下文本颜色。  ArcButtonStyleMode需要设置为CUSTOM。  默认值：Color.White |
| fontStyle | [FontStyle](ts-appendix-enums.md#fontstyle) | 否 | 是 | 弧形按钮文本样式。  默认值：FontStyle.Normal |
| fontFamily | string | [Resource](ts-types.md#resource) | 否 | 是 | 弧形按钮字体名。 |
| fontMargin | [LocalizedMargin](ts-types.md#localizedmargin12) | 否 | 是 | 弧形按钮文本边距。  默认值：{start:24vp, top: 10vp,end: 24vp, bottom:16vp } |
| onTouch | [Callback](ts-types.md#voidcallback12)< [TouchEvent](ts-universal-events-touch.md#touchevent对象说明)> | 否 | 是 | 弧形按钮手指触摸动作触发该回调。 |
| onClick | [Callback](ts-types.md#voidcallback12)<[ClickEvent](ts-universal-events-click.md#clickevent) > | 否 | 是 | 弧形按钮点击动作触发该回调。 |

## ArcButtonPosition

支持设备Wearable

定义ArcButton可设置的弧形按钮的类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

| 名称 | 值 | 说明 |
| --- | --- | --- |
| TOP_EDGE | 0 | 上弧形按钮，位于圆形屏幕上方。 |
| BOTTOM_EDGE | 1 | 底部弧形按钮，位于圆形屏幕底部。 |

## ArcButtonStyleMode

支持设备Wearable

定义ArcButton可设置弧形按钮样式模式。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

| 名称 | 值 | 说明 |
| --- | --- | --- |
| EMPHASIZED_LIGHT | 0 | 强调状态，亮色。 |
| EMPHASIZED_DARK | 1 | 强调状态，暗色。 |
| NORMAL_LIGHT | 2 | 正常状态，亮色。 |
| NORMAL_DARK | 3 | 正常状态，暗色。 |
| CUSTOM | 4 | 自定义按钮颜色和字体颜色。 |

## ArcButtonStatus

支持设备Wearable

定义ArcButton可设置的弧形按钮状态。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NORMAL | 0 | 正常状态。 |
| PRESSED | 1 | 按压状态。 |
| DISABLED | 2 | 禁用状态。 |

## 示例

支持设备Wearable

从API version18开始，该示例展示了ArcButton的基本用法。

topOptions定义了上弧形按钮，按钮文本为ButtonTop，字体大小为15fp，按钮状态为正常状态，按钮样式为亮色强调，启用阴影。

bottomOptions定义了底部弧形按钮，按钮文本为ButtonBottom，字体大小为15fp，按钮样式为亮色强调，启用阴影，设置了按钮的点击事件。

运行该示例需要Wearable设备的支持。在src/main目录下的工程配置文件[module.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中[deviceTypes标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#devicetypes标签)内配置wearable。

收起

自动换行

深色代码主题

复制

```json
1. // module.json5
2. {
3. "module": {
4. // ...
5. "deviceTypes": [
6. "wearable",
7. "phone"
8. ]
9. // ...
10. }
11. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import {
3. LengthMetrics,
4. LengthUnit,
5. ArcButton,
6. ArcButtonOptions,
7. ArcButtonStatus,
8. ArcButtonStyleMode,
9. ArcButtonPosition,
10. }  from '@kit.ArkUI';

12. @Entry
13. @ComponentV2
14. struct Index {
15. @Local topOptions: ArcButtonOptions = new ArcButtonOptions({});
16. @Local bottomOptions: ArcButtonOptions = new ArcButtonOptions({});

18. aboutToAppear() {
19. this.topOptions = new ArcButtonOptions({
20. label: 'ButtonTop',
21. status: ArcButtonStatus.NORMAL,
22. position: ArcButtonPosition.TOP_EDGE,
23. styleMode: ArcButtonStyleMode.EMPHASIZED_LIGHT,
24. fontSize: new LengthMetrics(15, LengthUnit.FP),
25. shadowEnabled: true
26. })

28. this.bottomOptions = new ArcButtonOptions({
29. label: 'ButtonBottom',
30. styleMode: ArcButtonStyleMode.EMPHASIZED_LIGHT,
31. fontSize: new LengthMetrics(15, LengthUnit.FP),
32. shadowEnabled: true,
33. onClick: () => {
34. console.info('click from ArcButton.');
35. }
36. })
37. }

39. build() {
40. Stack() {
41. Stack() {
42. Circle({ width: 233, height: 233 })
43. .strokeWidth(0.1)
44. .fill(Color.White)

46. Column() {
47. ArcButton({ options: this.topOptions })
48. Blank()
49. ArcButton({ options: this.bottomOptions })

51. }.width('100%')
52. .height('100%')
53. }.width(233)
54. .height(233)
55. }.width('100%')
56. .height('100%')
57. .alignContent(Alignment.Center)
58. .backgroundColor(Color.Gray)
59. }
60. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163715.78892686983746773733773319846169:50001231000000:2800:6CD7CB30DC0627EDCFB0F4D6DC5B4CFE22B2F710A7508ECA201A9F07B923F32B.jpg)
