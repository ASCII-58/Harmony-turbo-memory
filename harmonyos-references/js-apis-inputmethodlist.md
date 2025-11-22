---
title: '@ohos.inputMethodList (输入法切换列表控件)-ArkTS API-IME Kit（输入法开发服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inputmethodlist
generated: '2025-10-18 10:48:14'
---

本模块主要面向系统应用和输入法应用，提供输入法切换列表控件，控件中显示默认输入法子类型和三方输入法应用列表，对于默认输入法应用，提供模式切换入口。

说明

该组件从API Version 11开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { InputMethodListDialog }
from '@kit.IMEKit';
```

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 属性

支持设备PhonePC/2in1TabletTVWearable

不支持[通用属性](ts-component-general-attributes.md)

## InputMethodListDialog

支持设备PhonePC/2in1TabletTVWearable

InputMethodListDialog({controller: CustomDialogController, patternOptions?: PatternOptions})

输入法切换列表弹窗。

**装饰器类型：**@CustomDialog

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| controller | [CustomDialogController](ts-methods-custom-dialog-box.md#customdialogcontroller) | 否 | 否 | 输入法切换列表弹窗控制器。 |
| patternOptions | [PatternOptions](js-apis-inputmethodlist.md#patternoptions) | 否 | 是 | 输入法模式选项（仅系统预置输入法支持）。 |

## PatternOptions

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| defaultSelected | number | 否 | 是 | 非必填。默认选择的模式。 |
| patterns | Array<[Pattern](js-apis-inputmethodlist.md#pattern)> | 否 | 否 | 必填。模式选项的资源。 |
| action | (index: number) => void | 否 | 否 | 必填。模式选项改变时的回调。 |

## Pattern

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| icon | [Resource](ts-types.md#resource) | 否 | 否 | 必填。默认图片资源。 |
| selectedIcon | [Resource](ts-types.md#resource) | 否 | 否 | 必填。选中时的图片资源。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

不支持[通用事件](ts-component-general-events.md)

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { Pattern, PatternOptions } from '@kit.IMEKit';

3. @Entry
4. // 设置组件
5. @Component
6. struct SettingsItem {
7. @State defaultPattern: number = 1;
8. private oneHandAction: PatternOptions = {
9. defaultSelected: this.defaultPattern,
10. patterns: [
11. {
12. icon: $r('app.media.hand_icon'),
13. selectedIcon: $r('app.media.hand_icon_selected')
14. },
15. {
16. icon: $r('app.media.hand_icon1'),
17. selectedIcon: $r('app.media.hand_icon_selected1')
18. },
19. {
20. icon: $r('app.media.hand_icon2'),
21. selectedIcon: $r('app.media.hand_icon_selected2'),
22. }],
23. action:(index: number)=>{
24. console.info(`pattern is changed, current is ${index}`);
25. this.defaultPattern = index;
26. }
27. };
28. private listController: CustomDialogController = new CustomDialogController({
29. builder: InputMethodListDialog({ patternOptions: this.oneHandAction }),
30. customStyle: true,
31. maskColor: '#00000000'
32. });

34. build() {
35. Column() {
36. Flex({ direction: FlexDirection.Column,
37. alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
38. Text("输入法切换列表").fontSize(20)
39. }
40. }
41. .width("13%")
42. .id('bindInputMethod')
43. .onClick((event?: ClickEvent) => {
44. this.listController.open();
45. })
46. }
47. }
```

示例效果图：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163404.92364216509730963271883489244128:50001231000000:2800:D954C0D1E2B1434FB2775E625396DB89F03D788E815DDB0E23F956A9396CF921.png)
