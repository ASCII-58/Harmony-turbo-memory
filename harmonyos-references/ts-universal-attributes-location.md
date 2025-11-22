---
title: 位置设置-布局与边框-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-location
generated: '2025-10-18 04:40:12'
---

设置组件对齐方式、布局方向及显示位置。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## align

支持设备PhonePC/2in1TabletTVWearable

align(value: Alignment): T

设置容器元素绘制区域内的子元素的对齐方式，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Alignment](ts-appendix-enums.md#alignment) | 是 | 设置容器元素绘制区域内的子元素的对齐方式。  只在Stack、FolderStack、Shape、Button、Marquee、StepperItem、Text、TextArea、TextInput、[RichEditor](ts-basic-components-richeditor.md)、Hyperlink、SymbolGlyph、ListItem、GridItem、Scroll、FlowItem、ImageAnimator、LoadingProgress、PatternLock、Progress、QRCode、TextClock、TextTimer、MenuItem、Toggle、Checkbox、NodeContainer中生效，其中和文本相关的组件Marquee、Text、TextArea、TextInput、RichEditor、Hyperlink的align结果参考[textAlign](ts-basic-components-text.md#textalign)。  不支持textAlign属性的组件则无法设置水平方向的文字对齐。  默认值：Alignment.Center  **说明：**  该属性不支持镜像能力。  在Stack中该属性与alignContent效果一致，只能设置子组件在容器内的对齐方式。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## align20+

支持设备PhonePC/2in1TabletTVWearable

align(alignment: Alignment | LocalizedAlignment): T

设置容器元素绘制区域内的子元素的对齐方式，增加支持镜像的能力，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 20开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| alignment | [Alignment](ts-appendix-enums.md#alignment) | [LocalizedAlignment](ts-appendix-enums.md#localizedalignment20) | 是 | 设置容器元素绘制区域内的子元素的对齐方式，增加支持镜像的能力。  LocalizedAlignment只在[Shape](ts-drawing-components-shape.md)、[Button](ts-basic-components-button.md)、[GridItem](ts-container-griditem.md)、[FlowItem](ts-container-flowitem.md)、[ImageAnimator](ts-basic-components-imageanimator.md)、[LoadingProgress](ts-basic-components-loadingprogress.md)、[PatternLock](ts-basic-components-patternlock.md)、[Progress](ts-basic-components-progress.md)、[QRCode](ts-basic-components-qrcode.md)、[TextClock](ts-basic-components-textclock.md)、[TextTimer](ts-basic-components-texttimer.md)、[StepperItem](ts-basic-components-stepperitem.md)、[MenuItem](ts-basic-components-menuitem.md)、[Toggle](ts-basic-components-toggle.md)、[Checkbox](ts-basic-components-checkbox.md)、[ListItem](ts-container-listitem.md)中有效果。  其中，除[ListItem](ts-container-listitem.md)与Alignment的效果保持一致以外，其他组件镜像切换均生效；其他设置LocalizedAlignment无效果的组件按其默认效果显示。  默认值：Alignment.Center、LocalizedAlignment.CENTER  **说明：**  Alignment类型不支持镜像能力；LocalizedAlignment类型支持镜像能力，选择LocalizedAlignment中的枚举值，根据direction或系统语言方向的改变实现镜像切换。其中direction的优先级高于系统语言方向，当设置direction且不为auto时，LocalizedAlignment的镜像按照direction进行布局；当设置direction为auto或未设置时，LocalizedAlignment的镜像按照系统语言方向进行布局。  align属性入参为undefined或null时按默认值处理，效果为居中显示。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## direction

支持设备PhonePC/2in1TabletTVWearable

direction(value: Direction): T

设置容器元素内主轴方向上的布局，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Direction](ts-appendix-enums.md#direction) | 是 | 设置容器元素内主轴方向上的布局。  属性配置为auto的时候，按照系统语言方向进行布局。  该属性在Column组件上不生效。  默认值：Direction.Auto  direction取undefined或null时按默认值处理。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## position

支持设备PhonePC/2in1TabletTVWearable

position(value: Position | Edges | LocalizedEdges): T

绝对定位，确定子组件相对父组件内容区的位置。父组件内容区的大小为父组件大小减去border、padding、safeAreaPadding提供给子组件可布局的内容区域大小。position对位置的影响作用在组件的尺寸测量完成之后，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Position](ts-types.md#position) | [Edges12+](ts-types.md#edges12) | [LocalizedEdges12+](ts-types.md#localizededges12) | 是 | 绝对定位，确定子组件相对父组件内容区的位置。当父容器为Row/Column/Flex时，设置position的子组件不占位。  Position类型基于父组件内容区左上角确定位置；Edges类型基于父组件内容区四边确定位置，top/left/right/bottom分别为组件各边距离父组件内容区相应边的边距，通过边距来确定组件相对于父组件内容区的位置；LocalizedEdges类型基于父组件内容区四边确定位置，支持镜像模式。  适用于置顶显示、悬浮按钮等组件在父容器中位置固定的场景。  不支持在宽高为零的布局容器上设置。  当父容器为[RelativeContainer](ts-container-relativecontainer.md)，且子组件设置了alignRules属性时，子组件的position属性不生效。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## markAnchor

支持设备PhonePC/2in1TabletTVWearable

markAnchor(value: Position | LocalizedPosition): T

设置元素在位置定位时的锚点，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Position](ts-types.md#position) | [LocalizedPosition12+](ts-types.md#localizedposition12) | 是 | 设置元素在位置定位时的锚点，从position或offset的位置上，进一步偏移。  设置.position({x: value1, y: value2}).markAnchor({x: value3, y: value4})，效果等于设置.position({x: value1 - value3, y: value2 - value4})，offset同理。  单独使用markAnchor，设置.markAnchor({x: value1, y: value2})，效果等于设置.offset({x: -value1, y: -value2})。  API version 9及以前，默认值为：  {  x: 0,  y: 0  }  API version 10：无默认值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## offset

支持设备PhonePC/2in1TabletTVWearable

offset(value: Position | Edges | LocalizedEdges): T

相对偏移，组件相对原本的布局位置进行偏移。和position一起使用时，position生效，offset不生效，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Position](ts-types.md#position) | [Edges12+](ts-types.md#edges12) | [LocalizedEdges12+](ts-types.md#localizededges12) | 是 | 相对偏移，组件相对原本的布局位置进行偏移。offset属性不影响父容器布局，仅在绘制时调整位置。  Position类型基于组件自身左上角偏移，Edges类型基于组件自身四边偏移。 offset属性设置 {x: x, y: y} 与设置 {left: x, top: y} 以及 {right: -x, bottom: -y} 效果相同, 类型LocalizedEdges支持镜像模式：LTR模式下start 等同于x，RTL模式下等同于-x  API version 9及以前，默认值为：  {  x: 0,  y: 0  }  默认单位：vp  API version 10：无默认值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## alignRules9+

支持设备PhonePC/2in1TabletTVWearable

alignRules(value: AlignRuleOption): T

指定设置在相对容器中子组件的对齐规则，仅当父容器为[RelativeContainer](ts-container-relativecontainer.md)时生效，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [AlignRuleOption](ts-universal-attributes-location.md#alignruleoption9对象说明) | 是 | 指定设置在相对容器中子组件的对齐规则。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## alignRules12+

支持设备PhonePC/2in1TabletTVWearable

alignRules(alignRule: LocalizedAlignRuleOptions): T

指定设置在相对容器中子组件的对齐规则，仅当父容器为[RelativeContainer](ts-container-relativecontainer.md)时生效。该方法水平方向上以start和end分别替代原方法的left和right，以便在RTL模式下能镜像显示，建议使用该方法指定设置在相对容器中子组件的对齐规则，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| alignRule | [LocalizedAlignRuleOptions](ts-universal-attributes-location.md#localizedalignruleoptions12对象说明) | 是 | 指定设置在相对容器中子组件的对齐规则。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## layoutGravity20+

支持设备PhonePC/2in1TabletTVWearable

layoutGravity(alignment: LocalizedAlignment): T

单独设置Stack容器中子组件的对齐规则，仅当父容器为Stack时生效。与align属性同时使用时，layoutGravity优先级更高，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**卡片能力：** 从API version 20开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| alignment | [LocalizedAlignment](ts-appendix-enums.md#localizedalignment20) | 是 | 指定设置在Stack容器中子组件的对齐规则。  默认值：LocalizedAlignment.CENTER 。说明：当传入异常值时，按默认值处理。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## AlignRuleOption9+对象说明

支持设备PhonePC/2in1TabletTVWearable

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| left | { anchor: string, align: [HorizontalAlign](ts-appendix-enums.md#horizontalalign) } | 否 | 是 | 设置左对齐参数。  - anchor：设置作为锚点的组件的id值。  - align：设置相对于锚点组件的对齐方式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| right | { anchor: string, align: [HorizontalAlign](ts-appendix-enums.md#horizontalalign) } | 否 | 是 | 设置右对齐参数。  - anchor：设置作为锚点的组件的id值。  - align：设置相对于锚点组件的对齐方式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| middle | { anchor: string, align: [HorizontalAlign](ts-appendix-enums.md#horizontalalign) } | 否 | 是 | 设置横向居中对齐方式的参数。  - anchor：设置作为锚点的组件的id值。  - align：设置相对于锚点组件的对齐方式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| top | { anchor: string, align: [VerticalAlign](ts-appendix-enums.md#verticalalign) } | 否 | 是 | 设置顶部对齐的参数。  - anchor：设置作为锚点的组件的id值。  - align：设置相对于锚点组件的对齐方式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| bottom | { anchor: string, align: [VerticalAlign](ts-appendix-enums.md#verticalalign) } | 否 | 是 | 设置底部对齐的参数。  - anchor：设置作为锚点的组件的id值。  - align：设置相对于锚点组件的对齐方式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| center | { anchor: string, align: [VerticalAlign](ts-appendix-enums.md#verticalalign) } | 否 | 是 | 设置纵向居中对齐方式的参数。  - anchor：设置作为锚点的组件的id值。  - align：设置相对于锚点组件的对齐方式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| bias11+ | [Bias](ts-types.md#bias对象说明) | 否 | 是 | 设置组件在锚点约束下的偏移参数，其值为到左/上侧锚点的距离与锚点间总距离的比值。  **卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## LocalizedAlignRuleOptions12+对象说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| start | [LocalizedHorizontalAlignParam](ts-universal-attributes-location.md#localizedhorizontalalignparam12对象说明) | 否 | 是 | 设置横向对齐方式的参数，LTR模式时为左对齐，RTL模式时为右对齐。 |
| end | [LocalizedHorizontalAlignParam](ts-universal-attributes-location.md#localizedhorizontalalignparam12对象说明) | 否 | 是 | 设置横向对齐方式的参数，LTR模式时为右对齐，RTL模式时为左对齐。 |
| middle | [LocalizedHorizontalAlignParam](ts-universal-attributes-location.md#localizedhorizontalalignparam12对象说明) | 否 | 是 | 设置横向居中对齐方式的参数。 |
| top | [LocalizedVerticalAlignParam](ts-universal-attributes-location.md#localizedverticalalignparam12对象说明) | 否 | 是 | 设置纵向顶部对齐的参数。 |
| bottom | [LocalizedVerticalAlignParam](ts-universal-attributes-location.md#localizedverticalalignparam12对象说明) | 否 | 是 | 设置纵向底部对齐的参数。 |
| center | [LocalizedVerticalAlignParam](ts-universal-attributes-location.md#localizedverticalalignparam12对象说明) | 否 | 是 | 设置纵向居中对齐方式的参数。 |
| bias | [Bias](ts-types.md#bias对象说明) | 否 | 是 | 设置组件在锚点约束下的偏移参数，其值为到左/上侧锚点的距离与锚点间总距离的比值。 |

## LocalizedHorizontalAlignParam12+对象说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| anchor | string | 否 | 否 | 设置作为锚点的组件的id值。 |
| align | [HorizontalAlign](ts-appendix-enums.md#horizontalalign) | 否 | 否 | 设置相对于锚点组件的横向对齐方式。 |

## LocalizedVerticalAlignParam12+对象说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| anchor | string | 否 | 否 | 设置作为锚点的组件的id值。 |
| align | [VerticalAlign](ts-appendix-enums.md#verticalalign) | 否 | 否 | 设置相对于锚点组件的纵向对齐方式。 |

## chainMode12+

支持设备PhonePC/2in1TabletTVWearable

chainMode(direction: Axis, style: ChainStyle): T

指定以该组件为链头所构成的链的参数，仅当父容器为[RelativeContainer](ts-container-relativecontainer.md)时生效。链头指满足成链规则时链的第一个组件（水平方向从左边起始，镜像语言下从右边起始；竖直方向从上边起始）。

详细用法请参考[RelativeContainer示例7（设置链）](ts-container-relativecontainer.md#示例7设置链)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| direction | [Axis](ts-appendix-enums.md#axis) | 是 | 链的方向。 |
| style | [ChainStyle](ts-universal-attributes-location.md#chainstyle12) | 是 | 链的样式。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## ChainStyle12+

支持设备PhonePC/2in1TabletTVWearable

定义链的风格，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 说明 |
| --- | --- |
| SPREAD | 组件在约束锚点间均匀分布。详细用法请参考[RelativeContainer示例7（设置链）](ts-container-relativecontainer.md#示例7设置链)。 |
| SPREAD_INSIDE | 除首尾2个子组件的其他组件在约束锚点间均匀分布。详细用法请参考[RelativeContainer示例7（设置链）](ts-container-relativecontainer.md#示例7设置链)。 |
| PACKED | 链内子组件无间隙。详细用法请参考[RelativeContainer示例7（设置链）](ts-container-relativecontainer.md#示例7设置链)。 |

说明

使用链时，RelativeContainer会为链中的相互依赖的组件定义一个大小计算顺序，大小计算完成后再确定使用ChainStyle的位置。因此使用SPREAD或PACKED风格时，只以链头组件为锚点进行布局的非链组件A和链中其他节点有相同布局优先级，当组件A的id的字典排序靠前时，此时组件A的alignRules先于链的ChainStyle生效。

## chainWeight14+

支持设备PhonePC/2in1TabletTVWearable

chainWeight(chainWeight: ChainWeightOptions): T

对形成链的组件进行重新布局。仅当父容器为[RelativeContainer](ts-container-relativecontainer.md)时生效。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| chainWeight | [ChainWeightOptions](ts-types.md#chainweightoptions14对象说明) | 是 | 设置了chainWeight属性的组件与同一条链上的兄弟组件在水平或竖直方向的尺寸会按照设置的权重进行分配，分配时会忽略组件本身尺寸设置，按分配的权重自适应占满剩余空间。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（对齐方式和主轴方向上的布局）

设置内容在元素内的对齐方式和子元素在父容器主轴方向上的布局。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct PositionExample1 {
5. build() {
6. Column() {
7. Column({ space: 10 }) {
8. // 元素内容<元素宽高，设置内容在与元素内的对齐方式
9. Text('align').fontSize(9).fontColor(0xCCCCCC).width('90%')
10. Stack() {
11. Text('First show in bottom end').height('65%').backgroundColor(0xD2B48C)
12. Text('Second show in bottom end').backgroundColor(0xF5DEB3).opacity(0.9)
13. }.width('90%').height(50).margin({ top: 5 }).backgroundColor(0xFFE4C4)
14. .align(Alignment.BottomEnd)
15. Stack() {
16. Text('top start')
17. }.width('90%').height(50).margin({ top: 5 }).backgroundColor(0xFFE4C4)
18. .align(Alignment.TopStart)

20. // 父容器设置direction为Direction.Ltr，子元素从左到右排列
21. Text('direction').fontSize(9).fontColor(0xCCCCCC).width('90%')
22. Row() {
23. Text('1').height(50).width('25%').fontSize(16).backgroundColor(0xF5DEB3)
24. Text('2').height(50).width('25%').fontSize(16).backgroundColor(0xD2B48C)
25. Text('3').height(50).width('25%').fontSize(16).backgroundColor(0xF5DEB3)
26. Text('4').height(50).width('25%').fontSize(16).backgroundColor(0xD2B48C)
27. }
28. .width('90%')
29. .direction(Direction.Ltr)
30. // 父容器设置direction为Direction.Rtl，子元素从右到左排列
31. Row() {
32. Text('1').height(50).width('25%').fontSize(16).backgroundColor(0xF5DEB3).textAlign(TextAlign.End)
33. Text('2').height(50).width('25%').fontSize(16).backgroundColor(0xD2B48C).textAlign(TextAlign.End)
34. Text('3').height(50).width('25%').fontSize(16).backgroundColor(0xF5DEB3).textAlign(TextAlign.End)
35. Text('4').height(50).width('25%').fontSize(16).backgroundColor(0xD2B48C).textAlign(TextAlign.End)
36. }
37. .width('90%')
38. .direction(Direction.Rtl)
39. }
40. }
41. .width('100%').margin({ top: 5 })
42. }
43. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163814.26037121628394316902694794742273:50001231000000:2800:FCA7E790BB773A0CAC39FF5C8F37D38099A3D7D14EA4A1321C588ADF3A4CECD0.png)

### 示例2（位置偏移）

基于父组件、相对定位、锚点作出位置偏移。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct PositionExample2 {
5. build() {
6. Column({ space: 20 }) {
7. // 设置子组件左上角相对于父组件左上角的偏移位置
8. Text('position').fontSize(12).fontColor(0xCCCCCC).width('90%')
9. Row() {
10. Text('1').size({ width: '30%', height: '50' }).backgroundColor(0xdeb887).border({ width: 1 }).fontSize(16)
11. .textAlign(TextAlign.Center)
12. Text('2 position(30, 10)')
13. .size({ width: '60%', height: '30' })
14. .backgroundColor(0xbbb2cb)
15. .border({ width: 1 })
16. .fontSize(16)
17. .align(Alignment.Start)
18. .position({ x: 30, y: 10 })
19. Text('3').size({ width: '45%', height: '50' }).backgroundColor(0xdeb887).border({ width: 1 }).fontSize(16)
20. .textAlign(TextAlign.Center)
21. Text('4 position(50%, 70%)')
22. .size({ width: '50%', height: '50' })
23. .backgroundColor(0xbbb2cb)
24. .border({ width: 1 })
25. .fontSize(16)
26. .position({ x: '50%', y: '70%' })
27. }.width('90%').height(100).border({ width: 1, style: BorderStyle.Dashed })

29. // 相对于起点偏移，其中x为最终定位点距离起点水平方向间距，x>0往左，反之向右。
30. // y为最终定位点距离起点垂直方向间距，y>0向上，反之向下
31. Text('markAnchor').fontSize(12).fontColor(0xCCCCCC).width('90%')
32. Stack({ alignContent: Alignment.TopStart }) {
33. Row()
34. .size({ width: '100', height: '100' })
35. .backgroundColor(0xdeb887)
36. Text('text')
37. .fontSize('30px')
38. .textAlign(TextAlign.Center)
39. .size({ width: 25, height: 25 })
40. .backgroundColor(Color.Green)
41. .markAnchor({ x: 25, y: 25 })
42. Text('text')
43. .fontSize('30px')
44. .textAlign(TextAlign.Center)
45. .size({ width: 25, height: 25 })
46. .backgroundColor(Color.Green)
47. .markAnchor({ x: -100, y: -25 })
48. Text('text')
49. .fontSize('30px')
50. .textAlign(TextAlign.Center)
51. .size({ width: 25, height: 25 })
52. .backgroundColor(Color.Green)
53. .markAnchor({ x: 25, y: -25 })
54. }.margin({ top: 25 }).border({ width: 1, style: BorderStyle.Dashed })

56. // 相对定位，x>0向右偏移，反之向左，y>0向下偏移，反之向上
57. Text('offset').fontSize(12).fontColor(0xCCCCCC).width('90%')
58. Row() {
59. Text('1').size({ width: '15%', height: '50' }).backgroundColor(0xdeb887).border({ width: 1 }).fontSize(16)
60. .textAlign(TextAlign.Center)
61. Text('2  offset(15, 30)')
62. .size({ width: 120, height: '50' })
63. .backgroundColor(0xbbb2cb)
64. .border({ width: 1 })
65. .fontSize(16)
66. .align(Alignment.Start)
67. .offset({ x: 15, y: 30 })
68. Text('3').size({ width: '15%', height: '50' }).backgroundColor(0xdeb887).border({ width: 1 }).fontSize(16)
69. .textAlign(TextAlign.Center)
70. Text('4 offset(-5%, 20%)')
71. .size({ width: 100, height: '50' })
72. .backgroundColor(0xbbb2cb)
73. .border({ width: 1 })
74. .fontSize(16)
75. .offset({ x: '-5%', y: '20%' })
76. }.width('90%').height(100).border({ width: 1, style: BorderStyle.Dashed })
77. }
78. .width('100%').margin({ top: 25 })
79. }
80. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163814.48314477020675293716594106845552:50001231000000:2800:9794ADC27DD50761C0597C2E6058D5E8641FC248392747E6FA96A8A53CF597F1.png)

### 示例3（绝对定位和相对偏移）

使用position设置绝对定位，确定子组件相对父组件的位置。使用offset设置相对偏移，组件相对原本的布局位置进行偏移。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Example3 {
5. build() {
6. Column({ space: 20 }){
7. Text('position use Edges').fontSize(12).fontColor(0xCCCCCC).width('90%')
8. Row() {
9. Text('bottom:0, right:0').size({ width: '30%', height: '50' }).backgroundColor(0xdeb887).border({ width: 1 }).fontSize(16)
10. .textAlign(TextAlign.Center).position({bottom: 0, right: 0})
11. Text('top:0, left:0').size({ width: '30%', height: '50' }).backgroundColor(0xdeb887).border({ width: 1 }).fontSize(16)
12. .textAlign(TextAlign.Center).position({top: 0, left: 0})
13. Text('top:10%, left:50%').size({ width: '50%', height: '30' }).backgroundColor(0xbbb2cb).border({ width: 1 }).fontSize(16)
14. .textAlign(TextAlign.Center).position({ top: '10%', left: '50%' })
15. Text('bottom:0, left:30').size({ width: '50%', height: '30' }).backgroundColor(0xbbb2cb).border({ width: 1 }).fontSize(16)
16. .textAlign(TextAlign.Center).position({ bottom: 0, left: 30 })
17. }.width('90%').height(100).border({ width: 1, style: BorderStyle.Dashed })

20. Text('offset use Edges').fontSize(12).fontColor(0xCCCCCC).width('90%')
21. Row() {
22. Text('1').size({ width: '25%', height: 50 }).backgroundColor(0xdeb887).border({ width: 1 }).fontSize(16)
23. .textAlign(TextAlign.Center)
24. Text('2 top:30, left:0').size({ width: '25%', height: 50 }).backgroundColor(0xbbb2cb).border({ width: 1 }).fontSize(16)
25. .textAlign(TextAlign.Center).offset({top: 30, left: 0})
26. Text('3').size({ width: '25%', height: 50 }).backgroundColor(0xdeb887).border({ width: 1 }).fontSize(16)
27. .textAlign(TextAlign.Center)
28. Text('4 bottom:10, right:30').size({ width: '25%', height: 50 }).backgroundColor(0xbbb2cb).border({ width: 1 }).fontSize(12)
29. .textAlign(TextAlign.Center).offset({bottom: 10, right: 30})
30. }.width('90%').height(150).border({ width: 1, style: BorderStyle.Dashed })
31. }.width('100%').margin({ top: 25 })
32. }
33. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163814.31659017400189347071731662416793:50001231000000:2800:87EC463A83F4E87DD5D9205EBD302DB76E1F5DB1E97347CB313292164FCDA15E.jpeg)

### 示例4（镜像效果）

通用布局属性支持镜像能力。从上到下依次通过position，offset，markAnchor实现镜像效果。浅蓝色赋值为原本效果，深蓝色赋值为镜像效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { LengthMetrics } from '@kit.ArkUI';
3. @Entry
4. @Component
5. struct Example4 {
6. private scroller: Scroller = new Scroller()

8. build() {
9. Column() {
10. Stack({ alignContent: Alignment.End }) {
11. Scroll(this.scroller) {
12. Flex({ direction: FlexDirection.Column }) {
13. RelativeContainer() {
14. Row() {
15. }
16. .position({ start: LengthMetrics.px(200), top: LengthMetrics.px(100) })
17. .width("30%")
18. .height("20%")
19. .backgroundColor('rgb(0, 74, 175)')
20. .padding(50)
21. .margin(50)
22. Row() {
23. }
24. .position({ left:'200px', top: '100px' })
25. .width("30%")
26. .height("20%")
27. .backgroundColor('rgb(39, 135, 217)')
28. .padding(50)
29. .margin(50)
30. Row() {
31. }
32. .offset({ start: LengthMetrics.vp(100), top: LengthMetrics.vp(200)  })
33. .width("30%")
34. .height("20%")
35. .backgroundColor('rgb(0, 74, 175)')
36. .padding(50)
37. .margin(50)
38. Row() {
39. }
40. .offset({ left: 100, top: 200  })
41. .width("30%")
42. .height("20%")
43. .backgroundColor('rgb(39, 135, 217)')
44. .padding(50)
45. .margin(50)
46. Row() {
47. }
48. .markAnchor({ start: LengthMetrics.fp(100), top: LengthMetrics.fp(-350) })
49. .width("30%")
50. .height("20%")
51. .backgroundColor('rgb(0, 74, 175)')
52. .padding(50)
53. .margin(50)
54. Row() {
55. }
56. .markAnchor({ x: '100fp', y: '-350fp' })
57. .width("30%")
58. .height("20%")
59. .backgroundColor('rgb(39, 135, 217)')
60. .padding(50)
61. .margin(50)
62. }
63. .backgroundColor(Color.White)
64. .padding(50)
65. .margin(50)
66. }
67. }
68. .width('100%')
69. .scrollBar(BarState.Off)
70. .scrollable(ScrollDirection.Vertical)

72. ScrollBar({ scroller: this.scroller, direction: ScrollBarDirection.Vertical, state: BarState.Auto }) {
73. Text()
74. .width(20)
75. .height(100)
76. .borderRadius(10)
77. .backgroundColor('#C0C0C0')
78. }.width(20).backgroundColor('#ededed')
79. }
80. }.height('90%')
81. }
82. }
```

镜像前：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163814.40511646199059672261070370835951:50001231000000:2800:E2A4F1B393F17C899DE01695667EE08F9A93299002EFA66AF6AD6A06ED255AA8.png)

镜像后：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163814.56945643080098934519207627972691:50001231000000:2800:96C0005F3E757145442BD846913290D7F8BA20F28D2F1910105FB46D345FDC42.png)

### 示例5（align属性适配镜像特性）

设置内容在元素内的对齐方式和子元素在父容器主轴方向上的布局。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct buttonTestDemo {
5. @State isLocalizedAlignment: LocalizedAlignment[] =
6. [LocalizedAlignment.TOP_START, LocalizedAlignment.TOP, LocalizedAlignment.TOP_END, LocalizedAlignment.START,
7. LocalizedAlignment.CENTER, LocalizedAlignment.END, LocalizedAlignment.BOTTOM_START, LocalizedAlignment.BOTTOM,
8. LocalizedAlignment.BOTTOM_END]
9. @State isLocalizedAlignmentIndex: number = 4
10. @State isDirection: Direction[] = [Direction.Ltr, Direction.Rtl, Direction.Auto]
11. @State isDirectionIndex: number = 0

13. build() {
14. Row() {
15. Column() {

17. Row({ space: 5 }) {
18. Button('START')
19. .onClick(() => {
20. this.isLocalizedAlignmentIndex = 3
21. })
22. Button('CENTER')
23. .onClick(() => {
24. this.isLocalizedAlignmentIndex = 4
25. })
26. Button('END')
27. .onClick(() => {
28. this.isLocalizedAlignmentIndex = 5
29. })
30. }.margin(20)

32. Row({ space: 5 }) {
33. Button('Ltr')
34. .onClick(() => {
35. this.isDirectionIndex = 0
36. })
37. Button('Rtl')
38. .onClick(() => {
39. this.isDirectionIndex = 1
40. })
41. Button('Auto')
42. .onClick(() => {
43. this.isDirectionIndex = 2
44. })
45. }.margin(20)

47. Row() {
48. Button('OK', { type: ButtonType.Capsule, stateEffect: true })
49. .backgroundColor(0x317aff)
50. .width(200)
51. .height(100)
52. .direction(this.isDirection[this.isDirectionIndex])
53. .align(this.isLocalizedAlignment[this.isLocalizedAlignmentIndex])
54. }.margin(20)
55. }
56. .width('100%')
57. }
58. .height('100%')
59. }
60. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163814.77567100498446976042489928561677:50001231000000:2800:C4853F70FAFE06B692B91C1B705CE0ACFFF7329ACEF2E84703E74E6EB5A50489.gif)

### 示例6（layoutGravity属性单独设置Stack容器中子组件的对齐规则）

更改Stack中Text的位置。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index5 {
5. private layoutGravityArr: LocalizedAlignment[] = [
6. LocalizedAlignment.TOP_START, LocalizedAlignment.TOP, LocalizedAlignment.TOP_END,
7. LocalizedAlignment.START, LocalizedAlignment.CENTER, LocalizedAlignment.END,
8. LocalizedAlignment.BOTTOM_START, LocalizedAlignment.BOTTOM, LocalizedAlignment.BOTTOM_END];
9. @State layoutGravityIndex: number = 0;
10. private directionArr: Direction[] = [Direction.Ltr, Direction.Rtl, Direction.Auto];
11. @State directionIndex: number = 0;

13. build() {
14. Row() {
15. Column() {
16. Stack({
17. alignContent: Alignment.TopStart
18. }) {
19. Text('StackChildAlign_TopStart').fontSize(15)
20. Text('Child Text')
21. .width(150)
22. .height(150)
23. .backgroundColor(Color.Yellow)
24. .fontSize(15)
25. .layoutGravity(this.layoutGravityArr[this.layoutGravityIndex])
26. }
27. .width('100%')
28. .height(400)
29. .backgroundColor(Color.Grey)
30. .margin({ top: 10, bottom: 10 })
31. .direction(this.directionArr[this.directionIndex])

33. Button("LayoutGravity: " + this.layoutGravityArr[this.layoutGravityIndex])
34. .width(300)
35. .fontSize(16)
36. .onClick(() => {
37. this.layoutGravityIndex = ++this.layoutGravityIndex % this.layoutGravityArr.length;
38. })
39. .margin({ bottom: 10 })

41. Button("Direction: " + this.directionArr[this.directionIndex])
42. .width(150)
43. .fontSize(16)
44. .onClick(() => {
45. this.directionIndex = ++this.directionIndex % this.directionArr.length;
46. })
47. .margin({ bottom: 10 })
48. }
49. .width('100%')
50. }
51. .height('100%')
52. }
53. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163814.06215828461997201421765670940293:50001231000000:2800:5AC8869BB052A9D6EA235C1060B4B3976AEED78548DBC9F6B3633CC132A84FA9.gif)
