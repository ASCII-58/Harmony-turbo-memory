---
title: CanvasGradient对象-画布组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-canvasgradient
generated: '2025-10-18 07:59:37'
---

说明

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

渐变对象。

## addColorStop

支持设备PhonePC/2in1TabletTVWearable

addColorStop(offset: number, color: string): void

设置渐变断点值，包括偏移和颜色。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| offset | number | 设置渐变点距离起点的位置占总体长度的比例，范围为0到1。 |
| color | string | 设置渐变的颜色。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. // xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. const gradient = ctx.createLinearGradient(50, 0, 300, 100);
7. gradient.addColorStop(0.0, '#ff0000')
8. gradient.addColorStop(0.5, '#ffffff')
9. gradient.addColorStop(1.0, '#00ff00')
10. ctx.fillStyle = gradient
11. ctx.fillRect(0, 0, 300, 300)
12. }
13. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163855.02012945499484057540018594539736:50001231000000:2800:027EB1C4A7C8F7DFE67A47ACAF02E03FC65AA31BE9B3880BC39336455C7F2AC4.png)
