---
title: SegmentButtonV2-系统预置UI组件库-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbuttonv2
generated: '2025-10-18 07:05:04'
---

分段按钮组件用于创建页签型、单选或多选的胶囊型分段按钮。

说明

该组件从API version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { TabSegmentButtonV2, CapsuleSegmentButtonV2, MultiCapsuleSegmentButtonV2, SegmentButtonV2Items }
from '@kit.ArkUI';
```

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 属性

支持设备PhonePC/2in1TabletTVWearable

不支持[通用属性](ts-component-general-attributes.md)。

## 事件

支持设备PhonePC/2in1TabletTVWearable

不支持[通用事件](ts-component-general-events.md)。

## TabSegmentButtonV2

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. TabSegmentButtonV2({
2. items: SegmentButtonV2Items,
3. selectedIndex: number,
4. $selectedIndex?: OnSelectedIndexChange,
5. onItemClicked?: Callback<number>,
6. itemMinFontScale?: number | Resource,
7. itemMaxFontScale?: number | Resource,
8. itemSpace?: LengthMetrics,
9. itemFontSize?: LengthMetrics,
10. itemSelectedFontSize?: LengthMetrics,
11. itemFontColor?: ColorMetrics,
12. itemSelectedFontColor?: ColorMetrics,
13. itemFontWeight?: FontWeight,
14. itemSelectedFontWeight?: FontWeight,
15. itemBorderRadius?: LengthMetrics,
16. itemSelectedBackgroundColor?: ColorMetrics,
17. itemIconSize?: SizeT<LengthMetrics>,
18. itemIconFillColor?: ColorMetrics,
19. itemSelectedIconFillColor?: ColorMetrics,
20. itemSymbolFontSize?: LengthMetrics,
21. itemSymbolFontColor?: ColorMetrics,
22. itemSelectedSymbolFontColor?: ColorMetrics,
23. itemMinHeight?: LengthMetrics,
24. itemPadding?: LocalizedPadding,
25. itemShadow?: ShadowOptions | ShadowStyle,
26. buttonBackgroundColor?: ColorMetrics,
27. buttonBackgroundBlurStyle?: BlurStyle,
28. buttonBackgroundBlurStyleOptions?: BackgroundBlurStyleOptions,
29. buttonBackgroundEffect?: BackgroundEffectOptions,
30. buttonBorderRadius?: LengthMetrics,
31. buttonMinHeight?: LengthMetrics,
32. buttonPadding?: LengthMetrics,
33. languageDirection?: Direction
34. })
```

**装饰器类型：** @ComponentV2

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| items | [SegmentButtonV2Items](ohos-arkui-advanced-segmentbuttonv2.md#segmentbuttonv2items) | 是 | @Require  @Param | 配置分段按钮的选项集合信息。  值为undefined时，不显示选项信息。  该成员只读，不支持更改。 |
| selectedIndex | number | 是 | @Require  @Param | 配置分段按钮被选中的选项下标，第一项的编号为0，之后顺序增加。  值为undefined时，不选中任何选项，其他非正数值，默认选项下标为0。  该成员只读，不支持更改。 |
| $selectedIndex | [OnSelectedIndexChange](ohos-arkui-advanced-segmentbuttonv2.md#onselectedindexchange) | 否 | @Event | 配置分段按钮选中项变更时触发的回调函数。 |
| onItemClicked | Callback<number> | 否 | @Event | 配置分段按钮选项被单击时触发的回调函数。 |
| buttonBackgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮背板颜色。  默认值：$r('sys.color.segment_button_v2_tab_button_background')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| buttonBackgroundBlurStyle | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | @Param | 配置分段按钮背板模糊材质。  默认值：undefined  该成员只读，不支持更改。 |
| buttonBackgroundBlurStyleOptions | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | @Param | 配置分段按钮背板模糊材质配置参数。  默认值：undefined  该成员只读，不支持更改。 |
| buttonBackgroundEffect | [BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11) | 否 | @Param | 配置分段按钮背板模糊配置参数。  默认值：undefined  该成员只读，不支持更改。 |
| buttonBorderRadius | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮背板的圆角大小。  取值范围：[0, +∞)  默认值：$r('sys.float.segment_button_v2_background_corner_radius')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| buttonMinHeight | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮最小高度。  取值范围：[0, +∞)  默认值：只有纯文本或者纯图标选项时：$r('sys.float.segment_button_v2_singleline_background_height')；有图文混合的选项时：$r('sys.float.segment_button_v2_doubleline_background_height')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| buttonPadding | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮内边距。  取值范围：[0, +∞)  默认值：$r('sys.float.padding_level1')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemSelectedBackgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项背景颜色。  默认值：$r('sys.color.segment_button_v2_tab_selected_item_background')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemMinHeight | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项最小高度。  取值范围：[0, +∞)  默认值：  只有纯文本或者纯图标选项时：$r('sys.float.segment_button_v2_singleline_selected_height')；有图文混合的选项时：$r('sys.float.segment_button_v2_doubleline_selected_height')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemPadding | [LocalizedPadding](ts-types.md#localizedpadding12) | 否 | @Param | 配置分段按钮选项内边距。  默认值：{ top: LengthMetrics.resource($r('sys.float.padding_level2')), bottom: LengthMetrics.resource($r('sys.float.padding_level2')), start: LengthMetrics.resource($r('sys.float.padding_level4')), end: LengthMetrics.resource($r('sys.float.padding_level4')) }  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemShadow | [ShadowOptions](ts-universal-attributes-image-effect.md#shadowoptions对象说明) | [ShadowStyle](ts-universal-attributes-image-effect.md#shadowstyle10枚举说明) | 否 | @Param | 配置分段按钮选项阴影。  默认值：ShadowStyle.OUTER_DEFAULT_XS  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemSpace | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项之间的间隔。  取值范围：[0, +∞)  默认值：LengthMetrics.vp(0)  **说明：**  不支持设置百分比类型，异常值按默认值处理。  该成员只读，不支持更改。 |
| itemMinFontScale | number | [Resource](ts-types.md#resource) | 否 | @Param | 配置分段按钮选项文字大小的最小字体缩放倍数。  取值范围：[0, 1]  默认值：0  **说明：**  设置的值小于 0 时，按值为 0 处理，设置的值大于 1，按值为 1 处理，异常值默认不生效。  该成员只读，不支持更改。 |
| itemMaxFontScale | number | [Resource](ts-types.md#resource) | 否 | @Param | 配置分段按钮选项文字大小的最大放大倍数。  取值范围：[1, 2]  默认值：1  **说明：**  设置的值小于 1 时，按值为 1 处理，设置的值大于 2，按值为 2 处理，异常值默认不生效。  该成员只读，不支持更改。 |
| itemFontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮非选中选项的字体大小。  取值范围：[0, +∞)  默认值：14fp  **说明：**  不支持设置百分比类型，异常值按默认值处理。  items设置textModifier的fontSize属性值时，itemFontSize不生效。  该成员只读，不支持更改。 |
| itemSelectedFontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选中项的字体大小。  取值范围：[0, +∞)  默认值：14fp  **说明：**  不支持设置百分比类型，异常值按默认值处理。  items设置textModifier的fontSize属性值时，itemSelectedFontSize不生效。  该成员只读，不支持更改。 |
| itemFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中选项的字体颜色。  默认值：$r('sys.color.font_secondary')  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontColor属性值时，itemFontColor不生效。  该成员只读，不支持更改。 |
| itemSelectedFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中项的字体颜色。  默认值：$r('sys.color.font_primary')  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontColor属性值时，itemSelectedFontColor不生效。  该成员只读，不支持更改。 |
| itemFontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | @Param | 配置分段按钮非选中选项的字体字重。  默认值：FontWeight.Medium  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontWeight属性值时，itemFontWeight不生效。  该成员只读，不支持更改。 |
| itemSelectedFontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | @Param | 配置分段按钮选中项的字体字重。  默认值：FontWeight.Medium  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontWeight属性值时，itemSelectedFontWeight不生效。  该成员只读，不支持更改。 |
| itemBorderRadius | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项的圆角大小。  取值范围：[0, +∞)  默认值：$r('sys.float.segment_button_v2_selected_corner_radius')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemIconSize | [SizeT](js-apis-arkui-graphics.md#sizett12)<[LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12)> | 否 | @Param | 配置分段按钮选项中Image类型的图标大小。  取值范围：[0, +∞)  默认值：{ width: LengthMetrics.vp(24), height: LengthMetrics.vp(24) }  值为undefined时，按默认值处理。  **说明：**  items设置iconModifier的width、height属性值时，itemIconSize不生效。  该成员只读，不支持更改。 |
| itemIconFillColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中的选项图标颜色。  默认值：$r('sys.color.font_secondary')  值为undefined时，按默认值处理。  **说明：**  items设置iconModifier的fillColor属性值时，itemIconFillColor不生效。  该成员只读，不支持更改。 |
| itemSelectedIconFillColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项图标颜色。  默认值：$r('sys.color.font_primary')  值为undefined时，按默认值处理。  **说明：**  items设置iconModifier的fillColor属性值时，itemSelectedIconFillColor不生效。  该成员只读，不支持更改。 |
| itemSymbolFontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项中HM Symbol类型图标大小。  取值范围：[0, +∞)  默认值：20fp  **说明：**  不支持设置百分比类型，异常值按默认值处理。  items设置symbolModifier的fontSize属性值时，itemSymbolFontSize不生效。  该成员只读，不支持更改。 |
| itemSymbolFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中选项HM Symbol类型图标的颜色。  默认值：$r('sys.color.font_secondary')  值为undefined时，按默认值处理。  **说明：**  items设置symbolModifier的fontColor属性值时，itemSymbolFontColor不生效。  该成员只读，不支持更改。 |
| itemSelectedSymbolFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中选项的HM Symbol类型图标颜色。  默认值：$r('sys.color.font_primary')  值为undefined时，按默认值处理。  **说明：**  items设置symbolModifier的fontColor属性值时，itemSelectedSymbolFontColor不生效。  该成员只读，不支持更改。 |
| languageDirection | [Direction](ts-appendix-enums.md#direction) | 否 | @Param | 配置分段按钮的布局方向。  默认值：Direction.Auto  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |

## CapsuleSegmentButtonV2

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. CapsuleSegmentButtonV2({
2. items: SegmentButtonV2Items,
3. selectedIndex: number,
4. $selectedIndex?: OnSelectedIndexChange,
5. onItemClicked?: Callback<number>,
6. itemMinFontScale?: number | Resource,
7. itemMaxFontScale?: number | Resource,
8. itemSpace?: LengthMetrics,
9. itemFontSize?: LengthMetrics,
10. itemSelectedFontSize?: LengthMetrics,
11. itemFontColor?: ColorMetrics,
12. itemSelectedFontColor?: ColorMetrics,
13. itemFontWeight?: FontWeight,
14. itemSelectedFontWeight?: FontWeight,
15. itemBorderRadius?: LengthMetrics,
16. itemSelectedBackgroundColor?: ColorMetrics,
17. itemIconSize?: SizeT<LengthMetrics>,
18. itemIconFillColor?: ColorMetrics,
19. itemSelectedIconFillColor?: ColorMetrics,
20. itemSymbolFontSize?: LengthMetrics,
21. itemSymbolFontColor?: ColorMetrics,
22. itemSelectedSymbolFontColor?: ColorMetrics,
23. itemMinHeight?: LengthMetrics,
24. itemPadding?: LocalizedPadding,
25. itemShadow?: ShadowOptions | ShadowStyle,
26. buttonBackgroundColor?: ColorMetrics,
27. buttonBackgroundBlurStyle?: BlurStyle,
28. buttonBackgroundBlurStyleOptions?: BackgroundBlurStyleOptions,
29. buttonBackgroundEffect?: BackgroundEffectOptions,
30. buttonBorderRadius?: LengthMetrics,
31. buttonMinHeight?: LengthMetrics,
32. buttonPadding?: LengthMetrics,
33. languageDirection?: Direction
34. })
```

**装饰器类型：** @ComponentV2

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| items | [SegmentButtonV2Items](ohos-arkui-advanced-segmentbuttonv2.md#segmentbuttonv2items) | 是 | @Require  @Param | 配置分段按钮的选项集合信息。  值为undefined时，不显示选项信息。  该成员只读，不支持更改。 |
| selectedIndex | number | 是 | @Require  @Param | 配置分段按钮被选中的选项下标，第一项的编号为0，之后顺序增加。  值为undefined时，不选中任何选项，其他非正数值，默认选项下标为0。  该成员只读，不支持更改。 |
| $selectedIndex | [OnSelectedIndexChange](ohos-arkui-advanced-segmentbuttonv2.md#onselectedindexchange) | 否 | @Event | 配置分段按钮选中项变更时的回调函数。 |
| onItemClicked | Callback<number> | 否 | @Event | 配置分段按钮选项被单击时触发的回调函数。 |
| buttonBackgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮背板颜色。  默认值：$r('sys.color.segment_button_v2_tab_button_background')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| buttonBackgroundBlurStyle | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | @Param | 配置分段按钮背板模糊材质。  默认值：undefined  该成员只读，不支持更改。 |
| buttonBackgroundBlurStyleOptions | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | @Param | 配置分段按钮背板模糊材质配置参数。  默认值：undefined  该成员只读，不支持更改。 |
| buttonBackgroundEffect | [BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11) | 否 | @Param | 配置分段按钮背板模糊配置参数。  默认值：undefined  该成员只读，不支持更改。 |
| buttonBorderRadius | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮背板的圆角大小。  取值范围：[0, +∞)  默认值：$r('sys.float.segment_button_v2_background_corner_radius')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| buttonMinHeight | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮最小的高度。  取值范围：[0, +∞)  默认值：只有纯文本或者纯图标选项时：$r('sys.float.segment_button_v2_singleline_background_height')；有图文混合的选项时：$r('sys.float.segment_button_v2_doubleline_background_height')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| buttonPadding | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮的内边距。  取值范围：[0, +∞)  默认值：$r('sys.float.padding_level1')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemSelectedBackgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项背景颜色。  默认值：$r('sys.color.comp_background_emphasize')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemMinHeight | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项的最小高度。  取值范围：[0, +∞)  默认值：  只有纯文本或者纯图标选项时：$r('sys.float.segment_button_v2_singleline_selected_height')；有图文混合的选项时：$r('sys.float.segment_button_v2_doubleline_selected_height')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemPadding | [LocalizedPadding](ts-types.md#localizedpadding12) | 否 | @Param | 配置分段按钮选项的内边距。  默认值：{ top: LengthMetrics.resource($r('sys.float.padding_level2')), bottom: LengthMetrics.resource($r('sys.float.padding_level2')), start: LengthMetrics.resource($r('sys.float.padding_level4')), end: LengthMetrics.resource($r('sys.float.padding_level4')) }  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemShadow | [ShadowOptions](ts-universal-attributes-image-effect.md#shadowoptions对象说明) | [ShadowStyle](ts-universal-attributes-image-effect.md#shadowstyle10枚举说明) | 否 | @Param | 配置分段按钮选项的阴影。  默认值：ShadowStyle.OUTER_DEFAULT_XS  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemSpace | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项之间的间隔。  取值范围：[0, +∞)  默认值：LengthMetrics.vp(0)  **说明：**  不支持设置百分比类型，异常值按默认值处理。  该成员只读，不支持更改。 |
| itemMinFontScale | number | [Resource](ts-types.md#resource) | 否 | @Param | 配置分段按钮选项文字大小的最小字体缩放倍数。  取值范围：[0, 1]  默认值：0  **说明：**  设置的值小于 0 时，按值为 0 处理，设置的值大于 1，按值为 1 处理，异常值默认不生效。  该成员只读，不支持更改。 |
| itemMaxFontScale | number | [Resource](ts-types.md#resource) | 否 | @Param | 配置分段按钮选项文字大小的最大字体放大倍数。  取值范围：[1, 2]  默认值：1  **说明：**  设置的值小于 1 时，按值为 1 处理，设置的值大于 2，按值为 2 处理，异常值默认不生效。  该成员只读，不支持更改。 |
| itemFontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮非选中的选项字体大小。  取值范围：[0, +∞)  默认值：14fp  **说明：**  不支持设置百分比类型，异常值按默认值处理。  items设置textModifier的fontSize属性值时，itemFontSize不生效。  该成员只读，不支持更改。 |
| itemSelectedFontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选中的选项字体大小。  取值范围：[0, +∞)  默认值：14fp  **说明：**  不支持设置百分比类型，异常值按默认值处理。  items设置textModifier的fontSize属性值时，itemSelectedFontSize不生效。  该成员只读，不支持更改。 |
| itemFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中的选项字体颜色。  默认值：$r('sys.color.font_secondary')  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontColor属性值时，itemFontColor不生效。  该成员只读，不支持更改。 |
| itemSelectedFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项字体颜色。  默认值：$r('sys.color.font_on_primary')  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontColor属性值时，itemSelectedFontColor不生效。  该成员只读，不支持更改。 |
| itemFontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | @Param | 配置分段按钮非选中的选项字体字重。  默认值：FontWeight.Medium  值为undefined时，按默认值处理。  **说明：**  items设置textModifie的fontWeight属性值时，itemFontWeight不生效。  该成员只读，不支持更改。 |
| itemSelectedFontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | @Param | 配置分段按钮选中的选项字体字重。  默认值：FontWeight.Medium  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontWeight属性值时，itemSelectedFontWeight不生效。  该成员只读，不支持更改。 |
| itemBorderRadius | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项的圆角大小。  取值范围：[0, +∞)  默认值：$r('sys.float.segment_button_v2_selected_corner_radius')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemIconSize | [SizeT](js-apis-arkui-graphics.md#sizett12)<[LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12)> | 否 | @Param | 配置分段按钮选项中Image类型图标大小。  取值范围：[0, +∞)  默认值：{ width: LengthMetrics.vp(24), height: LengthMetrics.vp(24) }  值为undefined时，按默认值处理。  **说明：**  items设置iconModifier的width、height属性值时，itemIconSize不生效。  该成员只读，不支持更改。 |
| itemIconFillColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中的选项图标颜色。  默认值：$r('sys.color.font_secondary')  值为undefined时，按默认值处理。  **说明：**  items设置iconModifier的fillColor属性值时，itemIconFillColor不生效。  该成员只读，不支持更改。 |
| itemSelectedIconFillColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项图标颜色。  默认值：$r('sys.color.font_on_primary')  值为undefined时，按默认值处理。  **说明：**  items设置iconModifier的fillColor属性值时，itemSelectedIconFillColor不生效。  该成员只读，不支持更改。 |
| itemSymbolFontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项中HM Symbol类型图标大小。  取值范围：[0, +∞)  默认值：20fp  **说明：**  不支持设置百分比类型，异常值按默认值处理。  items设置symbolModifier的fontSize属性值时，itemSymbolFontSize不生效。  该成员只读，不支持更改。 |
| itemSymbolFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中的选项中HM Symbol类型图标颜色。  默认值：$r('sys.color.font_secondary')  值为undefined时，按默认值处理。  **说明：**  items设置symbolModifier的fontColor属性值时，itemSymbolFontColor不生效。  该成员只读，不支持更改。 |
| itemSelectedSymbolFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项中HM Symbol类型图标颜色。  默认值：$r('sys.color.font_on_primary')  值为undefined时，按默认值处理。  **说明：**  items设置symbolModifier的fontColor属性值时，itemSelectedSymbolFontColor不生效。  该成员只读，不支持更改。 |
| languageDirection | [Direction](ts-appendix-enums.md#direction) | 否 | @Param | 配置分段按钮的布局方向。  默认值：Direction.Auto  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |

## MultiCapsuleSegmentButtonV2

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. MultiCapsuleSegmentButtonV2({
2. items: SegmentButtonV2Items,
3. selectedIndexes: number[],
4. $selectedIndexes: OnSelectedIndexesChange,
5. onItemClicked?: Callback<number>,
6. itemMinFontScale?: number | Resource,
7. itemMaxFontScale?: number | Resource,
8. itemSpace?: LengthMetrics,
9. itemFontColor?: ColorMetrics,
10. itemSelectedFontColor?: ColorMetrics,
11. itemFontSize?: LengthMetrics,
12. itemSelectedFontSize?: LengthMetrics,
13. itemFontWeight?: FontWeight,
14. itemSelectedFontWeight?: FontWeight,
15. itemBorderRadius?: LengthMetrics,
16. itemBackgroundColor?: ColorMetrics,
17. itemBackgroundEffect?: BackgroundEffectOptions,
18. itemBackgroundBlurStyle?: BlurStyle,
19. itemBackgroundBlurStyleOptions?: BackgroundBlurStyleOptions,
20. itemSelectedBackgroundColor?: ColorMetrics,
21. itemIconSize?: SizeT<LengthMetrics>,
22. itemIconFillColor?: ColorMetrics,
23. itemSelectedIconFillColor?: ColorMetrics,
24. itemSymbolFontSize?: LengthMetrics,
25. itemSymbolFontColor?: ColorMetrics,
26. itemSelectedSymbolFontColor?: ColorMetrics,
27. itemMinHeight?: LengthMetrics,
28. itemPadding?: LocalizedPadding,
29. languageDirection?: Direction
30. })
```

**装饰器类型：** @ComponentV2

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| items | [SegmentButtonV2Items](ohos-arkui-advanced-segmentbuttonv2.md#segmentbuttonv2items) | 是 | @Require  @Param | 配置分段按钮的选项集合信息。  值为undefined时，不显示选项信息。  该成员只读，不支持更改。 |
| selectedIndexes | number[] | 是 | @Require  @Param | 配置分段按钮被选中的选项下标集合，第一项的编号为0，之后顺序增加。  值为undefined时，不选中任何选项。  **说明：**  仅支持有效的按钮编号（第一个按钮编号为0，之后按顺序累加），如没有选中项可传入空数组[]。  该成员只读，不支持更改。 |
| $selectedIndexes | [OnSelectedIndexesChange](ohos-arkui-advanced-segmentbuttonv2.md#onselectedindexeschange) | 是 | @Event | 配置分段按钮选中项变更时的回调函数。 |
| onItemClicked | Callback<number> | 否 | @Event | 配置分段按钮选项被单击时触发的回调函数。 |
| itemBackgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中的选项背板颜色。  默认值：$r('sys.color.segment_button_v2_multi_capsule_button_background')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemBackgroundEffect | [BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11) | 否 | @Param | 配置分段按钮非选中的选项背板效果。  默认值：undefined  该成员只读，不支持更改。 |
| itemBackgroundBlurStyle | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | @Param | 配置分段按钮非选中的选项背板材质。  默认值：undefined  该成员只读，不支持更改。 |
| itemBackgroundBlurStyleOptions | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | @Param | 配置分段按钮非选中的选项背板材质配置参数。  默认值：undefined  该成员只读，不支持更改。 |
| itemSelectedBackgroundColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项背景颜色。  默认值：$r('sys.color.comp_background_emphasize')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemMinHeight | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项的最小高度。  取值范围：[0, +∞)  默认值：  只有纯文本或者纯图标选项时：$r('sys.float.segment_button_v2_singleline_selected_height')；有图文混合的选项时：$r('sys.float.segment_button_v2_doubleline_selected_height')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemPadding | [LocalizedPadding](ts-types.md#localizedpadding12) | 否 | @Param | 配置分段按钮选项的内边距。  默认值：{ top: LengthMetrics.resource($r('sys.float.padding_level2')), bottom: LengthMetrics.resource($r('sys.float.padding_level2')), start: LengthMetrics.resource($r('sys.float.padding_level4')), end: LengthMetrics.resource($r('sys.float.padding_level4')) }  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemSpace | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项之间的间隔。  取值范围：[0, +∞)  默认值：LengthMetrics.vp(1)  **说明：**  不支持设置百分比类型，异常值按默认值处理。  该成员只读，不支持更改。 |
| itemMinFontScale | number | [Resource](ts-types.md#resource) | 否 | @Param | 配置分段按钮选项文字大小的最小缩放倍数。  取值范围：[0, 1]  默认值：0  **说明：**  设置的值小于 0 时，按值为 0 处理，设置的值大于 1，按值为 1 处理，异常值默认不生效。  该成员只读，不支持更改。 |
| itemMaxFontScale | number | [Resource](ts-types.md#resource) | 否 | @Param | 配置分段按钮选项文字大小的最大放大倍数。  取值范围：[1, 2]  默认值：1  **说明：**  设置的值小于 1 时，按值为 1 处理，设置的值大于 2，按值为 2 处理，异常值默认不生效。  该成员只读，不支持更改。 |
| itemSelectedFontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选中的选项字体大小。  取值范围：[0, +∞)  默认值：14fp  **说明：**  不支持设置百分比类型，异常值按默认值处理。  items设置textModifier的fontSize属性值时，itemSelectedFontSize不生效。  该成员只读，不支持更改。 |
| itemFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中的选项字体颜色。  默认值：$r('sys.color.font_secondary')  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontColor属性值时，itemFontColor不生效。  该成员只读，不支持更改。 |
| itemFontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮非选中的选项字体大小。  取值范围：[0, +∞)  默认值：14fp  **说明：**  不支持设置百分比类型，异常值按默认值处理。  items设置textModifier的fontSize属性值时，itemFontSize不生效。  该成员只读，不支持更改。 |
| itemSelectedFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项字体颜色。  默认值：$r('sys.color.font_on_primary')  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontColor属性值时，itemSelectedFontColor不生效。  该成员只读，不支持更改。 |
| itemFontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | @Param | 配置分段按钮非选中的选项字体字重。  默认值：FontWeight.Medium  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontWeight属性值时，itemFontWeight不生效。  该成员只读，不支持更改。 |
| itemSelectedFontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | @Param | 配置分段按钮选中的选项字体字重。  默认值：FontWeight.Medium  值为undefined时，按默认值处理。  **说明：**  items设置textModifier的fontWeight属性值时，itemSelectedFontWeight不生效。  该成员只读，不支持更改。 |
| itemBorderRadius | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项的圆角大小。  取值范围：[0, +∞)  默认值：$r('sys.float.segment_button_v2_multi_corner_radius')  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |
| itemIconSize | [SizeT](js-apis-arkui-graphics.md#sizett12)<[LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12)> | 否 | @Param | 配置分段按钮选项中Image类型图标大小。  取值范围：[0, +∞)  默认值：{ width: LengthMetrics.vp(24), height: LengthMetrics.vp(24) }  值为undefined时，按默认值处理。  **说明：**  items设置iconModifier的width、height属性值时，itemIconSize不生效。  该成员只读，不支持更改。 |
| itemIconFillColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中的选项图标颜色。  默认值：$r('sys.color.font_secondary')  值为undefined时，按默认值处理。  **说明：**  items设置iconModifier的fillColor属性值时，itemIconFillColor不生效。  该成员只读，不支持更改。 |
| itemSelectedIconFillColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项图标颜色。  默认值：$r('sys.color.font_on_primary')  值为undefined时，按默认值处理。  **说明：**  items设置iconModifier的fillColor属性值时，itemSelectedIconFillColor不生效。  该成员只读，不支持更改。 |
| itemSymbolFontSize | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | @Param | 配置分段按钮选项中HM Symbol类型图标大小。  取值范围：[0, +∞)  默认值：20fp  **说明：**  不支持设置百分比类型，异常值按默认值处理。  items设置symbolModifier的fontSize属性值时，itemSymbolFontSize不生效。  该成员只读，不支持更改。 |
| itemSymbolFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮非选中的选项中HM Symbol类型图标颜色。  默认值：$r('sys.color.font_secondary')  值为undefined时，按默认值处理。  **说明：**  items设置symbolModifier的fontColor属性值时，itemSymbolFontColor不生效。  该成员只读，不支持更改。 |
| itemSelectedSymbolFontColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | @Param | 配置分段按钮选中的选项中HM Symbol类型图标颜色。  默认值：$r('sys.color.font_on_primary')  值为undefined时，按默认值处理。  **说明：**  items设置symbolModifier的fontColor属性值时，itemSelectedSymbolFontColor不生效。  该成员只读，不支持更改。 |
| languageDirection | [Direction](ts-appendix-enums.md#direction) | 否 | @Param | 配置分段按钮的布局方向。  默认值：Direction.Auto  值为undefined时，按默认值处理。  该成员只读，不支持更改。 |

## SegmentButtonV2Items

支持设备PhonePC/2in1TabletTVWearable

分段按钮选项集合。

继承自 Array<[SegmentButtonV2Item](ohos-arkui-advanced-segmentbuttonv2.md#segmentbuttonv2item)>

**装饰器类型：** @ObservedV2

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(items: SegmentButtonV2ItemOptions[])

构造函数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| items | [SegmentButtonV2ItemOptions](ohos-arkui-advanced-segmentbuttonv2.md#segmentbuttonv2itemoptions)[] | 是 | 分段按钮选项配置参数集合。 |

### hasHybrid

支持设备PhonePC/2in1TabletTVWearable

get hasHybrid():boolean

是否支持图文混合选项。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否支持图文混合选项。  true：有图文混合选项；false：无图文混合选项。 |

## SegmentButtonV2Item

支持设备PhonePC/2in1TabletTVWearable

**装饰器类型：** @ObservedV2

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| text | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 分段按钮选项文本。  默认值：undefined  装饰器类型：@Trace |
| icon | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 分段按钮选项图片类型图标。  默认值：undefined  装饰器类型：@Trace |
| symbol | [Resource](ts-types.md#resource) | 否 | 是 | 分段按钮选项的HM Symbol类型图标。  默认值：undefined  装饰器类型：@Trace |
| enabled | boolean | 否 | 否 | 分段按钮选项是否可用。  默认值：true  true：可用；false：不可用。  值为undefined时，按默认值处理。  装饰器类型：@Trace |
| textModifier | [TextModifier](ts-universal-attributes-attribute-modifier.md) | 否 | 是 | 分段按钮选项文本属性样式修改器。  默认值：undefined  装饰器类型：@Trace |
| iconModifier | [ImageModifier](ts-universal-attributes-attribute-modifier.md) | 否 | 是 | 分段按钮选项图片类型图标属性的样式修改器。  默认值：undefined  装饰器类型：@Trace |
| symbolModifier | [SymbolGlyphModifier](ts-universal-attributes-attribute-modifier.md) | 否 | 是 | 分段按钮选项HM Symbol类型图标属性样式修改器。  默认值：undefined  装饰器类型：@Trace |
| accessibilityText | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 分段按钮选项的无障碍文本。  默认值：""  值为undefined时，按默认值处理。  装饰器类型：@Trace |
| accessibilityDescription | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 分段按钮选项的无障碍说明。  默认值：""  值为undefined时，按默认值处理。  装饰器类型：@Trace |
| accessibilityLevel | string | 否 | 是 | 分段按钮选项的[无障碍重要性](ts-universal-attributes-accessibility.md#accessibilitylevel)。  默认值："auto"  值为undefined时，按默认值处理。  装饰器类型：@Trace |

说明

1. 当配置了symbol和icon 时，symbol的显示优先级更高。
2. 当symbol和symbolModifier 同时设置HM Symbol资源时，symbolModifier设置的资源具有更高的显示优先级。

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options: SegmentButtonV2ItemOptions)

构造函数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [SegmentButtonV2ItemOptions](ohos-arkui-advanced-segmentbuttonv2.md#segmentbuttonv2itemoptions) | 是 | 分段按钮选项配置参数。 |

### isHybrid

支持设备PhonePC/2in1TabletTVWearable

get isHybrid():boolean

检查分段按钮选项是否已配置文本和图标。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 选项是否有图文混合配置。  true：有图文混合配置；false：无图文混合配置。 |

## SegmentButtonV2ItemOptions

支持设备PhonePC/2in1TabletTVWearable

配置分段按钮选项参数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| text | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 分段按钮选项文本。  默认值：undefined |
| icon | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 分段按钮选项图标。  默认值：undefined |
| symbol | [Resource](ts-types.md#resource) | 否 | 是 | 分段按钮选项图标，HM Symbol类型 。  默认值：undefined |
| enabled | boolean | 否 | 是 | 分段按钮选项是否可用。  默认值：true  true：分段按钮选项可用；false：分段按钮选项不可用。  值为undefined时，按默认值处理。 |
| textModifier | [TextModifier](ts-universal-attributes-attribute-modifier.md) | 否 | 是 | 分段按钮选项文本属性样式修改器。  默认值：undefined |
| iconModifier | [ImageModifier](ts-universal-attributes-attribute-modifier.md) | 否 | 是 | 修改分段按钮选项图片类型的图标属性样式。  默认值：undefined |
| symbolModifier | [SymbolGlyphModifier](ts-universal-attributes-attribute-modifier.md) | 否 | 是 | 分段按钮选项HM Symbol类型图标属性样式修改器。  默认值：undefined |
| accessibilityText | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 分段按钮选项无障碍文本。  默认值：""  值为undefined时，按默认值处理。 |
| accessibilityDescription | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 分段按钮选项无障碍说明。  默认值：""  值为undefined时，按默认值处理。 |
| accessibilityLevel | string | 否 | 是 | 分段按钮选项[无障碍重要性](ts-universal-attributes-accessibility.md#accessibilitylevel)。  默认值："auto"  值为undefined时，按默认值处理。 |

说明

1. 当配置symbol和icon时，symbol的显示优先级更高。
2. 当symbol和symbolModifier同时设置HM Symbol资源时，symbolModifier设置的资源具有更高的显示优先级。

## OnSelectedIndexChange

支持设备PhonePC/2in1TabletTVWearable

type OnSelectedIndexChange = (selectedIndex: number) => void

单选分段按钮选中项变更时调用的回调函数类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| selectedIndex | number | 是 | 分段按钮选项下标。 |

## OnSelectedIndexesChange

支持设备PhonePC/2in1TabletTVWearable

type OnSelectedIndexesChange = (selectedIndexes: number[]) => void

多选分段按钮选中项变更时调用的回调函数类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| selectedIndexes | number[] | 是 | 分段按钮选项下标集合。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例 1（页签型分段按钮）

此示例说明页签型分段按钮的基本用法。

收起

自动换行

深色代码主题

复制

```typescript
1. import { SegmentButtonV2Items, TabSegmentButtonV2 } from '@kit.ArkUI';

3. @Entry
4. @ComponentV2
5. struct TabSegmentButtonV2Example {
6. @Local textItems: SegmentButtonV2Items = new SegmentButtonV2Items([
7. { text: '手机' },
8. { text: '平板' },
9. { text: '2in1' },
10. { text: '智能穿戴' },
11. ]);
12. @Local textSelectedIndex: number = 0;
13. @Local imageItems: SegmentButtonV2Items = new SegmentButtonV2Items([
14. { icon: $r('sys.media.ohos_ic_public_device_phone') },
15. { icon: $r('sys.media.ohos_ic_public_device_pad') },
16. { icon: $r('sys.media.ohos_ic_public_device_matebook') },
17. { icon: $r('sys.media.ohos_ic_public_device_watch') },
18. ]);
19. @Local imageSelectedIndex: number = 0;
20. @Local symbolItems: SegmentButtonV2Items = new SegmentButtonV2Items([
21. { symbol: $r('sys.symbol.phone') },
22. { symbol: $r('sys.symbol.pad') },
23. { symbol: $r('sys.symbol.matebook') },
24. { symbol: $r('sys.symbol.watch') },
25. ]);
26. @Local symbolSelectedIndex: number = 0;
27. @Local hybridItems: SegmentButtonV2Items = new SegmentButtonV2Items([
28. { text: '手机', symbol: $r('sys.symbol.phone') },
29. { text: '平板', symbol: $r('sys.symbol.pad') },
30. { text: '2in1', symbol: $r('sys.symbol.matebook') },
31. { text: '智能穿戴', symbol: $r('sys.symbol.watch') },
32. ]);
33. @Local hybridSelectedIndex: number = 0;
34. @Local freeItems: SegmentButtonV2Items = new SegmentButtonV2Items([
35. { text: '年' },
36. { text: '月' },
37. { text: '周' },
38. { text: '日' },
39. { icon: $r('sys.media.ohos_ic_public_search_filled') },
40. ]);
41. @Local freeSelectedIndex: number = 0;

43. build() {
44. Scroll() {
45. Column({ space: 12 }) {
46. VCard({ title: '纯文本选项' }) {
47. TabSegmentButtonV2({
48. items: this.textItems,
49. selectedIndex: this.textSelectedIndex!!,
50. })
51. }

53. VCard({ title: '纯图标选项（Image）' }) {
54. TabSegmentButtonV2({
55. items: this.imageItems,
56. selectedIndex: this.imageSelectedIndex!!,
57. })
58. }

60. VCard({ title: '纯图标选项（Symbol）' }) {
61. TabSegmentButtonV2({
62. items: this.symbolItems,
63. selectedIndex: this.symbolSelectedIndex!!,
64. })
65. }

67. VCard({ title: '图文混合选项' }) {
68. TabSegmentButtonV2({
69. items: this.hybridItems,
70. selectedIndex: this.hybridSelectedIndex!!,
71. })
72. }

74. VCard({ title: '自由选项' }) {
75. TabSegmentButtonV2({
76. items: this.freeItems,
77. selectedIndex: this.freeSelectedIndex!!,
78. })
79. }
80. }
81. .constraintSize({ minHeight: '100%' })
82. .justifyContent(FlexAlign.Start)
83. .padding(16)
84. }
85. .backgroundColor('#f1f3f5')
86. .width('100%')
87. .height('100%')
88. }
89. }

91. @Builder
92. function Noop() {
93. }

95. @Component
96. export struct VCard {
97. @Prop
98. title: ResourceStr;
99. @BuilderParam
100. content: () => void = Noop;

102. build() {
103. Column({ space: 8 }) {
104. if (this.title) {
105. Text(this.title)
106. .maxLines(1)
107. .textOverflow({ overflow: TextOverflow.Ellipsis })
108. .constraintSize({ maxWidth: '80%' })
109. }
110. this.content()
111. }
112. .backgroundColor(Color.White)
113. .borderRadius(8)
114. .padding(8)
115. .width('100%')
116. }
117. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163735.83174163727439232012923131619844:50001231000000:2800:820BD1B20B7DE293B46A33D78D48F6842FA6E6D608A2B206732F96A84B363BE7.gif)

### 示例 2（单选的胶囊型分段按钮）

该示例介绍单选胶囊型分段按钮的基本用法。

收起

自动换行

深色代码主题

复制

```typescript
1. import { CapsuleSegmentButtonV2, SegmentButtonV2Items } from '@kit.ArkUI';

3. @Entry
4. @ComponentV2
5. struct CapsuleSegmentButtonV2Example {
6. @Local textItems: SegmentButtonV2Items = new SegmentButtonV2Items([
7. { text: '手机' },
8. { text: '平板' },
9. { text: '2in1' },
10. { text: '智能穿戴' },
11. ]);
12. @Local textSelectedIndex: number = 0;
13. @Local imageItems: SegmentButtonV2Items = new SegmentButtonV2Items([
14. { icon: $r('sys.media.ohos_ic_public_device_phone') },
15. { icon: $r('sys.media.ohos_ic_public_device_pad') },
16. { icon: $r('sys.media.ohos_ic_public_device_matebook') },
17. { icon: $r('sys.media.ohos_ic_public_device_watch') },
18. ]);
19. @Local imageSelectedIndex: number = 0;
20. @Local symbolItems: SegmentButtonV2Items = new SegmentButtonV2Items([
21. { symbol: $r('sys.symbol.phone') },
22. { symbol: $r('sys.symbol.pad') },
23. { symbol: $r('sys.symbol.matebook') },
24. { symbol: $r('sys.symbol.watch') },
25. ]);
26. @Local symbolSelectedIndex: number = 0;
27. @Local hybridItems: SegmentButtonV2Items = new SegmentButtonV2Items([
28. { text: '手机', symbol: $r('sys.symbol.phone') },
29. { text: '平板', symbol: $r('sys.symbol.pad') },
30. { text: '2in1', symbol: $r('sys.symbol.matebook') },
31. { text: '智能穿戴', symbol: $r('sys.symbol.watch') },
32. ]);
33. @Local hybridSelectedIndex: number = 0;
34. @Local freeItems: SegmentButtonV2Items = new SegmentButtonV2Items([
35. { text: '年' },
36. { text: '月' },
37. { text: '周' },
38. { text: '日' },
39. { icon: $r('sys.media.ohos_ic_public_search_filled') },
40. ]);
41. @Local freeSelectedIndex: number = 0;

43. build() {
44. Scroll() {
45. Column({ space: 12 }) {
46. VCard({ title: '纯文本选项' }) {
47. CapsuleSegmentButtonV2({
48. items: this.textItems,
49. selectedIndex: this.textSelectedIndex!!,
50. })
51. }

53. VCard({ title: '纯图标选项（Image）' }) {
54. CapsuleSegmentButtonV2({
55. items: this.imageItems,
56. selectedIndex: this.imageSelectedIndex!!,
57. })
58. }

60. VCard({ title: '纯图标选项（Symbol）' }) {
61. CapsuleSegmentButtonV2({
62. items: this.symbolItems,
63. selectedIndex: this.symbolSelectedIndex!!,
64. })
65. }

67. VCard({ title: '图文混合选项' }) {
68. CapsuleSegmentButtonV2({
69. items: this.hybridItems,
70. selectedIndex: this.hybridSelectedIndex!!,
71. })
72. }

74. VCard({ title: '自由选项' }) {
75. CapsuleSegmentButtonV2({
76. items: this.freeItems,
77. selectedIndex: this.freeSelectedIndex!!,
78. })
79. }
80. }
81. .constraintSize({ minHeight: '100%' })
82. .justifyContent(FlexAlign.Start)
83. .padding(16)
84. }
85. .backgroundColor('#f1f3f5')
86. .width('100%')
87. .height('100%')
88. }
89. }

91. @Builder
92. function Noop() {
93. }

95. @Component
96. export struct VCard {
97. @Prop
98. title: ResourceStr;
99. @BuilderParam
100. content: () => void = Noop;

102. build() {
103. Column({ space: 8 }) {
104. if (this.title) {
105. Text(this.title)
106. .maxLines(1)
107. .textOverflow({ overflow: TextOverflow.Ellipsis })
108. .constraintSize({ maxWidth: '80%' })
109. }
110. this.content()
111. }
112. .backgroundColor(Color.White)
113. .borderRadius(8)
114. .padding(8)
115. .width('100%')
116. }
117. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163735.53937125849343942850163362318578:50001231000000:2800:34331819808A45DE7521F0A44B262BD8210E104D44C0B8849A35551253200803.gif)

### 示例 3（多选的胶囊型分段按钮）

该示例介绍多选胶囊型分段按钮的基本用法。

收起

自动换行

深色代码主题

复制

```typescript
1. import { MultiCapsuleSegmentButtonV2, SegmentButtonV2Items } from '@kit.ArkUI';

3. @Entry
4. @ComponentV2
5. struct MultiCapsuleSegmentButtonV2Example {
6. @Local textItems: SegmentButtonV2Items = new SegmentButtonV2Items([
7. { text: '手机' },
8. { text: '平板' },
9. { text: '2in1' },
10. { text: '智能穿戴' },
11. ]);
12. @Local textSelectedIndexes: number[] = [0];
13. @Local imageItems: SegmentButtonV2Items = new SegmentButtonV2Items([
14. { icon: $r('sys.media.ohos_ic_public_device_phone') },
15. { icon: $r('sys.media.ohos_ic_public_device_pad') },
16. { icon: $r('sys.media.ohos_ic_public_device_matebook') },
17. { icon: $r('sys.media.ohos_ic_public_device_watch') },
18. ]);
19. @Local imageSelectedIndexes: number[] = [0];
20. @Local symbolItems: SegmentButtonV2Items = new SegmentButtonV2Items([
21. { symbol: $r('sys.symbol.phone') },
22. { symbol: $r('sys.symbol.pad') },
23. { symbol: $r('sys.symbol.matebook') },
24. { symbol: $r('sys.symbol.watch') },
25. ]);
26. @Local symbolSelectedIndexes: number[] = [0];
27. @Local hybridItems: SegmentButtonV2Items = new SegmentButtonV2Items([
28. { text: '手机', symbol: $r('sys.symbol.phone') },
29. { text: '平板', symbol: $r('sys.symbol.pad') },
30. { text: '2in1', symbol: $r('sys.symbol.matebook') },
31. { text: '智能穿戴', symbol: $r('sys.symbol.watch') },
32. ]);
33. @Local hybridSelectedIndexes: number[] = [0];
34. @Local freeItems: SegmentButtonV2Items = new SegmentButtonV2Items([
35. { text: '年' },
36. { text: '月' },
37. { text: '周' },
38. { text: '日' },
39. { icon: $r('sys.media.ohos_ic_public_search_filled') },
40. ]);
41. @Local freeSelectedIndexes: number[] = [0];

43. build() {
44. Scroll() {
45. Column({ space: 12 }) {
46. VCard({ title: '纯文本选项' }) {
47. MultiCapsuleSegmentButtonV2({
48. items: this.textItems,
49. selectedIndexes: this.textSelectedIndexes!!,
50. })
51. }

53. VCard({ title: '纯图标选项（Image）' }) {
54. MultiCapsuleSegmentButtonV2({
55. items: this.imageItems,
56. selectedIndexes: this.imageSelectedIndexes!!,
57. })
58. }

60. VCard({ title: '纯图标选项（Symbol）' }) {
61. MultiCapsuleSegmentButtonV2({
62. items: this.symbolItems,
63. selectedIndexes: this.symbolSelectedIndexes!!,
64. })
65. }

67. VCard({ title: '图文混合选项' }) {
68. MultiCapsuleSegmentButtonV2({
69. items: this.hybridItems,
70. selectedIndexes: this.hybridSelectedIndexes!!,
71. })
72. }

74. VCard({ title: '自由选项' }) {
75. MultiCapsuleSegmentButtonV2({
76. items: this.freeItems,
77. selectedIndexes: this.freeSelectedIndexes!!,
78. })
79. }
80. }
81. .constraintSize({ minHeight: '100%' })
82. .justifyContent(FlexAlign.Start)
83. .padding(16)
84. }
85. .backgroundColor('#f1f3f5')
86. .width('100%')
87. .height('100%')
88. }
89. }

91. @Builder
92. function Noop() {
93. }

95. @Component
96. export struct VCard {
97. @Prop
98. title: ResourceStr;
99. @BuilderParam
100. content: () => void = Noop;

102. build() {
103. Column({ space: 8 }) {
104. if (this.title) {
105. Text(this.title)
106. .maxLines(1)
107. .textOverflow({ overflow: TextOverflow.Ellipsis })
108. .constraintSize({ maxWidth: '80%' })
109. }
110. this.content()
111. }
112. .backgroundColor(Color.White)
113. .borderRadius(8)
114. .padding(8)
115. .width('100%')
116. }
117. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163735.24396328859007387753748883149983:50001231000000:2800:E3A07EECDBC93D7D617FDD1DAE7BED673B5F0217BCD7455EFF71B33E7C6E72D6.gif)

### 示例四（分段按钮Modifier的基本用法）

该示例介绍页签型分段按钮，单选的胶囊型分段按钮，多选的胶囊型分段按钮Modifier的基本用法。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SegmentButtonV2Items,
3. TabSegmentButtonV2,
4. CapsuleSegmentButtonV2,
5. MultiCapsuleSegmentButtonV2,
6. TextModifier,
7. ImageModifier,
8. SymbolGlyphModifier
9. } from '@kit.ArkUI';

11. @Entry
12. @ComponentV2
13. struct SegmentButtonV2Example {
14. @Local textItems: SegmentButtonV2Items = new SegmentButtonV2Items([
15. { text: '手机', textModifier: new TextModifier().fontSize(20) },
16. { text: '平板' },
17. { icon: $r('sys.media.ohos_ic_public_device_phone'), iconModifier: new ImageModifier().height(17).width(17) },
18. { icon: $r('sys.media.ohos_ic_public_device_pad') },
19. { symbol: $r('sys.symbol.phone'), symbolModifier: new SymbolGlyphModifier().fontColor([Color.Pink]) },
20. { symbolModifier: new SymbolGlyphModifier($r('sys.symbol.pad')).fontColor([Color.Orange]) },
21. { symbol: $r('sys.symbol.matebook') },
22. ]);
23. @Local textSelectedIndex: number = 0;
24. @Local freeSelectedIndex: number[] = [0];

26. build() {
27. Column() {
28. VCard({ title: 'TabSegmentButtonV2' }) {
29. TabSegmentButtonV2({
30. items: this.textItems,
31. selectedIndex: this.textSelectedIndex!!,
32. })
33. }

35. VCard({ title: 'CapsuleSegmentButtonV2' }) {
36. CapsuleSegmentButtonV2({
37. items: this.textItems,
38. selectedIndex: this.textSelectedIndex!!,
39. })
40. }

42. VCard({ title: 'MultiCapsuleSegmentButtonV2' }) {
43. MultiCapsuleSegmentButtonV2({
44. items: this.textItems,
45. selectedIndexes: this.freeSelectedIndex!!,
46. })
47. }

49. }
50. .constraintSize({ minHeight: '100%' })
51. .justifyContent(FlexAlign.Start)
52. .padding(16)

54. }
55. }

57. @Builder
58. function Noop() {
59. }

61. @Component
62. export struct VCard {
63. @Prop
64. title: ResourceStr;
65. @BuilderParam
66. content: () => void = Noop;

68. build() {
69. Column({ space: 8 }) {
70. if (this.title) {
71. Text(this.title)
72. .maxLines(1)
73. .textOverflow({ overflow: TextOverflow.Ellipsis })
74. .constraintSize({ maxWidth: '80%' })
75. }
76. this.content()
77. }
78. .backgroundColor(Color.White)
79. .borderRadius(8)
80. .padding(8)
81. .width('100%')
82. }
83. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163735.91240746289303378137895447348162:50001231000000:2800:197D50947076592080E67E8701038DB48405593BCCCE69B4CA05991C394B8B18.png)
