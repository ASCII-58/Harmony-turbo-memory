---
title: piece-基础组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-basic-piece
generated: '2025-10-18 07:47:04'
---

一种块状的入口，可包含图片和文本，常用于展示收件人。例如，邮件收件人或信息收件人。

说明

从API version 5开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](js-components-common-attributes.md)外，还支持如下属性：

| 名称 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| content | string | 是 | 操作块文本内容。 |
| closable | boolean | 否 | 设置当前操作块是否显示删除图标，当显示删除图标时，点击删除图标会触发close事件。  true表示显示删除图标，false表示不显示删除图标。默认为false。 |
| icon | string | 否 | 操作块删除图标的url，支持本地路径。 |

## 样式

支持设备PhonePC/2in1TabletTVWearable

支持[通用样式](js-components-common-styles.md)。

说明

文本和图片默认在整个piece组件中居中。

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](js-components-common-events.md)外，还支持如下事件：

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| close | - | 当piece组件点击删除图标触发，此时可以通过渲染属性if删除该组件。 |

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
1. <!-- xxx.hml-->
2. <div class="container" >
3. <piece if="{{first}}" content="example"></piece>
4. <piece if="{{second}}" content="example" closable="true" onclose="closeSecond"></piece>
5. </div>
```

收起

自动换行

深色代码主题

复制

```css
1. /* xxx.css */
2. .container {
3. width: 100%;
4. height: 100%;
5. align-items: center;
6. justify-content: center;
7. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. // xxx.js
2. export default {
3. data: {
4. first: true,
5. second: true
6. },
7. closeSecond(e) {
8. this.second = false;
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163923.44878656680084659221786686383410:50001231000000:2800:CFA1E8644BBC5FAB5F75C363767E546BE01EFA2D6B96AAC071C5AAF3D22CB34B.gif)
