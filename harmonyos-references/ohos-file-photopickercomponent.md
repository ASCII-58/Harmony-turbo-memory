---
title: '@ohos.file.PhotoPickerComponent (PhotoPicker组件)-ArkTS组件-Media Library Kit（媒体文件管理服务）-媒体
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-file-photopickercomponent
generated: '2025-10-18 13:34:06'
---

应用可以在布局中嵌入PhotoPicker组件，通过此组件，应用无需申请权限，即可实现媒体文件选择功能。在用户选择媒体文件后，应用即可访问用户选中的图片或视频文件。仅包含读权限。

需要注意的是PhotoPickerComponent不能嵌套使用，且不建议在PhotoPickerComponent上覆盖设置了overlay属性的组件，将导致PhotoPickerComponent无法接受手势事件。

应用嵌入组件后，用户可直接在PhotoPicker组件中选择图片或视频文件。

说明

该组件从API version 12开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. PhotoPickerComponent, PickerController, PickerOptions,
3. DataType, BaseItemInfo, ItemInfo, PhotoBrowserInfo, ItemType, ClickType,
4. MaxCountType, PhotoBrowserRange, PhotoBrowserUIElement,
5. ItemsDeletedCallback, ExceedMaxSelectedCallback, CurrentAlbumDeletedCallback
6. } from '@ohos.file.PhotoPickerComponent';
```

## 属性

支持设备PhonePC/2in1TabletTV

支持[通用属性](ts-component-general-attributes.md)。

## PhotoPickerComponent

支持设备PhonePC/2in1TabletTV

PhotoPickerComponent({

pickerOptions?: PickerOptions,

onSelect?: (uri: string) => void,

onDeselect?: (uri: string) => void,

onItemClicked?: (itemInfo: ItemInfo, clickType: ClickType) => boolean,

onEnterPhotoBrowser?: (photoBrowserInfo: PhotoBrowserInfo) => boolean,

onExitPhotoBrowser?: (photoBrowserInfo: PhotoBrowserInfo) => boolean,

onPickerControllerReady?: () => void,

onPhotoBrowserChanged?: (browserItemInfo: BaseItemInfo) => boolean,

onSelectedItemsDeleted?: ItemsDeletedCallback,

onExceedMaxSelected?: ExceedMaxSelectedCallback,

onCurrentAlbumDeleted?: CurrentAlbumDeletedCallback,

onVideoPlayStateChanged?: videoPlayStateChangedCallback,

pickerController: PickerController

})

应用可以在布局中嵌入PhotoPickerComponent组件，通过此组件，应用无需申请权限，即可访问公共目录中的图片或视频文件。

说明

如果当前PhotoPickerComponent组件嵌套在Tabs组件中使用，Tabs组件的左右滑动会与图片选择大图界面的左右滑动切换手势发生冲突。

可在进退大图的回调中设置Tabs组件是否支持滑动来规避，该问题将在后续版本修复。

**装饰器类型**：@Component

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| pickerOptions | [PickerOptions](ohos-file-photopickercomponent.md#pickeroptions) | 否 | - | picker配置参数信息。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| onSelect | (uri: string) => void | 否 | - | 用户在Picker组件中勾选图片时产生的回调事件，将图片uri报给应用。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| onDeselect | (uri: string) => void | 否 | - | 用户在Picker组件中取消勾选图片时产生的回调事件，同时也会将图片uri报给应用。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| onItemClicked | (itemInfo: [ItemInfo](ohos-file-photopickercomponent.md#iteminfo), clickType: [ClickType](ohos-file-photopickercomponent.md#clicktype)) => boolean | 否 | - | 用户在picker组件中点击item产生的回调事件。  点击图片（缩略图item）时，返回值为true则勾选此图片，否则不响应勾选，uri不授权；点击相机item，返回值为true则拉起系统相机，否则不拉起相机，由应用自行处理。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| onEnterPhotoBrowser | (photoBrowserInfo: [PhotoBrowserInfo](ohos-file-photopickercomponent.md#photobrowserinfo)) => boolean | 否 | - | 点击进入大图时产生的回调事件，将大图相关信息报给应用。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| onExitPhotoBrowser | (photoBrowserInfo: [PhotoBrowserInfo](ohos-file-photopickercomponent.md#photobrowserinfo)) => boolean | 否 | - | 退出大图时产生的回调事件，将大图相关信息报给应用。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| onPickerControllerReady | () => void | 否 | - | 当pickerController可用时产生的回调事件。  调用PickerController相关接口需在该回调后才能生效。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| onPhotoBrowserChanged | (browserItemInfo: [BaseItemInfo](ohos-file-photopickercomponent.md#baseiteminfo)) => boolean | 否 | - | 大图左右滑动时产生的回调事件，将大图相关信息报给应用。仅在多选模式下生效。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| onSelectedItemsDeleted13+ | [ItemsDeletedCallback](ohos-file-photopickercomponent.md#itemsdeletedcallback13) | 否 | - | 已勾选的图片被删除时产生的回调，并将被删除图片的相关信息回调给应用。  **元服务API**：从API version 13开始，该接口支持在元服务中使用。 |
| onExceedMaxSelected13+ | [ExceedMaxSelectedCallback](ohos-file-photopickercomponent.md#exceedmaxselectedcallback13) | 否 | - | 选择达到最大选择数量（最大图片选择数量或者是最大视频选择数量亦或是总的最大选择数量）之后再次点击勾选时产生的回调。  - 若选择的数量达到了最大图片选择数量且未达到总的最大选择数量则回调的参数exceedMaxCountType为[MaxCountType](ohos-file-photopickercomponent.md#maxcounttype).PHOTO_MAX_COUNT。  - 若选择的数量达到了最大视频选择数量且未达到总的最大选择数量则回调的参数exceedMaxCountType为[MaxCountType](ohos-file-photopickercomponent.md#maxcounttype).VIDEO_MAX_COUNT。  - 只要选择的数量达到了总的最大选择数量则回调的参数exceedMaxCountType为[MaxCountType](ohos-file-photopickercomponent.md#maxcounttype).TOTAL_MAX_COUNT。  **元服务API**：从API version 13开始，该接口支持在元服务中使用。 |
| onCurrentAlbumDeleted13+ | [CurrentAlbumDeletedCallback](ohos-file-photopickercomponent.md#currentalbumdeletedcallback13) | 否 | - | 当前相册被删除时产生的回调。  当前相册是指通过pickerController.[setData](ohos-file-photopickercomponent.md#setdata)([DataType](ohos-file-photopickercomponent.md#datatype).SET_ALBUM_URI, currentAlbumUri)接口设置给宫格组件的相册，即“currentAlbumUri”。  当前相册被删除后若使用方刷新自己的相册标题栏，使用方可以设置自己的标题栏名称为默认的相册名例如“图片和视频”、“图片”或“视频”，然后通过pickerController.[setData](ohos-file-photopickercomponent.md#setdata)([DataType](ohos-file-photopickercomponent.md#datatype).SET_ALBUM_URI, '')接口传空串去刷新宫格页为默认相册。  **元服务API**：从API version 13开始，该接口支持在元服务中使用。 |
| onVideoPlayStateChanged14+ | [videoPlayStateChangedCallback](ohos-file-photopickercomponent.md#videoplaystatechangedcallback14) | 否 | - | 大图页视频播放状态改变时回调。  **元服务API**：从API version 14开始，该接口支持在元服务中使用。 |
| pickerController | [PickerController](ohos-file-photopickercomponent.md#pickercontroller) | 否 | @ObjectLink | 应用可通过PickerController向Picker组件发送数据。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |

## PickerOptions

支持设备PhonePC/2in1TabletTV

Picker配置选项，继承自[BaseSelectOptions](arkts-apis-photoaccesshelper-class.md#baseselectoptions10)。

Picker配置选项。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| checkBoxColor | string | 否 | 勾选框的背景色。格式为8位十六进制颜色代码。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundColor | string | 否 | picker宫格页面背景色。格式为8位十六进制颜色代码。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| isRepeatSelectSupported | boolean | 否 | 是否支持单张图片重复选择。true表示支持。默认不支持。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| checkboxTextColor | string | 否 | 勾选框内文本颜色。格式为8位十六进制颜色代码。 （该能力暂不支持）。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| photoBrowserBackgroundColorMode | [PickerColorMode](ohos-file-photopickercomponent.md#pickercolormode) | 否 | 大图背景颜色。包括跟随系统、浅色模式以及深色模式，默认为跟随系统。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| maxSelectedReminderMode | [ReminderMode](ohos-file-photopickercomponent.md#remindermode) | 否 | 选择数量达到最大时的提示方式。包括弹toast提示、不提示以及蒙层提示，默认为弹toast提示。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| orientation | [PickerOrientation](ohos-file-photopickercomponent.md#pickerorientation) | 否 | 宫格页面滑动预览方向，包括水平和竖直两个方向，默认为竖直方向。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectMode | [SelectMode](ohos-file-photopickercomponent.md#selectmode) | 否 | 选择模式。包括多选和单选，默认为多选。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| maxPhotoSelectNumber | number | 否 | 图片最大的选择数量。最大值为500，受到最大选择总数的限制。默认为500。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| maxVideoSelectNumber | number | 否 | 视频最大的选择数量。最大值为500，受到最大选择总数的限制。默认为500。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| isSlidingSelectionSupported13+ | boolean | 否 | 是否支持滑动多选，true表示支持。默认不支持。重复选择场景不支持滑动多选。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| photoBrowserCheckboxPosition13+ | [number, number] | 否 | 设置大图页checkbox的位置。第一个参数为X方向偏移量，第二个参数为Y方向偏移量。传参范围0-1，代表距离组件左上角0%-100%的偏移量。默认值为[0, 0]。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| gridMargin14+ | [Margin](ts-universal-attributes-size.md#margin) | 否 | 设置组件宫格页margin。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| photoBrowserMargin14+ | [Margin](ts-universal-attributes-size.md#margin) | 否 | 设置组件大图页margin。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |
| singleLineConfig20+ | [SingleLineConfig](ohos-file-photopickercomponent.md#singlelineconfig20) | 否 | 设置组件宫格页单行显示模式。单行模式下，组件不提供打开大图浏览相关功能。组件不支持大图相关回调，PickerController不支持大图相关的接口，接口调用将无效。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| uiComponentColorMode20+ | [PickerColorMode](ohos-file-photopickercomponent.md#pickercolormode) | 否 | Picker的颜色模式。Picker宫格界面除背景色之外其他组件的深浅色风格，包括搜索框、相机入口、安全使用图库提示组件、推荐气泡等组件，一般与backgroundColor配合使用。默认为PickerColorMode.AUTO，跟随系统深浅色切换。  该属性一般设置PickerColorMode.LIGHT时不与深颜色的backgroundColor搭配；设置PickerColorMode.DARK时不与浅颜色的backgroundColor搭配，否则会出现组件背景或文字无法看清楚的问题。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| gridStartOffset20+ | number | 否 | 组件宫格缩略图第一行与组件顶部的预留空间。默认值0，单位vp。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| gridEndOffset20+ | number | 否 | 组件宫格缩略图最后一行与组件底部的预留空间。默认值0，单位vp。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## ItemsDeletedCallback13+

支持设备PhonePC/2in1TabletTV

type ItemsDeletedCallback = (baseItemInfos: Array<BaseItemInfo>) => void

已勾选的图片被删除时产生的回调事件。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| baseItemInfos | Array<[BaseItemInfo](ohos-file-photopickercomponent.md#baseiteminfo)> | 是 | 照片的基本信息。 |

## ExceedMaxSelectedCallback13+

支持设备PhonePC/2in1TabletTV

type ExceedMaxSelectedCallback = (exceedMaxCountType: MaxCountType) => void

选择达到最大选择数量之后再次点击勾选时的回调事件。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| exceedMaxCountType | [MaxCountType](ohos-file-photopickercomponent.md#maxcounttype) | 是 | 达到最大选择数量的类型。类型包含图片最大选择数量、视频最大选择数量以及总的最大选择数量。 |

## CurrentAlbumDeletedCallback13+

支持设备PhonePC/2in1TabletTV

type CurrentAlbumDeletedCallback = () => void

当前相册被删除时的回调事件。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

## videoPlayStateChangedCallback14+

支持设备PhonePC/2in1TabletTV

type videoPlayStateChangedCallback = (state: VideoPlayerState) => void

大图页视频播放状态改变时回调。

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| state | [VideoPlayerState](ohos-file-photopickercomponent.md#videoplayerstate14) | 是 | 视频播放状态。 |

## PickerController

支持设备PhonePC/2in1TabletTV

应用可通过PickerController向picker组件发送数据。

**装饰器类型**：@Observed

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

### setData

支持设备PhonePC/2in1TabletTV

setData(dataType: DataType, data: Object): void

应用可通过该接口向picker组件发送数据，并通过DataType来区分具体发送什么类型的数据。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| dataType | [DataType](ohos-file-photopickercomponent.md#datatype) | 是 | 发送数据的数据类型。 |
| data | Object | 是 | 发送的数据。 |

### setMaxSelected

支持设备PhonePC/2in1TabletTV

setMaxSelected(maxSelected: MaxSelected): void

应用可通过该接口，实时地设置图片的最大选择数量、视频的最大选择数量以及总的最大选择数量。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| maxSelected | [MaxSelected](ohos-file-photopickercomponent.md#maxselected) | 是 | 最大选择数量。 |

### setPhotoBrowserItem

支持设备PhonePC/2in1TabletTV

setPhotoBrowserItem(uri: string, photoBrowserRange?: PhotoBrowserRange): void

应用可通过该接口,切换picker组件至大图浏览模式浏览图片；当已处于大图浏览模式时，切换浏览的图片。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uri | string | 是 | 指定大图浏览的图片uri。仅支持指定用户已选择的图片，未选择的图片不生效。 |
| photoBrowserRange | [PhotoBrowserRange](ohos-file-photopickercomponent.md#photobrowserrange) | 否 | 打开大图浏览模式后，左右滑动切换浏览图片的范围，可配置仅浏览用户选择的或浏览全部图片，视频。默认：PhotoBrowserRange.ALL。浏览全部图片，视频。 |

### exitPhotoBrowser13+

支持设备PhonePC/2in1TabletTV

exitPhotoBrowser(): void

应用可通过该接口，向picker发送退出大图的通知。

**元服务API**：从API version 13开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

### setPhotoBrowserUIElementVisibility13+

支持设备PhonePC/2in1TabletTV

setPhotoBrowserUIElementVisibility(elements: Array<PhotoBrowserUIElement>, isVisible: boolean): void

应用可通过该接口，设置大图页大图预览组件外其他UI元素是否可见。不设置则默认可见。

**元服务API**：从API version 13开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| elements | Array<[PhotoBrowserUIElement](ohos-file-photopickercomponent.md#photobrowseruielement13)> | 是 | 大图页大图预览组件外其他UI元素。 |
| isVisible | boolean | 是 | 是否可见。true表示可见，默认为false。 |

### replacePhotoPickerPreview15+

支持设备PhonePC/2in1TabletTV

replacePhotoPickerPreview(originalUri: string, newUri: string, callback: AsyncCallback<void>): void

应用可通过该接口，将photoPicker中用户勾选的图片替换为应用后期编辑修改后的图片。

**元服务API**：从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| originalUri | string | 是 | 原uri，将会被替换掉的uri。 |
| newUri | string | 是 | 新uri，即替换后的uri。基于originalUri修改后期望在photoPicker上替换originalUri显示的，暂存在应用沙箱的图片/视频uri。 |
| callback | AsyncCallback<void> | 是 | 调用接口完成替换后的回调。 |

### saveTrustedPhotoAssets15+

支持设备PhonePC/2in1TabletTV

saveTrustedPhotoAssets(trustedUris: Array<string>, callback: AsyncCallback<Array<string>>, configs?: Array<photoAccessHelper.PhotoCreationConfig>, saveMode?: SaveMode): void

应用可通过该接口，保存对应uri列表的文件。使用时，一般结合[replacePhotoPickerPreview](ohos-file-photopickercomponent.md#replacephotopickerpreview15)接口使用，将替换显示成功后的应用沙箱图片/视频newUris保存到图库。

**元服务API**：从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| trustedUris | Array<string> | 是 | 需要保存到图库的应用沙箱图片/视频uri。trustedUris一般来自[replacePhotoPickerPreview](ohos-file-photopickercomponent.md#replacephotopickerpreview15)替换显示成功的newUri。 |
| callback | AsyncCallback<Array<string>> | 是 | 返回保存后新生成的媒体库文件对应的uri。 |
| configs | Array<[photoAccessHelper.PhotoCreationConfig](arkts-apis-photoaccesshelper-i.md#photocreationconfig12)> | 否 | 需要保存的文件对应的配置参数。 |
| saveMode | [SaveMode](ohos-file-photopickercomponent.md#savemode15) | 否 | 图片保存模式。 |

## BaseItemInfo

支持设备PhonePC/2in1TabletTV

图片、视频相关信息。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uri | string | 否 | 图片、视频的uri（itemType为ThUMBNAIL时支持，否则为空）。 |
| mimeType | string | 否 | 图片、视频的mimeType（itemType为ThUMBNAIL时支持，否则为空）。 |
| width | number | 否 | 图片、视频的宽（单位：像素）（itemType为ThUMBNAIL时支持，否则为空）。 |
| height | number | 否 | 图片、视频的高（单位：像素）（itemType为ThUMBNAIL时支持，否则为空）。 |
| size | number | 否 | 图片、视频的大小（单位：字节）（itemType为ThUMBNAIL时支持，否则为空）。 |
| duration | number | 否 | 视频的时长（单位：毫秒），图片时返回-1（itemType为ThUMBNAIL时支持，否则为空）。 |

## ItemInfo

支持设备PhonePC/2in1TabletTV

继承自[BaseItemInfo](ohos-file-photopickercomponent.md#baseiteminfo)，增加私有参数itemType。

图片、视频相关信息。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| itemType | [ItemType](ohos-file-photopickercomponent.md#itemtype) | 否 | 被点击的item类型。包括缩略图item和相机item。 |

## PhotoBrowserInfo

支持设备PhonePC/2in1TabletTV

大图相关信息。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| animatorParams | [AnimatorParams](ohos-file-photopickercomponent.md#animatorparams) | 否 | 进入、退出大图界面时的动效参数。 |

## AnimatorParams

支持设备PhonePC/2in1TabletTV

进退大图动效参数。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| duration | number | 否 | 动效时长（单位：毫秒）。 |
| curve | [Curve](js-apis-curve.md#curve) | [ICurve](js-apis-curve.md#icurve9) | string | 否 | 动效曲线。 |

## MaxSelected

支持设备PhonePC/2in1TabletTV

最大选择数量。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| data | Map<[MaxCountType](ohos-file-photopickercomponent.md#maxcounttype), number> | 否 | 最大选择数量（包含图片的最大选择数量、视频的最大选择数量以及总的最大选择数量） |

## SingleLineConfig20+

支持设备PhonePC/2in1TabletTV

单行显示模式配置项。单行模式下，组件不提供打开大图浏览相关功能。组件不支持大图相关回调，PickerController不支持大图相关的接口，接口调用将无效。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| itemDisplayRatio | [ItemDisplayRatio](ohos-file-photopickercomponent.md#itemdisplayratio20) | 否 | 宫格显示宽高比，支持1:1，原图宽高比两种模式，默认为宽高比1:1显示。 |
| itemBorderRadius | [Length](ts-types.md#length) | [BorderRadiuses](ts-types.md#borderradiuses9) | [LocalizedBorderRadiuses](ts-types.md#localizedborderradiuses12) | 否 | 宫格圆角属性。 |
| itemGap | [Length](ts-types.md#length) | 否 | 宫格间距。 |

## DataType

支持设备PhonePC/2in1TabletTV

枚举，PickerController向picker组件发送数据的数据类型。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SET_SELECTED_URIS | 1 | 发送已选择的数据列表，通知picker组件勾选状态刷新，需要传入string数组类型。  例如：应用在自己的页面中删除某张图片后，需要把剩下的已选择的数据列表通过setData接口通知到picker组件，从而触发picker组件勾选框状态刷新正确。 |
| SET_ALBUM_URI | 2 | 发送已选择相册，通知picker组件刷新相册，需要传入string类型。  例如：应用在自己的页面中选择相册后，需要把已选择的相册uri通过setData接口通知到picker组件，从而触发picker组件刷新相册数据。 |

## ItemType

支持设备PhonePC/2in1TabletTV

被点击item的类型。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| THUMBNAIL | 0 | 图片、视频item（缩略图item）。 |
| CAMERA | 1 | 相机item。 |

## ClickType

支持设备PhonePC/2in1TabletTV

点击操作的类型。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SELECTED | 0 | 选择操作（勾选图片或者点击相机item）。 |
| DESELECTED | 1 | 取消选择操作（取消勾选图片）。 |

## PickerOrientation

支持设备PhonePC/2in1TabletTV

Picker宫格页面滑动预览的方向。

从API20开始，该能力支持配置；在API12-19，该能力设置不生效，默认为竖直方向。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| VERTICAL | 0 | 竖直方向。 |
| HORIZONTAL | 1 | 水平方向。 |

## SelectMode

支持设备PhonePC/2in1TabletTV

选择模式。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SINGLE_SELECT | 0 | 单选模式。 |
| MULTI_SELECT | 1 | 多选模式。 |

## PickerColorMode

支持设备PhonePC/2in1TabletTV

Picker的颜色模式。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| AUTO | 0 | 跟随系统。 |
| LIGHT | 1 | 浅色模式。 |
| DARK | 2 | 深色模式。 |

## ReminderMode

支持设备PhonePC/2in1TabletTV

最大选择数量提示方式。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NONE | 0 | 不提示。 |
| TOAST | 1 | 弹toast提示。 |
| MASK | 2 | 蒙灰提示。 |

## MaxCountType

支持设备PhonePC/2in1TabletTV

最大选择数量的类型。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| TOTAL_MAX_COUNT | 0 | 总的最大选择数量。 |
| PHOTO_MAX_COUNT | 1 | 图片的最大选择数量（不能大于总的最大选择数量）。 |
| VIDEO_MAX_COUNT | 2 | 视频的最大选择数量（不能大于总的最大选择数量）。 |

## PhotoBrowserRange

支持设备PhonePC/2in1TabletTV

打开大图浏览模式后，左右滑动切换浏览图片的范围。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ALL | 0 | 全部图片，视频。 |
| SELECTED_ONLY | 1 | 仅用户已选择的图片，视频。 |

## PhotoBrowserUIElement13+

支持设备PhonePC/2in1TabletTV

大图页大图预览组件外其他UI元素。

**元服务API**：从API version 13开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CHECKBOX | 0 | 大图页勾选框。 |
| BACK_BUTTON | 1 | 大图页返回按钮。 |

## SaveMode15+

支持设备PhonePC/2in1TabletTV

图片/视频保存模式。

**元服务API**：从API version 15开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SAVE_AS | 0 | 另存为新的图片/视频。 |
| OVERWRITE | 1 | 覆盖原有图片/视频，覆盖后支持在图库中将保存内容回退，还原成原始图片/视频。 |

## VideoPlayerState14+

支持设备PhonePC/2in1TabletTV

视频播放状态。

**元服务API**：从API version 14开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PLAYING | 0 | 视频播放中。 |
| PAUSED | 1 | 视频播放暂停。 |
| STOPPED | 2 | 视频播放停止。 |
| SEEK_START | 3 | 开始拖拽进度条。 |
| SEEK_FINISH | 4 | 结束拖拽进度条。 |

## ItemDisplayRatio20+

支持设备PhonePC/2in1TabletTV

单行布局宫格显示宽高比模式，包括1:1和原图宽高比两种模式。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SQUARE_RATIO | 0 | 1:1比例显示。 |
| ORIGINAL_SIZE_RATIO | 1 | 原图宽高比显示。 |

## 示例

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import {
3. PhotoPickerComponent,
4. PickerController,
5. PickerOptions,
6. DataType,
7. BaseItemInfo,
8. ItemInfo,
9. PhotoBrowserInfo,
10. ItemType,
11. ClickType,
12. MaxCountType,
13. PhotoBrowserRange,
14. PhotoBrowserUIElement,
15. ItemsDeletedCallback,
16. ExceedMaxSelectedCallback,
17. CurrentAlbumDeletedCallback,
18. videoPlayStateChangedCallback,
19. VideoPlayerState
20. } from '@ohos.file.PhotoPickerComponent';
21. import { dataSharePredicates } from '@kit.ArkData';
22. import { photoAccessHelper } from '@kit.MediaLibraryKit';
23. import { common } from '@kit.AbilityKit';

25. @Entry
26. @Component
27. struct PickerDemo {
28. pickerOptions: PickerOptions = new PickerOptions();
29. @State pickerController: PickerController = new PickerController();
30. @State selectUris: string[] = [];
31. @State currentUri: string = '';
32. @State isBrowserShow: boolean = false;
33. private selectedItemsDeletedCallback: ItemsDeletedCallback =
34. (baseItemInfos: Array<BaseItemInfo>) => this.onSelectedItemsDeleted(baseItemInfos);
35. private exceedMaxSelectedCallback: ExceedMaxSelectedCallback =
36. (exceedMaxCountType: MaxCountType) => this.onExceedMaxSelected(exceedMaxCountType);
37. private currentAlbumDeletedCallback: CurrentAlbumDeletedCallback = () => this.onCurrentAlbumDeleted();
38. private videoPlayStateChangedCallback: videoPlayStateChangedCallback =
39. (state: VideoPlayerState) => this.videoPlayStateChanged(state);
40. private thumbnail: PixelMap[] = [];
41. private assets: photoAccessHelper.PhotoAsset[] = [];

43. aboutToAppear() {
44. this.pickerOptions.MIMEType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_VIDEO_TYPE;
45. this.pickerOptions.maxSelectNumber = 5;
46. this.pickerOptions.isSearchSupported = false;
47. this.pickerOptions.isPhotoTakingSupported = false;
48. this.pickerOptions.photoBrowserCheckboxPosition = [0.5, 0.5];
49. // 其他属性.....
50. }

52. private onSelect(uri: string): void {
53. // 添加。
54. if (uri) {
55. this.selectUris.push(uri);
56. }
57. }

59. private onDeselect(uri: string): void {
60. // 移除。
61. if (uri) {
62. this.selectUris = this.selectUris.filter((item: string) => {
63. return item != uri;
64. })
65. }
66. }

68. private onItemClicked(itemInfo: ItemInfo, clickType: ClickType): boolean {
69. if (!itemInfo) {
70. return false;
71. }
72. let type: ItemType | undefined = itemInfo.itemType;
73. let uri: string | undefined = itemInfo.uri;
74. if (type === ItemType.CAMERA) {
75. // 点击相机item。
76. return true; // 返回true则拉起系统相机，若应用需要自行处理则返回false。
77. } else {
78. if (clickType === ClickType.SELECTED) {
79. // 应用做自己的业务处理（注：非长耗时操作，例如opensync大文件）。
80. if (uri) {
81. this.selectUris.push(uri);
82. this.pickerOptions.preselectedUris = [...this.selectUris];
83. }
84. return true; // 返回true则勾选，否则不响应勾选。
85. } else {
86. if (uri) {
87. this.selectUris = this.selectUris.filter((item: string) => {
88. return item != uri;
89. });
90. this.pickerOptions.preselectedUris = [...this.selectUris];
91. }
92. }
93. return true;
94. }
95. }

97. private onEnterPhotoBrowser(photoBrowserInfo: PhotoBrowserInfo): boolean {
98. // 进入大图的回调。
99. this.isBrowserShow = true;
100. return true;
101. }

103. private onExitPhotoBrowser(photoBrowserInfo: PhotoBrowserInfo): boolean {
104. // 退出大图的回调。
105. this.isBrowserShow = false;
106. return true;
107. }

109. private onPickerControllerReady(): void {
110. // 接收到该回调后，便可通过pickerController相关接口向picker发送数据，在此之前不生效。
111. let elements: number[] = [PhotoBrowserUIElement.BACK_BUTTON];
112. this.pickerController.setPhotoBrowserUIElementVisibility(elements, false); // 设置大图页不显示返回按钮。
113. }

115. private onPhotoBrowserChanged(browserItemInfo: BaseItemInfo): boolean {
116. // 大图左右滑动的回调。
117. this.currentUri = browserItemInfo.uri ?? '';
118. return true;
119. }

121. private onSelectedItemsDeleted(baseItemInfos: Array<BaseItemInfo>): void {
122. // 已勾选图片被删除时的回调。
123. }

125. private onExceedMaxSelected(exceedMaxCountType: MaxCountType): void {
126. // 超过最大选择数量再次点击时的回调。
127. }

129. private onCurrentAlbumDeleted(): void {
130. // 当前相册被删除时的回调。
131. }

133. private videoPlayStateChanged(state: VideoPlayerState): void {
134. // 当视频播放状态变化时回调。
135. }
136. build() {
137. Flex({
138. direction: FlexDirection.Column,
139. justifyContent: FlexAlign.Center,
140. alignItems: ItemAlign.Center
141. }) {
142. Column() {
143. if (this.isBrowserShow) {
144. // 这里模拟应用自己的大图返回按钮。
145. Row() {
146. Button("退出大图").width('33%').height('8%').onClick(() => {
147. this.pickerController.exitPhotoBrowser();
148. })
149. }.margin({ bottom: 20 })
150. }

152. PhotoPickerComponent({
153. pickerOptions: this.pickerOptions,
154. // onSelect: (uri: string): void => this.onSelect(uri),
155. // onDeselect: (uri: string): void => this.onDeselect(uri),
156. onItemClicked: (itemInfo: ItemInfo, clickType: ClickType): boolean => this.onItemClicked(itemInfo,
157. clickType), // 该接口可替代上面两个接口。
158. onEnterPhotoBrowser: (photoBrowserInfo: PhotoBrowserInfo): boolean => this.onEnterPhotoBrowser(photoBrowserInfo),
159. onExitPhotoBrowser: (photoBrowserInfo: PhotoBrowserInfo): boolean => this.onExitPhotoBrowser(photoBrowserInfo),
160. onPickerControllerReady: (): void => this.onPickerControllerReady(),
161. onPhotoBrowserChanged: (browserItemInfo: BaseItemInfo): boolean => this.onPhotoBrowserChanged(browserItemInfo),
162. onSelectedItemsDeleted: this.selectedItemsDeletedCallback,
163. onExceedMaxSelected: this.exceedMaxSelectedCallback,
164. onCurrentAlbumDeleted: this.currentAlbumDeletedCallback,
165. onVideoPlayStateChanged: this.videoPlayStateChangedCallback,
166. pickerController: this.pickerController,
167. }).height('60%').width('100%')

169. // 这里模拟应用侧底部的选择栏。
170. if (this.isBrowserShow) {
171. Row() {
172. ForEach(this.assets, async (asset: photoAccessHelper.PhotoAsset, index) => {
173. if (asset.uri === this.currentUri) {
174. Image(this.thumbnail[index])
175. .height('10%')
176. .width('10%')
177. .onClick(() => {
178. })
179. .borderWidth(1)
180. .borderColor('red')
181. } else {
182. Image(this.thumbnail[index]).height('10%').width('10%').onClick(() => {
183. this.pickerController.setData(DataType.SET_SELECTED_URIS, this.selectUris);
184. this.pickerController.setPhotoBrowserItem(asset.uri, PhotoBrowserRange.ALL);
185. })
186. }
187. }, (uri: string) => JSON.stringify(uri))
188. }
189. } else {
190. Button('预览').width('33%').height('5%').onClick(async () => {
191. if (this.selectUris.length > 0) {
192. this.thumbnail = [];
193. this.assets = [];
194. for (let selectUri of this.selectUris) {
195. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
196. predicates.equalTo(photoAccessHelper.PhotoKeys.URI, selectUri);
197. let fetchOptions: photoAccessHelper.FetchOptions = {
198. fetchColumns: [],
199. predicates: predicates
200. };
201. let context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
202. let photoHelper = photoAccessHelper.getPhotoAccessHelper(context);
203. let fetchResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> =
204. await photoHelper.getAssets(fetchOptions);
205. let asset = await fetchResult.getFirstObject()
206. this.assets.push(asset);
207. this.thumbnail.push(await asset.getThumbnail())
208. }
209. this.pickerController.setPhotoBrowserItem(this.selectUris[0], PhotoBrowserRange.SELECTED_ONLY);
210. }
211. })
212. }
213. }
214. }
215. }
216. }
```
