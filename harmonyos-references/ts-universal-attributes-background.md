---
title: 背景设置-基础属性-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-background
generated: '2025-10-18 04:36:55'
---

设置组件的背景样式。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## background10+

支持设备PhonePC/2in1TabletTVWearable

background(content: CustomBuilder | ResourceColor, options?: BackgroundOptions): T

设置组件背景。从API version 20开始，content参数新增了对[ResourceColor](ts-types.md#resourcecolor)类型的支持，并新增了背景向父组件的安全区扩展的能力。

说明

不支持[onAppear](ts-universal-events-show-hide.md#onappear)和[onDisappear](ts-universal-events-show-hide.md#ondisappear)等和节点挂载/卸载相关的事件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| content | [CustomBuilder](ts-types.md#custombuilder8) | [ResourceColor](ts-types.md#resourcecolor) | 是 | 自定义背景。 |
| options | [BackgroundOptions](ts-universal-attributes-background.md#backgroundoptions20对象说明) | 否 | 设置自定义背景选项。  **说明：**  API version 20之前，options:  {  align?: [Alignment](ts-appendix-enums.md#alignment)  } |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

- 自定义背景渲染存在一定延迟，不能响应事件。该属性不支持嵌套使用。
- CustomBuilder类型的背景不支持在预览器中预览。
- 从API version 20开始，支持动态更新背景。
- 同时设置background，backgroundColor，backgroundImage时，三者将按以下规则叠加显示：
  - 若background为ResourceColor类型，或设置ignoresLayoutSafeAreaEdges属性，则background位于最底层。
  - 其他情况下，background位于最上层。

## BackgroundOptions20+对象说明

支持设备PhonePC/2in1TabletTVWearable

background配置选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| align10+ | [Alignment](ts-appendix-enums.md#alignment) | 否 | 是 | 自定义背景与组件的对齐方式。该属性仅对CustomBuilder类型的背景生效。如果设置了ignoresLayoutSafeAreaEdges，则背景的布局区域为包含了扩展安全区的范围。  默认值：Alignment.Center  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| ignoresLayoutSafeAreaEdges | Array<[LayoutSafeAreaEdge](ts-universal-attributes-expand-safe-area.md#layoutsafeareaedge12)> | 否 | 是 | 配置背景要扩展到的安全区，包括：状态栏，导航栏和[safeAreaPadding](ts-universal-attributes-size.md#safeareapadding14)。  默认值：  - CustomBuilder背景：[]，不扩展。  - ResourceColor背景：[LayoutSafeAreaEdge.ALL]，扩展至所有方向。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

说明

Shape, RowSplit, ColumnSplit, SideBarContainer, Stepper, List, Grid, WaterFlow, Scroll, Refresh, Swiper, Tabs组件的clip属性默认值为true，子组件的背景扩展会被裁剪。

## backgroundColor

支持设备PhonePC/2in1TabletTVWearable

backgroundColor(value: ResourceColor): T

设置组件背景色。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | 是 | 设置组件的背景色。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundColor18+

支持设备PhonePC/2in1TabletTVWearable

backgroundColor(color: Optional<ResourceColor>): T

设置组件背景色。与[backgroundColor](ts-universal-attributes-background.md#backgroundcolor)相比，color参数新增了对undefined类型的支持。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | Optional<[ResourceColor](ts-types.md#resourcecolor)> | 是 | 设置组件的背景色。  当color的值为undefined时，恢复为默认透明的背景色。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

当通过[backgroundBlurStyle](ts-universal-attributes-background.md#backgroundblurstyle9)中的inactiveColor指定背景色时，不建议再通过backgroundColor设置背景色。

## backgroundColor20+

支持设备PhonePC/2in1TabletTVWearable

backgroundColor(color: Optional<ResourceColor | ColorMetrics>): T

设置组件背景色。与[backgroundColor](ts-universal-attributes-background.md#backgroundcolor18)相比，color参数新增了对[ColorMetrics](js-apis-arkui-graphics.md#colormetrics12)类型的支持。

**卡片能力：** 从API version 20开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | Optional<[ResourceColor](ts-types.md#resourcecolor) | [ColorMetrics](js-apis-arkui-graphics.md#colormetrics12)> | 是 | 设置组件的背景色。  当color的值为undefined时，恢复为默认透明的背景色。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundImage

支持设备PhonePC/2in1TabletTVWearable

backgroundImage(src: ResourceStr | PixelMap, repeat?: ImageRepeat): T

设置组件的背景图片。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | [ResourceStr](ts-types.md#resourcestr) | [PixelMap12+](arkts-apis-image-pixelmap.md) | 是 | 图片地址，支持网络图片资源地址、本地图片资源地址、Base64和PixelMap资源，不支持svg和gif类型的图片。 |
| repeat | [ImageRepeat](ts-appendix-enums.md#imagerepeat) | 否 | 设置背景图片的重复样式，默认不重复。当设置的背景图片为透明底色图片，且同时设置了backgroundColor时，二者叠加显示，背景颜色在最底部。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundImage18+

支持设备PhonePC/2in1TabletTVWearable

backgroundImage(src: ResourceStr | PixelMap, options?: BackgroundImageOptions): T

设置组件的背景图片。与[backgroundImage](ts-universal-attributes-background.md#backgroundimage)相比，增加了设置图片同步或异步加载方式的能力。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | [ResourceStr](ts-types.md#resourcestr) | [PixelMap](arkts-apis-image-pixelmap.md) | 是 | 图片地址，支持网络图片资源地址、本地图片资源地址、Base64和PixelMap资源，不支持svg、gif和webp等类型的动图。 |
| options | [BackgroundImageOptions](ts-universal-attributes-image-effect.md#backgroundimageoptions18) | 否 | 设置背景图选项。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundImageSize

支持设备PhonePC/2in1TabletTVWearable

backgroundImageSize(value: SizeOptions | ImageSize): T

设置组件背景图片的宽度和高度。当未设置backgroundImageSize时，默认组件背景图片宽高效果为ImageSize.Auto。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [SizeOptions](ts-types.md#sizeoptions) | [ImageSize](ts-appendix-enums.md#imagesize) | 是 | 设置背景图像的高度和宽度。默认保持原图的比例不变。  width和height取值范围： [0, +∞)  **说明：**  width和height均设置为小于或等于0的值时，按值为0显示。当width和height中只有一个值未设置或者设置为小于等于0的值时，另一个会根据图片原始宽高比进行调整。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundImagePosition

支持设备PhonePC/2in1TabletTVWearable

backgroundImagePosition(value: Position | Alignment): T

设置背景图的位置。当未设置backgroundImagePosition时，组件默认背景图位置为当前组件左上角。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Position](ts-types.md#position) | [Alignment](ts-appendix-enums.md#alignment) | 是 | 设置背景图在组件中显示位置，即相对于组件左上角的坐标。  x和y值设置百分比时，偏移量是相对组件自身宽高计算的。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## BlurStyle9+

支持设备PhonePC/2in1TabletTVWearable

模糊样式类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Thin | - | 轻薄材质模糊。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Regular | - | 普通厚度材质模糊。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Thick | - | 厚材质模糊。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| BACKGROUND_THIN10+ | - | 近距景深模糊。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| BACKGROUND_REGULAR10+ | - | 中距景深模糊。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| BACKGROUND_THICK10+ | - | 远距景深模糊。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| BACKGROUND_ULTRA_THICK10+ | - | 超远距景深模糊。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| NONE10+ | - | 关闭模糊。  **卡片能力：** 从API version 10开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| COMPONENT_ULTRA_THIN11+ | 8 | 组件超轻薄材质模糊。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| COMPONENT_THIN11+ | 9 | 组件轻薄材质模糊。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| COMPONENT_REGULAR11+ | 10 | 组件普通材质模糊。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| COMPONENT_THICK11+ | 11 | 组件厚材质模糊。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| COMPONENT_ULTRA_THICK11+ | 12 | 组件超厚材质模糊。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## SystemAdaptiveOptions19+

支持设备PhonePC/2in1TabletTVWearable

系统自适应调节参数，系统会默认开启根据芯片算力进行自适应效果调节的能力。

**卡片能力：** 从API version 19开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| disableSystemAdaptation | boolean | 否 | 是 | 系统自适应调节参数，推荐不携带该参数。该参数只影响低算力设备，低算力设备的定义由设备厂商决定。在低芯片算力的设备上，会根据算力和负载等条件，自动决策是否使用低算力的近似效果替代原有效果，比如模糊效果会结合接口中携带的模糊相关参数值及其他低算力处理逻辑，进行自适应效果降级处理。如果想关闭该功能，可以将该标志置为true。  默认值：false |

## backgroundBlurStyle9+

支持设备PhonePC/2in1TabletTVWearable

backgroundBlurStyle(value: BlurStyle, options?: BackgroundBlurStyleOptions): T

为当前组件提供一种背景材质模糊能力，通过枚举值的方式封装了不同的模糊半径、蒙版颜色、蒙版透明度、饱和度、亮度。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 是 | 背景模糊样式。模糊样式中封装了模糊半径、蒙版颜色、蒙版透明度、饱和度、亮度五个参数。 |
| options | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | 背景模糊选项。  该参数在ArkTS卡片中，暂不支持使用。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundBlurStyle18+

支持设备PhonePC/2in1TabletTVWearable

backgroundBlurStyle(style: Optional<BlurStyle>, options?: BackgroundBlurStyleOptions): T

为当前组件提供一种背景材质模糊能力，通过枚举值的方式封装了不同的模糊半径、蒙版颜色、蒙版透明度、饱和度、亮度。与[backgroundBlurStyle9+](ts-universal-attributes-background.md#backgroundblurstyle9)相比，style参数新增了对undefined类型的支持。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | Optional<[BlurStyle](ts-universal-attributes-background.md#blurstyle9)> | 是 | 背景模糊样式。模糊样式中封装了模糊半径、蒙版颜色、蒙版透明度、饱和度、亮度五个参数。  当style的值为undefined时，恢复为默认关闭模糊的背景。 |
| options | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | 背景模糊选项。  该参数在ArkTS卡片中，暂不支持使用。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

当通过backgroundBlurStyle中的inactiveColor指定背景色时，不建议再通过[backgroundColor](ts-universal-attributes-background.md#backgroundcolor)设置背景色。

## backgroundBlurStyle19+

支持设备PhonePC/2in1TabletTVWearable

backgroundBlurStyle(style: Optional<BlurStyle>, options?: BackgroundBlurStyleOptions, sysOptions?: SystemAdaptiveOptions): T

为当前组件提供一种背景材质模糊能力，通过枚举值的方式封装了不同的模糊半径、蒙版颜色、蒙版透明度、饱和度、亮度。与[backgroundBlurStyle18+](ts-universal-attributes-background.md#backgroundblurstyle18)相比，新增了sysOptions参数，即支持系统自适应调节参数。

**卡片能力：** 从API version 19开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | Optional<[BlurStyle](ts-universal-attributes-background.md#blurstyle9)> | 是 | 背景模糊样式。模糊样式中封装了模糊半径、蒙版颜色、蒙版透明度、饱和度、亮度五个参数。  当style的值为undefined时，恢复为默认关闭模糊的背景。 |
| options | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | 背景模糊选项。  该参数在ArkTS卡片中，暂不支持使用。 |
| sysOptions | [SystemAdaptiveOptions](ts-universal-attributes-background.md#systemadaptiveoptions19) | 否 | 系统自适应调节参数。  默认值：{ disableSystemAdaptation: false } |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

当通过backgroundBlurStyle中的inactiveColor指定背景色时，不建议再通过[backgroundColor](ts-universal-attributes-background.md#backgroundcolor)设置背景色。

## backdropBlur

支持设备PhonePC/2in1TabletTVWearable

backdropBlur(value: number, options?: BlurOptions): T

为组件添加背景模糊效果，支持自定义设置模糊半径和灰阶参数。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 为当前组件添加背景模糊效果，入参为模糊半径，模糊半径越大越模糊，为0时不模糊。 |
| options11+ | [BlurOptions](ts-universal-attributes-foreground-blur-style.md#bluroptions11) | 否 | 灰阶梯参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backdropBlur18+

支持设备PhonePC/2in1TabletTVWearable

backdropBlur(radius: Optional<number>, options?: BlurOptions): T

为组件添加背景模糊效果，支持自定义设置模糊半径和灰阶参数。与[backdropBlur](ts-universal-attributes-background.md#backdropblur)相比，radius参数新增了对undefined类型的支持。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| radius | Optional<number> | 是 | 为当前组件添加背景模糊效果，入参为模糊半径，模糊半径越大越模糊，为0时不模糊。  当radius的值为undefined时，恢复为默认无模糊的背景。 |
| options | [BlurOptions](ts-universal-attributes-foreground-blur-style.md#bluroptions11) | 否 | 灰阶梯参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

blur和backdropBlur是实时模糊接口，会每帧进行实时渲染，性能负载较高。当模糊内容和模糊半径都不需要变化时，建议使用[静态模糊接口](js-apis-effectkit.md#blur)。

## backdropBlur19+

支持设备PhonePC/2in1TabletTVWearable

backdropBlur(radius: Optional<number>, options?: BlurOptions, sysOptions?: SystemAdaptiveOptions): T

为组件添加背景模糊效果，支持自定义设置模糊半径和灰阶参数。与[backdropBlur18+](ts-universal-attributes-background.md#backdropblur18)相比，新增了sysOptions参数，即支持系统自适应调节参数。

**卡片能力：** 从API version 19开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| radius | Optional<number> | 是 | 为当前组件添加背景模糊效果，入参为模糊半径，模糊半径越大越模糊，为0时不模糊。  当radius的值为undefined时，恢复为默认无模糊的背景。 |
| options | [BlurOptions](ts-universal-attributes-foreground-blur-style.md#bluroptions11) | 否 | 灰阶梯参数。 |
| sysOptions | [SystemAdaptiveOptions](ts-universal-attributes-background.md#systemadaptiveoptions19) | 否 | 系统自适应调节参数。  默认值：{ disableSystemAdaptation: false } |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

backgroundBlurStyle、blur和backdropBlur为实时接口，每帧执行实时渲染，性能负载较大。当模糊内容与模糊半径均无需变动时，推荐采用静态模糊接口[blur](js-apis-effectkit.md#blur)。最佳实践请参考[图像模糊动效优化-使用场景](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-fuzzy-scene-performance-optimization#section4945532519)。

## backgroundEffect11+

支持设备PhonePC/2in1TabletTVWearable

backgroundEffect(options: BackgroundEffectOptions): T

设置组件背景属性，包括背景模糊半径、亮度、饱和度和颜色等参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11) | 是 | 设置组件背景属性包括：饱和度，亮度，颜色。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundEffect18+

支持设备PhonePC/2in1TabletTVWearable

backgroundEffect(options: Optional<BackgroundEffectOptions>): T

设置组件背景属性，包括背景模糊半径、亮度、饱和度和颜色等参数。与[backgroundEffect11+](ts-universal-attributes-background.md#backgroundeffect11)相比，options参数新增了对undefined类型的支持。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | Optional<[BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11)> | 是 | 设置组件背景属性包括：饱和度，亮度，颜色。  当options的值为undefined时，恢复为无效果的背景。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundEffect19+

支持设备PhonePC/2in1TabletTVWearable

backgroundEffect(options: Optional<BackgroundEffectOptions>, sysOptions?: SystemAdaptiveOptions): T

设置组件背景属性，包括背景模糊半径、亮度、饱和度和颜色等参数。与[backgroundEffect18+](ts-universal-attributes-background.md#backgroundeffect18)相比，新增了sysOptions参数，即支持系统自适应调节参数。

说明

backgroundEffect接口为实时接口，每帧对模糊等效果执行实时渲染，性能负载较大。当组件背景模糊效果无需变动时，推荐采用静态模糊接口[blur](js-apis-effectkit.md#blur)实现模糊效果。最佳实践请参考：[图像模糊动效优化-使用场景](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-fuzzy-scene-performance-optimization#section4945532519)。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | Optional<[BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11)> | 是 | 设置组件背景属性包括：饱和度，亮度，颜色。  当options的值为undefined时，恢复为无效果的背景。 |
| sysOptions | [SystemAdaptiveOptions](ts-universal-attributes-background.md#systemadaptiveoptions19) | 否 | 系统自适应调节参数。  默认值：{ disableSystemAdaptation: false } |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## BackgroundEffectOptions11+

支持设备PhonePC/2in1TabletTVWearable

背景效果参数。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| radius | number | 否 | 否 | 模糊半径，取值范围：[0, +∞)，默认为0。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| saturation | number | 否 | 是 | 饱和度，取值范围：[0, +∞)，默认为1。推荐取值范围：[0, 50]。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| brightness | number | 否 | 是 | 亮度，取值范围：[0, +∞)，默认为1。推荐取值范围：[0, 2]。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| color | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 颜色，默认透明色。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| adaptiveColor | [AdaptiveColor](ts-universal-attributes-foreground-blur-style.md#adaptivecolor10枚举说明) | 否 | 是 | 背景模糊效果使用的取色模式,默认为DEFAULT。使用AVERAGE时color必须带有透明度，取色模式才生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| blurOptions | [BlurOptions](ts-universal-attributes-foreground-blur-style.md#bluroptions11) | 否 | 是 | 灰阶模糊参数，默认为[0,0]。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| policy14+ | [BlurStyleActivePolicy](ts-universal-attributes-background.md#blurstyleactivepolicy14) | 否 | 是 | 模糊激活策略。  默认值：BlurStyleActivePolicy.ALWAYS_ACTIVE  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| inactiveColor14+ | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 模糊不生效时使用的背景色。该参数需配合policy参数使用。当policy使模糊失效时，控件模糊效果会被移除，如果设置了inactiveColor会使用inactiveColor作为控件背景色。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |

## backgroundImageResizable12+

支持设备PhonePC/2in1TabletTVWearable

backgroundImageResizable(value: ResizableOptions): T

设置背景图在拉伸时可调整大小的图像选项。

设置合法的ResizableOptions时，[backgroundImage](ts-universal-attributes-background.md#backgroundimage)属性中的repeat参数设置不生效。

当设置top+bottom大于原图的高或者left+right大于原图的宽时，ResizableOptions属性设置不生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResizableOptions](ts-basic-components-image.md#resizableoptions11) | 是 | 图像拉伸时可调整大小的图像选项。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## BackgroundBlurStyleOptions10+对象说明

支持设备PhonePC/2in1TabletTVWearable

继承自[BlurStyleOptions](ts-universal-attributes-foreground-blur-style.md#blurstyleoptions)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| policy14+ | [BlurStyleActivePolicy](ts-universal-attributes-background.md#blurstyleactivepolicy14) | 否 | 是 | 模糊激活策略。  默认值：BlurStyleActivePolicy.ALWAYS_ACTIVE  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| inactiveColor14+ | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 模糊不生效时使用的背景色。该参数需配合policy参数使用。当policy使模糊失效时，控件模糊效果会被移除，如果设置了inactiveColor会使用inactiveColor作为控件背景色。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |

## BlurStyleActivePolicy14+

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FOLLOWS_WINDOW_ACTIVE_STATE | 0 | 模糊效果跟随窗口焦点状态变化，非焦点不模糊，焦点模糊。 |
| ALWAYS_ACTIVE | 1 | 一直有模糊效果。 |
| ALWAYS_INACTIVE | 2 | 一直无模糊效果。 |

## backgroundBrightness12+

支持设备PhonePC/2in1TabletTVWearable

backgroundBrightness(params: BackgroundBrightnessOptions): T

设置组件背景提亮效果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| params | [BackgroundBrightnessOptions](ts-universal-attributes-background.md#backgroundbrightnessoptions12对象说明) | 是 | 设置组件背景提亮效果，包括：亮度变化速率，提亮程度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## backgroundBrightness18+

支持设备PhonePC/2in1TabletTVWearable

backgroundBrightness(options: Optional<BackgroundBrightnessOptions>): T

设置组件背景提亮效果。与[backgroundBrightness12+](ts-universal-attributes-background.md#backgroundbrightness12)相比，options参数新增了对undefined类型的支持。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | Optional<[BackgroundBrightnessOptions](ts-universal-attributes-background.md#backgroundbrightnessoptions12对象说明)> | 是 | 设置组件背景提亮效果，包括：亮度变化速率，提亮程度。  当options的值为undefined时，恢复为无提亮效果的背景。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## BackgroundBrightnessOptions12+对象说明

支持设备PhonePC/2in1TabletTVWearable

背景亮度选项。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| rate | number | 否 | 否 | 亮度变化速率。亮度变化速率越大，提亮程度下降速度越快。若rate为0，则lightUpDegree将不生效，即不会产生任何提亮效果。  默认值：0.0  取值范围：(0.0, +∞) |
| lightUpDegree | number | 否 | 否 | 提亮程度。提亮程度越大，亮度提升程度越大。  默认值：0.0  取值范围：[-1.0, 1.0] |

说明

对于组件背景内容，每个像素自身的亮度（灰阶值）的计算公式为：

Y = （0.299R + 0.587G + 0.114B）/ 255.0（R、G、B分别表示像素红色、绿色和蓝色通道的值，Y表示灰阶值），通过上述公式将像素点的灰阶值归一化至0~1的范围。

每个像素的亮度提升计算公式为：ΔY = -rate\*Y + lightUpDegree。例如，当rate=0.5，lightUpDegree=0.5时，对于灰阶值为0.2的像素点，亮度增加值为-0.5\*0.2 + 0.5 = 0.4，对于灰阶值为1的像素点，亮度增加值为-0.5\*1 + 0.5 = 0。

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置背景基础样式）

该示例通过配置backgroundColor、backgroundImage、backgroundImageSize和backgroundImagePosition设置背景的基础样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BackgroundExample {

6. build() {
7. Column({ space: 5 }) {
8. Text('background color').fontSize(9).width('90%').fontColor(0xCCCCCC)
9. Row().width('90%').height(50).backgroundColor(0xE5E5E5).border({ width: 1 })

11. Text('background image repeat along X').fontSize(9).width('90%').fontColor(0xCCCCCC)
12. Row()
13. //$r('app.media.image')需要替换为开发者所需的图像资源文件。
14. .backgroundImage($r('app.media.image'), ImageRepeat.X)
15. .backgroundImageSize({ width: '250px', height: '140px' })
16. .width('90%')
17. .height(70)
18. .border({ width: 1 })

20. Text('background image repeat along Y').fontSize(9).width('90%').fontColor(0xCCCCCC)
21. Row()
22. //$r('app.media.image')需要替换为开发者所需的图像资源文件。
23. .backgroundImage($r('app.media.image'), ImageRepeat.Y)
24. .backgroundImageSize({ width: '500px', height: '120px' })
25. .width('90%')
26. .height(100)
27. .border({ width: 1 })

29. Text('background image size').fontSize(9).width('90%').fontColor(0xCCCCCC)
30. Row()
31. .width('90%').height(150)
32. //$r('app.media.image')需要替换为开发者所需的图像资源文件。
33. .backgroundImage($r('app.media.image'), ImageRepeat.NoRepeat)
34. .backgroundImageSize({ width: 1000, height: 500 })
35. .border({ width: 1 })

37. Text('background fill the box(Cover)').fontSize(9).width('90%').fontColor(0xCCCCCC)
38. // 不保证图片完整的情况下占满盒子
39. Row()
40. .width(200)
41. .height(50)
42. //$r('app.media.image')需要替换为开发者所需的图像资源文件。
43. .backgroundImage($r('app.media.image'), ImageRepeat.NoRepeat)
44. .backgroundImageSize(ImageSize.Cover)
45. .border({ width: 1 })

47. Text('background fill the box(Contain)').fontSize(9).width('90%').fontColor(0xCCCCCC)
48. // 保证图片完整的情况下放到最大
49. Row()
50. .width(200)
51. .height(50)
52. //$r('app.media.image')需要替换为开发者所需的图像资源文件。
53. .backgroundImage($r('app.media.image'), ImageRepeat.NoRepeat)
54. .backgroundImageSize(ImageSize.Contain)
55. .border({ width: 1 })

57. Text('background image position').fontSize(9).width('90%').fontColor(0xCCCCCC)
58. Row()
59. .width(100)
60. .height(50)
61. //$r('app.media.image')需要替换为开发者所需的图像资源文件。
62. .backgroundImage($r('app.media.image'), ImageRepeat.NoRepeat)
63. .backgroundImageSize({ width: 1000, height: 560 })
64. .backgroundImagePosition({ x: -500, y: -300 })
65. .border({ width: 1 })
66. }
67. .width('100%').height('100%').padding({ top: 5 })
68. }
69. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163852.40375825264110042642234958481836:50001231000000:2800:5133630057BE810577571B3C421A3282C3625C29F00378C5774FA909A7F8B2EF.png)

### 示例2（设置背景模糊样式）

该示例通过backgroundBlurStyle设置背景模糊样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BackgroundBlurStyleDemo {
5. build() {
6. Column() {
7. Row() {
8. Text("Thin Material")
9. }
10. .width('50%')
11. .height('50%')
12. .backgroundBlurStyle(BlurStyle.Thin,
13. { colorMode: ThemeColorMode.LIGHT, adaptiveColor: AdaptiveColor.DEFAULT, scale: 1.0 })
14. .position({ x: '15%', y: '30%' })
15. }
16. .height('100%')
17. .width('100%')
18. .backgroundImage($r('app.media.bg'))
19. .backgroundImageSize(ImageSize.Cover)
20. }
21. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163852.54084485086725604385288703068618:50001231000000:2800:2E65AAAAFE01EBE8050205A47E1AED457E4EA7DFD3E373F97EA62DFFD18585B1.png)

### 示例3（设置组件背景）

该示例通过background设置组件背景。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BackgroundExample {
5. @Builder renderBackground() {
6. Column() {
7. Progress({value : 50})
8. }
9. }

11. build() {
12. Column() {
13. Text("content")
14. .width(100)
15. .height(40)
16. .fontColor("#FFF")
17. .position({x:50, y:80})
18. .textAlign(TextAlign.Center)
19. .backgroundColor(Color.Green)
20. }
21. .width(200).height(200)
22. .background(this.renderBackground)
23. .backgroundColor(Color.Gray)
24. }
25. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163853.39398533680982802394442821179324:50001231000000:2800:450945EA59CDD44799AFEC17F92D2D0FBCC991D4725FA35D9355AED03E937FA1.png)

### 示例4（设置组件背景提亮效果）

该示例通过backgroundBrightness设置组件背景提亮效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BackgroundBrightnessDemo {
5. build() {
6. Column() {
7. Row() {
8. Text("BackgroundBrightness")
9. }
10. .width(200)
11. .height(100)
12. .position({ x: 100, y: 100 })
13. .backgroundBlurStyle(BlurStyle.Thin, { colorMode: ThemeColorMode.LIGHT, adaptiveColor: AdaptiveColor.DEFAULT})
14. .backgroundBrightness({rate:0.5,lightUpDegree:0.5}) // 背景提亮效果
15. }
16. .width('100%')
17. .height('100%')
18. .backgroundImage($r('app.media.image'))
19. .backgroundImageSize(ImageSize.Cover)
20. }
21. }
```

效果图如下：

rate和lightUpDegree参数值为0.5,0.5：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163853.41477926415682355022177195436324:50001231000000:2800:F0CB4320C8BBD7738C0BC83736C03C382927D9AD98E6CC225CBC4CE9BAB054A5.png)

修改rate和lightUpDegree参数值为0.5,-0.1：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163853.33732401249290730509319387109060:50001231000000:2800:09C19BB801A9450DEAD9544855A20E2EFC7470DD3971C3E6BF70B5BE4CD22D9C.png)

去掉backgroundBrightness的设置，效果如下：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163853.76314970527443232761576799089095:50001231000000:2800:11E440D3ED8BDD891EF7347A154D0987FA457AA5C3EC4617020B399F62277A86.png)

### 示例5（设置模糊属性）

该示例提供了模糊属性的实现方法。通过blur设置内容模糊，通过backdropBlur设置背景模糊。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BlurEffectsExample {
5. build() {
6. Column({ space: 10 }) {
7. // 对字体进行模糊
8. Text('font blur').fontSize(15).fontColor(0xCCCCCC).width('90%')
9. Flex({ alignItems: ItemAlign.Center }) {
10. Text('original text').margin(10)
11. Text('blur text')
12. .blur(5).margin(10)
13. Text('blur text')
14. .blur(10, undefined).margin(10) // 内容模糊半径为5，禁用系统自适应优化策略。
15. Text('blur text')
16. .blur(15).margin(10)
17. }.width('90%').height(40)
18. .backgroundColor(0xF9CF93)

21. // 对背景进行模糊
22. Text('backdropBlur').fontSize(15).fontColor(0xCCCCCC).width('90%')
23. Text()
24. .width('90%')
25. .height(40)
26. .fontSize(16)
27. .backdropBlur(3)
28. .backgroundImage($r('app.media.image'))
29. .backgroundImageSize({ width: 1200, height: 160 })
30. }.width('100%').margin({ top: 5 })
31. }
32. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163853.70000894159639213288879322121881:50001231000000:2800:623E64D1712DF38D95F7A7F226D4D14A7FCE8A59B5D960674E80A3249F613E43.png)

### 示例6（设置文字异形模糊效果）

该示例通过blendMode和backgroundEffect实现文字异形模糊效果。

如果出现漏线问题，开发者应首先确保两个blendMode所在组件大小严格相同。如果确认相同，可能是组件边界落在浮点数坐标上导致，可尝试设置[pixelRound](ts-universal-attributes-pixelroundforcomponent.md#pixelround)通用属性，使产生的白线、暗线两侧的组件边界对齐到整数像素坐标上。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. @State shColor: Color = Color.White;
6. @State sizeDate: number = 20;
7. @State rVal: number = 255;
8. @State gVal: number = 255;
9. @State bVal: number = 255;
10. @State aVal: number = 0.1;
11. @State rad: number = 40;
12. @State satVal: number = 0.8;
13. @State briVal: number = 1.5;
14. build() {
15. Stack() {
16. Image($r('app.media.image'))
17. Column() {
18. Column({ space: 0 }) {
19. Column() {
20. Text('11')
21. .fontSize(144)
22. .fontWeight(FontWeight.Bold)
23. .fontColor('rgba(255,255,255,1)')
24. .fontFamily('HarmonyOS-Sans-Digit')
25. .maxLines(1)
26. .lineHeight(120 * 1.25)
27. .height(120 * 1.25)
28. .letterSpacing(4 * 1.25)
29. Text('42')
30. .fontSize(144)
31. .fontWeight(FontWeight.Bold)
32. .fontColor('rgba(255,255,255,1)')
33. .fontFamily('HarmonyOS-Sans-Digit')
34. .maxLines(1)
35. .lineHeight(120 * 1.25)
36. .height(120 * 1.25)
37. .letterSpacing(4 * 1.25)
38. .shadow({
39. color: 'rgba(0,0,0,0)',
40. radius: 20,
41. offsetX: 0,
42. offsetY: 0
43. })
44. Row() {
45. Text('10月16日')
46. .fontSize(this.sizeDate)
47. .height(22)
48. .fontWeight('medium')
49. .fontColor('rgba(255,255,255,1)')
50. Text('星期一')
51. .fontSize(this.sizeDate)
52. .height(22)
53. .fontWeight('medium')
54. .fontColor('rgba(255,255,255,1)')
55. }
56. }
57. .blendMode(BlendMode.DST_IN, BlendApplyType.OFFSCREEN)
58. .pixelRound({
59. start: PixelRoundCalcPolicy.FORCE_FLOOR ,
60. top: PixelRoundCalcPolicy.FORCE_FLOOR ,
61. end: PixelRoundCalcPolicy.FORCE_CEIL,
62. bottom: PixelRoundCalcPolicy.FORCE_CEIL
63. })
64. }
65. .blendMode(BlendMode.SRC_OVER, BlendApplyType.OFFSCREEN)
66. .backgroundEffect({
67. radius: this.rad,
68. saturation: this.satVal,
69. brightness: this.briVal,
70. color: this.getVolumeDialogWindowColor()
71. })
72. .justifyContent(FlexAlign.Center)
73. .pixelRound({
74. start: PixelRoundCalcPolicy.FORCE_FLOOR ,
75. top: PixelRoundCalcPolicy.FORCE_FLOOR ,
76. end: PixelRoundCalcPolicy.FORCE_CEIL,
77. bottom: PixelRoundCalcPolicy.FORCE_CEIL
78. })
79. }
80. }
81. }
82. getVolumeDialogWindowColor(): ResourceColor | string {
83. return `rgba(${this.rVal.toFixed(0)}, ${this.gVal.toFixed(0)}, ${this.bVal.toFixed(0)}, ${this.aVal.toFixed(0)})`;
84. }
85. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163853.13422608244567032477335467404721:50001231000000:2800:E8A82883F4952B2B406431FA27EE0AD714D6E09BA9EF380F317B2CC4F85519C8.jpeg)

### 示例7（模糊效果对比）

该示例对比了backgroundEffect、backDropBlur和backgroundBlurStyle三种不同的模糊效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BackGroundBlur {
5. private imageSize: number = 150;

7. build() {
8. Column({ space: 5 }) {
9. // backgroundBlurStyle通过枚举值的方式设置模糊参数
10. Stack() {
11. Image($r('app.media.test'))
12. .width(this.imageSize)
13. .height(this.imageSize)
14. Column()
15. .width(this.imageSize)
16. .height(this.imageSize)
17. .backgroundBlurStyle(BlurStyle.Thin)
18. }

20. // backgroundEffect 可以自定义设置 模糊半径，亮度，饱和度等参数
21. Stack() {
22. Image($r('app.media.test'))
23. .width(this.imageSize)
24. .height(this.imageSize)
25. Column()
26. .width(this.imageSize)
27. .height(this.imageSize)
28. .backgroundEffect({ radius: 20, brightness: 0.6, saturation: 15 })
29. }

31. // backdropBlur 只能设置模糊半径和灰阶参数
32. Stack() {
33. Image($r('app.media.test'))
34. .width(this.imageSize)
35. .height(this.imageSize)
36. Column()
37. .width(this.imageSize)
38. .height(this.imageSize)
39. .backdropBlur(20, { grayscale: [30, 50] })
40. }
41. }
42. .width('100%')
43. .padding({ top: 5 })
44. }
45. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163853.47011003926567330072214545003231:50001231000000:2800:99239E644EAEBD31BC58CD2DE75F432E21C33FF962225FFD09100277E1DB9839.png)

### 示例8（设置P3色域背景效果）

该示例通过backgroundColor设置P3色域背景效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. // 设置P3色域时需要在ets/entryability/EntryAbility.ets中，通过setColorSpace接口将当前窗口设置为广色域。
3. import { ColorMetrics } from '@kit.ArkUI';

5. @Entry
6. @Component
7. struct P3BackgroundDemo {
8. @State p3Color: ColorMetrics = ColorMetrics.colorWithSpace(ColorSpace.DISPLAY_P3, 0, 0.3, 0.8, 1);

10. build() {
11. Column({ space: 5 }) {
12. Text('background color with colorMetrics').fontSize(9).width('90%').fontColor(0xCCCCCC)
13. Row().width('90%').height(50).backgroundColor(this.p3Color)
14. }
15. .width('100%')
16. .height('100%')
17. }
18. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163853.22193025928216089263794526765251:50001231000000:2800:9DFE3A8F153061386AD8B1CB04878E1441B7C8B4D29044994FC3D16A2B9C5AAE.png)

### 示例9（设置组件背景扩展）

该示例通过background实现组件背景扩展到父组件的安全区。

收起

自动换行

深色代码主题

复制

```typescript
1. import { LengthMetrics } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct BackgroundExtension {
6. @Builder
7. myImages() {
8. Column() {
9. Image($r('app.media.startIcon'))
10. .width('100%')
11. .height('100%')
12. }
13. }

15. build() {
16. Column({space: 10}) {
17. Stack() {
18. // CustomBuilder类型的背景设置了ignoresLayoutSafeAreaEdges属性，背景扩展到父组件安全区
19. Column()
20. .size({ width: '100%', height: '100%' })
21. .border({ width: 1, color: Color.Red })
22. .background(
23. this.myImages(),
24. { align: Alignment.Center , ignoresLayoutSafeAreaEdges: [ LayoutSafeAreaEdge.START, LayoutSafeAreaEdge.TOP ] }
25. )
26. }
27. .size({ width: 300, height: 300 })
28. .backgroundColor('#004aaf')
29. .safeAreaPadding(LengthMetrics.vp(50))

31. Stack() {
32. // ResourceColor类型的背景未设置ignoresLayoutSafeAreaEdges属性，背景默认扩展到父组件安全区
33. Column()
34. .size({ width: '100%', height: '100%' })
35. .border({ width: 1, color: Color.Red })
36. .background('#d5d5d5', { align: Alignment.Center })
37. }
38. .size({ width: 300, height: 300 })
39. .backgroundColor('#707070')
40. .safeAreaPadding(LengthMetrics.vp(50))
41. }
42. .margin(10)
43. }
44. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163853.51457418170573727723908090397342:50001231000000:2800:75F18A890D792DB8857C4BAEB4B54453700C6289CC22FA02C4D3DFE667AC7732.png)
