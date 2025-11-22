---
title: CanvasRenderingContext2D对象-画布组件-兼容JS的类Web开发范式（ArkUI.Lite）-JS组件-ArkUI（方舟UI框架）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-lite-components-canvas-canvasrenderingcontext2d
generated: '2025-10-18 08:38:52'
---

使用CanvasRenderingContext2D在canvas画布组件上进行绘制，绘制对象可以是矩形、文本。

**示例：**

收起

自动换行

深色代码主题

复制

```xml
1. <!-- xxx.hml -->
2. <div>
3. <canvas ref="canvas1" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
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
4. const el = this.$refs.canvas1;
5. const ctx = el.getContext('2d');
6. ctx.beginPath();
7. ctx.arc(100, 75, 50, 0, 6.28);
8. ctx.stroke();
9. },
10. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.75617026780978733073104425461726:50001231000000:2800:739C05246F0ED6A9E268CE4FA282A0E661D40A10A5CDCC5AB164073E8F722730.png)

## fillRect()

支持设备PhonePC/2in1TabletTVWearableLite Wearable

填充一个矩形。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | number | 指定矩形左上角点的x坐标。 |
| y | number | 指定矩形左上角点的y坐标。 |
| width | number | 指定矩形的宽度。 |
| height | number | 指定矩形的高度。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.96054303779101366908401416058936:50001231000000:2800:0E313B9E43C0425EDD79851AC42D9FEC12A283F5020A52EBC71B2C8C92B397AF.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.fillRect(20, 20, 200, 150);
```

## fillStyle

支持设备PhonePC/2in1TabletTVWearableLite Wearable

指定绘制的填充色。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| color | <color> | 设置填充区域的颜色。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.12392804273076007461560279271712:50001231000000:2800:81DE050DB7D8B84C74DADD908B03316965710DCBC8957315C06D547B54D124E0.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.fillStyle = '#0000ff';
2. ctx.fillRect(20, 20, 150, 100);
```

## strokeRect()

支持设备PhonePC/2in1TabletTVWearableLite Wearable

绘制具有边框的矩形，矩形内部不填充。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | number | 指定矩形的左上角x坐标。 |
| y | number | 指定矩形的左上角y坐标。 |
| width | number | 指定矩形的宽度。 |
| height | number | 指定矩形的高度。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.27563675166525861684361235892208:50001231000000:2800:58D2C104F8142DE9D7E862D0461A6C5E2D5943C05782E11AEAA8C1689D7415BE.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.strokeRect(30, 30, 200, 150);
```

## fillText()

支持设备PhonePC/2in1TabletTVWearableLite Wearable

绘制填充类文本。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | string | 需要绘制的文本内容。 |
| x | number | 需要绘制的文本的左下角x坐标。 |
| y | number | 需要绘制的文本的左下角y坐标。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.75430189277314515669178569662402:50001231000000:2800:171EB6A3AD6E6CBD2992FA85BB2FA07943A220280174F533957C588EECDE6A34.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.font = '35px sans-serif';
2. ctx.fillText("Hello World!", 20, 60);
```

## lineWidth

支持设备PhonePC/2in1TabletTVWearableLite Wearable

指定绘制线条的宽度值。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| lineWidth | number | 设置绘制线条的宽度。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.14626618307367326679729561251168:50001231000000:2800:2FDAAC2873DB3C69764D6DF5B5C9F8F2F3E70D4B6C74F0F7B583DDB68D0651EA.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.lineWidth = 5;
2. ctx.strokeRect(25, 25, 85, 105);
```

## strokeStyle

支持设备PhonePC/2in1TabletTVWearableLite Wearable

设置描边的颜色。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| color | <color> | 指定描边使用的颜色 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.68726487233672789753484469224169:50001231000000:2800:3A6E10C9AF1899865282882BADC8894611E5348D81B9E977D7105104CFAA3ED9.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.lineWidth = 10;
2. ctx.strokeStyle = '#0000ff';
3. ctx.strokeRect(25, 25, 155, 105);
```

### stroke()5+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

进行边框绘制操作。

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.48724510344092920067650284045093:50001231000000:2800:5DC704197146C74AD1CE17154D3F3E5F8213C44CF9EB5ACFCCF1A081C563A8A1.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.moveTo(25, 25);
2. ctx.lineTo(25, 105);
3. ctx.strokeStyle = 'rgb(0,0,255)';
4. ctx.stroke();
```

### beginPath()5+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

创建一个新的绘制路径。

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.39471849731242232674694787023555:50001231000000:2800:3762A8F6D232501F36D12434F161D1B0F2ECCBD5978589859413B311FBF90431.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.beginPath();
2. ctx.lineWidth = '6';
3. ctx.strokeStyle = '#0000ff';
4. ctx.moveTo(15, 80);
5. ctx.lineTo(280, 80);
6. ctx.stroke();
```

### moveTo()5+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

路径从当前点移动到指定点。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | number | 指定位置的x坐标。 |
| y | number | 指定位置的y坐标。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.17771605543911777656805048191723:50001231000000:2800:5CCF294F560209B4CF112EA62C7E7639E1EABD482DCE5A9701327DB57E94461F.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.beginPath();
2. ctx.moveTo(10, 10);
3. ctx.lineTo(280, 160);
4. ctx.stroke();
```

### lineTo()5+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

从当前点到指定点进行路径连接。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | number | 指定位置的x坐标。 |
| y | number | 指定位置的y坐标。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.55280593083814461857144223703179:50001231000000:2800:FE9E3D79914C411BFBB9F2F8398D5C597CBC179EA7360CD63DEDED911E960172.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.beginPath();
2. ctx.moveTo(10, 10);
3. ctx.lineTo(280, 160);
4. ctx.stroke();
```

### closePath()5+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

结束当前路径形成一个封闭路径。

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.55954093310394754644968754420648:50001231000000:2800:66205393725CF34F1AB806B66A462E014A90D772E8C43DC51FD0A31D1DC11957.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.beginPath();
2. ctx.moveTo(30, 30);
3. ctx.lineTo(110, 30);
4. ctx.lineTo(70, 90);
5. ctx.closePath();
6. ctx.stroke();
```

## font

支持设备PhonePC/2in1TabletTVWearableLite Wearable

设置文本绘制中的字体样式。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | string | 字体样式支持：sans-serif, serif, monospace，该属性默认值为30px HYQiHei-65S。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.11707899378062276167436983651561:50001231000000:2800:DA58B9E596D95FA8CE45BE46EFD93543698098275D52B0E1C9B7BA6C8E502C81.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.font = '30px sans-serif';
2. ctx.fillText("Hello World", 20, 60);
```

## textAlign

支持设备PhonePC/2in1TabletTVWearableLite Wearable

设置文本绘制中的文本对齐方式。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| align | string | 可选值为：  - left（默认）：文本左对齐；  - right：文本右对齐；  - center：文本居中对齐； |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.27284987793833972677189257139123:50001231000000:2800:A67AC248FCEDA21B532E4757CC38E8386F9E6DE558839FC3012A8B0C87B1BA4E.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.strokeStyle = '#0000ff';
2. ctx.moveTo(140, 10);
3. ctx.lineTo(140, 160);
4. ctx.stroke();

6. ctx.font = '18px sans-serif';

8. // Show the different textAlign values
9. ctx.textAlign = 'left';
10. ctx.fillText('textAlign=left', 140, 100);
11. ctx.textAlign = 'center';
12. ctx.fillText('textAlign=center',140, 120);
13. ctx.textAlign = 'right';
14. ctx.fillText('textAlign=right',140, 140);
```

## arc()5+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

绘制弧线路径。

**参数：**

| 参数 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| x | number | 是 | 弧线圆心的x坐标值，单位：vp。 |
| y | number | 是 | 弧线圆心的y坐标值，单位：vp。 |
| radius | number | 是 | 弧线的圆半径，单位：vp。 |
| startAngle | number | 是 | 弧线的起始弧度，单位：弧度。 |
| endAngle | number | 是 | 弧线的终止弧度，单位：弧度。 |
| anticlockwise | boolean | 否 | 是否逆时针绘制圆弧。  true：逆时针方向绘制弧线。  false：顺时针方向绘制弧线。  默认值：false。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.78586107438633973713358310572988:50001231000000:2800:4BEE24750D85CDFE79355F270BD180A0A2F11F1F6E6E24BCB64749A95CECD8D3.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.beginPath();
2. ctx.arc(100, 75, 50, 0, 6.28);
3. ctx.stroke();
```

### rect()5+

支持设备PhonePC/2in1TabletTVWearableLite Wearable

创建矩形路径。

**参数：**

| 参数 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| x | number | 是 | 指定矩形的左上角x坐标值，单位：vp。 |
| y | number | 是 | 指定矩形的左上角y坐标值，单位：vp。 |
| width | number | 是 | 指定矩形的宽度，单位：vp。 |
| height | number | 是 | 指定矩形的高度，单位：vp。 |

**示例：**

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163825.99654257252921344336677572424450:50001231000000:2800:2F446A4E8C98613B302842ED4BF8208ACE2B4BD119A317D6ECC8162661CF348E.png)

收起

自动换行

深色代码主题

复制

```javascript
1. ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
2. ctx.stroke(); // Draw it
```
