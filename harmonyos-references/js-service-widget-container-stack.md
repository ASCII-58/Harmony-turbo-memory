---
title: stack-容器组件-JS服务卡片UI组件-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-service-widget-container-stack
generated: '2025-10-18 08:51:56'
---

堆叠容器，子组件按照顺序依次入栈，后一个子组件覆盖前一个子组件。

说明

从API Version 8 开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

支持。

## 属性

支持设备PhonePC/2in1TabletTVWearable

支持[通用属性](js-service-widget-common-attributes.md)。

## 样式

支持设备PhonePC/2in1TabletTVWearable

支持[通用样式](js-service-widget-common-styles.md)。

## 事件

支持设备PhonePC/2in1TabletTVWearable

支持[通用事件](js-service-widget-common-events.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <stack class="stack-parent">
3. <div class="back-child bd-radius"></div>
4. <div class="positioned-child bd-radius"></div>
5. <div class="front-child bd-radius"></div>
6. </stack>
```

收起

自动换行

深色代码主题

复制

```css
1. /* xxx.css */
2. .stack-parent {
3. width: 400px;
4. height: 400px;
5. margin: 50px;
6. background-color: #ffffff;
7. border-width: 1px;
8. border-style: solid;
9. }
10. .back-child {
11. width: 300px;
12. height: 300px;
13. background-color: #3f56ea;
14. }
15. .front-child {
16. width: 100px;
17. height: 100px;
18. background-color: #00bfc9;
19. }
20. .positioned-child {
21. width: 100px;
22. height: 100px;
23. left: 50px;
24. top: 50px;
25. background-color: #47cc47;
26. }
27. .bd-radius {
28. border-radius: 16px;
29. }
```

**4\*4卡片**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163904.17669163655104518787261365728727:50001231000000:2800:16708A3C1FC1AB3FF036D1955AA69289670C126EB2985F24847E1DA46B3E12F7.png)
