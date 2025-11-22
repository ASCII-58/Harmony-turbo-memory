---
title: 拖拽控制-交互属性-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-drag-drop
generated: '2025-10-18 04:54:24'
---

组件提供了一些属性和接口，可用于配置组件对拖拽事件的响应行为，或影响系统对拖拽事件的处理方式，包括是否允许被拖拽，自定义拖拽预览图的外观等。

说明

从API version 10开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

ArkUI框架对以下组件实现了默认的拖拽能力，支持对数据的拖出或拖入响应。开发者也可以通过实现通用拖拽事件来自定义拖拽响应。

- 默认支持拖出能力的组件（可从组件上拖出数据）：[Search](ts-basic-components-search.md)、[TextInput](ts-basic-components-textinput.md)、[TextArea](ts-basic-components-textarea.md)、[RichEditor](ts-basic-components-richeditor.md)、[Text](ts-basic-components-text.md)、[Image](ts-basic-components-image.md)、[Hyperlink](ts-container-hyperlink.md)，开发者可通过设置这些组件的[draggable](ts-universal-attributes-drag-drop.md#draggable)属性来控制对默认拖拽能力的使用。
- 默认支持拖入能力的组件（目标组件可响应拖入数据）：[Search](ts-basic-components-search.md)、[TextInput](ts-basic-components-textinput.md)、[TextArea](ts-basic-components-textarea.md)、[RichEditor](ts-basic-components-richeditor.md)，开发者可通过设置这些组件的[allowDrop](ts-universal-attributes-drag-drop.md#allowdrop)属性为null来禁用对默认拖入能力的支持。

Text、TextInput、TextArea、Hyperlink、Image、RichEditor和Web组件的draggable属性默认为true，默认支持拖出能力。其他支持拖出能力的组件需要开发者将draggable属性设置为true，并在onDragStart等接口中实现数据传输相关内容，才能正确处理拖拽。

说明

Text组件需配合[copyOption](ts-basic-components-text.md#copyoption9)一起使用，设置copyOptions为CopyOptions.InApp或者CopyOptions.LocalDevice。

## allowDrop

支持设备PhonePC/2in1TabletTVWearable

allowDrop(value: Array<UniformDataType> | null): T

设置该组件上允许落入的数据类型。如果未设置allowDrop，组件将默认接受所有数据类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | Array<[UniformDataType](ts-universal-attributes-drag-drop.md#uniformdatatype)> | null12+ | 是 | 设置该组件上允许落入的数据类型。从API version 12开始，允许设置成null使该组件不接受所有的数据类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## draggable

支持设备PhonePC/2in1TabletTVWearable

draggable(value: boolean): T

设置该组件是否允许拖拽。默认情况下，组件不允许拖拽。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 设置该组件是否允许进行拖拽。true表示允许拖拽，false表示不允许拖拽。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## dragPreview11+

支持设备PhonePC/2in1TabletTVWearable

dragPreview(value: CustomBuilder | DragItemInfo | string): T

设置组件浮起和拖拽过程中的预览图。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [CustomBuilder](ts-types.md#custombuilder8) | [DragItemInfo](ts-universal-events-drag-drop.md#dragiteminfo) | string12+ | 是 | 设置组件浮起和拖拽过程中的预览图，仅在[onDragStart](ts-universal-events-drag-drop.md#ondragstart)拖拽方式中有效。  当组件支持拖拽并同时设置[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu8)的预览图时，则长按浮起的预览图以[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu8)设置的预览图为准。开发者在[onDragStart](ts-universal-events-drag-drop.md#ondragstart)中返回的背板图优先级低于[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)设置的预览图，当设置了[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)预览图时，拖拽过程中的背板图使用[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)预览图。由于[CustomBuilder](ts-types.md#custombuilder8)需要离线渲染之后才能使用，因此存在一定的性能开销和时延，推荐优先使用 [DragItemInfo](ts-universal-events-drag-drop.md#dragiteminfo)中的[PixelMap](arkts-apis-image-pixelmap.md)方式。  当传入类型为string的id时，则将id对应组件的截图作为预览图。如果id对应的组件无法查找到，或者id对应的组件[Visibility](ts-appendix-enums.md#visibility)属性设置成None/Hidden，则对组件自身进行截图作为拖拽预览图。目前截图不含有亮度、阴影、模糊和旋转等视觉效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## dragPreview15+

支持设备PhonePC/2in1TabletTVWearable

dragPreview(preview: CustomBuilder | DragItemInfo | string, config?: PreviewConfiguration):T

自定义组件拖拽过程中的预览图，仅用于设置浮起效果或者禁用浮起效果。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| preview | [CustomBuilder](ts-types.md#custombuilder8) | [DragItemInfo](ts-universal-events-drag-drop.md#dragiteminfo) | string | 是 | 设置组件浮起和拖拽过程中的预览图，仅在[onDragStart](ts-universal-events-drag-drop.md#ondragstart)拖拽方式中有效。  当组件支持拖拽并同时设置[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu8)的预览图时，则长按浮起的预览图以[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu8)设置的预览图为准。开发者在[onDragStart](ts-universal-events-drag-drop.md#ondragstart)中返回的背板图优先级低于[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)设置的预览图，当设置了[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)预览图时，拖拽过程中的背板图使用[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)预览图。由于[CustomBuilder](ts-types.md#custombuilder8)需要离线渲染之后才能使用，因此存在一定的性能开销和时延，推荐优先使用 [DragItemInfo](ts-universal-events-drag-drop.md#dragiteminfo)中的[PixelMap](arkts-apis-image-pixelmap.md)方式。  当传入类型为string的id时，则将id对应组件的截图作为预览图。如果id对应的组件无法查找到，或者id对应的组件[Visibility](ts-appendix-enums.md#visibility)属性设置成None/Hidden，则对组件自身进行截图作为拖拽预览图。目前截图不含有亮度、阴影、模糊和旋转等视觉效果。 |
| config | [PreviewConfiguration](ts-universal-events-drag-drop.md#previewconfiguration15) | 否 | 对自定义拖拽过程中的预览图进行配置。  只对[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)中的预览生效。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## dragPreviewOptions11+

支持设备PhonePC/2in1TabletTVWearable

dragPreviewOptions(value: DragPreviewOptions, options?: DragInteractionOptions): T

设置拖拽过程中预览图处理模式，数量角标的显示以及预览图浮起的交互模式。不支持onItemDragStart拖拽方式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [DragPreviewOptions](ts-universal-attributes-drag-drop.md#dragpreviewoptions11)11+ | 是 | 设置拖拽过程中预览图处理模式及数量角标的显示。 |
| options12+ | [DragInteractionOptions](ts-universal-attributes-drag-drop.md#draginteractionoptions12)12+ | 否 | 设置拖拽过程中预览图浮起的交互模式。  默认值：空 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## DragPreviewOptions11+

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| mode | [DragPreviewMode](ts-universal-attributes-drag-drop.md#dragpreviewmode11枚举说明) | Array<[DragPreviewMode](ts-universal-attributes-drag-drop.md#dragpreviewmode11枚举说明)>12+ | 否 | 是 | 表示拖拽过程中背板图处理模式。  默认值：DragPreviewMode.AUTO  当组件同时设置DragPreviewMode.AUTO和其它枚举值时，以DragPreviewMode.AUTO为准，其它枚举值设置无效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| numberBadge12+ | boolean | number | 否 | 是 | 控制数量角标是否显示，或强制设置显示的数量。当设置数量角标时取值范围为[0，231-1]，超过取值范围时会按默认状态处理。当设置为浮点数时，只显示整数部分。  **说明：**  在多选拖拽场景，需通过该接口设置拖拽对象的数量。  默认值：true。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| modifier12+ | [ImageModifier](ts-universal-attributes-drag-drop.md#imagemodifier12) | 否 | 是 | 用于配置拖拽背板图的样式Modifier对象，可使用图片组件所支持的属性和样式来配置背板图样式(参考示例6)，当前支持透明度，阴影，背景模糊度，圆角。文本拖拽只支持默认效果，不支持通过modifier进行自定义。  1.透明度  通过[opacity](ts-universal-attributes-opacity.md#opacity)设置不透明度，不透明度的取值范围为0-1。设置0或不设置时采用默认值0.95，设置1或异常值时不透明。  2.阴影  通过[shadow](ts-universal-attributes-image-effect.md#shadow)设置阴影。  3.背景模糊度  通过[backgroundEffect](ts-universal-attributes-background.md#backgroundeffect11)或[backgroundBlurStyle](ts-universal-attributes-background.md#backgroundblurstyle9)设置背景模糊度，如果两者同时设置，以后设置的属性为准。  4.圆角  通过[border](ts-universal-attributes-border.md#border)或[borderRadius](ts-universal-attributes-border.md#borderradius)设置圆角，当同时在mode和modifier中设置圆角，mode设置的圆角显示优先级低于modifier设置。  默认值：空，无法修改属性。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| sizeChangeEffect19+ | [DraggingSizeChangeEffect](ts-universal-attributes-drag-drop.md#draggingsizechangeeffect19枚举说明)19+ | 否 | 是 | 用于选择长按浮起图与拖拽预览图过渡效果。  默认值：DraggingSizeChangeEffect.DEFAULT。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |

## DragPreviewMode11+枚举说明

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| AUTO | 1 | 系统根据拖拽场景自动改变跟手点位置，根据规则自动对拖拽背板图进行缩放变换等。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| DISABLE_SCALE | 2 | 禁用系统对拖拽背板图的缩放行为。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| ENABLE_DEFAULT_SHADOW12+ | 3 | 启用非文本类组件默认阴影效果。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| ENABLE_DEFAULT_RADIUS12+ | 4 | 启用非文本类组件统一圆角效果，默认值12vp。当应用自身设置的圆角值大于默认值或modifier设置的圆角时，则显示应用自定义圆角效果。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| ENABLE_DRAG_ITEM_GRAY_EFFECT18+ | 5 | 启用支持原拖拽对象灰显（透明度）效果，对文本内容拖拽不生效。用户拖起时原对象显示灰显效果，释放时原对象恢复原有效果。开启默认灰显效果后，不建议在拖拽开始后自行修改透明度，如果开发者在拖拽发起后自行修改应用透明度，则灰显效果将被覆盖，且在结束拖拽时无法正确恢复原始透明度效果。  **元服务API**：从API version 18开始，该接口支持在元服务中使用。 |
| ENABLE_MULTI_TILE_EFFECT18+ | 6 | 启用支持多选对象鼠标拖拽不聚拢效果，各拖拽图显示在其原始位置的相对位置，当满足多选的情况下且isMultiSelectionEnabled为true时该参数才生效。不聚拢效果优先级高于[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)。不支持二次拖拽、圆角和缩放设置。  **元服务API**：从API version 18开始，该接口支持在元服务中使用。 |
| ENABLE_TOUCH_POINT_CALCULATION_BASED_ON_FINAL_PREVIEW19+ | 7 | 启用支持以拖拽预览图初始尺寸计算跟手点位置，长按浮起图和拖拽图不一致时使用。鼠标拖拽，设置DragPreviewMode.ENABLE_MULTI_TILE_EFFECT时不生效。  **元服务API**：从API version 19开始，该接口支持在元服务中使用。 |

## DraggingSizeChangeEffect19+枚举说明

支持设备PhonePC/2in1TabletTVWearable

当一个节点上同时设置长按浮起预览（参考[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu12)）与拖拽时，使用该字段设置长按浮起预览图与拖拽预览图过渡动效方式。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DEFAULT | 0 | 发起拖拽时直接从菜单预览图切换为最终尺寸的拖拽预览图。 |
| SIZE_TRANSITION | 1 | 发起拖拽时，由菜单预览图直接切换为拖拽预览图，尺寸逐步从菜单预览图尺寸过渡到最终预览图尺寸，设置了[DragPreviewMode](ts-universal-attributes-drag-drop.md#dragpreviewmode11枚举说明)中的DISABLE_SCALE枚举值时尺寸过渡不生效。这在长按浮起预览图与拖拽预览图相同时使用。 |
| SIZE_CONTENT_TRANSITION | 2 | 发起拖拽时，由菜单预览图逐步过渡切换为最终拖拽预览图，设置[DragPreviewMode](ts-universal-attributes-drag-drop.md#dragpreviewmode11枚举说明)中的DISABLE_SCALE时尺寸过渡不生效。这常用于菜单预览图与拖拽预览图差异较大时使用，过渡效果包含内容透明度及尺寸变化。 |

## DragInteractionOptions12+

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| isMultiSelectionEnabled | boolean | 否 | 是 | 表示拖拽过程中背板图是否支持多选聚拢效果。true表示支持多选聚拢效果，false表示不支持多选聚拢效果。该参数只在[Grid](ts-container-grid.md)和[List](ts-container-list.md)组件中的[GridItem](ts-container-griditem.md)组件和[ListItem](ts-container-listitem.md)组件生效。  当一个item组件设置为多选拖拽时，该组件的子组件不可拖拽。聚拢组件预览图设置的优先级为[dragPreview](ts-universal-attributes-drag-drop.md#dragpreview11)中的string，dragPreview中的PixelMap，组件自截图，不支持dragPreview中的Builder形式。  不支持组件绑定[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu12)中参数存在isShown的模式。  默认值：false  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| defaultAnimationBeforeLifting | boolean | 否 | 是 | 表示是否启用长按浮起阶段组件自身的默认点按效果（缩小）。true表示启用默认点按效果，false表示不启用默认点按效果。  默认值：false  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| isLiftingDisabled15+ | boolean | 否 | 是 | 表示长按拖拽时，是否禁用浮起效果。true表示禁用浮起效果，false表示不禁用浮起效果。  如果设置为true，当组件支持拖拽并同时设置[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu8)时，仅弹出配置的自定义菜单预览。  默认值：false  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |
| enableEdgeAutoScroll18+ | boolean | 否 | 是 | 设置在拖拽至可滚动组件边缘时是否触发自动滚屏。true表示触发自动滚屏，false表示不触发自动滚屏。  默认值：true  **元服务API**：从API version 18开始，该接口支持在元服务中使用。 |
| enableHapticFeedback18+ | boolean | 否 | 是 | 表示拖拽时是否启用震动。true表示启用震动，false表示不启用震动。仅在存在蒙层的预览（通过[bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu12)）场景生效。  **注意：** 仅当应用具备 ohos.permission.VIBRATE 权限，且用户启用了触感反馈时才会生效。  默认值：false  **元服务API**：从API version 18开始，该接口支持在元服务中使用。 |

## UniformDataType

支持设备PhonePC/2in1TabletTVWearable

type UniformDataType = UniformDataType

标准化数据类型。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [UniformDataType](js-apis-data-uniformtypedescriptor.md#uniformdatatype) | 标准化数据类型。 |

## ImageModifier12+

支持设备PhonePC/2in1TabletTVWearable

type ImageModifier = ImageModifier

图片组件modifier对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [ImageModifier](ts-universal-attributes-attribute-modifier.md) | 图片组件modifier对象。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（允许拖拽和落入）

示例1通过配置allowDrop设置组件是否可落入，通过配置draggable设置组件是否可拖拽。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { unifiedDataChannel, uniformTypeDescriptor } from '@kit.ArkData';

4. @Entry
5. @Component
6. struct ImageExample {
7. @State uri: string = "";
8. @State aBlockArr: string[] = [];
9. @State bBlockArr: string[] = [];
10. @State AVisible: Visibility = Visibility.Visible;
11. @State dragSuccess :Boolean = false;

13. build() {
14. Column() {
15. Text('Image拖拽')
16. .fontSize('30dp')
17. Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Center, justifyContent: FlexAlign.SpaceAround }) {
18. Image($r('app.media.icon'))
19. .width(100)
20. .height(100)
21. .border({ width: 1 })
22. .visibility(this.AVisible)
23. .draggable(true)
24. .onDragEnd((event: DragEvent) => {
25. let ret = event.getResult();
26. if(ret == 0) {
27. console.info("enter ret == 0")
28. this.AVisible = Visibility.Hidden;
29. } else {
30. console.info("enter ret != 0")
31. this.AVisible = Visibility.Visible;
32. }
33. })
34. }
35. .margin({ bottom: 20 })
36. Row() {
37. Column(){
38. Text('不允许释放区域')
39. .fontSize('15dp')
40. .height('10%')
41. List(){
42. ForEach(this.aBlockArr, (item:string, index) => {
43. ListItem() {
44. Image(item)
45. .width(100)
46. .height(100)
47. .border({width: 1})
48. }
49. .margin({ left: 30 , top : 30})
50. }, (item:string) => item)
51. }
52. .height('90%')
53. .width('100%')
54. .allowDrop([uniformTypeDescriptor.UniformDataType.TEXT])
55. .onDrop((event?: DragEvent, extraParams?: string) => {
56. this.uri = JSON.parse(extraParams as string)?.extraInfo;
57. this.aBlockArr.splice(JSON.parse(extraParams as string)?.insertIndex, 0, this.uri);
58. console.info("ondrop not udmf data");
59. })
60. .border({width: 1})
61. }
62. .height("50%")
63. .width("45%")
64. .border({ width: 1 })
65. .margin({ left: 12 })
66. Column(){
67. Text('可释放区域')
68. .fontSize('15dp')
69. .height('10%')
70. List(){
71. ForEach(this.bBlockArr, (item:string, index) => {
72. ListItem() {
73. Image(item)
74. .width(100)
75. .height(100)
76. .border({width: 1})
77. }
78. .margin({ left: 30 , top : 30})
79. }, (item:string) => item)
80. }
81. .border({width: 1})
82. .height('90%')
83. .width('100%')
84. .allowDrop([uniformTypeDescriptor.UniformDataType.IMAGE])
85. .onDrop((event?: DragEvent, extraParams?: string) => {
86. console.info("enter onDrop")
87. let dragData:UnifiedData = (event as DragEvent).getData() as UnifiedData;
88. if(dragData != undefined) {
89. let arr:Array<unifiedDataChannel.UnifiedRecord> = dragData.getRecords();
90. if(arr.length > 0) {
91. let image = arr[0] as unifiedDataChannel.Image;
92. this.uri = image.imageUri;
93. this.bBlockArr.splice(JSON.parse(extraParams as string)?.insertIndex, 0, this.uri);
94. } else {
95. console.info(`dragData arr is null`)
96. }
97. } else {
98. console.info(`dragData  is undefined`)
99. }
100. console.info("ondrop udmf data");
101. this.dragSuccess = true
102. })
103. }
104. .height("50%")
105. .width("45%")
106. .border({ width: 1 })
107. .margin({ left: 12 })
108. }
109. }.width('100%')
110. }
111. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163835.07084650288639972011095896745882:50001231000000:2800:8B06B1B9368AB31E55308E85EA34555232D138047D0B6ED7C334488FFA4185DE.gif)

### 示例2（设置预览图）

示例2通过配置dragPreview设置拖拽过程的预览图。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct DragPreviewDemo{
5. @Builder dragPreviewBuilder() {
6. Column() {
7. Text("dragPreview")
8. .width(150)
9. .height(50)
10. .fontSize(20)
11. .borderRadius(10)
12. .textAlign(TextAlign.Center)
13. .fontColor(Color.Black)
14. .backgroundColor(Color.Pink)
15. }
16. }

18. @Builder MenuBuilder() {
19. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
20. Text("menu item 1")
21. .fontSize(15)
22. .width(100)
23. .height(40)
24. .textAlign(TextAlign.Center)
25. .fontColor(Color.Black)
26. .backgroundColor(Color.Pink)
27. Divider()
28. .height(5)
29. Text("menu item 2")
30. .fontSize(15)
31. .width(100)
32. .height(40)
33. .textAlign(TextAlign.Center)
34. .fontColor(Color.Black)
35. .backgroundColor(Color.Pink)
36. }
37. .width(100)
38. }

40. build() {
41. Row() {
42. Column() {
43. Image('/resource/image.jpeg')
44. .width("30%")
45. .draggable(true)
46. .bindContextMenu(this.MenuBuilder, ResponseType.LongPress)
47. .onDragStart(() => {
48. console.info("Image onDragStart")
49. })
50. .dragPreview(this.dragPreviewBuilder)
51. }
52. .width("100%")
53. }
54. .height("100%")
55. }
56. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163835.94962632629963725247681050912253:50001231000000:2800:E6865C11F20DBBDEE0264472FE671303D219E3909253CCB170C17C1682ABD599.gif)

### 示例3（设置背板图样式）

示例3通过配置dragPreviewOptions为ENABLE_DEFAULT_SHADOW、ENABLE_DEFAULT_RADIUS和ENABLE_DRAG_ITEM_GRAY_EFFECT设置默认阴影、统一圆角效果与灰显效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct dragPreviewOptionsDemo{
5. build() {
6. Row() {
7. Column() {
8. Image('/resource/image.jpeg')
9. .margin({ top: 10 })
10. .width("30%")
11. .draggable(true)
12. .dragPreviewOptions({ mode: DragPreviewMode.AUTO })
13. Image('/resource/image.jpeg')
14. .margin({ top: 10 })
15. .width("30%")
16. .border({ radius: { topLeft: 1, topRight: 2, bottomLeft: 4, bottomRight: 8 } })
17. .draggable(true)
18. .onDragStart(() => {
19. console.info("Image onDragStart")
20. })
21. .dragPreviewOptions({ mode: [ DragPreviewMode.ENABLE_DEFAULT_SHADOW, DragPreviewMode.ENABLE_DEFAULT_RADIUS, DragPreviewMode.ENABLE_DRAG_ITEM_GRAY_EFFECT ] })
22. }
23. .width("100%")
24. .height("100%")
25. }
26. }
27. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163835.05736402506055200014420143359544:50001231000000:2800:925CF79C0F53BF0FF501E4BD11D208676234362CFD75B6B136267727C1EEACC2.gif)

### 示例4（设置多选拖拽）

示例4通过配置isMultiSelectionEnabled实现Grid组件的多选拖拽效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct Example {
4. @State numbers: number[] = [0, 1, 2, 3, 4 , 5, 6, 7, 8]
5. build() {
6. Column({ space: 5}) {
7. Grid() {
8. ForEach(this.numbers, (item: number) => {
9. GridItem() {
10. Column()
11. .backgroundColor(Color.Blue)
12. .width('100%')
13. .height('100%')
14. }
15. .width(90)
16. .height(90)
17. .selectable(true)
18. .selected(true)
19. .dragPreviewOptions({}, {isMultiSelectionEnabled:true})
20. .onDragStart(()=>{

22. })
23. }, (item: string) => item)
24. }
25. .columnsTemplate('1fr 1fr 1fr')
26. .rowsTemplate('1fr 1fr 1fr')
27. .height(300)
28. }
29. .width('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163835.02379984804336531396501434156612:50001231000000:2800:AFE646B61BA723AD8915B3193D9B7E6B29067F486F0C0A60D9AEAB538145DB77.gif)

### 示例5（设置默认点按效果）

示例5通过配置defaultAnimationBeforeLifting实现Grid组件的默认点按效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct Example {
4. @State numbers: number[] = [0, 1, 2, 3, 4 , 5, 6, 7, 8]
5. build() {
6. Column({ space: 5}) {
7. Grid() {
8. ForEach(this.numbers, (item: number) => {
9. GridItem() {
10. Column()
11. .backgroundColor(Color.Blue)
12. .width('100%')
13. .height('100%')
14. }
15. .width(90)
16. .height(90)
17. .selectable(true)
18. .selected(true)
19. .dragPreviewOptions({}, {isMultiSelectionEnabled:true, defaultAnimationBeforeLifting:true})
20. .onDragStart(()=>{

22. })
23. }, (item: string) => item)
24. }
25. .columnsTemplate('1fr 1fr 1fr')
26. .rowsTemplate('1fr 1fr 1fr')
27. .height(300)
28. }
29. .width('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163835.12218251852864530939908534511400:50001231000000:2800:9EF2B841614977A1A0D2159009D2036B92610F95A55EDB6B6497E33D839E22A8.gif)

### 示例6（自定义背板图样式）

示例6通过配置ImageModifier实现Image组件的自定义背板图样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ImageModifier } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct dragPreviewOptionsDemo{
7. @State myModifier: ImageAttribute = new ImageModifier().opacity(0.5)
8. @State vis: boolean = true
9. @State changeValue: string = ''
10. @State submitValue: string = ''
11. @State positionInfo: CaretOffset = { index: 0, x: 0, y: 0 }
12. controller: SearchController = new SearchController()
13. @State OpacityIndex: number = 0
14. @State OpacityList:(number | undefined | null)[]=[
15. 0.3,0.5,0.7,1,-50,0,10,undefined,null
16. ]
17. build() {
18. Row() {
19. Column() {
20. Text(this.OpacityList[this.OpacityIndex] + "")
21. Button("Opacity")
22. .onClick(()=> {
23. this.OpacityIndex++
24. if(this.OpacityIndex > this.OpacityList.length - 1){
25. this.OpacityIndex = 0
26. }
27. })
28. Image($r('app.media.image'))
29. .margin({ top: 10 })
30. .width("100%")
31. .draggable(true)
32. .dragPreviewOptions({modifier: this.myModifier.opacity(this.OpacityList[this.OpacityIndex]) as ImageModifier})
33. }
34. .width("50%")
35. .height("50%")
36. }
37. }
38. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163835.07270493567944599828091592583068:50001231000000:2800:E5877FEF8420BBA95583C8B9BEEE41B55EDD849AB8F7DBF09A88DED32E032D7E.gif)

### 示例7（图片拖拽设置）

示例7展示了不同图片（在线图片资源、本地图片资源和PixelMap）在拖拽时组件的设置。

使用网络图片时，需要申请权限ohos.permission.INTERNET。具体申请方式请参考[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { uniformTypeDescriptor, unifiedDataChannel } from '@kit.ArkData';
3. import { image } from '@kit.ImageKit';
4. import { request } from '@kit.BasicServicesKit';
5. import { fileIo } from '@kit.CoreFileKit';
6. import { buffer } from '@kit.ArkTS';
7. import { BusinessError } from '@kit.BasicServicesKit';

9. @Entry
10. @Component
11. struct ImageDrag {
12. @State targetImage1: string | PixelMap | null = null;
13. @State targetImage2: string | PixelMap | null = null;
14. @State targetImage3: string | PixelMap | null = null;
15. context: Context | undefined = this.getUIContext().getHostContext();
16. filesDir = this.context?.filesDir;

18. public async createPixelMap(pixelMap: unifiedDataChannel.SystemDefinedPixelMap): Promise<image.PixelMap | null> {
19. let mWidth: number = (pixelMap.details?.width ?? -1) as number;
20. let mHeight: number = (pixelMap.details?.height ?? -1) as number;
21. let mPixelFormat: image.PixelMapFormat =
22. (pixelMap.details?.['pixel-format'] ?? image.PixelMapFormat.UNKNOWN) as image.PixelMapFormat;
23. let mItemPixelMapData: Uint8Array = pixelMap.rawData;
24. const opts: image.InitializationOptions = {
25. editable: false, pixelFormat: mPixelFormat, size: {
26. height: mHeight,
27. width: mWidth
28. }
29. };
30. const buffer: ArrayBuffer = mItemPixelMapData.buffer.slice(mItemPixelMapData.byteOffset,
31. mItemPixelMapData.byteLength + mItemPixelMapData.byteOffset);
32. try {
33. let pixelMap: image.PixelMap = await image.createPixelMap(buffer, opts);
34. return pixelMap;
35. } catch (err) {
36. console.error('dragtest--> getPixelMap', err);
37. return null;
38. }
39. }

41. build() {
42. Column() {
43. Flex({ direction: FlexDirection.Row, justifyContent: FlexAlign.Center }) {
44. // 在线图片资源拖出
45. Column() {
46. Text('Online Image').fontSize(14)
47. Image('https://www.example.com/xxx.png')// 请填写一个具体的网络图片地址
48. .objectFit(ImageFit.Contain)
49. .draggable(true)
50. .onDragStart(() => {
51. })
52. .width(100)
53. .height(100)
54. }
55. .border({
56. width: 2,
57. color: Color.Gray,
58. radius: 5,
59. style: BorderStyle.Dotted
60. })
61. .alignItems(HorizontalAlign.Center).justifyContent(FlexAlign.Center)

63. // 本地图片资源拖出
64. Column() {
65. Text('Local Image').fontSize(14)
66. Image($r('app.media.example'))
67. .objectFit(ImageFit.Contain)
68. .draggable(true)
69. .onDragStart(() => {
70. })
71. .width(100)
72. .height(100)
73. }
74. .border({
75. width: 2,
76. color: Color.Gray,
77. radius: 5,
78. style: BorderStyle.Dotted
79. })
80. .alignItems(HorizontalAlign.Center).justifyContent(FlexAlign.Center)

82. // PixelMap拖出
83. Column() {
84. Text('PixelMap').fontSize(14)
85. Image(this.context?.resourceManager.getDrawableDescriptor($r('app.media.example').id).getPixelMap())
86. .objectFit(ImageFit.Contain)
87. .draggable(true)
88. .onDragStart(() => {
89. })
90. .width(100)
91. .height(100)
92. }
93. .border({
94. width: 2,
95. color: Color.Gray,
96. radius: 5,
97. style: BorderStyle.Dotted
98. })
99. .alignItems(HorizontalAlign.Center).justifyContent(FlexAlign.Center)
100. }

102. // 落入数据类型为Image
103. Text('Data type is Image').fontSize(14).margin({ top: 10 })
104. Column() {
105. Image(this.targetImage1)
106. .objectFit(ImageFit.Contain)
107. .width('70%')
108. .height('70%')
109. .allowDrop([uniformTypeDescriptor.UniformDataType.IMAGE])
110. .onDrop((event: DragEvent, extraParams: string) => {
111. if (extraParams === null || extraParams === undefined) {
112. return;
113. }
114. // 通过extraParams获取图片
115. let arr: Record<string, object> = JSON.parse(extraParams) as Record<string, object>;
116. let uri = arr['extraInfo'];
117. if (typeof uri == 'string') {
118. this.targetImage1 = uri;
119. try {
120. request.downloadFile(this.context, {
121. url: uri,
122. filePath: this.filesDir + '/example.png'
123. }).then((downloadTask: request.DownloadTask) => {
124. let file = fileIo.openSync(this.filesDir + '/example.png', fileIo.OpenMode.READ_WRITE);
125. let arrayBuffer = new ArrayBuffer(1024);
126. let readLen = fileIo.readSync(file.fd, arrayBuffer);
127. let buf = buffer.from(arrayBuffer, 0, readLen);
128. console.info(`The content of file: ${buf.toString()}`);
129. fileIo.closeSync(file);
130. })
131. } catch (error) {
132. }
133. }
134. })
135. }
136. .width('70%')
137. .height('25%')
138. .border({
139. width: 2,
140. color: Color.Gray,
141. radius: 5,
142. style: BorderStyle.Dotted
143. })
144. .alignItems(HorizontalAlign.Center)
145. .justifyContent(FlexAlign.Center)

147. Column() {
148. Image(this.targetImage2)
149. .objectFit(ImageFit.Contain)
150. .width('70%')
151. .height('70%')
152. .allowDrop([uniformTypeDescriptor.UniformDataType.IMAGE])
153. .onDrop((event: DragEvent, extraParams: string) => {
154. // 通过uniformTypeDescriptor获取图片
155. let data: UnifiedData = event.getData();
156. let records: Array<unifiedDataChannel.UnifiedRecord> = data.getRecords();
157. if (records[0].getType() === uniformTypeDescriptor.UniformDataType.IMAGE) {
158. let image: unifiedDataChannel.Image = records[0] as unifiedDataChannel.Image;
159. this.targetImage2 = image.imageUri;
160. }
161. })
162. }
163. .width('70%')
164. .height('25%')
165. .border({
166. width: 2,
167. color: Color.Gray,
168. radius: 5,
169. style: BorderStyle.Dotted
170. })
171. .alignItems(HorizontalAlign.Center)
172. .justifyContent(FlexAlign.Center)

174. // 落入数据类型为PixelMap
175. Text('Data type is PixelMap').fontSize(14).margin({ top: 10 })
176. Column() {
177. Image(this.targetImage3)
178. .objectFit(ImageFit.Contain)
179. .width('70%')
180. .height('70%')
181. .allowDrop([uniformTypeDescriptor.UniformDataType.OPENHARMONY_PIXEL_MAP])
182. .onDrop(async (event: DragEvent, extraParams: string) => {
183. // 通过uniformTypeDescriptor获取图片
184. let data: UnifiedData = event.getData();
185. let records: Array<unifiedDataChannel.UnifiedRecord> = data.getRecords();
186. if (records[0].getType() === uniformTypeDescriptor.UniformDataType.OPENHARMONY_PIXEL_MAP) {
187. let record: unifiedDataChannel.SystemDefinedPixelMap =
188. records[0] as unifiedDataChannel.SystemDefinedPixelMap;
189. this.targetImage3 = await this.createPixelMap(record);

191. // 落盘到本地
192. const imagePackerApi = image.createImagePacker();
193. let packOpts: image.PackingOption = { format: "image/jpeg", quality: 98 };
194. const path: string = this.context?.cacheDir + "/pixel_map.jpg";
195. let file = fileIo.openSync(path, fileIo.OpenMode.CREATE | fileIo.OpenMode.READ_WRITE);
196. imagePackerApi.packToFile(this.targetImage3, file.fd, packOpts).then(() => {
197. // 直接打包进文件
198. }).catch((error: BusinessError) => {
199. console.error('Failed to pack the image. And the error is: ' + error);
200. })
201. }
202. })
203. }
204. .width('70%')
205. .height('25%')
206. .border({
207. width: 2,
208. color: Color.Gray,
209. radius: 5,
210. style: BorderStyle.Dotted
211. })
212. .alignItems(HorizontalAlign.Center)
213. .justifyContent(FlexAlign.Center)

215. }.width('100%').height('100%')
216. }
217. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163835.87999754602858706975045449887659:50001231000000:2800:1D467AB01D609410160C0D9F5B64B8BBD864CAE37A7538C9D3EB54870733AB57.gif)

### 示例8（设置图片拖拽震动）

示例8通过设置enableHapticFeedback实现图片拖拽的震动效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct DragPreviewDemo{
5. @Builder MenuBuilder() {
6. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
7. Text("menu item 1")
8. .fontSize(15)
9. .width(100)
10. .height(40)
11. .textAlign(TextAlign.Center)
12. .fontColor(Color.Black)
13. .backgroundColor(Color.Pink)
14. Divider()
15. .height(5)
16. Text("menu item 2")
17. .fontSize(15)
18. .width(100)
19. .height(40)
20. .textAlign(TextAlign.Center)
21. .fontColor(Color.Black)
22. .backgroundColor(Color.Pink)
23. }
24. .width(100)
25. }

27. build() {
28. Row() {
29. Column() {
30. Image($r('app.media.app_icon'))
31. .width("30%")
32. .draggable(true)
33. .dragPreviewOptions({}, {isMultiSelectionEnabled:true, defaultAnimationBeforeLifting:true, enableHapticFeedback: true})
34. .bindContextMenu(this.MenuBuilder, ResponseType.LongPress)
35. .onDragStart(() => {
36. console.info("Image onDragStart")
37. })
38. }
39. .width("100%")
40. }
41. .height("100%")
42. }
43. }
```

### 示例9（自定义预览图）

示例9通过配置onlyForLifting实现自定义预览图，仅用于浮起效果以及配置isLiftingDisabled实现禁用浮起效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct LiftingExampleDemo {
5. @Builder
6. dragPreviewBuilder() {
7. Column() {
8. Text("dragPreview builder")
9. .width(150)
10. .height(50)
11. .fontSize(20)
12. .borderRadius(10)
13. .textAlign(TextAlign.Center)
14. .fontColor(Color.Black)
15. .backgroundColor(Color.Green)
16. }
17. }
18. @Builder
19. MenuBuilder() {
20. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
21. Text("menu 1")
22. .fontSize(25)
23. .width(200)
24. .height(60)
25. .textAlign(TextAlign.Center)
26. .fontColor(Color.Black)
27. .backgroundColor(Color.Green)
28. Divider()
29. .height(5)
30. Text("menu 2")
31. .fontSize(25)
32. .width(200)
33. .height(60)
34. .textAlign(TextAlign.Center)
35. .fontColor(Color.Black)
36. .backgroundColor(Color.Green)
37. }
38. .width(100)
39. }
40. build() {
41. Column() {
42. Column() {
43. Text("禁用浮起效果")
44. .fontSize(30)
45. .height(30)
46. .backgroundColor('#FFFFFF')
47. .margin({ top: 30 })
48. Image($r('app.media.startIcon'))
49. .width("40%")
50. .draggable(true)
51. .margin({ top: 15 })
52. .bindContextMenu(this.MenuBuilder, ResponseType.LongPress)
53. .onDragStart(() => {
54. })
55. .dragPreviewOptions({}, {
56. isLiftingDisabled: true
57. })
58. .dragPreview(this.dragPreviewBuilder, {
59. onlyForLifting: true,
60. delayCreating: true
61. })
62. }.width("%")
63. Column() {
64. Text("仅用于浮起效果")
65. .fontSize(30)
66. .height(30)
67. .backgroundColor('#FFFFFF')
68. .margin({ top: 80 })
69. Image($r('app.media.startIcon'))
70. .width("40%")
71. .draggable(true)
72. .margin({ top: 15 })
73. .onDragStart(() => {
74. })
75. .dragPreviewOptions({}, {
76. isLiftingDisabled: false
77. })
78. .dragPreview(this.dragPreviewBuilder, {
79. onlyForLifting: true,
80. delayCreating: true
81. })
82. }.width("100%")
83. }.height("100%")
84. }
85. }
```

自定义预览图用于浮起效果。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.00811244633903732525335500086382:50001231000000:2800:F68078A5D186ABC64FAAB96BA35726A9BA29F9F95EED39524D1B0E5BD326DE06.gif)

自定义预览图禁用浮起效果。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.40421756583916908757266159278632:50001231000000:2800:84C362CDB47E4BEBE41DBEC0262EEF23ED42975E57FBC65CB425F302C5F73147.gif)

### 示例10（以拖拽预览图初始尺寸计算跟手点位置）

示例10通过配置DragPreviewMode.ENABLE_TOUCH_POINT_CALCULATION_BASED_ON_FINAL_PREVIEW实现根据拖拽预览图的初始尺寸来计算拖拽过程中跟手点位置。当设置DragPreviewMode.ENABLE_MULTI_TILE_EFFECT时，该属性不生效。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct Index {
4. private iconStr: ResourceStr = $r("app.media.app_icon")

6. @Builder
7. MyPreview() {
8. Image($r('app.media.image'))
9. .width(100)
10. .height(100)
11. }

13. @Builder
14. MyMenuPreview() {
15. Column() {
16. Image($r('app.media.image'))
17. .width(100)
18. .height(100)
19. }
20. .backgroundColor(Color.Green)
21. .width(300)
22. .height(300)
23. }

25. @Builder
26. MyMenu() {
27. Menu() {
28. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
29. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
30. }
31. }

33. @Builder
34. SubMenu() {
35. Menu() {
36. MenuItem({ content: "复制", labelInfo: "Ctrl+C" })
37. MenuItem({ content: "粘贴", labelInfo: "Ctrl+V" })
38. }
39. }

41. build() {
42. NavDestination() {
43. Scroll() {
44. Column() {
45. Text("no ENABLE_TOUCH_POINT_CALCULATION_BASED_ON_FINAL_PREVIEW")
46. Image($r('app.media.image'))
47. .width(200)
48. .height(200)
49. .bindContextMenu(this.MyMenu, ResponseType.LongPress, {
50. preview: this.MyPreview
51. })
52. .dragPreview(this.MyMenuPreview)
53. .draggable(true)

55. Text("ENABLE_TOUCH_POINT_CALCULATION_BASED_ON_FINAL_PREVIEW")
56. Image($r('app.media.image'))
57. .width(200)
58. .height(200)
59. .bindContextMenu(this.MyMenu, ResponseType.LongPress, {
60. preview: this.MyPreview
61. })
62. .dragPreview(this.MyMenuPreview)
63. .draggable(true)
64. .dragPreviewOptions({
65. mode: [DragPreviewMode.ENABLE_TOUCH_POINT_CALCULATION_BASED_ON_FINAL_PREVIEW]
66. })
67. }.width('100%')
68. }
69. }
70. .height('100%')
71. .width('100%')
72. }
73. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.87750790713055276007735493226224:50001231000000:2800:A0C21C5824093FC4ABBD7331E137E41317FE6216F7AC7F50AEAABB28B62E18AC.gif)

### 示例11（长按浮起预览图与拖拽预览图过渡动效）

示例11通过配置DraggingSizeChangeEffect实现不同拖拽过渡效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct Index {
4. private iconStr: ResourceStr = $r("app.media.app_icon")

6. @Builder
7. MyPreview() {
8. Image($r('app.media.image'))
9. .width(200)
10. .height(200)
11. }

13. @Builder
14. MyMenuPreviewSame() {
15. Column() {
16. Image($r('app.media.image'))
17. .width(300)
18. .height(300)
19. }
20. }

22. @Builder
23. MyMenuPreview() {
24. Column() {
25. Image($r('app.media.startIcon'))
26. .width(300)
27. .height(300)
28. }
29. }

31. @Builder
32. MyMenu() {
33. Menu() {
34. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
35. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
36. }
37. }

39. @Builder
40. SubMenu() {
41. Menu() {
42. MenuItem({ content: "复制", labelInfo: "Ctrl+C" })
43. MenuItem({ content: "粘贴", labelInfo: "Ctrl+V" })
44. }
45. }

47. build() {
48. Column() {
49. Text("sizeChangeEffect: SIZE_TRANSITION，长按弹出菜单，拖拽移动后菜单预览图过渡到预览图，有缩放无叠加效果")
50. .margin({ top: 10 })
51. Image($r('app.media.image'))
52. .width(200)
53. .height(200)
54. .bindContextMenu(this.MyMenu, ResponseType.LongPress, {
55. preview: this.MyMenuPreviewSame
56. })
57. .dragPreview(this.MyPreview)
58. .dragPreviewOptions({
59. sizeChangeEffect: DraggingSizeChangeEffect.SIZE_TRANSITION
60. })
61. .draggable(true)

63. Text("sizeChangeEffect: SIZE_CONTENT_TRANSITION，长按弹出菜单，拖拽移动后菜单预览图和拖拽预览图两层叠加过渡")
64. .margin({ top: 10 })
65. Image($r('app.media.image'))
66. .width(200)
67. .height(200)
68. .bindContextMenu(this.MyMenu, ResponseType.LongPress, {
69. preview: this.MyMenuPreview
70. })
71. .dragPreview(this.MyPreview)
72. .dragPreviewOptions({
73. sizeChangeEffect: DraggingSizeChangeEffect.SIZE_CONTENT_TRANSITION
74. })
75. .draggable(true)
76. }
77. .height('100%')
78. .width('100%')
79. }
80. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.44667285931770907103495641669695:50001231000000:2800:0188FBC0233D979F6D647B21A2910A7E773DB53236C02B388411D99B93077D78.gif)
