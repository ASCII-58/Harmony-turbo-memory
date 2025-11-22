---
title: ArcSwiper-滚动与滑动-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-arcswiper
generated: '2025-10-18 05:30:59'
---

弧形滑块视图容器，提供子组件滑动轮播显示的能力。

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
2. ArcSwiper,
3. ArcSwiperAttribute,
4. ArcDotIndicator,
5. ArcDirection,
6. ArcSwiperController
7. } from '@kit.ArkUI';
```

## 子组件

支持设备Wearable

可以包含子组件。

说明

- 子组件类型：系统组件和自定义组件，支持渲染控制类型（[if/else](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)、[ForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-foreach)和[LazyForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-lazyforeach)）。
- 不建议在执行翻页动画过程中增加或减少子组件，会导致未进行动画的子组件提前进入视窗，引起显示异常。

## 接口

支持设备Wearable

ArcSwiper(controller?: ArcSwiperController)

创建弧形滑块视图容器。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| controller | [ArcSwiperController](ts-container-arcswiper.md#arcswipercontroller) | 否 | 给组件绑定一个控制器，用来控制组件翻页。 |

## 属性

支持设备Wearable

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性，不支持[Menu控制](ts-universal-attributes-menu.md)。

### index

支持设备Wearable

index(index: Optional<number>)

设置当前在容器中显示的子组件的索引值。设置小于0或大于等于子组件数量时，按照默认值0处理。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | Optional<number> | 是 | 当前在容器中显示的子组件的索引值。  默认值：0 |

### indicator

支持设备Wearable

indicator(style: Optional<ArcDotIndicator | boolean>)

设置弧形圆点指示器样式。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | Optional<[ArcDotIndicator](ts-container-arcswiper.md#arcdotindicator) | boolean> | 是 | 弧形圆点指示器样式。  - ArcDotIndicator：弧形圆点指示器属性及功能。  - boolean：是否启用弧形圆点指示器。设置为true启用，false不启用。  默认值：true  默认类型：ArcDotIndicator |

### duration

支持设备Wearable

duration(duration: Optional<number>)

设置子组件切换的动画时长。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| duration | Optional<number> | 是 | 子组件切换的动画时长。  默认值：400  单位：毫秒 |

### vertical

支持设备Wearable

vertical(isVertical: Optional<boolean>)

设置是否为纵向滑动。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isVertical | Optional<boolean> | 是 | 是否为纵向滑动。true为纵向滑动，false为横向滑动。  默认值：false |

### disableSwipe

支持设备Wearable

disableSwipe(disabled: Optional<boolean>)

设置禁用组件滑动切换功能。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| disabled | Optional<boolean> | 是 | 禁用组件滑动切换功能。设置为true禁用，false不禁用。  默认值：false |

### digitalCrownSensitivity

支持设备Wearable

digitalCrownSensitivity(sensitivity: Optional<CrownSensitivity>)

设置旋转表冠的灵敏度。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sensitivity | Optional<[CrownSensitivity](ts-appendix-enums.md#crownsensitivity18)> | 是 | 旋转表冠的灵敏度。  默认值：CrownSensitivity.MEDIUM |

### effectMode

支持设备Wearable

effectMode(edgeEffect: Optional<EdgeEffect>)

设置边缘滑动效果。 目前支持的滑动效果参见[EdgeEffect](ts-appendix-enums.md#edgeeffect)的枚举说明。调用控制器接口时回弹不生效。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| edgeEffect | Optional<[EdgeEffect](ts-appendix-enums.md#edgeeffect)> | 是 | 边缘滑动效果。  默认值：EdgeEffect.Spring |

### disableTransitionAnimation

支持设备Wearable

disableTransitionAnimation(disabled: Optional<boolean>)

是否关闭特殊动效效果。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| disabled | Optional<boolean> | 是 | 是否关闭特殊动效效果。  默认值：false，不关闭特殊动效效果。 |

## ArcSwiperController

支持设备Wearable

ArcSwiper容器组件的控制器，可以将此对象绑定至ArcSwiper组件，可以通过它控制翻页。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

### constructor

支持设备Wearable

constructor()

ArcSwiperController的构造函数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

### showNext

支持设备Wearable

showNext()

翻至下一页。翻页带动效切换过程，时长通过[duration](ts-container-arcswiper.md#duration)指定。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

### showPrevious

支持设备Wearable

showPrevious()

翻至上一页。翻页带动效切换过程，时长通过[duration](ts-container-arcswiper.md#duration)指定。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

### finishAnimation

支持设备Wearable

finishAnimation(handler?: FinishAnimationHandler)

停止播放动画。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [FinishAnimationHandler](ts-container-arcswiper.md#finishanimationhandler) | 否 | 动画结束的回调。  默认值：不传入的情况，无回调 |

## ArcDotIndicator

支持设备Wearable

提供弧形圆点指示器属性及功能。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

### constructor

支持设备Wearable

constructor()

ArcDotIndicator的构造函数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

### arcDirection

支持设备Wearable

arcDirection(direction: Optional<ArcDirection>): ArcDotIndicator

设置弧形指示器的方向。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| direction | [Optional<ArcDirection>](ts-container-arcswiper.md#arcdirection) | 是 | 设置弧形指示器的方向。  默认值：ArcDirection.SIX_CLOCK_DIRECTION，6点钟方向。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ArcDotIndicator](ts-container-arcswiper.md#arcdotindicator) | 提供弧形圆点指示器属性及功能。 |

### itemColor

支持设备Wearable

itemColor(color: Optional<ResourceColor>): ArcDotIndicator

设置弧形指示器中，未选中导航点的颜色。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional<ResourceColor>](ts-types.md#resourcecolor) | 是 | 设置弧形指示器中，未选中导航点的颜色。  默认值：'#A9FFFFFF' |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ArcDotIndicator](ts-container-arcswiper.md#arcdotindicator) | 提供弧形圆点指示器属性及功能。 |

### selectedItemColor

支持设备Wearable

selectedItemColor(color: Optional<ResourceColor>): ArcDotIndicator

设置弧形指示器中，选中导航点的颜色。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional<ResourceColor>](ts-types.md#resourcecolor) | 是 | 设置弧形指示器中，选中导航点的颜色。  默认值：'#FF5EA1FF' |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ArcDotIndicator](ts-container-arcswiper.md#arcdotindicator) | 提供弧形圆点指示器属性及功能。 |

### backgroundColor

支持设备Wearable

backgroundColor(color: Optional<ResourceColor>): ArcDotIndicator

设置弧形指示器被长按时，弧形指示器的颜色。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional<ResourceColor>](ts-types.md#resourcecolor) | 是 | 设置弧形指示器被长按时，弧形指示器的颜色。  默认值：'#FF404040' |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ArcDotIndicator](ts-container-arcswiper.md#arcdotindicator) | 提供弧形圆点指示器属性及功能。 |

### maskColor

支持设备Wearable

maskColor(color: Optional<LinearGradient>): ArcDotIndicator

设置弧形指示器的遮罩渐变色。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional<LinearGradient>](ts-basic-components-datapanel.md#lineargradient10) | 是 | 设置弧形指示器的遮罩渐变色。  起始颜色默认值：'#00000000'  结束颜色默认值：'#FF000000' |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ArcDotIndicator](ts-container-arcswiper.md#arcdotindicator) | 提供弧形圆点指示器属性及功能。 |

### ArcDirection

支持设备Wearable

弧形方向。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

| 名称 | 值 | 说明 |
| --- | --- | --- |
| THREE_CLOCK_DIRECTION | 0 | 3点钟方向。 |
| SIX_CLOCK_DIRECTION | 1 | 6点钟方向。 |
| NINE_CLOCK_DIRECTION | 2 | 9点钟方向。 |

## FinishAnimationHandler

支持设备Wearable

type FinishAnimationHandler = () => void

停止播放动画时，告知应用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

## IndexChangedHandler

支持设备Wearable

type IndexChangedHandler = (index: number) => void

当前显示元素的索引变化时，告知应用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 当前显示元素的索引。index序列从0开始。 |

## AnimationStartHandler

支持设备Wearable

type AnimationStartHandler = (index: number, targetIndex: number, event: SwiperAnimationEvent) => void

切换动画开始时的回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 当前显示元素的索引，动画开始前的index值（不是最终结束动画的index值）。 |
| targetIndex | number | 是 | 切换动画目标元素的索引。 |
| event | [SwiperAnimationEvent](ts-container-swiper.md#swiperanimationevent10对象说明) | 是 | 动画相关信息，包括主轴方向上当前显示元素和目标元素相对ArcSwiper起始位置的位移，以及离手速度。 |

## AnimationEndHandler

支持设备Wearable

type AnimationEndHandler = (index: number, event: SwiperAnimationEvent) => void

切换动画结束时的回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 当前显示元素的索引。 |
| event | [SwiperAnimationEvent](ts-container-swiper.md#swiperanimationevent10对象说明) | 是 | 动画相关信息，只返回主轴方向上当前显示元素相对于ArcSwiper起始位置的位移。 |

## GestureSwipeHandler

支持设备Wearable

type GestureSwipeHandler = (index: number, event: SwiperAnimationEvent) => void

在页面跟手滑动过程中，逐帧触发的回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 当前显示元素的索引。 |
| event | [SwiperAnimationEvent](ts-container-swiper.md#swiperanimationevent10对象说明) | 是 | 动画相关信息，只返回主轴方向上当前显示元素相对于ArcSwiper起始位置的位移。 |

## 事件

支持设备Wearable

除支持[通用事件](ts-component-general-events.md)外，还支持以下事件：

### onChange

支持设备Wearable

onChange(handler: Optional<IndexChangedHandler>)

当前显示子组件的索引变化时触发该事件，返回值为当前显示子组件的索引值。

ArcSwiper组件结合LazyForEach使用时，不能在onChange事件里触发子页面UI的刷新。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [Optional<IndexChangedHandler>](ts-container-arcswiper.md#indexchangedhandler) | 是 | 当前显示元素的索引回调。 |

### onAnimationStart

支持设备Wearable

onAnimationStart(handler: Optional<AnimationStartHandler>)

切换动画开始时触发该回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [Optional<AnimationStartHandler>](ts-container-arcswiper.md#animationstarthandler) | 是 | 切换动画开始时的回调。 |

### onAnimationEnd

支持设备Wearable

onAnimationEnd(handler: Optional<AnimationEndHandler>)

切换动画结束时触发该回调。

当ArcSwiper切换动效结束时触发，包括动画过程中手势中断，通过SwiperController调用finishAnimation。参数为动画结束后的index值，多列ArcSwiper时，index为最左侧组件的索引。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [Optional<AnimationEndHandler>](ts-container-arcswiper.md#animationendhandler) | 是 | 切换动画结束时触发该回调。 |

### onGestureSwipe

支持设备Wearable

onGestureSwipe(handler: Optional<GestureSwipeHandler>)

在页面跟手滑动过程中，逐帧触发该回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [Optional<GestureSwipeHandler>](ts-container-arcswiper.md#gestureswipehandler) | 是 | 在页面跟手滑动过程中，逐帧触发该回调。 |

### customContentTransition

支持设备Wearable

customContentTransition(transition: Optional<SwiperContentAnimatedTransition>)

自定义ArcSwiper页面切换动画。在页面跟手滑动和离手后执行切换动画的过程中，会对视窗内所有页面逐帧触发回调。开发者可以在回调中设置透明度、缩放比例、位移等属性来自定义切换动画。

在页面跟手滑动和离手后执行切换动画的过程中，会对视窗内所有页面逐帧触发[SwiperContentTransitionProxy](ts-container-arcswiper.md#swipercontenttransitionproxy)回调。例如，当视窗内有下标为0、1的两个页面时，会每帧触发两次index值分别为0和1的回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| transition | Optional<[SwiperContentAnimatedTransition](ts-container-arcswiper.md#swipercontentanimatedtransition)> | 是 | ArcSwiper自定义切换动画相关信息。 |

## SwiperContentAnimatedTransition

支持设备Wearable

ArcSwiper自定义切换动画相关信息。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| timeout | number | 否 | 是 | ArcSwiper自定义切换动画超时时间。从页面执行默认动画（页面滑动）至移出视窗外的第一帧开始计时，如果到达该时间后，开发者仍未调用[SwiperContentTransitionProxy](ts-container-arcswiper.md#swipercontenttransitionproxy)的finishTransition接口通知ArcSwiper组件此页面的自定义动画已结束，那么组件就会认为此页面的自定义动画已结束，立即在该页面节点下渲染树。单位ms，默认值为0。 |
| transition | Callback<[SwiperContentTransitionProxy](ts-container-arcswiper.md#swipercontenttransitionproxy)> | 否 | 否 | 自定义切换动画具体内容。 |

## SwiperContentTransitionProxy

支持设备Wearable

ArcSwiper自定义切换动画执行过程中，返回给开发者的proxy对象。开发者可通过该对象获取自定义动画视窗内的页面信息，同时，也可以通过调用该对象的finishTransition接口通知ArcSwiper组件页面自定义动画已结束。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

### **属性**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| selectedIndex | number | 否 | 否 | 当前选中页面的索引。 |
| index | number | 否 | 否 | 视窗内页面的索引。 |
| position | number | 否 | 否 | index页面相对于ArcSwiper主轴起始位置（selectedIndex对应页面的起始位置）的移动比例。 |
| mainAxisLength | number | 否 | 否 | index对应页面在主轴方向上的长度。 |

说明

假设当前选中的子组件的索引为0，从第0页切换到第1页的动画过程中，每帧都会对视窗内所有页面触发回调，当视窗内有第0

页和第1页两页时，每帧会触发两次回调。其中第一次回调的selectedIndex为0，index为0，position为当前帧第0页相对于动画开

始前第0页的移动比例，mainAxisLength为主轴方向上第0页的长度；第二次回调的selectedIndex仍为0，index为1，position为当

前帧第1页相对于动画开始前第0页的移动比例，mainAxisLength为主轴方向上第1页的长度。

若动画曲线为弹簧插值曲线，从第0页切换到第1页的动画过程中，可能会因为离手时的位置和速度，先过滑到第2页，再回弹到

第1页，该过程中每帧会对视窗内第1页和第2页触发回调。

### finishTransition

支持设备Wearable

finishTransition(): void

通知ArcSwiper组件，此页面的自定义动画已结束。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

## 示例

支持设备Wearable

该示例通过设置arcSwiper的基本属性，展示了组件的基本功能。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import {
3. CircleShape,
4. ArcSwiper,
5. ArcSwiperAttribute, // ArcSwiper的属性依赖ArcSwiperAttribute对象导入，不建议删除该对象的引入。
6. ArcDotIndicator,
7. ArcDirection,
8. ArcSwiperController
9. } from '@kit.ArkUI';

11. class MyDataSource implements IDataSource {
12. private list: Color[] = [];

14. constructor(list: Color[]) {
15. this.list = list;
16. }

18. totalCount(): number {
19. return this.list.length;
20. }

22. getData(index: number): Color {
23. return this.list[index];
24. }

26. registerDataChangeListener(listener: DataChangeListener): void {
27. }

29. unregisterDataChangeListener() {
30. }
31. }

33. @Entry
34. @Component
35. struct TestNewInterface {
36. @State itemSimpleColor: Color | number | string = '';
37. @State selectedItemSimpleColor: Color | number | string = '';
38. private wearableSwiperController: ArcSwiperController = new ArcSwiperController();
39. private arcDotIndicator: ArcDotIndicator = new ArcDotIndicator();
40. private data: MyDataSource = new MyDataSource([]);
41. @State backgroundColors: Color[] =
42. [Color.Green, Color.Blue, Color.Yellow, Color.Pink, Color.White, Color.Gray, Color.Orange, Color.Transparent];
43. innerSelectedIndex: number = 0;

45. aboutToAppear(): void {
46. let list: Color[] = [];
47. for (let i = 1; i <= 6; i++) {
48. list.push(i);
49. }
50. this.data = new MyDataSource(this.backgroundColors);
51. }

53. build() {
54. Column() {
55. Row() {
56. ArcSwiper(this.wearableSwiperController) {
57. LazyForEach(this.data, (backgroundColor: Color, index: number) => {
58. Text(index.toString())
59. .width(233)
60. .height(233)
61. .backgroundColor(backgroundColor)
62. .textAlign(TextAlign.Center)
63. .fontSize(30)
64. })
65. }
66. .clipShape(new CircleShape({ width: 233, height: 233 }))
67. .effectMode(EdgeEffect.None)
68. .backgroundColor(Color.Transparent)
69. .index(0)
70. .duration(400)
71. .vertical(false)
72. .indicator(this.arcDotIndicator
73. .arcDirection(ArcDirection.SIX_CLOCK_DIRECTION)
74. .itemColor(this.itemSimpleColor)
75. .selectedItemColor(this.selectedItemSimpleColor)
76. )
77. .disableSwipe(false)
78. .digitalCrownSensitivity(CrownSensitivity.MEDIUM)
79. .onChange((index: number) => {
80. console.info("onChange:" + index.toString());
81. })
82. .onAnimationStart((index: number, targetIndex: number, extraInfo: SwiperAnimationEvent) => {
83. this.innerSelectedIndex = targetIndex;
84. console.info("index: " + index);
85. console.info("targetIndex: " + targetIndex);
86. console.info("current offset: " + extraInfo.currentOffset);
87. console.info("target offset: " + extraInfo.targetOffset);
88. console.info("velocity: " + extraInfo.velocity);
89. })
90. .onGestureRecognizerJudgeBegin((event: BaseGestureEvent, current: GestureRecognizer,
91. others: Array<GestureRecognizer>): GestureJudgeResult => { // 在识别器即将要成功时，根据当前组件状态，设置识别器使能状态
92. if (current) {
93. let target = current.getEventTargetInfo();
94. if (target && current.isBuiltIn() && current.getType() == GestureControl.GestureType.PAN_GESTURE) {
95. // 此处判断swiperTarget.isBegin()或innerSelectedIndex === 0，表明ArcSwiper滑动到开头
96. let swiperTarget = target as ScrollableTargetInfo
97. if (swiperTarget instanceof ScrollableTargetInfo &&
98. (swiperTarget.isBegin() || this.innerSelectedIndex === 0)) {
99. let panEvent = event as PanGestureEvent;
100. if (panEvent && panEvent.offsetX > 0 && (swiperTarget.isBegin() || this.innerSelectedIndex === 0)) {
101. return GestureJudgeResult.REJECT;
102. }
103. }
104. }
105. }
106. return GestureJudgeResult.CONTINUE;
107. })
108. .onAnimationEnd((index: number, extraInfo: SwiperAnimationEvent) => {
109. console.info("index: " + index);
110. console.info("current offset: " + extraInfo.currentOffset);
111. })
112. .disableTransitionAnimation(false)
113. }.height('100%')
114. }.width('100%')
115. }
116. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163649.77991066104846851157602990115294:50001231000000:2800:3CC23E84A075F659BD69261C5683CA22F22CE705BC009591010A10CA340697C5.gif)
