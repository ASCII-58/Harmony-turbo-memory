---
title: List-滚动与滑动-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-list
generated: '2025-10-18 05:26:03'
---

列表包含一系列相同宽度的列表项。适合连续、多行呈现同类数据，例如图片和文本。

说明

该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

组件内部已绑定手势实现跟手滚动等功能，需要增加自定义手势操作时请参考[手势拦截增强](ts-gesture-blocking-enhancement.md)进行处理。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

仅支持[ListItem](ts-container-listitem.md)、[ListItemGroup](ts-container-listitemgroup.md)子组件和自定义组件。自定义组件在List下使用时，建议使用ListItem或ListItemGroup作为自定组件的顶层组件，不建议给自定义组件设置属性和事件方法。

支持通过渲染控制类型（[if/else](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)、[ForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-foreach)、[LazyForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-lazyforeach)和[Repeat](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-rendering-control-repeat)）动态生成子组件，更推荐使用LazyForEach或Repeat以优化性能。

说明

如果在处理大量子组件时遇到卡顿问题，请考虑采用懒加载、缓存列表项、动态预加载、组件复用和布局优化等方法来进行优化。最佳实践请参考[优化长列表加载慢丢帧问题](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-best-practices-long-list)。

List的子组件的索引值计算规则：

- 按子组件的顺序依次递增。
- if/else语句中，只有条件成立的分支内的子组件会参与索引值计算，条件不成立的分支内子组件不计算索引值。
- ForEach/LazyForEach/Repeat语句中，会计算展开所有子节点索引值。
- [if/else](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)、[ForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-foreach)、[LazyForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-lazyforeach)和[Repeat](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-rendering-control-repeat)发生变化以后，会更新子节点索引值。
- ListItemGroup作为一个整体计算一个索引值，ListItemGroup内部的ListItem不计算索引值。
- List子组件visibility属性设置为Hidden或None依然会计算索引值。

## 接口

支持设备PhonePC/2in1TabletTVWearable

List(options?: [ListOptions](ts-container-list.md#listoptions18对象说明))

创建List列表容器。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ListOptions](ts-container-list.md#listoptions18对象说明) | 否 | 设置List组件参数。 |

## ListOptions18+对象说明

支持设备PhonePC/2in1TabletTVWearable

用于设置List组件参数。

说明

为规范匿名对象的定义，API 18版本修改了此处的元素定义。其中，保留了历史匿名对象的起始版本信息，会出现外层元素@since版本号高于内层元素版本号的情况，但这不影响接口的使用。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| initialIndex7+ | number | 否 | 是 | 设置当前List初次加载时显示区域起始位置的item索引值。  默认值：0  **说明：**  设置为负数或超过了当前List最后一个item的索引值时视为无效取值，无效取值按默认值显示。  从API version 14开始，如果在List组件创建完成后首次布局前（如List的onAttach事件中），调用Scroller滚动控制器中不带动画的scrollToIndex或scrollEdge方法，会覆盖initialIndex设置的值。  设置了initialIndex后，List从initialIndex对应的子组件开始布局，在这之前的子组件未参与布局，无法计算准确大小，因此通过[currentOffset](ts-container-scroll.md#currentoffset)接口获取到的List的滚动偏移量通过估算得出，可能会有误差。可通过设置[childrenMainSize](ts-container-list.md#childrenmainsize12)确保List的滚动偏移量的准确性。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| space7+ | number | string | 否 | 是 | 子组件主轴方向的间隔。  默认值：0  参数类型为number时单位为vp。  **说明：**  设置为负数或者大于等于List内容区长度时，按默认值显示。  space参数值小于List分割线宽度时，子组件主轴方向的间隔取分割线宽度。  List子组件的visibility属性设置为None时不显示，但该子组件上下的space还是会生效。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| scroller7+ | [Scroller](ts-container-scroll.md#scroller) | 否 | 是 | 可滚动组件的控制器。与List绑定后，可以通过它控制List的滚动。  **说明：**  不允许和其他滚动类组件，如：[ArcList](ts-container-arclist.md)、[List](ts-container-list.md)、[Grid](ts-container-grid.md)、[Scroll](ts-container-scroll.md)和[WaterFlow](ts-container-waterflow.md)绑定同一个滚动控制对象。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](ts-component-general-attributes.md)和[滚动组件通用属性](ts-container-scrollable-common.md#属性)外，还支持以下属性：

说明

List组件[通用属性clip](ts-universal-attributes-sharp-clipping.md)的默认值为true。

### listDirection

支持设备PhonePC/2in1TabletTVWearable

listDirection(value: Axis)

设置List组件排列方向。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Axis](ts-appendix-enums.md#axis) | 是 | 组件的排列方向。  默认值：Axis.Vertical |

### divider

支持设备PhonePC/2in1TabletTVWearable

divider(value: [ListDividerOptions](ts-container-list.md#listdivideroptions18对象说明) | null)

设置ListItem分割线样式，默认无分割线。

List的分割线画在主轴方向两个子组件之间，第一个子组件上方和最后一个子组件下方不会绘制分割线。

多列模式下，ListItem与ListItem之间的分割线起始边距从每一列的交叉轴方向起始边开始计算，单列模式从List交叉轴方向起始边开始计算。

ListItem设置[多态样式](ts-universal-attributes-polymorphic-style.md)时，被按压的子组件上下的分割线不绘制。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ListDividerOptions](ts-container-list.md#listdivideroptions18对象说明) | null | 是 | ListItem分割线样式。  默认值：null |

### scrollBar

支持设备PhonePC/2in1TabletTVWearable

scrollBar(value: BarState)

设置滚动条状态。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BarState](ts-appendix-enums.md#barstate) | 是 | 滚动条状态。  默认值：API version 9及以下版本默认值为BarState.Off，API version 10及以上版本的默认值为BarState.Auto。 |

### cachedCount

支持设备PhonePC/2in1TabletTVWearable

cachedCount(value: number)

设置列表中ListItem/ListItemGroup的预加载数量，懒加载场景只会预加载List显示区域外上下各cachedCount行的ListItem，非懒加载场景会全部加载。懒加载、非懒加载都只布局List显示区域+List显示区域外cachedCount的内容。

List设置cachedCount后，显示区域外上下各会预加载并布局cachedCount行ListItem。计算ListItem行数时，会计算ListItemGroup内部的ListItem行数。如果ListItemGroup内没有ListItem，则整个ListItemGroup算一行。

List下嵌套使用LazyForEach，并且LazyForEach下嵌套使用ListItemGroup时，LazyForEach会在List显示区域外上下各会创建cachedCount个ListItemGroup。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | ListItem/ListItemGroup的预加载数量。  默认值：根据屏幕内显示的节点个数设置，最大值为16。  取值范围：[0, +∞) |

### cachedCount14+

支持设备PhonePC/2in1TabletTVWearable

cachedCount(count: number, show: boolean)

设置列表中ListItem/ListItemGroup的预加载数量，并配置是否显示预加载节点。

List设置cachedCount后，显示区域外上下各会预加载并布局cachedCount行ListItem。计算ListItem行数时，会计算ListItemGroup内部的ListItem行数。如果ListItemGroup内没有ListItem，则整个ListItemGroup算一行。配合[裁剪](ts-universal-attributes-sharp-clipping.md#clip12)或[内容裁剪](ts-container-scrollable-common.md#clipcontent14)属性可以显示出预加载节点。

说明

通常建议设置cachedCount=n/2（n代表一屏显示的列表项数量），同时需考虑其他因素以实现体验和内存使用的平衡。最佳实践请参考[优化长列表加载慢丢帧问题-缓存列表项](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-best-practices-long-list#section11667144010222)。

**卡片能力：** 从API version 14开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| count | number | 是 | 预加载的ListItem的数量。  默认值：根据屏幕内显示的节点个数设置，最大值为16。  取值范围：[0, +∞) |
| show | boolean | 是 | 被预加载的ListItem是否需要显示。设置为true时显示预加载的ListItem，设置为false时不显示预加载的ListItem。  默认值：false |

### edgeEffect

支持设备PhonePC/2in1TabletTVWearable

edgeEffect(value: EdgeEffect, options?: EdgeEffectOptions)

设置边缘滑动效果。

说明

当List组件的内容区小于一屏时，默认没有回弹效果。若要启用回弹效果，可以通过设置edgeEffect属性的options参数为{ alwaysEnabled: true }来实现。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [EdgeEffect](ts-appendix-enums.md#edgeeffect) | 是 | List组件的边缘滑动效果，支持弹簧效果和阴影效果。  默认值：EdgeEffect.Spring |
| options11+ | [EdgeEffectOptions](ts-container-scrollable-common.md#edgeeffectoptions11对象说明) | 否 | 组件内容大小小于组件自身时，是否开启滑动效果。设置为{ alwaysEnabled: true }会开启滑动效果，{ alwaysEnabled: false }不开启。  默认值：{ alwaysEnabled: false } |

### chainAnimation

支持设备PhonePC/2in1TabletTVWearable

chainAnimation(value: boolean)

设置当前List是否启用链式联动动效。

说明

- 链式联动效果是指在手指划动过程中，手指拖动的ListItem是主动对象，相邻的ListItem为从动对象，主动对象驱动从动对象联动，驱动效果遵循弹簧物理动效。
- 链式动效的驱动效果体现在ListItem之间的间距上。静止状态下的间距可以通过List组件space参数设置，如果不设置space参数并且启用了链式动效，该间距默认为20vp。
- 链式动效启用后，List的分割线不显示。
- 链式动效生效的前提是List处于单列模式并且边缘效果为EdgeEffect.Spring类型。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否启用链式联动动效。  默认值：false，不启用链式联动。true，启用链式联动。 |

### multiSelectable8+

支持设备PhonePC/2in1TabletTVWearable

multiSelectable(value: boolean)

设置是否开启鼠标框选。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否开启鼠标框选。  默认值：false，关闭框选。true，开启框选。 |

### lanes9+

支持设备PhonePC/2in1TabletTVWearable

lanes(value: number | LengthConstrain, gutter?: Dimension)

设置List组件的布局列数或行数。gutter为列间距，当列数大于1时生效。

规则如下：

- lanes为指定的数量时，列宽由List组件的交叉轴尺寸除以列数得到。
- lanes设置了{minLength，maxLength}时，根据List组件的宽度自适应决定lanes数量（即列数），保证缩放过程中lane的宽度符合{minLength，maxLength}的限制。其中，minLength条件会被优先满足，即优先保证ListItem的交叉轴尺寸符合最小限制。
- lanes设置了{minLength，maxLength}，如果父组件交叉轴方向尺寸约束为无穷大时，固定按一列排列，List的列宽等于显示区域内最大的ListItem的列宽。
- ListItemGroup在多列模式下也是独占一行，ListItemGroup中的ListItem按照List组件的lanes属性设置值来布局。
- lanes设置了{minLength，maxLength}时，计算ListItemGroup中的列数时会按照ListItemGroup的交叉轴尺寸计算。当ListItemGroup交叉轴尺寸与List交叉轴尺寸不一致时ListItemGroup中的列数与List中的列数可能不一样。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | [LengthConstrain](ts-types.md#lengthconstrain) | 是 | List组件的布局列数或行数。  默认值：1  取值范围：[1, +∞) |
| gutter10+ | [Dimension](ts-types.md#dimension10) | 否 | 列间距。  默认值：0  取值范围：[0, +∞) |

### alignListItem9+

支持设备PhonePC/2in1TabletTVWearable

alignListItem(value: ListItemAlign)

设置List交叉轴方向宽度大于ListItem交叉轴宽度 \* lanes + (lanes - 1) \* gutter时，ListItem在List交叉轴方向的布局方式。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ListItemAlign](ts-container-list.md#listitemalign9枚举说明) | 是 | 交叉轴方向的布局方式。  默认值：ListItemAlign.Start |

### sticky9+

支持设备PhonePC/2in1TabletTVWearable

sticky(value: StickyStyle)

配合[ListItemGroup](ts-container-listitemgroup.md)组件使用，设置ListItemGroup中header是否要吸顶或footer是否要吸底。sticky属性可以设置为 StickyStyle.Header | StickyStyle.Footer 以同时支持header吸顶和footer吸底。从API version 20开始，sticky属性也可以设置为StickyStyle.BOTH，以同时支持header吸顶和footer吸底。

说明

由于浮点数计算精度，设置sticky后，在List滑动过程中小概率产生缝隙，可以通过[pixelRound](ts-universal-attributes-pixelroundforcomponent.md#pixelround)指定当前组件向下像素取整解决该问题。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [StickyStyle](ts-container-list.md#stickystyle9枚举说明) | 是 | ListItemGroup吸顶或吸底效果。  默认值：StickyStyle.None |

### scrollSnapAlign10+

支持设备PhonePC/2in1TabletTVWearable

scrollSnapAlign(value: ScrollSnapAlign)

设置列表项滚动结束对齐效果。

只支持item等高场景限位，不等高场景可能存在不准确的情况。对齐动画期间onWillScroll事件上报的滚动操作来源类型为ScrollSource.FLING。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ScrollSnapAlign](ts-container-list.md#scrollsnapalign10枚举说明) | 是 | 列表项滚动结束对齐效果。  默认值：ScrollSnapAlign.NONE |

### enableScrollInteraction10+

支持设备PhonePC/2in1TabletTVWearable

enableScrollInteraction(value: boolean)

设置是否支持滚动手势。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否支持滚动手势。设置为true时可以通过手指或者鼠标滚动，设置为false时无法通过手指或者鼠标滚动，但不影响控制器[Scroller](ts-container-scroll.md#scroller)的滚动接口。  默认值：true |

说明

组件无法通过鼠标按下拖动操作进行滚动。

### nestedScroll10+

支持设备PhonePC/2in1TabletTVWearable

nestedScroll(value: NestedScrollOptions)

设置前后两个方向的嵌套滚动模式，实现与父组件的滚动联动。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [NestedScrollOptions](ts-container-scrollable-common.md#nestedscrolloptions10对象说明) | 是 | 嵌套滚动选项。  默认值：{ scrollForward: NestedScrollMode.SELF_ONLY, scrollBackward: NestedScrollMode.SELF_ONLY } |

### friction10+

支持设备PhonePC/2in1TabletTVWearable

friction(value: number | Resource)

设置摩擦系数，手动划动滚动区域时生效，仅影响惯性滚动过程。设置为小于等于0的值时，按默认值处理。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | [Resource](ts-types.md#resource) | 是 | 摩擦系数。  默认值：非wearable设备为0.6，wearable设备为0.9。  从API version 11开始，非wearable设备默认值为0.7。  从API version 12开始，非wearable设备默认值为0.75。 |

### contentStartOffset11+

支持设备PhonePC/2in1TabletTVWearable

contentStartOffset(value: number)

设置内容区域起始偏移量。列表滚动到起始位置时，列表内容与列表显示区域边界保留指定距离。

contentStartOffset + contentEndOffset超过List内容区长度后contentStartOffset和contentEndOffset会置0。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 内容区域起始偏移量。  默认值：0  单位：vp  **说明：**  设置为负数时，按默认值处理。 |

### contentEndOffset11+

支持设备PhonePC/2in1TabletTVWearable

contentEndOffset(value: number)

设置内容区末尾偏移量。列表滚动到末尾位置时，列表内容与列表显示区域边界保留指定距离。

contentStartOffset + contentEndOffset超过List内容区长度后contentStartOffset和contentEndOffset会置0。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 内容区末尾偏移量。  默认值：0  单位：vp  **说明：**  设置为负数时，按默认值处理。 |

### childrenMainSize12+

支持设备PhonePC/2in1TabletTVWearable

childrenMainSize(value: ChildrenMainSize)

设置List组件的子组件在主轴方向的大小信息。

说明

- 该属性通过向List组件提供所有子组件在主轴方向的大小信息，确保在面对子组件主轴大小不一致、增删子组件、使用[scrollToIndex](ts-container-scroll.md#scrolltoindex)等场景时，List组件能够维护其滑动位置准确性。这样，[scrollTo](ts-container-scroll.md#scrollto)可以准确的跳转到指定位置，[currentOffset](ts-container-scroll.md#currentoffset)可以获取到当前准确的滑动位置，内置滚动条可以实现平滑移动无跳变。
- 当子组件是ListItemGroup时，需要根据ListItemGroup的列数、ListItemGroup中ListItem在主轴方向的间距以及ListItemGroup中header、footer和ListItem的大小，来准确计算出ListItemGroup在主轴方向的整体大小，并传递给List组件。
- 如果子组件有ListItemGroup，必须为每一个ListItemGroup设置[childrenMainSize](ts-container-listitemgroup.md#childrenmainsize12)属性。List组件和每一个ListItemGroup组件都要通过childrenMainSize属性接口一对一绑定一个ChildrenMainSize对象。
- 多列场景使用LazyForEach生成子组件时，需确保LazyForEach全部生成ListItemGroup组件或者全部生成ListItem组件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ChildrenMainSize](ts-container-scrollable-common.md#childrenmainsize12对象说明) | 是 | 该对象用来维护子组件在主轴方向的大小信息。 |

### maintainVisibleContentPosition12+

支持设备PhonePC/2in1TabletTVWearable

maintainVisibleContentPosition(enabled: boolean)

设置显示区域上方插入或删除数据时是否要保持可见内容位置不变。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 设置显示区域上方插入或删除数据时是否要保持可见内容位置不变。  默认值：false，显示区域上方插入或删除数据时可见内容位置会跟随变化。 true：显示区域上方插入或删除数据时可见内容位置不变。 |

说明

- 只有使用LazyForEach在显示区域外插入或删除数据时，属性设置为true才能保持可见内容位置不变。使用ForEach插入或删除数据、使用LazyForEach重新加载数据时，即使maintainVisibleContentPosition属性设置为true，可见区内容位置也会跟随变化。
- 从API version 20开始，使用[Repeat](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-rendering-control-repeat)在懒加载场景下，显示区域外插入或删除数据时，属性设置为true也能保持可见内容位置不变。
- maintainVisibleContentPosition属性设置为true后，在显示区域上方插入或删除数据，会触发onDidScroll、onScrollIndex事件。
- maintainVisibleContentPosition属性设置为true后，在多列场景下，一次插入或删除整行数据，可以保持可见内容位置不变，如果不是插入或删除整行数据，可见内容位置还是会发生变化。

### stackFromEnd19+

支持设备PhonePC/2in1TabletTVWearable

stackFromEnd(enabled: boolean)

设置List组件是否从末尾开始布局。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 设置List组件是否从末尾开始布局。  默认值：false，List从顶部开始布局。 true：List组件从末尾开始布局。 |

说明

- stackFromEnd属性设置为true后，当List内容小于List组件高度时，内容底部对齐。
- stackFromEnd属性设置为true后，显示区域内有ListItem变高，或有插入ListItem，内容上方的ListItem往上移动。
- stackFromEnd属性设置为true后，[ListOptions](ts-container-list.md#listoptions18对象说明)中initialIndex参数默认值为总item个数-1。

### focusWrapMode20+

支持设备PhonePC/2in1TabletTVWearable

focusWrapMode(mode: Optional<FocusWrapMode>)

设置方向键走焦模式。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mode | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[FocusWrapMode](ts-appendix-enums.md#focuswrapmode20)> | 是 | 交叉轴方向键走焦模式。  默认值：FocusWrapMode.DEFAULT  **说明：**  异常值按默认值处理，即交叉轴方向键不能换行。 |

### syncLoad20+

支持设备PhonePC/2in1TabletTVWearable

syncLoad(enable: boolean)

设置是否同步加载List区域内所有子组件。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 是否同步加载List区域内所有子组件。  true表示同步加载，false表示异步加载。默认值：true。  **说明：**  设置为false时，在首次显示、不带动画scrollToIndex跳转场景，若当帧布局耗时超过50ms，会将List区域内尚未布局的子组件延后到下一帧进行布局。 |

### editMode(deprecated)

支持设备PhonePC/2in1TabletTVWearable

editMode(value: boolean)

设置当前List组件是否处于可编辑模式。可参考[示例3](ts-container-list.md#示例3设置编辑模式)实现删除选中的list项。

从API version 9开始废弃不再使用，无替代接口。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 当前List组件是否处于可编辑模式。  默认值：false，当前List组件不处于可编辑模式。 |

## ListItemAlign9+枚举说明

支持设备PhonePC/2in1TabletTVWearable

设置子组件在List交叉轴方向的对齐方式。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Start | 0 | ListItem在List中，交叉轴方向首部对齐。 |
| Center | 1 | ListItem在List中，交叉轴方向居中对齐。 |
| End | 2 | ListItem在List中，交叉轴方向尾部对齐。 |

## StickyStyle9+枚举说明

支持设备PhonePC/2in1TabletTVWearable

ListItemGroup吸顶或吸底效果枚举。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| None | 0 | ListItemGroup的header不吸顶，footer不吸底。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Header | 1 | ListItemGroup的header吸顶，footer不吸底。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Footer | 2 | ListItemGroup的footer吸底，header不吸顶。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| BOTH20+ | 3 | ListItemGroup的header吸顶，footer吸底。  **卡片能力：** 从API version 20开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## ScrollSnapAlign10+枚举说明

支持设备PhonePC/2in1TabletTVWearable

设置列表项滚动结束对齐效果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NONE | 0 | 默认无项目滚动对齐效果。 |
| START | 1 | 视图中的第一项将在列表的开头对齐。  **说明：**  当列表位移至末端，需要将末端的item完整显示，可能出现开头不对齐的情况。 |
| CENTER | 2 | 视图中的中间项将在列表中心对齐。  **说明：**  顶端和末尾的item都可以在列表中心对齐，列表显示可能露出空白。 |
| END | 3 | 视图中的最后一项将在列表末尾对齐。  **说明：**  当列表位移至顶端，需要将顶端的item完整显示，可能出现末尾不对齐的情况。 |

## CloseSwipeActionOptions11+对象说明

支持设备PhonePC/2in1TabletTVWearable

收起[EXPANDED](ts-container-listitem.md#swipeactionstate11枚举说明)状态[ListItem](ts-container-listitem.md)回调事件集合，用于设置收起动画完成后回调事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| onFinish | ()=>void | 否 | 是 | 在收起动画完成后触发。 |

## ListDividerOptions18+对象说明

支持设备PhonePC/2in1TabletTVWearable

用于设置List或ListItemGroup组件的分割线样式。

说明

为规范匿名对象的定义，API 18版本修改了此处的元素定义。其中，保留了历史匿名对象的起始版本信息，会出现外层元素@since版本号高于内层元素版本号的情况，但这不影响接口的使用。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| strokeWidth7+ | [Length](ts-types.md#length) | 否 | 否 | 分割线的线宽。  单位：vp  **说明：**  设置为负数，百分比，或者大于等于List内容区长度时，按0处理。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| color7+ | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 分割线颜色。  默认值：0x08000000  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| startMargin7+ | [Length](ts-types.md#length) | 否 | 是 | 分割线与列表侧边起始端的距离。  默认值：0  单位：vp  **说明：**  设置为负数或者百分比时，按默认值处理。  endMargin + startMargin 超过列宽度后startMargin和endMargin均会被置0。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| endMargin7+ | [Length](ts-types.md#length) | 否 | 是 | 分割线与列表侧边结束端的距离。  默认值：0  单位：vp  **说明：**  设置为负数或者百分比时，按默认值处理。  endMargin + startMargin 超过列宽度后startMargin和endMargin均会被置0。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](ts-component-general-events.md)和[滚动组件通用事件](ts-container-scrollable-common.md#事件)外，还支持以下事件：

### onScrollIndex

支持设备PhonePC/2in1TabletTVWearable

onScrollIndex(event: (start: number, end: number, center: number) => void)

有子组件划入或划出List显示区域时触发。计算索引值时，ListItemGroup作为一个整体占一个索引值，不计算ListItemGroup内部ListItem的索引值。

List的边缘效果为弹簧效果时，在List划动到边缘继续划动和松手回弹过程不会触发onScrollIndex事件。

触发该事件的条件：列表初始化时会触发一次，List显示区域内第一个子组件的索引值或最后一个子组件的索引值有变化时会触发。

从API version 10开始，List显示区域中间位置子组件变化时也会触发该事件。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| start | number | 是 | List显示区域内第一个子组件的索引值 |
| end | number | 是 | List显示区域内最后一个子组件的索引值。 |
| center10+ | number | 是 | List显示区域内中间位置子组件的索引值。 |

### onReachStart

支持设备PhonePC/2in1TabletTVWearable

onReachStart(event: () => void)

列表到达起始位置时触发。

List初始化时如果initialIndex为0会触发一次，List滚动到起始位置时触发一次。List边缘效果为弹簧效果时，划动经过起始位置时触发一次，回弹回起始位置时再触发一次。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | () => void | 是 | 列表到达起始位置时触发的回调。 |

### onReachEnd

支持设备PhonePC/2in1TabletTVWearable

onReachEnd(event: () => void)

列表到达末尾位置时触发事件。当最后一个子组件因滚动或内容/布局变化出现在列表视窗中时，触发此回调。

当子组件未撑满列表，无须滚动即可直接在列表内完整展示时，首次加载也会触发此事件。

List边缘效果为弹簧效果时，划动经过末尾位置时触发一次，回弹回末尾位置时再触发一次。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | () => void | 是 | 列表到达末尾位置时触发的回调。 |

### onScrollFrameBegin9+

支持设备PhonePC/2in1TabletTVWearable

onScrollFrameBegin(event: OnScrollFrameBeginCallback)

该接口回调时，事件参数传入即将发生的滑动量，事件处理函数中可根据应用场景计算实际需要的滑动量并作为事件处理函数的返回值返回，列表将按照返回值的实际滑动量进行滑动。

当listDirection的值为Axis.Vertical时，返回垂直方向滑动量，当listDirection的值为Axis.Horizontal时，返回水平方向滑动量。

满足以下任一条件时触发该事件：

1. 用户交互（如手指滑动、键鼠操作等）触发滚动。
2. List惯性滚动。
3. 调用[fling](ts-container-scroll.md#fling12)接口触发滚动。

不触发该事件的条件：

1. 调用除[fling](ts-container-scroll.md#fling12)接口外的其他滚动控制接口。
2. 越界回弹。
3. 拖动滚动条。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [OnScrollFrameBeginCallback](ts-container-scroll.md#onscrollframebegincallback18) | 是 | 每帧滚动开始回调函数。 |

### onScrollStart9+

支持设备PhonePC/2in1TabletTVWearable

onScrollStart(event: () => void)

列表滑动开始时触发。手指拖动列表或列表的滚动条触发的滑动开始时，会触发该事件。使用[Scroller](ts-container-scroll.md#scroller)滑动控制器触发的带动画的滑动，动画开始时会触发该事件。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | () => void | 是 | 列表滑动开始时触发的回调。 |

### onScrollStop

支持设备PhonePC/2in1TabletTVWearable

onScrollStop(event: () => void)

列表滑动停止时触发。手拖动列表或列表的滚动条触发的滑动，手离开屏幕后滑动停止时会触发该事件。使用[Scroller](ts-container-scroll.md#scroller)滑动控制器触发的带动画的滑动，动画停止会触发该事件。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | () => void | 是 | 列表滑动停止时触发的回调。 |

### onItemMove

支持设备PhonePC/2in1TabletTVWearable

onItemMove(event: (from: number, to: number) => boolean)

列表元素发生移动时触发。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| from | number | 是 | 移动前索引值。 |
| to | number | 是 | 移动后索引值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否已经移动。返回值为true时列表元素发生移动，返回值为false时列表元素没有移动。 |

### onItemDragStart8+

支持设备PhonePC/2in1TabletTVWearable

onItemDragStart(event: (event: ItemDragInfo, itemIndex: number) => ((() => any) | void))

开始拖拽列表元素时触发。

不支持拖动到List边缘时触发List的自动滚动，可以使用ForEach、LazyForEach、Repeat的[onMove](ts-universal-attributes-drag-sorting.md#onmove)接口实现该效果，参考[示例12（使用OnMove进行拖拽）](ts-container-list.md#示例12使用onmove进行拖拽)。但需注意[onMove](ts-universal-attributes-drag-sorting.md#onmove)接口不支持跨ListItemGroup拖拽。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [ItemDragInfo](ts-container-scrollable-common.md#itemdraginfo对象说明) | 是 | 拖拽点的信息。 |
| itemIndex | number | 是 | 被拖拽列表元素索引值。 |

### onItemDragEnter8+

支持设备PhonePC/2in1TabletTVWearable

onItemDragEnter(event: (event: ItemDragInfo) => void)

拖拽列表元素进入列表范围内时触发。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [ItemDragInfo](ts-container-scrollable-common.md#itemdraginfo对象说明) | 是 | 拖拽点的信息。 |

### onItemDragMove8+

支持设备PhonePC/2in1TabletTVWearable

onItemDragMove(event: (event: ItemDragInfo, itemIndex: number, insertIndex: number) => void)

拖拽列表元素在列表范围内移动时触发。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [ItemDragInfo](ts-container-scrollable-common.md#itemdraginfo对象说明) | 是 | 拖拽点的信息。 |
| itemIndex | number | 是 | 拖拽起始位置。 |
| insertIndex | number | 是 | 拖拽插入位置。 |

### onItemDragLeave8+

支持设备PhonePC/2in1TabletTVWearable

onItemDragLeave(event: (event: ItemDragInfo, itemIndex: number) => void)

拖拽列表元素离开列表范围时触发。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [ItemDragInfo](ts-container-scrollable-common.md#itemdraginfo对象说明) | 是 | 拖拽点的信息。 |
| itemIndex | number | 是 | 拖拽离开的列表元素索引值。 |

### onItemDrop8+

支持设备PhonePC/2in1TabletTVWearable

onItemDrop(event: (event: ItemDragInfo, itemIndex: number, insertIndex: number, isSuccess: boolean) => void)

绑定该事件的列表可作为拖拽释放目标，当在列表范围内停止拖拽时触发。

跨List拖拽时，当拖拽释放的位置绑定了onItemDrop时isSuccess为true，否则为false。List内部拖拽时，isSuccess为onItemMove事件的返回值。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [ItemDragInfo](ts-container-scrollable-common.md#itemdraginfo对象说明) | 是 | 拖拽点的信息。 |
| itemIndex | number | 是 | 拖拽起始位置。 |
| insertIndex | number | 是 | 拖拽插入位置。 |
| isSuccess | boolean | 是 | 是否成功释放。返回值为true时列表元素成功释放，返回值为false时列表元素没有成功释放。 |

### onScrollVisibleContentChange12+

支持设备PhonePC/2in1TabletTVWearable

onScrollVisibleContentChange(handler: OnScrollVisibleContentChangeCallback)

有子组件划入或划出List显示区域时触发。计算触发条件时，每一个ListItem、ListItemGroup中的header或footer都算一个子组件。

List的边缘效果为弹簧效果时，在List划动到边缘继续划动和松手回弹过程不会触发onScrollVisibleContentChange事件。

触发该事件的条件：列表初始化时会触发一次，List显示区域内第一个子组件的索引值或最后一个子组件的索引值有变化时会触发。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [OnScrollVisibleContentChangeCallback](ts-container-list.md#onscrollvisiblecontentchangecallback12) | 是 | 当前显示内容发生改变的时候触发回调。 |

### onItemDelete(deprecated)

支持设备PhonePC/2in1TabletTVWearable

onItemDelete(event: (index: number) => boolean)

当List组件在编辑模式时，点击ListItem右边出现的删除按钮时触发。

从API version 9开始废弃不再使用，无替代接口。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 被删除的列表项的索引值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否已经删除。 |

### onScroll(deprecated)

支持设备PhonePC/2in1TabletTVWearable

onScroll(event: (scrollOffset: number, scrollState: [ScrollState](ts-container-list.md#scrollstate枚举说明)) => void)

列表滑动时触发。

从API version 12开始废弃不再使用，推荐使用[onDidScroll](ts-container-scrollable-common.md#ondidscroll12)事件替代。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scrollOffset | number | 是 | 每帧滚动的偏移量，List的内容向上滚动时偏移量为正，向下滚动时偏移量为负。  单位vp。 |
| scrollState | [ScrollState](ts-container-list.md#scrollstate枚举说明) | 是 | 当前滑动状态。 |

## ScrollState枚举说明

支持设备PhonePC/2in1TabletTVWearable

滑动状态枚举。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Idle | 0 | 空闲状态。滚动状态回归空闲时触发，控制器提供的无动画方法控制滚动时触发。 |
| Scroll | 1 | 滚动状态。手指拖动List，拖动滚动条和滚动鼠标滚轮时触发。 |
| Fling | 2 | 惯性滚动状态。动画控制的滚动都会触发。包括快速划动松手后的惯性滚动，  划动到边缘回弹的滚动，快速拖动内置滚动条松手后的惯性滚动，  使用滚动控制器提供的带动画的方法控制的滚动。 |

## ListScroller11+

支持设备PhonePC/2in1TabletTVWearable

List组件的滚动控制器，通过它控制List组件的滚动，仅支持一对一绑定到List组件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

说明

ListScroller继承自[Scroller](ts-container-scroll.md#scroller)，具有[Scroller](ts-container-scroll.md#scroller)的全部方法。

### 导入对象

收起

自动换行

深色代码主题

复制

```css
1. listScroller: ListScroller = new ListScroller();
```

### getItemRectInGroup11+

支持设备PhonePC/2in1TabletTVWearable

getItemRectInGroup(index: number, indexInGroup: number): RectResult

获取[ListItemGroup](ts-container-listitemgroup.md)中的[ListItem](ts-container-listitem.md)的大小和相对于List的位置。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | ListItemGroup在List中的索引值。 |
| indexInGroup | number | 是 | ListItem在ListItemGroup中的索引值。 |

说明

- index必须是当前显示区域显示的子组件的索引值，否则视index为非法值。
- 索引值为index的子组件必须是ListItemGroup，否则视index为非法值。
- indexInGroup必须是当前显示区域内ListItemGroup中显示的ListItem的索引值，否则视indexInGroup为非法值。
- index或者indexInGroup为非法值时返回的大小和位置均为0。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [RectResult](ts-universal-attributes-on-child-touch-test.md#rectresult) | ListItemGroup中的ListItem的大小和相对于List的位置。  单位：vp。 |

**错误码**：

以下错误码详细介绍请参考[通用错误码](errorcode-universal.md)和[滚动类组件错误码](errorcode-scroll.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100004 | Controller not bound to component. |

### getVisibleListContentInfo14+

支持设备PhonePC/2in1TabletTVWearable

getVisibleListContentInfo(x: number, y: number): VisibleListContentInfo

根据坐标获取子组件的索引信息。

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | x轴坐标，单位为vp。 |
| y | number | 是 | y轴坐标，单位为vp。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [VisibleListContentInfo](ts-container-list.md#visiblelistcontentinfo12对象说明) | 入参坐标处的子组件的索引信息。 |

说明

- 入参坐标(x, y)的基准点是List组件的位置。
- 如果该坐标位置处于ListItem范围内，且该ListItem父组件是List，则返回值对象成员index为该ListItem在List中的索引值，itemGroupArea返回undefined，itemIndexInGroup返回undefined。
- 如果该坐标位置处于ListItem范围内，且该ListItem父组件是ListItemGroup，则返回值对象成员index为该ListItemGroup在List中的索引值，itemGroupArea返回ListItemGroupArea.IN_LIST_ITEM_AREA，itemIndexInGroup返回该ListItem在ListItemGroup中的索引值。
- 如果该坐标位置不处于ListItem范围内，但是处于ListItemGroup的header或者footer范围内，则返回值对象成员index为该ListItemGroup在List中的索引值，itemIndexInGroup返回undefined。如果坐标位置处于header范围，itemGroupArea返回ListItemGroupArea.IN_HEADER_AREA。如果坐标位置处于footer范围，itemGroupArea返回ListItemGroupArea.IN_FOOTER_AREA。
- 如果该坐标位置既不处于ListItem范围内，也不处于ListItemGroup的header或者footer范围内，但是处于ListItemGroup的范围内，则返回值对象成员index为该ListItemGroup在List中的索引值，itemIndexInGroup返回undefined，itemGroupArea返回ListItemGroupArea.NONE。
- 如果该坐标位置既不处于ListItem范围内，也不处于ListItemGroup的范围内，则返回值对象成员index为-1，itemIndexInGroup返回undefined，itemGroupArea返回undefined。

**错误码**：

以下错误码详细介绍请参考[通用错误码](errorcode-universal.md)和[滚动类组件错误码](errorcode-scroll.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100004 | The controller not bound to component. |

### scrollToItemInGroup11+

支持设备PhonePC/2in1TabletTVWearable

scrollToItemInGroup(index: number, indexInGroup: number, smooth?: boolean, align?: ScrollAlign): void

滑动到指定的ListItemGroup中指定的ListItem。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 要滑动到的目标元素所在的ListItemGroup在当前容器中的索引值。  **说明：**  index值设置成负值或者大于当前容器子组件的最大索引值，视为异常值，本次跳转不生效。 |
| indexInGroup | number | 是 | 要滑动到的目标元素在index指定的ListItemGroup中的索引值。  **说明：**  indexInGroup值设置成负值或者大于index指定的ListItemGroup容器子组件的最大索引值，视为异常值，本次跳转不生效。 |
| smooth | boolean | 否 | 设置该次滑动是否有动效，true表示有动效，false表示没有动效。  默认值：false  **说明：**  开启动效时，会对经过的所有item进行加载和布局计算，当大量加载item时会导致性能问题。 |
| align | [ScrollAlign](ts-container-scroll.md#scrollalign10枚举说明) | 否 | 指定滑动到的元素与当前容器的对齐方式。  默认值：ScrollAlign.START。 |

**错误码**：

以下错误码详细介绍请参考[通用错误码](errorcode-universal.md)和[滚动类组件错误码](errorcode-scroll.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100004 | Controller not bound to component. |

### closeAllSwipeActions11+

支持设备PhonePC/2in1TabletTVWearable

closeAllSwipeActions(options?: CloseSwipeActionOptions): void

将[EXPANDED](ts-container-listitem.md#swipeactionstate11枚举说明)状态的[ListItem](ts-container-listitem.md)收起，并设置回调事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [CloseSwipeActionOptions](ts-container-list.md#closeswipeactionoptions11对象说明) | 否 | 收起[EXPANDED](ts-container-listitem.md#swipeactionstate11枚举说明)状态的[ListItem](ts-container-listitem.md)的回调事件集合。 |

**错误码**：

以下错误码详细介绍请参考[通用错误码](errorcode-universal.md)和[滚动类组件错误码](errorcode-scroll.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100004 | Controller not bound to component. |

说明

- ListScroller必须绑定到List组件上。

## OnScrollVisibleContentChangeCallback12+

支持设备PhonePC/2in1TabletTVWearable

type OnScrollVisibleContentChangeCallback = (start: VisibleListContentInfo, end: VisibleListContentInfo) => void

有子组件划入或划出List显示区域时触发。

start和end的index同时返回-1，代表List从有数据变成空的List。

start和end的index同时返回0，代表List内只有一个子组件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| start | [VisibleListContentInfo](ts-container-list.md#visiblelistcontentinfo12对象说明) | 是 | 1. 通过该参数获取List显示区域第一个子组件在List中的索引值。  2. 如果当前List显示区域第一个子组件是ListItemGroup，可以获取当前List显示区域第一个组件属于该ListItemGroup的哪一区域。  3. 如果当前List显示区域第一个组件是ListItemGroup内的ListItem，可以获取该ListItem在ListItemGroup内的索引值。 |
| end | [VisibleListContentInfo](ts-container-list.md#visiblelistcontentinfo12对象说明) | 是 | 1. 通过该参数获取List显示区域最后一个子组件在List中的索引值。  2. 如果当前List显示区域最后一个子组件是ListItemGroup，可以获取当前List显示区域最后一个组件属于该ListItemGroup的哪一区域。  3. 如果当前List显示区域最后一个组件是ListItemGroup内的ListItem，可以获取该ListItem在ListItemGroup内的索引值。 |

## VisibleListContentInfo12+对象说明

支持设备PhonePC/2in1TabletTVWearable

用于表示List可见内容区子组件的详细信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| index | number | 否 | 否 | 表示ListItem或ListItemGroup在List中的索引值。 |
| itemGroupArea | [ListItemGroupArea](ts-container-list.md#listitemgrouparea12枚举说明) | 否 | 是 | 表示处于ListItemGroup的哪一个区域。 |
| itemIndexInGroup | number | 否 | 是 | 表示ListItem在ListItemGroup中的索引值。 |

## ListItemGroupArea12+枚举说明

支持设备PhonePC/2in1TabletTVWearable

枚举了ListItemGroup各个区域。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NONE | 0 | ListItemGroup内部ListItem区域、header区域以及footer区域以外的区域。 |
| IN_LIST_ITEM_AREA | 1 | ListItemGroup内部ListItem区域。 |
| IN_HEADER_AREA | 2 | ListItemGroup内部header区域。 |
| IN_FOOTER_AREA | 3 | ListItemGroup内部footer区域。 |

## UIListEvent19+

支持设备PhonePC/2in1TabletTVWearable

frameNode中[getEvent('List')](js-apis-arkui-framenode.md#geteventlist19)方法的返回值，可用于给List节点设置滚动事件。

UIListEvent继承于[UIScrollableCommonEvent](ts-container-scrollable-common.md#uiscrollablecommonevent19)。

### setOnWillScroll19+

支持设备PhonePC/2in1TabletTVWearable

setOnWillScroll(callback: OnWillScrollCallback | undefined): void

设置[onWillScroll](ts-container-scrollable-common.md#onwillscroll12)事件的回调。

方法入参为undefined时，会重置事件回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnWillScrollCallback](ts-container-scrollable-common.md#onwillscrollcallback12) | undefined | 是 | onWillScroll事件的回调函数。 |

### setOnDidScroll19+

支持设备PhonePC/2in1TabletTVWearable

setOnDidScroll(callback: OnScrollCallback | undefined): void

设置[onDidScroll](ts-container-scrollable-common.md#ondidscroll12)事件的回调。

方法入参为undefined时，会重置事件回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnScrollCallback](ts-container-scrollable-common.md#onscrollcallback12) | undefined | 是 | onDidScroll事件的回调函数。 |

### setOnScrollIndex19+

支持设备PhonePC/2in1TabletTVWearable

setOnScrollIndex(callback: OnListScrollIndexCallback | undefined): void

设置[onScrollIndex](ts-container-list.md#onscrollindex)事件的回调。

方法入参为undefined时，会重置事件回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnListScrollIndexCallback](ts-container-list.md#onlistscrollindexcallback19) | undefined | 是 | onScrollIndex事件的回调函数。 |

### setOnScrollVisibleContentChange19+

支持设备PhonePC/2in1TabletTVWearable

setOnScrollVisibleContentChange(callback: OnScrollVisibleContentChangeCallback | undefined): void

设置[onScrollVisibleContentChange](ts-container-list.md#onscrollvisiblecontentchange12)事件的回调。

方法入参为undefined时，会重置事件回调。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnScrollVisibleContentChangeCallback](ts-container-list.md#onscrollvisiblecontentchangecallback12) | undefined | 是 | onScrollVisibleContentChange事件的回调函数。 |

## OnListScrollIndexCallback19+

支持设备PhonePC/2in1TabletTVWearable

type OnListScrollIndexCallback = (start: number, end: number, center: number) => void

List组件可见区域item变化事件的回调类型。

**卡片能力：** 从API version 19开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| start | number | 是 | List显示区域内第一个子组件的索引值。 |
| end | number | 是 | List显示区域内最后一个子组件的索引值。 |
| center | number | 是 | List显示区域内中间位置子组件的索引值。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（添加滚动事件）

该示例实现了设置纵向列表，并在当前显示界面发生改变时回调索引。

ListDataSource实现了LazyForEach数据源接口[IDataSource](ts-rendering-control-lazyforeach.md#idatasource)，用于通过LazyForEach给List提供子组件。

收起

自动换行

深色代码主题

复制

```typescript
1. // ListDataSource.ets
2. export class ListDataSource implements IDataSource {
3. private list: number[] = [];
4. private listeners: DataChangeListener[] = [];

6. constructor(list: number[]) {
7. this.list = list;
8. }

10. totalCount(): number {
11. return this.list.length;
12. }

14. getData(index: number): number {
15. return this.list[index];
16. }

18. registerDataChangeListener(listener: DataChangeListener): void {
19. if (this.listeners.indexOf(listener) < 0) {
20. this.listeners.push(listener);
21. }
22. }

24. unregisterDataChangeListener(listener: DataChangeListener): void {
25. const pos = this.listeners.indexOf(listener);
26. if (pos >= 0) {
27. this.listeners.splice(pos, 1);
28. }
29. }

31. // 通知控制器数据删除
32. notifyDataDelete(index: number): void {
33. this.listeners.forEach(listener => {
34. listener.onDataDelete(index);
35. });
36. }

38. // 通知控制器添加数据
39. notifyDataAdd(index: number): void {
40. this.listeners.forEach(listener => {
41. listener.onDataAdd(index);
42. });
43. }

45. // 在指定索引位置删除一个元素
46. public deleteItem(index: number): void {
47. this.list.splice(index, 1);
48. this.notifyDataDelete(index);
49. }

51. // 在指定索引位置插入一个元素
52. public insertItem(index: number, data: number): void {
53. this.list.splice(index, 0, data);
54. this.notifyDataAdd(index);
55. }
56. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ListDataSource } from './ListDataSource';

4. @Entry
5. @Component
6. struct ListExample {
7. private arr: ListDataSource = new ListDataSource([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]);

9. build() {
10. Column() {
11. List({ space: 20, initialIndex: 0 }) {
12. LazyForEach(this.arr, (item: number) => {
13. ListItem() {
14. Text('' + item)
15. .width('100%').height(100).fontSize(16)
16. .textAlign(TextAlign.Center).borderRadius(10).backgroundColor(0xFFFFFF)
17. }
18. }, (item: number) => item.toString())
19. }
20. .listDirection(Axis.Vertical) // 排列方向
21. .scrollBar(BarState.Off)
22. .friction(0.6)
23. .divider({ strokeWidth: 2, color: 0xFFFFFF, startMargin: 20, endMargin: 20 }) // 每行之间的分界线
24. .edgeEffect(EdgeEffect.Spring) // 边缘效果设置为Spring
25. .onScrollIndex((firstIndex: number, lastIndex: number, centerIndex: number) => {
26. console.info('first' + firstIndex);
27. console.info('last' + lastIndex);
28. console.info('center' + centerIndex);
29. })
30. .onScrollVisibleContentChange((start: VisibleListContentInfo, end: VisibleListContentInfo) => {
31. console.info(' start index: ' + start.index +
32. ' start item group area: ' + start.itemGroupArea +
33. ' start index in group: ' + start.itemIndexInGroup);
34. console.info(' end index: ' + end.index +
35. ' end item group area: ' + end.itemGroupArea +
36. ' end index in group: ' + end.itemIndexInGroup);
37. })
38. .onDidScroll((scrollOffset: number, scrollState: ScrollState) => {
39. console.info(`onScroll scrollState = ScrollState` + scrollState + `, scrollOffset = ` + scrollOffset);
40. })
41. .width('90%')
42. }
43. .width('100%')
44. .height('100%')
45. .backgroundColor(0xDCDCDC)
46. .padding({ top: 5 })
47. }
48. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163427.85211362409779434373493587943752:50001231000000:2800:066125F0EDBDBED4B72712115AF7199FB88EC07EE6F0A278E03B7902F489FE22.gif)

### 示例2（设置子元素对齐）

该示例展示了不同ListItemAlign枚举值下，List组件交叉轴方向子元素对齐效果。

ListDataSource说明及完整代码参考[示例1添加滚动事件](ts-container-list.md#示例1添加滚动事件)。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ListDataSource } from './ListDataSource';

4. @Entry
5. @Component
6. struct ListLanesExample {
7. arr: ListDataSource = new ListDataSource([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19]);
8. @State alignListItem: ListItemAlign = ListItemAlign.Start;

10. build() {
11. Column() {
12. List({ space: 20, initialIndex: 0 }) {
13. LazyForEach(this.arr, (item: string) => {
14. ListItem() {
15. Text('' + item)
16. .width('100%')
17. .height(100)
18. .fontSize(16)
19. .textAlign(TextAlign.Center)
20. .borderRadius(10)
21. .backgroundColor(0xFFFFFF)
22. }
23. .border({ width: 2, color: Color.Green })
24. }, (item: string) => item)
25. }
26. .height(300)
27. .width('90%')
28. .friction(0.6)
29. .border({ width: 3, color: Color.Red })
30. .lanes({ minLength: 40, maxLength: 40 })
31. .alignListItem(this.alignListItem)
32. .scrollBar(BarState.Off)

34. Button('点击更改alignListItem:' + this.alignListItem).onClick(() => {
35. if (this.alignListItem == ListItemAlign.Start) {
36. this.alignListItem = ListItemAlign.Center;
37. } else if (this.alignListItem == ListItemAlign.Center) {
38. this.alignListItem = ListItemAlign.End;
39. } else {
40. this.alignListItem = ListItemAlign.Start;
41. }
42. })
43. }.width('100%').height('100%').backgroundColor(0xDCDCDC).padding({ top: 5 })
44. }
45. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163427.58904665335645877634024129725143:50001231000000:2800:F6CF094DFFA428E5E9E8CADE1978EA24C7DCECB96DCA1A1D9B639755B424146B.gif)

### 示例3（设置编辑模式）

该示例展示了如何设置当前List组件是否处于可编辑模式。

ListDataSource说明及完整代码参考[示例1添加滚动事件](ts-container-list.md#示例1添加滚动事件)。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ListDataSource } from './ListDataSource';

4. @Entry
5. @Component
6. struct ListExample {
7. arr: ListDataSource=new ListDataSource([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]);
8. @State editFlag: boolean = false;

10. build() {
11. Stack({ alignContent: Alignment.TopStart }) {
12. Column() {
13. List({ space: 20, initialIndex: 0 }) {
14. LazyForEach(this.arr, (item: number, index?: number) => {
15. ListItem() {
16. Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Center }) {
17. Text('' + item)
18. .width('100%')
19. .height(80)
20. .fontSize(20)
21. .textAlign(TextAlign.Center)
22. .borderRadius(10)
23. .backgroundColor(0xFFFFFF)
24. .flexShrink(1)
25. if (this.editFlag) {
26. Button() {
27. Text('delete').fontSize(16)
28. }.width('30%').height(40)
29. .onClick(() => {
30. if (index != undefined) {
31. console.info(this.arr.getData(index) + 'Delete');
32. this.arr.deleteItem(index);
33. console.info(JSON.stringify(this.arr));
34. this.editFlag = false;
35. }
36. }).stateEffect(true)
37. }
38. }
39. }
40. }, (item: number) => item.toString())
41. }.width('90%')
42. .scrollBar(BarState.Off)
43. .friction(0.6)
44. }.width('100%')

46. Button('edit list')
47. .onClick(() => {
48. this.editFlag = !this.editFlag;
49. }).margin({ top: 5, left: 20 })
50. }.width('100%').height('100%').backgroundColor(0xDCDCDC).padding({ top: 5 })
51. }
52. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.97237223551335822807596121915410:50001231000000:2800:EA6AA8699130F101372B6391BFDCF52B0D4782915D2D3B042EADDC7A9B8922D1.gif)

### 示例4（设置限位对齐）

该示例展示了List组件设置居中限位的实现效果。

ListDataSource说明及完整代码参考[示例1添加滚动事件](ts-container-list.md#示例1添加滚动事件)。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ListDataSource } from './ListDataSource';

4. @Entry
5. @Component
6. struct ListExample {
7. private arr: ListDataSource=new ListDataSource([]);
8. private scrollerForList: Scroller = new Scroller();

10. aboutToAppear() {
11. let list: number[] = [];
12. for (let i = 0; i < 20; i++) {
13. list.push(i);
14. }
15. this.arr = new ListDataSource(list);
16. }

18. build() {
19. Column() {
20. Row() {
21. List({ space: 20, initialIndex: 3, scroller: this.scrollerForList }) {
22. LazyForEach(this.arr, (item: number) => {
23. ListItem() {
24. Text('' + item)
25. .width('100%').height(100).fontSize(16)
26. .textAlign(TextAlign.Center)
27. }
28. .borderRadius(10).backgroundColor(0xFFFFFF)
29. .width('60%')
30. .height('80%')
31. }, (item: number) => JSON.stringify(item))
32. }
33. .chainAnimation(true)
34. .edgeEffect(EdgeEffect.Spring)
35. .listDirection(Axis.Horizontal)
36. .height('100%')
37. .width('100%')
38. .scrollSnapAlign(ScrollSnapAlign.CENTER)
39. .borderRadius(10)
40. .backgroundColor(0xDCDCDC)
41. }
42. .width('100%')
43. .height('100%')
44. .backgroundColor(0xDCDCDC)
45. .padding({ top: 10 })
46. }
47. }
48. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.12308647911422253163852311149530:50001231000000:2800:39BE3B8E9E333FFD9BCED5F61FE672A88539CECDFE3C13D088AC8E60944E8119.gif)

### 示例5（跳转准确）

该示例通过设置childrenMainSize属性，实现了List在子组件高度不一致时调用scrollTo接口也可以跳转准确。

如果配合状态管理V2使用，详情见：[List与makeObserved](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-v1-v2-migration-application-and-others#滑动组件)。

ListDataSource说明及完整代码参考[示例1添加滚动事件](ts-container-list.md#示例1添加滚动事件)。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ListDataSource } from './ListDataSource';

4. @Entry
5. @Component
6. struct ListExample {
7. private arr: ListDataSource = new ListDataSource([]);
8. private scroller: ListScroller = new ListScroller();
9. @State listSpace: number = 10;
10. @State listChildrenSize: ChildrenMainSize = new ChildrenMainSize(100);
11. aboutToAppear(){
12. // 初始化数据源。
13. let list: number[] = [];
14. for (let i = 0; i < 10; i++) {
15. list.push(i);
16. }
17. this.arr = new ListDataSource(list);
18. // 前5个item的主轴大小不是默认大小100，因此需要通过ChildrenMainSize通知List。
19. this.listChildrenSize.splice(0, 5, [300, 300, 300, 300, 300]);
20. }

22. build() {
23. Column() {
24. List({ space: this.listSpace, initialIndex: 4, scroller: this.scroller }) {
25. LazyForEach(this.arr, (item: number) => {
26. ListItem() {
27. Text('item-' + item)
28. .height( item < 5 ? 300 : this.listChildrenSize.childDefaultSize)
29. .width('90%')
30. .fontSize(16)
31. .textAlign(TextAlign.Center)
32. .borderRadius(10)
33. .backgroundColor(0xFFFFFF)
34. }
35. }, (item: string) => item)
36. }
37. .backgroundColor(Color.Gray)
38. .layoutWeight(1)
39. .scrollBar(BarState.On)
40. .childrenMainSize(this.listChildrenSize)
41. .alignListItem(ListItemAlign.Center)
42. Row(){
43. Button() { Text('item size + 50') }.onClick(()=>{
44. this.listChildrenSize.childDefaultSize += 50;
45. }).height('50%').width('30%')
46. Button() { Text('item size - 50') }.onClick(()=>{
47. if (this.listChildrenSize.childDefaultSize === 0) {
48. return;
49. }
50. this.listChildrenSize.childDefaultSize -= 50;
51. }).height('50%').width('30%')
52. Button() { Text('scrollTo (0, 310)') }.onClick(()=>{
53. // 310: 跳转到item 1顶部与List顶部平齐的位置。
54. // 如果不设置childrenMainSize，item高度不一致时scrollTo会不准确。
55. this.scroller.scrollTo({ xOffset: 0, yOffset: 310 })
56. }).height('50%').width('30%')
57. }.height('20%')
58. }
59. }
60. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.23680862505501102845277883317688:50001231000000:2800:AC5C225F70ADEEC75D0950861226E6E4375F29D0CAF4DA6914B8190F679A419C.gif)

### 示例6（获得子组件索引信息）

该示例展示了含有group时，获得List组件的Item索引相关信息。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. class TimeTableDataSource implements IDataSource {
3. private list: TimeTable[] = [];

5. constructor(list: TimeTable[]) {
6. this.list = list;
7. }

9. totalCount(): number {
10. return this.list.length;
11. }

13. getData(index: number): TimeTable {
14. return this.list[index];
15. }

17. registerDataChangeListener(listener: DataChangeListener): void {
18. }

20. unregisterDataChangeListener(listener: DataChangeListener): void {
21. }
22. }

24. class ProjectsDataSource implements IDataSource {
25. private list: string[] = [];

27. constructor(list: string[]) {
28. this.list = list;
29. }

31. totalCount(): number {
32. return this.list.length;
33. }

35. getData(index: number): string {
36. return this.list[index];
37. }

39. registerDataChangeListener(listener: DataChangeListener): void {
40. }

42. unregisterDataChangeListener(listener: DataChangeListener): void {
43. }
44. }

46. @Entry
47. @Component
48. struct ListItemGroupExample {
49. private timeTable: TimeTable[] = [
50. {
51. title: '星期一',
52. projects: ['语文', '数学', '英语']
53. },
54. {
55. title: '星期二',
56. projects: ['物理', '化学', '生物']
57. },
58. {
59. title: '星期三',
60. projects: ['历史', '地理', '政治']
61. },
62. {
63. title: '星期四',
64. projects: ['美术', '音乐', '体育']
65. }
66. ];
67. private scroller: ListScroller = new ListScroller();
68. @State listIndexInfo: VisibleListContentInfo = { index: -1 };
69. @State mess:string = "null";
70. @State itemBackgroundColorArr: boolean[] = [false];
71. @Builder
72. itemHead(text: string) {
73. Text(text)
74. .fontSize(20)
75. .backgroundColor(0xAABBCC)
76. .width('100%')
77. .padding(10)
78. }

80. @Builder
81. itemFoot(num: number) {
82. Text('共' + num + "节课")
83. .fontSize(16)
84. .backgroundColor(0xAABBCC)
85. .width('100%')
86. .padding(5)
87. }

89. build() {
90. Column() {
91. List({ space: 20, scroller: this.scroller}) {
92. LazyForEach(new TimeTableDataSource(this.timeTable), (item: TimeTable, index: number) => {
93. ListItemGroup({ header: this.itemHead(item.title), footer: this.itemFoot(item.projects.length) }) {
94. LazyForEach(new ProjectsDataSource(item.projects), (project: string, subIndex: number) => {
95. ListItem() {
96. Text(project)
97. .width('100%')
98. .height(100)
99. .fontSize(20)
100. .textAlign(TextAlign.Center)
101. .backgroundColor(this.itemBackgroundColorArr[index * 3 +subIndex] ? 0x68B4FF: 0xFFFFFF)
102. }
103. }, (item: string) => item)
104. }
105. .divider({ strokeWidth: 1, color: Color.Blue }) // 每行之间的分界线
106. },(item: string) => item)
107. }
108. .width('90%')
109. .sticky(StickyStyle.Header | StickyStyle.Footer)
110. .scrollBar(BarState.Off)
111. .gesture(
112. PanGesture()
113. .onActionUpdate((event: GestureEvent) => {
114. if (event.fingerList[0] != undefined && event.fingerList[0].localX != undefined && event.fingerList[0].localY != undefined) {
115. this.listIndexInfo  = this.scroller.getVisibleListContentInfo(event.fingerList[0].localX, event.fingerList[0].localY);
116. let itemIndex:string = 'undefined';
117. if (this.listIndexInfo.itemIndexInGroup != undefined ) {
118. itemIndex = this.listIndexInfo.itemIndexInGroup.toString();
119. if (this.listIndexInfo.index != undefined && this.listIndexInfo.index >= 0 &&
120. this.listIndexInfo.itemIndexInGroup >= 0 ) {
121. this.itemBackgroundColorArr[this.listIndexInfo.index * 3 + this.listIndexInfo.itemIndexInGroup] = true;
122. }
123. }
124. this.mess = 'index:' + this.listIndexInfo.index.toString() + ' itemIndex:' + itemIndex;
125. }
126. }))
127. .gesture(
128. TapGesture({ count: 1 })
129. .onAction((event: GestureEvent) => {
130. if (event) {
131. this.itemBackgroundColorArr.splice(0,this.itemBackgroundColorArr.length);
132. }
133. })
134. )
135. Text('您当前位置Item索引为'+ this.mess)
136. .fontColor(Color.Red)
137. .height(50)
138. }.width('100%').height('90%').backgroundColor(0xDCDCDC).padding({ top: 5 })
139. }
140. }

142. interface TimeTable {
143. title: string;
144. projects: string[];
145. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.84125737237044075101828844570089:50001231000000:2800:BDC19A96E8192119190D39DC1B76DB4B8C99F2B737CBCB9105AB153132C67860.gif)

### 示例7（设置边缘渐隐）

该示例实现了List组件开启边缘渐隐效果并设置边缘渐隐长度。

ListDataSource说明及完整代码参考[示例1添加滚动事件](ts-container-list.md#示例1添加滚动事件)。

收起

自动换行

深色代码主题

复制

```typescript
1. import { LengthMetrics } from '@kit.ArkUI'
2. import { ListDataSource } from './ListDataSource';
3. @Entry
4. @Component
5. struct ListExample {
6. private arr: ListDataSource=new ListDataSource([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]);
7. scrollerForList: Scroller = new Scroller();

9. build() {
10. Column() {

12. List({ space: 20, initialIndex: 0, scroller: this.scrollerForList }) {
13. LazyForEach(this.arr, (item: number) => {
14. ListItem() {
15. Text('' + item)
16. .width('100%').height(100).fontSize(16)
17. .textAlign(TextAlign.Center).borderRadius(10).backgroundColor(0xFFFFFF)
18. }
19. }, (item: number) => item.toString())
20. }
21. .fadingEdge(true, { fadingEdgeLength: LengthMetrics.vp(80) })
22. }
23. .width('100%')
24. .height('100%')
25. .backgroundColor(0xDCDCDC)
26. .padding({ top: 5 })
27. }
28. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.86948799964437619428778799373331:50001231000000:2800:A22B64C3473C903F30D639B1AE8C5FE6A8C4F3CB4DA3D02BFAF6FC55657E2653.gif)

### 示例8（单边边缘效果）

该示例通过edgeEffect接口，实现了List组件设置单边边缘效果。

ListDataSource说明及完整代码参考[示例1添加滚动事件](ts-container-list.md#示例1添加滚动事件)。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ListDataSource } from './ListDataSource';

4. @Entry
5. @Component
6. struct ListExample {
7. private arr: ListDataSource = new ListDataSource([0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]);
8. scrollerForList: Scroller = new Scroller();
9. build() {
10. Column() {
11. List({ space: 20, initialIndex: 0, scroller: this.scrollerForList }) {
12. LazyForEach(this.arr, (item: number) => {
13. ListItem() {
14. Text('' + item)
15. .width('100%').height(100).fontSize(16)
16. .textAlign(TextAlign.Center).borderRadius(10).backgroundColor(0xFFFFFF)
17. }
18. }, (item: string) => item)
19. }
20. .edgeEffect(EdgeEffect.Spring, {alwaysEnabled: true, effectEdge: EffectEdge.START})
21. .width('90%').height('90%')
22. }
23. .width('100%')
24. .height('100%')
25. .backgroundColor(0xDCDCDC)
26. .padding({ top: 5 })
27. }
28. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.08325489754093045662965706238968:50001231000000:2800:B484DF1DDEB0E313C7578AF4614C02417721C25A54F485047124A8C63E822EFD.gif)

### 示例9（设置折行走焦）

该示例通过focusWrapMode接口，实现了List组件方向键走焦换行效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct ListExample {
4. @State arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
5. build() {
6. Stack({ alignContent: Alignment.TopStart }) {
7. Column() {
8. List({ space: 40, initialIndex: 0 }) {
9. ForEach(this.arr, (item: number, index?: number) => {
10. ListItem() {
11. Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Center }) {
12. Text('' + item)
13. .width(150)
14. .height(93)
15. .fontSize(30)
16. .textAlign(TextAlign.Center)
17. .borderRadius(10)
18. .backgroundColor(0xFFFFFF)
19. .flexShrink(1)
20. .focusable(true)
21. .offset({ left: 5 })
22. }
23. }
24. }, (item: string, index?: number) => item)
25. }
26. .lanes(2)
27. .contentStartOffset(20)
28. .contentEndOffset(20)
29. .width('100%')
30. .scrollBar(BarState.Off)
31. .friction(0.6)
32. .focusWrapMode(FocusWrapMode.WRAP_WITH_ARROW)
33. .alignListItem(ListItemAlign.Center)
34. .offset({ left: 20 })
35. }.width('90%')
36. }.width('100%').height('100%').backgroundColor(0xDCDCDC).padding({ top: 5 })
37. }
38. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.92907655917287706765031881681576:50001231000000:2800:9E98B21CC0307FC68E1F58A805FDDD0824D81BB4877F676BE3750A7D0F540EAD.gif)

### 示例10（设置显示区域外插入数据时，保持显示内容不变）

该示例通过maintainVisibleContentPosition接口，实现了上滑无限加载历史消息场景。

ListDataSource说明及完整代码参考[示例1添加滚动事件](ts-container-list.md#示例1添加滚动事件)。

收起

自动换行

深色代码主题

复制

```typescript
1. import { ListDataSource } from './ListDataSource';

3. @Entry
4. @Component
5. struct ListExample {
6. private arr: ListDataSource = new ListDataSource([990, 991, 992, 993, 994, 995, 996, 997, 998, 999]);
7. build() {
8. Column() {
9. List({ space: 20, initialIndex: 9 }) {
10. LazyForEach(this.arr, (item: number) => {
11. ListItem() {
12. Text('message:' + item)
13. .width('100%').height(100)
14. .fontSize(16)
15. .textAlign(TextAlign.Center)
16. .borderRadius(10)
17. .backgroundColor(0xFFFFFF)
18. }
19. }, (item: number) => item.toString())
20. }
21. .maintainVisibleContentPosition(true)
22. .onScrollIndex((start:number)=>{
23. if (start < 5) {
24. for (let i = 0; i < 10; i++) {
25. this.arr.insertItem(0, this.arr.getData(0) - 1);
26. }
27. }
28. })
29. }
30. .width('100%')
31. .height('100%')
32. .backgroundColor(0xDCDCDC)
33. .padding(12)
34. }
35. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.48384705745198800815373369902046:50001231000000:2800:B0D645F6DC24875E800CC99F21E604966E21B6D5C976ADEA74B28F73D55F9273.gif)

### 示例11（设置滚动条的边距）

该示例展示了在设置了[contentStartOffset](ts-container-list.md#contentstartoffset11)、[contentEndOffset](ts-container-list.md#contentendoffset11)属性的情况下，设置滚动条边距的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { LengthMetrics } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct ListScrollBarMarginExample {
7. @State arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];

9. build() {
10. Column() {
11. List({ space: 40, initialIndex: 0 }) {
12. ForEach(this.arr, (item: number, index?: number) => {
13. ListItem() {
14. Text('' + item)
15. .width('100%')
16. .height(100)
17. .fontSize(16)
18. .textAlign(TextAlign.Center)
19. .borderRadius(10)
20. .backgroundColor(0xFFFFFF)
21. }
22. }, (item: string, index?: number) => item)
23. }
24. .contentStartOffset(20)
25. .contentEndOffset(20)
26. .scrollBar(BarState.On)
27. .scrollBarMargin({ start: LengthMetrics.vp(20), end: LengthMetrics.vp(20) })
28. .width('90%')
29. }
30. .width('100%')
31. .height('100%')
32. .backgroundColor(0xDCDCDC)
33. .padding({ top: 5 })
34. }
35. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.92926964936357123539364383421046:50001231000000:2800:8C5CFDE14360FDA7CD76849D240B25A705374202D669CC7F91EE5E7D59772286.gif)

### 示例12（使用OnMove进行拖拽）

从API version 12开始，该示例展示了使用ForEach的[onMove](ts-universal-attributes-drag-sorting.md#onmove)接口进行拖拽排序的效果，支持拖动到List边缘时触发List的自动滚动。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct ForEachSort {
4. @State arr: Array<string> = [];

6. build() {
7. Row() {
8. List() {
9. ForEach(this.arr, (item: string) => {
10. ListItem() {
11. Text(item.toString())
12. .fontSize(16)
13. .textAlign(TextAlign.Center)
14. .size({ height: 100, width: '100%' })
15. }.margin(10)
16. .borderRadius(10)
17. .backgroundColor('#FFFFFFFF')
18. }, (item: string) => item)
19. .onMove((from: number, to: number) => {
20. let tmp = this.arr.splice(from, 1);
21. this.arr.splice(to, 0, tmp[0]);
22. })
23. }
24. .width('100%')
25. .height('100%')
26. .backgroundColor('#FFDCDCDC')
27. }
28. }

30. aboutToAppear(): void {
31. for (let i = 0; i < 100; i++) {
32. this.arr.push(i.toString());
33. }
34. }
35. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163428.82065718814576287264910501796169:50001231000000:2800:9E01EF9C57D476606B078021DC2CD6BAC569EAC9E07E923E48C8E698FBB8C1D3.gif)
