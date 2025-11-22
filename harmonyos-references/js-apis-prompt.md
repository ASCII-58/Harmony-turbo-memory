---
title: '@ohos.prompt (弹窗)-已停止维护的接口-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-prompt
generated: '2025-10-18 04:16:12'
---

创建并显示文本提示框、对话框和操作菜单。

说明

从API Version 9 开始，该接口不再维护，推荐使用新接口[@ohos.promptAction (弹窗)](js-apis-promptaction.md)。

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import prompt from '@ohos.prompt'
```

## prompt.showToast

支持设备PhonePC/2in1TabletTVWearable

showToast(options: ShowToastOptions): void

创建并显示文本提示框。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ShowToastOptions](js-apis-prompt.md#showtoastoptions) | 是 | 文本弹窗选项。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import prompt from '@ohos.prompt'
2. prompt.showToast({
3. message: 'Message Info',
4. duration: 2000
5. });
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163425.38473352920342029802259053782466:50001231000000:2800:1452B73A234EEF7CEAB4000BFC1A78267316DD4E174AA926D9E8FA717EE3D929.gif)

## ShowToastOptions

支持设备PhonePC/2in1TabletTVWearable

文本提示框的选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full。

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| message | string | 是 | 显示的文本信息。 |
| duration | number | 否 | 默认值1500ms，取值区间：1500ms-10000ms。若小于1500ms则取默认值，若大于10000ms则取上限值10000ms。 |
| bottom | string| number | 否 | 设置弹窗边框距离屏幕底部的位置，无上限值，默认单位vp。 |

## prompt.showDialog

支持设备PhonePC/2in1TabletTVWearable

showDialog(options: ShowDialogOptions): Promise<ShowDialogSuccessResponse>

创建并显示对话框，对话框响应后同步返回结果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ShowDialogOptions](js-apis-prompt.md#showdialogoptions) | 是 | 对话框选项。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ShowDialogSuccessResponse](js-apis-prompt.md#showdialogsuccessresponse)> | 对话框响应结果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import prompt from '@ohos.prompt'
2. prompt.showDialog({
3. title: 'Title Info',
4. message: 'Message Info',
5. buttons: [
6. {
7. text: 'button1',
8. color: '#000000'
9. },
10. {
11. text: 'button2',
12. color: '#000000'
13. }
14. ],
15. })
16. .then(data => {
17. console.info('showDialog success, click button: ' + data.index);
18. })
19. .catch((err:Error) => {
20. console.info('showDialog error: ' + err);
21. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163425.64828447449783996836830243150589:50001231000000:2800:BBAC3987E9256C884F01A0D2930CCD1747A484A8B418E473879E2A034A1D8B56.gif)

## prompt.showDialog

支持设备PhonePC/2in1TabletTVWearable

showDialog(options: ShowDialogOptions, callback: AsyncCallback<ShowDialogSuccessResponse>):void

创建并显示对话框，对话框响应结果异步返回。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ShowDialogOptions](js-apis-prompt.md#showdialogoptions) | 是 | 页面显示对话框信息描述。 |
| callback | AsyncCallback<[ShowDialogSuccessResponse](js-apis-prompt.md#showdialogsuccessresponse)> | 是 | 对话框响应结果回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import prompt from '@ohos.prompt'
2. prompt.showDialog({
3. title: 'showDialog Title Info',
4. message: 'Message Info',
5. buttons: [
6. {
7. text: 'button1',
8. color: '#000000'
9. },
10. {
11. text: 'button2',
12. color: '#000000'
13. }
14. ]
15. }, (err, data) => {
16. if (err) {
17. console.info('showDialog err: ' + err);
18. return;
19. }
20. console.info('showDialog success callback, click button: ' + data.index);
21. });
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163425.53837565806499035676657847806891:50001231000000:2800:FA15EE97752E96CFF7423A04FEF375055096682675719E6C0E3F56E89EABC706.gif)

## ShowDialogOptions

支持设备PhonePC/2in1TabletTVWearable

对话框的选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| title | string | 否 | 标题文本。 |
| message | string | 否 | 内容文本。 |
| buttons | [[Button](js-apis-prompt.md#button),[Button](js-apis-prompt.md#button)?,[Button](js-apis-prompt.md#button)?] | 否 | 对话框中按钮的数组，结构为：{text:'button', color: '#666666'}，支持1-3个按钮。其中第一个为positiveButton，第二个为negativeButton，第三个为neutralButton。 |

## ShowDialogSuccessResponse

支持设备PhonePC/2in1TabletTVWearable

对话框的响应结果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 选中按钮在buttons数组中的索引。 |

## prompt.showActionMenu

支持设备PhonePC/2in1TabletTVWearable

showActionMenu(options: ActionMenuOptions, callback: AsyncCallback<ActionMenuSuccessResponse>):void

创建并显示操作菜单，菜单响应结果异步返回。

**系统能力：** 以下各项对应的系统能力均为SystemCapability.ArkUI.ArkUI.Full。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ActionMenuOptions](js-apis-prompt.md#actionmenuoptions) | 是 | 操作菜单选项。 |
| callback | AsyncCallback<[ActionMenuSuccessResponse](js-apis-prompt.md#actionmenusuccessresponse)> | 是 | 菜单响应结果回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import prompt from '@ohos.prompt'
2. prompt.showActionMenu({
3. title: 'Title Info',
4. buttons: [
5. {
6. text: 'item1',
7. color: '#666666'
8. },
9. {
10. text: 'item2',
11. color: '#000000'
12. },
13. ]
14. }, (err, data) => {
15. if (err) {
16. console.info('showActionMenu err: ' + err);
17. return;
18. }
19. console.info('showActionMenu success callback, click button: ' + data.index);
20. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163426.85401564672138076108628277344717:50001231000000:2800:5BD5F40DBAC4F2A28DCA7243E41F45545A0E15D630B6F6D8CC0BA03F27BD309C.gif)

## prompt.showActionMenu

支持设备PhonePC/2in1TabletTVWearable

showActionMenu(options: ActionMenuOptions): Promise<ActionMenuSuccessResponse>

创建并显示操作菜单，菜单响应后同步返回结果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ActionMenuOptions](js-apis-prompt.md#actionmenuoptions) | 是 | 操作菜单选项。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ActionMenuSuccessResponse](js-apis-prompt.md#actionmenusuccessresponse)> | 菜单响应结果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import prompt from '@ohos.prompt'
2. prompt.showActionMenu({
3. title: 'showActionMenu Title Info',
4. buttons: [
5. {
6. text: 'item1',
7. color: '#666666'
8. },
9. {
10. text: 'item2',
11. color: '#000000'
12. },
13. ]
14. })
15. .then(data => {
16. console.info('showActionMenu success, click button: ' + data.index);
17. })
18. .catch((err:Error) => {
19. console.info('showActionMenu error: ' + err);
20. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163426.62758490922781481440363580053258:50001231000000:2800:F81CAE2591D58FD209A098B48F4C5B42BD82D57D7867CD32C2A4B41B0BD5D7B1.gif)

## ActionMenuOptions

支持设备PhonePC/2in1TabletTVWearable

操作菜单的选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full。

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| title | string | 否 | 标题文本。 |
| buttons | [[Button](js-apis-prompt.md#button),[Button](js-apis-prompt.md#button)?,[Button](js-apis-prompt.md#button)?,[Button](js-apis-prompt.md#button)?,[Button](js-apis-prompt.md#button)?,[Button](js-apis-prompt.md#button)?] | 是 | 菜单中菜单项按钮的数组，结构为：{text:'button', color: '#666666'}，支持1-6个按钮。大于6个按钮时弹窗不显示。 |

## ActionMenuSuccessResponse

支持设备PhonePC/2in1TabletTVWearable

操作菜单的响应结果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 选中按钮在buttons数组中的索引，从0开始。 |

## Button

支持设备PhonePC/2in1TabletTVWearable

菜单中的菜单项按钮。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| text | string | 是 | 按钮文本内容。 |
| color | string | 是 | 按钮文本颜色。 |
