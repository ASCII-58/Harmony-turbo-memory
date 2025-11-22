---
title: svg-svg组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-svg
generated: '2025-10-18 08:06:42'
---

基础容器，主要作为svg的根节点使用，也可以在svg中嵌套使用。

说明

- 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- svg父组件或者svg组件需要定义宽高值，否则不进行绘制。

## 权限列表

支持设备PhonePC/2in1TabletTVWearable

无

## 子组件

支持设备PhonePC/2in1TabletTVWearable

支持[svg](js-components-svg.md)、[rect](js-components-svg-rect.md)、[circle](js-components-svg-circle.md)、[ellipse](js-components-svg-ellipse.md)、[path](js-components-svg-path.md)、[line](js-components-svg-line.md)、[polygon](js-components-svg-polygon.md)、[polyline](js-components-svg-polyline.md)、[text](js-components-svg-text.md)、[animate](js-components-svg-animate.md)、[animateTransform](js-components-svg-animatetransform.md)。

## 属性

支持设备PhonePC/2in1TabletTVWearable

支持svg组件[通用属性](js-components-svg-common-attributes.md)和以下属性，设置的通用属性会传递给子组件。

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| id | string | - | 否 | 组件的唯一标识。 |
| width | <length>|<percentage> | - | 否 | 设置组件的宽度。 |
| height | <length>|<percentage> | - | 否 | 设置组件的高度。 |
| x | <length>|<percentage> | - | 否 | 设置当前svg的x轴坐标，根svg节点无效。 |
| y | <length>|<percentage> |  | 否 | 设置当前svg的y轴坐标，根svg节点无效。 |
| viewBox | string | - | 否 | 设置当前svg的视口。支持的格式为<number number number number>，4个参数分别表示min-x, min-y, width and height，viewBox的宽高和svg的宽高不一致，会以中心对齐进行缩放。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div class="container">
3. <svg width="400" height="400">
4. <svg width="200" height="200" viewBox="0 0 100 100">
5. <rect x="10" y="10" width="80" height="80" fill="#00FF00"></rect>
6. </svg>
7. <rect x="10" y="10" width="80" height="80" fill="red" ></rect>
8. <svg x="0" y="0" width="200" height="200" viewBox="0 0 200 200">
9. <rect x="10" y="10" width="80" height="80" fill="red"></rect>
10. </svg>
11. <svg x="0" y="0" width="200" height="200" viewBox="0 0 400 400">
12. <rect x="10" y="10" width="80" height="80" fill="blue"></rect>
13. </svg>
14. </svg>
15. </div>
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163824.08256082856435053688922152703407:50001231000000:2800:A15F4E5276D344149B80B898F1A0ED868CF68050B3C708B39F914F1CD63A8772.png)
