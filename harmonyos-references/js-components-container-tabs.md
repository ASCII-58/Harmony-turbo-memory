---
title: tabs-容器组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-container-tabs
generated: '2025-10-18 07:38:21'
---

说明

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

tab页签容器。

## 权限列表

支持设备PhonePC/2in1TabletTVWearable

无

## 子组件

支持设备PhonePC/2in1TabletTVWearable

仅支持<[tab-bar](js-components-container-tab-bar.md)>和<[tab-content](js-components-container-tab-content.md)>。

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](js-components-common-attributes.md)外，还支持如下属性：

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| index | number | 0 | 否 | 当前处于激活态的tab索引。 |
| vertical | boolean | false | 否 | 是否为纵向的tab，默认为false，可选值为：  - false：tabbar和tabcontent上下排列。  - true：tabbar和tabcontent左右排列。 |

## 样式

支持设备PhonePC/2in1TabletTVWearable

支持[通用样式](js-components-common-styles.md)。

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](js-components-common-events.md)外，还支持如下事件：

| 名称 | 参数 | 描述 |
| --- | --- | --- |
| change | { index: indexValue } | tab页签切换后触发，动态修改index值不会触发该回调。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div class="container">
3. <tabs class = "tabs" index="0" vertical="false" onchange="change">
4. <tab-bar class="tab-bar" mode="fixed">
5. <text class="tab-text">Home</text>
6. <text class="tab-text">Index</text>
7. <text class="tab-text">Detail</text>
8. </tab-bar>
9. <tab-content class="tabcontent" scrollable="true">
10. <div class="item-content" >
11. <text class="item-title">First screen</text>
12. </div>
13. <div class="item-content" >
14. <text class="item-title">Second screen</text>
15. </div>
16. <div class="item-content" >
17. <text class="item-title">Third screen</text>
18. </div>
19. </tab-content>
20. </tabs>
21. </div>
```

收起

自动换行

深色代码主题

复制

```css
1. /* xxx.css */
2. .container {
3. flex-direction: column;
4. justify-content: flex-start;
5. align-items: center;
6. }
7. .tabs {
8. width: 100%;
9. }
10. .tabcontent {
11. width: 100%;
12. height: 80%;
13. justify-content: center;
14. }
15. .item-content {
16. height: 100%;
17. justify-content: center;
18. }
19. .item-title {
20. font-size: 60px;
21. }
22. .tab-bar {
23. margin: 10px;
24. height: 60px;
25. border-color: #007dff;
26. border-width: 1px;
27. }
28. .tab-text {
29. width: 300px;
30. text-align: center;
31. }
```

收起

自动换行

深色代码主题

复制

```javascript
1. // xxx.js
2. export default {
3. change: function(e) {
4. console.log("Tab index: " + e.index);
5. },
6. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163925.71081523309191035893887836475086:50001231000000:2800:B71F60F4DC57517F0319C2D0F3691A2208FF95901BB1AC4A26F5863D25D3863B.gif)
