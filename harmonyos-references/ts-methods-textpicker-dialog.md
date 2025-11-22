---
title: 文本滑动选择器弹窗 (TextPickerDialog)-弹窗-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-methods-textpicker-dialog
generated: '2025-10-18 06:37:14'
---

根据指定的选择范围创建文本选择器，展示在弹窗上。

说明

- 该组件从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 本模块功能依赖UI的执行上下文，不可在[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface#ui上下文不明确)的地方使用，参见[UIContext](arkts-apis-uicontext-uicontext.md)说明。
- 本模块不支持深浅色模式热更新，如果需要进行深浅色模式切换，请重新打开弹窗。
- 最大显示行数在横、竖屏模式下存在差异。竖屏时默认为5行，横屏时依赖系统配置，未配置时默认显示为3行。可通过如下参数查看具体配置值$r('sys.float.ohos_id_picker_show_count_landscape')。

## TextPickerDialog

支持设备PhonePC/2in1TabletTVWearable

### show(deprecated)

支持设备PhonePC/2in1TabletTVWearable

static show(options?: TextPickerDialogOptions)

定义文本滑动选择器弹窗并弹出。

说明

从API version 18开始废弃，建议使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[showTextPickerDialog](arkts-apis-uicontext-uicontext.md#showtextpickerdialog)替代。

从API version 10开始，可以通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[showTextPickerDialog](arkts-apis-uicontext-uicontext.md#showtextpickerdialog)来明确UI的执行上下文。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [TextPickerDialogOptions](ts-methods-textpicker-dialog.md#textpickerdialogoptions对象说明) | 否 | 配置文本选择器弹窗的参数。 |

## TextPickerDialogOptions对象说明

支持设备PhonePC/2in1TabletTVWearable

文本选择器弹窗的参数继承自[TextPickerOptions](ts-basic-components-textpicker.md#textpickeroptions对象说明)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| defaultPickerItemHeight | number | string | 否 | 是 | 设置选择器中选项的高度。number类型取值范围：[0, +∞)，string类型仅支持number类型取值的字符串形式，例如"56"。  默认值：选中项56vp，非选中项36vp。设置该参数后，选中项与非选中项的高度均为所设置的值。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| disappearTextStyle10+ | [PickerTextStyle](ts-picker-common.md#pickertextstyle对象说明) | 否 | 是 | 设置边缘项（以选中项为基准向上或向下的第二项）的文本颜色、字号、字体粗细。  默认值：  {  color: '#ff182431',  font: {  size: '14fp',  weight: FontWeight.Regular  }  }  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| textStyle10+ | [PickerTextStyle](ts-picker-common.md#pickertextstyle对象说明) | 否 | 是 | 设置待选项（以选中项为基准向上或向下的第一项）的文本颜色、字号、字体粗细。  默认值：  {  color: '#ff182431',  font: {  size: '16fp',  weight: FontWeight.Regular  }  }  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| selectedTextStyle10+ | [PickerTextStyle](ts-picker-common.md#pickertextstyle对象说明) | 否 | 是 | 设置选中项的文本颜色、字号、字体粗细。  默认值：  {  color: '#ff007dff',  font: {  size: '20fp',  weight: FontWeight.Medium  }  }  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| acceptButtonStyle12+ | [PickerDialogButtonStyle](ts-picker-common.md#pickerdialogbuttonstyle12对象说明) | 否 | 是 | 设置确认按钮显示样式、样式和重要程度、角色、背景色、圆角、文本颜色、字号、字体粗细、字体样式、字体列表、按钮是否默认响应Enter键。  **说明：**  1.acceptButtonStyle与cancelButtonStyle中最多只能有一个primary字段配置为true，如果同时设置为true，则primary字段不生效，保持默认值false。  2.按钮高度默认40vp，在关怀模式-大字体场景下高度不变，即使按钮样式设置为圆角矩形[ROUNDED_RECTANGLE](ts-basic-components-button.md#buttontype枚举说明)，呈现效果依然是胶囊型按钮[Capsule](ts-basic-components-button.md#buttontype枚举说明)。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| cancelButtonStyle12+ | [PickerDialogButtonStyle](ts-picker-common.md#pickerdialogbuttonstyle12对象说明) | 否 | 是 | 设置取消按钮显示样式、样式和重要程度、角色、背景色、圆角、文本颜色、字号、字体粗细、字体样式、字体列表、按钮是否默认响应Enter键。  **说明：**  1.acceptButtonStyle与cancelButtonStyle中最多只能有一个primary字段配置为true，如果同时设置为true，则primary字段不生效，保持默认值false。  2.按钮高度默认40vp，在关怀模式-大字体场景下高度不变，即使按钮样式设置为圆角矩形[ROUNDED_RECTANGLE](ts-basic-components-button.md#buttontype枚举说明)，呈现效果依然是胶囊型按钮[Capsule](ts-basic-components-button.md#buttontype枚举说明)。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| canLoop10+ | boolean | 否 | 是 | 设置是否可循环滚动。  - true：可循环。  - false：不可循环。  默认值：true  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| alignment10+ | [DialogAlignment](ts-methods-alert-dialog-box.md#dialogalignment枚举说明) | 否 | 是 | 弹窗在竖直方向上的对齐方式。  默认值：DialogAlignment.Default  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| offset10+ | [Offset](ts-types.md#offset) | 否 | 是 | 弹窗相对alignment所在位置的偏移量。  默认值：{ dx: 0 , dy: 0 }  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| maskRect10+ | [Rectangle](ts-methods-alert-dialog-box.md#rectangle8类型说明) | 否 | 是 | 弹窗遮蔽层区域，在遮蔽层区域内的事件不透传，在遮蔽层区域外的事件透传。  默认值：{ x: 0, y: 0, width: '100%', height: '100%' }  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onAccept | (value: [TextPickerResult](ts-methods-textpicker-dialog.md#textpickerresult对象说明)) => void | 否 | 是 | 点击弹窗中的“确定”按钮时触发该回调。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onCancel | () => void | 否 | 是 | 点击弹窗中的“取消”按钮时触发该回调。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onChange | (value: [TextPickerResult](ts-methods-textpicker-dialog.md#textpickerresult对象说明)) => void | 否 | 是 | 滑动弹窗中的选择器后，选项归位至选中项位置时，触发该回调。  回调会在滑动动画结束后触发，如果需要快速获取索引值变化，建议使用onEnterSelectedArea接口。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onScrollStop14+ | [Callback](ts-types.md#callback12)<[TextPickerResult](ts-methods-textpicker-dialog.md#textpickerresult对象说明)> | 否 | 是 | 滑动弹窗中的选择器的选择列停止时，触发该回调。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| backgroundColor11+ | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 弹窗背板颜色。  默认值：Color.Transparent  **说明：**  当设置了backgroundColor为非透明色时，backgroundBlurStyle需要设置为BlurStyle.NONE，否则显示的颜色将不符合预期效果。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundBlurStyle11+ | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | 是 | 弹窗背板模糊材质。  默认值：BlurStyle.COMPONENT_ULTRA_THICK  **说明：**  设置为BlurStyle.NONE即可关闭背景虚化。当设置了backgroundBlurStyle为非NONE值时，则不要设置backgroundColor，否则显示的颜色将不符合预期效果。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundBlurStyleOptions19+ | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | 是 | 背景模糊效果。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |
| backgroundEffect19+ | [BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11) | 否 | 是 | 背景效果参数。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |
| onDidAppear12+ | () => void | 否 | 是 | 弹窗弹出时的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange/onScrollStop)>>onWillDisappear>>onDidDisappear。  2.在onDidAppear内设置改变弹窗显示效果的回调事件，二次弹出生效。  3.快速点击弹出，消失弹窗时，存在onWillDisappear在onDidAppear前生效。  4. 当弹窗入场动效未完成时关闭弹窗，该回调不会触发。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| onDidDisappear12+ | () => void | 否 | 是 | 弹窗消失时的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange/onScrollStop)>>onWillDisappear>>onDidDisappear。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| onWillAppear12+ | () => void | 否 | 是 | 弹窗显示动效前的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange/onScrollStop)>>onWillDisappear>>onDidDisappear。  2.在onWillAppear内设置改变弹窗显示效果的回调事件，二次弹出生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| onWillDisappear12+ | () => void | 否 | 是 | 弹窗退出动效前的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange/onScrollStop)>>onWillDisappear>>onDidDisappear。  2.快速点击弹出，消失弹窗时，存在onWillDisappear在onDidAppear前生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| shadow12+ | [ShadowOptions](ts-universal-attributes-image-effect.md#shadowoptions对象说明) | [ShadowStyle](ts-universal-attributes-image-effect.md#shadowstyle10枚举说明) | 否 | 是 | 设置弹窗背板的阴影。  当设备为2in1时，默认场景下获焦阴影值为ShadowStyle.OUTER_FLOATING_MD，失焦为ShadowStyle.OUTER_FLOATING_SM  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| enableHoverMode14+ | boolean | 否 | 是 | 是否响应悬停态。  - true：响应悬停态。  - false：不响应悬停态。  默认值：false  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| hoverModeArea14+ | [HoverModeAreaType](ts-universal-attributes-sheet-transition.md#hovermodeareatype14) | 否 | 是 | 设置悬停态下弹窗默认展示区域。  默认值：HoverModeAreaType.BOTTOM_SCREEN  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| disableTextStyleAnimation15+ | boolean | 否 | 是 | 设置是否关闭滑动过程中文本样式变化的动效。  - true：关闭文本样式变化动效。  - false：不关闭文本样式变化动效。  默认值：false  **说明：**  设置为true时，滑动过程中无字号、字重、字体颜色等变化动效，且文本均显示为defaultTextStyle属性设置的样式。如未设置defaultTextStyle，则显示为[Text](ts-basic-components-text.md)组件默认样式。  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| defaultTextStyle15+ | [TextPickerTextStyle](ts-basic-components-textpicker.md#textpickertextstyle15类型说明) | 否 | 是 | 设置关闭滑动过程中文本样式变化动效时的各个选项的文本样式，仅当disableTextStyleAnimation为true时生效。  默认值：与[Text](ts-basic-components-text.md)组件默认值相同。  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| onEnterSelectedArea18+ | Callback<[TextPickerResult](ts-methods-textpicker-dialog.md#textpickerresult对象说明)> | 否 | 是 | 滑动过程中，选项进入分割线区域内，触发该回调。与onChange事件的差别在于，该事件的触发时机早于onChange事件，当当前滑动列滑动距离超过选中项高度的一半时，选项此时已经进入分割线区域内，会触发该事件。  **说明：**  在多列联动场景中，不建议使用该回调，由于该回调标识的是滑动过程中选项进入分割线区域内的节点，而跟随变化的选项并不涉及滑动，因此，回调的返回值中，仅当前滑动列的值会正常变化，其余未滑动列的值保持不变。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| enableHapticFeedback18+ | boolean | 否 | 是 | 设置是否开启触控反馈。  - true：开启触控反馈。  - false：不开启触控反馈。  默认值：true  **元服务API**： 从API version 18开始，该接口支持在元服务中使用。  **说明**：  1. 设置为true后，其生效情况取决于系统的硬件是否支持。  2. 开启触控反馈时，需要在工程的src/main/module.json5文件的"module"内配置requestPermissions字段开启振动权限，配置如下：  "requestPermissions": [{"name": "ohos.permission.VIBRATE"}] |
| selectedBackgroundStyle20+ | [PickerBackgroundStyle](ts-basic-components-textpicker.md#pickerbackgroundstyle20) | 否 | 是 | 设置选中项背景样式。  默认值：  {  color: $r('sys.color.comp_background_tertiary'),  borderRadius: $r('sys.float.corner_radius_level12')  }  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## TextPickerDialogOptionsExt20+对象说明

支持设备PhonePC/2in1TabletTVWearable

文本选择器弹窗的参数继承自[TextPickerOptions](ts-basic-components-textpicker.md#textpickeroptions对象说明)。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| defaultPickerItemHeight | number | string | 否 | 是 | 设置选择器中选项的高度。number类型取值范围：[0, +∞)，string类型仅支持number类型取值的字符串形式，例如"56"。  默认值：选中项56vp，非选中项36vp。设置该参数后，选中项与非选中项的高度均为所设置的值。 |
| acceptButtonStyle | [PickerDialogButtonStyle](ts-picker-common.md#pickerdialogbuttonstyle12对象说明) | 否 | 是 | 设置确认按钮显示样式、样式和重要程度、角色、背景色、圆角、文本颜色、字号、字体粗细、字体样式、字体列表、按钮是否默认响应Enter键。  **说明：**  1.acceptButtonStyle与cancelButtonStyle中最多只能有一个primary字段配置为true，如果同时设置为true，则primary字段不生效，保持默认值false。  2.按钮高度默认40vp，在关怀模式-大字体场景下高度不变，即使按钮样式设置为圆角矩形[ROUNDED_RECTANGLE](ts-basic-components-button.md#buttontype枚举说明)，呈现效果依然是胶囊型按钮[Capsule](ts-basic-components-button.md#buttontype枚举说明)。 |
| cancelButtonStyle | [PickerDialogButtonStyle](ts-picker-common.md#pickerdialogbuttonstyle12对象说明) | 否 | 是 | 设置取消按钮显示样式、样式和重要程度、角色、背景色、圆角、文本颜色、字号、字体粗细、字体样式、字体列表、按钮是否默认响应Enter键。  **说明：**  1.acceptButtonStyle与cancelButtonStyle中最多只能有一个primary字段配置为true，如果同时设置为true，则primary字段不生效，保持默认值false。  2.按钮高度默认40vp，在关怀模式-大字体场景下高度不变，即使按钮样式设置为圆角矩形[ROUNDED_RECTANGLE](ts-basic-components-button.md#buttontype枚举说明)，呈现效果依然是胶囊型按钮[Capsule](ts-basic-components-button.md#buttontype枚举说明)。 |
| canLoop | boolean | 否 | 是 | 设置是否可循环滚动。  - true：可循环。  - false：不可循环。  默认值：true |
| alignment | [DialogAlignment](ts-methods-alert-dialog-box.md#dialogalignment枚举说明) | 否 | 是 | 弹窗在竖直方向上的对齐方式。  默认值：DialogAlignment.Default |
| offset | [Offset](ts-types.md#offset) | 否 | 是 | 弹窗相对alignment所在位置的偏移量。  默认值：{ dx: 0 , dy: 0 } |
| maskRect | [Rectangle](ts-methods-alert-dialog-box.md#rectangle8类型说明) | 否 | 是 | 弹窗遮蔽层区域，在遮蔽层区域内的事件不透传，在遮蔽层区域外的事件透传。  默认值：{ x: 0, y: 0, width: '100%', height: '100%' } |
| onAccept | [Callback](ts-types.md#callback12)<[TextPickerResult](ts-methods-textpicker-dialog.md#textpickerresult对象说明)> | 否 | 是 | 点击弹窗中的“确定”按钮时触发该回调。 |
| onCancel | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 点击弹窗中的“取消”按钮时触发该回调。 |
| onChange | [Callback](ts-types.md#callback12)<[TextPickerResult](ts-methods-textpicker-dialog.md#textpickerresult对象说明)> | 否 | 是 | 滑动弹窗中的选择器后，选项归位至选中项位置时，触发该回调。  回调会在滑动动画结束后触发，如果需要快速获取索引值变化，建议使用onEnterSelectedArea接口。 |
| onScrollStop | [Callback](ts-types.md#callback12)<[TextPickerResult](ts-methods-textpicker-dialog.md#textpickerresult对象说明)> | 否 | 是 | 滑动弹窗中的选择器的选择列停止时，触发该回调。 |
| backgroundColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 弹窗背板颜色。  默认值：Color.Transparent  **说明：**  当设置了backgroundColor为非透明色时，backgroundBlurStyle需要设置为BlurStyle.NONE，否则显示的颜色将不符合预期效果。 |
| backgroundBlurStyle | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | 是 | 弹窗背板模糊材质。  默认值：BlurStyle.COMPONENT_ULTRA_THICK  **说明：**  设置为BlurStyle.NONE即可关闭背景虚化。当设置了backgroundBlurStyle为非NONE值时，则不要设置backgroundColor，否则显示的颜色将不符合预期效果。 |
| backgroundBlurStyleOptions | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | 是 | 背景模糊效果。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| backgroundEffect | [BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11) | 否 | 是 | 背景效果参数。 |
| onDidAppear | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 弹窗弹出时的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange/onScrollStop)>>onWillDisappear>>onDidDisappear。  2.在onDidAppear内设置改变弹窗显示效果的回调事件，二次弹出生效。  3.快速点击弹出，消失弹窗时，存在onWillDisappear在onDidAppear前生效。  4. 当弹窗入场动效未完成时关闭弹窗，该回调不会触发。 |
| onDidDisappear | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 弹窗消失时的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange/onScrollStop)>>onWillDisappear>>onDidDisappear。 |
| onWillAppear | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 弹窗显示动效前的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange/onScrollStop)>>onWillDisappear>>onDidDisappear。  2.在onWillAppear内设置改变弹窗显示效果的回调事件，二次弹出生效。 |
| onWillDisappear | [VoidCallback](ts-types.md#voidcallback12) | 否 | 是 | 弹窗退出动效前的事件回调。  **说明：**  1.正常时序依次为：onWillAppear>>onDidAppear>>(onAccept/onCancel/onChange/onScrollStop)>>onWillDisappear>>onDidDisappear。  2.快速点击弹出，消失弹窗时，存在onWillDisappear在onDidAppear前生效。 |
| shadow | [ShadowOptions](ts-universal-attributes-image-effect.md#shadowoptions对象说明) | [ShadowStyle](ts-universal-attributes-image-effect.md#shadowstyle10枚举说明) | 否 | 是 | 设置弹窗背板的阴影。  当设备为2in1时，默认场景下获焦阴影值为ShadowStyle.OUTER_FLOATING_MD，失焦为ShadowStyle.OUTER_FLOATING_SM |
| enableHoverMode | boolean | 否 | 是 | 是否响应悬停态。  - true：响应悬停态。  - false：不响应悬停态。  默认值：false |
| hoverModeArea | [HoverModeAreaType](ts-universal-attributes-sheet-transition.md#hovermodeareatype14) | 否 | 是 | 设置悬停态下弹窗默认展示区域。  默认值：HoverModeAreaType.BOTTOM_SCREEN |
| disableTextStyleAnimation | boolean | 否 | 是 | 设置是否关闭滑动过程中文本样式变化的动效。  - true：关闭文本样式变化动效。  - false：不关闭文本样式变化动效。  默认值：false  **说明：**  设置为true时，滑动过程中无字号、字重、字体颜色等变化动效，且文本均显示为defaultTextStyle属性设置的样式。如未设置defaultTextStyle，则显示为[Text](ts-basic-components-text.md)组件默认样式。 |
| defaultTextStyle | [TextPickerTextStyle](ts-basic-components-textpicker.md#textpickertextstyle15类型说明) | 否 | 是 | 设置关闭滑动过程中文本样式变化动效时的各个选项的文本样式，仅当disableTextStyleAnimation为true时生效。  默认值：与[Text](ts-basic-components-text.md)组件默认值相同。 |
| onEnterSelectedArea | [Callback](ts-types.md#callback12)<[TextPickerResult](ts-methods-textpicker-dialog.md#textpickerresult对象说明)> | 否 | 是 | 滑动过程中，选项进入分割线区域内，触发该回调。与onChange事件的差别在于，该事件的触发时机早于onChange事件，当当前滑动列滑动距离超过选中项高度的一半时，选项此时已经进入分割线区域内，会触发该事件。  **说明：**  在多列联动场景中，不建议使用该回调，由于该回调标识的是滑动过程中选项进入分割线区域内的节点，而跟随变化的选项并不涉及滑动，因此，回调的返回值中，仅当前滑动列的值会正常变化，其余未滑动列的值保持不变。 |
| enableHapticFeedback | boolean | 否 | 是 | 设置是否开启触控反馈。  - true：开启触控反馈。  - false：不开启触控反馈。  默认值：true  **说明**：  1. 设置为true后，其生效情况取决于系统的硬件是否支持。  2. 开启触控反馈时，需要在工程的src/main/module.json5文件的"module"内配置requestPermissions字段开启振动权限，配置如下：  "requestPermissions": [{"name": "ohos.permission.VIBRATE"}] |
| selectedBackgroundStyle | [PickerBackgroundStyle](ts-basic-components-textpicker.md#pickerbackgroundstyle20) | 否 | 是 | 设置选中项背景样式。  默认值：  {  color: $r('sys.color.comp_background_tertiary'),  borderRadius: $r('sys.float.corner_radius_level12')  } |
| disappearTextStyle | [TextPickerTextStyle](ts-basic-components-textpicker.md#textpickertextstyle15类型说明) | 否 | 是 | 设置边缘项（以选中项为基准向上或向下的第二项）的文本颜色、字号、字体粗细、最大字号、最小字号、超长文本截断方式。  默认值：  {  color: '#ff182431',  font: {  size: '14fp',  weight: FontWeight.Regular  },  minFontSize: 0,  maxFontSize: 0,  overflow: TextOverflow.CLIP  } |
| textStyle | [TextPickerTextStyle](ts-basic-components-textpicker.md#textpickertextstyle15类型说明) | 否 | 是 | 设置待选项（以选中项为基准向上或向下的第一项）的文本颜色、字号、字体粗细、最大字号、最小字号、超长文本截断方式。  默认值：  {  color: '#ff182431',  font: {  size: '16fp',  weight: FontWeight.Regular  },  minFontSize: 0,  maxFontSize: 0,  overflow: TextOverflow.CLIP  } |
| selectedTextStyle | [TextPickerTextStyle](ts-basic-components-textpicker.md#textpickertextstyle15类型说明) | 否 | 是 | 设置选中项的文本颜色、字号、字体粗细、最大字号、最小字号、超长文本截断方式。  默认值：  {  color: '#ff007dff',  font: {  size: '20fp',  weight: FontWeight.Medium  },  minFontSize: 0,  maxFontSize: 0,  overflow: TextOverflow.CLIP  } |

## TextPickerResult对象说明

支持设备PhonePC/2in1TabletTVWearable

文本选择器结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| value | string | string []10+ | 否 | 否 | 选中项的文本内容。  **说明**：当显示文本或图片加文本列表时，value值为选中项中的文本值。（文本选择器显示多列时，value为数组类型。）  当显示图片列表时，value值为空。  value值不支持包含转义字符'\'。 |
| index | number | number []10+ | 否 | 否 | 选中项在选择范围数组中的索引值，索引从0开始。（文本选择器显示多列时，index为数组类型。） |

## 示例

支持设备PhonePC/2in1TabletTVWearable

说明

推荐通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[showTextPickerDialog](arkts-apis-uicontext-uicontext.md#showtextpickerdialog)来明确UI的执行上下文。

### 示例1（弹出文本选择弹窗）

该示例通过点击按钮弹出文本选择弹窗。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextPickerDialogExample {
5. private select: number | number[] = 0;
6. private fruits: string[] = ['apple1', 'orange2', 'peach3', 'grape4', 'banana5'];
7. @State v: string = '';

9. build() {
10. Row() {
11. Column() {
12. Button("TextPickerDialog:" + this.v)
13. .margin(20)
14. .onClick(() => {
15. this.getUIContext().showTextPickerDialog({
16. range: this.fruits,
17. selected: this.select,
18. value: this.v,
19. defaultPickerItemHeight: 40,
20. onAccept: (value: TextPickerResult) => {
21. // 设置select为按下确定按钮时候的选中项index，这样当弹窗再次弹出时显示选中的是上一次确定的选项
22. this.select = value.index;
23. console.info(this.select + '');
24. // 点击确定后，被选到的文本数据展示到页面
25. this.v = value.value as string;
26. console.info("TextPickerDialog:onAccept()" + JSON.stringify(value));
27. },
28. onCancel: () => {
29. console.info("TextPickerDialog:onCancel()");
30. },
31. onChange: (value: TextPickerResult) => {
32. console.info("TextPickerDialog:onChange()" + JSON.stringify(value));
33. },
34. onScrollStop: (value: TextPickerResult) => {
35. console.info("TextPickerDialog:onScrollStop()" + JSON.stringify(value));
36. },
37. onDidAppear: () => {
38. console.info("TextPickerDialog:onDidAppear()");
39. },
40. onDidDisappear: () => {
41. console.info("TextPickerDialog:onDidDisappear()");
42. },
43. onWillAppear: () => {
44. console.info("TextPickerDialog:onWillAppear()");
45. },
46. onWillDisappear: () => {
47. console.info("TextPickerDialog:onWillDisappear()");
48. }
49. });
50. })
51. }.width('100%')
52. }.height('100%')
53. }
54. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163630.66163576076898257739055712892632:50001231000000:2800:8FD7CF48ABF6D241C8CAE9717D5FF5A73FB36B71A8C7F4749536EF7B89F8D073.gif)

### 示例2（自定义样式）

该示例通过配置disappearTextStyle、textStyle、selectedTextStyle、acceptButtonStyle、cancelButtonStyle实现了自定义文本和按钮样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextPickerDialogExample {
5. private select: number | number[] = 0;
6. private fruits: string[] = ['apple1', 'orange2', 'peach3', 'grape4', 'banana5'];
7. @State v: string = '';

9. build() {
10. Row() {
11. Column() {
12. Button("TextPickerDialog:" + this.v)
13. .margin(20)
14. .onClick(() => {
15. this.getUIContext().showTextPickerDialog({
16. range: this.fruits,
17. selected: this.select,
18. disappearTextStyle: { color: '#297bec', font: { size: 15, weight: FontWeight.Lighter } },
19. textStyle: { color: Color.Black, font: { size: 20, weight: FontWeight.Normal } },
20. selectedTextStyle: { color: Color.Blue, font: { size: 30, weight: FontWeight.Bolder } },
21. acceptButtonStyle: {
22. type: ButtonType.Normal,
23. style: ButtonStyleMode.NORMAL,
24. role: ButtonRole.NORMAL,
25. fontColor: 'rgb(81, 81, 216)',
26. fontSize: '26fp',
27. fontWeight: FontWeight.Bolder,
28. fontStyle: FontStyle.Normal,
29. fontFamily: 'sans-serif',
30. backgroundColor: '#A6ACAF',
31. borderRadius: 20
32. },
33. cancelButtonStyle: {
34. type: ButtonType.Normal,
35. style: ButtonStyleMode.NORMAL,
36. role: ButtonRole.NORMAL,
37. fontColor: Color.Blue,
38. fontSize: '16fp',
39. fontWeight: FontWeight.Normal,
40. fontStyle: FontStyle.Italic,
41. fontFamily: 'sans-serif',
42. backgroundColor: '#50182431',
43. borderRadius: 10
44. },
45. onAccept: (value: TextPickerResult) => {
46. // 设置select为按下确定按钮时候的选中项index，这样当弹窗再次弹出时显示选中的是上一次确定的选项
47. this.select = value.index;
48. console.info(this.select + '');
49. // 点击确定后，被选到的文本数据展示到页面
50. this.v = value.value as string;
51. console.info("TextPickerDialog:onAccept()" + JSON.stringify(value));
52. },
53. onCancel: () => {
54. console.info("TextPickerDialog:onCancel()");
55. },
56. onChange: (value: TextPickerResult) => {
57. console.info("TextPickerDialog:onChange()" + JSON.stringify(value));
58. },
59. onScrollStop: (value: TextPickerResult) => {
60. console.info("TextPickerDialog:onScrollStop()" + JSON.stringify(value));
61. },
62. onDidAppear: () => {
63. console.info("TextPickerDialog:onDidAppear()");
64. },
65. onDidDisappear: () => {
66. console.info("TextPickerDialog:onDidDisappear()");
67. },
68. onWillAppear: () => {
69. console.info("TextPickerDialog:onWillAppear()");
70. },
71. onWillDisappear: () => {
72. console.info("TextPickerDialog:onWillDisappear()");
73. }
74. });
75. })
76. }.width('100%')
77. }.height('100%')
78. }
79. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163630.41798267192524971590828953708018:50001231000000:2800:91837CD2A8ED038DA467CF1C2F422C3E61F4183530E339F1098A1659F29AEBC4.png)

### 示例3（悬停态弹窗）

该示例展示了在折叠屏悬停态下设置dialog布局区域的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct TextPickerDialogExample {
4. private select: number | number[] = 0;
5. private fruits: string[] = ['apple1', 'orange2', 'peach3', 'grape4', 'banana5'];
6. @State v: string = '';

8. build() {
9. Row() {
10. Column() {
11. Button("TextPickerDialog:" + this.v)
12. .margin(20)
13. .onClick(() => {
14. this.getUIContext().showTextPickerDialog({
15. range: this.fruits,
16. selected: this.select,
17. disappearTextStyle: { color: Color.Red, font: { size: 15, weight: FontWeight.Lighter }},
18. textStyle: { color: Color.Black, font: { size: 20, weight: FontWeight.Normal }},
19. selectedTextStyle: { color: Color.Blue, font: { size: 30, weight: FontWeight.Bolder }},
20. onAccept: (value: TextPickerResult) => {
21. // 设置select为按下确定按钮时候的选中项index，这样当弹窗再次弹出时显示选中的是上一次确定的选项
22. this.select = value.index;
23. console.info(this.select + '');
24. // 点击确定后，被选到的文本数据展示到页面
25. this.v = value.value as string;
26. console.info("TextPickerDialog:onAccept()" + JSON.stringify(value));
27. },
28. onCancel: () => {
29. console.info("TextPickerDialog:onCancel()");
30. },
31. onChange: (value: TextPickerResult) => {
32. console.info("TextPickerDialog:onChange()" + JSON.stringify(value));
33. },
34. onScrollStop: (value: TextPickerResult) => {
35. console.info("TextPickerDialog:onScrollStop()" + JSON.stringify(value));
36. },
37. onDidAppear: () => {
38. console.info("TextPickerDialog:onDidAppear()");
39. },
40. onDidDisappear: () => {
41. console.info("TextPickerDialog:onDidDisappear()");
42. },
43. onWillAppear: () => {
44. console.info("TextPickerDialog:onWillAppear()");
45. },
46. onWillDisappear: () => {
47. console.info("TextPickerDialog:onWillDisappear()");
48. },
49. enableHoverMode: true,
50. hoverModeArea: HoverModeAreaType.TOP_SCREEN
51. });
52. })
53. }.width('100%')
54. }.height('100%')
55. }
56. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163630.30073256333888598157872655893036:50001231000000:2800:B4F050D379C8512CD84FBF6957DF80619E7BC7E58AEF2A7E2B830CD33D8D5787.gif)

### 示例4（设置弹窗位置）

该示例通过alignment、offset设置弹窗的位置。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextPickerDialogExample {
5. private select: number | number[] = 0;
6. private fruits: string[] = ['apple1', 'orange2', 'peach3', 'grape4', 'banana5'];
7. @State v: string = '';

9. build() {
10. Row() {
11. Column() {
12. Button("TextPickerDialog:" + this.v)
13. .margin(20)
14. .onClick(() => {
15. this.getUIContext().showTextPickerDialog({
16. range: this.fruits,
17. selected: this.select,
18. alignment: DialogAlignment.Center,
19. offset: { dx: 20, dy: 0 },
20. onAccept: (value: TextPickerResult) => {
21. // 设置select为按下确定按钮时候的选中项index，这样当弹窗再次弹出时显示选中的是上一次确定的选项
22. this.select = value.index;
23. console.info(this.select + '');
24. // 点击确定后，被选到的文本数据展示到页面
25. this.v = value.value as string;
26. console.info("TextPickerDialog:onAccept()" + JSON.stringify(value));
27. }
28. });
29. })
30. }.width('100%')
31. }.height('100%')
32. }
33. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163630.44949517882297716117462705254348:50001231000000:2800:7CA8795AEAE49371268AA30671927D525E4E80D2F682AEEDF663ADF2415CDED8.png)

### 示例5（设置遮蔽区）

该示例通过maskRect设置遮蔽区。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextPickerDialogExample {
5. private select: number | number[] = 0;
6. private fruits: string[] = ['apple1', 'orange2', 'peach3', 'grape4', 'banana5'];
7. @State v: string = '';

9. build() {
10. Row() {
11. Column() {
12. Button("TextPickerDialog:" + this.v)
13. .margin(20)
14. .onClick(() => {
15. this.getUIContext().showTextPickerDialog({
16. range: this.fruits,
17. selected: this.select,
18. maskRect: {
19. x: 30,
20. y: 60,
21. width: '100%',
22. height: '60%'
23. },
24. onAccept: (value: TextPickerResult) => {
25. // 设置select为按下确定按钮时候的选中项index，这样当弹窗再次弹出时显示选中的是上一次确定的选项
26. this.select = value.index;
27. console.info(this.select + '');
28. // 点击确定后，被选到的文本数据展示到页面
29. this.v = value.value as string;
30. console.info("TextPickerDialog:onAccept()" + JSON.stringify(value));
31. }
32. });
33. })
34. }.width('100%')
35. }.height('100%')
36. }
37. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163630.94015004221101136429138415223982:50001231000000:2800:A87C91FAB5BDF451CBF5D089537C818B0E801DBDA09EAB26F7EDE81EEA82F9B3.png)

### 示例6（设置弹窗背板）

该示例通过backgroundColor、backgroundBlurStyle和shadow设置弹窗背板。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextPickerDialogExample {
5. private select: number | number[] = 0;
6. private fruits: string[] = ['apple1', 'orange2', 'peach3', 'grape4', 'banana5'];
7. @State v: string = '';

9. build() {
10. Row() {
11. Column() {
12. Button("TextPickerDialog:" + this.v)
13. .margin(20)
14. .onClick(() => {
15. this.getUIContext().showTextPickerDialog({
16. range: this.fruits,
17. selected: this.select,
18. backgroundColor: 'rgb(204, 226, 251)',
19. backgroundBlurStyle: BlurStyle.NONE,
20. shadow: ShadowStyle.OUTER_FLOATING_SM,
21. onAccept: (value: TextPickerResult) => {
22. // 设置select为按下确定按钮时候的选中项index，这样当弹窗再次弹出时显示选中的是上一次确定的选项
23. this.select = value.index;
24. console.info(this.select + '');
25. // 点击确定后，被选到的文本数据展示到页面
26. this.v = value.value as string;
27. console.info("TextPickerDialog:onAccept()" + JSON.stringify(value));
28. }
29. });
30. })
31. }.width('100%')
32. }.height('100%')
33. }
34. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163630.36351868730310970406250576950505:50001231000000:2800:36EF53ED30F99B9F53C86221593F0DCF35779554F40814B4AAEFA5FD8A24D74C.png)

### 示例7（设置循环滚动）

该示例通过配置canLoop设置是否循环滚动。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextPickerDialogExample {
5. private select: number | number[] = 0;
6. private fruits: string[] = ['apple1', 'orange2', 'peach3', 'grape4', 'banana5'];
7. @State v: string = '';

9. build() {
10. Row() {
11. Column() {
12. Button("TextPickerDialog:" + this.v)
13. .margin(20)
14. .onClick(() => {
15. this.getUIContext().showTextPickerDialog({
16. range: this.fruits,
17. selected: this.select,
18. value: this.v,
19. canLoop: false,
20. onAccept: (value: TextPickerResult) => {
21. // 设置select为按下确定按钮时候的选中项index，这样当弹窗再次弹出时显示选中的是上一次确定的选项
22. this.select = value.index;
23. console.info(this.select + '');
24. // 点击确定后，被选到的文本数据展示到页面
25. this.v = value.value as string;
26. console.info("TextPickerDialog:onAccept()" + JSON.stringify(value));
27. }
28. });
29. })
30. }.width('100%')
31. }.height('100%')
32. }
33. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163630.91005163168662784669606476460212:50001231000000:2800:619CAEFBE44AC391B8D628AA0204BF60E632AD5B57262CA6E24F94A6CC8B6BFC.gif)

### 示例8（设置选中项的背景样式）

该示例通过selectedBackgroundStyle属性设置文本选择器选中项的背景样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TextPickerExample {
5. private showText1: string [] = ['Text1', 'Text1', 'Text1', 'Text1']
6. build() {
7. Column() {
8. Row() {
9. Button("TextPickerDialog")
10. .margin(20)
11. .onClick(() => {
12. this.getUIContext().showTextPickerDialog({
13. range: this.showText1,
14. selectedBackgroundStyle: {
15. borderRadius: {
16. topLeft:15,
17. topRight:15,
18. bottomLeft:15,
19. bottomRight:15
20. },
21. color: "FFC3C3C3"
22. }
23. })
24. })
25. }
26. }.height('100%')
27. }
28. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163630.05107929969413620924283198126742:50001231000000:2800:95AF380BFE8D2BAFDD28E87B8EAB8A15758AD612FFA6DA8C2C50A42A9B20EDEF.gif)

### 示例9（自定义背景模糊效果参数）

从API version 19开始，该示例通过配置[backgroundBlurStyleOptions](ts-methods-textpicker-dialog.md#textpickerdialogoptions对象说明)，实现自定义背景模糊效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct TextPickerExample {
4. private showText1: string [] = ['Text1', 'Text1', 'Text1', 'Text1']

6. build() {
7. Stack({ alignContent: Alignment.Top }) {
8. Image($r('app.media.bg'))
9. Column() {
10. Button("TextPickerDialog")
11. .margin(20)
12. .onClick(() => {
13. this.getUIContext().showTextPickerDialog({
14. range: this.showText1,
15. backgroundColor: undefined,
16. backgroundBlurStyle: BlurStyle.Thin,
17. backgroundBlurStyleOptions: {
18. colorMode: ThemeColorMode.LIGHT,
19. adaptiveColor: AdaptiveColor.AVERAGE,
20. scale: 1,
21. blurOptions: { grayscale: [20, 20] },
22. },
23. })
24. })
25. }.width('100%')
26. }
27. }
28. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163631.90775944363252466510271558774287:50001231000000:2800:7DECA68F8FF575B50D410FF199CB3E6CBB121FA1D38D886E921B9E7DDF2889E4.png)

### 示例10（自定义背景效果参数）

从API version 19开始，该示例通过配置[backgroundEffect](ts-methods-textpicker-dialog.md#textpickerdialogoptions对象说明)，实现自定义背景效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct TextPickerExample {
4. private showText1: string [] = ['Text1', 'Text1', 'Text1', 'Text1']

6. build() {
7. Stack({ alignContent: Alignment.Top }) {
8. Image($r('app.media.bg'))
9. Column() {
10. Button("TextPickerDialog")
11. .margin(20)
12. .onClick(() => {
13. this.getUIContext().showTextPickerDialog({
14. range: this.showText1,
15. backgroundColor: undefined,
16. backgroundBlurStyle: BlurStyle.Thin,
17. backgroundEffect: {
18. radius: 60,
19. saturation: 0,
20. brightness: 1,
21. color: Color.White,
22. blurOptions: { grayscale: [20, 20] }
23. },
24. })
25. })
26. }.width('100%')
27. }
28. }
29. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163631.60967362250821536033328923623886:50001231000000:2800:3C94EB164A6AD6F111F8C6B5C907E801B3AAC615EBF641AFB280B2CF108BE849.png)
