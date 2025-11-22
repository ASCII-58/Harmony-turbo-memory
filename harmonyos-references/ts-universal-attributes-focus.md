---
title: 焦点控制-交互属性-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-focus
generated: '2025-10-18 04:53:51'
---

自定义组件的走焦效果，可设置组件是否走焦和具体的走焦顺序，使用TAB键或方向键切换焦点。

说明

- 从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 自定义组件无获焦能力，当设置[focusable](ts-universal-attributes-focus.md#focusable)、[enabled](ts-universal-attributes-enable.md#enabled)等属性为false，或者设置[visibility](ts-universal-attributes-visibility.md#visibility)属性为Hidden、None时，也不影响其子组件的获焦。
- 组件主动获取焦点不受窗口焦点的控制。
- 焦点开发参考[焦点开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event)。

## focusable

支持设备PhonePC/2in1TabletTVWearable

focusable(value: boolean): T

设置当前组件是否可以获焦。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 设置当前组件是否可以获焦，true表示组件可以获焦，false表示组件不可获焦。  **说明：**  存在默认交互逻辑的组件例如[Button](ts-basic-components-button.md)、[TextInput](ts-basic-components-textinput.md)等，默认即为可获焦，[Text](ts-basic-components-text.md)、[Image](ts-basic-components-image.md)等组件则默认状态为不可获焦。不可获焦状态下，无法触发[焦点事件](ts-universal-focus-event.md)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## tabIndex9+

支持设备PhonePC/2in1TabletTVWearable

tabIndex(index: number): T

自定义组件tab键走焦能力。当组件未设置tabIndex时，默认按照预设的焦点移动规则进行焦点移动。

说明

- tabIndex只能够自定义Tab键走焦，若想同时自定义方向键等走焦能力，建议使用[nextFocus](ts-universal-attributes-focus.md#nextfocus18)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 自定义组件tab键走焦能力。若有配置了tabIndex大于0的组件，则tab键走焦只会在tabIndex大于0的组件内按照tabIndex的值从小到大并循环依次走焦。若没有配置tabIndex大于0的组件，则tabIndex等于0的组件按照组件预设的走焦规则走焦。  [UiExtension](js-apis-arkui-uiextension.md)组件未适配tabIndex，在含有[UiExtension](js-apis-arkui-uiextension.md)组件的[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)使用tabIndex会导致走焦错乱。  - tabIndex >= 0：表示元素是可聚焦的，并且可以通过tab键走焦来访问到该元素。  - tabIndex < 0（通常是tabIndex = -1）：表示元素是可聚焦的，但是不能通过tab键走焦来访问到该元素。  **说明：**  tabIndex与focusScopeId不能混用。 |
|  |  |  |  |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## defaultFocus9+

支持设备PhonePC/2in1TabletTVWearable

defaultFocus(value: boolean): T

设置当前组件是否为当前[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)上的默认焦点。当未设置defaultFocus时，组件默认不为当前层级页面的默认焦点。

说明

可以设置默认焦点的页面指的是支持页面路由或是弹窗类的容器组件，例如Page、NaviDestination、NavBar、PopUp、Dialog等。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 设置当前组件是否为当前[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)上的默认焦点，仅在初次创建的[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)第一次进入时生效。  **说明：**  值为true则表示为默认焦点，值为false时无效。  若[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)内无任何组件设置defaultFocus(true)，API version 11及之前，[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)的默认焦点是当前[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)上首个可获焦的非容器组件，API version 11之后，[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)的默认焦点就是[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)的根容器。  若某[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)内有多个组件设置了defaultFocus(true)，则以组件树深度遍历找到的第一个组件为默认焦点。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## groupDefaultFocus9+

支持设备PhonePC/2in1TabletTVWearable

groupDefaultFocus(value: boolean): T

设置当前组件是否为当前组件所在容器获焦时的默认焦点。当组件未设置groupDefaultFocus时，组件默认不为当前组件所在容器获焦时的默认焦点。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 设置当前组件是否为当前组件所在容器获焦时的默认焦点，仅在初次创建容器节点第一次获焦时生效。true表示当前组件为所在容器获焦时的默认焦点，false表示当前组件不是所在容器获焦时的默认焦点。  **说明：**  必须与[tabIndex](ts-universal-attributes-focus.md#tabindex9)联合使用，当某个容器设置了tabIndex，且容器内某子组件或容器自身设置了groupDefaultFocus(true)，当该容器首次TAB键获焦时，会自动将焦点转移至该指定的组件上。若容器内（包含容器本身）有多个组件设置了groupDefaultFocus(true)，则以组件树深度遍历找到的第一个组件为最终结果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## focusOnTouch9+

支持设备PhonePC/2in1TabletTVWearable

focusOnTouch(value: boolean): T

设置当前组件是否支持点击获焦能力。当组件未设置focusOnTouch时，组件默认不支持点击获焦能力。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 设置当前组件是否支持点击获焦能力。true表示组件支持点击获焦，false表示不支持点击获焦。  **说明：**  仅在组件可点击时才能正常获取焦点。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## focusBox12+

支持设备PhonePC/2in1TabletTVWearable

focusBox(style: FocusBoxStyle): T

设置当前组件系统焦点框样式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [FocusBoxStyle](ts-universal-attributes-focus.md#focusboxstyle12对象说明) | 是 | 设置当前组件系统焦点框样式。  **说明：**  仅影响走焦状态下展示了系统焦点框的组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## focusControl9+

支持设备PhonePC/2in1TabletTVWearable

焦点控制模块。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### requestFocus9+

支持设备PhonePC/2in1TabletTVWearable

requestFocus(value: string): boolean

方法语句中可使用的全局接口，调用此接口可以主动让焦点在下一帧渲染时转移至参数指定的组件上。

如果需要指定组件立刻获焦，推荐使用FocusController中的焦点同步转移接口[requestFocus](arkts-apis-uicontext-focuscontroller.md#requestfocus12)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | string | 是 | 目标组件使用接口key(value: string)或id(value: string)绑定的字符串。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回值表示是否成功给目标组件申请到焦点。若参数指向的目标组件存在且可获焦，则返回true，否则返回false。 |

说明

支持焦点控制的组件：[TextInput](ts-basic-components-textinput.md)、[TextArea](ts-basic-components-textarea.md)、[Search](ts-basic-components-search.md)、[Button](ts-basic-components-button.md)、[Text](ts-basic-components-text.md)、[Image](ts-basic-components-image.md)、[List](ts-container-list.md)、[Grid](ts-container-grid.md)。焦点事件当前仅支持在真机上显示运行效果。

## FocusBoxStyle12+对象说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| margin | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | 是 | 焦点框相对组件边缘的距离。  正数代表外侧，负数代表内侧。不支持百分比。 |
| strokeColor | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12) | 否 | 是 | 焦点框颜色。 |
| strokeWidth | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | 是 | 焦点框宽度。  不支持负数与百分比。 |

## focusScopePriority12+

支持设备PhonePC/2in1TabletTVWearable

focusScopePriority(scopeId: string, priority?: FocusPriority): T

设置当前组件在指定容器内获焦的优先级。需要配合focusScopeId一起使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scopeId | string | 是 | 当前组件设置的获焦优先级生效的容器组件的id标识。  **说明：**  1.当前组件必须在scopeId所标识的容器内，或其所属容器在scopeId所标识的容器内。  2.组件不可重复设置多个优先级。  3.设置了focusScopeId的容器组件不可设置优先级。 |
| priority | [FocusPriority](ts-universal-attributes-focus.md#focuspriority12) | 否 | 获焦优先级。  **说明：**  未设置priority时，默认为AUTO优先级。  优先级对走焦以及获焦组件的影响：  1.容器整体获焦（[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)切换/焦点切换到焦点组/容器组件使用requestFocus申请焦点）时，若容器内存在优先级为PREVIOUS的组件，则优先级为PREVIOUS的组件获焦，否则，由容器内上次获焦的组件获焦。  2.容器非整体获焦（非焦点组场景下使用tab键/方向键走焦）时，若容器为首次获焦，则容器内优先级最高的组件获焦，若容器非首次获焦，不考虑优先级按照位置顺序走焦。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

### FocusPriority12+

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| AUTO | 0 | 默认的优先级，缺省时组件的获焦优先级。 |
| PRIOR | 2000 | 容器内优先获焦的优先级。优先级高于AUTO。 |
| PREVIOUS | 3000 | 上一次容器整体失焦时获焦节点的优先级。优先级高于PRIOR。 |

### KeyProcessingMode15+

支持设备PhonePC/2in1TabletTVWearable

设置按键事件处理的优先级。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FOCUS_NAVIGATION | 0 | 默认值，当前组件不消费按键时，tab/方向键优先在当前容器内走焦。 |
| ANCESTOR_EVENT | 1 | 当前组件不消费按键时，tab/方向键优先冒泡给父组件。 |

## focusScopeId12+

支持设备PhonePC/2in1TabletTVWearable

focusScopeId(id: string, isGroup?: boolean): T

设置当前容器组件的id标识，以及是否为焦点组。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 设置当前容器组件的id标识。  **说明：**  单个[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)下，id标识全局唯一，不可重复。 |
| isGroup | boolean | 否 | 设置当前容器组件是否为焦点组。true表示容器组件为焦点组，false表示容器组件不是焦点组。默认值为false。  **说明：**  焦点组不可嵌套，不可重复配置。  焦点组不能和tabIndex混用。  配置焦点组的目的是使得容器及容器内的元素可以按照焦点组规则走焦。焦点组走焦规则：  1.焦点组容器内只能通过方向键走焦，tab键会使焦点跳出焦点组容器。  2.通过方向键使焦点从焦点组容器外切换到焦点组容器内时，若焦点组容器内存在优先级为PREVIOUS的组件，则优先级为PREVIOUS的组件获焦，否则，由焦点组容器内上次获焦的组件获焦。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## focusScopeId14+

支持设备PhonePC/2in1TabletTVWearable

focusScopeId(id: string, isGroup?: boolean, arrowStepOut?: boolean): T

设置当前容器组件的id标识，以及是否为焦点组。

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 设置当前容器组件的id标识。  **说明：**  单个[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)下，id标识全局唯一，不可重复。 |
| isGroup | boolean | 否 | 设置当前容器组件是否为焦点组。true表示容器组件为焦点组，false表示容器组件不是焦点组。默认值为false。  **说明：**  焦点组不可嵌套，不可重复配置。  焦点组不能和tabIndex混用。  配置焦点组的目的是使得容器及容器内的元素可以按照焦点组规则走焦。焦点组走焦规则：  1.焦点组容器内只能通过方向键走焦，tab键会使焦点跳出焦点组容器。  2.通过方向键使焦点从焦点组容器外切换到焦点组容器内时，若焦点组容器内存在优先级为PREVIOUS的组件，则优先级为PREVIOUS的组件获焦，否则，由焦点组容器内上次获焦的组件获焦。 |
| arrowStepOut | boolean | 否 | 设置能否使用方向键走焦出当前焦点组。true表示可以使用方向键走焦出当前焦点组，false表示不能使用方向键走焦出当前焦点组。默认值为true。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## tabStop14+

支持设备PhonePC/2in1TabletTVWearable

tabStop(isTabStop: boolean): T

设置当前容器组件的tabStop，可决定焦点在走焦时是否会停留在当前容器。

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isTabStop | boolean | 是 | 设置当前容器组件是否为走焦可停留容器。true表示当前容器组件为走焦可停留容器，false表示当前容器组件不是走焦可停留容器。  **说明：**  1.配置tabStop需要确保是容器组件且有可获焦的孩子组件，默认容器组件不能直接获焦。  2.通过[requestFocus](arkts-apis-uicontext-focuscontroller.md#requestfocus12)请求焦点，如果是容器组件且配置tabStop，焦点能够停留在容器组件，如果未配置tabStop，即使整条焦点链上有配置了tabStop的组件，该组件依然能获取到焦点。  3.配置tabStop的容器不允许嵌套超过2层。  tabStop走焦规则：  1.通过tab键和方向键走焦，焦点会停留在配置了tabStop的组件上，如果焦点停留在配置了tabStop的容器内部时，可以走焦到容器内部的下一个可获焦组件，如果焦点停留在配置了tabStop的容器外部时，可以走焦到容器外的下一个可获焦组件。  2.当焦点停留在tabStop上时，按Enter键可以走焦到内部第一个可获焦组件，按ESC能够将焦点退回到不超过当前[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)根容器的上一个配置了tabStop的组件，按空格键可以响应该容器的onClick事件。  3.不建议根容器配置tabStop。如果根容器配置了tabStop，通过[clearFocus](arkts-apis-uicontext-focuscontroller.md#clearfocus12)将焦点清理到根容器，再按Enter键会重新走回内部上一次获焦组件，通过ESC键将焦点清理到根容器，再按Enter键会走焦到内部第一个可获焦组件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

**描述走焦的时候的按键以及获焦组件**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163815.48401818523186709035375908526911:50001231000000:2800:C0D98950424056C2A1F641DCE70275FCA62ABDCCA66C25235FB7AD2E2D273EE2.png)

如果当前焦点停留在button2上，按下tab键将会走焦到Column3，再按下tab键会循环走焦到button1。

## nextFocus18+

支持设备PhonePC/2in1TabletTVWearable

nextFocus(nextStep: Optional<FocusMovement>): T

设置组件的自定义焦点走焦逻辑。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| nextStep | Optional<[FocusMovement](ts-universal-attributes-focus.md#focusmovement18对象说明)> | 是 | 设置当前容器组件的自定义走焦规则。  **说明：**  默认值为重置nextStep为空。  没设置自定义走焦或者设置自定义组件容器不存在，仍进行默认走焦规则。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## FocusMovement18+对象说明

支持设备PhonePC/2in1TabletTVWearable

设置对应的按键对应的走焦目的组件，缺省则遵循默认走焦规则。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| forward | string | 否 | 是 | 通过tab键走焦到组件的id。  默认值为重置forward为空。 |
| backward | string | 否 | 是 | 通过shift+tab键走焦到组件的id。  默认值为重置backward为空。 |
| up | string | 否 | 是 | 通过方向键上键走焦到组件的id。  默认值为重置up为空。 |
| down | string | 否 | 是 | 通过方向键下键走焦到组件的id。  默认值为重置down为空。 |
| left | string | 否 | 是 | 通过方向键左键走焦到组件的id。  默认值为重置left为空。 |
| right | string | 否 | 是 | 通过方向键右键走焦到组件的id。  默认值为重置right为空。 |

说明

直接使用focusControl可能导致[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface)的问题，建议使用getUIContext()获取[UIContext](arkts-apis-uicontext-uicontext.md)实例，并使用[getFocusController](arkts-apis-uicontext-uicontext.md#getfocuscontroller12)获取绑定实例的focusControl。

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置组件获焦和走焦的效果）

该示例通过配置defaultFocus可以使绑定的组件成为[层级页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-focus-event#基础概念)创建后首次获焦的焦点，配置groupDefaultFocus可以使绑定的组件成为tabIndex容器创建后首次获焦的焦点，配置focusOnTouch可以使绑定的组件点击后立即获焦。

收起

自动换行

深色代码主题

复制

```typescript
1. // focusTest.ets
2. @Entry
3. @Component
4. struct FocusableExample {
5. @State inputValue: string = '';

7. build() {
8. Scroll() {
9. Row({ space: 20 }) {
10. Column({ space: 20 }) {
11. Column({ space: 5 }) {
12. Button('Group1')
13. .width(165)
14. .height(40)
15. .fontColor(Color.White)
16. .focusOnTouch(true)           // 该Button组件点击后可获焦
17. Row({ space: 5 }) {
18. Button()
19. .width(80)
20. .height(40)
21. .fontColor(Color.White)
22. Button()
23. .width(80)
24. .height(40)
25. .fontColor(Color.White)
26. .focusOnTouch(true)           // 该Button组件点击后可获焦
27. }
28. Row({ space: 5 }) {
29. Button()
30. .width(80)
31. .height(40)
32. .fontColor(Color.White)
33. Button()
34. .width(80)
35. .height(40)
36. .fontColor(Color.White)
37. }
38. }.borderWidth(2).borderColor(Color.Red).borderStyle(BorderStyle.Dashed)
39. .tabIndex(1)                      // 该Column组件为按TAB键走焦的第一个获焦的组件
40. Column({ space: 5 }) {
41. Button('Group2')
42. .width(165)
43. .height(40)
44. .fontColor(Color.White)
45. Row({ space: 5 }) {
46. Button()
47. .width(80)
48. .height(40)
49. .fontColor(Color.White)
50. Button()
51. .width(80)
52. .height(40)
53. .fontColor(Color.White)
54. .groupDefaultFocus(true)      // 该Button组件上级Column组件获焦时获焦
55. }
56. Row({ space: 5 }) {
57. Button()
58. .width(80)
59. .height(40)
60. .fontColor(Color.White)
61. Button()
62. .width(80)
63. .height(40)
64. .fontColor(Color.White)
65. }
66. }.borderWidth(2).borderColor(Color.Green).borderStyle(BorderStyle.Dashed)
67. .tabIndex(2)                      // 该Column组件为按TAB键走焦的第二个获焦的组件
68. }
69. Column({ space: 5 }) {
70. TextInput({placeholder: 'input', text: this.inputValue})
71. .onChange((value: string) => {
72. this.inputValue = value
73. })
74. .width(156)
75. .defaultFocus(true)             // 该TextInput组件为层级页面的初始默认焦点
76. Button('Group3')
77. .width(165)
78. .height(40)
79. .fontColor(Color.White)
80. Row({ space: 5 }) {
81. Button()
82. .width(80)
83. .height(40)
84. .fontColor(Color.White)
85. Button()
86. .width(80)
87. .height(40)
88. .fontColor(Color.White)
89. }
90. Button()
91. .width(165)
92. .height(40)
93. .fontColor(Color.White)
94. Row({ space: 5 }) {
95. Button()
96. .width(80)
97. .height(40)
98. .fontColor(Color.White)
99. Button()
100. .width(80)
101. .height(40)
102. .fontColor(Color.White)
103. }
104. Button()
105. .width(165)
106. .height(40)
107. .fontColor(Color.White)
108. Row({ space: 5 }) {
109. Button()
110. .width(80)
111. .height(40)
112. .fontColor(Color.White)
113. Button()
114. .width(80)
115. .height(40)
116. .fontColor(Color.White)
117. }
118. }.borderWidth(2).borderColor(Color.Orange).borderStyle(BorderStyle.Dashed)
119. .tabIndex(3)                      // 该Column组件为按TAB键走焦的第三个获焦的组件
120. }.alignItems(VerticalAlign.Top)
121. }
122. }
123. }
```

示意图：

首次进入时，焦点默认在defaultFocus绑定的TextInput组件上：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163815.62984314240810332233793509544457:50001231000000:2800:0B588A1E34B208B0C2064A3AD68ED66B466E99063132B0D8811B3F26DE5B2161.png)

首次按TAB键，焦点切换到tabIndex(1)的容器上，且自动走焦到内部第一个可获焦组件上：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.22119701377509607520088905471237:50001231000000:2800:61E7FC9C00E4164C5A306E7C0CFBF1F08FC0F85B55CE1F01432CEF9C4F5F0A94.png)

第二次按TAB键，焦点切换到tabIndex(2)的容器上，且自动走到其内部的groupDefaultFocus绑定的组件上：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.04818342716679241788090135753998:50001231000000:2800:342050DC3B2C973F76391F3EAAA2FA6BA9B6D9C5CF8562D2F777DE9C2FC57370.png)

第三次按TAB键，焦点切换到tabIndex(3)的容器上，且自动走焦到内部配置了DefaultFocus的组件上：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.74490387149222453557098814633835:50001231000000:2800:4471487B39B6E142DA21D39F59EDD2D522AF3F2BBCC8A30FD2671EB959FACE44.png)

点击绑定了focusOnTouch的组件，组件自身获焦，焦点框被清除，再按下TAB键后，显示焦点框：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.97518194859106480617259106337803:50001231000000:2800:C32B0F738505C5AE293092D2005CDC39BFD9C0C47D439FFA2D909E15CEFD3986.png)

### 示例2（设置指定组件获焦）

该示例通过配置focusControl.requestFocus使指定组件获取焦点。

收起

自动换行

深色代码主题

复制

```typescript
1. // requestFocus.ets
2. @Entry
3. @Component
4. struct RequestFocusExample {
5. @State idList: string[] = ['A', 'B', 'C', 'D', 'E', 'F', 'LastPageId'];
6. @State selectId: string = 'LastPageId';

8. build() {
9. Column({ space:20 }){
10. Row({space: 5}) {
11. Button("id: " + this.idList[0] + " focusable(false)")
12. .width(200).height(70).fontColor(Color.White)
13. .id(this.idList[0])
14. .focusable(false)
15. Button("id: " + this.idList[1])
16. .width(200).height(70).fontColor(Color.White)
17. .id(this.idList[1])
18. }
19. Row({space: 5}) {
20. Button("id: " + this.idList[2])
21. .width(200).height(70).fontColor(Color.White)
22. .id(this.idList[2])
23. Button("id: " + this.idList[3])
24. .width(200).height(70).fontColor(Color.White)
25. .id(this.idList[3])
26. }
27. Row({space: 5}) {
28. Button("id: " + this.idList[4])
29. .width(200).height(70).fontColor(Color.White)
30. .id(this.idList[4])
31. Button("id: " + this.idList[5])
32. .width(200).height(70).fontColor(Color.White)
33. .id(this.idList[5])
34. }
35. Row({space: 5}) {
36. Select([{value: this.idList[0]},
37. {value: this.idList[1]},
38. {value: this.idList[2]},
39. {value: this.idList[3]},
40. {value: this.idList[4]},
41. {value: this.idList[5]},
42. {value: this.idList[6]}])
43. .value(this.selectId)
44. .onSelect((index: number) => {
45. this.selectId = this.idList[index]
46. })
47. Button("RequestFocus")
48. .width(200).height(70).fontColor(Color.White)
49. .onClick(() => {
50. // 建议使用this.getUIContext().getFocusController().requestFocus()
51. let res = focusControl.requestFocus(this.selectId)      // 使选中的this.selectId的组件获焦
52. if (res) {
53. this.getUIContext().getPromptAction().showToast({message: 'Request success'})
54. } else {
55. this.getUIContext().getPromptAction().showToast({message: 'Request failed'})
56. }
57. })
58. }
59. }.width('100%').margin({ top:20 })
60. }
61. }
```

示意图：

按下TAB键，激活焦点态显示。

申请不存在的组件获焦：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.27371103051856260449917141759689:50001231000000:2800:A84A5AB66589F5C671CE8A8383EEDBC2547DF18881DC899ECD7A84DBAB8A3572.png)

申请不可获焦的组件获焦：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.41553548529865272930278624406460:50001231000000:2800:1E03A5E1D8446BC72B4480C03B508286B1E81C2F88591D3510DEC140C320FB9E.png)

申请存在且可获焦的组件获焦：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.99954443931284936241233563740202:50001231000000:2800:73AB06F96CBDEE0D3CAC712E1EC8D9EF051DEEDD81641C5E479DDA20883AE7EC.png)

### 示例3（设置焦点框样式）

该示例通过配置focusBox修改组件的焦点框样式。

收起

自动换行

深色代码主题

复制

```typescript
1. import { ColorMetrics, LengthMetrics } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct RequestFocusExample {
6. build() {
7. Column({ space: 30 }) {
8. Button("small black focus box")
9. .focusBox({
10. margin: new LengthMetrics(0),
11. strokeColor: ColorMetrics.rgba(0, 0, 0),
12. })
13. Button("large red focus box")
14. .focusBox({
15. margin: LengthMetrics.px(20),
16. strokeColor: ColorMetrics.rgba(255, 0, 0),
17. strokeWidth: LengthMetrics.px(10)
18. })
19. }
20. .alignItems(HorizontalAlign.Center)
21. .width('100%')
22. }
23. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.55145751994080129471631793192435:50001231000000:2800:D1D94B83CE0C4B705E62F1E3DE0AFF5E8548980D839F3E82F0702A917BF975CD.gif)

### 示例4（设置焦点组走焦）

该示例通过配置focusScopePriority，可以使绑定的组件在所属容器首次获焦时成为焦点，配置focusScopeId，可以使绑定的容器组件成为焦点组。

收起

自动换行

深色代码主题

复制

```typescript
1. // focusTest.ets
2. @Entry
3. @Component
4. struct FocusableExample {
5. @State inputValue: string = '';

7. build() {
8. Scroll() {
9. Row({ space: 20 }) {
10. Column({ space: 20 }) {  // 标记为Column1
11. Column({ space: 5 }) {
12. Button('Group1')
13. .width(165)
14. .height(40)
15. .fontColor(Color.White)
16. Row({ space: 5 }) {
17. Button()
18. .width(80)
19. .height(40)
20. .fontColor(Color.White)
21. Button()
22. .width(80)
23. .height(40)
24. .fontColor(Color.White)
25. }
26. Row({ space: 5 }) {
27. Button()
28. .width(80)
29. .height(40)
30. .fontColor(Color.White)
31. Button()
32. .width(80)
33. .height(40)
34. .fontColor(Color.White)
35. }
36. }.borderWidth(2).borderColor(Color.Red).borderStyle(BorderStyle.Dashed)
37. Column({ space: 5 }) {
38. Button('Group2')
39. .width(165)
40. .height(40)
41. .fontColor(Color.White)
42. Row({ space: 5 }) {
43. Button()
44. .width(80)
45. .height(40)
46. .fontColor(Color.White)
47. Button()
48. .width(80)
49. .height(40)
50. .fontColor(Color.White)
51. .focusScopePriority('ColumnScope1', FocusPriority.PRIOR)  // Column1首次获焦时获焦
52. }
53. Row({ space: 5 }) {
54. Button()
55. .width(80)
56. .height(40)
57. .fontColor(Color.White)
58. Button()
59. .width(80)
60. .height(40)
61. .fontColor(Color.White)
62. }
63. }.borderWidth(2).borderColor(Color.Green).borderStyle(BorderStyle.Dashed)
64. }
65. .focusScopeId('ColumnScope1')
66. Column({ space: 5 }) {  // 标记为Column2
67. TextInput({placeholder: 'input', text: this.inputValue})
68. .onChange((value: string) => {
69. this.inputValue = value
70. })
71. .width(156)
72. Button('Group3')
73. .width(165)
74. .height(40)
75. .fontColor(Color.White)
76. Row({ space: 5 }) {
77. Button()
78. .width(80)
79. .height(40)
80. .fontColor(Color.White)
81. Button()
82. .width(80)
83. .height(40)
84. .fontColor(Color.White)
85. }
86. Button()
87. .width(165)
88. .height(40)
89. .fontColor(Color.White)
90. .focusScopePriority('ColumnScope2', FocusPriority.PREVIOUS)  // Column2获焦时获焦
91. Row({ space: 5 }) {
92. Button()
93. .width(80)
94. .height(40)
95. .fontColor(Color.White)
96. Button()
97. .width(80)
98. .height(40)
99. .fontColor(Color.White)
100. }
101. Button()
102. .width(165)
103. .height(40)
104. .fontColor(Color.White)
105. Row({ space: 5 }) {
106. Button()
107. .width(80)
108. .height(40)
109. .fontColor(Color.White)
110. Button()
111. .width(80)
112. .height(40)
113. .fontColor(Color.White)
114. }
115. }.borderWidth(2).borderColor(Color.Orange).borderStyle(BorderStyle.Dashed)
116. .focusScopeId('ColumnScope2', true)  // Column2为焦点组
117. }.alignItems(VerticalAlign.Top)
118. }
119. }
120. }
```

示意图：

首次按下TAB键时，焦点转移到容器1中绑定focusScopePriority的组件上。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.61058246168740624032795474604989:50001231000000:2800:ED96C912B46CE6044C6B8278AC7C7D7206742095613346A846F77282BE06764A.png)

继续按下TAB键，焦点转移到容器1下一个组件上。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.27732293868603349457232102754382:50001231000000:2800:04041426E4EC582D6144CF4ACCAD0AA8926DA25754CCB582D8BA587A2E5299A6.png)

再次按下TAB键，焦点转移到容器1下一个组件上。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.98173142489280581732929662334195:50001231000000:2800:5CBDFB2ABAC501DEC60DAACD1F44C41CE8CB34209350494529CCF2B2AEEC3D26.png)

继续按下TAB键，焦点转移到容器2中配置了focusScopePriority的组件上。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.77499309672345974274819484673387:50001231000000:2800:6B0DE2D6F05CC61FC3F8772B8DC874870E9636559E6763555867F970C7648C84.png)

继续按下TAB键，焦点转移到容器1中名为Group1的组件上。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163816.44256888931954561013823461132215:50001231000000:2800:4144E64769EBC663ACA3BCB75214CE1DC85DBF2E8D241BD8D1B7F5655889CD6F.png)

### 示例5（设置tab走焦停留）

该示例通过配置tabStop实现使用tab走焦停留在组件上。

收起

自动换行

深色代码主题

复制

```typescript
1. import { ColorMetrics, LengthMetrics } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct TabStop {
6. build() {
7. Column({ space: 20 }) {
8. Column({ space: 20 }) {
9. Column({ space: 20 }) {
10. Row({ space: 5 }) {
11. Button("button 1")
12. .width(200).height(70).fontColor(Color.White)
13. .focusBox({
14. margin: LengthMetrics.px(20),
15. strokeColor: ColorMetrics.rgba(23, 169, 141),
16. strokeWidth: LengthMetrics.px(10)
17. })
18. }
19. Row({ space: 5 }) {
20. Button("button 2")
21. .width(200).height(70).fontColor(Color.White)
22. .focusBox({
23. margin: LengthMetrics.px(20),
24. strokeColor: ColorMetrics.rgba(23, 169, 141),
25. strokeWidth: LengthMetrics.px(10)
26. })
27. }
28. }.width('80%').margin({ top: 30 }).borderColor(Color.Black)
29. }.width('95%').margin({ top: 60 }).borderColor(Color.Black)
30. Column({ space: 20 }) {
31. Column({ space: 20 }) {
32. Row({ space: 5 }) {
33. Button("button 3")
34. .width(200)
35. .height('70%')
36. .fontColor(Color.White)
37. .focusBox({
38. margin: LengthMetrics.px(20),
39. strokeColor: ColorMetrics.rgba(23, 169, 141),
40. strokeWidth: LengthMetrics.px(10)
41. })
42. .margin({ top: 15 })
43. }
44. }
45. .width('80%')
46. .height('120')
47. .borderColor(Color.Black)
48. .margin({ top: 10 })
49. .tabStop(true)
50. .focusBox({
51. margin: LengthMetrics.px(20),
52. strokeColor: ColorMetrics.rgba(23, 169, 141),
53. strokeWidth: LengthMetrics.px(10)
54. })
55. .borderWidth(1)
56. }.width('95%').margin({ top: 50 }).borderColor(Color.Black)
57. }
58. }
59. }
```

示意图：

连续按下两次TAB键，焦点转移到button2上。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163817.08662642018405548506338491364548:50001231000000:2800:C14EEE0B247DA464D1A7CA4A160948F06C3581AC56D0E3155BB4372EC036008B.png)

接着按下TAB键，焦点转移到配置了tabStop的组件。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163817.57305504944742152633336858650212:50001231000000:2800:74DDE0994EE3A0B01A3685404F6F0BC56B6D87EB8E9D61DA3C0F6298A84A5DC8.png)

再按下Enter键，焦点转移至内部button3上。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163817.22142665362339622926682883442702:50001231000000:2800:C59F6B5A6F97A2497266D81F26E36557D80AEBC23E5F4017F707CEBA6D5A059E.png)

再按下ESC键，焦点转移到配置了tabStop的组件上。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163817.04553306413863526554678457562834:50001231000000:2800:36062D53AAF4CFD7847A98632940750A127DE1D3F24EB087EA2C56281F1E2B02.png)

再按下TAB键，焦点循环走焦到button1上。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163817.73218612548994256314314939636208:50001231000000:2800:1166037B36EDF95BCAC8FFE5AE5A0AD34DD222741BC09D4A7FEA2DE7DC4ADD01.png)

### 示例6（设置自定义走焦）

该示例通过配置nextFocus实现自定义走焦规则。

如果不配置nextFocus，默认的点击tab的走焦顺序为：M->A->B->C；配置了nextFocus以后，走焦顺序变更为：M->D->F->B。

收起

自动换行

深色代码主题

复制

```typescript
1. class MyButtonModifier implements AttributeModifier<ButtonAttribute> {
2. applyNormalAttribute(instance: ButtonAttribute): void {
3. instance.id('M')
4. instance.nextFocus({forward: 'D', up: 'C', down: 'D'})
5. }
6. }

8. @Entry
9. @Component
10. struct Index {
11. @State modifier: MyButtonModifier = new MyButtonModifier();
12. @State idList: string[] = ['A', 'B', 'C', 'D', 'E', 'F'];

14. build() {
15. Column({space: 10}) {
16. Row({space: 10}) {
17. Button("id: M")
18. .attributeModifier(this.modifier)
19. Button("id: " + this.idList[0])
20. .id(this.idList[0])
21. .nextFocus({forward: 'C', backward: 'M', up: 'E', right: 'F', down: 'B', left: 'D'});
22. Button("id: " + this.idList[1])
23. .id(this.idList[1])
24. }
25. Column({space: 10}) {
26. Button("id: " + this.idList[2])
27. .id(this.idList[2]);
28. Button("id: " + this.idList[3])
29. .id(this.idList[3])
30. .nextFocus({forward: 'F'});
31. }
32. Row({space: 10}) {
33. Button("id: " + this.idList[4])
34. .id(this.idList[4]);
35. Button("id: " + this.idList[5])
36. .id(this.idList[5])
37. .nextFocus({forward: 'B'});
38. }
39. }
40. }
41. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163817.25892438856589810665284544273164:50001231000000:2800:79DA5A8B7C11BF64A218902623F106035AA267FB488543E04F671FF68AF7DA85.gif)
