---
title: Image对象-画布组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-image
generated: '2025-10-18 07:59:04'
---

说明

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

图片对象。

## 属性

支持设备PhonePC/2in1TabletTVWearable

| 属性 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| src | string | - | 是 | 图片资源的路径。 |
| width | <length> | 0px | 否 | 图片的宽度。 |
| height | <length> | 0px | 否 | 图片的高度。 |
| onload | Function | - | 否 | 图片加载成功后触发该事件，无参数。 |
| onerror | Function | - | 否 | 图片加载失败后触发该事件，无参数。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 500px; height: 500px; "></canvas>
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
5. var ctx = el.getContext('2d');
6. var img = new Image();
7. // 图片路径建议放在common目录下
8. img.src = 'common/images/example.jpg';
9. img.onload = function () {
10. console.log('Image load success');
11. ctx.drawImage(img, 0, 0, 360, 250);
12. };
13. img.onerror = function () {
14. console.error('Image load fail');
15. };
16. }
17. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163840.46599156419897651204620501905034:50001231000000:2800:63CC4FA348CF076DF43F864FEFF6146187810BA901B61A104D06138457B91867.png)
