---
title: switch-基础组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-basic-switch
generated: '2025-10-18 07:51:58'
---

说明

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

开关选择器，通过开关，开启或关闭某个功能。

## 权限列表

支持设备PhonePC/2in1TabletTVWearable

无

## 子组件

支持设备PhonePC/2in1TabletTVWearable

不支持。

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](js-components-common-attributes.md)外，还支持如下属性：

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| checked | boolean | false | 否 | 是否选中。 true表示选中，false表示未选中。 |
| showtext | boolean | false | 否 | 是否显示文本。true表示显示文本，false表示不显示文本。 |
| texton | string | "On" | 否 | 选中时显示的文本。 |
| textoff | string | "Off" | 否 | 未选中时显示的文本。 |

## 样式

支持设备PhonePC/2in1TabletTVWearable

除支持[通用样式](js-components-common-styles.md)外，还支持如下样式：

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| texton-color | <color> | #000000 | 否 | 选中时显示的文本颜色，仅设置texton和textoff生效。 |
| textoff-color | <color> | #000000 | 否 | 未选中时显示的文本颜色，仅设置texton和textoff生效。 |
| text-padding | number | 0px | 否 | texton/textoff中最长文本两侧距离滑块边界的距离。 |
| font-size | <length> | - | 否 | 文本尺寸，仅设置texton和textoff生效。 |
| allow-scale | boolean | true | 否 | 文本尺寸是否跟随系统设置字体缩放尺寸进行放大缩小。true表示跟随系统放大缩小，false表示不跟随系统放大缩小。  如果在config描述文件中针对ability配置了fontSize的config-changes标签，则应用不会重启而直接生效。 |
| font-style | string | normal | 否 | 字体样式，仅设置texton和textoff生效。见text组件[font-style的样式属性](js-components-basic-text.md#样式)。 |
| font-weight | number | string | normal | 否 | 字体粗细，仅设置texton和textoff生效。见text组件的[font-weight的样式属性](js-components-basic-text.md#样式)。 |
| font-family | string | sans-serif | 否 | 字体列表，用逗号分隔，每个字体用字体名或者字体族名设置。列表中第一个系统中存在的或者通过[自定义字体](js-components-common-customizing-font.md)指定的字体，会被选中作为文本的字体。仅设置texton和textoff生效。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](js-components-common-events.md)外，还支持如下事件：

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| change | { checked: checkedValue } | 选中状态改变时触发该事件。 |

## 方法

支持设备PhonePC/2in1TabletTVWearable

支持[通用方法](js-components-common-methods.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div class="container">
3. <switch @change="normalSwitchChange">
4. </switch>
5. <switch class="switch" showtext="true" texton="开启" textoff="关闭" @change="switchChange">
6. </switch>
7. <switch class="switch text" showtext="true" texton="开启" textoff="关闭" checked="true" @change="switchChange">
8. </switch>
9. </div>
```

收起

自动换行

深色代码主题

复制

```css
1. /* xxx.css */
2. .container {
3. display: flex;
4. justify-content: center;
5. align-items: center;
6. }
7. .switch {
8. texton-color: red;
9. textoff-color: forestgreen;
10. }
11. .text {
12. text-padding: 20px;
13. font-size: 30px;
14. font-weight: 700;
15. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. // xxx.js
2. import promptAction from '@ohos.promptAction';
3. export default {
4. data: {
5. title: 'World'
6. },
7. switchChange(e) {
8. if (e.checked) {
9. promptAction.showToast({
10. message: "打开开关"
11. });
12. } else {
13. promptAction.showToast({
14. message: "关闭开关"
15. });
16. }
17. },
18. normalSwitchChange(e) {
19. if (e.checked) {
20. promptAction.showToast({
21. message: "switch on"
22. });
23. } else {
24. promptAction.showToast({
25. message: "switch off"
26. });
27. }
28. }
29. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163932.46731814452523905119548615825411:50001231000000:2800:016B09299B5B7DF9212FE5083355A5EBB7351554F08881056E73641935119ED6.gif)
