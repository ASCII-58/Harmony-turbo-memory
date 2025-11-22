---
title: 拖拽事件-交互响应事件-通用事件-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-events-drag-drop
generated: '2025-10-18 04:26:01'
---

拖拽事件是指在用户界面中，当用户拖动某个对象（如文件、控件或元素）时触发的一系列事件。这些事件允许开发者自定义拖拽行为，实现诸如拖放、调整位置等功能。

说明

从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

应用本身预置的资源文件（即应用在安装前的HAP包中已经存在的资源文件）仅支持本地应用内拖拽。

ArkUI框架对以下组件实现了默认的拖拽能力，支持对数据的拖出或拖入响应。开发者也可以通过实现通用拖拽事件来自定义拖拽能力。

- 默认支持拖出能力的组件（可从组件上拖出数据）：[Search](ts-basic-components-search.md)、[TextInput](ts-basic-components-textinput.md)、[TextArea](ts-basic-components-textarea.md)、[RichEditor](ts-basic-components-richeditor.md)、[Text](ts-basic-components-text.md)、[Image](ts-basic-components-image.md)、[Hyperlink](ts-container-hyperlink.md)，开发者可通过设置这些组件的[draggable](ts-universal-attributes-drag-drop.md#draggable)属性来控制对默认拖拽能力的使用。
- 默认支持拖入能力的组件（目标组件可响应拖入数据）：[Search](ts-basic-components-search.md)、[TextInput](ts-basic-components-textinput.md)、[TextArea](ts-basic-components-textarea.md)、[RichEditor](ts-basic-components-richeditor.md)，开发者可通过设置这些组件的[allowDrop](ts-universal-attributes-drag-drop.md#allowdrop)属性为null来禁用对默认拖入能力的支持。

其他组件需要开发者将[draggable](ts-universal-attributes-drag-drop.md#draggable)属性设置为true，并在[onDragStart](ts-universal-events-drag-drop.md#ondragstart)等接口中实现数据传输相关内容，才能正确处理拖拽能力。

Text、TextInput、TextArea、Hyperlink、Image、RichEditor和Web组件的draggable属性默认为true，默认支持拖出能力。

说明

Text组件需配合[copyOption](ts-basic-components-text.md#copyoption9)一起使用，设置copyOptions为CopyOptions.InApp或者CopyOptions.LocalDevice。

## onDragStart

支持设备PhonePC/2in1TabletTVWearable

onDragStart(event: (event: DragEvent, extraParams?: string) => CustomBuilder | DragItemInfo): T

第一次拖拽此事件绑定的组件时，长按时间 >= 500ms，然后手指移动距离 >= 10vp，触发回调。

针对默认支持拖拽能力的组件，如果开发者设置了onDragStart，优先执行onDragStart，并根据执行情况决定是否使用系统默认的拖拽能力，具体规则为：

- 如果开发者返回了自定义预览图，则不再使用系统默认的拖拽预览图；
- 如果开发者设置了拖拽数据，则不再使用系统默认填充的拖拽数据。

文本类组件[Text](ts-basic-components-text.md)、[Search](ts-basic-components-search.md)、[TextInput](ts-basic-components-textinput.md)、[TextArea](ts-basic-components-textarea.md)、[RichEditor](ts-basic-components-richeditor.md)对选中的文本内容进行拖拽时，不支持自定义预览图。当onDragStart与菜单预览一起使用或使用了默认支持拖拽能力的组件时，预览及菜单项上的自定义内容不支持拖拽。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**事件优先级：** 长按事件触发时间 < 500ms，长按事件优先拖拽事件响应，长按事件触发时间 >= 500ms，拖拽事件优先长按事件响应。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | (event: [DragEvent](ts-universal-events-drag-drop.md#dragevent7), extraParams?: string) => [CustomBuilder](ts-types.md#custombuilder8) | [DragItemInfo](ts-universal-events-drag-drop.md#dragiteminfo) | 是 | 回调函数。  **说明：**  event参数为拖拽事件的信息。  extraParams参数为拖拽事件的额外信息，需要解析为JSON格式，参考[extraParams](ts-universal-events-drag-drop.md#extraparams说明)说明。  CustomBuilder为拖拽过程中显示的组件信息，不支持全局builder。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onDragEnter

支持设备PhonePC/2in1TabletTVWearable

onDragEnter(event: (event: DragEvent, extraParams?: string) => void): T

拖拽进入组件范围内时，触发回调，当监听了[onDrop](ts-universal-events-drag-drop.md#ondrop)事件时，此事件才有效。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | (event: [DragEvent](ts-universal-events-drag-drop.md#dragevent7), extraParams?: string) => void | 是 | 回调函数。  **说明：**  event为拖拽事件信息，包括拖拽点坐标。  extraParams为拖拽事件额外信息，需要解析为Json格式，参考[extraParams](ts-universal-events-drag-drop.md#extraparams说明)说明。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onDragMove

支持设备PhonePC/2in1TabletTVWearable

onDragMove(event: (event: DragEvent, extraParams?: string) => void): T

拖拽在组件范围内移动时，触发回调，当监听了[onDrop](ts-universal-events-drag-drop.md#ondrop)事件时，此事件才有效。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | (event: [DragEvent](ts-universal-events-drag-drop.md#dragevent7), extraParams?: string) => void | 是 | 回调函数。  **说明：**  event为拖拽事件信息，包括拖拽点坐标。  extraParams为拖拽事件额外信息，需要解析为Json格式，参考[extraParams](ts-universal-events-drag-drop.md#extraparams说明)说明。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onDragLeave

支持设备PhonePC/2in1TabletTVWearable

onDragLeave(event: (event: DragEvent, extraParams?: string) => void): T

拖拽离开组件范围内时，触发回调，当监听了[onDrop](ts-universal-events-drag-drop.md#ondrop)事件时，此事件才有效。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | (event: [DragEvent](ts-universal-events-drag-drop.md#dragevent7), extraParams?: string) => void | 是 | 回调函数。  **说明：**  event为拖拽事件信息，包括拖拽点坐标。  extraParams为拖拽事件额外信息，需要解析为Json格式，参考[extraParams](ts-universal-events-drag-drop.md#extraparams说明)说明。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onDrop

支持设备PhonePC/2in1TabletTVWearable

onDrop(event: (event: DragEvent, extraParams?: string) => void): T

绑定此事件的组件可作为释放目标。当在本组件范围内停止拖放行为时，将触发回调。如果开发者未在onDrop中主动调用event.setResult()来设置拖拽接收的结果，对于系统支持的默认可拖入组件，处理结果将以系统实际处理的数据为准。对于其他组件，系统将默认视为数据接收成功。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | (event: [DragEvent](ts-universal-events-drag-drop.md#dragevent7), extraParams?: string) => void | 是 | 回调函数。  **说明：**  event为拖拽事件信息，包括拖拽点坐标。  extraParams为拖拽事件额外信息，需要解析为Json格式，参考[extraParams](ts-universal-events-drag-drop.md#extraparams说明)说明。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onDrop15+

支持设备PhonePC/2in1TabletTVWearable

onDrop(eventCallback: OnDragEventCallback, dropOptions?: DropOptions): T

绑定此事件的组件可作为拖拽释放目标，当在本组件范围内停止拖拽行为时，触发回调。如果开发者没有在onDrop中主动调用event.setResult()设置拖拽接收的结果，若拖拽组件为系统支持默认拖入的组件，以系统实际处理数据结果为准，其它组件则系统按照数据接收成功处理。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| eventCallback | [OnDragEventCallback](ts-universal-events-drag-drop.md#ondrageventcallback15) | 是 | 回调函数。 |
| dropOptions | [DropOptions](ts-universal-events-drag-drop.md#dropoptions15) | 否 | 落入过程的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onDragEnd10+

支持设备PhonePC/2in1TabletTVWearable

onDragEnd(event: (event: DragEvent, extraParams?: string) => void): T

绑定此事件的组件触发的拖拽结束后，触发回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | (event: [DragEvent](ts-universal-events-drag-drop.md#dragevent7), extraParams?: string) => void | 是 | 回调函数。  **说明：**  event为拖拽事件信息，在onDragEnd调用中不包括拖拽点坐标。  extraParams为拖拽事件额外信息，需要解析为Json格式，参考[extraParams](ts-universal-events-drag-drop.md#extraparams说明)说明。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## onPreDrag12+

支持设备PhonePC/2in1TabletTVWearable

onPreDrag(callback: Callback<PreDragStatus>): T

绑定此事件的组件，当处于手势拖拽发起前的不同阶段时，触发回调。此接口不支持在鼠标拖拽中触发。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[PreDragStatus](ts-universal-events-drag-drop.md#predragstatus12枚举说明)> | 是 | 回调函数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

- 从API version 20开始，该接口支持在[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)中调用。

## onDragSpringLoading20+

支持设备PhonePC/2in1TabletTVWearable

onDragSpringLoading(callback: Callback<SpringLoadingContext> | null, configuration?: DragSpringLoadingConfiguration): T

绑定此事件的组件可作为具有悬停检测功能的拖拽响应目标。当拖拽对象悬停在目标上时，触发回调通知。此时只有一个目标可以成为响应方，并且子组件始终具有更高的响应优先级。

关于悬停检测的触发机制及详细使用方法，请参考开发指南[支持悬停检测](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-common-events-drag-event#支持悬停检测)。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | Callback<[SpringLoadingContext](ts-universal-events-drag-drop.md#springloadingcontext20)> | null | 是 | 悬停检测回调函数，当值为null时禁用悬停检测。 |
| configuration | [DragSpringLoadingConfiguration](js-apis-arkui-dragcontroller.md#dragspringloadingconfiguration20) | 否 | 悬停检测配置信息，为undefined时取[DragSpringLoadingConfiguration](js-apis-arkui-dragcontroller.md#dragspringloadingconfiguration20)默认值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## DragItemInfo

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| pixelMap | [PixelMap](arkts-apis-image-pixelmap.md) | 否 | 是 | 设置拖拽过程中显示的图片。 |
| builder | [CustomBuilder](ts-types.md#custombuilder8) | 否 | 是 | 拖拽过程中显示自定义组件，如果设置了pixelMap，则忽略此值。  **说明：**  不支持全局builder。如果builder中使用了[Image](ts-basic-components-image.md)组件，应尽量开启同步加载，即配置Image的[syncLoad](ts-basic-components-image.md#syncload8)为true。该builder只用于生成当次拖拽中显示的图片，builder的修改不会同步到当前正在拖拽的图片，对builder的修改需要在下一次拖拽时生效。 |
| extraInfo | string | 否 | 是 | 拖拽项的附加信息，用于描述拖拽项。 |

## PreviewConfiguration15+

支持设备PhonePC/2in1TabletTVWearable

配置自定义拖拽过程中的预览图样式。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| onlyForLifting | boolean | 否 | 是 | 自定义配置的预览图是否仅用于浮起。  **说明：**  默认值为false。true表示自定义预览图仅用于浮起，false表示可用于浮起和拖拽。设置为true时，如果发起长按拖拽，浮起时的预览图为自定义配置的预览图，拖拽时的预览图不使用[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)属性，优先使用开发者在[onDragStart](ts-universal-events-drag-drop.md#ondragstart)中返回的预览图，如果[onDragStart](ts-universal-events-drag-drop.md#ondragstart)中没有返回预览图则使用组件自截图。 |
| delayCreating | boolean | 否 | 是 | 组件预览builder是否在设置时加载。  默认值为false。true表示组件预览builder在设置时加载，false表示组件预览builder不在设置时加载。 |

## extraParams说明

支持设备PhonePC/2in1TabletTVWearable

用于返回组件在拖拽中需要用到的额外信息。

extraParams是Json对象转换的string字符串，可以通过Json.parse转换的Json对象获取如下属性。

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| selectedIndex | number | 当拖拽事件设在父容器的子元素时，selectedIndex表示当前被拖拽子元素是父容器第selectedIndex个子元素，selectedIndex从0开始。  仅在ListItem组件的拖拽事件中生效。 |
| insertIndex | number | 当前拖拽元素在List组件中放下时，insertIndex表示被拖拽元素插入该组件的第insertIndex个位置，insertIndex从0开始。  仅在List组件的拖拽事件中生效。 |

## DragEvent7+

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| useCustomDropAnimation10+ | boolean | 否 | 否 | 当拖拽结束时，是否禁用系统默认落位动效。  应用可将该值设定为true来禁用系统默认落位动效，并实现自己的自定义落位动效。  当不配置或设置为false时，系统默认落位动效生效，当[setResult](ts-universal-events-drag-drop.md#setresult10)设置为DRAG_SUCCESSFUL时，落位为缩小消失动效，不为DRAG_SUCCESSFUL时，则为放大消失动效。  当未禁用系统默认落位动效时，应用不应再实现自定义动效，以避免动效上的冲突。  默认值：false |
| dragBehavior10+ | [DragBehavior](ts-universal-events-drag-drop.md#dragbehavior10) | 否 | 否 | 切换复制和剪贴模式的角标显示状态。  默认值：DragBehavior.COPY。 |

### setData10+

支持设备PhonePC/2in1TabletTVWearable

setData(unifiedData: UnifiedData): void

向DragEvent中设置用于拖拽的数据。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| unifiedData | [UnifiedData](ts-universal-events-drag-drop.md#unifieddata10) | 是 | 拖拽相关的数据。 |

### getData10+

支持设备PhonePC/2in1TabletTVWearable

getData(): UnifiedData

获取拖拽相关数据。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [UnifiedData](js-apis-data-unifieddatachannel.md#unifieddata) | 从DragEvent中获取拖拽相关数据。数据获取结果请参考错误码说明。 |

**错误码：**

以下错误码的详细介绍请参见[drag-event(拖拽事件)](errorcode-drag-event.md)错误码。

| 错误码ID | 错误信息 |
| --- | --- |
| 190001 | Data not found. |
| 190002 | Data error. |

### getSummary10+

支持设备PhonePC/2in1TabletTVWearable

getSummary(): Summary

获取所拖拽数据的概要，包括数据类型及大小信息；在延迟拖拽场景下，只能获取到数据类型信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Summary](ts-universal-events-drag-drop.md#summary10) | 拖拽相关数据的概要。 |

### setResult10+

支持设备PhonePC/2in1TabletTVWearable

setResult(dragResult: DragResult): void

在DragEvent中设置拖拽结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| dragResult | [DragResult](ts-universal-events-drag-drop.md#dragresult10枚举说明) | 是 | 拖拽结果。 |

### getResult10+

支持设备PhonePC/2in1TabletTVWearable

getResult(): DragResult

获取拖拽结果。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [DragResult](ts-universal-events-drag-drop.md#dragresult10枚举说明) | 从DragEvent中获取的拖拽结果。 |

### getPreviewRect10+

支持设备PhonePC/2in1TabletTVWearable

getPreviewRect(): Rectangle

获取拖拽预览图相对于当前窗口的位置，以及预览图尺寸信息。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Rectangle](ts-universal-attributes-touch-target.md#rectangle对象说明) | 拖拽预览图相对于当前窗口的位置，以及预览图尺寸信息，单位vp，其中x和y代表预览图左上角的窗口坐标，width和height代表预览图的尺寸。 |

### getVelocityX10+

支持设备PhonePC/2in1TabletTVWearable

getVelocityX(): number

获取当前拖拽的x轴方向拖动速度。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前拖拽的x轴方向拖动速度。坐标轴原点为屏幕左上角，单位为vp，分正负方向速度，从左往右为正，反之为负。 |

### getVelocityY10+

支持设备PhonePC/2in1TabletTVWearable

getVelocityY(): number

获取当前拖拽的y轴方向拖动速度。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前拖拽的y轴方向拖动速度。坐标轴原点为屏幕左上角，单位为vp，分正负方向速度，从上往下为正，反之为负。 |

### getVelocity10+

支持设备PhonePC/2in1TabletTVWearable

getVelocity(): number

获取当前拖拽的主方向拖动速度。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前拖拽的主方向拖动速度。为xy轴方向速度的平方和的算术平方根，单位为vp。 |

### getWindowX10+

支持设备PhonePC/2in1TabletTVWearable

getWindowX(): number

获取拖拽点相对于窗口左上角的x轴坐标。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前拖拽点相对于窗口左上角的x轴坐标，单位为vp。 |

### getWindowY10+

支持设备PhonePC/2in1TabletTVWearable

getWindowY(): number

获取拖拽点相对于窗口左上角的y轴坐标。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前拖拽点相对于窗口左上角的y轴坐标，单位为vp。 |

### getDisplayX10+

支持设备PhonePC/2in1TabletTVWearable

getDisplayX(): number

获取当前拖拽点相对于屏幕左上角的x轴坐标。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前拖拽点相对于屏幕左上角的x轴坐标，单位为vp。 |

### getDisplayY10+

支持设备PhonePC/2in1TabletTVWearable

getDisplayY(): number

获取当前拖拽点相对于屏幕左上角的y轴坐标。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前拖拽点相对于屏幕左上角的y轴坐标，单位为vp。 |

### getModifierKeyState12+

支持设备PhonePC/2in1TabletTVWearable

getModifierKeyState?(keys: Array<string>): boolean

获取功能键按压状态。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keys | Array<string> | 是 | 获取功能键按压状态。报错信息请参考以下错误码。支持功能键 'Ctrl'| 'Alt' | 'Shift'。  **说明：**  此接口不支持在手写笔场景下使用。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types. 2. Parameter verification failed. |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否被按下，返回true表示被按下，返回false表示未被按下 |

### startDataLoading15+

支持设备PhonePC/2in1TabletTVWearable

startDataLoading(options: DataSyncOptions): string

异步获取拖拽数据，并通知开发者当前数据同步进度，仅支持在onDrop阶段使用。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [DataSyncOptions](ts-universal-events-drag-drop.md#datasyncoptions15) | 是 | 获取拖拽数据时的参数，包含目标路径、文件冲突选项、进度条类型等。数据传输过程中可使用[cancelDataLoading](arkts-apis-uicontext-dragcontroller.md#canceldataloading15)接口取消数据加载。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[drag-event（拖拽事件）](errorcode-drag-event.md)错误码。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 190003 | Operation not allowed for current phase. |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 拖拽数据的标识，用于区分每次拖拽。 |

### executeDropAnimation18+

支持设备PhonePC/2in1TabletTVWearable

executeDropAnimation(customDropAnimation: Callback<void>): void

设置自定义落位动效的执行函数，仅在useCustomDropAnimation为true时有效。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| customDropAnimation | [Callback<void>](js-apis-base.md#callback) | 是 | 在此回调函数中实现自定义落位动效。  **说明：**  1. 该接口仅在onDrop回调中使用有效。  2. 使用前需设置useCustomDropAnimation为true，否则该接口不生效。  3. 不要在动画callback中实现与动效无关的逻辑，避免影响执行效率。 |

### getDisplayId20+

支持设备PhonePC/2in1TabletTVWearable

getDisplayId(): number

获取当前拖拽事件发生时所在的屏幕ID，不支持在onDragEnd阶段使用。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前拖拽事件发生时所在的屏幕ID。 |

### getDragSource20+

支持设备PhonePC/2in1TabletTVWearable

getDragSource(): string

获取拖起方包名。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 拖起方的包名。 |

### isRemote20+

支持设备PhonePC/2in1TabletTVWearable

isRemote(): boolean

获取是否是跨设备拖拽，跨设备拖拽时为true。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 是否是跨设备拖拽，返回true表示是跨设备拖拽，返回false表示不是跨设备拖拽。 |

### setDataLoadParams20+

支持设备PhonePC/2in1TabletTVWearable

setDataLoadParams(dataLoadParams: DataLoadParams): void

设置起拖方延迟提供数据。使用此方法向系统提供数据加载参数，而不是直接提供完整的数据对象。当用户在目标应用程序上落入时，系统将使用此参数从起拖方请求实际数据。与[setData](ts-universal-events-drag-drop.md#setdata10)方法同时使用，以最后调用的方法为准。该接口仅在[onDragStart](ts-universal-events-drag-drop.md#ondragstart)回调中生效。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| dataLoadParams | [DataLoadParams](ts-universal-events-drag-drop.md#dataloadparams20) | 是 | 落入操作时使用的数据加载参数。 |

### getX(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getX(): number

当前拖拽点相对于窗口左上角的x轴坐标，单位为vp。从API version 10开始不再维护，建议使用[getWindowX()](ts-universal-events-drag-drop.md#getwindowx10)代替。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回当前拖拽点相对于窗口左上角的x轴坐标。  单位：vp |

### getY(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getY(): number

当前拖拽点相对于窗口左上角的y轴坐标，单位为vp。从API version 10开始不再维护，建议使用[getWindowY()](ts-universal-events-drag-drop.md#getwindowy10)代替。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回当前拖拽点相对于窗口左上角的y轴坐标。  单位：vp |

### getGlobalDisplayX20+

支持设备PhonePC/2in1TabletTVWearable

getGlobalDisplayX(): number

当前拖拽点相对于全局屏幕的左上角的X坐标。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回当前拖拽点相对于全局屏幕的左上角的X坐标。  单位：vp，取值范围：[0, +∞) |

### getGlobalDisplayY20+

支持设备PhonePC/2in1TabletTVWearable

getGlobalDisplayY(): number

当前拖拽点相对于全局屏幕的左上角的Y坐标。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回当前拖拽点相对于全局屏幕的左上角的Y坐标。  单位：vp，取值范围：[0, +∞) |

## DragResult10+枚举说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DRAG_SUCCESSFUL | 0 | 拖拽成功，在[onDrop](ts-universal-events-drag-drop.md#ondrop)中使用。 |
| DRAG_FAILED | 1 | 拖拽失败，在[onDrop](ts-universal-events-drag-drop.md#ondrop)中使用。 |
| DRAG_CANCELED | 2 | 拖拽取消，在[onDrop](ts-universal-events-drag-drop.md#ondrop)中使用。 |
| DROP_ENABLED | 3 | 组件允许落入，在[onDragEnter](ts-universal-events-drag-drop.md#ondragenter)，[onDragMove](ts-universal-events-drag-drop.md#ondragmove)，[onDragLeave](ts-universal-events-drag-drop.md#ondragleave)中使用。 |
| DROP_DISABLED | 4 | 组件不允许落入，在[onDragEnter](ts-universal-events-drag-drop.md#ondragenter)，[onDragMove](ts-universal-events-drag-drop.md#ondragmove)，[onDragLeave](ts-universal-events-drag-drop.md#ondragleave)中使用。 |

## DragBehavior10+

支持设备PhonePC/2in1TabletTVWearable

当设置[DragResult](ts-universal-events-drag-drop.md#dragresult10枚举说明)为DROP_ENABLED后，可设置DragBehavior为复制（COPY）或剪切（MOVE）。当DragBehavior为复制（COPY）时，拖拽对象的角标会显示加号；为剪切（MOVE）时，拖拽对象的角标不会显示加号。DragBehavior用来向开发者描述数据的处理方式是复制（COPY）还是剪切（MOVE），但无法最终决定对数据的实际处理方式。DragBehavior会通过onDragEnd带回给数据拖出方，发起拖拽的一方可通过DragBehavior来区分做出的是复制（COPY）还是剪切（MOVE）数据的不同行为。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| COPY | - | 指定对数据的处理方式为复制。 |
| MOVE | - | 指定对数据的处理方式为剪切。 |

## PreDragStatus12+枚举说明

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ACTION_DETECTING_STATUS | 0 | 拖拽手势启动阶段。(按下50ms时触发)  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| READY_TO_TRIGGER_DRAG_ACTION | 1 | 拖拽准备完成，可发起拖拽阶段。(按下500ms时触发)  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PREVIEW_LIFT_STARTED | 2 | 拖拽浮起动效发起阶段。(按下800ms时触发)  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PREVIEW_LIFT_FINISHED | 3 | 拖拽浮起动效结束阶段。(浮起动效完全结束时触发)  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PREVIEW_LANDING_STARTED | 4 | 拖拽落回动效发起阶段。(落回动效发起时触发)  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PREVIEW_LANDING_FINISHED | 5 | 拖拽落回动效结束阶段。(落回动效结束时触发)  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| ACTION_CANCELED_BEFORE_DRAG | 6 | 拖拽浮起落位动效中断。(已满足READY_TO_TRIGGER_DRAG_ACTION状态后，未达到动效阶段，手指抬手时触发)  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| PREPARING_FOR_DRAG_DETECTION18+ | 7 | 拖拽准备完成，可发起拖拽阶段。(按下350ms时触发)  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |

## UnifiedData10+

支持设备PhonePC/2in1TabletTVWearable

type UnifiedData = UnifiedData

拖拽相关的数据。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [UnifiedData](js-apis-data-unifieddatachannel.md#unifieddata) | 拖拽相关的数据。 |

## Summary10+

支持设备PhonePC/2in1TabletTVWearable

type Summary = Summary

拖拽相关数据的简介。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [Summary](js-apis-data-unifieddatachannel.md#summary) | 拖拽相关数据的简介。 |

## DataLoadParams20+

支持设备PhonePC/2in1TabletTVWearable

type DataLoadParams = DataLoadParams

落入操作时使用的数据加载参数。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [DataLoadParams](js-apis-data-unifieddatachannel.md#dataloadparams20) | 落入操作时使用的数据加载参数。 |

## DataSyncOptions15+

支持设备PhonePC/2in1TabletTVWearable

type DataSyncOptions = GetDataParams

作为startDataLoading的入参对象。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [GetDataParams](js-apis-data-unifieddatachannel.md#getdataparams15) | 表示从UDMF获取数据时的参数，包含目标路径、文件冲突选项、进度条类型等。 |

## OnDragEventCallback15+

支持设备PhonePC/2in1TabletTVWearable

type OnDragEventCallback = (event: DragEvent, extraParams?: string) => void

拖拽事件的回调函数。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [DragEvent](ts-universal-events-drag-drop.md#dragevent7) | 是 | event为拖拽事件信息，包括拖拽点坐标。 |
| extraParams | string | 否 | extraParams为拖拽事件额外信息，需要解析为Json格式，参考[extraParams](ts-universal-events-drag-drop.md#extraparams说明)说明。 |

## DropOptions15+

支持设备PhonePC/2in1TabletTVWearable

设置落入过程的参数。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| disableDataPrefetch | boolean | 否 | 是 | 设置拖拽是否提前获取数据。true表示不提前获取数据，false表示提前获取数据，默认值为false。  **说明：**  当使用[startDataLoading](ts-universal-events-drag-drop.md#startdataloading15)获取数据时需设置该参数为true，防止拖拽提前获取数据。 |

## DragSpringLoadingConfiguration20+

支持设备PhonePC/2in1TabletTVWearable

type DragSpringLoadingConfiguration = DragSpringLoadingConfiguration

定义拖拽的悬停检测配置参数的接口。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [DragSpringLoadingConfiguration](js-apis-arkui-dragcontroller.md#dragspringloadingconfiguration20) | 定义拖拽的悬停检测配置参数的接口。 |

## SpringLoadingContext20+

支持设备PhonePC/2in1TabletTVWearable

type SpringLoadingContext = SpringLoadingContext

定义回调上下文信息的类，用于在悬停检测回调中传递给应用程序，使其能访问拖拽状态。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [SpringLoadingContext](js-apis-arkui-dragcontroller.md#springloadingcontext20) | 定义回调上下文信息的类，用于在悬停检测回调中传递给应用程序，以便应用程序能访问拖拽状态。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置组件拖拽和落入）

示例1展示了部分组件（如Image和Text等）拖拽和可落入区域的设置。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { unifiedDataChannel, uniformTypeDescriptor } from '@kit.ArkData';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. @Entry
6. @Component
7. struct Index {
8. @State targetImage: string = '';
9. @State targetText: string = 'Drag Text';
10. @State imageWidth: number = 100;
11. @State imageHeight: number = 100;
12. @State imgState: Visibility = Visibility.Visible;
13. @State abstractContent: string = "abstract";
14. @State textContent: string = "";
15. @State backGroundColor: Color = Color.Transparent;

17. @Builder
18. pixelMapBuilder() {
19. Column() {
20. Image($r('app.media.icon'))
21. .width(120)
22. .height(120)
23. .backgroundColor(Color.Yellow)
24. }
25. }

27. getDataFromUdmfRetry(event: DragEvent, callback: (data: DragEvent) => void) {
28. try {
29. let data: UnifiedData = event.getData();
30. if (!data) {
31. return false;
32. }
33. let records: Array<unifiedDataChannel.UnifiedRecord> = data.getRecords();
34. if (!records || records.length <= 0) {
35. return false;
36. }
37. callback(event);
38. return true;
39. } catch (e) {
40. console.error("getData failed, code = " + (e as BusinessError).code + ", message = " + (e as BusinessError).message);
41. return false;
42. }
43. }

45. getDataFromUdmf(event: DragEvent, callback: (data: DragEvent) => void) {
46. if (this.getDataFromUdmfRetry(event, callback)) {
47. return;
48. }
49. setTimeout(() => {
50. this.getDataFromUdmfRetry(event, callback);
51. }, 1500);
52. }

54. private PreDragChange(preDragStatus: PreDragStatus): void {
55. if (preDragStatus == PreDragStatus.READY_TO_TRIGGER_DRAG_ACTION) {
56. this.backGroundColor = Color.Red;
57. } else if (preDragStatus == PreDragStatus.ACTION_CANCELED_BEFORE_DRAG
58. || preDragStatus == PreDragStatus.PREVIEW_LANDING_FINISHED) {
59. this.backGroundColor = Color.Blue;
60. }
61. }

63. build() {
64. Row() {
65. Column() {
66. Text('start Drag')
67. .fontSize(18)
68. .width('100%')
69. .height(40)
70. .margin(10)
71. .backgroundColor('#008888')
72. Image($r('app.media.icon'))
73. .width(100)
74. .height(100)
75. .draggable(true)
76. .margin({ left: 15 })
77. .visibility(this.imgState)
78. .onDragEnd((event) => {
79. // onDragEnd里取到的result值在接收方onDrop设置
80. if (event.getResult() === DragResult.DRAG_SUCCESSFUL) {
81. this.getUIContext().getPromptAction().showToast({ duration: 100, message: 'Drag Success' });
82. } else if (event.getResult() === DragResult.DRAG_FAILED) {
83. this.getUIContext().getPromptAction().showToast({ duration: 100, message: 'Drag failed' });
84. }
85. })
86. Text('test drag event')
87. .width('100%')
88. .height(100)
89. .draggable(true)
90. .margin({ left: 15 })
91. .copyOption(CopyOptions.InApp)
92. TextArea({ placeholder: 'please input words' })
93. .copyOption(CopyOptions.InApp)
94. .width('100%')
95. .height(50)
96. .draggable(true)
97. Search({ placeholder: 'please input you word' })
98. .searchButton('Search')
99. .width('100%')
100. .height(80)
101. .textFont({ size: 20 })

103. Column() {
104. Text('this is abstract')
105. .fontSize(20)
106. .width('100%')
107. }.margin({ left: 40, top: 20 })
108. .width('100%')
109. .height(100)
110. .onDragStart((event) => {
111. this.backGroundColor = Color.Transparent;
112. let data: unifiedDataChannel.PlainText = new unifiedDataChannel.PlainText();
113. data.abstract = 'this is abstract';
114. data.textContent = 'this is content this is content';
115. (event as DragEvent).setData(new unifiedDataChannel.UnifiedData(data));
116. })
117. .onPreDrag((status: PreDragStatus) => {
118. this.PreDragChange(status);
119. })
120. .backgroundColor(this.backGroundColor)
121. }.width('45%')
122. .height('100%')

124. Column() {
125. Text('Drag Target Area')
126. .fontSize(20)
127. .width('100%')
128. .height(40)
129. .margin(10)
130. .backgroundColor('#008888')
131. Image(this.targetImage)
132. .width(this.imageWidth)
133. .height(this.imageHeight)
134. .draggable(true)
135. .margin({ left: 15 })
136. .border({ color: Color.Black, width: 1 })
137. .allowDrop([uniformTypeDescriptor.UniformDataType.IMAGE])
138. .onDrop((dragEvent?: DragEvent) => {
139. this.getDataFromUdmf((dragEvent as DragEvent), (event: DragEvent) => {
140. let records: Array<unifiedDataChannel.UnifiedRecord> = event.getData().getRecords();
141. let rect: Rectangle = event.getPreviewRect();
142. this.imageWidth = Number(rect.width);
143. this.imageHeight = Number(rect.height);
144. this.targetImage = (records[0] as unifiedDataChannel.Image).imageUri;
145. event.useCustomDropAnimation = false;
146. this.imgState = Visibility.None;
147. // 显式设置result为successful，则将该值传递给拖出方的onDragEnd
148. event.setResult(DragResult.DRAG_SUCCESSFUL);
149. })
150. })

152. Text(this.targetText)
153. .width('100%')
154. .height(100)
155. .border({ color: Color.Black, width: 1 })
156. .margin(15)
157. .allowDrop([uniformTypeDescriptor.UniformDataType.PLAIN_TEXT])
158. .onDrop((dragEvent?: DragEvent) => {
159. this.getDataFromUdmf((dragEvent as DragEvent), (event: DragEvent) => {
160. let records: Array<unifiedDataChannel.UnifiedRecord> = event.getData().getRecords();
161. let plainText: unifiedDataChannel.PlainText = records[0] as unifiedDataChannel.PlainText;
162. this.targetText = plainText.textContent;
163. })
164. })

166. Column() {
167. Text(this.abstractContent).fontSize(20).width('100%')
168. Text(this.textContent).fontSize(15).width('100%')
169. }
170. .width('100%')
171. .height(100)
172. .margin(20)
173. .border({ color: Color.Black, width: 1 })
174. .allowDrop([uniformTypeDescriptor.UniformDataType.PLAIN_TEXT])
175. .onDrop((dragEvent?: DragEvent) => {
176. this.getDataFromUdmf((dragEvent as DragEvent), (event: DragEvent) => {
177. let records: Array<unifiedDataChannel.UnifiedRecord> = event.getData().getRecords();
178. let plainText: unifiedDataChannel.PlainText = records[0] as unifiedDataChannel.PlainText;
179. this.abstractContent = plainText.abstract as string;
180. this.textContent = plainText.textContent;
181. })
182. })
183. }.width('45%')
184. .height('100%')
185. .margin({ left: '5%' })
186. }
187. .height('100%')
188. }
189. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163812.82292375527155242315046644407945:50001231000000:2800:66DE51622E174E161346163961B2DB3DB5FCB1F2BF8C91BFDD63511EC7406B29.png)

### 示例2（自定义落位动效）

示例2展示了通过自定义接口executeDropAnimation，实现落位动效。

收起

自动换行

深色代码主题

复制

```typescript
1. import { unifiedDataChannel, uniformTypeDescriptor } from '@kit.ArkData';

3. @Entry
4. @Component
5. struct DropAnimationExample {
6. @State targetImage: string = '';
7. @State targetText: string = 'Drag Text';
8. @State hyperLinkText: string = 'HyperLink';
9. @State hyperLinkContent: string = 'HyperLink';
10. @State imageWidth: number = 100;
11. @State imageHeight: number = 100;
12. @State imgState: Visibility = Visibility.Visible;
13. @State videoSrc: string = 'resource://RAWFILE/02.mp4';
14. @State abstractContent: string = "abstract";
15. @State textContent: string = "";

17. customDropAnimation =
18. () => {
19. this.getUIContext().animateTo({ duration: 1000, curve: Curve.EaseOut, playMode: PlayMode.Normal }, () => {
20. this.imageWidth = 200;
21. this.imageHeight = 200;
22. this.imgState = Visibility.None;
23. })
24. }

26. build() {
27. Row() {
28. Column() {
29. Image($r('app.media.app_icon'))
30. .width(100)
31. .height(100)
32. .draggable(true)
33. .margin({ left: 15 ,top: 40})
34. .visibility(this.imgState)
35. .onDragStart((event) => {
36. })
37. .onDragEnd((event) => {
38. if (event.getResult() === DragResult.DRAG_SUCCESSFUL) {
39. console.info('Drag Success');
40. } else if (event.getResult() === DragResult.DRAG_FAILED) {
41. console.error('Drag failed');
42. }
43. })
44. }.width('45%')
45. .height('100%')
46. Column() {
47. Text('Drag Target Area')
48. .fontSize(20)
49. .width(180)
50. .height(40)
51. .textAlign(TextAlign.Center)
52. .margin(10)
53. .backgroundColor('rgb(240,250,255)')
54. Column() {
55. Image(this.targetImage)
56. .width(this.imageWidth)
57. .height(this.imageHeight)
58. }
59. .draggable(true)
60. .margin({ left: 15 })
61. .border({ color: Color.Black, width: 1 })
62. .allowDrop([uniformTypeDescriptor.UniformDataType.IMAGE])
63. .onDrop((dragEvent: DragEvent) => {
64. let records: Array<unifiedDataChannel.UnifiedRecord> = dragEvent.getData().getRecords();
65. let rect: Rectangle = dragEvent.getPreviewRect();
66. this.imageWidth = Number(rect.width);
67. this.imageHeight = Number(rect.height);
68. this.targetImage = (records[0] as unifiedDataChannel.Image).imageUri;
69. dragEvent.useCustomDropAnimation = true;
70. dragEvent.executeDropAnimation(this.customDropAnimation)
71. })
72. .width(this.imageWidth)
73. .height(this.imageHeight)
74. }.width('45%')
75. .height('100%')
76. .margin({ left: '5%' })
77. }
78. .height('100%')
79. }
80. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163812.11946899436300620968735087200145:50001231000000:2800:C0E338B8DE2816427A3EC32B814C963A9181B798B1A341EFC8856B7526485A8A.gif)

### 示例3（拖拽异步获取数据）

示例3展示了通过startDataLoading实现拖拽异步获取数据。

收起

自动换行

深色代码主题

复制

```typescript
1. import { unifiedDataChannel, uniformTypeDescriptor } from '@kit.ArkData';
2. import { fileUri, fileIo as fs } from '@kit.CoreFileKit';
3. import { common } from '@kit.AbilityKit';

5. @Entry
6. @Component
7. struct ImageExample {
8. @State uri: string = "";
9. @State blockArr: string[] = [];
10. uiContext = this.getUIContext();
11. udKey: string = '';

13. build() {
14. Column() {
15. Text('Image拖拽')
16. .fontSize('30dp')
17. Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Center, justifyContent: FlexAlign.SpaceAround }) {
18. Image($r('app.media.startIcon'))
19. .width(100)
20. .height(100)
21. .border({ width: 1 })
22. .draggable(true)
23. .onDragStart((event:DragEvent) => {
24. const context: Context|undefined = this.uiContext.getHostContext();
25. if(context) {
26. let data = context.resourceManager.getMediaContentSync($r('app.media.startIcon').id, 120);
27. const arrayBuffer: ArrayBuffer = data.buffer.slice(data.byteOffset, data.byteLength + data.byteOffset);
28. let filePath = context.filesDir + '/test.png';
29. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
30. fs.writeSync(file.fd, arrayBuffer);
31. //获取图片的uri
32. let uri = fileUri.getUriFromPath(filePath);
33. let image: unifiedDataChannel.Image = new unifiedDataChannel.Image();
34. image.imageUri = uri;
35. let dragData: unifiedDataChannel.UnifiedData = new unifiedDataChannel.UnifiedData(image);
36. (event as DragEvent).setData(dragData);
37. }
38. })
39. }
40. .margin({ bottom: 20 })
41. Row() {
42. Column(){
43. Text('可释放区域')
44. .fontSize('15dp')
45. .height('10%')
46. List(){
47. ForEach(this.blockArr, (item:string, index) => {
48. ListItem() {
49. Image(item)
50. .width(100)
51. .height(100)
52. .border({width: 1})
53. }
54. .margin({ left: 30 , top : 30})
55. }, (item:string) => item)
56. }
57. .border({width: 1})
58. .height('90%')
59. .width('100%')
60. .onDrop((event?: DragEvent, extraParams?: string) => {
61. console.info("enter onDrop")
62. let context = this.uiContext.getHostContext() as common.UIAbilityContext;
63. let pathDir: string = context.distributedFilesDir;
64. let destUri = fileUri.getUriFromPath(pathDir);
65. let progressListener: unifiedDataChannel.DataProgressListener = (progress: unifiedDataChannel.ProgressInfo, dragData: UnifiedData|null) => {
66. if(dragData != null) {
67. let arr:Array<unifiedDataChannel.UnifiedRecord> = dragData.getRecords();
68. if(arr.length > 0) {
69. if (arr[0].getType() === uniformTypeDescriptor.UniformDataType.IMAGE) {
70. let image = arr[0] as unifiedDataChannel.Image;
71. this.uri = image.imageUri;
72. this.blockArr.splice(JSON.parse(extraParams as string).insertIndex, 0, this.uri);
73. }
74. } else {
75. console.info('dragData arr is null');
76. }
77. } else {
78. console.info('dragData is undefined');
79. }
80. console.info(`percentage: ${progress.progress}`);
81. };
82. let options: DataSyncOptions = {
83. destUri: destUri,
84. fileConflictOptions: unifiedDataChannel.FileConflictOptions.OVERWRITE,
85. progressIndicator: unifiedDataChannel.ProgressIndicator.DEFAULT,
86. dataProgressListener: progressListener,
87. }
88. try {
89. this.udKey = (event as DragEvent).startDataLoading(options);
90. console.info('udKey: ', this.udKey);
91. } catch(e) {
92. console.error(`startDataLoading errorCode: ${e.code}, errorMessage: ${e.message}`);
93. }
94. }, {disableDataPrefetch: true})
95. }
96. .height("50%")
97. .width("90%")
98. .border({ width: 1 })
99. }
100. Button('取消数据传输')
101. .onClick(() => {
102. try {
103. this.getUIContext().getDragController().cancelDataLoading(this.udKey);
104. } catch (e) {
105. console.error(`cancelDataLoading errorCode: ${e.code}, errorMessage: ${e.message}`);
106. }
107. })
108. .margin({top: 10})
109. }.width('100%')
110. }
111. }
```

### 示例4（获取当前拖拽的屏幕ID）

示例4展示了通过onDragXXX（不支持onDragEnd）接口获取到拖拽事件，并调用拖拽事件里的getDisplayId接口获取屏幕ID。

收起

自动换行

深色代码主题

复制

```typescript
1. import { unifiedDataChannel, uniformTypeDescriptor } from '@kit.ArkData';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. @Entry
5. @Component
6. struct Index {
7. @State targetImage: string = '';
8. @State imageWidth: number = 100;
9. @State imageHeight: number = 100;
10. @State imgState: Visibility = Visibility.Visible;
11. @State backGroundColor: Color = Color.Transparent;
12. @State startDisplayId: number = -1;
13. @State enterDisplayId: number = -1;
14. @State moveDisplayId: number = -1;
15. @State leaveDisplayId: number = -1;
16. @State dropDisplayId: number = -1;

18. @Builder
19. pixelMapBuilder() {
20. Column() {
21. Image($r('app.media.app_icon'))
22. .width(120)
23. .height(120)
24. .backgroundColor(Color.Yellow)
25. }
26. }

28. getDataFromUdmfRetry(event: DragEvent, callback: (data: DragEvent) => void) {
29. try {
30. let data: UnifiedData = event.getData();
31. if (!data) {
32. return false;
33. }
34. let records: Array<unifiedDataChannel.UnifiedRecord> = data.getRecords();
35. if (!records || records.length <= 0) {
36. return false;
37. }
38. callback(event);
39. return true;
40. } catch (e) {
41. console.error("getData failed, code = " + (e as BusinessError).code + ", message = " + (e as BusinessError).message);
42. return false;
43. }
44. }

46. getDataFromUdmf(event: DragEvent, callback: (data: DragEvent) => void) {
47. if (this.getDataFromUdmfRetry(event, callback)) {
48. return;
49. }
50. setTimeout(() => {
51. this.getDataFromUdmfRetry(event, callback);
52. }, 1500);
53. }

55. private PreDragChange(preDragStatus: PreDragStatus): void {
56. if (preDragStatus == PreDragStatus.READY_TO_TRIGGER_DRAG_ACTION) {
57. this.backGroundColor = Color.Red;
58. } else if (preDragStatus == PreDragStatus.ACTION_CANCELED_BEFORE_DRAG
59. || preDragStatus == PreDragStatus.PREVIEW_LANDING_FINISHED) {
60. this.backGroundColor = Color.Blue;
61. }
62. }

64. build() {
65. Row() {
66. Column() {
67. Text('start Drag')
68. .fontSize(18)
69. .width('100%')
70. .height(40)
71. .margin(10)
72. .backgroundColor('#008888')
73. Image($r('app.media.startIcon'))
74. .width(100)
75. .height(100)
76. .draggable(true)
77. .margin({ left: 15 })
78. .visibility(this.imgState)
79. .onDragStart((event) => {
80. let id = event.getDisplayId();
81. this.startDisplayId = id;
82. })

84. .onDragEnd((event) => {
85. if (event.getResult() === DragResult.DRAG_SUCCESSFUL) {
86. this.getUIContext().getPromptAction().showToast({ duration: 100, message: 'Drag Success' });
87. } else if (event.getResult() === DragResult.DRAG_FAILED) {
88. this.getUIContext().getPromptAction().showToast({ duration: 100, message: 'Drag failed' });
89. }
90. })

92. Text('displayID in onDragStart: ' + this.startDisplayId.toString())
93. .width('100%')
94. .height(50)
95. .draggable(true)
96. .margin({ left: 15 })
97. Text('displayID in onDragEnter: ' + this.enterDisplayId.toString())
98. .width('100%')
99. .height(50)
100. .draggable(true)
101. .margin({ left: 15 })
102. Text('displayID in onDragMove: ' + this.moveDisplayId.toString())
103. .width('100%')
104. .height(50)
105. .draggable(true)
106. .margin({ left: 15 })
107. Text('displayID in onDragLeave: ' + this.leaveDisplayId.toString())
108. .width('100%')
109. .height(50)
110. .draggable(true)
111. .margin({ left: 15 })
112. Text('displayID in onDrop: ' + this.dropDisplayId.toString())
113. .width('100%')
114. .height(50)
115. .draggable(true)
116. .margin({ left: 15 })
117. .onPreDrag((status: PreDragStatus) => {
118. this.PreDragChange(status);
119. })
120. }.width('45%')
121. .height('100%')

123. Column() {
124. Text('Drag Target Area')
125. .fontSize(20)
126. .width('100%')
127. .height(40)
128. .margin(10)
129. .backgroundColor('#008888')
130. Image(this.targetImage)
131. .width(this.imageWidth)
132. .height(this.imageHeight)
133. .draggable(true)
134. .margin({ left: 15 })
135. .border({ color: Color.Black, width: 1 })
136. .allowDrop([uniformTypeDescriptor.UniformDataType.IMAGE])
137. .onDragEnter((event) => {
138. let id = event.getDisplayId();
139. this.enterDisplayId = id;
140. })
141. .onDragMove((event) => {
142. let id = event.getDisplayId();
143. this.moveDisplayId = id;
144. })
145. .onDragLeave((event) => {
146. let id = event.getDisplayId();
147. this.leaveDisplayId = id;
148. })
149. .onDrop((dragEvent: DragEvent) => {
150. let id = dragEvent.getDisplayId();
151. this.dropDisplayId = id;
152. this.getDataFromUdmf((dragEvent as DragEvent), (event: DragEvent) => {
153. let records: Array<unifiedDataChannel.UnifiedRecord> = event.getData().getRecords();
154. let rect: Rectangle = event.getPreviewRect();
155. this.imageWidth = Number(rect.width);
156. this.imageHeight = Number(rect.height);
157. this.targetImage = (records[0] as unifiedDataChannel.Image).imageUri;
158. event.useCustomDropAnimation = false;
159. this.imgState = Visibility.None;
160. event.setResult(DragResult.DRAG_SUCCESSFUL);
161. })
162. })
163. }.width('45%')
164. .height('100%')
165. .margin({ left: '5%' })
166. }
167. .height('100%')
168. }
169. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163812.40330563587441533343885477616504:50001231000000:2800:7079B23B93600E44189FD17D67D4DB8ABCA427E3A530661AEDCA9F603959187E.png)

### 示例5（获取包名和是否是跨设备）

示例5展示了通过onDragXXX接口获取到拖拽事件，调用拖拽事件里的getDragSource接口获取包名，调用isRemote接口获取是否是跨设备。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct Index {
4. @State targetImage: string = '';
5. @State startDragSource: string = '';
6. @State startIsRemote: boolean = true;
7. @State enterDragSource: string = '';
8. @State enterIsRemote: boolean = true;

10. build() {
11. Column() {
12. Row() {
13. Column() {
14. Text('start Drag Area')
15. .fontSize(18)
16. .width('100%')
17. .height(40)
18. .margin(10)
19. .backgroundColor('#008888')
20. Image($r('app.media.startIcon'))
21. .onDragStart((event) => {
22. this.startDragSource = (event as DragEvent).getDragSource();
23. this.startIsRemote = (event as DragEvent).isRemote();
24. })
25. .width(100)
26. .height(100)
27. .draggable(true)
28. .margin({ left: 15 })
29. }
30. .border({ color: Color.Black, width: 1 })
31. .width('45%')
32. .height('50%')

34. Column() {
35. Text('Drag Target Area')
36. .fontSize(20)
37. .width('100%')
38. .height(40)
39. .margin(10)
40. .backgroundColor('#008888')
41. Image(this.targetImage)
42. .width(100)
43. .height(100)
44. .draggable(true)
45. .margin({ left: 15 })
46. .border({ color: Color.Black, width: 1 })
47. .onDragEnter((event) => {
48. this.enterDragSource = (event as DragEvent).getDragSource();
49. this.enterIsRemote = (event as DragEvent).isRemote();
50. })
51. .onDrop(()=>{})
52. }
53. .border({ color: Color.Black, width: 1 })
54. .width('45%')
55. .height('50%')
56. .margin({ left: '5%' })
57. }
58. .height('70%')

60. Text('onDragStart dragSource: ' + this.startDragSource.toString() + '\n' + 'onDragStart isRemote: ' +
61. this.startIsRemote.toString())
62. .width('100%')
63. .height(50)
64. .margin({ left: 15 })
65. Text('onDragEnter dragSource: ' + this.enterDragSource.toString() + '\n' + 'onDragEnter isRemote: ' +
66. this.enterIsRemote.toString())
67. .width('100%')
68. .height(50)
69. .margin({ left: 15 })
70. }
71. }
72. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163813.30080397817557033736958687513607:50001231000000:2800:F0214C8F217D22FFA39E1F0CC62009210F1BBDF29AEA2E4EC3E8D7072193F6EE.png)

### 示例6（拖拽支持悬停检测）

示例6展示了通过onDragSpringLoading接口注册回调，并调用SpringLoadingContext接口获取上下文（当前状态、通知序列）。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. @State targetText: string = 'Drag Text';
6. @State state: number = 0;
7. @State currentNotifySequence: number = 0;
8. @State config: DragSpringLoadingConfiguration = {
9. stillTimeLimit: 200,
10. updateInterval: 300,
11. updateNotifyCount: 4,
12. updateToFinishInterval: 300
13. };

15. build() {
16. Row() {
17. Column() {
18. Text('start Drag')
19. .fontSize(18)
20. .width('100%')
21. .height(40)
22. .margin(10)
23. .backgroundColor('#008888')
24. Image($r('app.media.startIcon'))
25. .id("ori_image")
26. .width(100)
27. .height(100)
28. .draggable(true)
29. .margin({ left: 15 })
30. Text('当前状态是： ' + this.state)
31. .fontSize(18)
32. .width('100%')
33. .height(40)
34. .margin(10)
35. Text('当前通知序列是： ' + this.currentNotifySequence)
36. .fontSize(18)
37. .width('100%')
38. .height(40)
39. .margin(10)
40. }
41. .width('45%')
42. .height('100%')

44. Column() {
45. Text('Drag Target Area')
46. .fontSize(20)
47. .width('100%')
48. .height(40)
49. .margin(10)
50. .backgroundColor('#008888')
51. .id("text")
52. Image("")
53. .width(100)
54. .height(100)
55. .draggable(true)
56. .margin({ left: 15 })
57. .border({ color: Color.Black, width: 2 })
58. .onDragSpringLoading((context: SpringLoadingContext) => {
59. this.state = context.state;
60. this.currentNotifySequence = context.currentNotifySequence;
61. }, this.config)
62. }
63. .width('45%')
64. .height('100%')
65. .margin({ left: '5%' })
66. .onDragSpringLoading((context: SpringLoadingContext) => {
67. this.state = context.state;
68. this.currentNotifySequence = context.currentNotifySequence;
69. }, this.config)
70. .id("column")
71. .backgroundColor(Color.Grey)
72. }
73. .height('100%')
74. }
75. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163813.10931553581887915805450706103426:50001231000000:2800:3C3AE0C72820DDAA4AB9DF50210B1B8A689049F7D7D5DE03A9D02FBD0FA8AFA2.gif)

### 示例7（拖起方延迟提供数据）

示例7展示了在onDragStart中调用setDataLoadParams延迟提供数据接口，并在onDrop中调用startDataLoading异步获取数据接口。

收起

自动换行

深色代码主题

复制

```typescript
1. import { unifiedDataChannel, uniformDataStruct, uniformTypeDescriptor } from '@kit.ArkData';
2. import { fileUri, fileIo as fs } from '@kit.CoreFileKit';
3. import { common } from '@kit.AbilityKit';

5. @Entry
6. @Component
7. struct VideoExample {
8. @State uri: string = "";
9. @State blockArr: string[] = [];
10. uiContext = this.getUIContext();
11. udKey: string = '';

13. build() {
14. Column() {
15. Text('video拖拽')
16. .fontSize('30dp')
17. Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Center, justifyContent: FlexAlign.SpaceAround }) {
18. Video({ src: $rawfile('test1.mp4'), controller: new VideoController() })
19. .width(200)
20. .height(200)
21. .border({ width: 1 })
22. .draggable(true)
23. .onDragStart((event: DragEvent) => {
24. const context: Context | undefined = this.uiContext.getHostContext();
25. if (context) {
26. let loadHandler: unifiedDataChannel.DataLoadHandler = (acceptableInfo) => {
27. console.info('acceptableInfo recordCount', acceptableInfo?.recordCount);
28. if (acceptableInfo?.types) {
29. console.info('acceptableInfo types', Array.from(acceptableInfo.types));
30. } else {
31. console.error('acceptableInfo types is undefined');
32. }
33. let data = context.resourceManager.getRawFdSync('test1.mp4');
34. let filePath = context.filesDir + '/test1.mp4';
35. let file: fs.File = null!;
36. try {
37. file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
38. let bufferSize = data.length as number;
39. let buf = new ArrayBuffer(bufferSize);
40. fs.readSync(data.fd, buf, { offset: data.offset, length: bufferSize });
41. fs.writeSync(file.fd, buf, { offset: 0, length: bufferSize });
42. } catch (error) {
43. console.error(`openSync errorCode: ${error.code}, errorMessage: ${error.message}`);
44. } finally {
45. fs.closeSync(file.fd);
46. }
47. context.resourceManager.closeRawFdSync('test1.mp4')
48. this.uri = fileUri.getUriFromPath(filePath);
49. let videoMp: uniformDataStruct.FileUri = {
50. uniformDataType: 'general.file-uri',
51. oriUri: this.uri,
52. fileType: 'general.video',
53. }
54. let unifiedRecord = new unifiedDataChannel.UnifiedRecord();
55. let unifiedData = new unifiedDataChannel.UnifiedData();
56. unifiedRecord.addEntry(uniformTypeDescriptor.UniformDataType.FILE_URI, videoMp);
57. unifiedData.addRecord(unifiedRecord);
58. return unifiedData;
59. }
60. (event as DragEvent).setDataLoadParams({
61. loadHandler: loadHandler,
62. dataLoadInfo: { types: new Set([uniformTypeDescriptor.UniformDataType.FILE_URI]), recordCount: 1 }
63. });
64. }
65. })
66. }
67. .margin({ bottom: 20 })

69. Row() {
70. Column() {
71. Text('可释放区域')
72. .fontSize('15dp')
73. .height('10%')
74. List() {
75. ForEach(this.blockArr, (item: string, index) => {
76. ListItem() {
77. Video({ src: item, controller: new VideoController() })
78. .width(100)
79. .height(100)
80. .border({ width: 1 })
81. }
82. .margin({ left: 30, top: 30 })
83. }, (item: string) => item)
84. }
85. .border({ width: 1 })
86. .height('90%')
87. .width('100%')
88. .onDrop((event: DragEvent, extraParams?: string) => {
89. let context = this.uiContext.getHostContext() as common.UIAbilityContext;
90. let pathDir: string = context.distributedFilesDir;
91. let destUri = fileUri.getUriFromPath(pathDir);
92. let progressListener: unifiedDataChannel.DataProgressListener =
93. (progress: unifiedDataChannel.ProgressInfo, dragData: UnifiedData | null) => {
94. if (dragData != null) {
95. let arr: Array<unifiedDataChannel.UnifiedRecord> = dragData.getRecords();
96. if (arr.length > 0) {
97. if (arr[0].getType() === uniformTypeDescriptor.UniformDataType.VIDEO) {
98. this.blockArr.splice(JSON.parse(extraParams as string).insertIndex, 0, this.uri);
99. }
100. } else {
101. console.info('dragData arr is null');
102. }
103. } else {
104. console.info('dragData is undefined');
105. }
106. console.info(`percentage: ${progress.progress}`);
107. };
108. let info: unifiedDataChannel.DataLoadInfo =
109. { types: new Set([uniformTypeDescriptor.UniformDataType.VIDEO]), recordCount: 100 }
110. let options: DataSyncOptions = {
111. destUri: destUri,
112. fileConflictOptions: unifiedDataChannel.FileConflictOptions.OVERWRITE,
113. progressIndicator: unifiedDataChannel.ProgressIndicator.DEFAULT,
114. dataProgressListener: progressListener,
115. acceptableInfo: info,
116. }
117. try {
118. this.udKey = (event as DragEvent).startDataLoading(options);
119. console.info('udKey: ', this.udKey);
120. } catch (e) {
121. console.error(`startDataLoading errorCode: ${e.code}, errorMessage: ${e.message}`);
122. }
123. }, { disableDataPrefetch: true })
124. }
125. .height("50%")
126. .width("90%")
127. .border({ width: 1 })
128. }

130. Button('取消数据传输')
131. .onClick(() => {
132. try {
133. this.getUIContext().getDragController().cancelDataLoading(this.udKey);
134. } catch (e) {
135. console.error(`cancelDataLoading errorCode: ${e.code}, errorMessage: ${e.message}`);
136. }
137. })
138. .margin({ top: 10 })
139. }.width('100%')
140. }
141. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163813.89488140095298188096805250556028:50001231000000:2800:D16F066132B55CCFD94A4A04CA0AAD9A4AD98AD18A7DB5125D61AA24EE0E45A2.gif)
