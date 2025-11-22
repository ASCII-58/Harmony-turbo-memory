---
title: FolderStack-系统预置UI组件库-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-folderstack
generated: '2025-10-18 07:00:09'
---

FolderStack继承于Stack(层叠布局)控件，新增了[折叠屏悬停](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)能力，通过在配置项[FolderStackOptions](ts-container-folderstack.md#folderstackoptions18对象说明)的upperItems数组上设置子组件id，使相应子组件自动避让折叠屏折痕区后移到上半屏。

说明

该组件从API version 11开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

该组件的悬停态能力针对[双折叠](https://developer.huawei.com/consumer/cn/doc/design-guides/foldable-0000002352875141)设计，只在双折叠设备生效。

当该组件的父组件为[if/else条件渲染节点](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)时，折叠屏悬停能力将会失效。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

可以包含多个子组件。

## 接口

支持设备PhonePC/2in1TabletTVWearable

FolderStack(options?: FolderStackOptions)

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [FolderStackOptions](ts-container-folderstack.md#folderstackoptions18对象说明) | 否 | FolderStack的配置项。 |

## FolderStackOptions18+对象说明

支持设备PhonePC/2in1TabletTVWearable

说明

为规范匿名对象的定义，API 18版本修改了此处的元素定义。其中，保留了历史匿名对象的起始版本信息，会出现外层元素@since版本号高于内层元素版本号的情况，但这不影响接口的使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| upperItems11+ | Array<string> | 否 | 是 | FolderStack的配置项。  upperItems：定义悬停态会被移到上半屏的子组件的id，组件id在此数组中的子组件悬停触发时自动避让折叠屏折痕区后移到上半屏，其它组件堆叠在下半屏区域。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

说明

设置offset和margin属性，可能会导致上下半屏遮挡折痕区，不建议开发者使用。

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### alignContent

支持设备PhonePC/2in1TabletTVWearable

alignContent(value: Alignment)

设置子组件在容器内的对齐方式。该属性与[通用属性align](ts-universal-attributes-location.md)同时设置时，后设置的属性生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Alignment](ts-appendix-enums.md#alignment) | 是 | 子组件在容器内的对齐方式。  默认值：Alignment.Center  非法值：按默认值处理。 |

### enableAnimation

支持设备PhonePC/2in1TabletTVWearable

enableAnimation(value: boolean)

设置是否使用默认动效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否使用默认动效。  默认值：true，设置true表示使用默认动效，设置false表示不使用默认动效。  非法值：按默认值处理。 |

### autoHalfFold

支持设备PhonePC/2in1TabletTVWearable

autoHalfFold(value: boolean)

设置是否开启自动旋转，仅在系统自动旋转关闭时该属性生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否开启自动旋转。  默认值：true，设置true表示FolderStack在[半折叠状态](ts-appendix-enums.md#foldstatus11)进行布局时开启自动旋转，设置false表示关闭自动旋转。该属性不区分设备类型。  非法值：按默认值处理。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](ts-component-general-events.md)外，还支持以下事件：

### onFolderStateChange

支持设备PhonePC/2in1TabletTVWearable

onFolderStateChange(callback: OnFoldStatusChangeCallback)

当折叠状态改变的时候回调，仅在横屏状态下生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [OnFoldStatusChangeCallback](ts-container-folderstack.md#onfoldstatuschangecallback18) | 是 | 当前设备的折叠状态。 |

### onHoverStatusChange12+

支持设备PhonePC/2in1TabletTVWearable

onHoverStatusChange(handler: OnHoverStatusChangeCallback)

当悬停状态改变的时候回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [OnHoverStatusChangeCallback](ts-container-folderstack.md#onhoverstatuschangecallback18) | 是 | 当悬停状态改变的时候触发回调。 |

## OnHoverStatusChangeCallback18+

支持设备PhonePC/2in1TabletTVWearable

type OnHoverStatusChangeCallback = (param: HoverEventParam) => void

当悬停状态改变的时候触发回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| param | [HoverEventParam](ts-container-folderstack.md#hovereventparam12对象说明) | 是 | 当悬停状态改变的时候触发回调。 |

## OnFoldStatusChangeCallback18+

支持设备PhonePC/2in1TabletTVWearable

type OnFoldStatusChangeCallback = (event: OnFoldStatusChangeInfo) => void

当前设备的折叠状态。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [OnFoldStatusChangeInfo](ts-container-folderstack.md#onfoldstatuschangeinfo18) | 是 | 当前设备的折叠状态。 |

## OnFoldStatusChangeInfo18+

支持设备PhonePC/2in1TabletTVWearable

当折叠状态改变的时候回调，仅在横屏状态下生效。

说明

为规范匿名对象的定义，API 18版本修改了此处的元素定义。其中，保留了历史匿名对象的起始版本信息，会出现外层元素@since版本号高于内层元素版本号的情况，但这不影响接口的使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| foldStatus11+ | [FoldStatus](ts-appendix-enums.md#foldstatus11) | 否 | 否 | 当前设备的折叠状态。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## HoverEventParam12+对象说明

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| foldStatus | [FoldStatus](ts-appendix-enums.md#foldstatus11) | 否 | 否 | 当前设备的折叠状态。 |
| isHoverMode | boolean | 否 | 否 | 当前是否为悬停态。设置为true时表示当前为悬停态，设置为false时表示当前为非悬停态。 |
| appRotation | [AppRotation](ts-appendix-enums.md#approtation12) | 否 | 否 | 当前应用方向。 |
| windowStatusType | [WindowStatusType](ts-container-folderstack.md#windowstatustype12) | 否 | 否 | 窗口模式枚举。 |

## WindowStatusType12+

支持设备PhonePC/2in1TabletTVWearable

type WindowStatusType = WindowStatusType

窗口模式枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 类型 | 说明 |
| --- | --- |
| [WindowStatusType](arkts-apis-window-e.md#windowstatustype11) | 窗口模式枚举。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（FolderStack折叠屏悬停能力）

该示例实现了折叠屏悬停能力。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct Index {
4. @State len_wid: number = 480
5. @State w: string = "40%"

7. build() {
8. Column() {
9. // upperItems将所需要的悬停到上半屏的id放入upperItems传入，其余组件会堆叠在下半屏区域
10. FolderStack({ upperItems: ["upperitemsId"] }) {
11. // 此Column会自动上移到上半屏
12. Column() {
13. Text("video zone").height("100%").width("100%").textAlign(TextAlign.Center).fontSize(25)
14. }.backgroundColor('rgb(0, 74, 175)').width("100%").height("100%").id("upperitemsId")

16. // 下列两个Column堆叠在下半屏区域
17. Column() {
18. Text("video title")
19. .width("100%")
20. .height(50)
21. .textAlign(TextAlign.Center)
22. .backgroundColor('rgb(213, 213, 213)')
23. .fontSize(25)
24. }.width("100%").height("100%").justifyContent(FlexAlign.Start)

26. Column() {
27. Text("video bar ")
28. .width("100%")
29. .height(50)
30. .textAlign(TextAlign.Center)
31. .backgroundColor('rgb(213, 213, 213)')
32. .fontSize(25)
33. }.width("100%").height("100%").justifyContent(FlexAlign.End)
34. }
35. .backgroundColor('rgb(39, 135, 217)')
36. // 是否启动动效
37. .enableAnimation(true)
38. // 是否自动旋转
39. .autoHalfFold(true)
40. // folderStack回调 当折叠状态改变时回调
41. .onFolderStateChange((msg) => {
42. if (msg.foldStatus === FoldStatus.FOLD_STATUS_EXPANDED) {
43. console.info("The device is currently in the expanded state")
44. } else if (msg.foldStatus === FoldStatus.FOLD_STATUS_HALF_FOLDED) {
45. console.info("The device is currently in the half folded state")
46. } else {
47. // .............
48. }
49. })
50. // hoverStatusChange回调 当悬停状态改变时回调
51. .onHoverStatusChange((msg) => {
52. console.info('this foldStatus:' + msg.foldStatus);
53. console.info('this isHoverMode:' + msg.isHoverMode);
54. console.info('this appRotation:' + msg.appRotation);
55. console.info('this windowStatusType:' + msg.windowStatusType);
56. })
57. // folderStack如果不撑满页面全屏，作为普通Stack使用
58. .alignContent(Alignment.Bottom)
59. .height("100%")
60. .width("100%")
61. .backgroundColor('rgb(39, 135, 217)')

63. }
64. .height("100%")
65. .width("100%")
66. .borderWidth(1)
67. .borderColor('rgb(213, 213, 213)')
68. .backgroundColor('rgb(0, 74, 175)')
69. .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.BOTTOM])
70. }
71. }
```

**图1** 横屏展开

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163656.99044649023651176592424341102400:50001231000000:2800:13B4AED144FEB523B092FC38C66F3F21584E7BF6DD177501C37DE41444A11916.png)

**图2** 横屏半折叠

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163656.72787634273284738131008038724563:50001231000000:2800:5ED1969F91CD214B95B5D78728B1A7D8E43BC774A44ED2F92ACB15BCD5CA9BA6.png)

### 示例2（使用attributeModifier动态设置FolderStack组件的属性及方法）

该示例展示了如何使用attributeModifier动态设置FolderStack组件的onFolderStateChange和onHoverStatusChange方法。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. class MyFolderStackModifier implements AttributeModifier<FolderStackAttribute> {
3. applyNormalAttribute(instance: FolderStackAttribute): void {
4. // folderStack回调 当折叠状态改变时回调
5. instance.onFolderStateChange((msg) => {
6. if (msg.foldStatus === FoldStatus.FOLD_STATUS_EXPANDED) {
7. console.info("The device is currently in the expanded state")
8. } else if (msg.foldStatus === FoldStatus.FOLD_STATUS_HALF_FOLDED) {
9. console.info("The device is currently in the half folded state")
10. } else if (msg.foldStatus === FoldStatus.FOLD_STATUS_FOLDED) {
11. console.info("The device is currently in the folded state")
12. } else {
13. // .............
14. }
15. })
16. // hoverStatusChange回调 当悬停状态改变时回调
17. instance.onHoverStatusChange((msg) => {
18. console.info('this foldStatus:' + msg.foldStatus);
19. console.info('this isHoverMode:' + msg.isHoverMode);
20. console.info('this appRotation:' + msg.appRotation);
21. console.info('this windowStatusType:' + msg.windowStatusType);
22. })
23. }
24. }

26. @Entry
27. @Component
28. struct attributeDemo {
29. @State modifier: MyFolderStackModifier = new MyFolderStackModifier()

31. build() {
32. Column() {
33. // upperItems将所需要的悬停到上半屏的id放入upperItems传入，其余组件会堆叠在下半屏区域
34. FolderStack({ upperItems: ["upperitemsId"] }) {
35. // 此Column会自动上移到上半屏
36. Column() {
37. Text("video zone").height("100%").width("100%").textAlign(TextAlign.Center).fontSize(25)
38. }.backgroundColor('rgb(0, 74, 175)').width("100%").height("100%").id("upperitemsId")

40. // 下列两个Column堆叠在下半屏区域
41. Column() {
42. Text("video title")
43. .width("100%")
44. .height(50)
45. .textAlign(TextAlign.Center)
46. .backgroundColor('rgb(213, 213, 213)')
47. .fontSize(25)
48. }.width("100%").height("100%").justifyContent(FlexAlign.Start)

50. Column() {
51. Text("video bar ")
52. .width("100%")
53. .height(50)
54. .textAlign(TextAlign.Center)
55. .backgroundColor('rgb(213, 213, 213)')
56. .fontSize(25)
57. }.width("100%").height("100%").justifyContent(FlexAlign.End)
58. }
59. .backgroundColor('rgb(39, 135, 217)')
60. // 是否启动动效
61. .enableAnimation(true)
62. // 是否自动旋转
63. .autoHalfFold(true)
64. .attributeModifier(this.modifier)
65. // folderStack如果不撑满页面全屏，作为普通Stack使用
66. .alignContent(Alignment.Bottom)
67. .height("100%")
68. .width("100%")
69. .backgroundColor('rgb(39, 135, 217)')
70. }
71. .height("100%")
72. .width("100%")
73. .borderWidth(1)
74. .borderColor('rgb(213, 213, 213)')
75. .backgroundColor('rgb(0, 74, 175)')
76. .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.BOTTOM])
77. }
78. }
```

**图1** 横屏展开

预期日志：

The device is currently in the expanded state

this foldStatus:1

this isHoverMode:0

this appRotation:3

this windowStatusType:1

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163656.47160161390929712750336913440132:50001231000000:2800:5F292CB3BEDDDF5B5BD22D0EA5B0A954F835A8BF9F8E46B8A3FD8D355361B9DD.png)

**图2** 横屏半折叠

预期日志：

The device is currently in the half folded state

this foldStatus:3

this isHoverMode:1

this appRotation:3

this windowStatusType:1

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163656.92362557470396394753286632990251:50001231000000:2800:A89DAB904ECC9116B74A2CBEE5A3718A87A4FE3764AAB64A5A738D428544DF07.png)
