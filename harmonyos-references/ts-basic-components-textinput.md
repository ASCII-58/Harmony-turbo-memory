---
title: TextInput-文本与输入-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput
generated: '2025-10-18 05:51:16'
---

单行文本输入框组件。

说明

该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

该组件仅支持单文本样式，若需实现富文本样式，建议使用[RichEditor](ts-basic-components-richeditor.md)组件。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 接口

支持设备PhonePC/2in1TabletTVWearable

TextInput(value?: TextInputOptions)

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TextInputOptions](ts-basic-components-textinput.md#textinputoptions对象说明) | 否 | TextInput组件参数。 |

## TextInputOptions对象说明

支持设备PhonePC/2in1TabletTVWearable

TextInput初始化参数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| placeholder | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 设置无输入时的提示文本。 |
| text | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 设置输入框当前的文本内容。  建议通过onChange事件将状态变量与文本实时绑定，  避免组件刷新时TextInput中的文本内容异常。  从API version 10开始，该参数支持[$$](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-two-way-sync)双向绑定变量。  从API version 18开始，该参数支持[!!](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-binding#系统组件参数双向绑定)双向绑定变量。 |
| controller8+ | [TextInputController](ts-basic-components-textinput.md#textinputcontroller8) | 否 | 是 | 设置TextInput控制器。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](ts-component-general-attributes.md)，还支持以下属性：

说明

默认情况下，通用属性[padding](ts-universal-attributes-size.md#padding)的默认值为：

{

top: '8vp',

right: '16vp',

bottom: '8vp',

left: '16vp'

}

输入框开启下划线模式时，通用属性padding的默认值为：

{

top: '12vp',

right: '0vp',

bottom: '12vp',

left: '0vp'

}

当输入框设置padding为0时，可设置[borderRadius](ts-universal-attributes-border.md#borderradius)为0避免光标被截断。当光标在文本框边缘显示异常时，请检查是否是padding、borderRadius属性影响造成。

从API version 10开始，单行输入框可设置.width('auto')使组件宽度自适应文本宽度，自适应时组件宽度受constraintSize属性以及父容器传递的最大最小宽度限制，其余使用方式参考[尺寸设置](ts-universal-attributes-size.md)。

### type

支持设备PhonePC/2in1TabletTVWearable

type(value: InputType)

设置输入框类型。

不同的InputType会拉起对应类型的键盘，同时限制输入。典型场景参考[TextInput限制输入](https://developer.huawei.com/consumer/cn/doc/architecture-guides/common-v1_26-ts_82-0000002273289716)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [InputType](ts-basic-components-textinput.md#inputtype枚举说明) | 是 | 输入框类型。  默认值：InputType.Normal |

说明

密码填充服务需要特定的输入框类型。如何使用密码填充服务参考[快速适配](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/passwordvault-quick-adaptation)。

### placeholderColor

支持设备PhonePC/2in1TabletTVWearable

placeholderColor(value: ResourceColor)

设置placeholder文本颜色。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | 是 | placeholder文本颜色。  默认值：跟随主题。  Wearable设备上默认值为：'#99ffffff' |

### placeholderFont

支持设备PhonePC/2in1TabletTVWearable

placeholderFont(value?: Font)

设置placeholder文本样式，包括字体大小、字体粗细、字体族、字体风格。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Font](ts-types.md#font) | 否 | placeholder文本样式。  Wearable设备上默认值为：18fp |

说明

推荐使用[loadFontSync](js-apis-graphics-text.md#loadfontsync)注册自定义字体。

### enterKeyType

支持设备PhonePC/2in1TabletTVWearable

enterKeyType(value: EnterKeyType)

设置输入法回车键类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [EnterKeyType](ts-basic-components-textinput.md#enterkeytype枚举说明) | 是 | 输入法回车键类型。  默认值：EnterKeyType.Done |

### caretColor

支持设备PhonePC/2in1TabletTVWearable

caretColor(value: ResourceColor)

设置输入框光标颜色。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | 是 | 输入框光标颜色。  默认值：'#007DFF' |

说明

从API version 12开始，此接口支持设置文本手柄颜色，光标和文本手柄颜色保持一致。

### maxLength

支持设备PhonePC/2in1TabletTVWearable

maxLength(value: number)

设置文本的最大输入字符数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 文本的最大输入字符数。  默认值：Infinity，可以无限输入。  **说明：**  当不设置该属性或设置异常值时，取默认值，设置小数时，取整数部分。 |

### fontColor

支持设备PhonePC/2in1TabletTVWearable

fontColor(value: ResourceColor)

设置字体颜色。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | 是 | 字体颜色。  Wearable设备上默认值为：'#dbffffff' |

### fontSize

支持设备PhonePC/2in1TabletTVWearable

fontSize(value: Length)

设置字体大小。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Length](ts-types.md#length) | 是 | 字体大小。fontSize为number类型时，使用fp单位。字体默认大小16fp。不支持设置百分比字符串。  Wearable设备上默认值为：18fp |

### fontStyle

支持设备PhonePC/2in1TabletTVWearable

fontStyle(value: FontStyle)

设置字体样式。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [FontStyle](ts-appendix-enums.md#fontstyle) | 是 | 字体样式。  默认值：FontStyle.Normal |

### fontWeight

支持设备PhonePC/2in1TabletTVWearable

fontWeight(value: number | FontWeight | ResourceStr)

设置文本的字体粗细，设置过大可能会在不同字体下有截断。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | [FontWeight](ts-appendix-enums.md#fontweight) | [ResourceStr](ts-types.md#resourcestr) | 是 | 文本的字体粗细，number类型取值[100, 900]，取值间隔为100，默认为400，取值越大，字体越粗。string类型仅支持number类型取值的字符串形式，例如"400"，以及"bold"、"bolder"、"lighter"、"regular"、"medium"，分别对应FontWeight中相应的枚举值。  默认值：FontWeight.Normal  从API version 20开始，支持Resource类型。 |

### fontFamily

支持设备PhonePC/2in1TabletTVWearable

fontFamily(value: ResourceStr)

设置字体列表。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceStr](ts-types.md#resourcestr) | 是 | 字体列表。默认字体'HarmonyOS Sans'。  使用多个字体时，请用逗号','分隔，字体的优先级按顺序生效。例如：'Arial, HarmonyOS Sans'。  应用当前支持'HarmonyOS Sans'字体和自定义字体。  卡片当前仅支持'HarmonyOS Sans'字体。 |

说明

推荐使用[loadFontSync](js-apis-graphics-text.md#loadfontsync)注册自定义字体。

### inputFilter8+

支持设备PhonePC/2in1TabletTVWearable

inputFilter(value: ResourceStr, error?: Callback<string>)

通过正则表达式设置输入过滤器。匹配表达式的输入允许显示，不匹配的输入将被过滤。

单字符输入场景仅支持单字符匹配，多字符输入场景支持字符串匹配，例如粘贴。典型场景参考[TextInput限制输入](https://developer.huawei.com/consumer/cn/doc/architecture-guides/common-v1_26-ts_82-0000002273289716)。

从API version 11开始，设置inputFilter且输入的字符不为空字符，会导致[type](ts-basic-components-textinput.md#type)接口附带的文本过滤效果失效。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceStr](ts-types.md#resourcestr) | 是 | 正则表达式。 |
| error | Callback<string> | 否 | 正则匹配失败时，返回被过滤的内容。 |

### copyOption9+

支持设备PhonePC/2in1TabletTVWearable

copyOption(value: CopyOptions)

设置输入的文本是否可复制。设置CopyOptions.None时，只支持粘贴和全选。

设置CopyOptions.None时，不允许拖拽。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [CopyOptions](ts-appendix-enums.md#copyoptions9) | 是 | 输入的文本是否可复制。  默认值：CopyOptions.LocalDevice，支持设备内复制。 |

### showPasswordIcon9+

支持设备PhonePC/2in1TabletTVWearable

showPasswordIcon(value: boolean)

设置当密码输入模式时，输入框末尾的图标是否显示。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 密码输入模式时，输入框末尾的图标是否显示。  true表示显示，false表示不显示。  默认值：true |

### style9+

支持设备PhonePC/2in1TabletTVWearable

style(value: TextInputStyle | TextContentStyle)

设置输入框为默认风格或内联输入风格，内联输入风格只支持InputType.Normal类型。

输入框类型介绍请参考[type](ts-basic-components-textinput.md#type)接口。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TextInputStyle](ts-basic-components-textinput.md#textinputstyle9枚举说明) | [TextContentStyle](ts-appendix-enums.md#textcontentstyle10) | 是 | 输入框为默认风格或内联输入风格。  默认值：TextInputStyle.Default |

### textAlign9+

支持设备PhonePC/2in1TabletTVWearable

textAlign(value: TextAlign)

设置文本在输入框中的水平对齐方式。

支持TextAlign.Start、TextAlign.Center和TextAlign.End。TextAlign.JUSTIFY的对齐方式按照TextAlign.Start处理。

可通过[align](ts-universal-attributes-location.md#align)属性控制文本段落在垂直方向上的位置。此组件中不可使用align属性控制文本段落在水平方向上的位置。

- Alignment.TopStart、Alignment.Top、Alignment.TopEnd：内容顶部对齐。
- Alignment.Start、Alignment.Center、Alignment.End：内容垂直居中。
- Alignment.BottomStart、Alignment.Bottom、Alignment.BottomEnd：内容底部对齐。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TextAlign](ts-appendix-enums.md#textalign) | 是 | 文本在输入框中的水平对齐方式。  默认值：TextAlign.Start |

说明

textAlign只能调整文本整体的布局，不影响字符的显示顺序。若需要调整字符的显示顺序，请参考[镜像状态字符对齐](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-internationalization#镜像状态字符对齐)。

### selectedBackgroundColor10+

支持设备PhonePC/2in1TabletTVWearable

selectedBackgroundColor(value: ResourceColor)

设置文本选中底板颜色。如果未设置不透明度，默认为20%不透明度。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | 是 | 文本选中底板颜色。 |

### caretStyle10+

支持设备PhonePC/2in1TabletTVWearable

caretStyle(value: CaretStyle)

设置光标风格。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [CaretStyle](ts-text-common.md#caretstyle10) | 是 | 光标的风格。 |

说明

当同时设置caretColor属性和caretStyle属性中的color参数时，遵循后设置生效原则。

从API version 12开始，此接口支持设置文本手柄颜色，光标和文本手柄颜色保持一致。

### caretPosition10+

支持设备PhonePC/2in1TabletTVWearable

caretPosition(value: number)

设置光标位置。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 光标的位置。  第一个字符前的位置是0。 |

### showUnit10+

支持设备PhonePC/2in1TabletTVWearable

showUnit(value: CustomBuilder)

设置控件作为文本框单位。需搭配[showUnderline](ts-basic-components-textinput.md#showunderline10)使用，当showUnderline为true时生效。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 文本输入时，文本框的显示单位。 |

### showError10+

支持设备PhonePC/2in1TabletTVWearable

showError(value?: ResourceStr | undefined)

设置错误状态下提示的错误文本或者不显示错误状态。

当参数类型为ResourceStr并且输入内容不符合定义规范时，提示错误文本，当提示错误单行文本超长时，末尾以省略号显示。当参数类型为undefined时，不显示错误状态。请参考[示例2](ts-basic-components-textinput.md#示例2设置下划线)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceStr](ts-types.md#resourcestr) | undefined | 否 | 错误状态下提示的错误文本或者不显示错误状态。  默认不显示错误状态。  Wearable设备上字体大小为：13fp，对齐方式为：居中对齐  **说明：**  从API version 12开始，value支持Resource类型。 |

### showUnderline10+

支持设备PhonePC/2in1TabletTVWearable

showUnderline(value: boolean)

设置是否开启下划线。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否开启下划线。  true表示开启，false表示不开启。  默认值：false  下划线默认颜色为'#33182431'，默认粗细为1px，文本框尺寸48vp，下划线只支持InputType.Normal类型。 |

### passwordIcon10+

支持设备PhonePC/2in1TabletTVWearable

passwordIcon(value: PasswordIcon)

设置当密码输入模式时，输入框末尾的图标。

支持jpg、png、bmp、heic和webp类型的图片格式。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [PasswordIcon](ts-basic-components-textinput.md#passwordicon10对象说明) | 是 | 密码输入模式时，输入框末尾的图标。  默认为系统提供的密码图标。  该图标的固定尺寸为24vp，Wearable设备上默认值为28vp，若引用的图标过大或过小，均显示为固定尺寸。 |

### enableKeyboardOnFocus10+

支持设备PhonePC/2in1TabletTVWearable

enableKeyboardOnFocus(value: boolean)

设置TextInput通过点击以外的方式获焦时，是否主动拉起软键盘。

从API version 10开始，获焦默认绑定输入法。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 通过点击以外的方式获焦时，是否主动拉起软键盘。  true表示主动拉起软键盘，false表示不主动拉起。  默认值：true |

### selectionMenuHidden10+

支持设备PhonePC/2in1TabletTVWearable

selectionMenuHidden(value: boolean)

设置是否隐藏系统文本选择菜单。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否隐藏系统文本选择菜单。  设置为true时，单击输入框光标、长按输入框、双击输入框、三击输入框或者右键输入框，隐藏系统文本选择菜单。  设置为false时，显示系统文本选择菜单。  默认值：false |

### barState10+

支持设备PhonePC/2in1TabletTVWearable

barState(value: BarState)

设置内联输入风格编辑态时滚动条的显示模式。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BarState](ts-appendix-enums.md#barstate) | 是 | 内联输入风格编辑态时滚动条的显示模式。  默认值：BarState.Auto |

### maxLines10+

支持设备PhonePC/2in1TabletTVWearable

maxLines(value: number)

设置内联输入风格编辑态时文本可显示的最大行数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 内联输入风格编辑态时文本可显示的最大行数。  默认值：3  取值范围：(0, +∞) |

### customKeyboard10+

支持设备PhonePC/2in1TabletTVWearable

customKeyboard(value: CustomBuilder, options?: KeyboardOptions)

设置自定义键盘。

当设置自定义键盘时，输入框激活后不会打开系统输入法，而是加载指定的自定义组件。

自定义键盘的高度可以通过自定义组件根节点的height属性设置，宽度不可设置，使用系统默认值。

自定义键盘采用覆盖原始界面的方式呈现，当没有开启避让模式或者输入框不需要避让的场景不会对应用原始界面产生压缩或者上提。

自定义键盘无法获取焦点，但是会拦截手势事件。

默认在输入控件失去焦点时，关闭自定义键盘，开发者也可以通过[TextInputController](ts-basic-components-textinput.md#textinputcontroller8).[stopEditing](ts-basic-components-textinput.md#stopediting10)方法控制键盘关闭。

当设置自定义键盘时，可以通过绑定[onKeyPrelme](ts-universal-events-key.md#onkeypreime12)事件规避物理键盘的输入。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 自定义键盘。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| options12+ | [KeyboardOptions](ts-basic-components-richeditor.md#keyboardoptions12) | 否 | 设置自定义键盘是否支持避让功能。 |

### enableAutoFill11+

支持设备PhonePC/2in1TabletTVWearable

enableAutoFill(value: boolean)

设置是否启用自动填充。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否启用自动填充。  true表示启用，false表示不启用。  默认值：true |

### passwordRules11+

支持设备PhonePC/2in1TabletTVWearable

passwordRules(value: string)

定义生成密码的规则。在触发自动填充时，所设置的密码规则会透传给密码保险箱，用于新密码的生成。

具体使用指导请参考[为应用添加自动生成高强度密码的建议](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/passwordvault-custom-strong-password-rules)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | string | 是 | 定义生成密码的规则。 |

### cancelButton11+

支持设备PhonePC/2in1TabletTVWearable

cancelButton(options: CancelButtonOptions)

设置右侧清除按钮样式。不支持内联模式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [CancelButtonOptions](ts-basic-components-search.md#cancelbuttonoptions12对象说明) | 是 | 右侧清除按钮样式选项。  默认值：  {  style: CancelButtonStyle.INPUT  }  Wearable设备上默认值为：28vp |

### selectAll11+

支持设备PhonePC/2in1TabletTVWearable

selectAll(value: boolean)

设置当初始状态，是否全选文本。不支持内联模式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否全选文本。  true表示会全选文本，false表示不会全选文本。  默认值：false |

### showCounter11+

支持设备PhonePC/2in1TabletTVWearable

showCounter(value: boolean, options?: InputCounterOptions)

设置当通过InputCounterOptions输入的字符数超过阈值时显示计数器。

参数value为true时，才能设置options，文本框开启计数下标功能，需要配合[maxLength](ts-basic-components-textinput.md#maxlength)（设置最大字符限制）一起使用。字符计数器显示的效果是当前输入字符数/最大可输入字符数。

当输入字符数大于最大字符数乘百分比值时，显示字符计数器。如果用户设置计数器时不设置InputCounterOptions，那么当前输入字符数超过最大字符数时，边框和计数器下标将变为红色。用户同时设置参数value为true和[InputCounterOptions](ts-universal-attributes-text-style.md#inputcounteroptions11对象说明)，当thresholdPercentage数值在有效区间内，且输入字符数超过最大字符数时，边框和计数器下标将变为红色，框体抖动。highlightBorder设置为false，则不显示红色边框，计数器默认显示红色，框体抖动。

内联模式和密码模式下字符计数器不显示。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否显示计数器。  true表示显示计时器，false表示不显示。 |
| options | [InputCounterOptions](ts-universal-attributes-text-style.md#inputcounteroptions11对象说明) | 否 | 计数器的配置项。 |

### contentType12+

支持设备PhonePC/2in1TabletTVWearable

contentType(value: ContentType)

设置自动填充类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ContentType](ts-basic-components-textinput.md#contenttype12枚举说明) | 是 | 自动填充类型。 |

### underlineColor12+

支持设备PhonePC/2in1TabletTVWearable

underlineColor(value: ResourceColor|UnderlineColor|undefined)

设置下划线颜色。

开启输入框下划线[showUnderline](ts-basic-components-textinput.md#showunderline10)时，支持配置下划线颜色。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | [UnderlineColor](ts-basic-components-textinput.md#underlinecolor12对象说明) | undefined | 是 | 设置下划线颜色。  当设置下划线颜色模式时，修改下划线颜色。当只设定非特殊状态下的颜色，可以直接输入ResourceColor。设定值为undefined、null、无效值时，所有下划线恢复为默认值。  默认值：主题配置的下划线颜色。主题配置的默认下划线颜色为'#33182431'。 |

### lineHeight12+

支持设备PhonePC/2in1TabletTVWearable

lineHeight(value: number | string | Resource)

设置文本的行高。

设置值不大于0时，不限制文本行高，自适应字体大小，number类型时单位为fp。string类型支持number类型取值的字符串形式，可以附带单位，例如"10"、"10fp"。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | string | [Resource](ts-types.md#resource) | 是 | 文本的文本行高。 |

说明

特殊字符字体高度远超出同行的其他字符高度时，文本框出现截断、遮挡、内容相对位置发生变化等不符合预期的显示异常，需要开发者调整组件高度、行高等属性，修改对应的页面布局。

### decoration12+

支持设备PhonePC/2in1TabletTVWearable

decoration(value: TextDecorationOptions)

设置文本装饰线类型样式及其颜色。密码模式不生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TextDecorationOptions](ts-universal-attributes-text-style.md#textdecorationoptions12对象说明) | 是 | 文本装饰线对象。  默认值：{  type: TextDecorationType.None,  color: Color.Black,  style: TextDecorationStyle.SOLID  } |

说明

当文字的下边缘轮廓与装饰线位置相交时，会触发下划线避让规则，下划线将在这些字符处避让文字。常见“gjyqp”等英文字符。

当文本装饰线的颜色设置为Color.Transparent时，装饰线颜色设置为跟随每行第一个字的字体颜色。当文本装饰线的颜色设置为透明色16进制对应值“#00FFFFFF”时，装饰线颜色设置为透明色。

### letterSpacing12+

支持设备PhonePC/2in1TabletTVWearable

letterSpacing(value: number | string | Resource)

设置文本字符间距。设置该值为百分比时，按默认值显示。设置该值为0时，按默认值显示。string类型支持number类型取值的字符串形式，可以附带单位，例如"10"、"10fp"。

当取值为负值时，文字会发生压缩，负值过小时会将组件内容区大小压缩为0，导致无内容显示。

对每个字符生效，包括行尾字符。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | string | [Resource](ts-types.md#resource) | 是 | 文本字符间距。  单位：[fp](ts-pixel-units.md) |

### fontFeature12+

支持设备PhonePC/2in1TabletTVWearable

fontFeature(value: string)

设置文字特性效果，比如数字等宽的特性。

格式为：normal | <feature-tag-value>

<feature-tag-value>的格式为：<string> [ <integer> | on | off ]

<feature-tag-value>的个数可以有多个，中间用','隔开。

例如，使用等宽数字的输入格式为："ss01" on。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | string | 是 | 文字特性效果。 |

Font Feature当前支持的属性见 [fontFeature属性列表](ts-basic-components-text.md#fontfeature12)。

设置 Font Feature 属性，Font Feature 是 OpenType 字体的高级排版能力，如支持连字、数字等宽等特性，一般用在自定义字体中，其能力需要字体本身支持。

更多 Font Feature 能力介绍可参考 <https://www.w3.org/TR/css-fonts-3/#font-feature-settings-prop> 和 <https://sparanoid.com/lab/opentype-features/>

说明

type属性中InputType枚举为Password、NEW_PASSWORD和NUMBER_PASSWORD等密码模式时，暂时不支持fontFeature设置文本样式。

### wordBreak12+

支持设备PhonePC/2in1TabletTVWearable

wordBreak(value: WordBreak)

设置文本断行规则。该属性在组件设置内联模式时样式生效，但对placeholder文本无效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [WordBreak](ts-appendix-enums.md#wordbreak11) | 是 | 内联输入风格编辑态时断行规则。  默认值：WordBreak.BREAK_WORD |

说明

组件不支持clip属性设置，设置该属性任意枚举值对组件文本截断无影响。

### textOverflow12+

支持设备PhonePC/2in1TabletTVWearable

textOverflow(value: TextOverflow)

设置文本超长时的显示方式。仅在内联模式的编辑态、非编辑态下支持。

文本截断是按字进行。例如，英文以单词为最小单位进行截断，若需要以字母为单位进行截断，可将wordBreak属性设置为WordBreak.BREAK_ALL。

当overflow设置为TextOverflow.None时，效果与TextOverflow.Clip相同。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TextOverflow](ts-appendix-enums.md#textoverflow) | 是 | 文本超长时的显示方式。  内联模式非编辑态下默认值：TextOverflow.Ellipsis  内联模式编辑态下默认值：TextOverflow.Clip  内联模式介绍见[style](ts-basic-components-textinput.md#style9)。 |

说明

TextInput组件不支持设置TextOverflow.MARQUEE模式，当设置为TextOverflow.MARQUEE模式时，内联模式非编辑态下显示为TextOverflow.Ellipsis，内联模式编辑态下以及非内联模式下显示为TextOverflow.Clip。

未设置内联模式时，按照默认风格显示。若此时设置textOverflow，则不生效。

### textIndent12+

支持设备PhonePC/2in1TabletTVWearable

textIndent(value: Dimension)

设置首行文本缩进。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Dimension](ts-types.md#dimension10) | 是 | 首行文本缩进。  默认值：0 |

### minFontSize12+

支持设备PhonePC/2in1TabletTVWearable

minFontSize(value: number | string | Resource)

设置文本最小显示字号。string类型支持number类型取值的字符串形式，可以附带单位，例如"10"、"10fp"。

需配合[maxFontSize](ts-basic-components-textinput.md#maxfontsize12)以及[maxLines](ts-basic-components-textinput.md#maxlines10)(组件设置为内联输入风格且编辑态时使用)或布局大小限制使用，单独设置不生效。

自适应字号生效时，fontSize设置不生效。

minFontSize小于或等于0时，自适应字号不生效，此时按照[fontSize](ts-basic-components-textinput.md#fontsize)属性的值生效，未设置时按照其默认值生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | string | [Resource](ts-types.md#resource) | 是 | 文本最小显示字号。  单位：[fp](ts-pixel-units.md) |

### maxFontSize12+

支持设备PhonePC/2in1TabletTVWearable

maxFontSize(value: number | string | Resource)

设置文本最大显示字号。string类型支持number类型取值的字符串形式，可以附带单位，例如"10"、"10fp"。

需配合[minFontSize](ts-basic-components-textinput.md#minfontsize12)以及[maxLines](ts-basic-components-textinput.md#maxlines10)(组件设置为内联输入风格且编辑态时使用)或布局大小限制使用，单独设置不生效。

自适应字号生效时，fontSize设置不生效。

maxFontSize小于等于0或者maxFontSize小于minFontSize时，自适应字号不生效，此时按照[fontSize](ts-basic-components-textinput.md#fontsize)属性的值生效，未设置时按照其默认值生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | string | [Resource](ts-types.md#resource) | 是 | 文本最大显示字号。  单位：[fp](ts-pixel-units.md) |

### heightAdaptivePolicy12+

支持设备PhonePC/2in1TabletTVWearable

heightAdaptivePolicy(value: TextHeightAdaptivePolicy)

组件设置为内联输入风格时，设置文本自适应高度的方式。

当设置为TextHeightAdaptivePolicy.MAX_LINES_FIRST时，优先使用[maxLines](ts-basic-components-textinput.md#maxlines10)属性来调整文本高度。如果使用maxLines属性的布局大小超过了布局约束，则尝试在[minFontSize](ts-basic-components-textinput.md#minfontsize12)和[maxFontSize](ts-basic-components-textinput.md#maxfontsize12)的范围内缩小字体以显示更多文本。

当设置为TextHeightAdaptivePolicy.MIN_FONT_SIZE_FIRST时，优先使用minFontSize属性来调整文本高度。如果使用minFontSize属性可以将文本布局在一行中，则尝试在minFontSize和maxFontSize的范围内增大字体并使用最大可能的字体大小。

当设置为TextHeightAdaptivePolicy.LAYOUT_CONSTRAINT_FIRST时，与TextHeightAdaptivePolicy.MIN_FONT_SIZE_FIRST效果一样。

组件设置为非内联输入风格时，设置文本自适应高度(TextHeightAdaptivePolicy)的三种方式效果一样，即在minFontSize和maxFontSize的范围内缩小字体以显示更多文本。

说明

组件设置为内联输入风格，编辑态与非编辑态存在字体大小不一致情况。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TextHeightAdaptivePolicy](ts-appendix-enums.md#textheightadaptivepolicy10) | 是 | 文本自适应高度的方式。  默认值：TextHeightAdaptivePolicy.MAX_LINES_FIRST |

### showPassword12+

支持设备PhonePC/2in1TabletTVWearable

showPassword(visible: boolean)

设置密码的显隐状态。

当[输入框的类型](ts-basic-components-textinput.md#inputtype枚举说明)设置为Password、NEW_PASSWORD和NUMBER_PASSWORD模式时，密码保护功能才能生效。非密码输入模式则不会触发该功能。

密码模式时，由于输入框后端的状态和前端应用侧的状态管理变量会不一致，可能导致末尾图标的状态异常。建议在[onSecurityStateChange](ts-basic-components-textinput.md#onsecuritystatechange12)上增加状态同步。参考[示例1](ts-basic-components-textinput.md#示例1设置与获取光标位置)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| visible | boolean | 是 | 是否显示密码。  true表示会显示密码，false表示不会显示密码。  默认值：false |

### lineBreakStrategy12+

支持设备PhonePC/2in1TabletTVWearable

lineBreakStrategy(strategy: LineBreakStrategy)

设置折行规则。该属性在wordBreak不等于breakAll的时候生效，不支持连词符。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| strategy | [LineBreakStrategy](ts-appendix-enums.md#linebreakstrategy12) | 是 | 文本的折行规则。  默认值：LineBreakStrategy.GREEDY  **说明：**  仅设置内联模式时该属性生效。 |

### editMenuOptions12+

支持设备PhonePC/2in1TabletTVWearable

editMenuOptions(editMenu: EditMenuOptions)

设置自定义菜单扩展项，允许用户设置扩展项的文本内容、图标、回调方法。

调用[disableMenuItems](arkts-apis-uicontext-textmenucontroller.md#disablemenuitems20)或[disableSystemServiceMenuItems](arkts-apis-uicontext-textmenucontroller.md#disablesystemservicemenuitems20)接口屏蔽文本选择菜单内的系统服务菜单项时，editMenuOptions接口内回调方法[onCreateMenu](ts-text-common.md#oncreatemenu12)的入参列表中不包含被屏蔽的菜单选项。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| editMenu | [EditMenuOptions](ts-text-common.md#editmenuoptions) | 是 | 扩展菜单选项。 |

### enablePreviewText12+

支持设备PhonePC/2in1TabletTVWearable

enablePreviewText(enable: boolean)

设置是否开启输入预上屏。

预上屏内容定义为文字暂存态，目前不支持文字拦截功能。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 是否开启输入预上屏。  true表示开启输入预上屏，false表示不开启输入预上屏。  默认值：true |

说明

“预上屏”描述的是一种文字暂存状态。需要在输入法中开启预上屏功能，在输入文本过程中，未确认输入候选词时，文本框中显示标记文本。例如，通过拼音输入中文时，未确定候选词之前，在输入框中显示拼音字母，该状态称为文字预上屏。

### enableHapticFeedback13+

支持设备PhonePC/2in1TabletTVWearable

enableHapticFeedback(isEnabled: boolean)

设置是否开启触控反馈。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isEnabled | boolean | 是 | 是否开启触控反馈。  true表示开启触控反馈，false表示不开启触控反馈。  默认值：true |

说明

开启触控反馈时，需要在工程的module.json5中配置requestPermissions字段以开启振动权限，配置如下：

收起

自动换行

深色代码主题

复制

```json
1. "requestPermissions": [
2. {
3. "name": "ohos.permission.VIBRATE",
4. }
5. ]
```

### autoCapitalizationMode20+

支持设备PhonePC/2in1TabletTVWearable

autoCapitalizationMode(mode: AutoCapitalizationMode)

设置自动大小写模式的文本模式，只提供接口能力，具体实现以输入法应用为主。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mode | [AutoCapitalizationMode](ts-text-common.md#autocapitalizationmode20枚举说明) | 是 | 自动大小写模式，默认状态无效。 |

### keyboardAppearance15+

支持设备PhonePC/2in1TabletTVWearable

keyboardAppearance(appearance: Optional<KeyboardAppearance>)

设置输入框拉起的键盘样式。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| appearance | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[KeyboardAppearance](ts-text-common.md#keyboardappearance15枚举说明)> | 是 | 键盘样式。  默认值：KeyboardAppearance.NONE_IMMERSIVE |

### strokeWidth20+

支持设备PhonePC/2in1TabletTVWearable

strokeWidth(width: Optional<LengthMetrics>)

设置文本描边的宽度。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| width | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12)> | 是 | 文本描边的宽度。当LengthMetrics的单位为px时，  若设置值小于0，显示实心字；若大于0，显示空心字。  默认值为0，不做描边处理。 |

### strokeColor20+

支持设备PhonePC/2in1TabletTVWearable

strokeColor(color: Optional<ResourceColor>)

设置文本描边的颜色。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[ResourceColor](ts-types.md#resourcecolor)> | 是 | 描边颜色。默认值为字体颜色，设置异常值时取默认值。 |

### stopBackPress15+

支持设备PhonePC/2in1TabletTVWearable

stopBackPress(isStopped: Optional<boolean>)

设置是否阻止返回键传递。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isStopped | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<boolean> | 是 | 是否阻止返回键。  true表示阻止，false表示不阻止。  默认值：true。异常值取默认值。 |

### halfLeading18+

支持设备PhonePC/2in1TabletTVWearable

halfLeading(halfLeading: Optional<boolean>)

设置文本在行内垂直居中，将行间距平分至行的顶部与底部。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| halfLeading | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<boolean> | 是 | 设置文本是否垂直居中。  true表示将行间距平分至行的顶部与底部，false则不平分。  默认值：false |

### minFontScale18+

支持设备PhonePC/2in1TabletTVWearable

minFontScale(scale: Optional<number | Resource>)

设置文本最小的字体缩放倍数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scale | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<number | [Resource](ts-types.md#resource)> | 是 | 文本最小的字体缩放倍数，支持undefined类型。  取值范围：[0, 1]  **说明：**  设置的值小于0时，按值为0处理。设置的值大于1，按值为1处理。异常值默认不生效。  使用前需在工程中配置configuration.json文件和app.json5文件，具体详见[示例18设置最小字体范围与最大字体范围](ts-basic-components-textinput.md#示例18设置最小字体范围与最大字体范围)。 |

### maxFontScale18+

支持设备PhonePC/2in1TabletTVWearable

maxFontScale(scale: Optional<number | Resource>)

设置文本最大的字体缩放倍数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scale | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<number | [Resource](ts-types.md#resource)> | 是 | 文本最大的字体缩放倍数，支持undefined类型。  取值范围：[1, +∞)  **说明：**  设置的值小于1时，按值为1处理。异常值默认不生效。  当设置maxFontScale属性后，showError最多放大到2倍。  使用前需在工程中配置configuration.json文件和app.json5文件，具体详见[示例18设置最小字体范围与最大字体范围](ts-basic-components-textinput.md#示例18设置最小字体范围与最大字体范围)。 |

### cancelButton18+

支持设备PhonePC/2in1TabletTVWearable

cancelButton(symbolOptions: CancelButtonSymbolOptions)

设置右侧清除按钮样式。不支持内联模式。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| symbolOptions | [CancelButtonSymbolOptions](ts-basic-components-search.md#cancelbuttonsymboloptions12对象说明) | 是 | 右侧清除按钮样式。  默认值：  {  style: CancelButtonStyle.INPUT  } |

### ellipsisMode18+

支持设备PhonePC/2in1TabletTVWearable

ellipsisMode(mode: Optional<EllipsisMode>)

设置省略位置。ellipsisMode属性仅在内联模式下生效，需要配合overflow设置为TextOverflow.Ellipsis使用，单独设置ellipsisMode属性不生效。

非编辑态时正常生效，编辑态时EllipsisMode.START和EllipsisMode.CENTER仅在maxLines设置为1时生效，EllipsisMode.END正常生效。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| mode | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[EllipsisMode](ts-appendix-enums.md#ellipsismode11)> | 是 | 省略位置。  默认值：EllipsisMode.END |

### enableAutoFillAnimation20+

支持设备PhonePC/2in1TabletTVWearable

enableAutoFillAnimation(enabled: Optional<boolean>)

设置是否启用自动填充动效。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<boolean> | 是 | 是否启用自动填充动效。  true表示启用，false表示不启用。  默认值：true  **说明：**  启用之后，仅[输入模式](ts-basic-components-textinput.md#inputtype枚举说明)设置为Password、NEW_PASSWORD或NUMBER_PASSWORD的输入框在进行自动填充时动效可生效。 |

### enableAutoSpacing20+

支持设备PhonePC/2in1TabletTVWearable

enableAutoSpacing(enabled: Optional<boolean>)

设置是否开启中文与西文的自动间距。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<boolean> | 是 | 是否开启中文与西文的自动间距。  true为开启自动间距，false为不开启。  默认值：false |

## InputType枚举说明

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Normal | - | 基本输入模式，无特殊限制。  内联输入风格只支持InputType.Normal类型。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Password | - | 密码输入模式。  密码显示小眼睛图标，默认输入文字短暂显示后变成圆点，从API version 12开始，特定设备上输入文字直接显示为圆点。密码输入模式不支持下划线样式。在已启用密码保险箱的情况下，支持用户名、密码的自动保存和自动填充。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Email | - | 邮箱地址输入模式。  支持数字、字母、下划线、小数点、!、#、$、%、&、'、"、\*、+、-、/、=、?、^、`、{、|、}、~，以及@字符（只能存在一个@字符）。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Number | - | 纯数字输入模式。  不支持负数、小数。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| PhoneNumber9+ | - | 电话号码输入模式。  支持输入数字、空格、+ 、-、\*、#、(、)，长度不限。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| NUMBER_PASSWORD11+ | 8 | 纯数字密码输入模式。  密码显示小眼睛图标，默认输入文字短暂显示后变成圆点，从API version 12开始，特定设备上输入文字直接显示为圆点。密码输入模式不支持下划线样式。在已启用密码保险箱的情况下，支持用户名、密码的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| USER_NAME11+ | 10 | 用户名输入模式，无特殊限制。  在已启用密码保险箱的情况下，支持用户名、密码的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| NEW_PASSWORD11+ | 11 | 新密码输入模式，无特殊限制。  密码显示小眼睛图标，默认输入文字短暂显示后变成圆点，从API version 12开始，特定设备上输入文字直接显示为圆点。在已启用密码保险箱的情况下，支持自动生成新密码。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| NUMBER_DECIMAL11+ | 12 | 带小数点的数字输入模式。  支持数字，小数点（只能存在一个小数点）。不支持负数小数，负数小数的数字输入模式请使用inputFilter实现。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| URL12+ | 13 | 带URL的输入模式，无特殊限制。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ONE_TIME_CODE20+ | 14 | 验证码输入模式，无特殊限制。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## ContentType12+枚举说明

支持设备PhonePC/2in1TabletTVWearable

自动填充类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| USER_NAME | 0 | 【用户名】在已启用密码保险箱的情况下，支持用户名的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PASSWORD | 1 | 【密码】在已启用密码保险箱的情况下，支持密码的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| NEW_PASSWORD | 2 | 【新密码】在已启用密码保险箱的情况下，支持自动生成新密码。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| FULL_STREET_ADDRESS | 3 | 【详细地址】在已启用情景化自动填充的情况下，支持详细地址的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| HOUSE_NUMBER | 4 | 【门牌号】在已启用情景化自动填充的情况下，支持门牌号的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| DISTRICT_ADDRESS | 5 | 【区/县】在已启用情景化自动填充的情况下，支持区/县的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| CITY_ADDRESS | 6 | 【市】在已启用情景化自动填充的情况下，支持市的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PROVINCE_ADDRESS | 7 | 【省】在已启用情景化自动填充的情况下，支持省的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| COUNTRY_ADDRESS | 8 | 【国家】在已启用情景化自动填充的情况下，支持国家的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PERSON_FULL_NAME | 9 | 【姓名】在已启用情景化自动填充的情况下，支持姓名的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PERSON_LAST_NAME | 10 | 【姓氏】在已启用情景化自动填充的情况下，支持姓氏的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PERSON_FIRST_NAME | 11 | 【名字】在已启用情景化自动填充的情况下，支持名字的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PHONE_NUMBER | 12 | 【手机号码】在已启用情景化自动填充的情况下，支持手机号码的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PHONE_COUNTRY_CODE | 13 | 【国家代码】在已启用情景化自动填充的情况下，支持国家代码的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| FULL_PHONE_NUMBER | 14 | 【包含国家代码的手机号码】在已启用情景化自动填充的情况下，支持包含国家代码的手机号码的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| EMAIL_ADDRESS | 15 | 【邮箱地址】在已启用情景化自动填充的情况下，支持邮箱地址的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| BANK_CARD_NUMBER | 16 | 【银行卡号】在已启用情景化自动填充的情况下，支持银行卡号的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ID_CARD_NUMBER | 17 | 【身份证号】在已启用情景化自动填充的情况下，支持身份证号的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| NICKNAME | 23 | 【昵称】在已启用情景化自动填充的情况下，支持昵称的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| DETAIL_INFO_WITHOUT_STREET | 24 | 【无街道地址】在已启用情景化自动填充的情况下，支持无街道地址的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| FORMAT_ADDRESS | 25 | 【标准地址】在已启用情景化自动填充的情况下，支持标准地址的自动保存和自动填充。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PASSPORT_NUMBER18+ | 26 | 【护照号】在已启用情景化自动填充的情况下，支持护照号的自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| VALIDITY18+ | 27 | 【护照有效期】在已启用情景化自动填充的情况下，支持护照有效期的自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| ISSUE_AT18+ | 28 | 【护照签发地】在已启用情景化自动填充的情况下，支持护照签发地的自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| ORGANIZATION18+ | 29 | 【发票抬头名称】在已启用情景化自动填充的情况下，支持发票抬头名称的自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| TAX_ID18+ | 30 | 【税号】在已启用情景化自动填充的情况下，支持税号的自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| ADDRESS_CITY_AND_STATE18+ | 31 | 【所在地区】在已启用情景化自动填充的情况下，支持所在地区的自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| FLIGHT_NUMBER18+ | 32 | 【航班号】暂不支持自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| LICENSE_NUMBER18+ | 33 | 【驾驶证号】暂不支持自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| LICENSE_FILE_NUMBER18+ | 34 | 【驾驶证档案编号】暂不支持自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| LICENSE_PLATE18+ | 35 | 【车牌号】在已启用情景化自动填充的情况下，支持车牌号的自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| ENGINE_NUMBER18+ | 36 | 【行驶证发动机号】暂不支持自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| LICENSE_CHASSIS_NUMBER18+ | 37 | 【车牌识别号】暂不支持自动保存和自动填充。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |

## TextInputStyle9+枚举说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 说明 |
| --- | --- |
| Default | 默认风格，光标宽1.5vp，光标高度与文本选中底板高度和字体大小相关。 |
| Inline | 内联输入风格。文本选中底板高度与输入框高度相同。  内联输入是在有明显的编辑态/非编辑态的区分场景下使用，例如：文件列表视图中的重命名。  不支持showError属性。  内联模式下，不支持拖入文本。 |

## PasswordIcon10+对象说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| onIconSrc | string | [Resource](ts-types.md#resource) | 否 | 是 | 密码输入模式时，能够切换密码可见时显示的图标。  string格式可用于加载网络图片和本地图片。 |
| offIconSrc | string | [Resource](ts-types.md#resource) | 否 | 是 | 密码输入模式时，能够切换密码不可见时显示的图标。  string格式可用于加载网络图片和本地图片。 |

## EnterKeyType枚举说明

支持设备PhonePC/2in1TabletTVWearable

输入法回车键类型。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Go | 2 | 显示为开始样式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Search | 3 | 显示为搜索样式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Send | 4 | 显示为发送样式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Next | 5 | 显示为下一步样式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| Done | 6 | 显示为完成样式。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| PREVIOUS11+ | 7 | 显示为上一步样式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| NEW_LINE11+ | 8 | 显示为换行样式。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](ts-component-general-events.md)外，还支持以下事件：

### onChange

支持设备PhonePC/2in1TabletTVWearable

onChange(callback: EditableTextOnChangeCallback)

输入内容发生变化时，触发该回调。

在本回调中，若执行了光标操作，需要开发者在预上屏场景下依据previewText参数调整光标逻辑，以适应预上屏场景。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [EditableTextOnChangeCallback](ts-text-common.md#editabletextonchangecallback12) | 是 | 当前输入文本内容变化时的回调。 |

### onSubmit

支持设备PhonePC/2in1TabletTVWearable

onSubmit(callback: OnSubmitCallback)

按下输入法回车键触发该回调。

非TV设备按下回车键时输入框默认会失焦且收起键盘，可在OnSubmitCallback回调中配置是否收起键盘，参考[示例2（设置下划线）](ts-basic-components-textinput.md#示例2设置下划线)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnSubmitCallback](ts-basic-components-textinput.md#onsubmitcallback18) | 是 | 提交回调。 |

### onEditChanged(deprecated)

支持设备PhonePC/2in1TabletTVWearable

onEditChanged(callback: (isEditing: boolean) => void)

输入状态变化时，触发该回调。

从API 8开始废弃，建议使用onEditChange。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isEditing | boolean | 是 | 为true表示正在输入。 |

### onEditChange8+

支持设备PhonePC/2in1TabletTVWearable

onEditChange(callback: Callback<boolean>)

输入状态变化时，触发该回调。有光标时为编辑态，无光标时为非编辑态。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<boolean> | 是 | 输入状态变化回调，返回值为true表示输入框处于编辑态，返回值为false表示输入框处于非编辑态。 |

### onCopy8+

支持设备PhonePC/2in1TabletTVWearable

onCopy(callback: Callback<string>)

进行复制操作时，触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<string> | 是 | 复制回调，其返回值为复制的文本内容。 |

### onCut8+

支持设备PhonePC/2in1TabletTVWearable

onCut(callback: Callback<string>)

进行剪切操作时，触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<string> | 是 | 剪切回调，其返回值为剪切的文本内容。 |

### onPaste8+

支持设备PhonePC/2in1TabletTVWearable

onPaste(callback: OnPasteCallback)

进行粘贴操作时，触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnPasteCallback](ts-basic-components-textinput.md#onpastecallback18) | 是 | 粘贴回调。 |

### onTextSelectionChange10+

支持设备PhonePC/2in1TabletTVWearable

onTextSelectionChange(callback: OnTextSelectionChangeCallback)

文本选择的位置或编辑状态下光标位置发生变化时，触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnTextSelectionChangeCallback](ts-basic-components-textinput.md#ontextselectionchangecallback18) | 是 | 文本选择变化回调或光标位置变化回调。 |

### onContentScroll10+

支持设备PhonePC/2in1TabletTVWearable

onContentScroll(callback: OnContentScrollCallback)

文本内容滚动时，触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnContentScrollCallback](ts-basic-components-textinput.md#oncontentscrollcallback18) | 是 | 文本内容滚动回调。 |

### onSecurityStateChange12+

支持设备PhonePC/2in1TabletTVWearable

onSecurityStateChange(callback: Callback<boolean>)

密码显隐状态切换时，触发该回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<boolean> | 是 | 回调函数。 |

### onWillInsert12+

支持设备PhonePC/2in1TabletTVWearable

onWillInsert(callback: Callback<InsertValue, boolean>)

在将要输入时，触发该回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[InsertValue](ts-text-common.md#insertvalue12对象说明), boolean> | 是 | 在将要输入时调用的回调。  在返回true时，表示正常插入，返回false时，表示不插入。  在预上屏和候选词操作时，该回调不触发。  仅支持系统输入法输入的场景。 |

### onDidInsert12+

支持设备PhonePC/2in1TabletTVWearable

onDidInsert(callback: Callback<InsertValue>)

在输入完成时，触发该回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[InsertValue](ts-text-common.md#insertvalue12对象说明)> | 是 | 在输入完成时调用的回调。  仅支持系统输入法输入的场景。 |

### onWillDelete12+

支持设备PhonePC/2in1TabletTVWearable

onWillDelete(callback: Callback<DeleteValue, boolean>)

在将要删除时，触发该回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[DeleteValue](ts-text-common.md#deletevalue12对象说明), boolean> | 是 | 在将要删除时调用的回调。  在返回true时，表示正常删除，返回false时，表示不删除。  在预上屏删除操作时，该回调不触发。  仅支持系统输入法输入的场景。 |

### onDidDelete12+

支持设备PhonePC/2in1TabletTVWearable

onDidDelete(callback: Callback<DeleteValue>)

在删除完成时，触发该回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[DeleteValue](ts-text-common.md#deletevalue12对象说明)> | 是 | 在删除完成时调用的回调。  仅支持系统输入法输入的场景。 |

说明

点击清除按钮不触发onDidDelete回调。

### onWillChange15+

支持设备PhonePC/2in1TabletTVWearable

onWillChange(callback: Callback<EditableTextChangeValue, boolean>)

在文本内容将要发生变化时，触发该回调。

onWillChange的回调时序晚于onWillInsert、onWillDelete，早于onDidInsert、onDidDelete。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[EditableTextChangeValue](ts-text-common.md#editabletextchangevalue15), boolean> | 是 | 在文本内容将要发生变化时的回调。  返回true时，表示正常修改。返回false时，表示拦截此次触发。 |

### onWillAttachIME20+

支持设备PhonePC/2in1TabletTVWearable

onWillAttachIME(callback: Callback<IMEClient>)

在输入框将要绑定输入法前触发该回调。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[IMEClient](ts-text-common.md#imeclient20对象说明)> | 是 | 在输入框将要绑定输入法前触发该回调。 |

## TextInputController8+

支持设备PhonePC/2in1TabletTVWearable

TextInput组件的控制器继承自[TextContentControllerBase](ts-universal-attributes-text-style.md#textcontentcontrollerbase)，涉及的接口有[getTextContentRect](ts-universal-attributes-text-style.md#gettextcontentrect)、[getTextContentLineCount](ts-universal-attributes-text-style.md#gettextcontentlinecount)、[getCaretOffset](ts-universal-attributes-text-style.md#getcaretoffset11)、[addText](ts-universal-attributes-text-style.md#addtext15)、[deleteText](ts-universal-attributes-text-style.md#deletetext15)、[getSelection](ts-universal-attributes-text-style.md#getselection15)、[clearPreviewText](ts-universal-attributes-text-style.md#clearpreviewtext17)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### 导入对象

收起

自动换行

深色代码主题

复制

```typescript
1. controller: TextInputController = new TextInputController();
```

### constructor8+

支持设备PhonePC/2in1TabletTVWearable

constructor()

TextInputController的构造函数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### caretPosition8+

支持设备PhonePC/2in1TabletTVWearable

caretPosition(value: number): void

设置输入光标的位置。当取值小于0时，取0，大于文本长度时，显示在文本末尾。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 从字符串开始到光标所在位置的字符长度。 |

### setTextSelection10+

支持设备PhonePC/2in1TabletTVWearable

setTextSelection(selectionStart: number, selectionEnd: number, options?: SelectionOptions): void

设置文本选择区域并高亮显示。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| selectionStart | number | 是 | 文本选择区域起始位置，文本框中文字的起始位置为0。 |
| selectionEnd | number | 是 | 文本选择区域结束位置。当selectionEnd<0时，按照0处理；当selectionEnd大于文本长度时，按照文本长度处理。 |
| options12+ | [SelectionOptions](ts-universal-attributes-text-style.md#selectionoptions12对象说明) | 否 | 选中文字时的配置。  默认值：MenuPolicy.DEFAULT  从API version 12开始，该接口中的options参数支持在元服务中使用。 |

说明

如果selectionStart或selectionEnd被赋值为undefined时，当作0处理。

如果selectionMenuHidden被赋值为true或设备为2in1时，即使options被赋值为MenuPolicy.SHOW，调用setTextSelection也不弹出菜单。

如果emoji表情被选中区域截断时，表情的起始位置包含在设置的文本选中区域内就会被选中。

### stopEditing10+

支持设备PhonePC/2in1TabletTVWearable

stopEditing(): void

退出编辑态。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## UnderlineColor12+对象说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| typing | [ResourceColor](ts-types.md#resourcecolor) | undefined | 否 | 是 | 键入时下划线颜色。不填写、undefined、null、无效值时恢复默认。 |
| normal | [ResourceColor](ts-types.md#resourcecolor) | undefined | 否 | 是 | 非特殊状态时下划线颜色。不填写、undefined、null、无效值时恢复默认。 |
| error | [ResourceColor](ts-types.md#resourcecolor) | undefined | 否 | 是 | 错误时下划线颜色。不填写、undefined、null、无效值时恢复默认。此选项会修改showCounter属性中达到最大字符数时的颜色。 |
| disable | [ResourceColor](ts-types.md#resourcecolor) | undefined | 否 | 是 | 禁用时下划线颜色。不填写、undefined、null、无效值时恢复默认。 |

## SubmitEvent11+

支持设备PhonePC/2in1TabletTVWearable

定义用户提交事件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| text | string | 否 | 否 | 输入框文本内容。 |

### keepEditableState11+

支持设备PhonePC/2in1TabletTVWearable

keepEditableState(): void

用户自定义输入框编辑状态，调用时保持编辑态。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## OnPasteCallback18+

支持设备PhonePC/2in1TabletTVWearable

type OnPasteCallback = (content: string, event: PasteEvent) => void

粘贴回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| content | string | 是 | 粘贴的文本内容。 |
| event | [PasteEvent](ts-basic-components-richeditor.md#pasteevent11) | 是 | 用户自定义的粘贴事件。 |

## OnSubmitCallback18+

支持设备PhonePC/2in1TabletTVWearable

type OnSubmitCallback = (enterKey: EnterKeyType, event: SubmitEvent) => void

提交回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enterKey | [EnterKeyType](ts-basic-components-textinput.md#enterkeytype枚举说明) | 是 | 输入法回车键类型。 |
| event | [SubmitEvent](ts-basic-components-textinput.md#submitevent11) | 是 | 提交事件。可以控制是否收起键盘。 |

## OnTextSelectionChangeCallback18+

支持设备PhonePC/2in1TabletTVWearable

type OnTextSelectionChangeCallback = (selectionStart: number, selectionEnd: number) => void

文本选择变化回调或光标位置变化回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| selectionStart | number | 是 | 所选文本的起始位置，文字的起始位置为0。 |
| selectionEnd | number | 是 | 所选文本的结束位置。 |

## OnContentScrollCallback18+

支持设备PhonePC/2in1TabletTVWearable

type OnContentScrollCallback = (totalOffsetX: number, totalOffsetY: number) => void

文本内容滚动回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| totalOffsetX | number | 是 | 文本在内容区的横坐标偏移，单位px。 |
| totalOffsetY | number | 是 | 文本在内容区的纵坐标偏移，单位px。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置与获取光标位置）

从API version 8开始，该示例通过[controller](ts-basic-components-textinput.md#textinputcontroller8)实现了光标位置的设置与获取的功能，同时，可以使用!!实现text参数的双向数据绑定（从API version 18开始）。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State text: string = '';
6. @State positionInfo: CaretOffset = { index: 0, x: 0, y: 0 };
7. @State passwordState: boolean = false;
8. controller: TextInputController = new TextInputController();

10. build() {
11. Column() {
12. TextInput({ text: this.text!!, placeholder: 'input your word...', controller: this.controller })
13. .placeholderColor(Color.Grey)
14. .placeholderFont({ size: 14, weight: 400 })
15. .caretColor(Color.Blue)
16. .width('95%')
17. .height(40)
18. .margin(20)
19. .fontSize(14)
20. .fontColor(Color.Black)
21. .inputFilter('[a-z]', (e) => {
22. console.info(JSON.stringify(e));
23. })
24. Text(this.text)
25. Button('Set caretPosition 1')
26. .margin(15)
27. .onClick(() => {
28. // 将光标移动至第一个字符后
29. this.controller.caretPosition(1);
30. })
31. Button('Get CaretOffset')
32. .margin(15)
33. .onClick(() => {
34. this.positionInfo = this.controller.getCaretOffset();
35. })
36. // 密码输入框
37. TextInput({ placeholder: 'input your password...' })
38. .width('95%')
39. .height(40)
40. .margin(20)
41. .type(InputType.Password)
42. .maxLength(9)
43. .showPasswordIcon(true)
44. .showPassword(this.passwordState)
45. .onSecurityStateChange(((isShowPassword: boolean) => {
46. // 更新密码显示状态
47. console.info('isShowPassword', isShowPassword);
48. this.passwordState = isShowPassword;
49. }))
50. // 邮箱地址自动填充类型
51. TextInput({ placeholder: 'input your email...' })
52. .width('95%')
53. .height(40)
54. .margin(20)
55. .contentType(ContentType.EMAIL_ADDRESS)
56. .maxLength(9)
57. // 内联风格输入框
58. TextInput({ text: 'inline style' })
59. .width('95%')
60. .height(50)
61. .margin(20)
62. .borderRadius(0)
63. .style(TextInputStyle.Inline)
64. }.width('100%')
65. }
66. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163519.81605639442454471870043236349752:50001231000000:2800:9D8076E0D76CBFF671809785BE5C30FA1BF97CE357D46E3F962BEEBA62FDB332.gif)

### 示例2（设置下划线）

从API version 10开始支持，该示例通过[showUnderline](ts-basic-components-textinput.md#showunderline10)、[showError](ts-basic-components-textinput.md#showerror10)、[showUnit](ts-basic-components-textinput.md#showunit10)、[passwordIcon](ts-basic-components-textinput.md#passwordicon10)属性展示了下划线在不同场景的效果，同时，可以通过[underlineColor](ts-basic-components-textinput.md#underlinecolor12)（从API version 12开始）支持配置下划线颜色。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. // $r('app.media.ImageOne')需要替换为开发者所需的图像资源文件。
6. @State passWordSrc1: Resource = $r('app.media.ImageOne');
7. // $r('app.media.ImageTwo')需要替换为开发者所需的图像资源文件。
8. @State passWordSrc2: Resource = $r('app.media.ImageTwo');
9. @State textError: string = '';
10. @State text: string = '';
11. @State nameText: string = 'test';

13. @Builder
14. itemEnd() {
15. Select([{ value: 'KB' },
16. { value: 'MB' },
17. { value: 'GB' },
18. { value: 'TB', }])
19. .height("48vp")
20. .borderRadius(0)
21. .selected(2)
22. .align(Alignment.Center)
23. .value('MB')
24. .font({ size: 20, weight: 500 })
25. .fontColor('#182431')
26. .selectedOptionFont({ size: 20, weight: 400 })
27. .optionFont({ size: 20, weight: 400 })
28. .backgroundColor(Color.Transparent)
29. .responseRegion({
30. height: "40vp",
31. width: "80%",
32. x: '10%',
33. y: '6vp'
34. })
35. .onSelect((index: number) => {
36. console.info('Select:' + index);
37. })
38. }

40. build() {
41. Column({ space: 20 }) {
42. // 自定义密码显示图标
43. TextInput({ placeholder: 'user define password icon' })
44. .type(InputType.Password)
45. .width(350)
46. .height(60)
47. .passwordIcon({ onIconSrc: this.passWordSrc1, offIconSrc: this.passWordSrc2 })
48. // 下划线模式
49. TextInput({ placeholder: 'underline style' })
50. .showUnderline(true)
51. .width(350)
52. .height(60)
53. .showError('Error')
54. .showUnit(this.itemEnd)

56. Text(`用户名：${this.text}`)
57. .width(350)
58. TextInput({ placeholder: '请输入用户名', text: this.text })
59. .showUnderline(true)
60. .width(350)
61. .showError(this.textError)
62. .onChange((value: string) => {
63. this.text = value;
64. })
65. .onSubmit((enterKey: EnterKeyType, event: SubmitEvent) => {
66. // 用户名不正确会清空输入框和用户名并提示错误文本
67. if (this.text == this.nameText) {
68. this.textError = '';
69. } else {
70. this.textError = '用户名输入错误';
71. this.text = '';
72. // 调用keepEditableState方法，输入框保持编辑态
73. event.keepEditableState();
74. }
75. })
76. // 设置下划线颜色
77. TextInput({ placeholder: '提示文本内容' })
78. .width(350)
79. .showUnderline(true)
80. .underlineColor({
81. normal: Color.Orange,
82. typing: Color.Green,
83. error: Color.Red,
84. disable: Color.Gray
85. })
86. TextInput({ placeholder: '提示文本内容' })
87. .width(350)
88. .showUnderline(true)
89. .underlineColor(Color.Gray);

91. }.width('100%').margin({ top: 10 })
92. }
93. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163519.80637972951684638774614393512835:50001231000000:2800:947780B2DAD4390C0210D74FB59A9FE862F2D2E758C307321E80068E58E1A7EA.png)

### 示例3（设置自定义键盘）

从API version 10开始，该示例通过[customKeyboard](ts-basic-components-textinput.md#customkeyboard10)属性实现了自定义键盘的功能。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. controller: TextInputController = new TextInputController();
6. @State inputValue: string = "";

8. // 自定义键盘组件
9. @Builder
10. CustomKeyboardBuilder() {
11. Column() {
12. Button('x').onClick(() => {
13. // 关闭自定义键盘
14. this.controller.stopEditing();
15. })
16. Grid() {
17. ForEach([1, 2, 3, 4, 5, 6, 7, 8, 9, '*', 0, '#'], (item: number | string) => {
18. GridItem() {
19. Button(item + "")
20. .width(110).onClick(() => {
21. this.inputValue += item;
22. })
23. }
24. })
25. }.maxCount(3).columnsGap(10).rowsGap(10).padding(5)
26. }.backgroundColor(Color.Gray)
27. }

29. build() {
30. Column() {
31. TextInput({ controller: this.controller, text: this.inputValue })// 绑定自定义键盘
32. .customKeyboard(this.CustomKeyboardBuilder()).margin(10).border({ width: 1 }).height('48vp')
33. }
34. }
35. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.12402024134930479359801199365576:50001231000000:2800:FE3C5F7136E68759BC66947F63A7B3A6ACDC2FF6F93AA7BD61646FDD499E353B.png)

### 示例4（设置右侧清除按钮样式）

该示例通过[cancelButton](ts-basic-components-textinput.md#cancelbutton11)属性展示了自定义右侧清除按钮样式的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State text: string = '';
6. controller: TextInputController = new TextInputController();

8. build() {
9. Column() {
10. TextInput({ placeholder: 'input ...', controller: this.controller })
11. .width(380)
12. .height(60)
13. .cancelButton({
14. style: CancelButtonStyle.CONSTANT,
15. icon: {
16. size: 45,
17. // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件。
18. src: $r('app.media.startIcon'),
19. color: Color.Blue
20. }
21. })
22. .onChange((value: string) => {
23. this.text = value;
24. })
25. }
26. }
27. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.70100629610694406244401099209893:50001231000000:2800:BED93298184EF97D5DF5359ECC0AAA46F646058E442B1B4408A6F0C3B92112AA.png)

### 示例5（设置计数器）

该示例通过[maxLength](ts-basic-components-textinput.md#maxlength)、[showCounter](ts-basic-components-textinput.md#showcounter11)（从API version 11开始）、[showUnderline](ts-basic-components-textinput.md#showunderline10)（从API version 10开始）属性实现了计数器的功能。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State text: string = '';
6. controller: TextInputController = new TextInputController();

8. build() {
9. Column() {
10. TextInput({ text: this.text, controller: this.controller })
11. .placeholderFont({ size: 16, weight: 400 })
12. .width(336)
13. .height(56)
14. .maxLength(6)
15. .showUnderline(true)
16. .showCounter(true,
17. { thresholdPercentage: 50, highlightBorder: true })//计数器显示效果为用户当前输入字符数/最大字符限制数。最大字符限制数通过maxLength()接口设置。
18. //如果用户当前输入字符数达到最大字符限制乘50%（thresholdPercentage）。字符计数器显示。
19. //用户设置highlightBorder为false时，配置取消红色边框。不设置此参数时，默认为true。
20. .onChange((value: string) => {
21. this.text = value;
22. })
23. }.width('100%').height('100%').backgroundColor('#F1F3F5')
24. }
25. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.62009210451468570088552964705002:50001231000000:2800:F31BAF50DD52A552CF3E90D8FDE3450AD008980C91B95CCF0C9382153C7CB7CA.jpg)

### 示例6（电话号码格式化）

该示例通过[onChange](ts-basic-components-textinput.md#onchange)回调实现了电话号码格式化为XXX XXXX XXXX的功能。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State submitValue: string = '';
6. @State text: string = '';
7. public readonly NUM_TEXT_MAXSIZE_LENGTH = 13;
8. @State telNumberNoSpace: string = "";
9. @State nextCaret: number = -1; // 用于记录下次光标设置的位置
10. @State actualCh: number = -1; // 用于记录光标在第i个数字后插入或者第i个数字前删除
11. @State lastCaretPosition: number = 0;
12. @State lastCaretPositionEnd: number = 0;
13. controller: TextInputController = new TextInputController();

15. isEmpty(str?: string): boolean {
16. return str == 'undefined' || !str || !new RegExp("[^\\s]").test(str);
17. }

19. checkNeedNumberSpace(numText: string) {
20. let isSpace: RegExp = new RegExp('[\\+;,#\\*]', 'g');
21. let isRule: RegExp = new RegExp('^\\+.*');

23. if (isSpace.test(numText)) {
24. // 如果电话号码里有特殊字符，就不加空格
25. if (isRule.test(numText)) {
26. return true;
27. } else {
28. return false;
29. }
30. }
31. return true;
32. }

34. removeSpace(str: string): string {
35. if (this.isEmpty(str)) {
36. return '';
37. }
38. return str.replace(new RegExp("[\\s]", "g"), '');
39. }

41. setCaret() {
42. if (this.nextCaret != -1) {
43. console.info("to keep caret position right, change caret to", this.nextCaret);
44. this.controller.caretPosition(this.nextCaret);
45. this.nextCaret = -1;
46. }
47. }

49. calcCaretPosition(nextText: string) {
50. let befNumberNoSpace: string = this.removeSpace(this.text);
51. this.actualCh = 0;
52. if (befNumberNoSpace.length < this.telNumberNoSpace.length) { // 插入场景
53. for (let i = 0; i < this.lastCaretPosition; i++) {
54. if (this.text[i] != ' ') {
55. this.actualCh += 1;
56. }
57. }
58. this.actualCh += this.telNumberNoSpace.length - befNumberNoSpace.length;
59. console.info("actualCh: " + this.actualCh);
60. for (let i = 0; i < nextText.length; i++) {
61. if (nextText[i] != ' ') {
62. this.actualCh -= 1;
63. if (this.actualCh <= 0) {
64. this.nextCaret = i + 1;
65. break;
66. }
67. }
68. }
69. } else if (befNumberNoSpace.length > this.telNumberNoSpace.length) { // 删除场景
70. if (this.lastCaretPosition === this.text.length) {
71. console.info("Caret at last, no need to change");
72. } else if (this.lastCaretPosition === this.lastCaretPositionEnd) {
73. // 按键盘上回退键一个一个删的情况
74. for (let i = this.lastCaretPosition; i < this.text.length; i++) {
75. if (this.text[i] != ' ') {
76. this.actualCh += 1;
77. }
78. }
79. for (let i = nextText.length - 1; i >= 0; i--) {
80. if (nextText[i] != ' ') {
81. this.actualCh -= 1;
82. if (this.actualCh <= 0) {
83. this.nextCaret = i;
84. break;
85. }
86. }
87. }
88. } else {
89. // 剪切/手柄选择 一次删多个字符
90. this.nextCaret = this.lastCaretPosition; // 保持光标位置
91. }
92. }
93. }

95. build() {
96. Column() {
97. Row() {
98. TextInput({ text: `${this.text}`, controller: this.controller }).type(InputType.PhoneNumber).height('48vp')
99. .onChange((value: string) => {
100. this.telNumberNoSpace = this.removeSpace(value);
101. let nextText: string = "";
102. if (this.telNumberNoSpace.length > this.NUM_TEXT_MAXSIZE_LENGTH - 2) {
103. nextText = this.telNumberNoSpace;
104. } else if (this.checkNeedNumberSpace(value)) {
105. if (this.telNumberNoSpace.length <= 3) {
106. nextText = this.telNumberNoSpace;
107. } else {
108. let split1: string = this.telNumberNoSpace.substring(0, 3);
109. let split2: string = this.telNumberNoSpace.substring(3);
110. nextText = split1 + ' ' + split2;
111. if (this.telNumberNoSpace.length > 7) {
112. split2 = this.telNumberNoSpace.substring(3, 7);
113. let split3: string = this.telNumberNoSpace.substring(7);
114. nextText = split1 + ' ' + split2 + ' ' + split3;
115. }
116. }
117. } else {
118. nextText = value;
119. }
120. console.info("onChange Triggered:" + this.text + "|" + nextText + "|" + value);
121. if (this.text === nextText && nextText === value) {
122. // 此时说明数字已经格式化完成了 在这个时候改变光标位置不会被重置掉
123. this.setCaret();
124. } else {
125. this.calcCaretPosition(nextText);
126. }
127. this.text = nextText;
128. })
129. .onTextSelectionChange((selectionStart, selectionEnd) => {
130. // 记录光标位置
131. console.info("selection change: ", selectionStart, selectionEnd);
132. this.lastCaretPosition = selectionStart;
133. this.lastCaretPositionEnd = selectionEnd;
134. })// 从API version 10开始支持
135. }
136. }
137. .width('100%')
138. .height("100%")
139. }
140. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.61390072358751823888064999756353:50001231000000:2800:B2C91B8D4EEF34FC95143D81A6266EEEF05D7BDA518348A26CEA9465A70892E9.png)

### 示例7（设置文本断行规则）

从API version 12开始，该示例通过[wordBreak](ts-basic-components-textinput.md#wordbreak12)属性实现了TextInput不同断行规则下的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State textStrEn: string =
6. 'This is set wordBreak to WordBreak text Taumatawhakatangihangakoauauotamateaturipukakapikimaungahoronukupokaiwhenuakitanatahu.';
7. @State textStrZn: string =
8. '多行文本输入框组件，当输入的文本内容超过组件宽度时会自动换行显示。\n高度未设置时，组件无默认高度，自适应内容高度。宽度未设置时，默认撑满最大宽度。';

10. build() {
11. Row() {
12. Column() {
13. Text("TextInput为inline模式，WordBreakType属性为NORMAL的样式：").fontSize(16).fontColor(0xCCCCCC)
14. TextInput({
15. text: this.textStrEn
16. })
17. .margin(10)
18. .fontSize(16)
19. .style(TextInputStyle.Inline)// Inline模式
20. .wordBreak(WordBreak.NORMAL) // 非Inline模式该属性无效

22. Text("TextInput为inline模式，英文文本，WordBreakType属性为BREAK_ALL的样式：").fontSize(16).fontColor(0xCCCCCC)
23. TextInput({
24. text: this.textStrEn
25. })
26. .margin(10)
27. .fontSize(16)
28. .style(TextInputStyle.Inline)
29. .wordBreak(WordBreak.BREAK_ALL)

31. Text("TextInput为inline模式，中文文本，WordBreakType属性为BREAK_ALL的样式：").fontSize(16).fontColor(0xCCCCCC)
32. TextInput({
33. text: this.textStrZn
34. })
35. .margin(10)
36. .fontSize(16)
37. .style(TextInputStyle.Inline)
38. .wordBreak(WordBreak.BREAK_ALL)

40. Text("TextInput为inline模式，WordBreakType属性为BREAK_WORD的样式：").fontSize(16).fontColor(0xCCCCCC)
41. TextInput({
42. text: this.textStrEn
43. })
44. .margin(10)
45. .fontSize(16)
46. .style(TextInputStyle.Inline)
47. .wordBreak(WordBreak.BREAK_WORD)
48. }.width('100%')
49. }.height('100%').margin(10)
50. }
51. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.14507037580064263389743778590623:50001231000000:2800:B6D85A6ABF63532EED48C1555C34879F483785B59694C03F9CA9A9CBFE55137D.png)

### 示例8（设置文本样式）

从API version 12开始，该示例通过[lineHeight](ts-basic-components-textinput.md#lineheight12)、[letterSpacing](ts-basic-components-textinput.md#letterspacing12)、[decoration](ts-basic-components-textinput.md#decoration12)属性展示了不同样式的文本效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. build() {
6. Row() {
7. Column() {
8. Text('lineHeight').fontSize(9).fontColor(0xCCCCCC)
9. TextInput({ text: 'lineHeight unset' })
10. .border({ width: 1 }).padding(10).margin(5)
11. TextInput({ text: 'lineHeight 15' })
12. .border({ width: 1 }).padding(10).margin(5).lineHeight(15)
13. TextInput({ text: 'lineHeight 30' })
14. .border({ width: 1 }).padding(10).margin(5).lineHeight(30)

16. Text('letterSpacing').fontSize(9).fontColor(0xCCCCCC)
17. TextInput({ text: 'letterSpacing 0' })
18. .border({ width: 1 }).padding(5).margin(5).letterSpacing(0)
19. TextInput({ text: 'letterSpacing 3' })
20. .border({ width: 1 }).padding(5).margin(5).letterSpacing(3)
21. TextInput({ text: 'letterSpacing -1' })
22. .border({ width: 1 }).padding(5).margin(5).letterSpacing(-1)

24. Text('decoration').fontSize(9).fontColor(0xCCCCCC)
25. TextInput({ text: 'LineThrough, Red' })
26. .border({ width: 1 }).padding(5).margin(5)
27. .decoration({ type: TextDecorationType.LineThrough, color: Color.Red })
28. TextInput({ text: 'Overline, Red, DASHED' })
29. .border({ width: 1 }).padding(5).margin(5)
30. .decoration({ type: TextDecorationType.Overline, color: Color.Red, style: TextDecorationStyle.DASHED })
31. TextInput({ text: 'Underline, Red, WAVY' })
32. .border({ width: 1 }).padding(5).margin(5)
33. .decoration({ type: TextDecorationType.Underline, color: Color.Red, style: TextDecorationStyle.WAVY })
34. }.height('90%')
35. }
36. .width('90%')
37. .margin(10)
38. }
39. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.17050548099606888670764657036964:50001231000000:2800:A481D43D5A312A8D42598A384CE26CD1863BE3149691C333CCBC1FC07F262ED1.png)

### 示例9（设置文字特性效果）

从API version 12开始，该示例通过[fontFeature](ts-basic-components-textinput.md#fontfeature12)属性实现了文本在不同文字特性下的展示效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State text1: string = 'This is ss01 on : 0123456789';
6. @State text2: string = 'This is ss01 off: 0123456789';

8. build() {
9. Column() {
10. TextInput({ text: this.text1 })
11. .fontSize(20)
12. .margin({ top: 200 })
13. .fontFeature("\"ss01\" on")
14. TextInput({ text: this.text2 })
15. .margin({ top: 10 })
16. .fontSize(20)
17. .fontFeature("\"ss01\" off")
18. }
19. .width("90%")
20. .margin("5%")
21. }
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.97960268947122428913728617071478:50001231000000:2800:EDF2F141D6DA3CDDFF4FD12CCA5A3EEB3CC7413390703FC5C3BB67180DEC3475.png)

### 示例10（自定义键盘避让）

该示例通过[customKeyboard](ts-basic-components-textinput.md#customkeyboard10)（从API version 10开始）属性配置[KeyboardOptions](ts-basic-components-richeditor.md#keyboardoptions12)（从API version 12开始）接口实现了自定义键盘避让的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. controller: TextInputController = new TextInputController();
6. @State inputValue: string = "";
7. @State height1: string | number = '80%';
8. @State supportAvoidance: boolean = true;

10. // 自定义键盘组件
11. @Builder
12. CustomKeyboardBuilder() {
13. Column() {
14. Row() {
15. Button('x').onClick(() => {
16. // 关闭自定义键盘
17. this.controller.stopEditing();
18. }).margin(10)
19. }

21. Grid() {
22. ForEach([1, 2, 3, 4, 5, 6, 7, 8, 9, '*', 0, '#'], (item: number | string) => {
23. GridItem() {
24. Button(item + "")
25. .width(110).onClick(() => {
26. this.inputValue += item;
27. })
28. }
29. })
30. }.maxCount(3).columnsGap(10).rowsGap(10).padding(5)
31. }.backgroundColor(Color.Gray)
32. }

34. build() {
35. Column() {
36. Row() {
37. Button("20%")
38. .fontSize(24)
39. .onClick(() => {
40. this.height1 = "20%";
41. })
42. Button("80%")
43. .fontSize(24)
44. .margin({ left: 20 })
45. .onClick(() => {
46. this.height1 = "80%";
47. })
48. }
49. .justifyContent(FlexAlign.Center)
50. .alignItems(VerticalAlign.Bottom)
51. .height(this.height1)
52. .width("100%")
53. .padding({ bottom: 50 })

55. TextInput({ controller: this.controller, text: this.inputValue })// 绑定自定义键盘
56. .customKeyboard(this.CustomKeyboardBuilder(), { supportAvoidance: this.supportAvoidance })
57. .margin(10)
58. .border({ width: 1 })

60. }
61. }
62. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.47588690273074660914643762352892:50001231000000:2800:0B79082FF6C699961280AB757E9D017691BC1F6B477E5D452A6A6E50D708CF6A.gif)

### 示例11（设置文本自适应）

从API version 12开始，该示例通过[minFontSize](ts-basic-components-textinput.md#minfontsize12)、[maxFontSize](ts-basic-components-textinput.md#maxfontsize12)、[heightAdaptivePolicy](ts-basic-components-textinput.md#heightadaptivepolicy12)属性实现了文本自适应字号的功能。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. build() {
6. Row() {
7. Column() {
8. Text('heightAdaptivePolicy').fontSize(9).fontColor(0xCCCCCC)
9. TextInput({ text: 'This is the text without the height adaptive policy set' })
10. .width('80%').height(50).borderWidth(1).margin(1)
11. TextInput({ text: 'This is the text with the height adaptive policy set' })
12. .width('80%')
13. .height(50)
14. .borderWidth(1)
15. .margin(1)
16. .minFontSize(4)
17. .maxFontSize(40)
18. .maxLines(3)
19. .heightAdaptivePolicy(TextHeightAdaptivePolicy.MAX_LINES_FIRST)
20. TextInput({ text: 'This is the text with the height adaptive policy set' })
21. .width('80%')
22. .height(50)
23. .borderWidth(1)
24. .margin(1)
25. .minFontSize(4)
26. .maxFontSize(40)
27. .maxLines(3)
28. .heightAdaptivePolicy(TextHeightAdaptivePolicy.MIN_FONT_SIZE_FIRST)
29. TextInput({ text: 'This is the text with the height adaptive policy set' })
30. .width('80%')
31. .height(50)
32. .borderWidth(1)
33. .margin(1)
34. .minFontSize(4)
35. .maxFontSize(40)
36. .maxLines(3)
37. .heightAdaptivePolicy(TextHeightAdaptivePolicy.LAYOUT_CONSTRAINT_FIRST)
38. }.height('90%')
39. }
40. .width('90%')
41. .margin(10)
42. }
43. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.73319703760562362620176922469917:50001231000000:2800:3758AEBDB6AECA45694E55BB6623CE34A352AF8B44DD739985CCA10CD28FAE67.png)

### 示例12（设置折行规则）

从API version 12开始，该示例通过[lineBreakStrategy](ts-basic-components-textinput.md#linebreakstrategy12)属性实现了TextInput不同折行规则下的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State message1: string =
6. "They can be classified as built-in components–those directly provided by the ArkUI framework and custom components – those defined by developers" +
7. "The built-in components include buttons radio buttonsprogress indicators and text You can set the rendering effectof thesecomponents in method chaining mode," +
8. "page components are divided into independent UI units to implementindependent creation development and reuse of different units on pages making pages more engineering-oriented.";
9. @State lineBreakStrategyIndex: number = 0;
10. @State lineBreakStrategy: LineBreakStrategy[] =
11. [LineBreakStrategy.GREEDY, LineBreakStrategy.HIGH_QUALITY, LineBreakStrategy.BALANCED];
12. @State lineBreakStrategyStr: string[] = ['GREEDY', 'HIGH_QUALITY', 'BALANCED'];
14. build() {

15. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Start }
) {

16. Text('lineBreakStrategy').fontSize(9).fontColor(0xCCCCCC)
17. TextInput({ text: this.message1 }
)
18. .fontSize(12)
19. .border({ width: 1 }
)
20. .padding(10)
21. .width('100%')
22. .maxLines(12)
23. .style(TextInputStyle.Inline)
24. .lineBreakStrategy(this.lineBreakStrategy[this.lineBreakStrategyIndex])
25. Row() {

26. Button('当前lineBreakStrategy模式：' + this.lineBreakStrategyStr[this.lineBreakStrategyIndex]).onClick(() => {
27. this.lineBreakStrategyIndex++;
28. if (this.lineBreakStrategyIndex > (this.lineBreakStrategyStr.length - 1)) {

29. this.lineBreakStrategyIndex = 0;
30. }
31. }
)
32. }
33. }
.height(700).width(370).padding({ left: 35, right: 35, top: 35 }
)
34. }
35. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.03275294526493974314596442819140:50001231000000:2800:66E313C6A5190C05F315A22D492A82868EF0BB3AA865DC41A8FF660FD312C979.gif)

### 示例13（支持插入和删除回调）

从API version 12开始，该示例通过[onWillInsert](ts-basic-components-textinput.md#onwillinsert12)、[onDidInsert](ts-basic-components-textinput.md#ondidinsert12)、[onWillDelete](ts-basic-components-textinput.md#onwilldelete12)、[onDidDelete](ts-basic-components-textinput.md#ondiddelete12)接口实现了插入和删除的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State insertValue: string = "";
6. @State deleteValue: string = "";
7. @State insertOffset: number = 0;
8. @State deleteOffset: number = 0;
9. @State deleteDirection: number = 0;

11. build() {
12. Row() {
13. Column() {
14. TextInput({ text: "TextInput支持插入回调文本" })
15. .height(60)
16. .onWillInsert((info: InsertValue) => {
17. this.insertValue = info.insertValue;
18. return true;
19. })
20. .onDidInsert((info: InsertValue) => {
21. this.insertOffset = info.insertOffset;
22. })

24. Text("insertValue:" + this.insertValue + "  insertOffset:" + this.insertOffset).height(30)

26. TextInput({ text: "TextInput支持删除回调文本b" })
27. .height(60)
28. .onWillDelete((info: DeleteValue) => {
29. this.deleteValue = info.deleteValue;
30. this.deleteDirection = info.direction;
31. return true;
32. })
33. .onDidDelete((info: DeleteValue) => {
34. this.deleteOffset = info.deleteOffset;
35. this.deleteDirection = info.direction;
36. })

38. Text("deleteValue:" + this.deleteValue + "  deleteOffset:" + this.deleteOffset).height(30)
39. Text("deleteDirection:" + (this.deleteDirection == 0 ? "BACKWARD" : "FORWARD")).height(30)

41. }.width('100%')
42. }
43. .height('100%')
44. }
45. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.00038451942136064752280460417674:50001231000000:2800:5BBD7A3D5DC41D86542C127BFD6656727DE6B3A8CDB4FFCE6E4F4FCACBFED83D.png)

### 示例14（文本扩展自定义菜单）

从API version 12开始，该示例通过[editMenuOptions](ts-basic-components-textinput.md#editmenuoptions12)接口实现了文本设置自定义菜单扩展项的文本内容、图标以及回调的功能，同时，可以在[onPrepareMenu](ts-text-common.md#属性-1)（从API version 20开始）回调中，进行菜单数据的设置。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State text: string = 'TextInput editMenuOptions';
6. @State endIndex: number = 0;
7. onCreateMenu = (menuItems: Array<TextMenuItem>) => {
8. // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件。
9. let item1: TextMenuItem = {
10. content: 'create1',
11. icon: $r('app.media.startIcon'),
12. id: TextMenuItemId.of('create1'),
13. };
14. let item2: TextMenuItem = {
15. content: 'create2',
16. id: TextMenuItemId.of('create2'),
17. icon: $r('app.media.startIcon'),
18. };
19. menuItems.push(item1);
20. menuItems.unshift(item2);
21. return menuItems;
22. }
23. onMenuItemClick = (menuItem: TextMenuItem, textRange: TextRange) => {
24. if (menuItem.id.equals(TextMenuItemId.of("create2"))) {
25. console.info("拦截 id: create2 start:" + textRange.start + "; end:" + textRange.end);
26. return true;
27. }
28. if (menuItem.id.equals(TextMenuItemId.of("prepare1"))) {
29. console.info("拦截 id: prepare1 start:" + textRange.start + "; end:" + textRange.end);
30. return true;
31. }
32. if (menuItem.id.equals(TextMenuItemId.COPY)) {
33. console.info("拦截 COPY start:" + textRange.start + "; end:" + textRange.end);
34. return true;
35. }
36. if (menuItem.id.equals(TextMenuItemId.SELECT_ALL)) {
37. console.info("不拦截 SELECT_ALL start:" + textRange.start + "; end:" + textRange.end);
38. return false;
39. }
40. return false;
41. }
42. // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件。
43. onPrepareMenu = (menuItems: Array<TextMenuItem>) => {
44. let item1: TextMenuItem = {
45. content: 'prepare1_' + this.endIndex,
46. icon: $r('app.media.startIcon'),
47. id: TextMenuItemId.of('prepare1'),
48. };
49. menuItems.unshift(item1);
50. return menuItems;
51. }
52. @State editMenuOptions: EditMenuOptions = {
53. onCreateMenu: this.onCreateMenu,
54. onMenuItemClick: this.onMenuItemClick,
55. onPrepareMenu: this.onPrepareMenu
56. };

58. build() {
59. Column() {
60. TextInput({ text: this.text })
61. .width('95%')
62. .height(50)
63. .editMenuOptions(this.editMenuOptions)
64. .margin({ top: 100 })
65. .onTextSelectionChange((selectionStart: number, selectionEnd: number) => {
66. this.endIndex = selectionEnd;
67. })
68. }
69. .width("90%")
70. .margin("5%")
71. }
72. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.65472584570230318790729457995707:50001231000000:2800:7299FBF9EFC388E53359A1D3E02C82C8B68564CEC5BC8AF6A31F43D3998B5D35.gif)

### 示例15（设置symbol类型清除按钮）

从API version 18开始，该示例通过[cancelButton](ts-basic-components-textinput.md#cancelbutton18)属性展示了自定义右侧symbol类型清除按钮样式的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. import { SymbolGlyphModifier } from '@kit.ArkUI';

3. // xxx.ets
4. @Entry
5. @Component
6. struct TextInputExample {
7. @State text: string = '';
8. symbolModifier: SymbolGlyphModifier =
9. new SymbolGlyphModifier($r('sys.symbol.trash')).fontColor([Color.Red]).fontSize(16).fontWeight(FontWeight.Regular);

11. build() {
12. Column() {
13. TextInput({ text: this.text, placeholder: 'input your word...' })
14. .cancelButton({
15. style: CancelButtonStyle.CONSTANT,
16. icon: this.symbolModifier
17. })
18. }
19. }
20. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.30633283011978715913461938590675:50001231000000:2800:1FFFE819048C527EADF9BAD34AAEE8E544F053083A0A0A5000EE387C8777598A.jpg)

### 示例16（文本设置省略模式）

该示例通过[textOverflow](ts-basic-components-textinput.md#textoverflow12)（从API version 12开始）、[ellipsisMode](ts-basic-components-textinput.md#ellipsismode18)（从API version 18开始）、[style](ts-basic-components-textinput.md#style9)（从API version 9开始）属性展示了文本超长省略以及调整省略位置的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct EllipsisModeExample {
5. @State text: string = "As the sun begins to set, casting a warm golden hue across the sky," +
6. "the world seems to slow down and breathe a sigh of relief. The sky is painted with hues of orange, " +
7. " pink, and lavender, creating a breath taking tapestry that stretches as far as the eye can see." +
8. "The air is filled with the sweet scent of blooming flowers, mingling with the earthy aroma of freshly turned soil.";
9. @State ellipsisModeIndex: number = 0;
10. @State ellipsisMode: (EllipsisMode | undefined | null)[] =
11. [EllipsisMode.END, EllipsisMode.START, EllipsisMode.CENTER];
12. @State ellipsisModeStr: string[] = ['END ', 'START', 'CENTER'];
13. @State textOverflowIndex: number = 0;
14. @State textOverflow: TextOverflow[] = [TextOverflow.Ellipsis, TextOverflow.Clip];
15. @State textOverflowStr: string[] = ['Ellipsis', 'Clip'];
16. @State styleInputIndex: number = 0;
17. @State styleInput: TextInputStyle[] = [TextInputStyle.Inline, TextInputStyle.Default];
18. @State styleInputStr: string[] = ['Inline', 'Default'];

20. build() {
21. Row() {
22. Column({ space: 20 }) {
23. TextInput({ text: this.text })
24. .textOverflow(this.textOverflow[this.textOverflowIndex])
25. .ellipsisMode(this.ellipsisMode[this.ellipsisModeIndex])
26. .style(this.styleInput[this.styleInputIndex])
27. .fontSize(30)
28. .margin(30)
29. Button('更改ellipsisMode模式：' + this.ellipsisModeStr[this.ellipsisModeIndex]).onClick(() => {
30. this.ellipsisModeIndex++;
31. if (this.ellipsisModeIndex > (this.ellipsisModeStr.length - 1)) {
32. this.ellipsisModeIndex = 0;
33. }
34. }).fontSize(20)
35. Button('更改textOverflow模式：' + this.textOverflowStr[this.textOverflowIndex]).onClick(() => {
36. this.textOverflowIndex++;
37. if (this.textOverflowIndex > (this.textOverflowStr.length - 1)) {
38. this.textOverflowIndex = 0;
39. }
40. }).fontSize(20)
41. Button('更改Style大小：' + this.styleInputStr[this.styleInputIndex]).onClick(() => {
42. this.styleInputIndex++;
43. if (this.styleInputIndex > (this.styleInputStr.length - 1)) {
44. this.styleInputIndex = 0;
45. }
46. }).fontSize(20)
47. }
48. }
49. }
50. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.99373342017157583653342661286609:50001231000000:2800:90DE64F857214676AAFC34992546F314F7E23A75E3672FA9330F8A1736B0C25A.png)

### 示例17（输入框支持输入状态变化等回调）

从API version 8开始，该示例通过[onEditChange](ts-basic-components-textinput.md#oneditchange8)、[onCopy](ts-basic-components-textinput.md#oncopy8)、[onCut](ts-basic-components-textinput.md#oncopy8)、[onPaste](ts-basic-components-textinput.md#onpaste8)、[onContentScroll](ts-basic-components-textinput.md#oncontentscroll10)（从API version 10开始）接口实现了输入框监测输入状态变化、复制、剪切、粘贴、文本内容滚动回调的效果，同时，可以通过设置[selectAll](ts-basic-components-textinput.md#selectall11)（从API version 11开始）属性，输入框初始状态下是否全选文本。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. @State editStatus: boolean = false;
6. @State copyValue: string = "";
7. @State cutValue: string = "";
8. @State pasteValue: string = "";
9. @State totalOffsetX: number = 0;
10. @State totalOffsetY: number = 0;

12. build() {
13. Row() {
14. Column() {
15. TextInput({ text: "TextInput支持输入状态变化时回调" })
16. .height(60)
17. .fontStyle(FontStyle.Italic)
18. .fontWeight(FontWeight.Bold)
19. .fontFamily("HarmonyOS Sans")
20. .copyOption(CopyOptions.LocalDevice)
21. .textAlign(TextAlign.Center)
22. .selectedBackgroundColor(Color.Blue)
23. .caretStyle({ width: '4vp' })
24. .caretPosition(10)
25. .selectionMenuHidden(true)
26. .onEditChange((status: boolean) => {
27. this.editStatus = status;
28. })
29. .defaultFocus(true)// 设置TextInput默认获焦
30. .enableKeyboardOnFocus(false)
31. .selectAll(false)

33. Text("editStatus:" + this.editStatus).height(30)

35. TextInput({ text: "TextInput支持复制操作时回调" })
36. .height(60)
37. .fontStyle(FontStyle.Italic)
38. .fontWeight(FontWeight.Bold)
39. .fontFamily("HarmonyOS Sans")
40. .copyOption(CopyOptions.LocalDevice)
41. .textAlign(TextAlign.Center)
42. .selectedBackgroundColor(Color.Blue)
43. .caretStyle({ width: '4vp' })
44. .onCopy((copyValue: string) => {
45. this.copyValue = copyValue;
46. })

48. Text("copyValue:" + this.copyValue).height(30)

50. TextInput({ text: "TextInput支持剪切操作时回调" })
51. .height(60)
52. .fontStyle(FontStyle.Italic)
53. .fontWeight(FontWeight.Bold)
54. .fontFamily("HarmonyOS Sans")
55. .copyOption(CopyOptions.LocalDevice)
56. .textAlign(TextAlign.Center)
57. .selectedBackgroundColor(Color.Blue)
58. .caretStyle({ width: '4vp' })
59. .onCut((cutValue: string) => {
60. this.cutValue = cutValue;
61. })

63. Text("cutValue:" + this.cutValue).height(30)

65. TextInput({ text: "TextInput支持粘贴操作时回调" })
66. .height(60)
67. .fontStyle(FontStyle.Italic)
68. .fontWeight(FontWeight.Bold)
69. .fontFamily("HarmonyOS Sans")
70. .copyOption(CopyOptions.LocalDevice)
71. .textAlign(TextAlign.Center)
72. .selectedBackgroundColor(Color.Blue)
73. .caretStyle({ width: '4vp' })
74. .onPaste((pasteValue: string) => {
75. this.pasteValue = pasteValue;
76. })

78. Text("pasteValue:" + this.pasteValue).height(30)

80. TextInput({ text: "TextInput支持文本内容滚动时回调: 文本内容宽度超出输入框宽度，滚动文本查看偏移量变化" })
81. .height(60)
82. .fontStyle(FontStyle.Italic)
83. .fontWeight(FontWeight.Bold)
84. .fontFamily("HarmonyOS Sans")
85. .copyOption(CopyOptions.LocalDevice)
86. .textAlign(TextAlign.Center)
87. .selectedBackgroundColor(Color.Blue)
88. .caretStyle({ width: '4vp' })
89. .onContentScroll((totalOffsetX: number, totalOffsetY: number) => {
90. this.totalOffsetX = totalOffsetX;
91. this.totalOffsetY = totalOffsetY;
92. })

94. Text("totalOffsetX:" + this.totalOffsetX + "  totalOffsetY:" + this.totalOffsetY).height(30)

96. }.width('100%')
97. }
98. .height('100%')
99. }
100. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.91874973575629261216356534654565:50001231000000:2800:592855ADA44F2487763D5E8AFF97FEB2612C8DAB10761E6E5FBB6BE3D9EC2256.png)

### 示例18（设置最小字体范围与最大字体范围）

从API version 18开始，该示例通过[minFontScale](ts-basic-components-textinput.md#minfontscale18)、[maxFontScale](ts-basic-components-textinput.md#maxfontscale18)设置字体显示最小与最大范围。

收起

自动换行

深色代码主题

复制

```json
1. // 开启应用缩放跟随系统
2. // AppScope/resources/base，新建文件夹profile。
3. // AppScope/resources/base/profile，新建文件configuration.json。
4. // AppScope/resources/base/profile/configuration.json，增加如下代码。
5. {
6. "configuration": {
7. "fontSizeScale": "followSystem",
8. "fontSizeMaxScale": "3.2"
9. }
10. }
```

收起

自动换行

深色代码主题

复制

```json
1. // AppScope/app.json5，修改如下代码。
2. {
3. "app": {
4. "bundleName": "com.example.myapplication",
5. "vendor": "example",
6. "versionCode": 1000000,
7. "versionName": "1.0.0",
8. "icon": "$media:app_icon",
9. "label": "$string:app_name",
10. "configuration": "$profile:configuration"
11. }
12. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. Entry
3. Component
4. struct TextInputExample {
5. @State minFontScale: number = 0.85;
6. @State maxFontScale: number = 2;

8. build() {
9. Column() {
10. Column({ space: 30 }) {
11. Text("通过minFontScale、maxFontScale调整文本显示的最大和最小字体缩放倍数。")
12. TextInput({
13. placeholder: 'The text area can hold an unlimited amount of text. input your word...',
14. text: '通过minFontScale、maxFontScale调整文本显示的最大和最小字体缩放倍数。'
15. })
16. .minFontScale(this.minFontScale)// 设置最小字体缩放倍数，参数为undefined则跟随系统默认倍数缩放
17. .maxFontScale(this.maxFontScale) // 设置最大字体缩放倍数，参数为undefined则跟随系统默认倍数缩放
18. }.width('100%')
19. }
20. }
21. }
```

### 示例19（设置选中指定区域的文本内容）

从API version 10开始，该示例通过[setTextSelection](ts-basic-components-textinput.md#settextselection10)方法展示如何设置选中指定区域的文本内容以及菜单的显隐策略。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets

3. @Entry
4. @Component
5. struct TextInputExample {
6. controller: TextInputController = new TextInputController();
7. @State startIndex: number = 0;
8. @State endIndex: number = 0;

10. build() {
11. Column({ space: 3 }) {
12. Text('Selection start:' + this.startIndex + ' end:' + this.endIndex)
13. TextInput({ text: 'Hello World', controller: this.controller })
14. .width('95%')
15. .height(40)
16. .defaultFocus(true)
17. .enableKeyboardOnFocus(true)
18. .onTextSelectionChange((selectionStart: number, selectionEnd: number) => {
19. this.startIndex = selectionStart;
20. this.endIndex = selectionEnd;
21. })

23. Button('setTextSelection [0,3], set menuPolicy is MenuPolicy.SHOW')
24. .onClick(() => {
25. this.controller.setTextSelection(0, 3, { menuPolicy: MenuPolicy.SHOW });
26. })
27. }
28. .width('100%')
29. .height('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.01363359304871729349453671486210:50001231000000:2800:1F543B9E1D897FCE8790E5E4162FBAD982D570F9C414F71E5EF3ABC013F65678.gif)

### 示例20（设置文本描边）

从API version 20开始，该示例通过[strokeWidth](ts-basic-components-textinput.md#strokewidth20)和[strokeColor](ts-basic-components-textinput.md#strokecolor20)属性设置文本的描边宽度及颜色。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { LengthMetrics } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct TextInputExample {
7. build() {
8. Row() {
9. Column() {
10. Text('stroke feature').fontSize(9).fontColor(0xCCCCCC)

12. TextInput({ text: 'Text without stroke' })
13. .width('100%')
14. .height(60)
15. .borderWidth(1)
16. .fontSize(40)
17. TextInput({ text: 'Text with stroke' })
18. .width('100%')
19. .height(60)
20. .borderWidth(1)
21. .fontSize(40)
22. .strokeWidth(LengthMetrics.px(-3.0))
23. .strokeColor(Color.Red)
24. TextInput({ text: 'Text with stroke' })
25. .width('100%')
26. .height(60)
27. .borderWidth(1)
28. .fontSize(40)
29. .strokeWidth(LengthMetrics.px(3.0))
30. .strokeColor(Color.Red)
31. }.height('90%')
32. }
33. .width('90%')
34. .margin(10)
35. }
36. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.86190281871431084391737381857406:50001231000000:2800:F049DD184C7D4D2DC937BE2A8607F8CC3F623D2B61753955F28D4308E9F90B21.png)

### 示例21（设置中西文自动间距）

从API version 20开始，该示例通过[enableAutoSpacing](ts-basic-components-textinput.md#enableautospacing20)属性设置中西文自动间距。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextInputExample {
5. build() {
6. Row() {
7. Column() {
8. Text('开启中西文自动间距').margin(5)
9. TextInput({text: '中西文Auto Spacing自动间距'})
10. .enableAutoSpacing(true)
11. Text('关闭中西文自动间距').margin(5)
12. TextInput({text: '中西文Auto Spacing自动间距'})
13. .enableAutoSpacing(false)
14. }.height('100%')
15. }
16. .width('60%')
17. }
18. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163520.32418816859186830852079307742825:50001231000000:2800:E071454CB4C73E122DBD87A6667BF7D8AB28685B990D126CE3EA47D5D22665C7.png)
