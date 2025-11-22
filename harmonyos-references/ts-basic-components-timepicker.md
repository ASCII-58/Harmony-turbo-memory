---
title: TimePicker-按钮与选择-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-timepicker
generated: '2025-10-18 05:45:14'
---

滑动选择时间的组件。

说明

- 该组件从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 该组件不建议开发者在动效过程中修改属性数据。
- 最大显示行数在横、竖屏模式下存在差异。竖屏时默认为5行，横屏时依赖系统配置，未配置时默认显示为3行。可通过如下参数查看具体配置值$r('sys.float.ohos_id_picker_show_count_landscape')。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 接口

支持设备PhonePC/2in1TabletTVWearable

TimePicker(options?: TimePickerOptions)

创建滑动选择器，默认使用24小时的时间区间。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [TimePickerOptions](ts-basic-components-timepicker.md#timepickeroptions对象说明) | 否 | 配置时间选择组件的参数。 |

## TimePickerOptions对象说明

支持设备PhonePC/2in1TabletTVWearable

时间选择器组件的参数说明。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| selected | Date | 否 | 是 | 设置选中项的时间。  默认值：当前系统时间  从API version 10开始，该参数支持[$$](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-two-way-sync)双向绑定变量。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| format11+ | [TimePickerFormat](ts-basic-components-timepicker.md#timepickerformat11枚举说明) | 否 | 是 | 指定需要显示的TimePicker的格式。  默认值：TimePickerFormat.HOUR_MINUTE  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| start18+ | Date | 否 | 是 | 指定时间选择组件的起始时间。  默认值：Date(0, 0, 0, 0, 0, 0)  **说明：**  1. 仅设置的小时和分钟生效。  2. 设置了start且为非默认值的场景下，loop不生效。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| end18+ | Date | 否 | 是 | 指定时间选择组件的结束时间。  默认值：Date(0, 0, 0, 23, 59, 59)  **说明：**  1. 仅设置的小时和分钟生效。  2. 设置了end且为非默认值的场景下，loop不生效。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |

说明

- 在TimePicker组件滑动过程中修改TimePickerOptions中的属性，会导致这些属性无法生效。
- Date对象用于处理日期和时间，使用方式如下。

**方式1：** new Date()

获取系统当前日期和时间。

**方式2：** new Date(value: number | string)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | string | 是 | 设置日期格式。  number：毫秒，自1970年1月1日 00:00:00以来的毫秒数。  string：时间格式的字符串，如‘2025-02-20 08:00:00’或‘2025-02-20T08:00:00’。 |

**方式3：** new Date(year: number, monthIndex: number, date?: number, hours?: number, minutes?: number, seconds?: number, ms?: number)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| year | number | 是 | 设置年份，例如2025。 |
| monthIndex | number | 是 | 设置月份索引，例如2，代表3月份。 |
| date | number | 否 | 设置日期，例如10。（如果设置hours，则date不能省略） |
| hours | number | 否 | 设置小时，例如15。（如果设置minutes，则hours不能省略） |
| minutes | number | 否 | 设置分钟，例如20。（如果设置seconds，则minutes不能省略） |
| seconds | number | 否 | 设置秒，例如20。（如果设置ms，则seconds不能省略） |
| ms | number | 否 | 设置毫秒，例如10。 |

**起始时间和结束时间的异常情形说明：**

| 异常情形 | 对应结果 |
| --- | --- |
| 起始时间晚于结束时间。 | 起始时间、结束时间都为默认值。 |
| 选中时间早于起始时间。 | 选中时间为起始时间。 |
| 选中时间晚于结束时间。 | 选中时间为结束时间。 |
| 起始时间晚于当前系统时间，选中时间未设置。 | 选中时间为起始时间。 |
| 结束时间早于当前系统时间，选中时间未设置。 | 选中时间为结束时间。 |
| 时间格式不符合规范，如'01:61:61'。 | 取默认值。 |

## TimePickerFormat11+枚举说明

支持设备PhonePC/2in1TabletTVWearable

时间选择器的数据格式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HOUR_MINUTE | - | 按照小时和分钟进行显示。 |
| HOUR_MINUTE_SECOND | - | 按照小时、分钟和秒进行显示。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### useMilitaryTime

支持设备PhonePC/2in1TabletTVWearable

useMilitaryTime(value: boolean)

设置时间是否以24小时制展示，默认以12小时制展示。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 时间是否以24小时制展示。  - true：时间以24小时制展示。  - false：时间以12小时制展示。  默认值：false |

### useMilitaryTime18+

支持设备PhonePC/2in1TabletTVWearable

useMilitaryTime(isMilitaryTime: Optional<boolean>)

设置展示时间是否为24小时制，默认展示时间为12小时制。与[useMilitaryTime](ts-basic-components-timepicker.md#usemilitarytime)相比，isMilitaryTime参数新增了对undefined类型的支持。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isMilitaryTime | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<boolean> | 是 | 展示时间是否为24小时制。  - true：展示时间为24小时制。  - false：展示时间为12小时制。  默认值：false  当isMilitaryTime的值为undefined时，使用默认值。 |

### disappearTextStyle10+

支持设备PhonePC/2in1TabletTVWearable

disappearTextStyle(value: PickerTextStyle)

设置边缘项（以选中项为基准向上或向下的第二项）的文本颜色、字号、字体粗细。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [PickerTextStyle](ts-picker-common.md#pickertextstyle对象说明) | 是 | 边缘项的文本颜色、字号和字体粗细。  默认值：  {  color: '#ff182431',  font: {  size: '14fp',  weight: FontWeight.Regular  }  } |

说明

若选中项向上或向下的可视项数低于两项则无对应边缘项。

### disappearTextStyle18+

支持设备PhonePC/2in1TabletTVWearable

disappearTextStyle(style: Optional<PickerTextStyle>)

设置边缘项（以选中项为基准向上或向下的第二项）的文本颜色、字号、字体粗细。与[disappearTextStyle10+](ts-basic-components-timepicker.md#disappeartextstyle10)相比，style参数新增了对undefined类型的支持。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[PickerTextStyle](ts-picker-common.md#pickertextstyle对象说明)> | 是 | 边缘项的文本颜色、字号、字体粗细。  默认值：  {  color: '#ff182431',  font: {  size: '14fp',  weight: FontWeight.Regular  }  }  当style的值为undefined时，使用默认值。 |

说明

若选中项向上或向下的可视项数低于两项则无对应边缘项。

### textStyle10+

支持设备PhonePC/2in1TabletTVWearable

textStyle(value: PickerTextStyle)

设置待选项（以选中项为基准向上或向下的第一项）的文本颜色、字号、字体粗细。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [PickerTextStyle](ts-picker-common.md#pickertextstyle对象说明) | 是 | 待选项的文本颜色、字号、字体粗细。  默认值：  {  color: '#ff182431',  font: {  size: '16fp',  weight: FontWeight.Regular  }  } |

说明

若选中项向上或向下可视项数低于一项则无对应待选项。

### textStyle18+

支持设备PhonePC/2in1TabletTVWearable

textStyle(style: Optional<PickerTextStyle>)

设置待选项（以选中项为基准向上或向下的第一项）的文本颜色、字号、字体粗细。与[textStyle10+](ts-basic-components-timepicker.md#textstyle10)相比，style参数新增了对undefined类型的支持。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[PickerTextStyle](ts-picker-common.md#pickertextstyle对象说明)> | 是 | 待选项的文本颜色、字号、字体粗细。  默认值：  {  color: '#ff182431',  font: {  size: '16fp',  weight: FontWeight.Regular  }  }  当style的值为undefined时，使用默认值。 |

说明

若选中项向上或向下可视项数低于一项则无对应待选项。

### selectedTextStyle10+

支持设备PhonePC/2in1TabletTVWearable

selectedTextStyle(value: PickerTextStyle)

设置选中项的文本颜色、字号和字体粗细。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该属性在Wearable设备上使用无效果，在其他设备中可正常生效。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [PickerTextStyle](ts-picker-common.md#pickertextstyle对象说明) | 是 | 选中项的文本颜色、字号、字体粗细。  默认值：  {  color: '#ff007dff',  font: {  size: '20fp',  weight: FontWeight.Medium  }  } |

### selectedTextStyle18+

支持设备PhonePC/2in1TabletTVWearable

selectedTextStyle(style: Optional<PickerTextStyle>)

设置选中项的文本颜色、字号及字体粗细。与[selectedTextStyle10+](ts-basic-components-timepicker.md#selectedtextstyle10)相比，style参数新增了对undefined类型的支持

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该属性在Wearable设备上使用无效果，在其他设备中可正常生效。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[PickerTextStyle](ts-picker-common.md#pickertextstyle对象说明)> | 是 | 选中项的文本颜色、字号、字体粗细。  默认值：  {  color: '#ff007dff',  font: {  size: '20fp',  weight: FontWeight.Medium  }  }  当style的值为undefined时，使用默认值。 |

### loop11+

支持设备PhonePC/2in1TabletTVWearable

loop(value: boolean)

设置是否启用循环模式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否启用循环模式。  - true：启用循环模式。  - false：不启用循环模式。  默认值：true |

### loop18+

支持设备PhonePC/2in1TabletTVWearable

loop(isLoop: Optional<boolean>)

设置是否启用循环模式。与[loop11+](ts-basic-components-timepicker.md#loop11)相比，isLoop参数新增了对undefined类型的支持。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isLoop | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<boolean> | 是 | 是否启用循环模式。  - true：启用循环模式。  - false：不启用循环模式。  默认值：true  当isLoop的值为undefined时，使用默认值。 |

### dateTimeOptions12+

支持设备PhonePC/2in1TabletTVWearable

dateTimeOptions(value: DateTimeOptions)

设置时分秒是否显示前导0。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [DateTimeOptions](ts-basic-components-timepicker.md#datetimeoptions12对象说明) | 是 | 设置时分秒是否显示前导0。  默认值：  hour: 24小时制默认为"2-digit"，设置hour是否按照2位数字显示，如果实际数值小于10，则会补充前导0并显示，即为"0X"；12小时制默认为"numeric"，即没有前导0。  minute: 默认为"2-digit"，设置minute是否按照2位数字显示，如果实际数值小于10，则会补充前导0并显示，即为"0X"。  second: 默认为"2-digit"，设置second是否按照2位数字显示，如果实际数值小于10，则会补充前导0并显示，即为"0X"。  当hour、minute、second的值设置为undefined时，显示效果与其默认值规则一致。 |

### dateTimeOptions18+

支持设备PhonePC/2in1TabletTVWearable

dateTimeOptions(timeFormat: Optional<DateTimeOptions>)

设置时分秒是否显示前导0。与[dateTimeOptions12+](ts-basic-components-timepicker.md#datetimeoptions12)相比，timeFormat参数新增了对undefined类型的支持。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| timeFormat | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[DateTimeOptions](ts-basic-components-timepicker.md#datetimeoptions12对象说明)> | 是 | 设置时分秒是否显示前导0，目前只支持设置hour、minute和second参数。  默认值：  hour: 24小时制默认为"2-digit"，设置hour是否按照2位数字显示，如果实际数值小于10，则会补充前导0并显示，即为"0X"；12小时制默认为"numeric"，即没有前导0。  minute: 默认为"2-digit"，设置minute是否按照2位数字显示，如果实际数值小于10，则会补充前导0并显示，即为"0X"。  second: 默认为"2-digit"，设置second是否按照2位数字显示，如果实际数值小于10，则会补充前导0并显示，即为"0X"。  当hour、minute、second的值设置为undefined时，显示效果与其默认值规则一致。 |

### enableHapticFeedback12+

支持设备PhonePC/2in1TabletTVWearable

enableHapticFeedback(enable: boolean)

设置是否支持触控反馈。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 设置是否开启触控反馈。  - true：开启触控反馈。  - false：不开启触控反馈。  默认值：true  设置为true后，其生效情况取决于系统的硬件是否支持。 |

说明

开启触控反馈时，需要在工程的src/main/module.json5文件的"module"内配置requestPermissions字段开启振动权限，配置如下：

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

### enableHapticFeedback18+

支持设备PhonePC/2in1TabletTVWearable

enableHapticFeedback(enable: Optional<boolean>)

设置是否支持触控反馈。与[enableHapticFeedback12+](ts-basic-components-timepicker.md#enablehapticfeedback12)相比，enable参数新增了对undefined类型的支持。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<boolean> | 是 | 设置是否开启触控反馈。  - true：开启触控反馈。  - false：不开启触控反馈。  默认值：true  当enable的值为undefined时，使用默认值。  设置为true后，其生效情况取决于系统的硬件是否支持。 |

说明

开启触控反馈时，需要在工程的src/main/module.json5文件的"module"内配置requestPermissions字段开启振动权限，配置如下：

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

### enableCascade18+

支持设备PhonePC/2in1TabletTVWearable

enableCascade(enabled: boolean)

设置上午和下午的标识是否根据小时数自动切换，仅在useMilitaryTime设置为false时生效。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 上午和下午的标识是否根据小时数自动切换，仅在useMilitaryTime设置为false时生效。  - true：自动切换。  - false：不自动切换。  默认值：false  当enabled设置为true时，仅在loop参数同时为true时生效。 |

### digitalCrownSensitivity18+

支持设备PhonePC/2in1TabletTVWearable

digitalCrownSensitivity(sensitivity: Optional<CrownSensitivity>)

设置表冠灵敏度。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sensitivity | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[CrownSensitivity](ts-appendix-enums.md#crownsensitivity18)> | 是 | 表冠响应灵敏度。  默认值：CrownSensitivity.MEDIUM，表示响应速度适中。 |

说明

用于圆形屏幕的穿戴设备。组件响应[表冠事件](ts-universal-events-crown.md)，需要先获取焦点。

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](ts-component-general-events.md)外，还支持以下事件：

### onChange

支持设备PhonePC/2in1TabletTVWearable

onChange(callback: (value: TimePickerResult ) => void)

滑动TimePicker后，时间选项归位至选中项位置时，触发该回调。不能通过双向绑定的状态变量触发。

回调会在滑动动画结束后触发，如果需要快速获取索引值变化，建议使用[onEnterSelectedArea](ts-basic-components-timepicker.md#onenterselectedarea18)接口。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [TimePickerResult](ts-basic-components-timepicker.md#timepickerresult对象说明) | 是 | 24小时制时间。 |

### onChange18+

支持设备PhonePC/2in1TabletTVWearable

onChange(callback: Optional<OnTimePickerChangeCallback>)

滑动TimePicker后，时间选项归位至选中项位置时，触发该回调。不能通过双向绑定的状态变量触发。与[onChange](ts-basic-components-timepicker.md#onchange)相比，callback参数新增了对undefined类型的支持。

回调会在滑动动画结束后触发，如果需要快速获取索引值变化，建议使用[onEnterSelectedArea](ts-basic-components-timepicker.md#onenterselectedarea18)接口。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[OnTimePickerChangeCallback](ts-basic-components-timepicker.md#ontimepickerchangecallback18)> | 是 | 选择时间时触发该回调。  当callback的值为undefined时，不使用回调函数。 |

### onEnterSelectedArea18+

支持设备PhonePC/2in1TabletTVWearable

onEnterSelectedArea(callback: Callback<TimePickerResult>)

滑动TimePicker过程中，选项进入分割线区域内，触发该回调。

与[onChange](ts-basic-components-timepicker.md#onchange)事件的差别在于，该事件的触发时机早于[onChange](ts-basic-components-timepicker.md#onchange)事件，当当前滑动列滑动距离超过选中项高度的一半时，选项此时已经进入分割线区域内，会触发该事件。当[enableCascade](ts-basic-components-timepicker.md#enablecascade18)设置为true时，由于上午/下午列与小时列存在联动关系，不建议使用该回调。该回调标识的是滑动过程中选项进入分割线区域内的节点，而联动变化的选项并不涉及滑动，因此，回调的返回值中，仅当前滑动列的值会正常变化，其余未滑动列的值保持不变。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[TimePickerResult](ts-basic-components-timepicker.md#timepickerresult对象说明)> | 是 | 滑动TimePicker过程中，选项进入分割线区域时触发的回调。 |

## DateTimeOptions12+对象说明

支持设备PhonePC/2in1TabletTVWearable

type DateTimeOptions = DateTimeOptions

时间、日期格式化时可设置的配置项。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [DateTimeOptions](js-apis-intl.md#datetimeoptionsdeprecated) | 创建时间、日期格式化对象时可设置的配置项。 |

## OnTimePickerChangeCallback18+

支持设备PhonePC/2in1TabletTVWearable

type OnTimePickerChangeCallback = (result: TimePickerResult) => void

选择时间时触发该事件。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| result | [TimePickerResult](ts-basic-components-timepicker.md#timepickerresult对象说明) | 是 | 24小时制时间。 |

## TimePickerResult对象说明

支持设备PhonePC/2in1TabletTVWearable

返回24小时制时间。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| hour | number | 否 | 否 | 选中时间的时。  取值范围：[0-23] |
| minute | number | 否 | 否 | 选中时间的分。  取值范围：[0-59] |
| second11+ | number | 否 | 否 | 选中时间的秒。  取值范围：[0-59] |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置文本样式）

该示例通过配置[disappearTextStyle](ts-basic-components-timepicker.md#disappeartextstyle10)、[textStyle](ts-basic-components-timepicker.md#textstyle10)和[selectedTextStyle](ts-basic-components-timepicker.md#selectedtextstyle10)实现文本选择器中的文本样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TimePickerExample {
5. private selectedTime: Date = new Date('2022-07-22T08:00:00');

7. build() {
8. TimePicker({
9. selected: this.selectedTime
10. })
11. .disappearTextStyle({ color: '#004aaf', font: { size: 24, weight: FontWeight.Lighter } })
12. .textStyle({ color: Color.Black, font: { size: 26, weight: FontWeight.Normal } })
13. .selectedTextStyle({ color: Color.Blue, font: { size: 30, weight: FontWeight.Bolder } })
14. .onChange((value: TimePickerResult) => {
15. if (value.hour >= 0) {
16. this.selectedTime.setHours(value.hour, value.minute);
17. console.info('select current date is: ' + JSON.stringify(value));
18. }
19. })
20. }
21. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163638.19259306847734237952473840660800:50001231000000:2800:E864DFAE56CB4C886676943892101A8734987FC8F8EF9729B876FBC67F6C3F74.png)

### 示例2（切换小时制）

该示例通过配置useMilitaryTime实现12小时制、24小时制的切换。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TimePickerExample {
5. @State isMilitaryTime: boolean = false;
6. private selectedTime: Date = new Date('2022-07-22T08:00:00');

8. build() {
9. Column() {
10. Button('切换12小时制/24小时制')
11. .margin(30)
12. .onClick(() => {
13. this.isMilitaryTime = !this.isMilitaryTime;
14. })

16. TimePicker({
17. selected: this.selectedTime
18. })
19. .useMilitaryTime(this.isMilitaryTime)
20. .onChange((value: TimePickerResult) => {
21. if (value.hour >= 0) {
22. this.selectedTime.setHours(value.hour, value.minute);
23. console.info('select current time is: ' + JSON.stringify(value));
24. }
25. })
26. .onEnterSelectedArea((value: TimePickerResult) => {
27. console.info('item enter selected area, time is: ' + JSON.stringify(value));
28. })
29. }.width('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163638.41321249618773272238574820757172:50001231000000:2800:128B32C8249AA3EDC40C577C5290231B5AE824F6C29C590C900B90806072AD72.gif)

### 示例3（设置时间格式）

该示例使用format和dateTimeOptions设置TimePicker时间格式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TimePickerExample {
5. private selectedTime: Date = new Date('2022-07-22T08:00:00');

7. build() {
8. Column() {
9. TimePicker({
10. selected: this.selectedTime,
11. format: TimePickerFormat.HOUR_MINUTE_SECOND
12. })
13. .dateTimeOptions({ hour: "numeric", minute: "2-digit", second: "2-digit" })
14. .onChange((value: TimePickerResult) => {
15. if (value.hour >= 0) {
16. this.selectedTime.setHours(value.hour, value.minute);
17. console.info('select current date is: ' + JSON.stringify(value));
18. }
19. })
20. }.width('100%')
21. }
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163638.22183917558701824839783541682302:50001231000000:2800:F23320C62C1E09FDD20568FDE7ACDEA9DAEF632273C644C5AEEE5C7D5FBB0181.gif)

### 示例4（设置循环滚动）

该示例通过配置[loop](ts-basic-components-timepicker.md#loop11)设置TimePicker是否循环滚动。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TimePickerExample {
5. @State isLoop: boolean = true;
6. @State selectedTime: Date = new Date('2022-07-22T12:00:00');

8. build() {
9. Column() {
10. TimePicker({
11. selected: this.selectedTime
12. })
13. .loop(this.isLoop)
14. .onChange((value: TimePickerResult) => {
15. if (value.hour >= 0) {
16. this.selectedTime.setHours(value.hour, value.minute);
17. console.info('select current date is: ' + JSON.stringify(value));
18. }
19. })

21. Row() {
22. Text('循环滚动').fontSize(20)

24. Toggle({ type: ToggleType.Switch, isOn: true })
25. .onChange((isOn: boolean) => {
26. this.isLoop = isOn;
27. })
28. }.position({ x: '60%', y: '40%' })

30. }.width('100%')
31. }
32. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163638.34932005872396931533440381671948:50001231000000:2800:7D396F46BC2E9634AB7383273315CAF85C5EE3A12CFE830E497A86B611D26BE3.gif)

### 示例5（设置时间选择组件的起始时间）

该示例设置TimePicker的起始时间。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TimePickerExample {
5. private selectedTime: Date = new Date('2022-07-22T08:50:00');

7. build() {
8. Column() {
9. TimePicker({
10. selected: this.selectedTime,
11. format: TimePickerFormat.HOUR_MINUTE_SECOND,
12. start: new Date('2022-07-22T08:30:00')
13. })
14. .dateTimeOptions({ hour: "numeric", minute: "2-digit", second: "2-digit" })
15. .onChange((value: TimePickerResult) => {
16. if (value.hour >= 0) {
17. this.selectedTime.setHours(value.hour, value.minute);
18. console.info('select current date is: ' + JSON.stringify(value));
19. }
20. })
21. }.width('100%')
22. }
23. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163638.83970850335047575253114301203598:50001231000000:2800:75919FE97B3990D9E80A24383B675943949F85F0EF8AEB39774FB2439C287E17.png)

### 示例6（设置时间选择组件的结束时间）

该示例设置TimePicker的结束时间。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TimePickerExample {
5. private selectedTime: Date = new Date('2022-07-22T08:50:00');

7. build() {
8. Column() {
9. TimePicker({
10. selected: this.selectedTime,
11. format: TimePickerFormat.HOUR_MINUTE_SECOND,
12. end: new Date('2022-07-22T15:20:00'),
13. })
14. .dateTimeOptions({ hour: "numeric", minute: "2-digit", second: "2-digit" })
15. .onChange((value: TimePickerResult) => {
16. if (value.hour >= 0) {
17. this.selectedTime.setHours(value.hour, value.minute);
18. console.info('select current date is: ' + JSON.stringify(value));
19. }
20. })
21. }.width('100%')
22. }
23. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163638.27869606947015406780339816323933:50001231000000:2800:780EC89A5E83E616A2475CFEAACFDE112467455C6C0F8BE4C51F3957BAC50999.png)

### 示例7（设置上午下午跟随时间联动）

该示例通过配置[enableCascade](ts-basic-components-timepicker.md#enablecascade18)、[loop](ts-basic-components-timepicker.md#loop11)实现12小时制时上午下午跟随时间联动。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct TimePickerExample {
5. private selectedTime: Date = new Date('2022-07-22T08:00:00');

7. build() {
8. Column() {
9. TimePicker({
10. selected: this.selectedTime,
11. })
12. .enableCascade(true)
13. .loop(true)
14. .onChange((value: TimePickerResult) => {
15. if (value.hour >= 0) {
16. this.selectedTime.setHours(value.hour, value.minute);
17. console.info('select current date is: ' + JSON.stringify(value));
18. }
19. })
20. }.width('100%')
21. }
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163638.45354708560816607956614436437754:50001231000000:2800:73DEEB162E3C581C5B91336454E54A1C64A1F4B3D6F0FB3205F4CE280C40AD8A.gif)
