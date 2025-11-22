---
title: stack-容器组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-container-stack
generated: '2025-10-18 07:36:10'
---

说明

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

堆叠容器，子组件按照顺序依次入栈，后一个子组件覆盖前一个子组件。

## 权限列表

支持设备PhonePC/2in1TabletTVWearable

无

## 子组件

支持设备PhonePC/2in1TabletTVWearable

支持。

## 属性

支持设备PhonePC/2in1TabletTVWearable

支持[通用属性](js-components-common-attributes.md)。

## 样式

支持设备PhonePC/2in1TabletTVWearable

支持[通用样式](js-components-common-styles.md)。

## 事件

支持设备PhonePC/2in1TabletTVWearable

支持[通用事件](js-components-common-events.md)。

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
5. background-color: #ffffff;
6. border-width: 1px;
7. border-style: solid;
8. }
9. .back-child {
10. width: 300px;
11. height: 300px;
12. background-color: #3f56ea;
13. }
14. .front-child {
15. width: 100px;
16. height: 100px;
17. background-color: #00bfc9;
18. }
19. .positioned-child {
20. width: 100px;
21. height: 100px;
22. left: 50px;
23. top: 50px;
24. background-color: #47cc47;
25. }
26. .bd-radius {
27. border-radius: 16px;
28. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163919.94716526476422345322612356261769:50001231000000:2800:43ADF8621CE4807687D34470C01ACC3092C132E7FFC83674AC5E9F590077D1B6.png)
