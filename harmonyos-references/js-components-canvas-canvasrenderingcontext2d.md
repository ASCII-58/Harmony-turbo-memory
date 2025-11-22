---
title: CanvasRenderingContext2D对象-画布组件-兼容JS的类Web开发范式（ArkUI.Full）-JS组件-ArkUI（方舟UI框架）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-canvasrenderingcontext2d
generated: '2025-10-18 07:58:31'
---

说明

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

使用CanvasRenderingContext2D在canvas画布组件上进行绘制，绘制对象可以是矩形、文本、图片等。

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas1" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
4. <input type="button" style="width: 180px; height: 60px;" value="handleClick" onclick="handleClick" />
5. <input type="button" style="width: 180px; height: 60px;" value="antialias" onclick="antialias" />
6. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. // xxx.js
2. export default {
3. handleClick() {
4. const el = this.$refs.canvas1;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.arc(100, 75, 50, 0, 6.28);
8. ctx.stroke();
9. },
10. antialias() {
11. const el = this.$refs.canvas1;
12. const ctx = el.getContext('2d', { antialias: true });
13. ctx.beginPath();
14. ctx.arc(100, 75, 50, 0, 6.28);
15. ctx.stroke();
16. }
17. }
```

- 示意图（关闭抗锯齿）

  ![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.37076444529522510746346195192199:50001231000000:2800:3F27D5423B6B21D7F82AB188E8C032FD9E1D0E2229CFEDEABB6164499BDA761F.png)
- 示意图（开启抗锯齿）

  ![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.62869036177964225075888944539309:50001231000000:2800:00F27AA391CF2587296E11344EDDB4AE1DB3F5A8B9AF0C4B7251ECD19285FEBA.png)

## 属性

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| [fillStyle](js-components-canvas-canvasrenderingcontext2d.md#fillstyle) | <color> | [CanvasGradient](js-components-canvas-canvasgradient.md) | CanvasPattern | 指定绘制的填充色。  - 类型为<color>时，表示设置填充区域的颜色。  - 类型为CanvasGradient时，表示渐变对象，使用 createLinearGradient()方法创建。  - 类型为CanvasPattern时，使用 createPattern()方法创建。 |
| [lineWidth](js-components-canvas-canvasrenderingcontext2d.md#linewidth) | number | 设置绘制线条的宽度。 |
| [strokeStyle](js-components-canvas-canvasrenderingcontext2d.md#strokestyle) | <color> | [CanvasGradient](js-components-canvas-canvasgradient.md) | CanvasPattern | 设置描边的颜色。  - 类型为<color>时，表示设置描边使用的颜色。  - 类型为CanvasGradient时，表示渐变对象，使用 createLinearGradient()方法创建。  - 类型为CanvasPattern时，使用 createPattern()方法创建。 |
| [lineCap](js-components-canvas-canvasrenderingcontext2d.md#linecap) | string | 指定线端点的样式，可选值为：  - butt：线端点以方形结束。  - round：线端点以圆形结束。  - square：线端点以方形结束，该样式下会增加一个长度和线段厚度相同，宽度是线段厚度一半的矩形。  默认值：butt |
| [lineJoin](js-components-canvas-canvasrenderingcontext2d.md#linejoin) | string | 指定线段间相交的交点样式，可选值为：  - round：在线段相连处绘制一个扇形，扇形的圆角半径是线段的宽度。  - bevel：在线段相连处使用三角形为底填充， 每个部分矩形拐角独立。  - miter：在相连部分的外边缘处进行延伸，使其相交于一点，形成一个菱形区域，该属性可以通过设置miterLimit属性展现效果。  默认值：miter |
| [miterLimit](js-components-canvas-canvasrenderingcontext2d.md#miterlimit) | number | 设置斜接面限制值，该值指定了线条相交处内角和外角的距离。  默认值：10 |
| [font](js-components-canvas-canvasrenderingcontext2d.md#font) | string | 设置文本绘制中的字体样式。  语法：ctx.font="font-style font-weight font-size font-family"5+  - font-style(可选)，用于指定字体样式，支持如下几种样式：normal, italic。  - font-weight(可选)，用于指定字体的粗细，支持如下几种类型：normal, bold, bolder, lighter, 100, 200, 300, 400, 500, 600, 700, 800, 900。  - font-size(可选)，指定字号和行高，单位只支持px。  - font-family(可选)，指定字体系列，支持如下几种类型：sans-serif, serif, monospace。  默认值："normal normal 14px sans-serif" |
| [textAlign](js-components-canvas-canvasrenderingcontext2d.md#textalign) | string | 设置文本绘制中的文本对齐方式，可选值为：  - left：文本左对齐。  - right：文本右对齐。  - center：文本居中对齐。  - start：文本对齐界线开始的地方。  - end：文本对齐界线结束的地方。  ltr布局模式下start和left一致，rtl布局模式下start和right一致。  默认值：left |
| [textBaseline](js-components-canvas-canvasrenderingcontext2d.md#textbaseline) | string | 设置文本绘制中的水平对齐方式，可选值为：  - alphabetic：文本基线是标准的字母基线。  - top：文本基线在文本块的顶部。  - hanging：文本基线是悬挂基线。  - middle：文本基线在文本块的中间。  - ideographic：文字基线是表意字基线；如果字符本身超出了alphabetic 基线，那么ideographic基线位置在字符本身的底部。  - bottom：文本基线在文本块的底部。 与 ideographic 基线的区别在于 ideographic 基线不需要考虑下行字母。  默认值： alphabetic |
| [globalAlpha](js-components-canvas-canvasrenderingcontext2d.md#globalalpha) | number | 设置透明度，0.0为完全透明，1.0为完全不透明。 |
| [lineDashOffset](js-components-canvas-canvasrenderingcontext2d.md#linedashoffset) | number | 设置画布的虚线偏移量，精度为float。  默认值：0.0 |
| [globalCompositeOperation](js-components-canvas-canvasrenderingcontext2d.md#globalcompositeoperation) | string | 设置合成操作的方式。类型字段可选值有source-over，source-atop，source-in，source-out，destination-over，destination-atop，destination-in，destination-out，lighter，copy，xor。具体请参考[表 类型字段说明](js-components-canvas-canvasrenderingcontext2d.md#globalcompositeoperation)。  默认值：source-over |
| [shadowBlur](js-components-canvas-canvasrenderingcontext2d.md#shadowblur) | number | 设置绘制阴影时的模糊级别，值越大越模糊，精度为float。  默认值：0.0 |
| [shadowColor](js-components-canvas-canvasrenderingcontext2d.md#shadowcolor) | <color> | 设置绘制阴影时的阴影颜色。 |
| [shadowOffsetX](js-components-canvas-canvasrenderingcontext2d.md#shadowoffsetx) | number | 设置绘制阴影时和原有对象的水平偏移值。 |
| [shadowOffsetY](js-components-canvas-canvasrenderingcontext2d.md#shadowoffsety) | number | 设置绘制阴影时和原有对象的垂直偏移值。 |
| [imageSmoothingEnabled](js-components-canvas-canvasrenderingcontext2d.md#imagesmoothingenabled) | boolean | 用于设置绘制图片时是否进行图像平滑度调整，true为启用，false为不启用。  默认值：true |

### fillStyle

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.fillStyle = '#0000ff';
7. ctx.fillRect(20, 20, 150, 100);
8. }
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.08815992642183025944481326571779:50001231000000:2800:2FBE8E024E0C480CC82164DD2B1DE31951C32687A687DA8F6F2616BC8C96C7A0.png)

### lineWidth

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.lineWidth = 5;
7. ctx.strokeRect(25, 25, 85, 105);
8. }
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.99183153257868764680889926981916:50001231000000:2800:28E44CC9541F9F4F4C116F64AB39D028CD669E521E146BC90103D30B541F0B80.png)

### strokeStyle

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.lineWidth = 10;
7. ctx.strokeStyle = '#0000ff';
8. ctx.strokeRect(25, 25, 155, 105);
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.52031527702632768700193240628196:50001231000000:2800:ACE63436950499F50BFA45F4D56BFB1A93FBF2967D3681A32A23581E0621A0A0.png)

### lineCap

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.lineWidth = 8;
7. ctx.beginPath();
8. ctx.lineCap = 'round';
9. ctx.moveTo(30, 50);
10. ctx.lineTo(220, 50);
11. ctx.stroke();
12. }
13. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.13815080524115972752860369809040:50001231000000:2800:C6AA5CD3DEEC32E51E6A4E384D3EF14B3921A361283548BA5186691B75B3DE2C.png)

### lineJoin

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.beginPath();
7. ctx.lineWidth = 8;
8. ctx.lineJoin = 'miter';
9. ctx.moveTo(30, 30);
10. ctx.lineTo(120, 60);
11. ctx.lineTo(30, 110);
12. ctx.stroke();
13. }
14. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.91820313480107037087620616252071:50001231000000:2800:14875EB9D714BA3583DF9380CA27534BA36524CC3123A6694F25BE20C6756FD9.png)

### miterLimit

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
5. const ctx = el.getContext('2d');
6. ctx.lineWidth =14;
7. ctx.lineJoin = 'miter';
8. ctx.miterLimit = 3;
9. ctx.moveTo(30, 30);
10. ctx.lineTo(120, 60);
11. ctx.lineTo(30, 70);
12. ctx.stroke();
13. }
14. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.84104695614842398499526297522681:50001231000000:2800:7DDB01BD80BB99E52672091F652D72E0E2B24046CAF5624EFF38345DE94B89CD.png)

### font

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.font = '30px sans-serif';
7. ctx.fillText("Hello World", 20, 60);
8. }
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.10382523936142205747393948240079:50001231000000:2800:93B53C2D87EF4AEDF0388C612FCB00312D924E7AB7328F5B51DCB7D33EDC7FCD.png)

### textAlign

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.strokeStyle = '#0000ff';
7. ctx.moveTo(140, 10);
8. ctx.lineTo(140, 160);
9. ctx.stroke();
10. ctx.font = '18px sans-serif';
11. // Show the different textAlign values
12. ctx.textAlign = 'start';
13. ctx.fillText('textAlign=start', 140, 60);
14. ctx.textAlign = 'end';
15. ctx.fillText('textAlign=end', 140, 80);
16. ctx.textAlign = 'left';
17. ctx.fillText('textAlign=left', 140, 100);
18. ctx.textAlign = 'center';
19. ctx.fillText('textAlign=center',140, 120);
20. ctx.textAlign = 'right';
21. ctx.fillText('textAlign=right',140, 140);
22. }
23. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.69460382735743681576265688166173:50001231000000:2800:6618A481B57FE0F9A8B18AEC4F99E413014C04073BBB46CE7BC917F9E07AEB37.png)

### textBaseline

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
5. const ctx = el.getContext('2d');
6. ctx.strokeStyle = '#0000ff';
7. ctx.moveTo(0, 120);
8. ctx.lineTo(400, 120);
9. ctx.stroke();
10. ctx.font = '20px sans-serif';
11. ctx.textBaseline = 'top';
12. ctx.fillText('Top', 10, 120);
13. ctx.textBaseline = 'bottom';
14. ctx.fillText('Bottom', 55, 120);
15. ctx.textBaseline = 'middle';
16. ctx.fillText('Middle', 125, 120);
17. ctx.textBaseline = 'alphabetic';
18. ctx.fillText('Alphabetic', 195, 120);
19. ctx.textBaseline = 'hanging';
20. ctx.fillText('Hanging', 295, 120);
21. }
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.24999485733385787416078973294934:50001231000000:2800:0989A297B0C5B4E123488FBBA24202F0676361302029B2FC0D6215E34160B3D0.png)

### globalAlpha

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.fillStyle = 'rgb(255,0,0)';
7. ctx.fillRect(0, 0, 50, 50);
8. ctx.globalAlpha = 0.4;
9. ctx.fillStyle = 'rgb(0,0,255)';
10. ctx.fillRect(50, 50, 50, 50);

12. }
13. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.06210181764419740004160814828826:50001231000000:2800:7D640D9D2854AD0CEE4833A37ADF8F030F25AAA946C286BDFD4C2F4A3B7364C7.png)

### lineDashOffset

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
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
6. ctx.arc(100, 75, 50, 0, 6.28);
7. ctx.setLineDash([10,20]);
8. ctx.lineDashOffset = 10.0;
9. ctx.stroke();
10. }
11. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.26730115759486157618236266945031:50001231000000:2800:F2A9EBB451DB67869F0F4E276E47718D24D74520A55DC9E320BF7858B6350E06.png)

### globalCompositeOperation

支持设备PhonePC/2in1TabletTVWearable

类型字段说明。

| 值 | 描述 |
| --- | --- |
| source-over | 在现有绘制内容上显示新绘制内容，属于默认值。 |
| source-atop | 在现有绘制内容顶部显示新绘制内容。 |
| source-in | 在现有绘制内容中显示新绘制内容。 |
| source-out | 在现有绘制内容之外显示新绘制内容。 |
| destination-over | 在新绘制内容上方显示现有绘制内容。 |
| destination-atop | 在新绘制内容顶部显示现有绘制内容。 |
| destination-in | 在新绘制内容中显示现有绘制内容。 |
| destination-out | 在新绘制内容外显示现有绘制内容。 |
| lighter | 显示新绘制内容和现有绘制内容。 |
| copy | 显示新绘制内容而忽略现有绘制内容。 |
| xor | 使用异或操作对新绘制内容与现有绘制内容进行融合。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.fillStyle = 'rgb(255,0,0)';
7. ctx.fillRect(20, 20, 50, 50);
8. ctx.globalCompositeOperation = 'source-over';
9. ctx.fillStyle = 'rgb(0,0,255)';
10. ctx.fillRect(50, 50, 50, 50);
11. // Start drawing second example
12. ctx.fillStyle = 'rgb(255,0,0)';
13. ctx.fillRect(120, 20, 50, 50);
14. ctx.globalCompositeOperation = 'destination-over';
15. ctx.fillStyle = 'rgb(0,0,255)';
16. ctx.fillRect(150, 50, 50, 50);
17. }
18. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.48997723131759710780129590099676:50001231000000:2800:A1261242EBDD742C823FF53CBE109F7FA4961A704F5DA3D5A7D3CEA551726CAC.png)

示例中，新绘制内容是蓝色矩形，现有绘制内容是红色矩形。

### shadowBlur

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.shadowBlur = 30;
7. ctx.shadowColor = 'rgb(0,0,0)';
8. ctx.fillStyle = 'rgb(255,0,0)';
9. ctx.fillRect(20, 20, 100, 80);
10. }
11. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.43694611542021534345756183832520:50001231000000:2800:16EE272FD7E02D981CA0A5D73BFED9B4F58C2A1EBD0CCB3C774DBC4C17E1E397.png)

### shadowColor

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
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
6. ctx.shadowBlur = 30;
7. ctx.shadowColor = 'rgb(0,0,255)';
8. ctx.fillStyle = 'rgb(255,0,0)';
9. ctx.fillRect(30, 30, 100, 100);
10. }
11. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163821.06212618374404829391097313359765:50001231000000:2800:75B29D766F6AB0E5CB015C1C160D18BCA9E99AD3DC3F80E37D11F445FA08194A.png)

### shadowOffsetX

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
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
6. ctx.shadowBlur = 10;
7. ctx.shadowOffsetX = 20;
8. ctx.shadowColor = 'rgb(0,0,0)';
9. ctx.fillStyle = 'rgb(255,0,0)';
10. ctx.fillRect(20, 20, 100, 80);
11. }
12. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.69090113574212161022900767643118:50001231000000:2800:86F90464C8A3D95ACDB53D417C78263FA1FDA19983FD82A80EF102AFA065D918.png)

### shadowOffsetY

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. ctx.shadowBlur = 10;
7. ctx.shadowOffsetY = 20;
8. ctx.shadowColor = 'rgb(0,0,0)';
9. ctx.fillStyle = 'rgb(255,0,0)';
10. ctx.fillRect(30, 30, 100, 100);
11. }
12. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.34092371472360576590065054206880:50001231000000:2800:0FEA922C86BE7BA02CF72D5EF9A505616C1937FA24D1DA958DD3BE7DA7315804.png)

### imageSmoothingEnabled

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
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
6. var img = new Image();
7. // 'common/image/example.jpg'需要替换为开发者所需的图像资源文件
8. img.src = 'common/image/example.jpg';
9. img.onload = function() {
10. ctx.imageSmoothingEnabled = false;
11. ctx.drawImage(img, 0, 0, 400, 200);
12. };
13. }
14. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.20248337439810209598334290156487:50001231000000:2800:CFAC760FD0A65A212BDBE73C63BBE1C0DB200F9D569A4EABCD69DC7CF4F98448.png)

## 方法

支持设备PhonePC/2in1TabletTVWearable

### fillRect

支持设备PhonePC/2in1TabletTVWearable

fillRect(x: number, y: number, width:number, height: number): void

填充一个矩形。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定矩形左上角点的x坐标。 |
| y | number | 是 | 指定矩形左上角点的y坐标。 |
| width | number | 是 | 指定矩形的宽度。 |
| height | number | 是 | 指定矩形的高度。 |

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
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.fillRect(20, 20, 200, 150);
7. }
8. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.39621291005364183574286959041640:50001231000000:2800:9C472CDCE20321467782BB4208481B9DB81A65ECD64CBC09B8A3891BE6FAF5F2.png)

### clearRect

支持设备PhonePC/2in1TabletTVWearable

clearRect(x: number, y: number, width:number, height: number): void

删除指定区域内的绘制内容。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定矩形上的左上角x坐标。 |
| y | number | 是 | 指定矩形上的左上角y坐标。 |
| width | number | 是 | 指定矩形的宽度。 |
| height | number | 是 | 指定矩形的高度。 |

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
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.fillStyle = 'rgb(0,0,255)';
7. ctx.fillRect(0, 0, 400, 200);
8. ctx.clearRect(20, 20, 150, 100);
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.72901252856137425099949819393808:50001231000000:2800:DA370CA047782CB817D139C41BD434E0A4EE95572D6EAE73A63523F568CE5003.png)

### strokeRect

支持设备PhonePC/2in1TabletTVWearable

strokeRect(x: number, y: number, width:number, height: number): void

绘制具有边框的矩形，矩形内部不填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定矩形的左上角x坐标。 |
| y | number | 是 | 指定矩形的左上角y坐标。 |
| width | number | 是 | 指定矩形的宽度。 |
| height | number | 是 | 指定矩形的高度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.strokeRect(30, 30, 200, 150);
7. }
8. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.48479633213651785287945352330271:50001231000000:2800:6AB7C20064D36CE8E9A0840EB5E0E9A063A5BBE3D7E14B6DAD28239347BEE3AD.png)

### fillText

支持设备PhonePC/2in1TabletTVWearable

fillText(text: string, x: number, y: number): void

绘制填充类文本。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| text | string | 是 | 需要绘制的文本内容。 |
| x | number | 是 | 需要绘制的文本的左下角x坐标。 |
| y | number | 是 | 需要绘制的文本的左下角y坐标。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.font = '35px sans-serif';
7. ctx.fillText("Hello World!", 10, 60);
8. }
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.65050850226483266925796400915385:50001231000000:2800:5F88A05A92824F30097E2211456494C41BD575CFCEEE2B7AC45E4E3B5379D314.png)

### strokeText

支持设备PhonePC/2in1TabletTVWearable

strokeText(text: string, x: number, y: number): void

绘制描边类文本。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| text | string | 是 | 需要绘制的文本内容。 |
| x | number | 是 | 需要绘制的文本的左下角x坐标。 |
| y | number | 是 | 需要绘制的文本的左下角y坐标。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.font = '25px sans-serif';
7. ctx.strokeText("Hello World!", 10, 60);
8. }
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.48162065714995439654712342455466:50001231000000:2800:9E331E213FBB05EA41D43CE8F00226456B96EAB14A7636864EB3BC31C391C64D.png)

### measureText

支持设备PhonePC/2in1TabletTVWearable

measureText(text: string): TextMetrics

该方法返回一个文本测算的对象，通过该对象可以获取指定文本的宽度值。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| text | string | 是 | 需要进行测量的文本。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| TextMetrics | 包含指定字体的宽度，该宽度可以通过TextMetrics.width来获取。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.font = '20px sans-serif';
7. var txt = 'Hello World';
8. ctx.fillText("width:" + ctx.measureText(txt).width, 20, 60);
9. ctx.fillText(txt, 20, 110);
10. }
11. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.77948665300214518023558463282659:50001231000000:2800:AF9E20749F0A2644D891C79BFEEC356A0D40474DC14505E4EE3B3338BD2B28A7.png)

### stroke

支持设备PhonePC/2in1TabletTVWearable

stroke(): void

进行边框绘制操作。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.moveTo(25, 25);
7. ctx.lineTo(25, 250);
8. ctx.lineWidth = '6';
9. ctx.strokeStyle = 'rgb(0,0,255)';
10. ctx.stroke();
11. }
12. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.15961877702421797330359933651586:50001231000000:2800:3C8663A6BDB57D3F153DBC4BD035EA88721116A762DA3A286A8D2E452AAA0884.png)

### beginPath

支持设备PhonePC/2in1TabletTVWearable

beginPath(): void

创建一个新的绘制路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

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
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.lineWidth = '6';
8. ctx.strokeStyle = '#0000ff';
9. ctx.moveTo(15, 80);
10. ctx.lineTo(280, 80);
11. ctx.stroke();
12. }
13. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.46751208035540196643227010869829:50001231000000:2800:89638B416CB0D6AC263EFC1CF49F48CD6F5552DC70710B5C3ABA41A664A5E873.png)

### moveTo

支持设备PhonePC/2in1TabletTVWearable

moveTo(x: number, y: number): void

路径从当前点移动到指定点。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定位置的x坐标。  单位：vp |
| y | number | 是 | 指定位置的y坐标。  单位：vp |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.moveTo(10, 10);
8. ctx.lineTo(280, 160);
9. ctx.stroke();
10. }
11. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.11323775360662499455434477822966:50001231000000:2800:9D951CD52D6E541180F482A4A471C21E13B2538AFD6A098707AD5A9D8D1C7623.png)

### lineTo

支持设备PhonePC/2in1TabletTVWearable

lineTo(x: number, y: number): void

从当前点到指定点进行路径连接。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定位置的x坐标。  单位：vp |
| y | number | 是 | 指定位置的y坐标。  单位：vp |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.moveTo(10, 10);
8. ctx.lineTo(280, 160);
9. ctx.stroke();
10. }
11. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.55452286536249374921903664344269:50001231000000:2800:E596930F029ABAA116BC8F93FE485306A098752F4D220F501EF362E3541195BB.png)

### closePath

支持设备PhonePC/2in1TabletTVWearable

closePath(): void

结束当前路径形成一个封闭路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.moveTo(30, 30);
8. ctx.lineTo(110, 30);
9. ctx.lineTo(70, 90);
10. ctx.closePath();
11. ctx.stroke();
12. }
13. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.01614795156301902111052090484630:50001231000000:2800:9B6D95EAD807D2030DD608E78600365A7F667905E7B0B20D0067352747ED6D18.png)

### createPattern

支持设备PhonePC/2in1TabletTVWearable

createPattern(image: Image, repetition: string): Object

通过指定图像和重复方式创建图片填充的模板。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| image | Image | 是 | 图源对象，具体参考[Image对象](js-components-canvas-image.md)。 |
| repetition | string | 是 | 设置图像重复的方式，取值为：'repeat'、'repeat-x'、 'repeat-y'、'no-repeat'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Object | 指定图像填充的Pattern对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 1000px; height: 1000px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. var img = new Image();
7. // 'common/images/example.jpg'需要替换为开发者所需的图像资源文件
8. img.src = 'common/images/example.jpg';
9. var pat = ctx.createPattern(img, 'repeat');
10. ctx.fillStyle = pat;
11. ctx.fillRect(0, 0, 500, 500);
12. }
13. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.32994134401782035641913879323752:50001231000000:2800:15D99A7B1780C4FF9614EDC72BBAC4DC0787E11E50793701D1A95FC854BB6DD5.png)

### bezierCurveTo

支持设备PhonePC/2in1TabletTVWearable

bezierCurveTo(cp1x: number, cp1y: number, cp2x: number, cp2y: number, x: number, y: number): void

创建三次贝塞尔曲线的路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cp1x | number | 是 | 第一个贝塞尔参数的x坐标值。 |
| cp1y | number | 是 | 第一个贝塞尔参数的y坐标值。 |
| cp2x | number | 是 | 第二个贝塞尔参数的x坐标值。 |
| cp2y | number | 是 | 第二个贝塞尔参数的y坐标值。 |
| x | number | 是 | 路径结束时的x坐标值。 |
| y | number | 是 | 路径结束时的y坐标值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.moveTo(10, 10);
8. ctx.bezierCurveTo(20, 100, 200, 100, 200, 20);
9. ctx.stroke();
10. }
11. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.74974856521193063867345849225479:50001231000000:2800:8E3680E8A44CA07F45C20DF608C23D011B618B9F3EBAB2D4A2DC384C623AD04F.png)

### quadraticCurveTo

支持设备PhonePC/2in1TabletTVWearable

quadraticCurveTo(cpx: number, cpy: number, x: number, y: number): void

创建二次贝塞尔曲线的路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| cpx | number | 是 | 贝塞尔参数的x坐标值。 |
| cpy | number | 是 | 贝塞尔参数的y坐标值。 |
| x | number | 是 | 路径结束时的x坐标值。 |
| y | number | 是 | 路径结束时的y坐标值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.moveTo(20, 20);
8. ctx.quadraticCurveTo(100, 100, 200, 20);
9. ctx.stroke();
10. }
11. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.61061463943005265126281198826213:50001231000000:2800:D075FEC82E21B7590446DD3C49B425C93D3069F67CD1DCAA32B5A5FCE5CC6EC2.png)

### arc

支持设备PhonePC/2in1TabletTVWearable

arc(x: number, y: number, radius: number, startAngle: number, endAngle: number, anticlockwise?: boolean): void

绘制弧线路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 弧线圆心的x坐标值。 |
| y | number | 是 | 弧线圆心的y坐标值。 |
| radius | number | 是 | 弧线的圆半径。 |
| startAngle | number | 是 | 弧线的起始弧度。 |
| endAngle | number | 是 | 弧线的终止弧度。 |
| anticlockwise | boolean | 否 | 是否逆时针绘制圆弧，true为逆时针，false为顺时针。  默认值：false |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.arc(100, 75, 50, 0, 6.28);
8. ctx.stroke();
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.03929223843369967243796927266822:50001231000000:2800:2324F651367A8E3BB379028712A9F9712047675B6569A62B315DD878D8FF6844.png)

### arcTo

支持设备PhonePC/2in1TabletTVWearable

arcTo(x1: number, y1: number, x2: number, y2: number, radius: number): void

依据圆弧经过的点和圆弧半径创建圆弧路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x1 | number | 是 | 圆弧经过的第一个点的x坐标值。 |
| y1 | number | 是 | 圆弧经过的第一个点的y坐标值。 |
| x2 | number | 是 | 圆弧经过的第二个点的x坐标值。 |
| y2 | number | 是 | 圆弧经过的第二个点的y坐标值。 |
| radius | number | 是 | 圆弧的圆半径值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.moveTo(100, 20);
7. ctx.arcTo(150, 20, 150, 70, 50); // Create an arc
8. ctx.stroke();
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.64004145728253473243371732551051:50001231000000:2800:93BFD1DA815F2F03B149E416E00FFE56A426769F64CE5654D5009A2E176E14F0.png)

### ellipse

支持设备PhonePC/2in1TabletTVWearable

ellipse(x: number, y: number, radiusX: number, radiusY: number, rotation: number, startAngle: number, endAngle: number, anticlockwise?: number): void

在规定的矩形区域绘制一个椭圆。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 椭圆圆心的x轴坐标。 |
| y | number | 是 | 椭圆圆心的y轴坐标。 |
| radiusX | number | 是 | 椭圆x轴的半径长度。 |
| radiusY | number | 是 | 椭圆y轴的半径长度。 |
| rotation | number | 是 | 椭圆的旋转角度，单位为弧度。 |
| startAngle | number | 是 | 椭圆绘制的起始点角度，以弧度表示。 |
| endAngle | number | 是 | 椭圆绘制的结束点角度，以弧度表示。 |
| anticlockwise | number | 否 | 是否以逆时针方向绘制椭圆，0为顺时针，1为逆时针。其它数值均按默认值处理。  默认值：0 |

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
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.ellipse(200, 200, 50, 100, Math.PI * 0.25, Math.PI * 0.5, Math.PI, 1);
8. ctx.stroke();
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163822.72095860560924255373989342395560:50001231000000:2800:8FEF98332A84F826E37229177B1E8E504F4DFE77AB3B52F2834C881A2742B2A1.png)

### rect

支持设备PhonePC/2in1TabletTVWearable

rect(x: number, y: number, width: number, height: number): void

创建矩形路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 指定矩形的左上角x坐标值。 |
| y | number | 是 | 指定矩形的左上角y坐标值。 |
| width | number | 是 | 指定矩形的宽度。 |
| height | number | 是 | 指定矩形的高度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
7. ctx.stroke(); // Draw it
8. }
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.31726581602863222548354882472873:50001231000000:2800:3ACD4160F2D5499489247F8B04E55A4F2DEBED84E24FF3C2F569D889D16FDCE5.png)

### fill

支持设备PhonePC/2in1TabletTVWearable

fill(): void

对封闭路径进行填充。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
7. ctx.fill(); // Draw it in default setting
8. }
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.93818899326570333262878078812207:50001231000000:2800:BC33C25E66E4E00718EF770A00274E8EB756BDCE7DA5B6F580549F1722E8BAD5.png)

### clip

支持设备PhonePC/2in1TabletTVWearable

clip(): void

设置当前路径为剪切路径。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.rect(0, 0, 200, 200);
7. ctx.stroke();
8. ctx.clip();
9. // Draw red rectangle after clip
10. ctx.fillStyle = "rgb(255,0,0)";
11. ctx.fillRect(0, 0, 150, 150);
12. }
13. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.79496938587566077358599925536137:50001231000000:2800:3F233A3E81E203988E1D11CD7176A7DAD0DB6F5D755C87B0E7503DBC87CE1802.png)

### rotate

支持设备PhonePC/2in1TabletTVWearable

rotate(rotate: number): void

针对当前坐标轴进行顺时针旋转。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| rotate | number | 是 | 设置顺时针旋转的弧度值，可以通过Math.PI / 180将角度转换为弧度值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.rotate(45 * Math.PI / 180); // Rotate the rectangle 45 degrees
7. ctx.fillRect(70, 20, 50, 50);
8. }
9. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.65480395686225286009858471033032:50001231000000:2800:C765232DEA0993A20A7A9AA6B66A17CAC5C015D2987E387EACADD517ACFF80C2.png)

### scale

支持设备PhonePC/2in1TabletTVWearable

scale(x: number, y: number): void

设置canvas画布的缩放变换属性，后续的绘制操作将按照缩放比例进行缩放。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 设置水平方向的缩放值。 |
| y | number | 是 | 设置垂直方向的缩放值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.strokeRect(10, 10, 25, 25);
7. ctx.scale(2, 2);// Scale to 200%
8. ctx.strokeRect(10, 10, 25, 25);
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.80586694721518646320625485657409:50001231000000:2800:60D95D2E4F820A86FFBF5A2694923354FBE28E0AF18882A7828B1F6741D8A63B.png)

### transform

支持设备PhonePC/2in1TabletTVWearable

transform(scaleX: number, skewX: number, skewY: number, scale: number, translateX: number, translateY: number): void

transform方法对应一个变换矩阵，想对一个图形进行变化的时候，只要设置此变换矩阵相应的参数，对图形的各个定点的坐标分别乘以这个矩阵，就能得到新的定点的坐标。矩阵变换效果可叠加。

说明

变换后的坐标计算方式（x和y为变换前坐标，x'和y'为变换后坐标）：

- x' = scaleX \* x + skewY \* y + translateX
- y' = skewX \* x + scaleY \* y + translateY

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scaleX | number | 是 | 指定水平缩放值。 |
| skewX | number | 是 | 指定水平倾斜值。 |
| skewY | number | 是 | 指定垂直倾斜值。 |
| scaleY | number | 是 | 指定垂直缩放值。 |
| translateX | number | 是 | 指定水平移动值。 |
| translateY | number | 是 | 指定垂直移动值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.fillStyle = 'rgb(0,0,0)';
7. ctx.fillRect(0, 0, 100, 100);
8. ctx.transform(1, 0.5, -0.5, 1, 10, 10);
9. ctx.fillStyle = 'rgb(255,0,0)';
10. ctx.fillRect(0, 0, 100, 100);
11. ctx.transform(1, 0.5, -0.5, 1, 10, 10);
12. ctx.fillStyle = 'rgb(0,0,255)';
13. ctx.fillRect(0, 0, 100, 100);
14. }
15. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.79755664388590486010887729036793:50001231000000:2800:6CF78B209A1D489C97BBFCAD2F73B5B6114403D0C65FFFD065CFE8E43C4D1FD3.png)

### setTransform

支持设备PhonePC/2in1TabletTVWearable

setTransform(scaleX: number, skewX: number, skewY: number, scale: number, translateX: number, translateY: number): void

setTransform方法使用的参数和transform()方法相同，但setTransform()方法会重置现有的变换矩阵并创建新的变换矩阵。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scaleX | number | 是 | 指定水平缩放值。 |
| skewX | number | 是 | 指定水平倾斜值。 |
| skewY | number | 是 | 指定垂直倾斜值。 |
| scaleY | number | 是 | 指定垂直缩放值。 |
| translateX | number | 是 | 指定水平移动值。 |
| translateY | number | 是 | 指定垂直移动值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.fillStyle = 'rgb(255,0,0)';
7. ctx.fillRect(0, 0, 100, 100);
8. ctx.setTransform(1,0.5, -0.5, 1, 10, 10);
9. ctx.fillStyle = 'rgb(0,0,255)';
10. ctx.fillRect(0, 0, 100, 100);
11. }
12. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.89971245117488883290984303513638:50001231000000:2800:877B5EE0F31AC2E8E136B39E7415593F35ADEB5A7A8797AABF4B7D0CF968AD28.png)

### translate

支持设备PhonePC/2in1TabletTVWearable

translate(x: number, y: number): void

移动当前坐标系的原点。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x | number | 是 | 设置水平平移量。 |
| y | number | 是 | 设置竖直平移量。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.fillRect(10, 10, 50, 50);
7. ctx.translate(70, 70);
8. ctx.fillRect(10, 10, 50, 50);
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.77562086351854566087235259787655:50001231000000:2800:AC11D6E1E168C2CE4D4C4ED3201E42C20E995CB800A2B0B4610025B16D278C74.png)

### createPath2D6+

支持设备PhonePC/2in1TabletTVWearable

createPath2D(path: Path2D, cmds: string): Path2D

创建一个Path2D对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | Path2D | 是 | Path2D对象。 |
| cmds | string | 是 | SVG的Path描述字符串。 |

**返回值：**

[Path2D对象](js-components-canvas-path2d.md)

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
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. var path1 = ctx.createPath2D();
7. path1.moveTo(100, 100);
8. path1.lineTo(200, 100);
9. path1.lineTo(100, 200);
10. path1.closePath();
11. ctx.stroke(path1);
12. var path2 = ctx.createPath2D("M150 150 L50 250 L250 250 Z");
13. ctx.stroke(path2);
14. var path3 = ctx.createPath2D(path2);
15. ctx.stroke(path3);
16. }
17. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.36519984305561406629885219424803:50001231000000:2800:6290EB76B92C39B64882A1B04DEC337B22E233E4943C790DE5B7A7036D33878A.png)

### drawImage

支持设备PhonePC/2in1TabletTVWearable

drawImage(image: Image | PixelMap, sx: number, sy: number, sWidth: number, sHeight: number, dx: number, dy: number, dWidth: number, dHeight: number):void

进行图像绘制。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| image | Image | PixelMap9+ | 是 | 图片资源，请参考[Image对象](js-components-canvas-image.md) 或[PixelMap对象](arkts-apis-image-pixelmap.md)。 |
| sx | number | 是 | 裁切源图像时距离源图像左上角的x坐标值。 |
| sy | number | 是 | 裁切源图像时距离源图像左上角的y坐标值。 |
| sWidth | number | 是 | 裁切源图像时需要裁切的宽度。 |
| sHeight | number | 是 | 裁切源图像时需要裁切的高度。 |
| dx | number | 是 | 绘制区域左上角在x轴的位置。 |
| dy | number | 是 | 绘制区域左上角在y 轴的位置。 |
| dWidth | number | 是 | 绘制区域的宽度。 |
| dHeight | number | 是 | 绘制区域的高度。 |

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
1. //xxx.js
2. export default {
3. onShow() {
4. var test = this.$refs.canvas;
5. var ctx = test.getContext('2d');
6. var img = new Image();
7. // 'common/image/test.jpg'需要替换为开发者所需的图像资源文件
8. img.src = 'common/image/test.jpg';
9. ctx.drawImage(img, 0, 0, 200, 200, 10, 10, 200, 200);
10. }
11. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.67605976562493515574275861744665:50001231000000:2800:55ECF59162CA01C16C752E26E0AFE7890F704A03F1C1D4BF13E6DDC51C0D7DCF.png)

### restore

支持设备PhonePC/2in1TabletTVWearable

restore(): void

对保存的绘图上下文进行恢复。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.restore();
7. }
8. }
```

### save

支持设备PhonePC/2in1TabletTVWearable

save(): void

对当前的绘图上下文进行保存。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.save();
7. }
8. }
```

### createLinearGradient6+

支持设备PhonePC/2in1TabletTVWearable

createLinearGradient(x0: number, y0: number, x1: number, y1: number): Object

创建一个线性渐变色，返回CanvasGradient对象，请参考[CanvasGradient对象](js-components-canvas-canvasgradient.md)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x0 | number | 是 | 起点的x轴坐标。 |
| y0 | number | 是 | 起点的y轴坐标。 |
| x1 | number | 是 | 终点的x轴坐标。 |
| y1 | number | 是 | 终点的y轴坐标。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Object | 返回创建的CanvasGradient对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
4. <input type="button" style="width: 180px; height: 60px;" value="fillStyle" onclick="handleClick" />
5. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. // xxx.js
2. export default {
3. handleClick() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. // Linear gradient: start(50,0) end(300,100)
7. var gradient = ctx.createLinearGradient(50,0, 300,100);
8. // Add three color stops
9. gradient.addColorStop(0.0, '#ff0000');
10. gradient.addColorStop(0.5, '#ffffff');
11. gradient.addColorStop(1.0, '#00ff00');
12. // Set the fill style and draw a rectangle
13. ctx.fillStyle = gradient;
14. ctx.fillRect(0, 0, 500, 500);
15. }
16. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.73128093972047215231993298441318:50001231000000:2800:541E9C8F5246273D276BA25632F19684F442D966B62EE9502C75A70D1279493D.png)

### createRadialGradient6+

支持设备PhonePC/2in1TabletTVWearable

createRadialGradient(x0: number, y0: number, r0: number, x1: number, y1: number, r1: number): Object

创建一个径向渐变色，返回CanvasGradient对象，请参考CanvasGradient。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| x0 | number | 是 | 起始圆的x轴坐标。 |
| y0 | number | 是 | 起始圆的y轴坐标。 |
| r0 | number | 是 | 起始圆的半径。必须是非负且有限的。 |
| x1 | number | 是 | 终点圆的x轴坐标。 |
| y1 | number | 是 | 终点圆的y轴坐标。 |
| r1 | number | 是 | 终点圆的半径。必须为非负且有限的。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Object | 返回创建的CanvasGradient对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 500px; height: 500px; background-color: #ffff00;"></canvas>
4. <input type="button" style="width: 180px; height: 60px;" value="fillStyle" onclick="handleClick" />
5. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. // xxx.js
2. export default {
3. handleClick() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. // Radial gradient: inner circle(200,200,r:50) outer circle(200,200,r:200)
7. var gradient = ctx.createRadialGradient(200,200,50, 200,200,200);
8. // Add three color stops
9. gradient.addColorStop(0.0, '#ff0000');
10. gradient.addColorStop(0.5, '#ffffff');
11. gradient.addColorStop(1.0, '#00ff00');
12. // Set the fill style and draw a rectangle
13. ctx.fillStyle = gradient;
14. ctx.fillRect(0, 0, 500, 500);
15. }
16. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.10705410446104954711892406129963:50001231000000:2800:9D88E88DE5BD359F1A908A72277DD7299F1FE35E241E62D8AAA9E58979C06782.png)

### createImageData

支持设备PhonePC/2in1TabletTVWearable

createImageData(width: number, height: number): ImageData

创建新的ImageData对象，请参考[ImageData对象](js-components-canvas-imagedata.md)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| width | number | 是 | ImageData的宽度。 |
| height | number | 是 | ImageData的高度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ImageData](js-components-canvas-imagedata.md) | 返回创建的ImageData对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. var imageData = ctx.createImageData(50, 100);  // Create ImageData with 50px width and 100px height
7. }
8. }
```

### createImageData

支持设备PhonePC/2in1TabletTVWearable

createImageData(imageData: ImageData): ImageData

创建新的ImageData对象，请参考[ImageData对象](js-components-canvas-imagedata.md)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| imageData | [ImageData](js-components-canvas-imagedata.md) | 是 | 复制现有的ImageData对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ImageData](js-components-canvas-imagedata.md) | 返回创建的ImageData对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. var imageData = ctx.createImageData(50, 100);  // Create ImageData with 50px width and 100px height
7. var newImageData = ctx.createImageData(imageData);  // Create ImageData using the input imageData
8. }
9. }
```

### getImageData

支持设备PhonePC/2in1TabletTVWearable

getImageData(sx: number, sy: number, sw: number, sh: number): ImageData

以当前canvas指定区域内的像素创建[ImageData对象](js-components-canvas-imagedata.md)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sx | number | 是 | 需要输出的区域的左上角x坐标。 |
| sy | number | 是 | 需要输出的区域的左上角y坐标。 |
| sw | number | 是 | 需要输出的区域的宽度。 |
| sh | number | 是 | 需要输出的区域的高度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ImageData](js-components-canvas-imagedata.md) | 返回包含指定区域像素的ImageData对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas id="getImageData" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const test = this.$element('getImageData')
5. const ctx = test.getContext('2d');
6. var imageData = ctx.getImageData(0, 0, 280, 300);
7. }
8. }
```

### putImageData

支持设备PhonePC/2in1TabletTVWearable

putImageData(imageData: ImageData, dx: number, dy: number, dirtyX: number, dirtyY: number, dirtyWidth: number, dirtyHeight: number): void

使用ImageData数据填充新的矩形区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| imageData | [ImageData](js-components-canvas-imagedata.md) | 是 | 包含像素值的ImageData对象。 |
| dx | number | 是 | 填充区域在x轴方向的偏移量。 |
| dy | number | 是 | 填充区域在y轴方向的偏移量。 |
| dirtyX | number | 是 | 源图像数据矩形裁切范围左上角距离源图像左上角的x轴偏移量。 |
| dirtyY | number | 是 | 源图像数据矩形裁切范围左上角距离源图像左上角的y轴偏移量。 |
| dirtyWidth | number | 是 | 源图像数据矩形裁切范围的宽度。 |
| dirtyHeight | number | 是 | 源图像数据矩形裁切范围的高度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas id="putImageData" style="width: 200px; height: 150px; background-color: #D5D5D5;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const test = this.$element('putImageData')
5. const ctx = test.getContext('2d');
6. var imgData = ctx.createImageData(100, 100);
7. for (var i = 0; i < imgData.data.length; i += 4) {
8. imgData.data[i + 0] = 39;
9. imgData.data[i + 1] = 135;
10. imgData.data[i + 2] = 217;
11. imgData.data[i + 3] = 255;
12. }
13. ctx.putImageData(imgData, 10, 10, 0, 0, 100, 50);
14. }
15. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.67628417401290147407647080718345:50001231000000:2800:43533E0E55E3846C8696BCECECE81C4832A9475B6409D9D7D2483AD6893F26C0.png)

### putImageData

支持设备PhonePC/2in1TabletTVWearable

putImageData(imageData: ImageData, dx: number, dy: number): void

使用ImageData数据填充新的矩形区域。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| imageData | [ImageData](js-components-canvas-imagedata.md) | 是 | 包含像素值的ImageData对象。 |
| dx | number | 是 | 填充区域在x轴方向的偏移量。 |
| dy | number | 是 | 填充区域在y轴方向的偏移量。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas id="putImageData" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const test = this.$element('putImageData')
5. const ctx = test.getContext('2d');
6. var imgData = ctx.createImageData(100, 100);
7. for (var i = 0; i < imgData.data.length; i += 4) {
8. imgData.data[i + 0] = 255;
9. imgData.data[i + 1] = 0;
10. imgData.data[i + 2] = 0;
11. imgData.data[i + 3] = 255;
12. }
13. ctx.putImageData(imgData, 10, 10);
14. }
15. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.53387107750464609153475326445496:50001231000000:2800:1AC91D60C9E3B833AB1923051467B5F92F8145ECC3123A9326F36C902CAE80ED.png)

### getPixelMap9+

支持设备PhonePC/2in1TabletTVWearable

getPixelMap(sx: number, sy: number, sw: number, sh: number): PixelMap

获取用当前canvas指定区域内的像素创建的PixelMap对象。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sx | number | 是 | 指定区域的左上角x坐标。 |
| sy | number | 是 | 指定区域的左上角y坐标。 |
| sw | number | 是 | 指定区域的宽度。 |
| sh | number | 是 | 指定区域的高度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [PixelMap](arkts-apis-image-pixelmap.md) | 返回包含指定区域像素的PixelMap对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas id="canvasId" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const test = this.$element('canvasId')
5. const ctx = test.getContext('2d');
6. var pixelMap = ctx.getPixelMap(0, 0, 280, 300);
7. }
8. }
```

### setLineDash

支持设备PhonePC/2in1TabletTVWearable

setLineDash(segments: Array): void

设置画布的虚线样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| segments | Array | 是 | 作为数组用来描述线段如何交替和间距长度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. ctx.arc(100, 75, 50, 0, 6.28);
7. ctx.setLineDash([10,20]);
8. ctx.stroke();
9. }
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.42570985698085344901063272667945:50001231000000:2800:3A8B0DF195B2CF88E32B433EBD0E7A1F70BE1F796E33BAE0306B4964A27640D8.png)

### getLineDash

支持设备PhonePC/2in1TabletTVWearable

getLineDash(): Array

获得当前画布的虚线样式。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array | 返回数组，该数组用来描述线段如何交替和间距长度。 |

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas" style="width: 200px; height: 150px; "></canvas>
4. </div>
```

收起

自动换行

深色代码主题

复制

```javascript
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. var info = ctx.getLineDash();
7. }
8. }
```

### transferFromImageBitmap7+

支持设备PhonePC/2in1TabletTVWearable

transferFromImageBitmap(bitmap: ImageBitmap): void

显示给定的[ImageBitmap对象](js-components-canvas-imagebitmap.md)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bitmap | [ImageBitmap](js-components-canvas-imagebitmap.md) | 是 | 待显示的ImageBitmap对象。 |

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
1. //xxx.js
2. export default {
3. onShow() {
4. const el = this.$refs.canvas;
5. const ctx = el.getContext('2d');
6. var canvas = this.$refs.canvas.getContext('2d');
7. var offscreen = new OffscreenCanvas(500,500);
8. var offscreenCanvasCtx = offscreen.getContext("2d");
9. offscreenCanvasCtx.fillRect(0, 0, 200, 200);

11. var bitmap = offscreen.transferToImageBitmap();
12. canvas.transferFromImageBitmap(bitmap);
13. }
14. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163823.39257012898315598197786130864691:50001231000000:2800:C04A2B9F2E6D43983C443D4317A5ED0224C1590C8C6B4D74C91AB3F1BE86294A.png)
